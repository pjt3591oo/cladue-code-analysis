---
layout: default
title: "아키텍처 심층 분석"
description: "Claude Code CLI의 4계층 아키텍처, 부트스트랩 흐름, 상태 관리, 빌드 시스템 상세 분석"
---

# Claude Code CLI 아키텍처 심층 분석

> 본 문서는 Claude Code CLI의 내부 아키텍처를 소스 코드 수준에서 분석한 기술 문서이다. 프로젝트의 진입점부터 UI 렌더링까지의 전체 데이터 흐름, 상태 관리 전략, 빌드 파이프라인, 그리고 핵심 엔진인 QueryEngine의 동작 원리를 상세히 다룬다.

---

## 1. 전체 아키텍처 개요

### 1.1 4계층 아키텍처 모델

Claude Code CLI는 명확한 4계층 구조를 따른다. 각 계층은 단방향 의존성을 유지하며, 상위 계층이 하위 계층을 호출하는 형태로 설계되어 있다.

```
┌─────────────────────────────────────────────────────────────────┐
│  Layer 1: Entrypoints (진입점)                                   │
│  cli.tsx → main.tsx → init.ts                                    │
│  CLI 인자 파싱, 빠른 경로 분기, 부트스트랩 초기화                       │
├─────────────────────────────────────────────────────────────────┤
│  Layer 2: Orchestration (오케스트레이션)                            │
│  QueryEngine.ts → query.ts → services/api/claude.ts             │
│  대화 루프 관리, API 호출, 토큰 예산, 자동 컴팩션                      │
├─────────────────────────────────────────────────────────────────┤
│  Layer 3: Commands & Tools (명령어 및 도구)                        │
│  commands/ (60+ 슬래시 명령) + tools/ (40+ 도구)                   │
│  BashTool, FileEditTool, AgentTool, GrepTool 등                  │
├─────────────────────────────────────────────────────────────────┤
│  Layer 4: UI Rendering (사용자 인터페이스)                          │
│  ink/ (커스텀 터미널 렌더러) + components/ (React 컴포넌트)           │
│  Yoga 레이아웃, 커스텀 Reconciler, 선택/스크롤/포커스                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 계층 간 데이터 흐름 다이어그램

```
사용자 입력 (stdin)
     │
     ▼
┌──────────┐     ┌──────────────┐     ┌─────────────┐
│ cli.tsx   │────▶│  main.tsx     │────▶│  init.ts    │
│ (빠른경로)│     │ (Commander)   │     │ (설정/인증)  │
└──────────┘     └──────┬───────┘     └─────────────┘
                        │
            ┌───────────┼───────────┐
            ▼           ▼           ▼
     ┌──────────┐ ┌──────────┐ ┌──────────────┐
     │  REPL    │ │ Headless │ │ SDK/Agent    │
     │ (대화형) │ │ (-p 모드)│ │ (프로그래밍) │
     └────┬─────┘ └────┬─────┘ └──────┬───────┘
          │            │              │
          └────────────┼──────────────┘
                       ▼
              ┌─────────────────┐
              │  QueryEngine    │
              │  (대화 루프)     │
              └────────┬────────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
   ┌───────────┐ ┌──────────┐ ┌──────────┐
   │ query()   │ │ Tools    │ │ Commands │
   │ API 호출  │ │ 실행     │ │ 처리     │
   └───────────┘ └──────────┘ └──────────┘
          │
          ▼
   ┌───────────────┐
   │ Anthropic API │
   │ (Claude 모델) │
   └───────────────┘
```

### 1.3 디렉토리 구조와 역할

`src/` 디렉토리 아래에는 50개 이상의 최상위 디렉토리와 모듈이 존재한다. 주요 디렉토리의 역할은 다음과 같다:

| 디렉토리 | 역할 | 핵심 파일 |
|----------|------|----------|
| `entrypoints/` | CLI 진입점 및 SDK 엔트리 | `cli.tsx`, `init.ts`, `mcp.ts` |
| `bootstrap/` | 전역 부트스트랩 상태 | `state.ts` (1,758줄) |
| `state/` | React 앱 상태 관리 | `AppStateStore.ts`, `store.ts` |
| `tools/` | 40+ AI 도구 구현 | `BashTool/`, `FileEditTool/` 등 |
| `commands/` | 60+ 슬래시 명령어 | `compact/`, `config/`, `commit.ts` 등 |
| `services/` | 외부 서비스 통합 | `api/`, `mcp/`, `analytics/` |
| `ink/` | 커스텀 터미널 UI 프레임워크 | `ink.tsx`, `reconciler.ts`, `dom.ts` |
| `components/` | React UI 컴포넌트 | `App.tsx`, `REPL.tsx` 등 |
| `utils/` | 공유 유틸리티 | `auth.ts`, `config.ts`, `model/` |
| `query/` | 쿼리 루프 보조 모듈 | `config.js`, `deps.js`, `tokenBudget.js` |
| `coordinator/` | 코디네이터 모드 | 멀티 에이전트 오케스트레이션 |
| `bridge/` | 원격 제어 브릿지 | WebSocket 기반 원격 접속 |
| `daemon/` | 백그라운드 데몬 | 장기 실행 감독자 프로세스 |
| `plugins/` | 플러그인 시스템 | 번들 플러그인 초기화 |
| `skills/` | 스킬 시스템 | 번들 스킬 초기화 |
| `context/` | React Context 제공자 | `stats.js`, `fpsMetrics.js` |
| `remote/` | 원격 세션 관리 | `RemoteSessionManager.js` |
| `migrations/` | 설정 마이그레이션 | 버전 간 설정 이전 |

---

## 2. 부트스트랩 및 초기화 흐름

### 2.1 진입점 체인: cli.tsx → main.tsx → init.ts

Claude Code CLI의 부트스트랩은 세 파일을 순차적으로 거치며, 각 단계에서 점진적으로 더 많은 모듈을 로드한다. 이 설계의 핵심 원칙은 **"필요한 시점까지 로드를 지연시켜 빠른 경로의 응답 시간을 최소화"**하는 것이다.

#### Phase 0: cli.tsx - 최소 로드 진입점

`cli.tsx`는 전체 애플리케이션의 최초 진입점이다. 이 파일의 핵심 설계 원칙은 **제로 임포트 빠른 경로(zero-import fast path)**를 보장하는 것이다.

```typescript
// src/entrypoints/cli.tsx (최상단)
import { feature } from 'bun:bundle';

// Corepack 자동 고정 버그 수정
process.env.COREPACK_ENABLE_AUTO_PIN = '0';

// CCR 환경에서 자식 프로세스 힙 크기 설정
if (process.env.CLAUDE_CODE_REMOTE === 'true') {
  const existing = process.env.NODE_OPTIONS || '';
  process.env.NODE_OPTIONS = existing
    ? `${existing} --max-old-space-size=8192`
    : '--max-old-space-size=8192';
}
```

최초 실행 시 `bun:bundle`의 `feature()` 함수만 임포트된다. 이후 `ABLATION_BASELINE` 피처 플래그가 활성화되어 있으면 여러 환경 변수를 자동으로 설정하여 실험적 소거(ablation) 기준선을 구성한다.

#### Phase 0.5: 빠른 경로 분기

`main()` 함수 내에서 CLI 인자를 분석하여 전체 CLI 로드가 필요 없는 경우 즉시 반환한다:

```typescript
async function main(): Promise<void> {
  const args = process.argv.slice(2);

  // 빠른 경로 1: --version (모듈 로드 제로)
  if (args.length === 1 && (args[0] === '--version' || args[0] === '-v')) {
    console.log(`${MACRO.VERSION} (Claude Code)`);
    return;
  }

  // 빠른 경로 2: 시작 프로파일러 로드 후 분기
  const { profileCheckpoint } = await import('../utils/startupProfiler.js');
  profileCheckpoint('cli_entry');

  // 빠른 경로 3: --dump-system-prompt (시스템 프롬프트 덤프)
  if (feature('DUMP_SYSTEM_PROMPT') && args[0] === '--dump-system-prompt') {
    // ...모델 해석, 시스템 프롬프트 생성, 출력 후 반환
    return;
  }

  // 빠른 경로 4: Chrome MCP 서버
  if (process.argv[2] === '--claude-in-chrome-mcp') { /* ... */ return; }

  // 빠른 경로 5: 데몬 워커 (--daemon-worker)
  if (feature('DAEMON') && args[0] === '--daemon-worker') { /* ... */ return; }

  // 빠른 경로 6: 브릿지 모드 (remote-control)
  if (feature('BRIDGE_MODE') && (args[0] === 'remote-control' || ...)) { /* ... */ return; }

  // 빠른 경로 7: 데몬 메인 (daemon)
  if (feature('DAEMON') && args[0] === 'daemon') { /* ... */ return; }

  // 빠른 경로 8: 백그라운드 세션 (ps, logs, attach, kill, --bg)
  if (feature('BG_SESSIONS') && (...)) { /* ... */ return; }
}
```

각 빠른 경로는 `feature()` 가드로 보호되어, 외부 빌드에서는 빌드 타임에 Dead Code Elimination(DCE)이 적용된다. 이것이 `bun:bundle`의 핵심 역할이다.

#### Phase 1: main.tsx - 전체 CLI 초기화

`cli.tsx`의 빠른 경로에 해당하지 않으면 `main.tsx`가 동적 임포트된다. 이 파일은 **135ms 이상의 임포트 평가 시간**을 가지며, 이를 최적화하기 위해 사이드 이펙트 임포트를 최상단에서 병렬 실행한다:

```typescript
// src/main.tsx (최상단 - 사이드 이펙트 먼저)
import { profileCheckpoint } from './utils/startupProfiler.js';
profileCheckpoint('main_tsx_entry');

// MDM 서브프로세스를 먼저 발사 (plutil/reg query 병렬 실행)
import { startMdmRawRead } from './utils/settings/mdm/rawRead.js';
startMdmRawRead();

// macOS 키체인 프리페치 (OAuth + 레거시 API 키 병렬 읽기, ~65ms 절약)
import { ensureKeychainPrefetchCompleted, startKeychainPrefetch }
  from './utils/secureStorage/keychainPrefetch.js';
