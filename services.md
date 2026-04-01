---
layout: default
title: "서비스 레이어 심층 분석"
description: "Claude Code CLI의 API 통합, MCP, OAuth, 메모리, 플러그인, 스킬 시스템 상세 분석"
---

# 서비스 레이어 심층 분석

Claude Code CLI의 `src/services/` 디렉터리는 전체 애플리케이션의 핵심 인프라를 구성하는 서비스 모듈들을 포함한다. 이 문서는 각 서비스의 아키텍처, 내부 동작 원리, 코드 구조를 소스 코드 기반으로 상세히 분석한다.

---

## 목차

1. [Claude API 통합](#1-claude-api-통합)
2. [MCP (Model Context Protocol)](#2-mcp-model-context-protocol)
3. [OAuth 인증](#3-oauth-인증)
4. [메모리 시스템](#4-메모리-시스템) — SessionMemory, AutoMemory, 메모리 타입 분류, MEMORY.md, TeamMemory, 비밀 스캐너
5. [컴팩션 시스템](#5-컴팩션-시스템)
6. [플러그인 시스템](#6-플러그인-시스템)
7. [Analytics & Telemetry](#7-analytics--telemetry)
8. [LSP 통합](#8-lsp-통합) — 클라이언트, 서버 매니저, 서버 인스턴스, 진단 레지스트리, 수동 피드백
9. [설정 관리](#9-설정-관리) — 6단계 우선순위, 관리형 설정, MDM
10. [기타 서비스](#10-기타-서비스) — AgentSummary, AutoDream, MagicDocs, PromptSuggestion, Tips, PolicyLimits

---

## 1. Claude API 통합

### 1.1 아키텍처 개요

API 통합 레이어는 `src/services/api/` 디렉터리에 위치하며, Claude 모델과의 통신을 담당하는 핵심 서비스이다. 이 레이어는 4대 API 제공자를 단일 인터페이스로 추상화하여 어떤 백엔드를 사용하든 동일한 코드 경로로 모델 호출이 가능하도록 설계되었다.

**주요 파일 구성:**
- `client.ts` - API 클라이언트 팩토리 (제공자별 클라이언트 생성)
- `claude.ts` - 모델 스트리밍 쿼리, 메시지 정규화, 도구 스키마 변환
- `errors.ts` / `errorUtils.ts` - API 오류 분류 및 복구
- `withRetry.ts` - 지수 백오프 재시도 로직
- `usage.ts` - 토큰 사용량 추적

### 1.2 4대 API 제공자

`client.ts`의 `getAnthropicClient()` 함수가 환경변수를 기반으로 적절한 SDK 클라이언트를 생성한다:

**First-Party (직접 API):**
```typescript
const clientConfig: ConstructorParameters<typeof Anthropic>[0] = {
  apiKey: isClaudeAISubscriber() ? null : apiKey || getAnthropicApiKey(),
  authToken: isClaudeAISubscriber()
    ? getClaudeAIOAuthTokens()?.accessToken
    : undefined,
  ...ARGS,
}
return new Anthropic(clientConfig)
```
`ANTHROPIC_API_KEY` 환경변수를 사용하며, Claude.ai 구독자의 경우 OAuth 액세스 토큰을 `authToken`으로 전달한다.

**AWS Bedrock:**
```typescript
if (isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK)) {
  const { AnthropicBedrock } = await import('@anthropic-ai/bedrock-sdk')
  const awsRegion =
    model === getSmallFastModel() &&
    process.env.ANTHROPIC_SMALL_FAST_MODEL_AWS_REGION
      ? process.env.ANTHROPIC_SMALL_FAST_MODEL_AWS_REGION
      : getAWSRegion()
  // ...
  return new AnthropicBedrock(bedrockArgs) as unknown as Anthropic
}
```
`CLAUDE_CODE_USE_BEDROCK=1`로 활성화하며, 모델별 리전 오버라이드(`ANTHROPIC_SMALL_FAST_MODEL_AWS_REGION`)를 지원한다. 인증 방식은 Bearer 토큰(`AWS_BEARER_TOKEN_BEDROCK`), AWS 자격증명 자동 갱신, 또는 인증 건너뛰기(`CLAUDE_CODE_SKIP_BEDROCK_AUTH`) 3가지를 지원한다.

**Google Vertex AI:**
```typescript
if (isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX)) {
  const [{ AnthropicVertex }, { GoogleAuth }] = await Promise.all([
    import('@anthropic-ai/vertex-sdk'),
    import('google-auth-library'),
  ])
  const googleAuth = isEnvTruthy(process.env.CLAUDE_CODE_SKIP_VERTEX_AUTH)
    ? ({ getClient: () => ({ getRequestHeaders: () => ({}) }) } as unknown as GoogleAuth)
    : new GoogleAuth({
        scopes: ['https://www.googleapis.com/auth/cloud-platform'],
        ...(hasProjectEnvVar || hasKeyFile ? {} : {
          projectId: process.env.ANTHROPIC_VERTEX_PROJECT_ID,
        }),
      })
}
```
Vertex는 모델별 리전 환경변수(`VERTEX_REGION_CLAUDE_3_5_HAIKU`, `VERTEX_REGION_CLAUDE_HAIKU_4_5` 등)를 통한 세밀한 리전 제어를 지원한다. GCP 메타데이터 서버 12초 타임아웃을 방지하기 위해 `projectId`를 폴백으로 제공하는 최적화가 적용되어 있다.

**Microsoft Foundry (Azure):**
```typescript
if (isEnvTruthy(process.env.CLAUDE_CODE_USE_FOUNDRY)) {
  const { AnthropicFoundry } = await import('@anthropic-ai/foundry-sdk')
  let azureADTokenProvider: (() => Promise<string>) | undefined
  if (!process.env.ANTHROPIC_FOUNDRY_API_KEY) {
    const { DefaultAzureCredential, getBearerTokenProvider } =
      await import('@azure/identity')
    azureADTokenProvider = getBearerTokenProvider(
      new AzureCredential(),
      'https://cognitiveservices.azure.com/.default',
    )
  }
}
```
`ANTHROPIC_FOUNDRY_RESOURCE`로 Azure 리소스명을, `ANTHROPIC_FOUNDRY_API_KEY` 또는 Azure AD 인증(`DefaultAzureCredential`)으로 인증한다.

### 1.3 공통 클라이언트 설정

모든 제공자에 공유되는 기본 설정:

```typescript
const ARGS = {
  defaultHeaders,
  maxRetries,
  timeout: parseInt(process.env.API_TIMEOUT_MS || String(600 * 1000), 10),
  dangerouslyAllowBrowser: true,
  fetchOptions: getProxyFetchOptions({ forAnthropicAPI: true }),
}
```

기본 타임아웃은 600초(10분)이며, `API_TIMEOUT_MS` 환경변수로 오버라이드 가능하다. 모든 요청에 `x-app: cli`, `User-Agent`, `X-Claude-Code-Session-Id` 헤더가 포함되며, 추가 보호 모드(`CLAUDE_CODE_ADDITIONAL_PROTECTION`)를 활성화하면 `x-anthropic-additional-protection: true` 헤더가 추가된다.

### 1.4 커스텀 헤더 및 요청 추적

`getCustomHeaders()` 함수는 `ANTHROPIC_CUSTOM_HEADERS` 환경변수에서 줄바꿈으로 구분된 `Name: Value` 형식의 헤더를 파싱한다. `buildFetch()` 래퍼는 First-Party API 요청에 대해 자동으로 `x-client-request-id` UUID를 주입하여 타임아웃 발생 시에도 서버 로그와 상관분석이 가능하도록 한다.

### 1.5 claude.ts - 모델 쿼리 엔진

`claude.ts`는 800행 이상의 대규모 모듈로, 다음 핵심 기능을 담당한다:

- **스트리밍 메시지 처리**: `BetaRawMessageStreamEvent`를 수신하여 실시간 응답 생성
- **도구 스키마 변환**: 내부 `Tool` 인터페이스를 API의 `BetaToolUnion`으로 변환
- **메시지 정규화**: 내부 메시지 형식과 API 메시지 형식 간 양방향 변환
- **베타 기능 관리**: `CONTEXT_1M_BETA_HEADER`, `EFFORT_BETA_HEADER`, `FAST_MODE_BETA_HEADER` 등 다양한 베타 헤더 관리
- **캐시 관리**: 프롬프트 캐싱 스코프(`PROMPT_CACHING_SCOPE_BETA_HEADER`), 1시간 캐시 허용 목록
- **비용 추적**: `calculateUSDCost()`를 통한 실시간 세션 비용 누적

---

## 2. MCP (Model Context Protocol)

### 2.1 개요

MCP 시스템은 `src/services/mcp/` 디렉터리에 구현되어 있으며, 외부 도구 서버와의 표준화된 통신 프로토콜을 제공한다. 이 시스템은 Claude Code의 확장성의 핵심으로, 사용자가 임의의 도구 서버를 연결하여 모델의 능력을 확장할 수 있게 한다.

### 2.2 전송 프로토콜 (8종)

`types.ts`에 정의된 전송 프로토콜 스키마:

```typescript
export const TransportSchema = lazySchema(() =>
  z.enum(['stdio', 'sse', 'sse-ide', 'http', 'ws', 'sdk']),
)
```

실제 구현에서는 다음 8가지 서버 유형을 지원한다:

| 프로토콜 | 스키마 | 용도 |
|---------|--------|-----|
| `stdio` | `McpStdioServerConfigSchema` | 로컬 프로세스 (command + args) |
| `sse` | `McpSSEServerConfigSchema` | Server-Sent Events 원격 서버 |
| `sse-ide` | `McpSSEIDEServerConfigSchema` | IDE 확장 전용 SSE |
| `http` | `McpHTTPServerConfigSchema` | Streamable HTTP 전송 |
| `ws` | `McpWebSocketServerConfigSchema` | WebSocket 전송 |
| `ws-ide` | `McpWebSocketIDEServerConfigSchema` | IDE 확장 전용 WebSocket |
| `sdk` | `McpSdkServerConfigSchema` | SDK 내장 전송 |
| `claudeai-proxy` | `McpClaudeAIProxyServerConfigSchema` | Claude.ai 프록시 서버 |

각 원격 전송 프로토콜(`sse`, `http`, `ws`)은 `headers`, `headersHelper`(외부 스크립트를 통한 동적 헤더 생성), OAuth 설정을 지원한다.

### 2.3 서버 설정 스코프 (7단계)

```typescript
export const ConfigScopeSchema = lazySchema(() =>
  z.enum(['local', 'user', 'project', 'dynamic', 'enterprise', 'claudeai', 'managed']),
)
```

`config.ts`의 설정 병합은 다음 우선순위로 진행된다:

1. **Enterprise** (`managed-mcp.json`): `getEnterpriseMcpFilePath()`로 관리되는 엔터프라이즈 정책
2. **User** (전역 설정): `getGlobalConfig()`의 `mcpServers`
3. **Project** (`.mcp.json`): 프로젝트 루트의 공유 설정
4. **Plugin**: 플러그인이 제공하는 MCP 서버, 중복 제거 로직 적용
5. **Claude.ai**: `fetchClaudeAIMcpConfigsIfEligible()`로 가져온 커넥터
6. **Dynamic**: 런타임 동적 추가
7. **Managed**: 원격 관리 설정

### 2.4 서버 중복 제거

플러그인과 Claude.ai 커넥터에 대한 정교한 중복 제거 시스템이 구현되어 있다:

```typescript
export function getMcpServerSignature(config: McpServerConfig): string | null {
  const cmd = getServerCommandArray(config)
  if (cmd) {
    return `stdio:${jsonStringify(cmd)}`
  }
  const url = getServerUrl(config)
  if (url) {
    return `url:${unwrapCcrProxyUrl(url)}`
  }
  return null
}
```

`dedupPluginMcpServers()`는 수동 설정 > 플러그인 순서로 우선순위를 적용하고, `dedupClaudeAiMcpServers()`는 활성화된 수동 서버만을 중복 제거 대상으로 삼는다. CCR 프록시 URL의 경우 `unwrapCcrProxyUrl()`이 `mcp_url` 쿼리 파라미터에서 원본 URL을 추출하여 비교한다.

### 2.5 보안 정책

MCP 서버에 대한 허용/거부 정책이 이름, 명령어, URL 3가지 차원에서 적용된다:

```typescript
function isMcpServerDenied(serverName: string, config?: McpServerConfig): boolean {
  const settings = getMcpDenylistSettings()
  if (!settings.deniedMcpServers) return false
  // 이름 기반, 명령어 기반, URL 기반 검사
}
```

`allowManagedMcpServersOnly` 설정이 활성화되면 관리 설정에서만 허용 목록을 읽으며, 거부 목록은 항상 모든 소스에서 병합된다.

URL 패턴 매칭은 와일드카드(`*`)를 지원하며, `https://*.example.com/*` 같은 패턴으로 유연한 정책 설정이 가능하다.

### 2.6 연결 관리 및 오류 처리

`client.ts`는 5가지 서버 연결 상태를 관리한다:

```typescript
export type MCPServerConnection =
  | ConnectedMCPServer   // 정상 연결
  | FailedMCPServer      // 연결 실패
  | NeedsAuthMCPServer   // 인증 필요
  | PendingMCPServer     // 연결 대기 (재연결 시도 포함)
  | DisabledMCPServer    // 비활성화
```

세션 만료 감지(`isMcpSessionExpiredError`)는 HTTP 404와 JSON-RPC 코드 `-32001`을 동시에 확인하여 오탐을 방지한다. 인증 캐시는 15분 TTL로 관리되며(`MCP_AUTH_CACHE_TTL_MS`), 직렬화된 Promise 체인을 통해 동시 쓰기 경합을 방지한다.

### 2.7 OAuth 인증 통합

원격 MCP 서버에 대한 OAuth 설정:

```typescript
const McpOAuthConfigSchema = lazySchema(() =>
  z.object({
    clientId: z.string().optional(),
    callbackPort: z.number().int().positive().optional(),
    authServerMetadataUrl: z.string().url()
      .startsWith('https://', { message: 'authServerMetadataUrl must use https://' })
      .optional(),
    xaa: McpXaaConfigSchema().optional(),
  }),
)
```

XAA(Cross-App Access, SEP-990)는 서버별 플래그로 활성화하며, IdP 연결 정보는 `settings.xaaIdp`에서 공유된다.

---

## 3. OAuth 인증

### 3.1 아키텍처

`src/services/oauth/` 디렉터리는 PKCE(Proof Key for Code Exchange) OAuth 2.0 인증 플로우를 구현한다.

**파일 구성:**
- `index.ts` - `OAuthService` 클래스 (메인 플로우 오케스트레이션)
- `client.ts` - HTTP 토큰 교환, 프로필 조회, 토큰 갱신
- `crypto.ts` - PKCE 코드 생성기
- `auth-code-listener.ts` - 로컬 HTTP 서버 (콜백 수신)

### 3.2 PKCE 암호화

```typescript
export function generateCodeVerifier(): string {
  return base64URLEncode(randomBytes(32))
}

export function generateCodeChallenge(verifier: string): string {
  const hash = createHash('sha256')
  hash.update(verifier)
  return base64URLEncode(hash.digest())
}

export function generateState(): string {
  return base64URLEncode(randomBytes(32))
}
```

32바이트 랜덤 값을 base64url로 인코딩하여 코드 검증자를 생성하고, SHA-256 해시로 코드 챌린지를 계산한다. 상태 토큰도 동일한 방식으로 생성되어 CSRF 공격을 방지한다.

### 3.3 이중 인증 플로우

`OAuthService.startOAuthFlow()`는 자동/수동 두 가지 인증 경로를 동시에 지원한다:

```typescript
async startOAuthFlow(
  authURLHandler: (url: string, automaticUrl?: string) => Promise<void>,
  options?: {
    loginWithClaudeAi?: boolean
    inferenceOnly?: boolean
    expiresIn?: number
    orgUUID?: string
    skipBrowserOpen?: boolean
  },
): Promise<OAuthTokens> {
  this.authCodeListener = new AuthCodeListener()
  this.port = await this.authCodeListener.start()

  const manualFlowUrl = client.buildAuthUrl({ ...opts, isManual: true })
  const automaticFlowUrl = client.buildAuthUrl({ ...opts, isManual: false })

  const authorizationCode = await this.waitForAuthorizationCode(state, async () => {
    if (options?.skipBrowserOpen) {
      await authURLHandler(manualFlowUrl, automaticFlowUrl)
    } else {
      await authURLHandler(manualFlowUrl) // 수동 URL 표시
      await openBrowser(automaticFlowUrl) // 자동 브라우저 열기
    }
  })
}
```

자동 플로우는 로컬 HTTP 서버(`AuthCodeListener`)에서 콜백을 수신하고, 수동 플로우는 사용자가 인증 코드를 직접 입력한다. `skipBrowserOpen` 옵션은 SDK 제어 프로토콜(`claude_authenticate`)에서 사용되며, 호출자가 URL 표시 방법을 결정한다.

### 3.4 인증 URL 구성

```typescript
export function buildAuthUrl({ codeChallenge, state, port, isManual, loginWithClaudeAi, inferenceOnly, orgUUID, loginHint, loginMethod }): string {
  const authUrlBase = loginWithClaudeAi
    ? getOauthConfig().CLAUDE_AI_AUTHORIZE_URL
    : getOauthConfig().CONSOLE_AUTHORIZE_URL
  // ...
  const scopesToUse = inferenceOnly
    ? [CLAUDE_AI_INFERENCE_SCOPE]     // 장기 추론 전용 토큰
    : ALL_OAUTH_SCOPES                // 전체 스코프
}
```

Claude.ai와 Console(API) 두 가지 인증 엔드포인트를 지원하며, `inferenceOnly` 모드에서는 추론 전용 스코프만 요청하여 장기 유효 토큰을 생성한다.

### 3.5 토큰 갱신 최적화

```typescript
export async function refreshOAuthToken(refreshToken: string, { scopes } = {}): Promise<OAuthTokens> {
  // 프로필 재조회 최적화: secure storage에 subscription 정보가 이미 있으면 건너뛴다
  const haveProfileAlready =
    config.oauthAccount?.billingType !== undefined &&
    config.oauthAccount?.accountCreatedAt !== undefined &&
    existing?.subscriptionType != null &&
    existing?.rateLimitTier != null

  const profileInfo = haveProfileAlready ? null : await fetchProfileInfo(accessToken)
}
```

이 최적화는 플릿 전체에서 하루 약 700만 건의 `/api/oauth/profile` 요청을 절약한다. 단, `CLAUDE_CODE_OAUTH_REFRESH_TOKEN` 재로그인 경로에서 `performLogout()`이 secure storage를 삭제하기 전에 기존 값을 전달하여 데이터 손실을 방지한다.

### 3.6 구독 유형 식별

```typescript
let subscriptionType: SubscriptionType | null = null
switch (orgType) {
  case 'claude_max': subscriptionType = 'max'; break
  case 'claude_pro': subscriptionType = 'pro'; break
  case 'claude_enterprise': subscriptionType = 'enterprise'; break
  case 'claude_team': subscriptionType = 'team'; break
  default: subscriptionType = null; break
}
```

조직 유형에 따라 Max, Pro, Enterprise, Team 4가지 구독 유형을 식별하며, 이는 기능 게이팅과 요율 제한에 사용된다.

### 3.7 토큰 만료 검증

```typescript
export function isOAuthTokenExpired(expiresAt: number | null): boolean {
  if (expiresAt === null) return false
  const bufferTime = 5 * 60 * 1000  // 5분 버퍼
  return Date.now() + bufferTime >= expiresAt
}
```

만료 5분 전에 선제적으로 토큰을 갱신하여 요청 실패를 방지한다.

---

## 4. 메모리 시스템

Claude Code는 3가지 독립적인 메모리 시스템을 운용한다.

### 4.1 SessionMemory (세션 메모리)

**위치:** `src/services/SessionMemory/`

세션 메모리는 현재 대화의 핵심 정보를 자동으로 추출하여 마크다운 파일로 유지하는 시스템이다.

```typescript
export function shouldExtractMemory(messages: Message[]): boolean {
  const currentTokenCount = tokenCountWithEstimation(messages)
  if (!isSessionMemoryInitialized()) {
    if (!hasMetInitializationThreshold(currentTokenCount)) return false
    markSessionMemoryInitialized()
  }

  const hasMetTokenThreshold = hasMetUpdateThreshold(currentTokenCount)
  const hasMetToolCallThreshold =
    toolCallsSinceLastUpdate >= getToolCallsBetweenUpdates()

  // 추출 트리거 조건:
  // 1. 토큰 임계값 AND 도구 호출 임계값 모두 충족, 또는
  // 2. 토큰 임계값 충족 AND 마지막 어시스턴트 턴에 도구 호출 없음
  return (hasMetTokenThreshold && hasMetToolCallThreshold) ||
         (hasMetTokenThreshold && !hasToolCallsInLastTurn)
}
```

핵심 설계 원칙:
- **토큰 임계값은 항상 필수**: 도구 호출 임계값만 충족해도 토큰 임계값이 미충족이면 추출하지 않음
- **자연스러운 대화 중단점에서 추출**: 마지막 턴에 도구 호출이 없으면 토큰 임계값만으로 추출
- **비차단 백그라운드 실행**: `runForkedAgent()`로 포크된 서브에이전트가 메인 대화를 방해하지 않고 실행
- **post-sampling 훅**: `registerPostSamplingHook(extractSessionMemory)`으로 모델 응답 후 자동 실행
- **GrowthBook 게이팅**: `tengu_session_memory` 피처 플래그로 원격 제어

설정은 원격 동적 구성(`tengu_sm_config`)에서 로드되며, 기본값이 항상 대비된다:

```typescript
export const DEFAULT_SESSION_MEMORY_CONFIG: SessionMemoryConfig = {
  minimumMessageTokensToInit: 10000,   // 초기화 최소 토큰
  minimumTokensBetweenUpdate: 5000,    // 업데이트 간 최소 토큰 증가량
  toolCallsBetweenUpdates: 3,          // 업데이트 간 최소 도구 호출 수
}
```

**추출 대기 메커니즘** (`sessionMemoryUtils.ts`):

세션 메모리 추출이 진행 중일 때 다른 서비스(예: 컴팩션)가 15초까지 대기하되, 1분 이상 지속되면 stale로 간주하고 무시한다:

```typescript
const EXTRACTION_WAIT_TIMEOUT_MS = 15000
const EXTRACTION_STALE_THRESHOLD_MS = 60000

export async function waitForSessionMemoryExtraction(): Promise<void> {
  while (extractionStartedAt) {
    if (Date.now() - extractionStartedAt > EXTRACTION_STALE_THRESHOLD_MS) return
    if (Date.now() - startTime > EXTRACTION_WAIT_TIMEOUT_MS) return
    await sleep(100)
  }
}
```

**커스텀 템플릿 지원**:

사용자가 `~/.claude/session-memory/config/template.md`에 커스텀 템플릿을 배치할 수 있다. 기본 템플릿은 Session Title, Current State, Task specification, Files and Functions, Workflow, Errors & Corrections, Codebase and System Documentation, Learnings, Key results, Worklog 섹션으로 구성되며, 각 섹션은 최대 `MAX_SECTION_LENGTH = 2000` 토큰, 전체 세션 메모리는 `MAX_TOTAL_SESSION_MEMORY_TOKENS = 12000` 토큰으로 제한된다.

**업데이트 프롬프트 핵심 규칙**: 섹션 헤더와 이탤릭 설명 라인은 절대 수정/삭제하지 않으며, 실제 콘텐츠만 업데이트한다. Edit 도구를 병렬로 호출하고 즉시 중단하도록 지시하여 턴 소모를 최소화한다.

### 4.2 AutoMemory (자동 메모리 / extractMemories)

**위치:** `src/services/extractMemories/`

AutoMemory는 세션 종료 시 지속적인 메모리를 `~/.claude/projects/<path>/memory/` 디렉터리에 저장하는 시스템이다.

```typescript
export function initExtractMemories(): void {
  // 클로저 스코프 상태
  let lastMemoryMessageUuid: string | undefined
  let inProgress = false
  let turnsSinceLastExtraction = 0
  let pendingContext: { context: REPLHookContext; appendSystemMessage?: AppendSystemMessageFn } | undefined

  async function runExtraction({ context, appendSystemMessage, isTrailingRun }): Promise<void> {
    // 메인 에이전트가 직접 메모리를 작성한 경우 건너뛰기
    if (hasMemoryWritesSince(messages, lastMemoryMessageUuid)) {
      logForDebugging('[extractMemories] skipping — conversation already wrote to memory files')
      return
    }

    // N턴마다 추출 (tengu_bramble_lintel 설정)
    if (!isTrailingRun) {
      turnsSinceLastExtraction++
      if (turnsSinceLastExtraction < (getFeatureValue_CACHED_MAY_BE_STALE('tengu_bramble_lintel', null) ?? 1)) {
        return
      }
    }
  }
}
```

핵심 특성:
- **클로저 패턴**: 모듈 수준 상태 대신 `initExtractMemories()` 내부 클로저에 상태를 캡슐화
- **상호 배타적 실행**: 메인 에이전트가 메모리를 직접 작성하면 포크된 추출을 건너뛰어 중복 방지
- **코얼레싱**: 추출 진행 중 새 요청이 오면 컨텍스트를 저장했다가 종료 후 트레일링 실행
- **도구 권한 제한**: `createAutoMemCanUseTool()`이 Read/Grep/Glob은 무제한, Bash는 읽기 전용만, Edit/Write는 메모리 디렉터리만 허용
- **최대 턴 제한**: `maxTurns: 5`로 하드캡하여 검증 래빗홀 방지
- **TeamMemory 통합**: `TEAMMEM` 피처 플래그로 팀 메모리 경로 지원

### 4.3 메모리 타입 분류 체계

**위치:** `src/memdir/memoryTypes.ts`

메모리는 4가지 타입으로 분류되며, **현재 프로젝트 상태에서 파생 불가능한 정보**만 저장 대상이다:

```typescript
export const MEMORY_TYPES = [
  'user',      // 사용자 역할, 목표, 선호도
  'feedback',  // 사용자가 제공한 작업 방식 가이드 (수정 + 확인)
  'project',   // 진행 중인 작업, 목표, 버그, 인시던트
  'reference', // 외부 문서, API 레퍼런스
] as const
```

코드 패턴, 아키텍처, git 히스토리, 파일 구조는 코드베이스에서 파생 가능하므로 메모리로 저장하지 않는다.

### 4.4 MEMORY.md 엔트리포인트

**위치:** `src/memdir/memdir.ts`

자동 메모리 시스템의 진입점인 `MEMORY.md`는 인덱스 역할을 하며, 엄격한 크기 제한이 적용된다:

```typescript
export const ENTRYPOINT_NAME = 'MEMORY.md'
export const MAX_ENTRYPOINT_LINES = 200
export const MAX_ENTRYPOINT_BYTES = 25_000
```

`truncateEntrypointContent()` 함수가 라인 수와 바이트 수 모두를 검사하여 초과 시 경고와 함께 잘라낸다. 라인 캡을 먼저 적용하고, 그 결과가 바이트 캡을 초과하면 마지막 줄바꿈 위치에서 추가 절단한다:

```typescript
export function truncateEntrypointContent(raw: string): EntrypointTruncation {
  // ...
  let truncated = wasLineTruncated
    ? contentLines.slice(0, MAX_ENTRYPOINT_LINES).join('\n')
    : trimmed

  if (truncated.length > MAX_ENTRYPOINT_BYTES) {
    const cutAt = truncated.lastIndexOf('\n', MAX_ENTRYPOINT_BYTES)
    truncated = truncated.slice(0, cutAt > 0 ? cutAt : MAX_ENTRYPOINT_BYTES)
  }
}
```

`DIR_EXISTS_GUIDANCE` 상수는 모델이 `mkdir`이나 존재 확인 없이 바로 Write 도구를 사용하도록 유도하여 불필요한 턴 소모를 방지한다.

### 4.5 TeamMemory (팀 메모리)

**위치:** `src/services/teamMemorySync/`

`TEAMMEM` 빌드 피처 플래그로 게이팅된 원격 동기화 시스템이다. 로컬 메모리 파일을 API 서버와 동기화하여 팀 간 지식 공유를 구현한다.

#### 4.5.1 API 계약

```typescript
// GET  /api/claude_code/team_memory?repo={owner/repo}            → 전체 데이터
// GET  /api/claude_code/team_memory?repo={owner/repo}&view=hashes → 체크섬만
// PUT  /api/claude_code/team_memory?repo={owner/repo}            → 엔트리 업서트
// 404 = 아직 데이터 없음
```

#### 4.5.2 동기화 시맨틱

- **Pull**: 서버 콘텐츠가 로컬을 덮어씀 (서버 승리, per-key)
- **Push**: `serverChecksums`와 로컬 해시가 다른 키만 업로드 (델타 업로드). 서버는 업서트 — PUT에 포함되지 않은 키는 보존됨
- **삭제 비전파**: 로컬 파일 삭제가 서버에 전파되지 않으며, 다음 pull에서 복원됨

#### 4.5.3 상태 관리 (SyncState)

```typescript
export type SyncState = {
  lastKnownChecksum: string | null        // ETag 기반 조건부 요청
  serverChecksums: Map<string, string>    // per-key SHA-256 해시
  serverMaxEntries: number | null         // 413 응답에서 학습한 서버 한도
}
```

모든 가변 상태가 `SyncState` 객체에 집중되어 모듈 수준 전역 상태를 피하고, 테스트 격리가 자연스럽게 보장된다.

#### 4.5.4 크기 제한

```typescript
const MAX_FILE_SIZE_BYTES = 250_000    // 파일당 최대 250KB
const MAX_PUT_BODY_BYTES = 200_000     // PUT 본문 최대 200KB (게이트웨이 한도 대비)
const TEAM_MEMORY_SYNC_TIMEOUT_MS = 30_000
```

`MAX_PUT_BODY_BYTES`를 초과하는 배치는 순차적 PUT으로 분할된다. 서버의 업서트 병합 시맨틱 덕분에 분할이 안전하다.

#### 4.5.5 파일 감시 (watcher.ts)

```typescript
const DEBOUNCE_MS = 2000  // 마지막 변경 후 2초 대기 후 푸시
```

- 시작 시 초기 pull 수행 후 `fs.watch()`로 디렉터리 감시 시작
- 영구 실패 시 `pushSuppressedReason`을 설정하여 무한 재시도 루프 방지 (실제 사례: OAuth 없는 장치에서 2.5일간 167K 이벤트 발생)
- 영구 실패 판별: `no_oauth`, `no_repo`, 409/429를 제외한 4xx

```typescript
export function isPermanentFailure(r: TeamMemorySyncPushResult): boolean {
  if (r.errorType === 'no_oauth' || r.errorType === 'no_repo') return true
  if (r.httpStatus !== undefined && r.httpStatus >= 400 &&
      r.httpStatus < 500 && r.httpStatus !== 409 && r.httpStatus !== 429) {
    return true
  }
  return false
}
```

### 4.6 비밀 스캐너 (Secret Scanner)

**위치:** `src/services/teamMemorySync/secretScanner.ts`, `teamMemSecretGuard.ts`

팀 메모리에 비밀이 업로드되지 않도록 클라이언트 사이드에서 사전 차단하는 보안 레이어이다.

#### 4.6.1 규칙 기반 스캐닝

gitleaks (MIT 라이센스)의 고신뢰도 규칙 중 고유 접두사가 있어 위양성률이 거의 0인 규칙만 선별:

```typescript
const SECRET_RULES: SecretRule[] = [
  { id: 'aws-access-token',     source: '\\b((?:A3T[A-Z0-9]|AKIA|ASIA|ABIA|ACCA)[A-Z2-7]{16})\\b' },
  { id: 'anthropic-api-key',    source: `\\b(${ANT_KEY_PFX}03-[a-zA-Z0-9_\\-]{93}AA)...` },
  { id: 'github-pat',           source: 'ghp_[0-9a-zA-Z]{36}' },
  { id: 'openai-api-key',       source: '\\b(sk-(?:proj|svcacct|admin)...)' },
  // ... AWS, GCP, Azure, Slack, Stripe 등 다수
]
```

Anthropic API 키 접두사는 번들에 리터럴 바이트 시퀀스가 포함되지 않도록 런타임에 조립한다:

```typescript
const ANT_KEY_PFX = ['sk', 'ant', 'api'].join('-')
```

#### 4.6.2 도구 수준 가드 (teamMemSecretGuard.ts)

`FileWriteTool`과 `FileEditTool`의 `validateInput`에서 호출되어 모델이 팀 메모리 파일에 비밀을 작성하는 것을 차단한다:

```typescript
export function checkTeamMemSecrets(filePath: string, content: string): string | null {
  if (feature('TEAMMEM')) {
    if (!isTeamMemPath(filePath)) return null
    const matches = scanForSecrets(content)
    if (matches.length === 0) return null
    return `Content contains potential secrets (${labels}) and cannot be written to team memory.`
  }
  return null
}
```

`feature('TEAMMEM')` 가드 내부에서만 `require()`하여 빌드 플래그가 꺼진 번들에서는 비밀 스캐너 코드가 포함되지 않는다.

---

## 5. 컴팩션 시스템

### 5.1 개요

`src/services/compact/` 디렉터리는 대화 컨텍스트가 모델의 윈도우 크기에 근접할 때 자동으로 요약/압축하는 시스템을 구현한다.

**파일 구성:**
- `autoCompact.ts` - 자동 트리거 로직
- `compact.ts` - 실제 압축 프로세스
- `postCompactCleanup.ts` - 압축 후 캐시 정리
- `sessionMemoryCompact.ts` - 세션 메모리 기반 압축 (실험적)
- `microCompact.ts` / `apiMicrocompact.ts` - 마이크로 압축
- `grouping.ts` - API 라운드별 메시지 그룹핑
- `prompt.ts` - 압축 프롬프트 생성

### 5.2 자동 컴팩션 트리거

```typescript
export const AUTOCOMPACT_BUFFER_TOKENS = 13_000

export function getAutoCompactThreshold(model: string): number {
  const effectiveContextWindow = getEffectiveContextWindowSize(model)
  return effectiveContextWindow - AUTOCOMPACT_BUFFER_TOKENS
}

export function getEffectiveContextWindowSize(model: string): number {
  const reservedTokensForSummary = Math.min(
    getMaxOutputTokensForModel(model),
    MAX_OUTPUT_TOKENS_FOR_SUMMARY,  // 20,000 토큰
  )
  let contextWindow = getContextWindowForModel(model, getSdkBetas())
  // CLAUDE_CODE_AUTO_COMPACT_WINDOW 환경변수로 오버라이드 가능
  return contextWindow - reservedTokensForSummary
}
```

자동 컴팩션은 유효 컨텍스트 윈도우에서 13,000 토큰 버퍼를 뺀 임계값을 초과할 때 트리거된다. 요약 출력을 위해 20,000 토큰이 예약된다.

### 5.3 회로 차단기

```typescript
const MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3

export async function autoCompactIfNeeded(/* ... */): Promise<{ wasCompacted: boolean; /* ... */ }> {
  // 연속 실패 시 회로 차단
  if (tracking?.consecutiveFailures !== undefined &&
      tracking.consecutiveFailures >= MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES) {
    return { wasCompacted: false }
  }
}
```

2026년 3월 10일 기준, 1,279개 세션에서 50회 이상(최대 3,272회) 연속 실패가 발생하여 하루 약 250K API 호출이 낭비되는 문제를 해결하기 위해 3회 연속 실패 후 자동 컴팩션을 중단하는 회로 차단기가 도입되었다.

### 5.4 재귀 방지

```typescript
export async function shouldAutoCompact(messages, model, querySource): Promise<boolean> {
  // session_memory, compact 자체의 포크된 에이전트에서는 실행하지 않음
  if (querySource === 'session_memory' || querySource === 'compact') return false
  // Context Collapse 모드에서도 비활성화
  if (feature('CONTEXT_COLLAPSE')) { /* ... */ }
  // Reactive-only 모드에서도 비활성화
  if (feature('REACTIVE_COMPACT')) { /* ... */ }
}
```

### 5.5 세션 메모리 기반 압축

```typescript
// 실험적: 세션 메모리 압축을 먼저 시도
const sessionMemoryResult = await trySessionMemoryCompaction(
  messages, toolUseContext.agentId, recompactionInfo.autoCompactThreshold,
)
if (sessionMemoryResult) {
  setLastSummarizedMessageId(undefined)
  runPostCompactCleanup(querySource)
  return { wasCompacted: true, compactionResult: sessionMemoryResult }
}
```

세션 메모리 압축이 실패하면 레거시 전체 대화 압축(`compactConversation()`)으로 폴백한다.

### 5.6 압축 후 정리

```typescript
export function runPostCompactCleanup(querySource?: QuerySource): void {
  const isMainThreadCompact = querySource === undefined ||
    querySource.startsWith('repl_main_thread') || querySource === 'sdk'

  resetMicrocompactState()
  if (isMainThreadCompact) {
    getUserContext.cache.clear?.()
    resetGetMemoryFilesCache('compact')
  }
  clearSpeculativeChecks()
  clearClassifierApprovals()
  clearSessionMessagesCache()
}
```

서브에이전트(`agent:*`)가 같은 프로세스에서 모듈 수준 상태를 공유하므로, 메인 스레드 컴팩션에서만 컨텍스트 붕괴 스토어와 메모리 파일 캐시를 리셋한다.

---

## 6. 플러그인 시스템

### 6.1 개요

`src/services/plugins/` 디렉터리는 Claude Code의 플러그인 생태계를 관리한다.

### 6.2 PluginInstallationManager

```typescript
export async function performBackgroundPluginInstallations(
  setAppState: SetAppState,
): Promise<void> {
  const declared = getDeclaredMarketplaces()
  const materialized = await loadKnownMarketplacesConfig().catch(() => ({}))
  const diff = diffMarketplaces(declared, materialized)

  const result = await reconcileMarketplaces({
    onProgress: event => {
      switch (event.type) {
        case 'installing': updateMarketplaceStatus(setAppState, event.name, 'installing'); break
        case 'installed': updateMarketplaceStatus(setAppState, event.name, 'installed'); break
        case 'failed': updateMarketplaceStatus(setAppState, event.name, 'failed', event.error); break
      }
    },
  })
}
```

핵심 동작:
- **비차단 백그라운드 설치**: 시작 시 차단하지 않고 백그라운드에서 마켓플레이스 설치 진행
- **Diff 기반 조정**: `diffMarketplaces()`로 누락/변경된 마켓플레이스만 설치
- **자동 새로고침**: 새 설치 후 `refreshActivePlugins()`로 플러그인 자동 갱신
- **진행 상태 추적**: AppState를 통해 `pending` → `installing` → `installed`/`failed` 상태 추적

### 6.3 마켓플레이스 통합

마켓플레이스는 Git 저장소 기반으로 관리되며, `reconcileMarketplaces()`가 선언된 마켓플레이스와 실제 설치된 상태를 비교하여 필요한 작업(clone, update)을 수행한다. 설치 후 캐시(`clearMarketplacesCache()`, `clearPluginCache()`)를 무효화하고 MCP 연결을 재설정한다(`pluginReconnectKey`).

### 6.4 보안 정책

플러그인 시스템은 설정 레이어의 `pluginOnlyPolicy`와 통합되어, 관리자가 특정 플러그인만 허용하거나 플러그인 전용 모드를 강제할 수 있다. MCP 서버 중복 제거에서도 수동 설정이 항상 플러그인보다 우선한다.

---

## 7. Analytics & Telemetry

### 7.1 아키텍처

`src/services/analytics/` 디렉터리는 3중 백엔드 분석 시스템을 구현한다.

**핵심 설계 원칙:**
```typescript
// index.ts - 순환 의존성 방지를 위해 의존성 없음
// 이벤트는 attachAnalyticsSink()가 호출될 때까지 큐에 저장됨
export function logEvent(eventName: string, metadata: LogEventMetadata): void {
  if (sink === null) {
    eventQueue.push({ eventName, metadata, async: false })
    return
  }
  sink.logEvent(eventName, metadata)
}
```

### 7.2 이벤트 라우팅 (sink.ts)

```typescript
function logEventImpl(eventName: string, metadata: LogEventMetadata): void {
  const sampleResult = shouldSampleEvent(eventName)
  if (sampleResult === 0) return

  if (shouldTrackDatadog()) {
    // Datadog는 일반 접근 백엔드 — _PROTO_* 키 제거
    void trackDatadogEvent(eventName, stripProtoFields(metadataWithSampleRate))
  }

  // 1P는 _PROTO_* 포함 전체 페이로드 수신
  logEventTo1P(eventName, metadataWithSampleRate)
}
```

3가지 백엔드:
1. **Datadog**: 허용 목록 기반 이벤트 로깅. `DATADOG_ALLOWED_EVENTS` Set에 포함된 이벤트만 전송. 15초 간격 배치 플러시, 최대 100개 배치, 5초 네트워크 타임아웃
2. **First-Party (1P)**: Anthropic 자체 이벤트 로깅. PII 태그된 `_PROTO_*` 키를 별도 프로토 필드로 라우팅
3. **GrowthBook**: A/B 테스트 및 피처 플래그. 원격 평가, 캐시된 값 폴백 지원

### 7.3 PII 보호

```typescript
export type AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS = never

export function sanitizeToolNameForAnalytics(toolName: string):
  AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS {
  if (toolName.startsWith('mcp__')) {
    return 'mcp_tool' as AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS
  }
  return toolName as AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS
}
```

`AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` 타입은 `never`로 선언되어 개발자가 명시적으로 캐스팅해야 하며, 코드나 파일 경로가 실수로 로깅되지 않도록 강제한다. MCP 도구명은 사용자별 서버 설정을 노출할 수 있으므로 `'mcp_tool'`로 일괄 치환된다.

### 7.4 분석 비활성화 조건

```typescript
export function isAnalyticsDisabled(): boolean {
  return (
    process.env.NODE_ENV === 'test' ||
    isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK) ||
    isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX) ||
    isEnvTruthy(process.env.CLAUDE_CODE_USE_FOUNDRY) ||
    isTelemetryDisabled()
  )
}
```

테스트 환경, 서드파티 제공자(Bedrock/Vertex/Foundry), 또는 텔레메트리 비활성화 설정 시 분석이 완전히 비활성화된다. 피드백 설문은 서드파티 제공자에서도 활성화되며(`isFeedbackSurveyDisabled`), OTEL로 응답을 캡처한다.

### 7.5 GrowthBook 통합

```typescript
export type GrowthBookUserAttributes = {
  id: string
  sessionId: string
  deviceID: string
  platform: 'win32' | 'darwin' | 'linux'
  apiBaseUrlHost?: string
  organizationUUID?: string
  accountUUID?: string
  userType?: string
  subscriptionType?: string
  rateLimitTier?: string
  firstTokenTime?: number
  email?: string
  appVersion?: string
  github?: GitHubActionsMetadata
}
```

GrowthBook은 피처 플래그와 A/B 실험을 관리하며, 인증 가용 여부에 따라 클라이언트를 재생성한다. 원격 평가 응답에 대한 캐시 워크어라운드가 구현되어 있다.

### 7.6 메타데이터 수집

이벤트 메타데이터에는 아키텍처, 플랫폼, 모델, 제공자, 구독 유형, 사용자 버킷, 클라이언트 유형, Kairos 활성 상태 등이 포함된다. `getEventMetadata()` 함수가 모든 분석 시스템에 대한 단일 진실 원천(Single Source of Truth)으로 작동한다.

---

## 8. LSP 통합

### 8.1 아키텍처

`src/services/lsp/` 디렉터리는 Language Server Protocol 통합을 구현한다.

**파일 구성:**
- `LSPClient.ts` - 개별 LSP 서버 프로세스와의 JSON-RPC 통신
- `LSPServerInstance.ts` - 서버 인스턴스 래퍼
- `LSPServerManager.ts` - 다중 서버 관리 및 파일 라우팅
- `LSPDiagnosticRegistry.ts` - 진단 결과 수집
- `config.ts` - 설정 로딩 (플러그인 전용)
- `passiveFeedback.ts` - 수동 피드백 수집

### 8.2 LSP 클라이언트

```typescript
export function createLSPClient(serverName: string, onCrash?: (error: Error) => void): LSPClient {
  let process: ChildProcess | undefined
  let connection: MessageConnection | undefined
  let capabilities: ServerCapabilities | undefined

  return {
    start: async (command, args, options) => { /* ... */ },
    initialize: async (params) => { /* ... */ },
    sendRequest: async <TResult>(method, params) => { /* ... */ },
    sendNotification: async (method, params) => { /* ... */ },
    onNotification: (method, handler) => { /* ... */ },
    stop: async () => { /* ... */ },
  }
}
```

클로저 기반 팩토리 패턴으로 각 서버 프로세스의 생명주기를 관리한다. `vscode-jsonrpc`를 사용하여 stdio 기반 JSON-RPC 통신을 수행하며, `onCrash` 콜백으로 비정상 종료 시 복구를 지원한다.

### 8.3 서버 매니저

```typescript
export function createLSPServerManager(): LSPServerManager {
  const servers: Map<string, LSPServerInstance> = new Map()
  const extensionMap: Map<string, string[]> = new Map()
  const openedFiles: Map<string, string> = new Map()

  return {
    initialize: async () => { /* ... */ },
    getServerForFile: (filePath) => { /* 확장자 기반 라우팅 */ },
    ensureServerStarted: async (filePath) => { /* 지연 시작 */ },
    sendRequest: async <T>(filePath, method, params) => { /* ... */ },
    openFile: async (filePath, content) => { /* didOpen 알림 */ },
    changeFile: async (filePath, content) => { /* didChange 알림 */ },
    saveFile: async (filePath) => { /* didSave 알림 */ },
    closeFile: async (filePath) => { /* didClose 알림 */ },
  }
}
```

파일 확장자를 기반으로 적절한 LSP 서버에 요청을 라우팅하며, 파일 열기/변경/저장/닫기 이벤트를 서버에 동기화한다.

### 8.4 서버 인스턴스 (LSPServerInstance)

**위치:** `src/services/lsp/LSPServerInstance.ts`

개별 LSP 서버의 생명주기를 관리하는 래퍼이다. 상태 머신 전이를 추적한다:

```
stopped → starting → running
running → stopping → stopped
any → error (실패 시)
error → starting (재시도 시)
```

일시적 LSP 오류에 대한 지수 백오프 재시도를 내장한다:

```typescript
const LSP_ERROR_CONTENT_MODIFIED = -32801    // 서버 상태 변경 중 (인덱싱 등)
const MAX_RETRIES_FOR_TRANSIENT_ERRORS = 3
const RETRY_BASE_DELAY_MS = 500              // 실제 지연: 500ms, 1000ms, 2000ms
```

`vscode-jsonrpc` 모듈(~129KB)은 LSP 서버가 실제로 인스턴스화될 때만 lazy-require하여 정적 import 체인의 부하를 줄인다.

크래시 복구: `onCrash` 콜백이 상태를 `error`로 전환하여 `ensureServerStarted()`가 다음 사용 시 자동 재시작할 수 있도록 한다. 이 없이는 프로세스가 죽어도 상태가 `running`으로 유지되는 좀비 상태가 발생한다.

### 8.5 진단 레지스트리 (LSPDiagnosticRegistry)

**위치:** `src/services/lsp/LSPDiagnosticRegistry.ts`

LSP 서버에서 비동기적으로 수신하는 `textDocument/publishDiagnostics` 알림을 저장하고 대화에 전달하는 레지스트리이다:

```typescript
// 볼륨 제한 상수
const MAX_DIAGNOSTICS_PER_FILE = 10
const MAX_TOTAL_DIAGNOSTICS = 30
const MAX_DELIVERED_FILES = 500  // LRU 캐시 크기

// 교차 턴 중복 제거: 이미 전달된 진단 추적
const deliveredDiagnostics = new LRUCache<string, Set<string>>({
  max: MAX_DELIVERED_FILES,
})
```

진단 전달 파이프라인:
1. LSP 서버가 `publishDiagnostics` 알림 전송
2. `registerPendingLSPDiagnostic()`이 UUID 키로 진단 저장
3. `checkForLSPDiagnostics()`가 대기 중인 진단 조회
4. `getLSPDiagnosticAttachments()`가 `Attachment[]`로 변환
5. `getAttachments()`가 대화에 자동 전달

심각도별 정렬 (Error=1, Warning=2, Info=3, Hint=4)과 `createDiagnosticKey()`를 사용한 배치 내 + 교차 턴 중복 제거가 적용된다.

### 8.6 수동 피드백 (passiveFeedback.ts)

**위치:** `src/services/lsp/passiveFeedback.ts`

모든 LSP 서버에 `textDocument/publishDiagnostics` 핸들러를 등록하고 진단을 Claude의 시스템으로 라우팅한다:

```typescript
export function formatDiagnosticsForAttachment(
  params: PublishDiagnosticsParams,
): DiagnosticFile[] {
  // file:// URI와 일반 경로 모두 처리
  let uri = params.uri.startsWith('file://')
    ? fileURLToPath(params.uri)
    : params.uri
  // ...
}
```

LSP 심각도(숫자)를 Claude 심각도(문자열)로 매핑하며, 잘못된 URI에 대해 원본 URI로 폴백하는 방어적 처리를 포함한다.

### 8.7 싱글턴 매니저 (manager.ts)

**위치:** `src/services/lsp/manager.ts`

전역 싱글턴으로 LSP 서버 매니저를 관리하며, 초기화 상태를 세대 카운터(`initializationGeneration`)로 추적하여 오래된 초기화 프로미스가 상태를 오염시키는 것을 방지한다:

```typescript
type InitializationState = 'not-started' | 'pending' | 'success' | 'failed'
```

`isBareMode()` (최소 모드)에서는 LSP가 비활성화된다.

### 8.8 설정 (플러그인 전용)

```typescript
export async function getAllLspServers(): Promise<{
  servers: Record<string, ScopedLspServerConfig>
}> {
  const { enabled: plugins } = await loadAllPluginsCacheOnly()
  const results = await Promise.all(
    plugins.map(async plugin => {
      const scopedServers = await getPluginLspServers(plugin, errors)
      return { plugin, scopedServers, errors }
    }),
  )
}
```

LSP 서버는 현재 플러그인을 통해서만 설정 가능하며, 사용자/프로젝트 설정에서는 직접 LSP 서버를 정의할 수 없다. 각 플러그인의 LSP 서버 로딩은 병렬로 수행되어 하나의 플러그인 실패가 다른 플러그인에 영향을 주지 않는다. 후순위 플러그인이 동일 확장자에 대해 서버를 등록하면 `Object.assign` 충돌 우선순위에 따라 덮어쓴다.

---

## 9. 설정 관리

### 9.1 설정 계층 구조 (6단계 우선순위)

`src/utils/settings/constants.ts`에 정의된 5가지 설정 소스와 별도의 정책 설정 내부 우선순위를 합하면 총 6단계 우선순위가 형성된다:

```typescript
export const SETTING_SOURCES = [
  'userSettings',      // ~/.claude/settings.json (전역)
  'projectSettings',   // .claude/settings.json (프로젝트 공유)
  'localSettings',     // .claude/settings.local.json (gitignored)
  'flagSettings',      // --settings CLI 플래그 또는 SDK 인라인 설정
  'policySettings',    // 관리형 설정 (아래 내부 우선순위 참조)
] as const
```

뒤의 소스가 앞의 소스를 오버라이드한다.

**policySettings 내부 우선순위 (First Source Wins)**:

```typescript
function getSettingsForSourceUncached(source: SettingSource): SettingsJson | null {
  if (source === 'policySettings') {
    // 1. 원격 관리형 설정 (API 동기화, 최고 우선순위)
    const remoteSettings = getRemoteManagedSettingsSyncFromCache()
    if (remoteSettings && Object.keys(remoteSettings).length > 0) return remoteSettings

    // 2. 관리자 전용 MDM (macOS plist / Windows HKLM)
    const mdmResult = getMdmSettings()
    if (Object.keys(mdmResult.settings).length > 0) return mdmResult.settings

    // 3. 파일 기반 관리형 설정 (managed-settings.json + 드롭인)
    const { settings: fileSettings } = loadManagedFileSettings()
    if (fileSettings) return fileSettings

    // 4. 사용자 수준 레지스트리 (Windows HKCU, 최저 우선순위)
    const hkcu = getHkcuSettings()
    if (Object.keys(hkcu.settings).length > 0) return hkcu.settings

    return null
  }
}
```

정책 설정은 **첫 번째 존재하는 소스가 전체를 결정**하는 방식이다 (병합이 아닌 배타적 선택).

**Cowork 모드**: `--cowork` 플래그 또는 `CLAUDE_CODE_USE_COWORK_PLUGINS` 환경변수가 활성화되면 사용자 설정 파일이 `settings.json` 대신 `cowork_settings.json`으로 전환된다.

**flagSettings SDK 통합**: `--settings` 파일 경로 외에도 SDK에서 인라인으로 전달된 설정(`getFlagSettingsInline()`)이 병합된다.

### 9.2 관리형 설정 (Managed Settings)

```typescript
export function loadManagedFileSettings(): { settings: SettingsJson | null; errors: ValidationError[] } {
  // 1. managed-settings.json (기본, 최저 우선순위)
  const { settings } = parseSettingsFile(getManagedSettingsFilePath())

  // 2. managed-settings.d/*.json (드롭인, 알파벳 순서로 높은 우선순위)
  const entries = getFsImplementation()
    .readdirSync(dropInDir)
    .filter(d => d.name.endsWith('.json') && !d.name.startsWith('.'))
    .sort()
}
```

systemd/sudoers 드롭인 컨벤션을 따라, 기본 파일(`managed-settings.json`)이 기본값을 제공하고 드롭인 파일(`managed-settings.d/10-otel.json`, `20-security.json` 등)이 알파벳 순서로 커스터마이즈한다. 이를 통해 여러 팀이 독립적으로 정책 조각을 배포할 수 있다.

### 9.3 MDM 원격 관리

**위치:** `src/utils/settings/mdm/`

3-파일 아키텍처로 무거운 의존성을 격리한다:
- `constants.ts` — 공유 상수와 plist 경로 빌더 (zero heavy imports)
- `rawRead.ts` — 서브프로세스 I/O만 (main.tsx 평가 시점에 실행)
- `settings.ts` — 파싱, 캐싱, first-source-wins 로직

**플랫폼별 소스:**

| 플랫폼 | 관리자 전용 (MDM) | 사용자 수준 |
|--------|-------------------|-------------|
| macOS | `/Library/Managed Preferences/com.anthropic.claudecode.plist` (루트 전용) | 해당 없음 |
| Windows | `HKLM\SOFTWARE\Policies\ClaudeCode` (관리자 전용) | `HKCU\SOFTWARE\Policies\ClaudeCode` |
| Linux | 해당 없음 (`/etc/claude-code/managed-settings.json` 사용) | 해당 없음 |

**스타트업 최적화:**

```typescript
export function startMdmSettingsLoad(): void {
  if (mdmLoadPromise) return
  mdmLoadPromise = (async () => {
    // cli.tsx에서 이미 시작된 raw read를 사용하거나, 새로 실행
    const rawPromise = getMdmRawReadPromise() ?? fireRawRead()
    const { mdm, hkcu } = consumeRawReadResult(await rawPromise)
    mdmCache = mdm
    hkcuCache = hkcu
  })()
}
```

`startMdmSettingsLoad()`를 가능한 빨리 호출하여 서브프로세스가 모듈 로딩과 병렬로 실행되도록 하고, `ensureMdmSettingsLoaded()`가 첫 설정 읽기 전에 완료를 보장한다.

### 9.4 원격 관리형 설정 동기화

`src/services/remoteManagedSettings/` 디렉터리는 API를 통한 원격 설정 동기화를 구현한다. `settingsSync/` 서비스와 함께 동작하여 조직 수준의 정책을 실시간으로 반영한다.

### 9.5 설정 검증

`validation.ts`에서 Zod 스키마(`SettingsSchema`)를 사용한 엄격한 설정 검증이 이루어지며, `permissionValidation.ts`는 권한 규칙의 유효성을 검사한다. 유효하지 않은 설정은 경고와 함께 무시되며, `allErrors.ts`에서 모든 소스의 검증 오류를 수집한다.

---

## 10. 기타 서비스

### 10.1 AgentSummary (에이전트 요약)

`src/services/AgentSummary/agentSummary.ts`

코디네이터 모드의 서브에이전트에 대한 주기적(30초) 배경 요약 생성 서비스이다.

```typescript
const SUMMARY_INTERVAL_MS = 30_000

function buildSummaryPrompt(previousSummary: string | null): string {
  return `Describe your most recent action in 3-5 words using present tense (-ing).
Name the file or function, not the branch. Do not use tools.`
}
```

`runForkedAgent()`로 프롬프트 캐시를 공유하면서 3-5 단어의 현재진행형 요약을 생성한다. `forkContextMessages`는 매 틱마다 `getAgentTranscript()`에서 재구성하여 메모리 누수를 방지한다.

캐시 키 일치를 위해 도구를 요청에 포함하되 `canUseTool` 콜백에서 모두 `deny`하는 전략을 사용한다. `maxOutputTokens`를 설정하면 thinking config 불일치로 캐시가 무효화되므로 의도적으로 설정하지 않는다:

```typescript
// 도구를 deny하되, tools:[]로 설정하지 않음 - 캐시 키 불일치 방지
const canUseTool = async () => ({
  behavior: 'deny' as const,
  message: 'No tools needed for summary',
  decisionReason: { type: 'other' as const, reason: 'summary only' },
})
```

메시지가 3개 미만이면 컨텍스트 부족으로 건너뛰고, `filterIncompleteToolCalls()`로 불완전한 도구 호출을 정리한 후 포크한다.

### 10.2 AutoDream (자동 드림)

`src/services/autoDream/`

세션 간 메모리 통합 시스템으로, `/dream` 프롬프트를 포크된 서브에이전트로 실행한다.

```typescript
const DEFAULTS: AutoDreamConfig = {
  minHours: 24,        // 최소 24시간 경과
  minSessions: 5,      // 최소 5개 세션 누적
}
```

게이트 순서 (가장 저렴한 순서부터):
1. **시간 게이트**: `lastConsolidatedAt` 이후 `minHours` 경과 확인 (stat 1회)
2. **세션 게이트**: 마지막 통합 이후 변경된 트랜스크립트 수 >= `minSessions`
3. **잠금 게이트**: 다른 프로세스가 통합 중이 아닌지 확인

**사전 게이트 (isGateOpen)**:

```typescript
function isGateOpen(): boolean {
  if (getKairosActive()) return false   // KAIROS 모드는 disk-skill dream 사용
  if (getIsRemoteMode()) return false
  if (!isAutoMemoryEnabled()) return false
  return isAutoDreamEnabled()
}
```

**잠금 메커니즘** (`consolidationLock.ts`):

잠금 파일의 mtime이 `lastConsolidatedAt` 역할을 하며, 본문에 보유자 PID를 저장한다:

```typescript
const LOCK_FILE = '.consolidate-lock'
const HOLDER_STALE_MS = 60 * 60 * 1000  // 1시간 후 PID 재사용 방지

export async function tryAcquireConsolidationLock(): Promise<number | null> {
  // 두 프로세스가 동시에 잠금 → 마지막 쓰기가 PID 승리 → 패자는 재읽기에서 탈락
  await writeFile(path, String(process.pid))
  const verify = await readFile(path, 'utf8')
  if (parseInt(verify.trim(), 10) !== process.pid) return null  // 레이스 패배
}
```

**통합 프롬프트** (`consolidationPrompt.ts`): 4단계로 구성된다:
1. **Orient** - 메모리 디렉터리 탐색, MEMORY.md 인덱스 읽기
2. **Gather** - 최근 시그널 수집 (일간 로그, 트랜스크립트 grep)
3. **Consolidate** - 기존 토픽 파일에 병합, 상대 날짜를 절대 날짜로 변환
4. **Prune** - MEMORY.md 인덱스를 200라인/25KB 이하로 유지

`tengu_onyx_plover` GrowthBook 설정에서 스케줄링 매개변수를 가져오며, 사용자 설정(`autoDreamEnabled`)이 명시적으로 설정되면 GrowthBook 기본값을 오버라이드한다. `DreamTask`로 작업을 등록하여 UI에서 진행 상태를 추적한다.

**세션 스캔 스로틀**: 시간 게이트가 통과했으나 세션 게이트가 미충족이면 잠금 mtime이 전진하지 않아 매 턴마다 통과한다. 이를 방지하기 위해 10분 간격으로 세션 스캔을 제한한다:

```typescript
const SESSION_SCAN_INTERVAL_MS = 10 * 60 * 1000
```

### 10.3 MagicDocs (매직 문서)

`src/services/MagicDocs/`

`# MAGIC DOC: [제목]` 헤더가 포함된 마크다운 파일을 자동으로 업데이트하는 시스템이다.

```typescript
const MAGIC_DOC_HEADER_PATTERN = /^#\s*MAGIC\s+DOC:\s*(.+)$/im
const ITALICS_PATTERN = /^[_*](.+?)[_*]\s*$/m
```

`FileReadTool`의 리스너로 등록되어 파일이 읽힐 때마다 매직 문서 헤더를 감지하고, post-sampling 훅에서 대화 내용을 반영하여 문서를 자동 업데이트한다. 포크된 에이전트가 `FILE_EDIT_TOOL_NAME`만 사용하여 해당 파일을 수정한다.

### 10.4 PromptSuggestion (프롬프트 제안)

`src/services/PromptSuggestion/`

모델 응답 후 다음 프롬프트를 제안하는 시스템이다.

**활성화 조건 체크 체인** (`shouldEnablePromptSuggestion()`):

```typescript
// 1. 환경변수 오버라이드 (테스트용)
if (isEnvDefinedFalsy(envOverride)) return false
if (isEnvTruthy(envOverride)) return true

// 2. GrowthBook 피처 플래그 (tengu_chomp_inflection)
if (!getFeatureValue_CACHED_MAY_BE_STALE('tengu_chomp_inflection', false)) return false

// 3. 비대화형 모드 (print, 파이프 입력, SDK) → 비활성화
if (getIsNonInteractiveSession()) return false

// 4. 스웜 팀원 → 비활성화 (리더만 제안 표시)
if (isAgentSwarmsEnabled() && isTeammate()) return false
```

**투기적 실행** (`speculation.ts`): 사용자가 제안을 수락할 것을 예측하여 사전에 처리를 시작한다. 최대 20턴, 100메시지로 제한되며, 쓰기 도구(`Edit`, `Write`, `NotebookEdit`)와 읽기 전용 도구(`Read`, `Glob`, `Grep`, `LSP` 등)를 구분하여 안전한 범위 내에서 실행한다. 파일 시스템 오버레이를 사용하며 완료 시 `safeRemoveOverlay()`로 정리한다.

### 10.5 Tips (팁)

`src/services/tips/`

스피너 대기 중 유용한 팁을 표시하는 시스템이다.

```typescript
export async function getTipToShowOnSpinner(context?: TipContext): Promise<Tip | undefined> {
  if (getSettings_DEPRECATED().spinnerTipsEnabled === false) return undefined
  const tips = await getRelevantTips(context)
  return selectTipWithLongestTimeSinceShown(tips)
}
```

- `tipRegistry.ts`: 사용 가능한 팁 목록 관리 (IDE 감지, 마켓플레이스 설치 여부, 모델 지원 등 컨텍스트 기반 필터링)
- `tipHistory.ts`: 팁 표시 이력 추적 (세션 간 지속, `globalConfig.tipsHistory`에 `numStartups` 저장)
- `tipScheduler.ts`: 가장 오래 표시되지 않은 팁을 선택하는 LRU 스케줄링

```typescript
// tipHistory.ts - 세션 번호 기반 이력 추적
export function recordTipShown(tipId: string): void {
  const numStartups = getGlobalConfig().numStartups
  saveGlobalConfig(c => ({
    ...c,
    tipsHistory: { ...c.tipsHistory ?? {}, [tipId]: numStartups }
  }))
}

export function getSessionsSinceLastShown(tipId: string): number {
  const config = getGlobalConfig()
  const lastShown = config.tipsHistory?.[tipId]
  if (!lastShown) return Infinity  // 표시된 적 없음 → 최우선
  return config.numStartups - lastShown
}
```

`spinnerTipsEnabled` 설정으로 비활성화 가능하다. 팁 선택 시 `Infinity`를 반환하는 미표시 팁이 항상 우선되며, 동점인 경우 배열 순서에 따른다.

### 10.6 PolicyLimits (정책 제한)

`src/services/policyLimits/`

조직 수준 정책 제한을 API에서 가져와 CLI 기능을 비활성화하는 서비스이다.

```typescript
export function isPolicyAllowed(policy: string): boolean {
  const restrictions = getRestrictionsFromCache()
  if (!restrictions) {
    if (isEssentialTrafficOnly() && ESSENTIAL_TRAFFIC_DENY_ON_MISS.has(policy)) {
      return false
    }
    return true  // fail open
  }
  const restriction = restrictions[policy]
  if (!restriction) return true  // unknown policy = allowed
  return restriction.allowed
}
```

핵심 설계:
- **Fail Open**: 정책을 가져올 수 없으면 기본 허용 (서비스 가용성 우선)
- **Essential Traffic 예외**: `essential-traffic-only` 모드에서는 `allow_product_feedback` 같은 민감한 정책을 캐시 미스 시 거부 (HIPAA 조직 보호)
- **ETag 캐싱**: `If-None-Match` 헤더로 304 응답 활용
- **백그라운드 폴링**: 1시간 간격으로 정책 변경 감지
- **재시도 로직**: 지수 백오프로 최대 5회 재시도

적격성 판별 (`isPolicyLimitsEligible()`):
- 3P 제공자(Bedrock/Vertex) 또는 커스텀 base URL → 비적격
- Console(API키) 사용자 → 키가 존재하면 모두 적격
- OAuth 사용자 → `CLAUDE_AI_INFERENCE_SCOPE` 필수, Team/Enterprise 구독자만 적격

**초기화 프로미스**: `initializePolicyLimitsLoadingPromise()`가 30초 타임아웃과 함께 로딩 프로미스를 생성하여, `loadPolicyLimits()`가 호출되지 않더라도 데드락을 방지한다:

```typescript
export function initializePolicyLimitsLoadingPromise(): void {
  if (isPolicyLimitsEligible()) {
    loadingCompletePromise = new Promise(resolve => {
      loadingCompleteResolve = resolve
      setTimeout(() => {
        loadingCompleteResolve?.()  // 30초 타임아웃 → 강제 해소
        loadingCompleteResolve = null
      }, LOADING_PROMISE_TIMEOUT_MS)
    })
  }
}
```

**순환 의존성 방지**: `isPolicyLimitsEligible()`은 `getSettings()`나 이를 호출하는 함수를 사용하지 않도록 설계되어, 설정 로딩 중 순환 의존성을 방지한다.

**API 응답 스키마**: 차단된 정책만 포함되며, 키가 없는 정책은 허용으로 간주:

```typescript
export const PolicyLimitsResponseSchema = lazySchema(() =>
  z.object({
    restrictions: z.record(z.string(), z.object({ allowed: z.boolean() })),
  }),
)
```

### 10.7 기타 유틸리티 서비스

- **`tokenEstimation.ts`**: 대략적인 토큰 수 추정 (API 호출 없이)
- **`rateLimitMessages.ts`** / **`rateLimitMocking.ts`**: 요율 제한 메시지 및 테스트용 모킹
- **`claudeAiLimits.ts`**: Claude.ai 구독자 요율 제한 추적
- **`diagnosticTracking.ts`**: 진단 이벤트 추적
- **`internalLogging.ts`**: 내부 Anthropic 직원용 로깅
- **`notifier.ts`**: 사용자 알림 시스템
- **`preventSleep.ts`**: 장시간 작업 중 시스템 절전 방지
- **`voice.ts`** / **`voiceStreamSTT.ts`**: 음성 입력/STT 스트리밍
- **`vcr.ts`**: API 요청/응답 녹화 (디버깅용)
- **`mcpServerApproval.tsx`**: MCP 서버 승인 UI 컴포넌트
- **`awaySummary.ts`**: 부재 시 대화 요약 생성
- **`toolUseSummary/`**: 도구 사용 요약

---

## 부록: 서비스 간 의존성 맵

```
API Client (api/)
  ├── OAuth (oauth/) - 토큰 인증
  ├── Analytics (analytics/) - 이벤트 로깅
  └── Settings (utils/settings/) - 설정 조회

MCP (mcp/)
  ├── OAuth (oauth/) - 원격 서버 인증
  ├── Plugins (plugins/) - 플러그인 MCP 서버
  ├── Settings (utils/settings/) - 정책 적용
  └── Analytics (analytics/) - 연결 이벤트

Compact (compact/)
  ├── API Client (api/) - 요약 생성
  ├── SessionMemory (SessionMemory/) - SM 기반 압축
  └── Analytics (analytics/) - 압축 메트릭

Memory Systems
  ├── SessionMemory → Compact (상호 연동)
  ├── ExtractMemories → AutoDream (메모리 통합)
  ├── TeamMemorySync (원격 동기화)
  │   └── SecretScanner → FileWriteTool/FileEditTool (가드)
  └── memdir (MEMORY.md 엔트리포인트, 타입 분류)

PolicyLimits (policyLimits/)
  ├── OAuth (utils/auth) - 인증 헤더
  └── Settings (utils/settings/) - 설정 독립 (순환 방지)
```

---

## 결론

Claude Code의 서비스 레이어는 다음 설계 원칙을 일관되게 따른다:

1. **Fail Open**: 외부 서비스 장애 시 기본 허용으로 사용자 경험 보호
2. **클로저 기반 상태 캡슐화**: 모듈 수준 전역 상태 대신 팩토리 함수의 클로저에 상태를 격리하여 테스트 용이성 확보
3. **포크된 서브에이전트 패턴**: `runForkedAgent()`로 프롬프트 캐시를 공유하면서 메인 대화에 영향 없는 백그라운드 작업 실행
4. **GrowthBook 기반 원격 제어**: 피처 플래그와 동적 설정으로 코드 배포 없이 기능 제어
5. **PII 보호 타입 시스템**: `never` 타입 마커로 개발자가 의도적으로 민감한 데이터 로깅을 승인하도록 강제
6. **계층적 설정 병합**: 5단계 설정 소스 + MDM + 드롭인 파일로 유연한 정책 관리
7. **회로 차단기**: 연속 실패 시 자동 중단하여 리소스 낭비 방지
