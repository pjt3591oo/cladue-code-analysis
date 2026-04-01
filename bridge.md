---
layout: default
title: "Bridge & Remote 시스템 심층 분석"
description: "Claude Code CLI의 브릿지 아키텍처, 원격 실행, 전송 계층, Task 시스템 상세 분석"
---

# Bridge & Remote 시스템 심층 분석

Claude Code CLI는 로컬 터미널 환경에서 실행되는 AI 코딩 에이전트를 웹 인터페이스(claude.ai/code)와 연결하는 정교한 브릿지 아키텍처를 갖추고 있다. 이 문서는 소스 코드를 기반으로 브릿지 시스템, 원격 실행, 전송 계층, Task 시스템, 그리고 멀티에이전트 조정 메커니즘을 상세히 분석한다.

---

## 1. Bridge 시스템 개요

Bridge 시스템은 사용자의 로컬 머신에서 실행되는 Claude Code CLI 인스턴스를 클라우드 기반 세션 관리 인프라에 연결하는 핵심 구성 요소이다. 현재 두 가지 독립적인 브릿지 모드가 존재한다.

### 1.1 Env-Based Bridge (Environments API 폴링)

`src/bridge/bridgeMain.ts`에 구현된 전통적인 브릿지 모드로, Environments API를 통해 작업을 수신한다. 이 모드는 `claude remote-control` 명령어로 시작되며, 다음과 같은 생명주기를 따른다:

1. **환경 등록** -- `registerBridgeEnvironment()`로 서버에 환경을 등록
2. **작업 폴링** -- `pollForWork()`로 서버로부터 작업 할당을 대기
3. **작업 확인** -- `acknowledgeWork()`로 작업 수신을 확인
4. **세션 스폰** -- 자식 프로세스로 Claude Code 세션 실행
5. **하트비트** -- `heartbeatWork()`로 작업 상태 유지
6. **작업 종료** -- `stopWork()`로 완료/실패 통보
7. **환경 해제** -- `deregisterEnvironment()`로 정리

`bridgeMain.ts`의 `runBridgeLoop()` 함수가 이 전체 루프를 관리한다:

```typescript
// src/bridge/bridgeMain.ts
export async function runBridgeLoop(
  config: BridgeConfig,
  environmentId: string,
  environmentSecret: string,
  api: BridgeApiClient,
  spawner: SessionSpawner,
  logger: BridgeLogger,
  signal: AbortSignal,
  backoffConfig: BackoffConfig = DEFAULT_BACKOFF,
  initialSessionId?: string,
  getAccessToken?: () => string | undefined | Promise<string | undefined>,
): Promise<void> {
```

이 함수는 로컬 `AbortController`를 생성하여 외부 시그널과 연결하고, `activeSessions`, `sessionWorkIds`, `sessionIngressTokens` 등 다수의 `Map`을 사용해 활성 세션 상태를 추적한다.

**스폰 모드(SpawnMode):**

```typescript
// src/bridge/types.ts
export type SpawnMode = 'single-session' | 'worktree' | 'same-dir'
```

- `single-session`: 하나의 세션만 실행, 종료 시 브릿지도 종료
- `worktree`: 매 세션마다 격리된 git worktree 생성
- `same-dir`: 모든 세션이 동일 cwd 공유 (충돌 가능)

멀티세션 지원은 GrowthBook 게이트 `tengu_ccr_bridge_multi_session`으로 제어된다.

### 1.2 Env-Less Bridge (직접 세션 인그레스)

`src/bridge/remoteBridgeCore.ts`에 구현된 새로운 모드로, Environments API 폴링 계층을 완전히 제거한다. 파일 상단의 주석이 이를 명확히 설명한다:

```typescript
// src/bridge/remoteBridgeCore.ts
/**
 * Env-less Remote Control bridge core.
 *
 * "Env-less" = no Environments API layer. Distinct from "CCR v2" (the
 * /worker/* transport protocol) — the env-based path (replBridge.ts) can also
 * use CCR v2 transport via CLAUDE_CODE_USE_CCR_V2. This file is about removing
 * the poll/dispatch layer, not about which transport protocol is underneath.
 */
```

Env-Less 모드의 절차는 다음과 같다:

1. `POST /v1/code/sessions` (OAuth, env_id 없음) -- 세션 생성
2. `POST /v1/code/sessions/{id}/bridge` (OAuth) -- worker JWT, expires_in, api_base_url, worker_epoch 수신
3. `createV2ReplTransport(worker_jwt, worker_epoch)` -- SSE + CCRClient 전송 계층 생성
4. `createTokenRefreshScheduler` -- JWT 만료 전 자동 갱신
5. 401 발생 시 -- 새로운 `/bridge` 자격 증명으로 전송 계층 재구축

`initEnvLessBridgeCore()` 함수가 이 전체 초기화를 수행한다:

```typescript
// src/bridge/remoteBridgeCore.ts
export async function initEnvLessBridgeCore(
  params: EnvLessBridgeParams,
): Promise<ReplBridgeHandle | null> {
```

중요한 차이점: register/poll/ack/stop/heartbeat/deregister 환경 생명주기가 존재하지 않는다. `/bridge` 엔드포인트 호출 자체가 워커 등록 역할을 하며, 매 호출마다 epoch가 증가한다.

### 1.3 데이터 흐름 다이어그램

```
[claude.ai/code 웹 UI]
        |
        v
[CCR 서버 (Cloud Code Runner)]
        |
        +--- Env-Based 경로 ---+
        |                       |
        v                       v
[Environments API]        [세션 인그레스]
   poll/ack/stop           WS / SSE
        |                       |
        v                       v
[bridgeMain.ts]           [자식 CC 프로세스]
   폴링 루프                NDJSON stdin/stdout

        +--- Env-Less 경로 ---+
        |                      |
        v                      v
[/v1/code/sessions]      [/bridge → JWT]
   세션 생성               자격 증명 발급
        |                      |
        v                      v
[remoteBridgeCore.ts]    [SSE + CCRClient]
   직접 연결               읽기/쓰기
```

---

## 2. Bridge API 클라이언트

`src/bridge/bridgeApi.ts`는 Environments API와 통신하는 HTTP 클라이언트를 정의한다.

### 2.1 클라이언트 생성 및 인증

```typescript
// src/bridge/bridgeApi.ts
export function createBridgeApiClient(deps: BridgeApiDeps): BridgeApiClient {
```

`BridgeApiDeps`는 다음 의존성을 주입받는다:

- `baseUrl`: API 엔드포인트 기본 URL
- `getAccessToken()`: OAuth 액세스 토큰 획득
- `onAuth401`: 401 응답 시 토큰 갱신 핸들러
- `getTrustedDeviceToken`: Trusted Device 토큰 제공

모든 요청에는 `anthropic-version: 2023-06-01`과 `anthropic-beta: environments-2025-11-01` 헤더가 포함된다. Trusted Device 토큰이 있으면 `X-Trusted-Device-Token` 헤더도 추가된다.

### 2.2 핵심 API 메서드

**registerBridgeEnvironment:**

```typescript
async registerBridgeEnvironment(config: BridgeConfig):
  Promise<{ environment_id: string; environment_secret: string }>
```

`POST /v1/environments/bridge`로 환경을 등록한다. 머신 이름, 디렉토리, 브랜치, git 리포 URL, 최대 세션 수, worker_type 메타데이터를 전송한다. `reuseEnvironmentId`가 있으면 기존 환경에 재연결을 시도하며, 멱등적 재등록을 지원한다.

**pollForWork:**

```typescript
async pollForWork(
  environmentId: string,
  environmentSecret: string,
  signal?: AbortSignal,
  reclaimOlderThanMs?: number,
): Promise<WorkResponse | null>
```

`GET /v1/environments/{id}/work/poll`로 작업을 폴링한다. `reclaimOlderThanMs` 파라미터는 지정된 시간보다 오래된 미확인 작업을 재청구할 수 있게 한다. 빈 응답 시 연속 빈 폴링 횟수를 추적하며, 100회마다 로그를 남겨 과도한 로깅을 방지한다.

**acknowledgeWork, stopWork, heartbeatWork:**

각각 작업 확인(`POST .../work/{id}/ack`), 작업 종료(`POST .../work/{id}/stop`), 하트비트(`POST .../work/{id}/heartbeat`)를 수행한다. 하트비트는 `SessionIngressAuth`(JWT, DB 히트 없음)를 사용하여 경량으로 동작한다.

### 2.3 OAuth 토큰 갱신

`withOAuthRetry()` 내부 함수가 401 응답 시 토큰 갱신을 처리한다:

```typescript
// src/bridge/bridgeApi.ts
async function withOAuthRetry<T>(
  fn: (accessToken: string) => Promise<{ status: number; data: T }>,
  context: string,
): Promise<{ status: number; data: T }> {
  const accessToken = resolveAuth()
  const response = await fn(accessToken)
  if (response.status !== 401) return response
  if (!deps.onAuth401) return response
  const refreshed = await deps.onAuth401(accessToken)
  if (refreshed) {
    const newToken = resolveAuth()
    const retryResponse = await fn(newToken)
    if (retryResponse.status !== 401) return retryResponse
  }
  return response
}
```

이 패턴은 `withRetry.ts`의 v1/messages 요청 패턴과 동일하다. 토큰 갱신 후 한 번만 재시도하며, 재시도도 실패하면 원래 401 응답을 반환한다.

### 2.4 에러 처리

`BridgeFatalError` 클래스는 재시도해서는 안 되는 치명적 에러를 나타낸다:

```typescript
// src/bridge/bridgeApi.ts
export class BridgeFatalError extends Error {
  readonly status: number
  readonly errorType: string | undefined
}
```

에러 코드별 처리:
- **401**: 인증 실패 -- 로그인 안내 메시지
- **403**: 접근 거부 -- 만료 여부에 따라 다른 메시지
- **404**: Not Found -- 조직 권한 확인 안내
- **410**: Gone -- 세션 만료, 재시작 안내
- **429**: Rate Limited -- 폴링 빈도 조절 필요