startKeychainPrefetch();
```

이 세 가지 사이드 이펙트는 나머지 ~200줄의 임포트가 평가되는 동안 **병렬로** 실행된다. `startMdmRawRead()`는 macOS의 `plutil` 또는 Windows의 `reg query` 서브프로세스를, `startKeychainPrefetch()`는 macOS 키체인의 두 항목(OAuth 토큰 + 레거시 API 키)을 동시에 읽는다.

`main.tsx`는 `@commander-js/extra-typings`의 `Command`를 사용하여 CLI 옵션을 정의한다. 주요 옵션으로는 `--print`(비대화형), `--resume`(세션 재개), `--model`(모델 지정), `--permission-mode`(권한 모드), `--settings`(설정 파일), `--agent`(에이전트 지정) 등이 있다.

#### Phase 2: init.ts - 설정 및 텔레메트리 초기화

`init()` 함수는 `memoize`로 감싸져 있어 반복 호출을 방지한다:

```typescript
// src/entrypoints/init.ts
export const init = memoize(async (): Promise<void> => {
  profileCheckpoint('init_function_start');

  // 1. 설정 시스템 활성화
  enableConfigs();

  // 2. 안전한 환경 변수만 먼저 적용 (신뢰 대화 이전)
  applySafeConfigEnvironmentVariables();

  // 3. CA 인증서 설정 (TLS 연결 이전에 필수)
  applyExtraCACertsFromConfig();

  // 4. mTLS 설정
  configureGlobalMTLS();

  // 5. 프록시 에이전트 설정
  configureGlobalAgents();

  // 6. 정책 제한 로드 시작
  initializePolicyLimitsLoadingPromise();

  // 7. 원격 관리 설정 로드 시작
  initializeRemoteManagedSettingsLoadingPromise();

  // 8. 텔레메트리 초기화 (OpenTelemetry ~400KB 지연 로드)
  // ...
});
```

### 2.2 마이그레이션 시스템

`main.tsx`에는 버전 간 설정 마이그레이션을 관리하는 시스템이 있다. 현재 마이그레이션 버전은 `CURRENT_MIGRATION_VERSION = 11`이며, 다음 마이그레이션이 순차적으로 실행된다:

```typescript
function runMigrations(): void {
  if (getGlobalConfig().migrationVersion !== CURRENT_MIGRATION_VERSION) {
    migrateAutoUpdatesToSettings();
    migrateBypassPermissionsAcceptedToSettings();
    migrateEnableAllProjectMcpServersToSettings();
    resetProToOpusDefault();
    migrateSonnet1mToSonnet45();
    migrateLegacyOpusToCurrent();
    migrateSonnet45ToSonnet46();
    migrateOpusToOpus1m();
    migrateReplBridgeEnabledToRemoteControlAtStartup();
    // feature 가드가 있는 조건부 마이그레이션
    if (feature('TRANSCRIPT_CLASSIFIER')) {
      resetAutoModeOptInForDefaultOffer();
    }
    saveGlobalConfig(prev => ({ ...prev, migrationVersion: CURRENT_MIGRATION_VERSION }));
  }
}
```

### 2.3 지연 프리페치 시스템

첫 번째 렌더링 이후에 실행되는 `startDeferredPrefetches()` 함수는 사용자가 타이핑하는 동안 백그라운드에서 캐시를 워밍업한다:

```typescript
export function startDeferredPrefetches(): void {
  // --bare 모드에서는 모든 프리페치 건너뛰기
  if (isBareMode()) return;

  // 프로세스 생성 프리페치 (첫 API 호출 시 소비)
  void initUser();
  void getUserContext();
  prefetchSystemContextIfSafe();       // git 상태 등
  void getRelevantTips();
  void countFilesRoundedRg(getCwd()); // ripgrep으로 파일 수 카운트

  // AWS/GCP 자격증명 프리페치
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK)) {
    void prefetchAwsCredentialsAndBedRockInfoIfSafe();
  }

  // 분석 및 피처 플래그 초기화
  void initializeAnalyticsGates();
  void prefetchOfficialMcpUrls();
  void refreshModelCapabilities();

  // 파일 변경 감지기 초기화
  void settingsChangeDetector.initialize();
  void skillChangeDetector.initialize();
}
```

---

## 3. 상태 관리 아키텍처

Claude Code의 상태 관리는 **이중 레이어 구조**로 설계되어 있다. 하위 레이어는 전역 Bootstrap State, 상위 레이어는 React-연동 AppState Store이다.

### 3.1 전역 Bootstrap State (src/bootstrap/state.ts)

`bootstrap/state.ts`는 1,758줄 규모의 핵심 모듈로, 애플리케이션의 **임포트 DAG(Directed Acyclic Graph)의 리프 노드**에 위치한다. 이 설계는 의도적이다 -- 부트스트랩 상태는 어떤 다른 `src/` 모듈도 임포트하지 않아야(최소한의 예외만 허용) 순환 의존성을 방지할 수 있다.

#### State 타입 정의 (150+ 속성)

`State` 타입은 150개 이상의 속성을 포함하며, 크게 다음 카테고리로 분류된다:

**세션 식별 및 경로:**
```typescript
type State = {
  originalCwd: string           // 시작 시 원본 작업 디렉토리
  projectRoot: string           // 안정적 프로젝트 루트 (시작 시 1회 설정)
  cwd: string                   // 현재 작업 디렉토리
  sessionId: SessionId          // UUID 형태 세션 ID
  parentSessionId: SessionId | undefined  // 세션 계보 추적
  sessionProjectDir: string | null        // 트랜스크립트 디렉토리
  // ...
}
```

**비용 및 사용량 추적:**
```typescript
{
  totalCostUSD: number
  totalAPIDuration: number
  totalAPIDurationWithoutRetries: number
  totalToolDuration: number
  turnHookDurationMs: number
  turnToolDurationMs: number
  turnClassifierDurationMs: number
  turnToolCount: number
  turnHookCount: number
  totalLinesAdded: number
  totalLinesRemoved: number
  modelUsage: { [modelName: string]: ModelUsage }
  // ...
}
```

**모델 및 세션 설정:**
```typescript
{
  mainLoopModelOverride: ModelSetting | undefined
  initialMainLoopModel: ModelSetting
  modelStrings: ModelStrings | null
  isInteractive: boolean
  kairosActive: boolean              // Assistant 모드 활성화
  strictToolResultPairing: boolean   // HFI용 엄격 모드
  userMsgOptIn: boolean
  clientType: string                 // 'cli' | 'sdk' 등
  sessionSource: string | undefined
  // ...
}
```

**텔레메트리 상태 (OpenTelemetry 연동):**
```typescript
{
  meter: Meter | null
  sessionCounter: AttributedCounter | null
  locCounter: AttributedCounter | null
  costCounter: AttributedCounter | null
  tokenCounter: AttributedCounter | null
  loggerProvider: LoggerProvider | null
  eventLogger: ReturnType<typeof logs.getLogger> | null
  meterProvider: MeterProvider | null
  tracerProvider: BasicTracerProvider | null
  // ...
}
```

**캐시 및 래치(Latch) 상태:**
```typescript
{
  promptCache1hAllowlist: string[] | null
  promptCache1hEligible: boolean | null
  afkModeHeaderLatched: boolean | null    // AFK 모드 헤더 고정
  fastModeHeaderLatched: boolean | null   // 빠른 모드 헤더 고정
  cacheEditingHeaderLatched: boolean | null
  thinkingClearLatched: boolean | null
  lastApiCompletionTimestamp: number | null
  pendingPostCompaction: boolean
  // ...
}
```

래치(Latch) 패턴은 특히 주목할 만하다. `afkModeHeaderLatched`를 예로 들면, 자동 모드가 한 번 활성화되면 세션 동안 계속 해당 베타 헤더를 전송한다. 이는 Shift+Tab으로 토글할 때 **프롬프트 캐시(약 50-70K 토큰)를 무효화하지 않기 위함**이다.

#### 초기화 로직

```typescript
function getInitialState(): State {
  let resolvedCwd = '';
  if (typeof process !== 'undefined' && typeof process.cwd === 'function') {
    const rawCwd = cwd();
    try {
      resolvedCwd = realpathSync(rawCwd).normalize('NFC');
    } catch {
      // CloudStorage 마운트에서 EPERM 발생 시 폴백
      resolvedCwd = rawCwd.normalize('NFC');
    }
  }
  const state: State = {
    originalCwd: resolvedCwd,
    projectRoot: resolvedCwd,
    totalCostUSD: 0,
    // ... 150+ 속성 초기화
    sessionId: randomUUID() as SessionId,
    clientType: 'cli',
    allowedSettingSources: [
      'userSettings', 'projectSettings', 'localSettings',
      'flagSettings', 'policySettings',
    ],
    // ...
  };
  return state;
}

// 모듈 최상위 수준에서 단일 인스턴스 생성
const STATE: State = getInitialState();
```

`STATE`는 모듈 수준 상수로, **싱글턴 패턴**을 따른다. 모든 getter/setter 함수(`getSessionId()`, `setCwd()` 등)는 이 단일 객체를 조작한다. `resetStateForTests()` 함수로 테스트 간 격리가 가능하다.

#### 세션 전환 메커니즘

```typescript
export function switchSession(
  sessionId: SessionId,
  projectDir: string | null = null,
): void {
  // 이전 세션의 plan-slug 항목 제거 (Map 크기 제한)
  STATE.planSlugCache.delete(STATE.sessionId);
  STATE.sessionId = sessionId;
  STATE.sessionProjectDir = projectDir;
  sessionSwitched.emit(sessionId);  // Signal 기반 이벤트 발행
}

// Signal 패턴: 리스너 등록을 위한 구독 메서드 노출
const sessionSwitched = createSignal<[id: SessionId]>();
export const onSessionSwitch = sessionSwitched.subscribe;
```

부트스트랩 모듈은 import DAG의 리프이므로 리스너를 직접 임포트할 수 없다. 대신 `createSignal()`을 사용하여 리스너들이 자신을 등록하는 역방향 의존성 패턴을 사용한다.

### 3.2 AppState Store (Zustand 유사 커스텀 스토어)

`src/state/store.ts`는 단 35줄의 미니멀한 반응형 스토어 구현이다:

```typescript
// src/state/store.ts
type Listener = () => void;
type OnChange<T> = (args: { newState: T; oldState: T }) => void;

export type Store<T> = {
  getState: () => T;
  setState: (updater: (prev: T) => T) => void;
  subscribe: (listener: Listener) => () => void;
};

export function createStore<T>(
  initialState: T,
  onChange?: OnChange<T>,
): Store<T> {
  let state = initialState;
  const listeners = new Set<Listener>();

  return {
    getState: () => state,
    setState: (updater: (prev: T) => T) => {
      const prev = state;
      const next = updater(prev);
      if (Object.is(next, prev)) return;  // 참조 동등성 검사로 불필요한 업데이트 방지
      state = next;
      onChange?.({ newState: next, oldState: prev });
      for (const listener of listeners) listener();
    },
    subscribe: (listener: Listener) => {
      listeners.add(listener);
      return () => listeners.delete(listener);
    },
  };
}
```

이 구현은 Zustand의 핵심 패턴과 동일하지만, 외부 의존성 없이 자체 구현되었다. `Object.is()` 비교를 통해 상태가 실제로 변경되지 않았을 때 리스너 호출을 건너뛴다.

### 3.3 AppState 타입 구조 (450+ 줄)

`AppStateStore.ts`의 `AppState` 타입은 UI 계층의 전체 상태를 정의한다:

```typescript
export type AppState = DeepImmutable<{
  settings: SettingsJson
  verbose: boolean
  mainLoopModel: ModelSetting
  statusLineText: string | undefined
  toolPermissionContext: ToolPermissionContext
  agent: string | undefined
  kairosEnabled: boolean
  remoteSessionUrl: string | undefined
  remoteConnectionStatus: 'connecting' | 'connected' | 'reconnecting' | 'disconnected'
  replBridgeEnabled: boolean
  replBridgeConnected: boolean
  replBridgeSessionActive: boolean
  // ... 더 많은 불변 속성
}> & {
  // DeepImmutable에서 제외되는 가변 속성 (함수 타입 포함)
  tasks: { [taskId: string]: TaskState }
  agentNameRegistry: Map<string, AgentId>
  mcp: {
    clients: MCPServerConnection[]
    tools: Tool[]
    commands: Command[]
    resources: Record<string, ServerResource[]>
    pluginReconnectKey: number
  }
  plugins: {
    enabled: LoadedPlugin[]
    disabled: LoadedPlugin[]
    commands: Command[]
    errors: PluginError[]
    installationStatus: { /* ... */ }
    needsRefresh: boolean
  }
  fileHistory: FileHistoryState
  attribution: AttributionState
  speculation: SpeculationState
  // ... VM 컨텍스트, 팀 컨텍스트, inbox 등
};
```

`DeepImmutable<T>` 래퍼는 대부분의 상태를 불변으로 만들지만, `TaskState`처럼 함수 타입을 포함하는 속성은 교차 타입(`&`)으로 제외된다.

### 3.4 onChangeAppState: 전역 상태 변경 반응기

```typescript
// src/state/onChangeAppState.ts
export function onChangeAppState({
  newState, oldState
}: { newState: AppState; oldState: AppState }) {
  // 권한 모드 변경 감지 → CCR/SDK 동기화
  const prevMode = oldState.toolPermissionContext.mode;
  const newMode = newState.toolPermissionContext.mode;
  if (prevMode !== newMode) {
    const prevExternal = toExternalPermissionMode(prevMode);
    const newExternal = toExternalPermissionMode(newMode);
    if (prevExternal !== newExternal) {
      notifySessionMetadataChanged({
        permission_mode: newExternal,
        is_ultraplan_mode: /* ... */,
      });
    }
    notifyPermissionModeChanged(newMode);
  }

  // 모델 변경 감지
  if (newState.mainLoopModel !== oldState.mainLoopModel && newState.mainLoopModel === null) {
    updateSettingsForSource('userSettings', { model: undefined });
  }
  // ...
}
```

이 함수는 `createStore()`의 `onChange` 콜백으로 등록되어, **모든 `setState` 호출에서 자동으로 실행**된다. 기존에는 8개 이상의 개별 경로에서 수동으로 동기화하던 것을 단일 진입점으로 통합했다.

### 3.5 React Context Provider 체인

```typescript
// src/components/App.tsx (React 19 Compiler 출력)
export function App(t0) {
  const $ = _c(9);  // React Compiler 캐시 슬롯
  const { getFpsMetrics, stats, initialState, children } = t0;

  // Provider 체인: FpsMetricsProvider → StatsProvider → AppStateProvider
  let t1;
  if ($[0] !== children || $[1] !== initialState) {
    t1 = <AppStateProvider initialState={initialState}
                           onChangeAppState={onChangeAppState}>
           {children}
         </AppStateProvider>;
    $[0] = children; $[1] = initialState; $[2] = t1;
  } else { t1 = $[2]; }

  let t2;
  if ($[3] !== stats || $[4] !== t1) {
    t2 = <StatsProvider store={stats}>{t1}</StatsProvider>;
    $[3] = stats; $[4] = t1; $[5] = t2;
  } else { t2 = $[5]; }

  let t3;
  if ($[6] !== getFpsMetrics || $[7] !== t2) {
    t3 = <FpsMetricsProvider getFpsMetrics={getFpsMetrics}>{t2}</FpsMetricsProvider>;
    $[6] = getFpsMetrics; $[7] = t2; $[8] = t3;
  } else { t3 = $[8]; }

  return t3;
}
```

Provider 체인은 바깥부터 안쪽으로: `FpsMetricsProvider` → `StatsProvider` → `AppStateProvider`이다. React 19 Compiler에 의해 자동 메모이제이션되어, 각 Provider는 입력이 변경될 때만 재생성된다.

### 3.6 상태 변경 흐름 다이어그램

```
사용자 액션 (키 입력, 명령 실행 등)
     │
     ▼
┌────────────────────┐
│ React 컴포넌트     │
│ (useAppState hook) │
└─────────┬──────────┘
          │ setAppState(updater)
          ▼
┌────────────────────┐
│ Store.setState()   │
│ Object.is() 검사   │──── 동일 참조 → 무시
└─────────┬──────────┘
          │ 상태 변경됨
          ├────────────────────────┐
          ▼                        ▼
┌──────────────────┐    ┌───────────────────────┐
│ onChangeAppState │    │ listeners.forEach()   │
│ - CCR 동기화     │    │ - React 리렌더링 트리거│
│ - SDK 상태 전파  │    │ - UI 업데이트         │
│ - 설정 저장      │    └───────────────────────┘
└──────────────────┘
```

---

## 4. 모듈 의존성 구조

### 4.1 임포트 DAG와 순환 의존성 회피

Claude Code는 수백 개의 모듈로 구성되며, 순환 의존성은 런타임 오류의 주요 원인이 된다. 이를 방지하기 위한 세 가지 핵심 전략이 사용된다:

#### 전략 1: lazy require 패턴

`main.tsx`에서 광범위하게 사용되는 패턴이다:

```typescript
// main.tsx - 순환 의존성 방지를 위한 지연 require
const getTeammateUtils = () =>
  require('./utils/teammate.js') as typeof import('./utils/teammate.js');
const getTeammatePromptAddendum = () =>
  require('./utils/swarm/teammatePromptAddendum.js')
    as typeof import('./utils/swarm/teammatePromptAddendum.js');
const getTeammateModeSnapshot = () =>
  require('./utils/swarm/backends/teammateModeSnapshot.js')
    as typeof import('./utils/swarm/backends/teammateModeSnapshot.js');
```

주석에서 명확히 설명하듯: *"Lazy require to avoid circular dependency: teammate.ts -> AppState.tsx -> ... -> main.tsx"*. `require()`는 호출 시점에만 평가되므로, 모듈 초기화 시점의 순환을 끊는다.

#### 전략 2: 부트스트랩 격리 규칙

`bootstrap/state.ts`에는 특별한 ESLint 규칙이 적용된다:

```typescript
// bootstrap/state.ts 상단 주석
// eslint-disable-next-line custom-rules/bootstrap-isolation
import { randomUUID } from 'src/utils/crypto.js';
```

`bootstrap-isolation` 규칙은 `./` 또는 `/` 접두사의 임포트만 허용한다. `src/` 경로 별칭 임포트는 이 규칙을 우회하며, 명시적으로 비활성화해야 한다.

#### 전략 3: 동적 임포트를 통한 컴포넌트 분리

```typescript
// QueryEngine.ts 내부
const messageSelector =
  (): typeof import('src/components/MessageSelector.js') =>
    require('src/components/MessageSelector.js');
```

`MessageSelector.tsx`는 React와 Ink를 임포트하는데, 이 모듈들은 QueryEngine의 headless 경로에서는 불필요하다. 팩토리 함수로 감싸서 실제 메시지 필터링 시점에만 로드한다.

### 4.2 Feature Flag 시스템과 Dead Code Elimination

`bun:bundle`의 `feature()` 함수는 **빌드 타임 조건부 코드 포함/제외** 메커니즘이다:

```typescript
// Bun 빌드 시: feature('DAEMON') → true 또는 false (빌드 설정에 따라)
// 외부 빌드 시 (build.mjs): feature() → 항상 false

// 사용 패턴 1: 조건부 임포트
const coordinatorModeModule = feature('COORDINATOR_MODE')
  ? require('./coordinator/coordinatorMode.js')
  : null;

// 사용 패턴 2: 조건부 코드 블록
if (feature('HISTORY_SNIP') && /* 런타임 조건 */) {
  // snip 컴팩션 로직
}