`isSuppressible403()` 함수는 `external_poll_sessions`나 `environments:manage` 관련 403 에러를 억제 가능한 것으로 분류하여 사용자에게 노출하지 않는다.

---

## 3. 세션 관리

### 3.1 세션 스포너 (sessionRunner.ts)

`src/bridge/sessionRunner.ts`의 `createSessionSpawner()`는 자식 프로세스로 Claude Code 세션을 스폰하는 팩토리를 생성한다:

```typescript
// src/bridge/sessionRunner.ts
export function createSessionSpawner(deps: SessionSpawnerDeps): SessionSpawner {
  return {
    spawn(opts: SessionSpawnOpts, dir: string): SessionHandle {
```

자식 프로세스는 다음 인자로 스폰된다:

```typescript
const args = [
  ...deps.scriptArgs,
  '--print',
  '--sdk-url', opts.sdkUrl,
  '--session-id', opts.sessionId,
  '--input-format', 'stream-json',
  '--output-format', 'stream-json',
  '--replay-user-messages',
]
```

환경 변수 설정이 핵심적이다:

```typescript
const env: NodeJS.ProcessEnv = {
  ...deps.env,
  CLAUDE_CODE_OAUTH_TOKEN: undefined, // 부모의 OAuth 토큰 제거
  CLAUDE_CODE_ENVIRONMENT_KIND: 'bridge',
  CLAUDE_CODE_SESSION_ACCESS_TOKEN: opts.accessToken,
  CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2: '1', // v1: HybridTransport
  ...(opts.useCcrV2 && {
    CLAUDE_CODE_USE_CCR_V2: '1',              // v2: SSETransport + CCRClient
    CLAUDE_CODE_WORKER_EPOCH: String(opts.workerEpoch),
  }),
}
```

`CLAUDE_CODE_OAUTH_TOKEN`을 `undefined`로 설정하여 자식 프로세스가 세션 액세스 토큰을 사용하도록 강제한다.

### 3.2 도구 활동 추출

자식 프로세스의 stdout에서 NDJSON을 파싱하여 도구 활동을 추출한다:

```typescript
// src/bridge/sessionRunner.ts
const TOOL_VERBS: Record<string, string> = {
  Read: 'Reading', Write: 'Writing', Edit: 'Editing',
  Bash: 'Running', Glob: 'Searching', Grep: 'Searching',
  WebFetch: 'Fetching', WebSearch: 'Searching', Task: 'Running task',
  // ...
}
```

`extractActivities()` 함수는 `assistant` 타입 메시지에서 `tool_use` 블록을 파싱하여 `SessionActivity` 객체로 변환한다. 활동은 링 버퍼(최대 10개)에 저장되며, 상태 표시줄에 "Reading src/foo.ts" 같은 형태로 표시된다.

### 3.3 권한 요청 처리

자식 프로세스가 도구 실행 전 권한을 요청하면 `control_request` 메시지가 stdout으로 출력된다:

```typescript
// src/bridge/sessionRunner.ts
export type PermissionRequest = {
  type: 'control_request'
  request_id: string
  request: {
    subtype: 'can_use_tool'
    tool_name: string
    input: Record<string, unknown>
    tool_use_id: string
  }
}
```

브릿지는 이를 서버로 전달하고, 서버는 사용자의 승인/거부를 다시 브릿지로 보내며, 브릿지가 자식 프로세스의 stdin에 `control_response`를 전달한다.

### 3.4 토큰 갱신 전달

`updateAccessToken()` 메서드는 자식 프로세스에 새 토큰을 전달한다:

```typescript
// src/bridge/sessionRunner.ts
updateAccessToken(token: string): void {
  handle.writeStdin(
    jsonStringify({
      type: 'update_environment_variables',
      variables: { CLAUDE_CODE_SESSION_ACCESS_TOKEN: token },
    }) + '\n',
  )
}
```

자식의 StructuredIO가 이 메시지를 처리하여 `process.env`를 업데이트하며, `getSessionIngressAuthToken()`이 다음 `refreshHeaders` 호출에서 새 토큰을 사용한다.

### 3.5 세션 생성 (createSession.ts)

`src/bridge/createSession.ts`의 `createBridgeSession()`은 `POST /v1/sessions`로 서버에 세션을 생성한다. Git 소스 정보, 모델, 이벤트 히스토리, permission_mode를 포함하는 요청 본문을 구성한다:

```typescript
// src/bridge/createSession.ts
const requestBody = {
  ...(title !== undefined && { title }),
  events,
  session_context: {
    sources: gitSource ? [gitSource] : [],
    outcomes: gitOutcome ? [gitOutcome] : [],
    model: getMainLoopModel(),
  },
  environment_id: environmentId,
  source: 'remote-control',
}
```

`archiveBridgeSession()`은 `POST /v1/sessions/{id}/archive`로 세션을 보관한다. CCR 서버는 세션을 자동 보관하지 않으므로, 이는 항상 클라이언트의 명시적 작업이다. 409(이미 보관됨)는 멱등적으로 처리된다.

---

## 4. 전송 계층 (Transport Layer)

`src/cli/transports/` 디렉토리에는 5개의 전송 관련 모듈이 있으며, 각각 고유한 역할을 담당한다.

### 4.1 WebSocketTransport: 기본 WebSocket 전송

`src/cli/transports/WebSocketTransport.ts`는 모든 WebSocket 기반 전송의 기초 클래스이다.

**상태 머신:**

```
idle → reconnecting → connected → closing → closed
                  ↑          |
                  +----------+  (연결 끊김)
```

**Ping/Pong 메커니즘:**

```typescript
// src/cli/transports/WebSocketTransport.ts
const DEFAULT_PING_INTERVAL = 10000     // 10초
const DEFAULT_KEEPALIVE_INTERVAL = 300_000 // 5분
```

10초마다 ping을 보내고, pong을 받지 못하면 연결이 죽은 것으로 간주한다. 5분마다 `keep_alive` 데이터 프레임을 전송하여 프록시 유휴 타이머를 리셋한다.

**시스템 수면 감지:**

```typescript
// src/cli/transports/WebSocketTransport.ts
const SLEEP_DETECTION_THRESHOLD_MS = DEFAULT_MAX_RECONNECT_DELAY * 2 // 60s
```

ping 간격의 wall-clock 갭이 60초를 초과하면 시스템 수면(노트북 덮개 닫기, SIGSTOP 등)으로 판단하고 즉시 재연결을 시도한다. NAT 매핑은 30초~5분 내에 만료되므로, 깨어난 후의 소켓은 거의 확실히 죽어있다.

**재연결 예산:**

```typescript
const DEFAULT_RECONNECT_GIVE_UP_MS = 600_000 // 10분
```

지수 백오프(1초~30초)로 최대 10분간 재연결을 시도하며, 예산 소진 시 'closed' 상태로 전환된다. 영구 닫기 코드(1002, 4001, 4003)는 즉시 재연결을 중단한다. 단, 4003(unauthorized)은 `refreshHeaders`가 새 토큰을 제공하면 재연결을 시도한다.

**메시지 버퍼링:**

`CircularBuffer`(기본 1000개)에 전송 메시지를 보관하여 재연결 시 재전송한다. 서버의 `X-Last-Request-Id` 응답 헤더를 통해 이미 수신된 메시지를 제거한다.

### 4.2 HybridTransport: WS 읽기 + HTTP POST 쓰기

`src/cli/transports/HybridTransport.ts`는 `WebSocketTransport`를 상속하며, 쓰기 경로를 HTTP POST로 대체한다.

**100ms 배칭:**

```typescript
// src/cli/transports/HybridTransport.ts
const BATCH_FLUSH_INTERVAL_MS = 100

override async write(message: StdoutMessage): Promise<void> {
  if (message.type === 'stream_event') {
    this.streamEventBuffer.push(message)
    if (!this.streamEventTimer) {
      this.streamEventTimer = setTimeout(
        () => this.flushStreamEvents(),
        BATCH_FLUSH_INTERVAL_MS,
      )
    }
    return
  }
  await this.uploader.enqueue([...this.takeStreamEvents(), message])
  return this.uploader.flush()
}
```

`stream_event` 메시지는 100ms 지연 버퍼에 축적되어 POST 횟수를 줄인다. 비-스트림 메시지는 버퍼를 즉시 플러시한 후 전송하여 순서를 보장한다.

**쓰기 직렬화:**

브릿지 모드에서는 `void transport.write()`(fire-and-forget)로 호출되므로, 동시 POST가 Firestore 문서 충돌을 일으킬 수 있다. `SerialBatchEventUploader`로 직렬화하여 이를 방지한다.

**URL 변환:**

```typescript
// ws://api.example.com/v2/session_ingress/ws/<session_id>
// → https://api.example.com/v2/session_ingress/session/<session_id>/events
```

WebSocket URL의 `/ws/`를 `/session/`으로 교체하고 `/events`를 추가하여 POST URL을 생성한다.

**종료 시 그레이스 기간:**

```typescript
const CLOSE_GRACE_MS = 3000
```

`close()` 시 남은 큐 이벤트를 위해 최대 3초 그레이스 기간을 제공한다.

### 4.3 SSETransport: Server-Sent Events 전송

`src/cli/transports/SSETransport.ts`는 CCR v2의 이벤트 스트림 읽기와 HTTP POST 쓰기를 결합한다.

**SSE 프레임 파서:**

```typescript
// src/cli/transports/SSETransport.ts
export function parseSSEFrames(buffer: string): {
  frames: SSEFrame[]
  remaining: string
}
```

텍스트 버퍼에서 이중 개행(`\n\n`)으로 프레임을 구분하며, SSE 사양에 따라 `event:`, `id:`, `data:` 필드를 파싱한다. 다중 `data:` 라인은 `\n`으로 연결된다.

**시퀀스 번호 기반 재개:**

```typescript
if (this.lastSequenceNum > 0) {
  sseUrl.searchParams.set('from_sequence_num', String(this.lastSequenceNum))
  headers['Last-Event-ID'] = String(this.lastSequenceNum)
}
```