// 사용 패턴 3: 진입점 빠른 경로
if (feature('DAEMON') && args[0] === 'daemon') {
  const { daemonMain } = await import('../daemon/main.js');
  await daemonMain(args.slice(1));
  return;
}
```

외부 빌드(`build.mjs`)에서 `feature()`가 항상 `false`를 반환하므로, JavaScript 엔진(또는 최소화기)이 이 코드를 완전히 제거할 수 있다. 이는 다음 Feature Flag들에 적용된다:

- `ABLATION_BASELINE` - 실험적 소거 기준선
- `DUMP_SYSTEM_PROMPT` - 시스템 프롬프트 덤프
- `DAEMON` - 백그라운드 데몬
- `BRIDGE_MODE` - 원격 제어 브릿지
- `BG_SESSIONS` - 백그라운드 세션
- `COORDINATOR_MODE` - 코디네이터 모드
- `KAIROS` - Assistant 모드
- `HISTORY_SNIP` - 히스토리 스닙 컴팩션
- `REACTIVE_COMPACT` - 반응형 컴팩션
- `CONTEXT_COLLAPSE` - 컨텍스트 축소
- `EXPERIMENTAL_SKILL_SEARCH` - 실험적 스킬 검색
- `TEMPLATES` - 작업 템플릿
- `TRANSCRIPT_CLASSIFIER` - 자동 모드 분류기
- `CHICAGO_MCP` - 컴퓨터 사용 MCP

---

## 5. 빌드 시스템 상세

### 5.1 이중 빌드 전략

Claude Code는 두 가지 빌드 경로를 가진다:

1. **내부 빌드 (Bun)**: `bun:bundle` 네이티브 번들러를 사용, `feature()` 플래그 기반 트리 셰이킹
2. **외부 빌드 (build.mjs)**: esbuild를 사용한 트랜스파일 전용 빌드

### 5.2 build.mjs: 외부 빌드 파이프라인

`build.mjs`는 7단계 파이프라인으로 구성된다:

#### Step 0: 이전 빌드 정리
```javascript
if (existsSync(DIST)) {
  rmSync(DIST, { recursive: true });
}
```

#### Step 1: 소스 파일 탐색
```javascript
const srcFiles = walkDir(srcDir, ['.ts', '.tsx']);
const vendorFiles = existsSync(vendorDir) ? walkDir(vendorDir, ['.ts', '.tsx']) : [];
const allFiles = [...srcFiles, ...vendorFiles];
```

`walkDir()` 함수는 `node_modules`, `dist`, `.git`, `typings` 디렉토리를 제외하고 모든 TypeScript/TSX 파일을 재귀적으로 수집한다.

#### Step 2: esbuild 비번들 트랜스파일
```javascript
await esbuild.build({
  entryPoints: allFiles,
  outdir: DIST,
  outbase: __dirname,
  format: 'esm',
  platform: 'node',
  target: 'node18',
  jsx: 'automatic',
  bundle: false,           // 핵심: 번들링 비활성화
  define: {
    'MACRO.VERSION': JSON.stringify(pkg.version),
    'MACRO.PACKAGE_URL': JSON.stringify(pkg.homepage),
    'MACRO.NATIVE_PACKAGE_URL': JSON.stringify('...'),
    'MACRO.FEEDBACK_CHANNEL': JSON.stringify('...'),
  },
});
```

**`bundle: false`가 핵심이다.** esbuild는 번들링 없이 각 파일을 개별적으로 TypeScript에서 JavaScript로 트랜스파일한다. `MACRO.*` 상수는 빌드 타임에 실제 값으로 인라인된다. 이 접근 방식은 디렉토리 구조를 보존하며, Node.js의 모듈 해석 체계와 호환된다.

#### Step 3: 포스트 프로세싱 파이프라인

esbuild 플러그인은 번들 모드에서만 동작하므로, 출력 파일을 직접 후처리한다:

**3a. bun:bundle / bun:ffi 심 교체:**
```javascript
const BUN_BUNDLE_SHIM = `const feature = (name) => false;`;
const BUN_FFI_SHIM = `const dlopen = () => { throw new Error("bun:ffi not available"); };
const ptr = () => 0;
// ...`;

// import { feature } from "bun:bundle"; → const feature = (name) => false;
code = code.replace(
  /import\s*\{[^}]*\}\s*from\s*["']bun:bundle["']\s*;?/g,
  BUN_BUNDLE_SHIM
);
```

이 단계가 `feature() → false` DCE의 핵심이다. 외부 빌드에서는 모든 `feature()` 호출이 `false`를 반환하므로, 내부 전용 코드 경로는 런타임에 접근되지 않는다.

**3b. bare `src/` 임포트를 상대 경로로 재작성:**
```javascript
code = code.replace(
  /(from\s+["'])src\/([^"']+)(["'])/g,
  (match, prefix, importPath, suffix) => {
    let rel = relative(fileDirRelToSrc, targetFromSrc);
    if (!rel.startsWith('.')) rel = './' + rel;
    return prefix + rel + suffix;
  }
);
```

TypeScript의 `tsconfig.json`에서 `"baseUrl": "."` 및 `"paths": { "src/*": ["./src/*"] }`로 `src/` 경로 별칭을 사용하지만, Node.js는 이를 해석하지 못한다. 이 단계에서 상대 경로로 변환한다.

**3c. .jsx → .js 확장자 수정:**
```javascript
const updated = code
  .replace(/(from\s+["'][^"']*?)\.jsx(["'])/g, '$1.js$2')
  .replace(/(import\s*\(\s*["'][^"']*?)\.jsx(["']\s*\))/g, '$1.js$2');
```

**3c2. .d.ts 임포트 제거:**
```javascript
code.replace(/^import\s+.*["'][^"']*\.d\.ts["']\s*;?\s*$/gm,
  '// [stripped .d.ts import]');
```

**3d. 누락 내부 모듈 스텁 생성:**
```javascript
// 임포트된 상대 경로가 존재하지 않으면 빈 ESM 스텁 생성
if (!existsSync(resolved)) {
  writeFileSync(resolved,
    '// Auto-generated empty stub for missing internal module\nexport default null;\n');
}
```

**3e. @ant/* 내부 패키지 런타임 심 생성:**
```javascript
const internalPackages = [
  '@ant/claude-for-chrome-mcp',
  '@ant/computer-use-input',
  '@ant/computer-use-mcp',
  '@anthropic-ai/claude-agent-sdk',
  'image-processor-napi',
  'audio-capture-napi',
  // ...
];
```

각 패키지에 대해 `node_modules/` 아래에 스텁 `package.json`과 `index.js`를 생성한다.

#### Step 4: 비-TS 에셋 복사
JSON, Markdown, YAML, HTML, CSS, SVG, PNG 파일을 `dist/`로 복사한다.

#### Step 5: CLI 엔트리포인트 생성
```javascript
const cliEntry = `#!/usr/bin/env node
import './dist/src/entrypoints/cli.js';`;
writeFileSync(join(__dirname, 'cli.js'), cliEntry, { mode: 0o755 });
```

### 5.3 TypeScript 설정 분석

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "esModuleInterop": true,
    "allowImportingTsExtensions": true,
    "noEmit": true,
    "strict": false,
    "baseUrl": ".",
    "paths": {
      "bun:bundle": ["./src/typings/bun-bundle.d.ts"],
      "bun:ffi": ["./src/typings/bun-ffi.d.ts"],
      "src/*": ["./src/*"],
      "@ant/computer-use-mcp": ["./src/typings/@ant/computer-use-mcp/index.d.ts"],
      // ...
    }
  },
  "include": ["src/**/*", "vendor/**/*"]
}
```

주요 설정 포인트:
- `moduleResolution: "bundler"` — Bun/esbuild의 모듈 해석 전략 사용
- `allowImportingTsExtensions: true` — `.ts` 확장자 직접 임포트 허용
- `noEmit: true` — TypeScript 자체는 타입 검사만, 실제 빌드는 esbuild/Bun이 담당
- `strict: false` — 점진적 타입 적용 (1,700+ 파일 규모)

---

## 6. QueryEngine 핵심 분석

### 6.1 클래스 구조

`QueryEngine`은 하나의 대화(conversation)에 대한 쿼리 생명주기와 세션 상태를 소유한다:

```typescript
export class QueryEngine {
  private config: QueryEngineConfig;
  private mutableMessages: Message[];
  private abortController: AbortController;
  private permissionDenials: SDKPermissionDenial[];
  private totalUsage: NonNullableUsage;
  private hasHandledOrphanedPermission = false;
  private readFileState: FileStateCache;
  private discoveredSkillNames = new Set<string>();
  private loadedNestedMemoryPaths = new Set<string>();

  constructor(config: QueryEngineConfig) {
    this.config = config;
    this.mutableMessages = config.initialMessages ?? [];
    this.abortController = config.abortController ?? createAbortController();
    this.permissionDenials = [];
    this.readFileState = config.readFileCache;
    this.totalUsage = EMPTY_USAGE;
  }
}
```

### 6.2 QueryEngineConfig: 엔진 설정

```typescript
export type QueryEngineConfig = {
  cwd: string;
  tools: Tools;
  commands: Command[];
  mcpClients: MCPServerConnection[];
  agents: AgentDefinition[];
  canUseTool: CanUseToolFn;
  getAppState: () => AppState;
  setAppState: (f: (prev: AppState) => AppState) => void;
  initialMessages?: Message[];
  readFileCache: FileStateCache;
  customSystemPrompt?: string;
  appendSystemPrompt?: string;
  userSpecifiedModel?: string;
  fallbackModel?: string;
  thinkingConfig?: ThinkingConfig;
  maxTurns?: number;
  maxBudgetUsd?: number;
  taskBudget?: { total: number };
  jsonSchema?: Record<string, unknown>;
  verbose?: boolean;
  replayUserMessages?: boolean;
  handleElicitation?: ToolUseContext['handleElicitation'];
  includePartialMessages?: boolean;
  setSDKStatus?: (status: SDKStatus) => void;
  abortController?: AbortController;
  orphanedPermission?: OrphanedPermission;
  snipReplay?: (yieldedSystemMsg: Message, store: Message[]) =>
    { messages: Message[]; executed: boolean } | undefined;
};
```

특히 `snipReplay`는 주목할 만하다. 이 콜백은 `HISTORY_SNIP` 피처 플래그가 활성화된 경우에만 주입되며, QueryEngine 자체에는 피처 플래그 문자열이 포함되지 않는다. 이는 `feature()` 가드 아래의 문자열이 외부 빌드에서 제거되지 않는 문제를 방지하기 위한 의존성 역전(DI) 패턴이다.

### 6.3 submitMessage: AsyncGenerator 기반 대화 루프

```typescript
async *submitMessage(
  prompt: string | ContentBlockParam[],
  options?: { uuid?: string; isMeta?: boolean },
): AsyncGenerator<SDKMessage, void, unknown> {
  // 1. 설정 디스트럭처링
  const { cwd, commands, tools, mcpClients, verbose, thinkingConfig,
          maxTurns, maxBudgetUsd, taskBudget, canUseTool, ... } = this.config;

  // 2. 턴 단위 상태 리셋
  this.discoveredSkillNames.clear();
  setCwd(cwd);

  // 3. 권한 거부 추적 래퍼
  const wrappedCanUseTool: CanUseToolFn = async (tool, input, ...) => {
    const result = await canUseTool(tool, input, ...);
    if (result.behavior !== 'allow') {
      this.permissionDenials.push({
        tool_name: sdkCompatToolName(tool.name),
        tool_use_id: toolUseID,
        tool_input: input,
      });
    }
    return result;
  };

  // 4. 시스템 프롬프트 조립
  const { defaultSystemPrompt, userContext, systemContext } =
    await fetchSystemPromptParts({ tools, mainLoopModel, mcpClients, ... });
  const systemPrompt = asSystemPrompt([
    ...(customPrompt ? [customPrompt] : defaultSystemPrompt),
    ...(memoryMechanicsPrompt ? [memoryMechanicsPrompt] : []),
    ...(appendSystemPrompt ? [appendSystemPrompt] : []),
  ]);

  // 5. 사용자 입력 처리 (슬래시 명령 파싱)
  const { messages: messagesFromUserInput, shouldQuery, allowedTools } =
    await processUserInput({ input: prompt, mode: 'prompt', ... });
  this.mutableMessages.push(...messagesFromUserInput);

  // 6. 트랜스크립트 기록
  if (persistSession && messagesFromUserInput.length > 0) {
    await recordTranscript(messages);
  }

  // 7. 스킬/플러그인 캐시 로드
  const [skills, { enabled: enabledPlugins }] = await Promise.all([
    getSlashCommandToolSkills(getCwd()),
    loadAllPluginsCacheOnly(),
  ]);

  // 8. system_init 메시지 발행
  yield buildSystemInitMessage({ tools, mcpClients, model, ... });

  // 9. API 쿼리 루프 진입
  // query() → API 호출 → 도구 실행 → 반복
  for await (const message of query({ messages, systemPrompt, ... })) {
    // 메시지 유형별 처리 (assistant, user, tool_result, compact, ...)
    yield /* SDKMessage로 변환하여 발행 */;
  }

  // 10. 결과 메시지 발행
  yield { type: 'result', ... };
}
```

`submitMessage()`는 `AsyncGenerator`를 반환하여, 호출자가 `for await...of`로 메시지를 하나씩 소비할 수 있다. 이 패턴은 SDK/headless/REPL 세 가지 소비자 모두에게 일관된 인터페이스를 제공한다.

### 6.4 토큰 예산 관리

`query.ts`에서 관리하는 토큰 예산 시스템은 두 가지 계층으로 동작한다:

```typescript
import { createBudgetTracker, checkTokenBudget } from './query/tokenBudget.js';
import { getCurrentTurnTokenBudget, getTurnOutputTokens,
         incrementBudgetContinuationCount } from './bootstrap/state.js';
```

1. **턴 레벨 예산**: `getCurrentTurnTokenBudget()`으로 현재 턴의 총 토큰 예산을 가져오고, `getTurnOutputTokens()`로 이미 사용된 출력 토큰을 추적
2. **API 레벨 task_budget**: `taskBudget: { total: number }`로 전체 에이전틱 턴의 예산을 설정

### 6.5 Thinking 규칙과 max_output_tokens 복구

`query.ts`의 주석에서 "Thinking의 규칙"이라 불리는 세 가지 불변 조건이 있다:

```
1. thinking 또는 redacted_thinking 블록을 포함하는 메시지는
   max_thinking_length > 0인 쿼리의 일부여야 한다
2. thinking 블록은 블록의 마지막 메시지가 될 수 없다
3. thinking 블록은 assistant trajectory 기간 동안 보존되어야 한다
   (단일 턴, 또는 tool_use를 포함하면 후속 tool_result와
    다음 assistant 메시지까지)
```

`max_output_tokens` 에러에 대한 복구 루프가 있으며, 최대 3회까지 재시도한다:

```typescript
const MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3;

function isWithheldMaxOutputTokens(msg: Message | StreamEvent): msg is AssistantMessage {
  return msg?.type === 'assistant' && msg.apiError === 'max_output_tokens';
}
```

### 6.6 자동 컴팩션 (Auto-Compact)

토큰 사용량이 컨텍스트 윈도우의 임계값을 초과하면 자동으로 대화 내역을 압축한다:

```typescript
import {
  calculateTokenWarningState,
  isAutoCompactEnabled,
  type AutoCompactTrackingState,
} from './services/compact/autoCompact.js';
import { buildPostCompactMessages } from './services/compact/compact.js';
```

추가로 `REACTIVE_COMPACT`와 `CONTEXT_COLLAPSE` 피처 플래그로 더 진보된 컴팩션 전략을 조건부로 활성화한다:

```typescript
const reactiveCompact = feature('REACTIVE_COMPACT')
  ? require('./services/compact/reactiveCompact.js') : null;
const contextCollapse = feature('CONTEXT_COLLAPSE')
  ? require('./services/contextCollapse/index.js') : null;
```

### 6.7 도구 실행 파이프라인

```typescript
import { StreamingToolExecutor } from './services/tools/StreamingToolExecutor.js';
import { runTools } from './services/tools/toolOrchestration.js';
```

도구 실행은 `StreamingToolExecutor`를 통해 스트리밍 방식으로 이루어진다. API 응답이 스트리밍되는 동안 `tool_use` 블록이 감지되면 즉시 도구 실행을 시작하여, 응답 완료를 기다리지 않고 병렬 처리가 가능하다.

---

## 7. 다중 렌더링 지원

### 7.1 커스텀 Ink 프레임워크

Claude Code는 터미널 UI를 위해 **완전히 커스텀한 Ink 프레임워크**를 사용한다. 원래 Ink는 Vadim Demedes가 만든 터미널용 React 렌더러인데, Claude Code는 이를 완전히 내재화(vendoring)하여 `src/ink/` 디렉토리에서 관리한다.

`ink/` 디렉토리의 구조:

```
ink/
├── ink.tsx          # 메인 Ink 클래스 (렌더 루프, 입력 처리)
├── reconciler.ts    # React Reconciler (react-reconciler 기반)
├── dom.ts           # 커스텀 DOM 요소
├── renderer.ts      # 터미널 렌더러
├── screen.ts        # 스크린 버퍼 (CellWidth, CharPool, HyperlinkPool)
├── selection.ts     # 텍스트 선택/스크롤 로직
├── focus.ts         # 포커스 관리
├── frame.ts         # 프레임 타이밍/이벤트
├── optimizer.ts     # 렌더링 최적화
├── layout/          # Yoga 레이아웃 엔진
├── components/      # 기본 UI 컴포넌트 (Box, Text, Button 등)
├── hooks/           # 커스텀 훅 (useInput, useApp 등)
├── events/          # 이벤트 시스템 (click, input, keyboard)
├── termio/          # 터미널 I/O (CSI, DEC, OSC 이스케이프 시퀀스)
└── terminal.ts      # 터미널 추상화
```

### 7.2 React Reconciler 통합

```typescript
// src/ink/reconciler.ts
import createReconciler from 'react-reconciler';
import { ConcurrentRoot } from 'react-reconciler/constants.js';

// 커스텀 호스트 설정으로 react-reconciler 인스턴스 생성
const reconciler = createReconciler({
  // DOM 노드 생성
  createInstance: (originalType, newProps, ...) => { /* ... */ },
  createTextInstance: (text) => { /* ... */ },

  // 트리 변이 (mutation mode)
  appendChild: (parent, child) => appendChildNode(parent, child),
  removeChild: (parent, child) => removeChildNode(parent, child),
  insertBefore: (parent, child, beforeChild) => insertBeforeNode(parent, child, beforeChild),

  // Yoga 레이아웃 연동
  commitMount: (node) => { /* Yoga 노드에 스타일 적용 */ },
  commitUpdate: (node, ..., newProps) => { /* 속성 변경 시 Yoga 재계산 */ },

  // ...기타 호스트 설정
});
```

`ConcurrentRoot` 모드를 사용하여 React 18/19의 Concurrent Features(Suspense, startTransition 등)를 터미널 환경에서도 활용할 수 있다.

### 7.3 Ink 클래스: 렌더 루프

```typescript
// src/ink/ink.tsx
export default class Ink {
  private readonly log: LogUpdate;
  private readonly terminal: Terminal;
  private scheduleRender: (() => void) & { cancel?: () => void };
  private lastFrame: Frame;
  // ...

  constructor(options: Options) {
    // Fiber Root 생성 (ConcurrentRoot 모드)
    this.container = reconciler.createContainer(
      this.rootNode,
      ConcurrentRoot,  // React 18+ Concurrent 모드
      null, false, null, '', logError, null,
    );

    // 프레임 인터벌에 따른 스로틀 렌더링
    this.scheduleRender = throttle(() => {
      this.performRender();
    }, FRAME_INTERVAL_MS);
  }
}
```

### 7.4 React 19 Compiler 호환성

`components/App.tsx`의 빌드 출력은 React 19 Compiler(React Forget)에 의해 변환되었음을 보여준다:

```typescript
import { c as _c } from "react/compiler-runtime";

export function App(t0) {
  const $ = _c(9);  // 9개 캐시 슬롯 할당
  const { getFpsMetrics, stats, initialState, children } = t0;

  // 자동 메모이제이션: 입력이 변경되지 않으면 이전 결과 재사용
  let t1;
  if ($[0] !== children || $[1] !== initialState) {
    t1 = <AppStateProvider ...>{children}</AppStateProvider>;
    $[0] = children; $[1] = initialState; $[2] = t1;
  } else {
    t1 = $[2];
  }
  // ...
}
```

`_c(9)`는 React Compiler의 캐시 할당 함수로, 컴포넌트별 메모이제이션 슬롯을 생성한다. 이는 수동 `useMemo`/`useCallback` 호출을 대체하며, 컴파일 타임에 최적화가 결정된다.

### 7.5 ThemeProvider와 렌더링 래퍼

```typescript
// src/ink.ts - 공개 API
import inkRender, { createRoot as inkCreateRoot } from './ink/root.js';
import { ThemeProvider } from './components/design-system/ThemeProvider.js';

function withTheme(node: ReactNode): ReactNode {
  return createElement(ThemeProvider, null, node);
}

export async function render(node: ReactNode, options?: RenderOptions): Promise<Instance> {
  return inkRender(withTheme(node), options);
}

export async function createRoot(options?: RenderOptions): Promise<Root> {
  const root = await inkCreateRoot(options);
  return {
    ...root,
    render: node => root.render(withTheme(node)),
  };
}
```

모든 렌더링 호출은 자동으로 `ThemeProvider`로 래핑된다. 이를 통해 `ThemedBox`와 `ThemedText` 컴포넌트가 별도의 Provider 마운트 없이 동작한다.

### 7.6 REPL 실행 흐름

```typescript
// src/replLauncher.tsx
export async function launchRepl(
  root: Root,
  appProps: AppWrapperProps,
  replProps: REPLProps,
  renderAndRun: (root: Root, element: React.ReactNode) => Promise<void>,
): Promise<void> {
  const { App } = await import('./components/App.js');
  const { REPL } = await import('./screens/REPL.js');
  await renderAndRun(
    root,
    <App {...appProps}>
      <REPL {...replProps} />
    </App>,
  );
}
```