각 프레임의 `id` 필드에서 시퀀스 번호를 추출하여 `lastSequenceNum`을 업데이트한다. 재연결 시 이 번호를 사용하여 서버에 재개 지점을 전달한다. 중복 프레임은 `seenSequenceNums` Set으로 감지하며, 1000개 초과 시 오래된 번호를 정리한다.

**Liveness 타임아웃:**

```typescript
const LIVENESS_TIMEOUT_MS = 45_000 // 서버 keepalive 15초, 45초 무응답 시 재연결
```

서버는 15초마다 keepalive를 전송하며, 45초간 아무 프레임도 수신하지 못하면 연결을 죽은 것으로 판단한다.

**자동 재연결:**

SSE 재연결 정책은 WebSocketTransport와 유사하다:

```typescript
const RECONNECT_BASE_DELAY_MS = 1000
const RECONNECT_MAX_DELAY_MS = 30_000
const RECONNECT_GIVE_UP_MS = 600_000 // 10분
```

영구 HTTP 코드(401, 403, 404)는 즉시 'closed'로 전환된다.

**쓰기 재시도:**

```typescript
const POST_MAX_RETRIES = 10
const POST_BASE_DELAY_MS = 500
const POST_MAX_DELAY_MS = 8000
```

POST 실패 시 최대 10회 재시도하며, 4xx(429 제외)는 영구 실패로 처리한다.

### 4.4 SerialBatchEventUploader: 직렬 배치 업로더

`src/cli/transports/SerialBatchEventUploader.ts`는 이벤트 전송의 핵심 프리미티브이다.

**설계 원칙:**

```
enqueue(events) → pending 버퍼 → drain() 루프 → send(batch) → 성공/실패
                    ↑                               |
                    +-------------------------------+ (실패 시 재큐잉)
```

- 동시에 최대 1개의 POST만 진행
- 진행 중 도착하는 이벤트는 다음 배치로 축적
- 실패 시 지수 백오프로 무한 재시도 (또는 `maxConsecutiveFailures` 도달 시 드랍)
- `flush()`는 큐가 비어있을 때까지 블로킹
- 백프레셔: `maxQueueSize` 도달 시 `enqueue()` 블로킹

**배치 크기 제어:**

```typescript
// src/cli/transports/SerialBatchEventUploader.ts
private takeBatch(): T[] {
  const { maxBatchSize, maxBatchBytes } = this.config
  if (maxBatchBytes === undefined) {
    return this.pending.splice(0, maxBatchSize)
  }
  // 바이트 수 기반 배치: 첫 아이템은 무조건 포함, 이후 누적 크기 체크
}
```

`maxBatchSize`(개수)와 `maxBatchBytes`(바이트) 두 가지 차원으로 배치를 제어한다. 직렬화 불가능한 아이템(BigInt, 순환 참조)은 자동 드랍하여 큐가 영원히 블로킹되는 것을 방지한다.

**RetryableError:**

```typescript
export class RetryableError extends Error {
  constructor(message: string, readonly retryAfterMs?: number) {
    super(message)
  }
}
```

서버의 429 응답에 포함된 `Retry-After`를 전달할 수 있으며, 지터를 추가하여 동일 rate limit를 공유하는 다수 세션의 thundering herd를 방지한다.

### 4.5 WorkerStateUploader: 상태 병합 업로더

`src/cli/transports/WorkerStateUploader.ts`는 `PUT /worker` 엔드포인트로 워커 상태와 메타데이터를 업로드한다.

**병합(Coalescing) 패턴:**

```
enqueue(patch1) → inflight=null → 즉시 전송
enqueue(patch2) → inflight=중 → pending에 병합
전송 완료 → pending 있으면 drain
```

- 최대 1개 in-flight + 1개 pending (자연 경계, 백프레셔 불필요)
- 새 호출은 기존 pending에 병합 (큐 크기 증가 없음)
- 실패 시 무한 재시도, 재시도 사이에 도착한 패치도 흡수

**병합 규칙:**

```typescript
// src/cli/transports/WorkerStateUploader.ts
function coalescePatches(
  base: Record<string, unknown>,
  overlay: Record<string, unknown>,
): Record<string, unknown> {
  // 최상위 키: 마지막 값 우선
  // external_metadata, internal_metadata: RFC 7396 머지 (한 레벨 깊이)
}
```

`external_metadata`와 `internal_metadata`는 RFC 7396(JSON Merge Patch) 규칙으로 한 레벨 깊이 머지된다. 나머지 최상위 키는 단순 덮어쓰기이다.

### 4.6 CCRClient

`src/cli/transports/ccrClient.ts`는 CCR v2의 워커 등록, 하트비트, 이벤트 업로드, 상태 관리를 통합하는 클라이언트이다.

```typescript
// src/cli/transports/ccrClient.ts
const DEFAULT_HEARTBEAT_INTERVAL_MS = 20_000 // 서버 TTL 60초, 20초 간격
const STREAM_EVENT_FLUSH_INTERVAL_MS = 100
const MAX_CONSECUTIVE_AUTH_FAILURES = 10
```

하트비트를 20초 간격으로 전송하여 서버의 60초 TTL 내에서 워커 생존을 증명한다. 연속 인증 실패가 10회(약 200초)에 도달하면 포기한다.

text_delta 이벤트는 100ms 창에서 동일 콘텐츠 블록의 델타를 통합하여, 각 전송 이벤트가 자체 포함적(self-contained) 스냅샷이 되도록 한다.

---

## 5. 인증 & 보안

### 5.1 JWT 갱신 스케줄러 (jwtUtils.ts)

`src/bridge/jwtUtils.ts`의 `createTokenRefreshScheduler()`는 세션 토큰이 만료되기 전에 선제적으로 갱신한다:

```typescript
// src/bridge/jwtUtils.ts
const TOKEN_REFRESH_BUFFER_MS = 5 * 60 * 1000   // 만료 5분 전
const FALLBACK_REFRESH_INTERVAL_MS = 30 * 60 * 1000 // 폴백: 30분
const MAX_REFRESH_FAILURES = 3
```

**동작 방식:**

1. `schedule(sessionId, token)` -- JWT의 `exp` 클레임을 디코딩하여 만료 5분 전에 타이머 설정
2. `scheduleFromExpiresIn(sessionId, expiresInSeconds)` -- 명시적 TTL 사용 (opaque JWT용)
3. 타이머 만료 시 `doRefresh()` 실행 -- `getAccessToken()`으로 OAuth 토큰 획득 후 `onRefresh` 콜백 호출
4. 갱신 성공 후 30분 후속 갱신 스케줄링 -- 장기 실행 세션 보호

**세대(Generation) 카운터:**

```typescript
const generations = new Map<string, number>()
```

`schedule()`과 `cancel()`이 세대 카운터를 증가시키며, 비동기 `doRefresh()`가 실행 중 세션이 취소/재스케줄되었는지 감지한다. 세대가 변경되었으면 고아 타이머를 방지하기 위해 즉시 반환한다.

**JWT 디코딩:**

```typescript
export function decodeJwtPayload(token: string): unknown | null {
  const jwt = token.startsWith('sk-ant-si-')
    ? token.slice('sk-ant-si-'.length)
    : token
  const parts = jwt.split('.')
  if (parts.length !== 3 || !parts[1]) return null
  return jsonParse(Buffer.from(parts[1], 'base64url').toString('utf8'))
}
```

`sk-ant-si-` 접두사(세션 인그레스 토큰 형식)를 자동 제거한 후 base64url로 페이로드를 디코딩한다. 서명 검증은 수행하지 않는다 (클라이언트 측 만료 추적 목적).

### 5.2 Trusted Device 토큰 (trustedDevice.ts)

`src/bridge/trustedDevice.ts`는 신뢰할 수 있는 디바이스 등록 및 토큰 관리를 담당한다.

**보안 계층:**

Bridge 세션은 서버에서 `SecurityTier=ELEVATED`로 설정된다. CLI 측 게이트 `tengu_sessions_elevated_auth_enforcement`와 서버 측 플래그가 이중으로 제어하여 단계적 롤아웃을 가능하게 한다.

**디바이스 등록:**

```typescript
// src/bridge/trustedDevice.ts
export async function enrollTrustedDevice(): Promise<void> {
  // POST /api/auth/trusted_devices
  // display_name: "Claude Code on <hostname> · <platform>"
  // 10분 이내의 account_session에서만 가능
}
```

디바이스 등록은 `POST /api/auth/trusted_devices`로 수행되며, 서버는 `account_session.created_at` < 10분 조건을 검증한다. 따라서 `/login` 직후에만 등록이 가능하다. 토큰은 90일 롤링 만료이며 키체인에 저장된다.

**메모이제이션:**

```typescript
const readStoredToken = memoize((): string | undefined => {
  const envToken = process.env.CLAUDE_TRUSTED_DEVICE_TOKEN
  if (envToken) return envToken
  return getSecureStorage().read()?.trustedDeviceToken
})
```

`secureStorage.read()`가 macOS `security` 서브프로세스를 스폰하므로(~40ms), 결과를 메모이제이션한다. `bridgeApi.ts`의 `getHeaders()`가 매 poll/heartbeat/ack마다 호출하므로 캐싱이 필수적이다. 단, GrowthBook 게이트는 라이브로 체크하여 게이트 플립이 즉시 반영된다.

### 5.3 Work Secret 디코딩 (workSecret.ts)

`src/bridge/workSecret.ts`의 `decodeWorkSecret()`은 서버가 작업 응답에 포함하는 base64url 인코딩된 비밀을 디코딩한다:

```typescript
// src/bridge/workSecret.ts
export type WorkSecret = {
  version: number
  session_ingress_token: string
  api_base_url: string
  sources: Array<{ type: string; git_info?: { ... } }>
  auth: Array<{ type: string; token: string }>
  claude_code_args?: Record<string, string> | null
  use_code_sessions?: boolean // CCR v2 선택자
}
```

`use_code_sessions` 필드가 서버 주도 CCR v2 전환을 제어한다. `buildSdkUrl()`은 로컬호스트 여부에 따라 `ws/wss` 프로토콜과 `v1/v2` 경로를 선택한다.

**워커 등록:**

```typescript
export async function registerWorker(
  sessionUrl: string, accessToken: string
): Promise<number> {
  const response = await axios.post(`${sessionUrl}/worker/register`, ...)
  // protojson은 int64를 문자열로 직렬화하므로 Number() 변환 필요
  const epoch = typeof raw === 'string' ? Number(raw) : raw
}
```

CCR v2에서 워커 등록은 `POST /worker/register`로 수행되며, 반환된 `worker_epoch`는 이후 모든 하트비트/상태/이벤트 요청에 포함되어야 한다.

---

## 6. Remote 시스템

### 6.1 RemoteSessionManager

`src/remote/RemoteSessionManager.ts`는 원격 CCR 세션의 WebSocket 구독, HTTP POST 메시지 전송, 권한 요청/응답 흐름을 조율한다.

```typescript
// src/remote/RemoteSessionManager.ts
export class RemoteSessionManager {
  private websocket: SessionsWebSocket | null = null
  private pendingPermissionRequests: Map<string, SDKControlPermissionRequest>

  connect(): void {
    this.websocket = new SessionsWebSocket(
      this.config.sessionId,
      this.config.orgUuid,
      this.config.getAccessToken,
      wsCallbacks,
    )
    void this.websocket.connect()
  }
}
```

수신 메시지는 타입 가드를 통해 분류된다:
- `SDKMessage`: 일반 메시지 -- `onMessage` 콜백으로 전달
- `control_request` (subtype: `can_use_tool`): 권한 요청 -- `onPermissionRequest` 콜백으로 전달
- `control_cancel_request`: 권한 취소 -- `onPermissionCancelled` 콜백으로 전달

`viewerOnly` 모드에서는 Ctrl+C/Escape가 인터럽트를 전송하지 않으며, 60초 재연결 타임아웃이 비활성화되고, 세션 제목 업데이트가 생략된다.

### 6.2 SessionsWebSocket 프로토콜

`src/remote/SessionsWebSocket.ts`는 CCR 세션 이벤트를 구독하는 WebSocket 클라이언트이다.

**연결 프로토콜:**

```
1. wss://api.anthropic.com/v1/sessions/ws/{sessionId}/subscribe?organization_uuid=...
2. Authorization: Bearer {accessToken} (헤더 인증)
3. 서버 → 클라이언트: SDKMessage 스트림
```

```typescript
// src/remote/SessionsWebSocket.ts
const RECONNECT_DELAY_MS = 2000
const MAX_RECONNECT_ATTEMPTS = 5
const PING_INTERVAL_MS = 30000
const MAX_SESSION_NOT_FOUND_RETRIES = 3
```

**재연결 정책:**

- 영구 닫기 코드(4003): 즉시 포기
- 4001 (session not found): 최대 3회 재시도 -- 컴팩션 중 일시적 발생 가능
- 기타: 최대 5회 재연결 시도 (2초 간격)

**컨트롤 메시지 전송:**

```typescript
sendControlResponse(response: SDKControlResponse): void {
  this.ws.send(jsonStringify(response))
}

sendControlRequest(request: SDKControlRequestInner): void {
  const controlRequest: SDKControlRequest = {
    type: 'control_request',
    request_id: randomUUID(),
    request,
  }
  this.ws.send(jsonStringify(controlRequest))
}
```

양방향 컨트롤 채널로 권한 응답, 인터럽트, 모델 변경 등을 전송할 수 있다.

---

## 7. Task 시스템

### 7.1 Task 타입 개요

`src/tasks/types.ts`에 정의된 Task 유니온 타입:

```typescript
// src/tasks/types.ts
export type TaskState =
  | LocalShellTaskState
  | LocalAgentTaskState
  | RemoteAgentTaskState
  | InProcessTeammateTaskState
  | LocalWorkflowTaskState
  | MonitorMcpTaskState
  | DreamTaskState
```

총 7종의 Task가 존재하며, 모두 `TaskStateBase`를 확장한다.

### 7.2 LocalAgentTask

`src/tasks/LocalAgentTask/LocalAgentTask.tsx`는 로컬에서 실행되는 에이전트 서브태스크이다.

```typescript
export type LocalAgentTaskState = TaskStateBase & {
  type: 'local_agent'
  // ToolActivity 추적
  // AgentProgress (toolUseCount, tokenCount, lastActivity)
}
```

**ProgressTracker:**

```typescript
export function createProgressTracker(): ProgressTracker {
  return {
    toolUseCount: 0,
    latestInputTokens: 0,      // 누적 입력 (API의 input_tokens는 턴별 누적)
    cumulativeOutputTokens: 0,  // 출력은 턴별 합산
    recentActivities: []        // 최대 5개 최근 활동
  }
}
```

Claude API의 `input_tokens`는 턴마다 이전 컨텍스트를 포함하므로 최신 값만 보존하고, `output_tokens`는 턴별로 합산한다.

### 7.3 RemoteAgentTask

`src/tasks/RemoteAgentTask/RemoteAgentTask.tsx`는 CCR에서 원격 실행되는 에이전트를 추적한다.

```typescript
export type RemoteAgentTaskState = TaskStateBase & {
  type: 'remote_agent'
  remoteTaskType: RemoteTaskType // 'remote-agent' | 'ultraplan' | 'ultrareview' | 'autofix-pr' | 'background-pr'
  sessionId: string
  command: string
  title: string
  todoList: TodoList
  log: SDKMessage[]
  isLongRunning?: boolean
  pollStartedAt: number
  isRemoteReview?: boolean
  reviewProgress?: { stage?: 'finding'|'verifying'|'synthesizing'; bugsFound: number; ... }
  ultraplanPhase?: Exclude<UltraplanPhase, 'running'>
}
```

5가지 원격 태스크 타입이 있으며, `RemoteTaskCompletionChecker`를 등록하여 외부 API(예: PR 상태)를 폴링할 수 있다.

### 7.4 LocalShellTask

`src/tasks/LocalShellTask/guards.ts`에 정의된 로컬 셸 명령 태스크:

```typescript
export type LocalShellTaskState = TaskStateBase & {
  type: 'local_bash'
  command: string
  result?: { code: number; interrupted: boolean }
  shellCommand: ShellCommand | null
  isBackgrounded: boolean
  agentId?: AgentId   // 스폰한 에이전트 ID (에이전트 종료 시 고아 태스크 정리)
  kind?: BashTaskKind // 'bash' | 'monitor'
}
```

`isBackgrounded` 플래그로 포그라운드/백그라운드 상태를 추적하며, `agentId`는 에이전트가 종료될 때 관련 셸 태스크를 정리하는 데 사용된다.

### 7.5 InProcessTeammateTask

`src/tasks/InProcessTeammateTask/types.ts`에 정의된 인프로세스 팀원 태스크:

```typescript
export type InProcessTeammateTaskState = TaskStateBase & {
  type: 'in_process_teammate'
  identity: TeammateIdentity // { agentId, agentName, teamName, planModeRequired, parentSessionId }
  prompt: string
  model?: string
  awaitingPlanApproval: boolean
  permissionMode: PermissionMode
  messages?: Message[]       // UI용 최대 50개 (TEAMMATE_MESSAGES_UI_CAP)
  pendingUserMessages: string[]
  isIdle: boolean
  shutdownRequested: boolean
}
```

메모리 관리가 중요한 이슈이다:

```typescript
// src/tasks/InProcessTeammateTask/types.ts
export const TEAMMATE_MESSAGES_UI_CAP = 50
// 분석 결과: 에이전트당 500+ 턴 세션에서 ~20MB RSS, 동시 에이전트당 ~125MB
// 한 세션에서 2분 내 292개 에이전트 실행 시 36.8GB 도달
```

`task.messages`는 UI 트랜스크립트 다이얼로그용으로만 50개까지 보관하며, 전체 대화는 로컬 `allMessages` 배열과 디스크 트랜스크립트에 저장된다.

### 7.6 DreamTask

`src/tasks/DreamTask/DreamTask.ts`에 정의된 자동 드림(메모리 통합) 태스크:

```typescript
export type DreamTaskState = TaskStateBase & {
  type: 'dream'
  phase: DreamPhase          // 'starting' | 'updating'
  sessionsReviewing: number
  filesTouched: string[]     // Edit/Write 도구 사용에서 관찰된 경로 (불완전)
  turns: DreamTurn[]         // 최대 30턴
  priorMtime: number         // kill 시 lock mtime 되돌리기용
}
```

Dream 에이전트 자체는 4단계(orient/gather/consolidate/prune)로 구성되지만, Task UI에서는 첫 Edit/Write 도구 사용 시 'starting'에서 'updating'으로만 전환한다.

### 7.7 Task 상태 머신

모든 Task는 공통 상태 전이를 따른다:

```
pending → running → completed
                  → failed
                  → killed (외부 중지)
```

`isBackgroundTask()` 함수는 상태가 `running` 또는 `pending`이고 `isBackgrounded`가 `true`(또는 미설정)인 태스크만 백그라운드 인디케이터에 표시한다.

---

## 8. Coordinator (멀티에이전트 조정)

`src/coordinator/coordinatorMode.ts`는 멀티에이전트 조정 모드를 관리한다.

### 8.1 코디네이터 모드 활성화

```typescript
// src/coordinator/coordinatorMode.ts
export function isCoordinatorMode(): boolean {
  if (feature('COORDINATOR_MODE')) {
    return isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)
  }
  return false
}
```

`CLAUDE_CODE_COORDINATOR_MODE` 환경 변수와 `COORDINATOR_MODE` 번들 피처 플래그의 조합으로 활성화된다.

### 8.2 세션 모드 매칭

```typescript
export function matchSessionMode(
  sessionMode: 'coordinator' | 'normal' | undefined,
): string | undefined {
```

세션 재개 시 저장된 모드와 현재 모드가 불일치하면 환경 변수를 자동 전환한다. `isCoordinatorMode()`는 라이브로 환경 변수를 읽으므로 캐싱 문제가 없다.