`App`과 `REPL`은 동적 임포트되어, headless 모드에서는 이 코드 경로가 전혀 로드되지 않는다. `renderAndRun()`은 `interactiveHelpers.tsx`에서 제공되며, Ink root에 React 엘리먼트를 마운트하고 종료를 대기한다.

---

## 8. 종합 아키텍처 평가

### 8.1 설계 원칙 요약

1. **지연 로드 우선**: 빠른 경로는 최소한의 모듈만 로드하고, 전체 CLI 로드는 필요한 경우에만 수행
2. **피처 플래그 기반 코드 분리**: `bun:bundle`의 `feature()` + DCE로 내부/외부 빌드 자동 분리
3. **순환 의존성 방지**: lazy require, 부트스트랩 격리 규칙, Signal 패턴
4. **이중 상태 관리**: 저수준 Bootstrap State (1,758줄 싱글턴) + 고수준 AppState Store (Zustand 유사)
5. **AsyncGenerator 스트리밍**: QueryEngine이 `yield`로 메시지를 발행하여 세 가지 소비자(REPL/headless/SDK)에 일관된 인터페이스 제공
6. **커스텀 렌더링 스택**: 내재화된 Ink + React Reconciler + Yoga로 완전한 터미널 UI 제어

### 8.2 규모 지표

- **소스 파일 수**: 수백 개의 TypeScript/TSX 파일
- **도구 수**: 40+ (BashTool, FileEditTool, AgentTool, GrepTool 등)
- **슬래시 명령어 수**: 60+ (compact, config, commit, resume 등)
- **Bootstrap State 속성**: 150+
- **AppState 속성**: 100+ (DeepImmutable 속성 + 가변 속성)
- **Feature Flag 수**: 14+ (빌드 타임 DCE 대상)
- **마이그레이션 버전**: 11 (11회 설정 마이그레이션)
- **지원 플랫폼**: macOS (Darwin), Linux, Windows (PowerShell)

### 8.3 아키텍처 다이어그램 (전체)

```
┌──────────────────────────────────────────────────────────────┐
│                    사용자 / SDK 클라이언트                      │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────┼───────────────────────────────────┐
│ Layer 1: Entrypoints     │                                    │
│  ┌───────┐  ┌────────┐  │  ┌────────┐                       │
│  │cli.tsx│─▶│main.tsx │──┼─▶│init.ts │                       │
│  │빠른경로│  │Commander│  │  │설정/인증│                       │
│  └───────┘  └────┬───┘  │  └────────┘                       │
│                  │       │                                    │
│     ┌────────────┼───────┼────────┐                          │
│     ▼            ▼       │        ▼                          │
│  ┌──────┐  ┌────────┐   │  ┌──────────┐                     │
│  │REPL  │  │headless│   │  │SDK/Agent │                     │
│  │모드  │  │(-p)    │   │  │모드      │                     │
│  └──┬───┘  └───┬────┘   │  └────┬─────┘                     │
├─────┼──────────┼─────────┼──────┼────────────────────────────┤
│ Layer 2: Orchestration   │      │                             │
│     │          │         │      │                             │
│     └──────────┴─────────┼──────┘                             │
│                ▼         │                                    │
│        ┌───────────────┐ │  ┌─────────────────┐              │
│        │ QueryEngine   │─┼─▶│ query()         │              │
│        │ submitMessage │ │  │ API 호출 루프    │              │
│        └───────┬───────┘ │  └────────┬────────┘              │
│                │         │           │                        │
├────────────────┼─────────┼───────────┼────────────────────────┤
│ Layer 3: Commands/Tools  │           │                        │
│     ┌──────────┴─────────┼───┐       │                        │
│     ▼                    │   ▼       ▼                        │
│  ┌──────────┐  ┌─────────┼┐ ┌───────────┐                    │
│  │commands/ │  │ tools/   ││ │services/  │                    │
│  │60+ 명령  │  │ 40+ 도구 ││ │api/claude │                    │
│  └──────────┘  └──────────┘│ └───────────┘                    │
├────────────────────────────┼──────────────────────────────────┤
│ Layer 4: UI Rendering      │                                  │
│  ┌──────────────┐  ┌──────┼───────────┐  ┌──────────────┐    │
│  │ink/          │  │compon│ents/      │  │state/        │    │
│  │Reconciler    │  │React │컴포넌트   │  │AppStateStore │    │
│  │Yoga Layout   │  │App, R│EPL, ...   │  │createStore   │    │
│  │터미널 I/O    │  └──────┼───────────┘  └──────────────┘    │
│  └──────────────┘         │                                   │
└───────────────────────────┼───────────────────────────────────┘
                            │
┌───────────────────────────┼───────────────────────────────────┐
│               Bootstrap State (DAG 리프)                       │
│  ┌──────────────────────────────────────────┐                  │
│  │ bootstrap/state.ts (1,758줄)             │                  │
│  │ - 150+ 전역 속성                          │                  │
│  │ - 세션/비용/텔레메트리/캐시 상태            │                  │
│  │ - Signal 기반 이벤트 발행                  │                  │
│  └──────────────────────────────────────────┘                  │
└────────────────────────────────────────────────────────────────┘
```

---

## 9. QueryEngine 심층 분석

### 9.1 AsyncGenerator 기반 submitMessage()

`QueryEngine.submitMessage()`는 `AsyncGenerator<SDKMessage, void, unknown>`를 반환하는 제너레이터 함수로, 대화의 한 턴(turn)을 처리한다. 호출자(REPL/headless/SDK)는 `for await...of`로 메시지를 소비하며, 각 `yield` 지점에서 제어권이 호출자에게 반환된다.

```typescript
async *submitMessage(
  prompt: string | ContentBlockParam[],
  options?: { uuid?: string; isMeta?: boolean },
): AsyncGenerator<SDKMessage, void, unknown> {
  // 1. 설정 디스트럭처링 — config에서 30+ 속성 추출
  const {
    cwd, commands, tools, mcpClients, verbose = false,
    thinkingConfig, maxTurns, maxBudgetUsd, taskBudget,
    canUseTool, customSystemPrompt, appendSystemPrompt,
    userSpecifiedModel, fallbackModel, jsonSchema,
    getAppState, setAppState, replayUserMessages = false,
    includePartialMessages = false, agents = [], setSDKStatus,
    orphanedPermission,
  } = this.config

  // 2. 턴 단위 상태 리셋
  this.discoveredSkillNames.clear()
  setCwd(cwd)

  // 3. 권한 거부 추적 래퍼
  const wrappedCanUseTool: CanUseToolFn = async (tool, input, ...) => {
    const result = await canUseTool(tool, input, ...)
    if (result.behavior !== 'allow') {
      this.permissionDenials.push({
        tool_name: sdkCompatToolName(tool.name),
        tool_use_id: toolUseID,
        tool_input: input,
      })
    }
    return result
  }

  // 4. 시스템 프롬프트 조립 (커스텀 + 메모리 역학 + 추가 프롬프트)
  const systemPrompt = asSystemPrompt([
    ...(customPrompt !== undefined ? [customPrompt] : defaultSystemPrompt),
    ...(memoryMechanicsPrompt ? [memoryMechanicsPrompt] : []),
    ...(appendSystemPrompt ? [appendSystemPrompt] : []),
  ])

  // 5. 사용자 입력 처리 (슬래시 명령 파싱, 도구 허용 목록 추출)
  const { messages: messagesFromUserInput, shouldQuery, allowedTools } =
    await processUserInput({ input: prompt, mode: 'prompt', ... })
  this.mutableMessages.push(...messagesFromUserInput)

  // 6. 트랜스크립트 기록 (--bare 모드에서는 fire-and-forget)
  if (persistSession && messagesFromUserInput.length > 0) {
    const transcriptPromise = recordTranscript(messages)
    if (isBareMode()) { void transcriptPromise }
    else { await transcriptPromise }
  }

  // 7. 스킬/플러그인 캐시 로드 (네트워크 차단 없이 캐시만 사용)
  const [skills, { enabled: enabledPlugins }] = await Promise.all([
    getSlashCommandToolSkills(getCwd()),
    loadAllPluginsCacheOnly(),
  ])

  // 8. system_init 메시지 발행
  yield buildSystemInitMessage({ tools, mcpClients, model, ... })

  // 9. API 쿼리 루프 진입
  for await (const message of query({ messages, systemPrompt, ... })) {
    // 메시지 유형별 분기 처리
    switch (message.type) {
      case 'assistant': yield* normalizeMessage(message); break
      case 'user':      yield* normalizeMessage(message); break
      case 'progress':  yield* normalizeMessage(message); break
      case 'stream_event': /* 사용량 추적, stop_reason 캡처 */ break
      case 'tool_use_summary': /* 도구 사용 요약 SDK 전달 */ break
      // ...
    }
  }

  // 10. 결과 메시지 발행
  yield { type: 'result', subtype: 'success', duration_ms, total_cost_usd, ... }
}
```

### 9.2 대화 루프와 API 호출 오케스트레이션

`query()` 함수(`src/query.ts`)는 실질적인 API 호출 루프를 관리한다. `submitMessage()`에서 `for await...of`로 소비되는 이 함수의 핵심 구조는 다음과 같다:

```
submitMessage()
  │
  ▼
query({ messages, systemPrompt, canUseTool, toolUseContext, ... })
  │
  ├── buildQueryConfig()     // 런타임 게이트 스냅샷
  ├── createBudgetTracker()  // 토큰 예산 추적기 초기화
  │
  └── while (shouldContinue) {
        │
        ├── API 호출 (claude.ts)
        │   └── 스트리밍 응답 수신
        │       ├── message_start → 사용량 초기화
        │       ├── content_block_start/delta → yield 스트림 이벤트
        │       └── message_delta → stop_reason, 최종 사용량
        │
        ├── tool_use 블록 감지 시:
        │   ├── StreamingToolExecutor (스트리밍 도구 실행)
        │   └── runTools() (도구 오케스트레이션)
        │       └── 도구 결과를 messages에 push
        │
        ├── stop_reason 확인:
        │   ├── 'end_turn' → 루프 종료
        │   ├── 'tool_use' → 도구 결과 추가 후 계속
        │   └── 'max_output_tokens' → 복구 시도 (최대 3회)
        │
        ├── handleStopHooks() → 중지 훅 실행
        │
        ├── checkTokenBudget() → 예산 초과 시 중단
        │
        └── 자동 컴팩션 검사 (토큰 > 임계값)
      }
```

### 9.3 스트리밍 도구 실행