### 8.3 코디네이터 역할

코디네이터 시스템 프롬프트는 다음 핵심 도구를 정의한다:

- **Agent**: 워커 스폰 (병렬 실행 권장)
- **SendMessage**: 기존 워커에 후속 메시지 전달
- **TaskStop**: 잘못된 방향의 워커 중지

워커 결과는 `<task-notification>` XML 형태로 사용자 역할 메시지로 도착하며, 코디네이터는 결과를 종합하여 후속 지시를 생성한다.

**작업 흐름 4단계:**

| 단계 | 수행자 | 목적 |
|------|--------|------|
| 리서치 | 워커 (병렬) | 코드베이스 조사, 파일 탐색, 문제 이해 |
| 종합 | 코디네이터 | 결과 분석, 구현 스펙 작성 |
| 구현 | 워커 | 스펙에 따라 변경, 커밋 |
| 검증 | 워커 | 변경사항 테스트 |

동시성 관리 원칙:
- 읽기 전용 태스크(리서치): 자유롭게 병렬 실행
- 쓰기 태스크(구현): 파일 세트당 하나씩 직렬
- 검증: 다른 파일 영역에서 구현과 병렬 가능

---

## 9. 성능 최적화

### 9.1 GrowthBook 동적 폴링 튜닝

`src/bridge/pollConfig.ts`는 GrowthBook 피처 플래그 `tengu_bridge_poll_interval_config`에서 폴링 간격을 동적으로 가져온다:

```typescript
// src/bridge/pollConfig.ts
export function getPollIntervalConfig(): PollIntervalConfig {
  const raw = getFeatureValue_CACHED_WITH_REFRESH<unknown>(
    'tengu_bridge_poll_interval_config',
    DEFAULT_POLL_CONFIG,
    5 * 60 * 1000, // 5분 갱신 간격
  )
  const parsed = pollIntervalConfigSchema().safeParse(raw)
  return parsed.success ? parsed.data : DEFAULT_POLL_CONFIG
}
```

Zod 스키마로 유효성을 검증하며, 잘못된 설정 시 전체 기본값으로 폴백한다.

### 9.2 기본 폴링 간격

```typescript
// src/bridge/pollConfigDefaults.ts
const POLL_INTERVAL_MS_NOT_AT_CAPACITY = 2000      // 작업 대기 중: 2초
const POLL_INTERVAL_MS_AT_CAPACITY = 600_000        // 용량 초과: 10분
```

**not_at_capacity (2초)**: 사용자가 "연결 중..." 상태를 보는 시간을 최소화한다.

**at_capacity (10분)**: 서버의 `BRIDGE_LAST_POLL_TTL`(4시간 Redis 키 만료)에 24배 여유를 두면서, 서버 주도 토큰 교체 재디스패치를 한 폴링 사이클 내에 감지한다.

**0 vs >= 100 규칙**: 0은 "비활성화", 100 이상만 유효한 간격. 1~99는 거부하여 단위 혼동(초를 ms로 착각)을 방지한다.

**at-capacity liveness 보장**:

```typescript
// 스키마의 refine 규칙
cfg.non_exclusive_heartbeat_interval_ms > 0 ||
cfg.poll_interval_ms_at_capacity > 0
```

하트비트와 at-capacity 폴링 모두 0이면 아무 sleep 없이 HTTP 왕복 속도로 `/poll`을 호출하게 되므로, 최소 하나는 활성화되어야 한다.

### 9.3 배치 크기 및 타임아웃 설정

| 매개변수 | 값 | 위치 |
|---------|-----|------|
| HybridTransport 배치 플러시 | 100ms | `HybridTransport.ts` |
| HybridTransport POST 타임아웃 | 15초 | `HybridTransport.ts` |
| HybridTransport 종료 그레이스 | 3초 | `HybridTransport.ts` |
| SSE POST 기본 지연 | 500ms | `SSETransport.ts` |
| SSE POST 최대 지연 | 8초 | `SSETransport.ts` |
| SSE POST 최대 재시도 | 10회 | `SSETransport.ts` |
| SSE 재연결 기본 지연 | 1초 | `SSETransport.ts` |
| SSE 재연결 최대 지연 | 30초 | `SSETransport.ts` |
| SSE 재연결 포기 | 10분 | `SSETransport.ts` |
| SSE Liveness 타임아웃 | 45초 | `SSETransport.ts` |
| WS Ping 간격 | 10초 | `WebSocketTransport.ts` |
| WS Keepalive 간격 | 5분 | `WebSocketTransport.ts` |
| WS 재연결 포기 | 10분 | `WebSocketTransport.ts` |
| WS 수면 감지 임계 | 60초 | `WebSocketTransport.ts` |
| CCR 하트비트 간격 | 20초 | `ccrClient.ts` |
| CCR 스트림 이벤트 플러시 | 100ms | `ccrClient.ts` |
| Bridge API 타임아웃 | 10~15초 | `bridgeApi.ts` |
| 작업 재청구 임계 | 5초 | `pollConfigDefaults.ts` |
| 세션 keepalive (v2) | 2분 | `pollConfigDefaults.ts` |
| JWT 갱신 버퍼 | 5분 | `jwtUtils.ts` |
| JWT 폴백 갱신 간격 | 30분 | `jwtUtils.ts` |
| JWT 최대 갱신 실패 | 3회 | `jwtUtils.ts` |

### 9.4 재시도 정책 요약

**Bridge API (bridgeApi.ts):**
- 401: OAuth 토큰 갱신 후 1회 재시도
- 403/404/410: 즉시 `BridgeFatalError` (재시도 없음)
- 429: 일반 에러 (재시도 가능, 폴링 빈도 조절 필요)

**HybridTransport POST:**
- 2xx: 성공
- 4xx (429 제외): 영구 실패, 드랍
- 429/5xx: SerialBatchEventUploader의 지수 백오프로 재시도

**SSETransport POST:**
- 최대 10회 재시도, 500ms~8초 지수 백오프
- 4xx (429 제외): 영구 실패

**WebSocketTransport 재연결:**
- 1초~30초 지수 백오프 + 25% 지터
- 10분 시간 예산
- 시스템 수면 후 예산 리셋

**SerialBatchEventUploader:**
- 무한 재시도 (기본) 또는 `maxConsecutiveFailures` 후 드랍
- 서버 `Retry-After` 헌팅 + 지터 (thundering herd 방지)

### 9.5 백프레셔 메커니즘

```typescript
// SerialBatchEventUploader
while (this.pending.length + items.length > this.config.maxQueueSize && !this.closed) {
  await new Promise<void>(resolve => {
    this.backpressureResolvers.push(resolve)
  })
}
```

큐가 `maxQueueSize`에 도달하면 `enqueue()`가 블로킹되어, 호출자에게 자연스러운 백프레셔를 제공한다. 단, 브릿지 모드에서는 `void transport.write()`로 호출하므로 실질적 백프레셔가 작동하지 않으며, `maxQueueSize: 100_000`의 높은 값이 메모리 한계 역할만 한다.

WorkerStateUploader는 자연적으로 2슬롯(1 in-flight + 1 pending)으로 제한되므로 별도 백프레셔가 불필요하다.

---

## 10. 아키텍처 결론

Claude Code의 Bridge & Remote 시스템은 다음 설계 원칙을 따른다:

1. **점진적 진화**: Env-Based에서 Env-Less로의 전환이 GrowthBook 게이트로 제어되며, 두 경로가 공존한다.

2. **방어적 프로그래밍**: ID 검증(`SAFE_ID_PATTERN`), 경로 순회 방지(`safeFilenameId`), JWT 디코딩 에러 처리 등 보안 검증이 곳곳에 적용되어 있다.

3. **관측 가능성(Observability)**: `logForDebugging`, `logForDiagnosticsNoPII`, `logEvent` 3단계 로깅으로 디버그/진단/분석 목적을 분리한다.

4. **복원력(Resilience)**: 시스템 수면 감지, 다단계 재연결 전략, 세대 카운터 기반 고아 타이머 방지 등 네트워크 불안정성에 대한 광범위한 방어 메커니즘이 존재한다.

5. **성능 튜닝의 외부화**: GrowthBook을 통해 폴링 간격, 하트비트 주기 등을 코드 배포 없이 운영 중 조정할 수 있다.

6. **의존성 격리**: `trustedDevice.ts`의 lazy require, `createBridgeApiClient`의 의존성 주입 등으로 ~1300개 모듈의 전이적 의존성을 필요한 곳에서만 로드한다.

---

## 11. 전송 계층 심층 분석 (보충)

### 11.1 전송 계층 선택 로직

`src/cli/transports/transportUtils.ts`의 `getTransportForUrl()`이 환경 변수에 따라 전송 계층을 선택한다:

```typescript
// src/cli/transports/transportUtils.ts
export function getTransportForUrl(
  url: URL,
  headers: Record<string, string> = {},
  sessionId?: string,
  refreshHeaders?: () => Record<string, string>,
): Transport {
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_CCR_V2)) {
    // v2: SSE for reads, HTTP POST for writes
    const sseUrl = new URL(url.href)
    if (sseUrl.protocol === 'wss:') sseUrl.protocol = 'https:'
    else if (sseUrl.protocol === 'ws:') sseUrl.protocol = 'http:'
    sseUrl.pathname =
      sseUrl.pathname.replace(/\/$/, '') + '/worker/events/stream'
    return new SSETransport(sseUrl, headers, sessionId, refreshHeaders)
  }

  if (url.protocol === 'ws:' || url.protocol === 'wss:') {
    if (isEnvTruthy(process.env.CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2)) {
      return new HybridTransport(url, headers, sessionId, refreshHeaders)
    }
    return new WebSocketTransport(url, headers, sessionId, refreshHeaders)
  }
  throw new Error(`Unsupported protocol: ${url.protocol}`)
}
```

**선택 우선순위:**