`StreamingToolExecutor`(`src/services/tools/StreamingToolExecutor.ts`)는 API 응답이 스트리밍되는 동안 `tool_use` 블록이 감지되면 **즉시** 도구 실행을 시작한다. 응답 완료를 기다리지 않고 병렬 처리가 가능하며, 이 동작은 `QueryConfig.gates.streamingToolExecution` 게이트로 제어된다:

```typescript
// src/query/config.ts
export type QueryConfig = {
  sessionId: SessionId
  gates: {
    streamingToolExecution: boolean   // Statsig 게이트
    emitToolUseSummaries: boolean     // 환경 변수 게이트
    isAnt: boolean                    // 내부 사용자 여부
    fastModeEnabled: boolean          // 빠른 모드 활성화
  }
}

export function buildQueryConfig(): QueryConfig {
  return {
    sessionId: getSessionId(),
    gates: {
      streamingToolExecution: checkStatsigFeatureGate_CACHED_MAY_BE_STALE(
        'tengu_streaming_tool_execution2',
      ),
      emitToolUseSummaries: isEnvTruthy(
        process.env.CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES,
      ),
      isAnt: process.env.USER_TYPE === 'ant',
      fastModeEnabled: !isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_FAST_MODE),
    },
  }
}
```

`QueryConfig`는 `query()` 진입 시 한 번만 스냅샷된다. `feature()` 게이트와 달리 런타임 게이트(환경 변수, Statsig)를 담으며, 불변 값이므로 향후 순수 리듀서 추출(`(state, event, config)`)이 가능하도록 설계되었다.

### 9.4 snipReplay: 의존성 역전을 통한 피처 플래그 격리

`QueryEngineConfig.snipReplay`는 주목할 만한 DI(Dependency Injection) 패턴이다:

```typescript
// QueryEngine에는 feature('HISTORY_SNIP') 문자열이 없다
snipReplay?: (
  yieldedSystemMsg: Message,
  store: Message[],
) => { messages: Message[]; executed: boolean } | undefined
```

`HISTORY_SNIP` 피처 플래그가 활성화된 경우에만 호출자(`ask()`)가 이 콜백을 주입한다. 외부 빌드에서 `feature() → false`일 때 관련 문자열이 DCE로 제거되어도 QueryEngine 자체는 영향받지 않는다. 이는 `feature()` 가드 아래의 문자열이 외부 빌드에서 번들에 남는 문제를 방지하기 위한 아키텍처적 결정이다.

---

## 10. 토큰 예산 관리

### 10.1 BudgetTracker 구조

`src/query/tokenBudget.ts`는 단일 턴 내에서 토큰 예산 사용을 추적하고 계속 여부를 결정하는 모듈이다:

```typescript
export type BudgetTracker = {
  continuationCount: number       // 계속 결정 횟수
  lastDeltaTokens: number         // 마지막 체크 이후 사용된 토큰 변화량
  lastGlobalTurnTokens: number    // 마지막 체크 시점의 전체 턴 토큰 수
  startedAt: number               // 추적 시작 시각 (ms)
}

export function createBudgetTracker(): BudgetTracker {
  return {
    continuationCount: 0,
    lastDeltaTokens: 0,
    lastGlobalTurnTokens: 0,
    startedAt: Date.now(),
  }
}
```

### 10.2 예산 결정 로직 (checkTokenBudget)

`checkTokenBudget()`는 매 API 응답 후 호출되어 `'continue'` 또는 `'stop'` 결정을 반환한다:

```typescript
const COMPLETION_THRESHOLD = 0.9      // 예산의 90% 사용 시 중지
const DIMINISHING_THRESHOLD = 500     // 연속 2회 500토큰 미만 진행 시 수익 감소 감지

export function checkTokenBudget(
  tracker: BudgetTracker,
  agentId: string | undefined,
  budget: number | null,
  globalTurnTokens: number,
): TokenBudgetDecision {
  // 서브에이전트이거나 예산 미설정 시 즉시 중지
  if (agentId || budget === null || budget <= 0) {
    return { action: 'stop', completionEvent: null }
  }

  const turnTokens = globalTurnTokens
  const pct = Math.round((turnTokens / budget) * 100)
  const deltaSinceLastCheck = globalTurnTokens - tracker.lastGlobalTurnTokens

  // 수익 감소 감지: 3회 이상 계속 + 최근 2회 연속 500토큰 미만 진행
  const isDiminishing =
    tracker.continuationCount >= 3 &&
    deltaSinceLastCheck < DIMINISHING_THRESHOLD &&
    tracker.lastDeltaTokens < DIMINISHING_THRESHOLD

  // 수익 감소가 아니고 예산 90% 미만이면 계속
  if (!isDiminishing && turnTokens < budget * COMPLETION_THRESHOLD) {
    tracker.continuationCount++
    tracker.lastDeltaTokens = deltaSinceLastCheck
    tracker.lastGlobalTurnTokens = globalTurnTokens
    return {
      action: 'continue',
      nudgeMessage: getBudgetContinuationMessage(pct, turnTokens, budget),
      continuationCount: tracker.continuationCount,
      pct, turnTokens, budget,
    }
  }

  // 중지 결정 + 완료 이벤트 발행
  if (isDiminishing || tracker.continuationCount > 0) {
    return {
      action: 'stop',
      completionEvent: {
        continuationCount: tracker.continuationCount,
        pct, turnTokens, budget,
        diminishingReturns: isDiminishing,
        durationMs: Date.now() - tracker.startedAt,
      },
    }
  }

  return { action: 'stop', completionEvent: null }
}
```

### 10.3 결정 흐름 다이어그램

```
API 응답 완료
     │
     ▼
checkTokenBudget(tracker, agentId, budget, globalTurnTokens)
     │
     ├── agentId 있음 또는 budget 없음 → stop (즉시)
     │
     ├── 수익 감소 감지? (continuationCount ≥ 3 && delta < 500 연속 2회)
     │   ├── YES → stop + completionEvent { diminishingReturns: true }
     │   └── NO  → 사용률 확인
     │
     └── turnTokens < budget × 0.9?
         ├── YES → continue + nudgeMessage("예산의 N% 사용, 계속...")
         └── NO  → stop + completionEvent { pct, durationMs, ... }
```

### 10.4 이중 예산 계층

토큰 예산은 두 계층에서 관리된다:

| 계층 | 소스 | 역할 |
|------|------|------|
| **턴 레벨** | `getCurrentTurnTokenBudget()` (bootstrap/state.ts) | 현재 턴의 출력 토큰 예산. `getTurnOutputTokens()`로 사용량 추적 |
| **태스크 레벨** | `taskBudget: { total: number }` (QueryEngineConfig) | SDK/에이전틱 모드의 전체 태스크 예산. API 파라미터로 직접 전달 |

---

## 11. 중지 훅(Stop Hooks)

### 11.1 개요

`src/query/stopHooks.ts`의 `handleStopHooks()`는 매 API 턴 종료 후 실행되는 AsyncGenerator로, 다양한 사후 처리를 오케스트레이션한다. 훅의 결과에 따라 대화 루프의 계속/중지가 결정된다.

```typescript
type StopHookResult = {
  blockingErrors: Message[]        // 차단 오류 → 모델에 피드백
  preventContinuation: boolean     // true이면 대화 루프 즉시 중단
}

export async function* handleStopHooks(
  messagesForQuery: Message[],
  assistantMessages: AssistantMessage[],
  systemPrompt: SystemPrompt,
  userContext: { [k: string]: string },
  systemContext: { [k: string]: string },
  toolUseContext: ToolUseContext,
  querySource: QuerySource,
  stopHookActive?: boolean,
): AsyncGenerator<StreamEvent | Message | ..., StopHookResult>
```

### 11.2 훅 실행 순서

```
턴 종료 (assistant 응답 완료)
     │
     ▼
handleStopHooks()
     │
     ├── 1. 캐시 안전 파라미터 저장
     │      saveCacheSafeParams() — /btw 명령 및 side_question에서 사용
     │
     ├── 2. 템플릿 작업 분류 (feature('TEMPLATES') 게이트)
     │      jobClassifierModule.classifyAndWriteState()
     │      60초 타임아웃으로 await
     │
     ├── 3. 비차단 백그라운드 훅 (--bare 모드에서는 건너뜀)
     │   ├── executePromptSuggestion()  — 프롬프트 제안 (fire-and-forget)
     │   ├── executeExtractMemories()   — 메모리 추출 (feature('EXTRACT_MEMORIES') 게이트)
     │   └── executeAutoDream()         — 자동 몽상 (fire-and-forget)
     │
     ├── 4. 컴퓨터 사용 정리 (feature('CHICAGO_MCP') 게이트)
     │      cleanupComputerUseAfterTurn() — 락 해제 + 자동 언하이드
     │
     ├── 5. Stop 훅 실행 (설정된 셸 명령 실행)
     │      executeStopHooks() → progress/attachment 메시지 yield
     │      ├── blockingError → 모델에 피드백 메시지 생성
     │      └── preventContinuation → 대화 루프 강제 중단
     │
     ├── 6. 팀 모드 훅 (isTeammate() 조건)
     │   ├── TaskCompleted 훅: 진행 중인 작업별 실행
     │   └── TeammateIdle 훅: 팀원 유휴 알림
     │
     └── 7. 결과 반환: { blockingErrors, preventContinuation }
```

### 11.3 메모리 추출 (extractMemories)

`feature('EXTRACT_MEMORIES')` 게이트로 보호되며, `isExtractModeActive()`가 true일 때만 실행된다:

```typescript
if (
  feature('EXTRACT_MEMORIES') &&
  !toolUseContext.agentId &&         // 서브에이전트에서는 실행하지 않음
  isExtractModeActive()
) {
  void extractMemoriesModule!.executeExtractMemories(
    stopHookContext,
    toolUseContext.appendSystemMessage,
  )
}
```

fire-and-forget 패턴으로 실행되며, `-p`/SDK 모드에서는 `print.ts`가 응답 플러시 후 `drainPendingExtraction()`으로 대기한다.

### 11.4 자동 몽상 (autoDream)

```typescript
if (!toolUseContext.agentId) {
  void executeAutoDream(stopHookContext, toolUseContext.appendSystemMessage)
}
```

서브에이전트가 아닌 메인 스레드에서만 실행되며, 다음 턴의 시스템 메시지에 추가 컨텍스트를 삽입할 수 있다.

### 11.5 프롬프트 제안