| 우선순위 | 환경 변수 | 전송 계층 | 읽기 | 쓰기 |
|---------|-----------|-----------|------|------|
| 1 | `CLAUDE_CODE_USE_CCR_V2=1` | SSETransport | SSE | HTTP POST |
| 2 | `CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2=1` | HybridTransport | WebSocket | HTTP POST |
| 3 | (기본) | WebSocketTransport | WebSocket | WebSocket |

CCR v2에서는 `--sdk-url`(세션 URL)에 `/worker/events/stream`을 붙여 SSE 스트림 URL을 도출한다. `wss:` 프로토콜은 `https:`로 변환된다.

### 11.2 SSETransport 프레임 파서 상세

`parseSSEFrames()`는 SSE 사양(W3C EventSource)을 엄격히 준수하는 증분 파서이다:

```typescript
// src/cli/transports/SSETransport.ts
export function parseSSEFrames(buffer: string): {
  frames: SSEFrame[]
  remaining: string
} {
  const frames: SSEFrame[] = []
  let pos = 0

  // 이중 개행(\n\n)으로 프레임 경계 탐지
  let idx: number
  while ((idx = buffer.indexOf('\n\n', pos)) !== -1) {
    const rawFrame = buffer.slice(pos, idx)
    pos = idx + 2

    if (!rawFrame.trim()) continue  // 빈 프레임 스킵

    const frame: SSEFrame = {}
    let isComment = false

    for (const line of rawFrame.split('\n')) {
      if (line.startsWith(':')) {
        isComment = true  // SSE 주석 (예: `:keepalive`)
        continue
      }

      const colonIdx = line.indexOf(':')
      if (colonIdx === -1) continue

      const field = line.slice(0, colonIdx)
      // SSE 사양: 콜론 뒤 첫 공백 1개 제거
      const value =
        line[colonIdx + 1] === ' '
          ? line.slice(colonIdx + 2)
          : line.slice(colonIdx + 1)

      switch (field) {
        case 'event': frame.event = value; break
        case 'id':    frame.id = value;    break
        case 'data':
          // SSE 사양: 다중 data: 라인은 \n으로 연결
          frame.data = frame.data ? frame.data + '\n' + value : value
          break
      }
    }

    // data가 있거나 주석만 있는 프레임(liveness 리셋용)도 발행
    if (frame.data || isComment) {
      frames.push(frame)
    }
  }

  return { frames, remaining: buffer.slice(pos) }
}
```

**핵심 설계 결정:**

1. **주석 프레임도 발행**: `isComment`만 `true`인 프레임도 배열에 포함되어 `resetLivenessTimer()`를 트리거한다. 서버의 `:keepalive` 주석이 연결 생존 증명 역할을 한다.

2. **증분 파싱**: `remaining`으로 불완전한 버퍼를 다음 청크까지 보존한다. `TextDecoder`의 `{ stream: true }` 옵션과 결합하여 UTF-8 멀티바이트 경계에서의 손상을 방지한다.

3. **성능 최적화**: `STREAM_DECODE_OPTS`와 `alwaysValidStatus`를 모듈 수준에서 호이스팅하여 프레임/요청 단위 클로저 할당을 방지한다.

**시퀀스 번호 중복 감지 및 정리:**

```typescript
// src/cli/transports/SSETransport.ts -- readStream() 내부
if (this.seenSequenceNums.has(seqNum)) {
  logForDebugging(`SSETransport: DUPLICATE frame seq=${seqNum}`)
} else {
  this.seenSequenceNums.add(seqNum)
  // 1000개 초과 시 정리: lastSequenceNum - 200 미만은 제거
  if (this.seenSequenceNums.size > 1000) {
    const threshold = this.lastSequenceNum - 200
    for (const s of this.seenSequenceNums) {
      if (s < threshold) this.seenSequenceNums.delete(s)
    }
  }
}
```

`seenSequenceNums` Set은 무한 증가를 방지하기 위해 1000개 초과 시 고수위(high-water mark)에서 200 이내의 최근 번호만 유지한다. 재연결 시 서버가 재개 지점 근처에서 중복 전송할 수 있으므로, 이 창이 중복 감지에 충분하다.

**SSE URL에서 POST URL로의 변환:**

```typescript
// src/cli/transports/SSETransport.ts
function convertSSEUrlToPostUrl(sseUrl: URL): string {
  let pathname = sseUrl.pathname
  // /stream 접미사 제거 → POST 이벤트 엔드포인트
  if (pathname.endsWith('/stream')) {
    pathname = pathname.slice(0, -'/stream'.length)
  }
  return `${sseUrl.protocol}//${sseUrl.host}${pathname}`
}
```

```
SSE 읽기: https://api.example.com/v2/session_ingress/session/<id>/events/stream
POST 쓰기: https://api.example.com/v2/session_ingress/session/<id>/events
```

### 11.3 SSETransport 초기 시퀀스 번호 시딩

전송 계층을 교체할 때(예: `replBridge`의 `onWorkReceived`) 이전 인스턴스의 고수위를 새 인스턴스에 전달한다:

```typescript
// src/cli/transports/SSETransport.ts -- 생성자
if (initialSequenceNum !== undefined && initialSequenceNum > 0) {
  this.lastSequenceNum = initialSequenceNum
}
```

이렇게 하지 않으면 새 SSETransport가 항상 시퀀스 0부터 재생을 요청하여 전체 세션 히스토리를 다시 수신하게 된다. `getLastSequenceNum()` 메서드로 현재 고수위를 외부에서 읽을 수 있다.

### 11.4 SerialBatchEventUploader 백프레셔 심층 분석

**큐가 가득 찼을 때의 블로킹 패턴:**

```typescript
// src/cli/transports/SerialBatchEventUploader.ts
async enqueue(events: T | T[]): Promise<void> {
  if (this.closed) return
  const items = Array.isArray(events) ? events : [events]
  if (items.length === 0) return

  // 백프레셔: 공간이 생길 때까지 대기
  while (
    this.pending.length + items.length > this.config.maxQueueSize &&
    !this.closed
  ) {
    await new Promise<void>(resolve => {
      this.backpressureResolvers.push(resolve)
    })
  }

  if (this.closed) return
  this.pending.push(...items)
  void this.drain()
}
```

`enqueue()`는 큐가 `maxQueueSize`를 초과하면 Promise로 블로킹된다. `drain()` 루프가 배치를 성공적으로 전송하면 `releaseBackpressure()`가 대기 중인 resolver를 해제한다.

**배치 크기 이중 차원 제어:**

```typescript
// src/cli/transports/SerialBatchEventUploader.ts
private takeBatch(): T[] {
  const { maxBatchSize, maxBatchBytes } = this.config
  if (maxBatchBytes === undefined) {
    return this.pending.splice(0, maxBatchSize)
  }
  let bytes = 0
  let count = 0
  while (count < this.pending.length && count < maxBatchSize) {
    let itemBytes: number
    try {
      itemBytes = Buffer.byteLength(jsonStringify(this.pending[count]))
    } catch {
      // 직렬화 불가 아이템(BigInt, 순환 참조) → 즉시 드랍
      this.pending.splice(count, 1)
      continue
    }
    if (count > 0 && bytes + itemBytes > maxBatchBytes) break
    bytes += itemBytes
    count++
  }
  return this.pending.splice(0, count)
}
```

핵심 규칙:
- **첫 번째 아이템은 무조건 포함** (`count > 0` 조건): 단일 거대 이벤트도 전송 가능
- **직렬화 불가 아이템 자동 드랍**: `JSON.stringify` 실패 시 해당 아이템을 제거하여 큐 중독(poisoning) 방지
- **바이트 한도 미지정 시**: 순수 개수 기반 배칭 (성능 최적화)

**실패 시 재큐잉 최적화:**

```typescript
// 실패 경로: concat로 앞에 재삽입 (O(n) vs unshift의 O(n*batch.length))
this.pending = batch.concat(this.pending)
```

`unshift(...batch)`는 기존 아이템을 `batch.length`번 이동시키지만, `concat`은 한 번의 배열 할당으로 완료된다.

**RetryableError와 서버 지시 지연:**

```typescript
// src/cli/transports/SerialBatchEventUploader.ts
private retryDelay(failures: number, retryAfterMs?: number): number {
  const jitter = Math.random() * this.config.jitterMs
  if (retryAfterMs !== undefined) {
    // 서버의 Retry-After를 [baseDelayMs, maxDelayMs]로 클램프 후 지터 추가
    const clamped = Math.max(
      this.config.baseDelayMs,
      Math.min(retryAfterMs, this.config.maxDelayMs),
    )
    return clamped + jitter
  }
  // 지수 백오프: baseDelayMs * 2^(failures-1), maxDelayMs로 클램프
  const exponential = Math.min(
    this.config.baseDelayMs * 2 ** (failures - 1),
    this.config.maxDelayMs,
  )
  return exponential + jitter
}
```

서버의 `Retry-After`를 무조건 신뢰하지 않고 클램프한다. 잘못된 서버가 0ms나 매우 긴 값을 보내도 `[baseDelayMs, maxDelayMs]` 범위 내로 제한된다. 지터는 동일 rate limit를 공유하는 다수 세션의 thundering herd를 방지한다.

### 11.5 WorkerStateUploader 코얼레싱 상세

**자연 2슬롯 경계:**

```typescript
// src/cli/transports/WorkerStateUploader.ts
enqueue(patch: Record<string, unknown>): void {
  if (this.closed) return
  this.pending = this.pending ? coalescePatches(this.pending, patch) : patch
  void this.drain()
}

private async drain(): Promise<void> {
  if (this.inflight || this.closed) return
  if (!this.pending) return

  const payload = this.pending
  this.pending = null

  this.inflight = this.sendWithRetry(payload).then(() => {
    this.inflight = null
    if (this.pending && !this.closed) {
      void this.drain()
    }
  })
}
```

in-flight 중 새 호출은 기존 `pending`에 병합되므로 큐 크기가 절대 2를 초과하지 않는다. 이 자연 경계 덕분에 별도 백프레셔 메커니즘이 불필요하다.

**재시도 중 패치 흡수:**

```typescript
// src/cli/transports/WorkerStateUploader.ts
private async sendWithRetry(payload: Record<string, unknown>): Promise<void> {
  let current = payload
  let failures = 0
  while (!this.closed) {
    const ok = await this.config.send(current)
    if (ok) return

    failures++
    await sleep(this.retryDelay(failures))

    // 재시도 대기 중 도착한 패치 흡수
    if (this.pending && !this.closed) {
      current = coalescePatches(current, this.pending)
      this.pending = null
    }
  }
}
```

재시도 사이에 도착한 패치를 흡수하여 실패 후 성공 시 최신 상태를 반영한다. 오래된 상태만 보내는 것을 방지한다.

**RFC 7396 병합 규칙:**

```typescript
// src/cli/transports/WorkerStateUploader.ts
function coalescePatches(
  base: Record<string, unknown>,
  overlay: Record<string, unknown>,
): Record<string, unknown> {
  const merged = { ...base }
  for (const [key, value] of Object.entries(overlay)) {
    if (
      (key === 'external_metadata' || key === 'internal_metadata') &&
      merged[key] && typeof merged[key] === 'object' &&
      typeof value === 'object' && value !== null
    ) {
      // RFC 7396: overlay 키가 우선, null 값은 서버 측 삭제용으로 보존
      merged[key] = {
        ...(merged[key] as Record<string, unknown>),
        ...(value as Record<string, unknown>),
      }
    } else {
      merged[key] = value  // 최상위 키: 마지막 값 우선
    }
  }
  return merged
}
```

| 키 유형 | 병합 규칙 | 예시 |
|---------|-----------|------|
| 최상위 (`worker_status`) | 마지막 값 덮어쓰기 | `{status: 'idle'}` + `{status: 'busy'}` → `{status: 'busy'}` |
| `external_metadata` | RFC 7396 한 레벨 머지 | `{ext: {a:1, b:2}}` + `{ext: {b:3, c:4}}` → `{ext: {a:1, b:3, c:4}}` |
| `internal_metadata` | RFC 7396 한 레벨 머지 | `null` 값은 서버 측 삭제 시그널로 보존 |

---

## 12. Task 시스템 보충: LocalWorkflowTask 및 MonitorMcpTask

### 12.1 LocalWorkflowTask

`src/tasks/LocalWorkflowTask/LocalWorkflowTask.ts`는 `WORKFLOW_SCRIPTS` 번들 피처 게이트 뒤에 있는 로컬 워크플로우 태스크이다.

```typescript
// src/tasks.ts -- 동적 로딩
const LocalWorkflowTask: Task | null = feature('WORKFLOW_SCRIPTS')
  ? require('./tasks/LocalWorkflowTask/LocalWorkflowTask.js').LocalWorkflowTask
  : null
```

**특성:**
- `type: 'local_workflow'` 식별자 사용
- `WORKFLOW_SCRIPTS` 번들 피처로 게이트되어 외부 빌드에서는 ~1.3K 라인이 완전히 제거됨
- 워크플로우 에이전트별 skip/retry 기능 지원 (`skipWorkflowAgent`, `retryWorkflowAgent`)
- `emitTaskProgress()`를 통해 SDK `task_progress` 이벤트 발행
- 풋터 필에서 `1 background workflow` / `N background workflows`로 표시

```typescript
// src/tasks/pillLabel.ts
case 'local_workflow':
  return n === 1 ? '1 background workflow' : `${n} background workflows`
```

### 12.2 MonitorMcpTask

`src/tasks/MonitorMcpTask/MonitorMcpTask.ts`는 `MONITOR_TOOL` 번들 피처 게이트 뒤에 있는 MCP 모니터링 태스크이다.

```typescript
// src/tasks.ts -- 동적 로딩
const MonitorMcpTask: Task | null = feature('MONITOR_TOOL')
  ? require('./tasks/MonitorMcpTask/MonitorMcpTask.js').MonitorMcpTask
  : null
```

**특성:**
- `type: 'monitor_mcp'` 식별자 사용
- `MONITOR_TOOL` 번들 피처로 게이트
- `killMonitorMcp()` 함수로 종료
- LocalShellTask와 유사하게 `kind?: BashTaskKind`에서 `'monitor'` 변형으로 UI 표시
- 풋터 필에서 `1 monitor` / `N monitors`로 표시

```typescript
// src/tasks/pillLabel.ts
case 'monitor_mcp':
  return n === 1 ? '1 monitor' : `${n} monitors`
```

### 12.3 Task 등록 레지스트리

```typescript
// src/tasks.ts
export function getAllTasks(): Task[] {
  const tasks: Task[] = [
    LocalShellTask,      // 항상 포함
    LocalAgentTask,      // 항상 포함
    RemoteAgentTask,     // 항상 포함
    DreamTask,           // 항상 포함
  ]
  if (LocalWorkflowTask) tasks.push(LocalWorkflowTask)  // 피처 게이트
  if (MonitorMcpTask) tasks.push(MonitorMcpTask)         // 피처 게이트
  return tasks
}

export function getTaskByType(type: TaskType): Task | undefined {
  return getAllTasks().find(t => t.type === type)
}
```

`getAllTasks()`는 `tools.ts`의 패턴을 미러링한다. 인라인 배열을 반환하여 최상위 `const`에서의 순환 의존성 문제를 회피한다.

### 12.4 Task 종료 통합 (stopTask.ts)

모든 태스크 유형에 대해 통합된 종료 로직이 존재한다:

```typescript
// src/tasks/stopTask.ts
export async function stopTask(
  taskId: string,
  context: StopTaskContext,
): Promise<StopTaskResult> {
  const task = appState.tasks?.[taskId] as TaskStateBase | undefined

  if (!task) throw new StopTaskError('...', 'not_found')
  if (task.status !== 'running') throw new StopTaskError('...', 'not_running')

  const taskImpl = getTaskByType(task.type)
  if (!taskImpl) throw new StopTaskError('...', 'unsupported_type')

  await taskImpl.kill(taskId, setAppState)

  // Bash 태스크: exit code 137 알림 억제 (노이즈)
  // Agent 태스크: 부분 결과가 포함된 알림은 유지
  if (isLocalShellTask(task)) {
    // notified = true로 마킹하여 XML 알림 억제
    // 대신 SDK event를 직접 발행
    emitTaskTerminatedSdk(taskId, 'stopped', { ... })
  }
}
```

**에러 코드 체계:**
- `not_found`: 태스크 ID가 존재하지 않음
- `not_running`: 태스크가 이미 완료/실패/종료 상태
- `unsupported_type`: 태스크 유형에 대한 구현체 없음

### 12.5 7종 Task 요약표

| Task 타입 | type 식별자 | 실행 위치 | 번들 게이트 | 주요 기능 |
|-----------|------------|----------|------------|----------|
| LocalShellTask | `local_bash` | 로컬 프로세스 | 없음 | 셸 명령 실행, 포/백그라운드 전환, `kind: 'monitor'` 변형 |
| LocalAgentTask | `local_agent` | 로컬 프로세스 | 없음 | 에이전트 서브태스크, ProgressTracker, 메시지 큐, 패널/필 이중 표시 |
| RemoteAgentTask | `remote_agent` | CCR 클라우드 | 없음 | 5종 원격 타입, 세션 폴링, Ultraplan 단계 추적, 완료 체커 등록 |
| InProcessTeammateTask | `in_process_teammate` | 로컬 인프로세스 | 없음 | 팀 기반 멀티에이전트, 50개 메시지 캡, 계획 모드 승인, 권한 독립 관리 |
| DreamTask | `dream` | 로컬 포크 | 없음 | 자동 메모리 통합, 4단계(orient/gather/consolidate/prune), 30턴 제한 |
| LocalWorkflowTask | `local_workflow` | 로컬 프로세스 | `WORKFLOW_SCRIPTS` | 백그라운드 워크플로우, skip/retry 지원 |
| MonitorMcpTask | `monitor_mcp` | 로컬 프로세스 | `MONITOR_TOOL` | MCP 서버 모니터링 |

---

## 13. 서버/직접 연결 모드 (DirectConnect)

### 13.1 DirectConnectSessionManager

`src/server/directConnectManager.ts`는 WebSocket을 통해 로컬 서버 모드에서 세션에 직접 연결하는 매니저이다. CCR 클라우드를 거치지 않고 로컬 Claude Code 프로세스와 직접 통신한다.

```typescript
// src/server/directConnectManager.ts
export type DirectConnectConfig = {
  serverUrl: string
  sessionId: string
  wsUrl: string
  authToken?: string
}

export type DirectConnectCallbacks = {
  onMessage: (message: SDKMessage) => void
  onPermissionRequest: (
    request: SDKControlPermissionRequest,
    requestId: string,
  ) => void
  onConnected?: () => void
  onDisconnected?: () => void
  onError?: (error: Error) => void
}
```

### 13.2 WebSocket 연결 및 메시지 파싱

```typescript
// src/server/directConnectManager.ts
export class DirectConnectSessionManager {
  private ws: WebSocket | null = null