```typescript
if (!isEnvDefinedFalsy(process.env.CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION)) {
  void executePromptSuggestion(stopHookContext)
}
```

환경 변수 `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION`이 명시적으로 false가 아니면 실행된다. 외부 빌드 DCE를 위해 인라인 환경 변수 검사를 사용한다.

### 11.6 팀 모드 훅

팀(teammate) 모드에서는 Stop 훅 이후 추가 훅이 실행된다:

```typescript
if (isTeammate()) {
  const teammateName = getAgentName() ?? ''
  const teamName = getTeamName() ?? ''

  // 1. TaskCompleted 훅: 진행 중인 작업에 대해 개별 실행
  const tasks = await listTasks(taskListId)
  const inProgressTasks = tasks.filter(
    t => t.status === 'in_progress' && t.owner === teammateName,
  )
  for (const task of inProgressTasks) {
    for await (const result of executeTaskCompletedHooks(
      task.id, task.subject, task.description,
      teammateName, teamName, permissionMode, ...
    )) { /* blockingError/preventContinuation 처리 */ }
  }

  // 2. TeammateIdle 훅: 팀원 유휴 상태 알림
  for await (const result of executeTeammateIdleHooks(
    teammateName, teamName, permissionMode, ...
  )) { /* blockingError/preventContinuation 처리 */ }
}
```

### 11.7 중단 감지

훅 실행 중 `AbortController`의 신호를 주기적으로 확인한다:

```typescript
if (toolUseContext.abortController.signal.aborted) {
  logEvent('tengu_pre_stop_hooks_cancelled', { ... })
  yield createUserInterruptionMessage({ toolUse: false })
  return { blockingErrors: [], preventContinuation: true }
}
```

---

## 12. 에러 처리 체계

### 12.1 ClaudeError 계층 구조

`src/utils/errors.ts`는 애플리케이션 전반의 에러 계층을 정의한다:

```
Error (JavaScript 기본)
├── ClaudeError              — 범용 Claude 에러 기반 클래스
├── AbortError               — 사용자/시스템 중단 신호
├── MalformedCommandError    — 잘못된 슬래시 명령
├── ConfigParseError         — 설정 파일 파싱 실패 (filePath + defaultConfig 포함)
├── ShellError               — 셸 명령 실행 실패 (stdout, stderr, code, interrupted)
├── TeleportOperationError   — 텔레포트 작업 실패 (formattedMessage 포함)
└── TelemetrySafeError_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS
                             — 텔레메트리 안전 마킹된 에러
```

각 에러 클래스의 역할:

```typescript
// ClaudeError: 기반 클래스 — this.name을 자동으로 constructor.name으로 설정
export class ClaudeError extends Error {
  constructor(message: string) {
    super(message)
    this.name = this.constructor.name
  }
}

// ShellError: 셸 실행 결과 전체를 캡처
export class ShellError extends Error {
  constructor(
    public readonly stdout: string,
    public readonly stderr: string,
    public readonly code: number,
    public readonly interrupted: boolean,
  ) {
    super('Shell command failed')
    this.name = 'ShellError'
  }
}

// ConfigParseError: 설정 파일 경로와 기본 설정을 함께 전달
export class ConfigParseError extends Error {
  filePath: string
  defaultConfig: unknown
  constructor(message: string, filePath: string, defaultConfig: unknown) {
    super(message)
    this.name = 'ConfigParseError'
    this.filePath = filePath
    this.defaultConfig = defaultConfig
  }
}
```

### 12.2 텔레메트리 안전 마킹

`TelemetrySafeError_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS`는 텔레메트리에 전송해도 안전한 에러를 명시적으로 표시한다. 클래스 이름의 긴 접미사(`_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS`)는 개발자가 메시지에 코드나 파일 경로가 포함되지 않음을 확인했다는 의도적 선언이다:

```typescript
export class TelemetrySafeError_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS extends Error {
  readonly telemetryMessage: string

  constructor(message: string, telemetryMessage?: string) {
    super(message)
    this.name = 'TelemetrySafeError'
    // 단일 인자: 사용자 메시지와 텔레메트리 메시지 동일
    // 이중 인자: 사용자에게는 상세 메시지, 텔레메트리에는 일반화된 메시지
    this.telemetryMessage = telemetryMessage ?? message
  }
}

// 사용 예시
throw new TelemetrySafeError_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS(
  `MCP tool timed out after ${ms}ms`,   // 사용자용 (상세)
  'MCP tool timed out'                   // 텔레메트리용 (파일 경로 등 제외)
)
```

### 12.3 AbortError 감지

`isAbortError()`는 코드베이스에서 발생하는 세 가지 유형의 중단 에러를 통합 감지한다:

```typescript
export function isAbortError(e: unknown): boolean {
  return (
    e instanceof AbortError ||              // 자체 AbortError 클래스
    e instanceof APIUserAbortError ||       // Anthropic SDK의 중단 에러
    (e instanceof Error && e.name === 'AbortError')  // DOM의 DOMException
  )
}
```

SDK의 `APIUserAbortError`는 `instanceof`로 검사한다. 이유: 축소(minification) 빌드에서 `constructor.name`이 `'nJT'` 등으로 변형되며, SDK는 `this.name`을 설정하지 않으므로 문자열 비교가 실패한다.

### 12.4 에러 유틸리티 함수

```typescript
// 안전한 에러 메시지 추출
export function errorMessage(e: unknown): string {
  return e instanceof Error ? e.message : String(e)
}

// unknown 값을 Error로 정규화
export function toError(e: unknown): Error {
  return e instanceof Error ? e : new Error(String(e))
}

// 스택 트레이스 축약 (도구 결과로 모델에 전달 시 토큰 절약)
export function shortErrorStack(e: unknown, maxFrames = 5): string {
  if (!(e instanceof Error)) return String(e)
  if (!e.stack) return e.message
  const lines = e.stack.split('\n')
  const header = lines[0] ?? e.message
  const frames = lines.slice(1).filter(l => l.trim().startsWith('at '))
  if (frames.length <= maxFrames) return e.stack
  return [header, ...frames.slice(0, maxFrames)].join('\n')
}

// 파일 시스템 접근 불가 에러 분류
export function isFsInaccessible(e: unknown): e is NodeJS.ErrnoException {
  const code = getErrnoCode(e)
  return code === 'ENOENT' || code === 'EACCES' || code === 'EPERM'
      || code === 'ENOTDIR' || code === 'ELOOP'
}

// Axios 에러 분류 (동기 서비스용 통합 분류기)
export function classifyAxiosError(e: unknown): {
  kind: AxiosErrorKind   // 'auth' | 'timeout' | 'network' | 'http' | 'other'
  status?: number
  message: string
}
```

### 12.5 오류 ID 시스템 (errorIds.ts)

`src/constants/errorIds.ts`는 프로덕션 에러 추적을 위한 난독화된 식별자 시스템이다:

```typescript
/**
 * 에러 발생 위치를 추적하기 위한 난독화된 ID.
 * 각 logError() 호출에 고유 번호를 할당하여, 프로덕션 로그에서
 * 어떤 코드 경로에서 에러가 발생했는지 역추적할 수 있다.
 *
 * 새 에러 추가 방법:
 * 1. Next ID 기반으로 const를 추가
 * 2. Next ID를 증가
 * Next ID: 346
 */
export const E_TOOL_USE_SUMMARY_GENERATION_FAILED = 344
```

개별 `const export`로 정의하여 최적의 DCE(Dead Code Elimination)를 보장한다. 외부 빌드에서는 사용되지 않는 에러 ID가 번들에서 완전히 제거된다.

### 12.6 API 에러 처리

`src/services/api/errors.ts`는 Anthropic API 에러를 사용자 친화적 메시지로 변환한다:

```typescript
// API 에러 재시도 분류
export function categorizeRetryableAPIError(error: APIError): SDKAssistantMessageError {
  if (error.status === 529 || error.message?.includes('"type":"overloaded_error"')) {
    return 'rate_limit'
  }
  if (error.status === 429) return 'rate_limit'
  if (error.status === 401 || error.status === 403) return 'authentication_failed'
  if (error.status !== undefined && error.status >= 408) return 'server_error'
  return 'unknown'
}
```

`src/services/api/errorUtils.ts`는 SSL/TLS 에러 체인을 순회하여 근본 원인을 추출한다:

```typescript
export function extractConnectionErrorDetails(error: unknown): ConnectionErrorDetails | null {
  let current: unknown = error
  const maxDepth = 5  // 무한 루프 방지
  let depth = 0

  while (current && depth < maxDepth) {
    if (current instanceof Error && 'code' in current && typeof current.code === 'string') {
      const code = current.code
      const isSSLError = SSL_ERROR_CODES.has(code)  // 20+ OpenSSL 에러 코드
      return { code, message: current.message, isSSLError }
    }
    if (current instanceof Error && 'cause' in current && current.cause !== current) {
      current = current.cause
      depth++
    } else { break }
  }
  return null
}
```

### 12.7 에러 처리 흐름 다이어그램

```
API 호출 또는 도구 실행 중 에러 발생
     │
     ▼
┌────────────────────────────────────────────────────┐
│ catch(e) 블록                                        │
│                                                      │
│  isAbortError(e)?  ──YES──▶ 즉시 전파 (중단 처리)     │
│       │ NO                                            │
│       ▼                                              │
│  e instanceof APIError?                              │
│       │ YES                                           │
│       ├── categorizeRetryableAPIError(e)             │
│       │   ├── 'rate_limit'     → 재시도 대기          │
│       │   ├── 'authentication_failed' → /login 안내  │
│       │   ├── 'server_error'   → 재시도 또는 폴백     │
│       │   └── 'unknown'        → formatAPIError(e)   │
│       │                                              │
│       └── extractConnectionErrorDetails(e)           │
│           ├── isSSLError → SSL 인증서 안내 메시지     │
│           ├── ETIMEDOUT  → 타임아웃 안내              │
│           └── ECONNREFUSED → 연결 거부 안내           │
│                                                      │
│  e instanceof ClaudeError?                           │
│       │ YES → 에러 메시지 표시                        │
│       │                                              │
│  기타 → toError(e) + shortErrorStack(e, 5)           │
│         (도구 결과에 축약된 스택 포함)                  │
└────────────────────────────────────────────────────┘
```

---

*본 문서는 Claude Code CLI 소스 코드(`src/` 디렉토리)의 실제 분석을 기반으로 작성되었다. 코드 인용은 분석 시점의 소스를 반영하며, 지속적인 개발에 따라 변경될 수 있다.*