  connect(): void {
    const headers: Record<string, string> = {}
    if (this.config.authToken) {
      headers['authorization'] = `Bearer ${this.config.authToken}`
    }
    // Bun의 WebSocket은 headers 옵션을 지원하지만 DOM 타이핑은 미지원
    this.ws = new WebSocket(this.config.wsUrl, {
      headers,
    } as unknown as string[])

    this.ws.addEventListener('message', event => {
      const data = typeof event.data === 'string' ? event.data : ''
      const lines = data.split('\n').filter((l: string) => l.trim())

      for (const line of lines) {
        let raw: unknown
        try { raw = jsonParse(line) } catch { continue }

        if (!isStdoutMessage(raw)) continue
        const parsed = raw

        // 컨트롤 요청 (권한 요청) 처리
        if (parsed.type === 'control_request') {
          if (parsed.request.subtype === 'can_use_tool') {
            this.callbacks.onPermissionRequest(parsed.request, parsed.request_id)
          } else {
            // 미인식 서브타입 → 에러 응답 (서버 대기 방지)
            this.sendErrorResponse(parsed.request_id, `Unsupported: ${parsed.request.subtype}`)
          }
          continue
        }

        // 필터링: 내부 전용 메시지 타입 제외
        if (
          parsed.type !== 'control_response' &&
          parsed.type !== 'keep_alive' &&
          parsed.type !== 'control_cancel_request' &&
          parsed.type !== 'streamlined_text' &&
          parsed.type !== 'streamlined_tool_use_summary' &&
          !(parsed.type === 'system' && parsed.subtype === 'post_turn_summary')
        ) {
          this.callbacks.onMessage(parsed)
        }
      }
    })
  }
}
```

**메시지 필터링 규칙:**

| 메시지 타입 | 처리 방식 |
|------------|----------|
| `control_request` (subtype: `can_use_tool`) | `onPermissionRequest` 콜백으로 전달 |
| `control_request` (기타 subtype) | 에러 응답 전송 (서버 행 방지) |
| `control_response` | 무시 (내부 전용) |
| `keep_alive` | 무시 (연결 유지용) |
| `control_cancel_request` | 무시 |
| `streamlined_text` | 무시 (스트리밍 UI용) |
| `streamlined_tool_use_summary` | 무시 |
| `system` + `post_turn_summary` | 무시 |
| 나머지 (`assistant`, `result`, 등) | `onMessage` 콜백으로 전달 |

### 13.3 양방향 통신

**메시지 전송 (사용자 → 에이전트):**

```typescript
// src/server/directConnectManager.ts
sendMessage(content: RemoteMessageContent): boolean {
  if (!this.ws || this.ws.readyState !== WebSocket.OPEN) return false

  // --input-format stream-json이 기대하는 SDKUserMessage 형식
  const message = jsonStringify({
    type: 'user',
    message: { role: 'user', content: content },
    parent_tool_use_id: null,
    session_id: '',
  })
  this.ws.send(message)
  return true
}
```

**권한 응답 전송:**

```typescript
respondToPermissionRequest(requestId: string, result: RemotePermissionResponse): void {
  // StructuredIO가 기대하는 SDKControlResponse 형식
  const response = jsonStringify({
    type: 'control_response',
    response: {
      subtype: 'success',
      request_id: requestId,
      response: {
        behavior: result.behavior,
        ...(result.behavior === 'allow'
          ? { updatedInput: result.updatedInput }
          : { message: result.message }),
      },
    },
  })
  this.ws.send(response)
}
```

**인터럽트 전송 (작업 취소):**

```typescript
sendInterrupt(): void {
  const request = jsonStringify({
    type: 'control_request',
    request_id: crypto.randomUUID(),
    request: { subtype: 'interrupt' },
  })
  this.ws.send(request)
}
```

### 13.4 DirectConnect vs RemoteSessionManager 비교

| 특성 | DirectConnect | RemoteSessionManager |
|------|---------------|---------------------|
| 연결 대상 | 로컬 서버 | CCR 클라우드 |
| 프로토콜 | WebSocket (직접) | WebSocket (CCR 구독) |
| 인증 | Bearer 토큰 (선택) | OAuth 액세스 토큰 |
| 재연결 | 없음 (간단한 연결) | 최대 5회, 2초 간격 |
| 메시지 파싱 | NDJSON (줄 단위) | JSON 단일 메시지 |
| Ping/Pong | 없음 | 30초 간격 |
| viewerOnly 모드 | 없음 | 지원 |

---

## 14. 확장 성능 파라미터 표

### 14.1 전송 계층 타이머

| 매개변수 | 값 | 모듈 | 목적 |
|---------|-----|------|------|
| WS Ping 간격 | 10초 | `WebSocketTransport.ts` | 연결 생존 확인 |
| WS Keepalive 데이터 프레임 | 5분 | `WebSocketTransport.ts` | 프록시 유휴 타이머 리셋 |
| WS 수면 감지 임계 | 60초 | `WebSocketTransport.ts` | 시스템 수면 후 즉시 재연결 |
| WS 재연결 기본 지연 | 1초 | `WebSocketTransport.ts` | 지수 백오프 시작점 |
| WS 재연결 최대 지연 | 30초 | `WebSocketTransport.ts` | 지수 백오프 상한 |
| WS 재연결 시간 예산 | 10분 | `WebSocketTransport.ts` | 포기 임계 |
| WS 메시지 버퍼 크기 | 1000개 | `WebSocketTransport.ts` | CircularBuffer 재전송용 |
| SSE Liveness 타임아웃 | 45초 | `SSETransport.ts` | 서버 keepalive 15초, 3배 여유 |
| SSE 재연결 기본 지연 | 1초 | `SSETransport.ts` | 지수 백오프 시작점 |
| SSE 재연결 최대 지연 | 30초 | `SSETransport.ts` | 지수 백오프 상한 |
| SSE 재연결 시간 예산 | 10분 | `SSETransport.ts` | 포기 임계 |
| SSE 재연결 지터 | ±25% | `SSETransport.ts` | 동시 재연결 분산 |
| SSE 시퀀스 번호 버퍼 | 1000개 | `SSETransport.ts` | 중복 감지 Set 크기 임계 |
| SSE 시퀀스 정리 창 | 200개 | `SSETransport.ts` | 고수위 기준 유지 범위 |

### 14.2 POST/쓰기 파라미터

| 매개변수 | 값 | 모듈 | 목적 |
|---------|-----|------|------|
| Hybrid 배치 플러시 | 100ms | `HybridTransport.ts` | stream_event 축적 창 |
| Hybrid POST 타임아웃 | 15초 | `HybridTransport.ts` | 단일 POST 블로킹 제한 |
| Hybrid 종료 그레이스 | 3초 | `HybridTransport.ts` | 남은 큐 이벤트 배출 |
| SSE POST 최대 재시도 | 10회 | `SSETransport.ts` | HTTP POST 재시도 횟수 |
| SSE POST 기본 지연 | 500ms | `SSETransport.ts` | POST 재시도 백오프 시작 |
| SSE POST 최대 지연 | 8초 | `SSETransport.ts` | POST 재시도 백오프 상한 |
| CCR 스트림 이벤트 플러시 | 100ms | `ccrClient.ts` | text_delta 통합 창 |

### 14.3 하트비트/생존 파라미터

| 매개변수 | 값 | 모듈 | 목적 |
|---------|-----|------|------|
| CCR 하트비트 간격 | 20초 | `ccrClient.ts` | 서버 TTL 60초, 3배 여유 |
| CCR 연속 인증 실패 한도 | 10회 (~200초) | `ccrClient.ts` | 포기 임계 |
| Bridge 폴링 간격 (대기) | 2초 | `pollConfigDefaults.ts` | 사용자 대기 시간 최소화 |
| Bridge 폴링 간격 (용량 초과) | 10분 | `pollConfigDefaults.ts` | 서버 부하 절감 |
| Bridge 작업 재청구 임계 | 5초 | `pollConfigDefaults.ts` | 미확인 작업 회수 |
| 세션 keepalive (v2) | 2분 | `pollConfigDefaults.ts` | 연결 유지 |
| Bridge API 타임아웃 | 10~15초 | `bridgeApi.ts` | HTTP 요청 제한 |

### 14.4 인증/토큰 파라미터

| 매개변수 | 값 | 모듈 | 목적 |
|---------|-----|------|------|
| JWT 갱신 버퍼 | 5분 | `jwtUtils.ts` | 만료 전 선제 갱신 |
| JWT 폴백 갱신 간격 | 30분 | `jwtUtils.ts` | 장기 세션 보호 |
| JWT 최대 갱신 실패 | 3회 | `jwtUtils.ts` | 포기 임계 |
| Trusted Device 토큰 만료 | 90일 (롤링) | `trustedDevice.ts` | 키체인 저장 |
| GrowthBook 캐시 갱신 | 5분 | `pollConfig.ts` | 피처 플래그 새로고침 |

### 14.5 재시도 정책 종합표

| 컴포넌트 | 재시도 전략 | 한도 | 영구 실패 조건 |
|---------|------------|------|---------------|
| Bridge API 401 | 토큰 갱신 후 1회 | 1회 | 갱신 후에도 401 |
| Bridge API 403/404/410 | 없음 | 즉시 실패 | `BridgeFatalError` |
| HybridTransport POST | `SerialBatchEventUploader` 위임 | 무한 또는 `maxConsecutiveFailures` | 4xx (429 제외) |
| SSETransport POST | 내장 재시도 | 10회 | 4xx (429 제외) |
| SSETransport 연결 | 지수 백오프 + 지터 | 10분 시간 예산 | 401/403/404 |
| WebSocket 연결 | 지수 백오프 + 지터 | 10분 시간 예산 | 1002/4001/4003 |
| SessionsWebSocket | 고정 간격 | 5회 (2초 간격) | 4003 즉시 포기 |
| WorkerStateUploader | 지수 백오프 | 무한 (close까지) | 없음 |
| SerialBatchEventUploader | 지수 백오프 + 서버 지시 | 무한 또는 설정값 | `maxConsecutiveFailures` 도달 시 배치 드랍 |

### 14.6 메모리/크기 제한

| 매개변수 | 값 | 모듈 | 목적 |
|---------|-----|------|------|
| 팀원 메시지 UI 캡 | 50개 | `InProcessTeammateTask/types.ts` | RSS 메모리 절약 (~20MB/에이전트) |
| Dream 턴 제한 | 30턴 | `DreamTask/DreamTask.ts` | UI 표시 제한 |
| ProgressTracker 최근 활동 | 5개 | `LocalAgentTask.tsx` | 상태 표시줄 |
| 도구 활동 링 버퍼 | 10개 | `sessionRunner.ts` | 세션 활동 표시 |
| SSE 시퀀스 번호 Set | 1000개 초과 시 정리 | `SSETransport.ts` | 메모리 무한 증가 방지 |
| SerialBatch maxQueueSize | 100,000 (브릿지) | `HybridTransport.ts` | 메모리 한계 역할 |
