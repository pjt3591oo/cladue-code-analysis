---
layout: default
title: "숨겨진 기능 & Feature Flags 분석"
description: "Claude Code CLI의 미공개 기능, Feature Flags, 내부 전용 명령어 심층 분석"
---

# 숨겨진 기능 & Feature Flags 분석

Claude Code CLI는 공개 빌드에서 `feature()` 함수가 항상 `false`를 반환하도록 설계되어, 수십 개의 내부 전용 기능이 비활성화된 상태로 존재한다. 이 문서에서는 소스 코드 전체를 탐색하여 발견한 모든 Feature Flag, 숨겨진 기능, 내부 전용 명령어, ANT 전용 기능을 분석한다.

---

## 1. Feature Flag 전체 목록

소스 코드에서 `feature('...')` 패턴을 검색하여 발견한 모든 Feature Flag 목록이다. 총 **55개 이상**의 고유 플래그가 존재한다.

### 1.1 코어 / Assistant 관련

| 플래그 | 주요 파일 | 설명 |
|--------|-----------|------|
| `KAIROS` | main.tsx, commands.ts, cli/print.ts, memdir/ | Assistant 모드의 핵심 플래그. 세션 트랜스크립트, 팀 컨텍스트, proactive 알림, daily log 등 |
| `KAIROS_BRIEF` | main.tsx, keybindings/, ToolSearchTool/ | Brief 모드 — 체크포인트에서 간결한 사용자 알림 표시 |
| `KAIROS_CHANNELS` | main.tsx, cli/print.ts, mcp/channelNotification.ts | 채널 기반 알림 시스템 (tengu_harbor 런타임 게이트) |
| `KAIROS_DREAM` | skills/bundled/index.ts | Dream 모드 — 배경 세션 관련 스킬 로드 |
| `KAIROS_GITHUB_WEBHOOKS` | commands.ts | GitHub PR 구독 웹훅 (`/subscribe-pr` 명령어) |
| `PROACTIVE` | main.tsx, cli/print.ts, commands.ts | Proactive 알림 모드 — KAIROS와 결합하여 사전 능동적 상호작용 |

### 1.2 에이전트 / 멀티에이전트

| 플래그 | 주요 파일 | 설명 |
|--------|-----------|------|
| `COORDINATOR_MODE` | main.tsx, QueryEngine.ts, cli/print.ts, coordinator/ | 멀티에이전트 조정 모드 (CLAUDE_CODE_COORDINATOR_MODE 환경변수) |
| `FORK_SUBAGENT` | commands.ts, ToolSearchTool/, AgentTool/ | 서브에이전트 포크 기능 (`/fork` 명령어) |
| `AGENT_TRIGGERS` | cli/print.ts, skills/bundled/, ScheduleCronTool/ | 에이전트 트리거 / 크론 스케줄러 |
| `AGENT_TRIGGERS_REMOTE` | skills/bundled/index.ts | 원격 에이전트 트리거 |
| `AGENT_MEMORY_SNAPSHOT` | main.tsx, loadAgentsDir.ts | 에이전트 메모리 스냅샷 (커스텀 에이전트용) |
| `VERIFICATION_AGENT` | TodoWriteTool.ts | 검증 에이전트 (TODO 항목 자동 검증) |

### 1.3 UI / 사용자 경험

| 플래그 | 주요 파일 | 설명 |
|--------|-----------|------|
| `BUDDY` | commands.ts, buddy/ (CompanionSprite, prompt, useBuddyNotification) | Companion 캐릭터 시스템 |
| `VOICE_MODE` | commands.ts, keybindings/, hooks/useVoiceIntegration, AppState.tsx | 음성 입출력 모드 |
| `ULTRAPLAN` | commands.ts, screens/REPL.tsx, processUserInput.ts | 울트라 계획 모드 (대화형 계획 선택 UI) |
| `QUICK_SEARCH` | keybindings/defaultBindings.ts | 빠른 검색 키바인딩 |
| `TERMINAL_PANEL` | keybindings/defaultBindings.ts | 터미널 패널 토글 (meta+j) |
| `MESSAGE_ACTIONS` | keybindings/defaultBindings.ts | 메시지 액션 키바인딩 |
| `STREAMLINED_OUTPUT` | cli/print.ts | 간소화된 출력 모드 |

### 1.4 인프라 / 원격

| 플래그 | 주요 파일 | 설명 |
|--------|-----------|------|
| `DAEMON` | entrypoints/cli.tsx, commands.ts | 백그라운드 데몬 프로세스 (`--daemon-worker`, `claude daemon`) |
| `BRIDGE_MODE` | main.tsx, entrypoints/cli.tsx, commands.ts | 원격 제어 브리지 모드 (`claude remote-control`) |
| `DIRECT_CONNECT` | main.tsx | 직접 연결 모드 (URL 기반) |
| `SSH_REMOTE` | main.tsx | SSH 원격 접속 모드 |
| `UDS_INBOX` | main.tsx, setup.ts, cli/print.ts, commands.ts | Unix Domain Socket 메시징 (`/peers` 명령어) |
| `CCR_MIRROR` | main.tsx, bridge/bridgeEnabled.ts | CCR 미러 모드 |
| `CCR_REMOTE_SETUP` | commands.ts | 원격 설정 명령어 (`/web`) |
| `BG_SESSIONS` | main.tsx, entrypoints/cli.tsx, query.ts | 백그라운드 세션 (`--bg`, `ps`, `logs`, `attach`, `kill`) |
| `LODESTONE` | main.tsx, interactiveHelpers.tsx | Lodestone 통합 |

### 1.5 보안 / 권한

| 플래그 | 주요 파일 | 설명 |
|--------|-----------|------|
| `TRANSCRIPT_CLASSIFIER` | main.tsx, cli/print.ts, bashPermissions.ts, yoloClassifier.ts | 트랜스크립트 기반 자동 권한 분류 (`auto` 모드) |
| `BASH_CLASSIFIER` | bashPermissions.ts, withRetry.ts, structuredIO.ts | Bash 명령어 안전성 분류기 |
| `TREE_SITTER_BASH_SHADOW` | bashPermissions.ts | Tree-sitter 기반 Bash 파싱 (섀도우 테스트 모드) |
| `ANTI_DISTILLATION_CC` | services/api/claude.ts | 안티 증류 보호 |
| `HARD_FAIL` | main.tsx | 하드 실패 모드 (오류 시 즉시 종료) |

### 1.6 성능 / 최적화

| 플래그 | 주요 파일 | 설명 |
|--------|-----------|------|
| `CACHED_MICROCOMPACT` | services/api/claude.ts, query.ts, services/api/logging.ts | 캐시된 마이크로컴팩트 (컴팩트 작업 최적화) |
| `CONTEXT_COLLAPSE` | setup.ts, query.ts | 컨텍스트 축소 (대화 길이 관리) |
| `HISTORY_SNIP` | commands.ts, QueryEngine.ts, query.ts | 히스토리 스니핑 (오래된 대화 축약) |
| `REACTIVE_COMPACT` | query.ts, services/compact/autoCompact.ts | 반응형 컴팩트 (자동 컴팩트 트리거) |
| `TOKEN_BUDGET` | query.ts | 토큰 예산 추적기 |
| `PROMPT_CACHE_BREAK_DETECTION` | services/api/claude.ts | 프롬프트 캐시 브레이크 탐지 |
| `FILE_PERSISTENCE` | cli/print.ts | 파일 영속성 (턴 시작 시간 추적) |

### 1.7 MCP / 스킬

| 플래그 | 주요 파일 | 설명 |
|--------|-----------|------|
| `CHICAGO_MCP` | services/analytics/metadata.ts, services/mcp/ | 컴퓨터 사용 MCP 서버 (마우스/키보드/스크린샷) |
| `MCP_SKILLS` | services/mcp/client.ts, useManageMCPConnections.ts | MCP 스킬 시스템 (리소스 기반) |
| `EXPERIMENTAL_SKILL_SEARCH` | commands.ts, services/compact/, useManageMCPConnections.ts | 실험적 스킬 검색 |
| `BUILDING_CLAUDE_APPS` | skills/bundled/index.ts | Claude 앱 빌드 스킬 |
| `REVIEW_ARTIFACT` | skills/bundled/index.ts | 리뷰 아티팩트 스킬 |

### 1.8 데이터 / 메모리

| 플래그 | 주요 파일 | 설명 |
|--------|-----------|------|
| `TEAMMEM` | services/extractMemories/, services/teamMemorySync/, setup.ts, memdir/ | 팀 메모리 동기화 시스템 |
| `EXTRACT_MEMORIES` | cli/print.ts, memdir/paths.ts | 메모리 추출 모드 |
| `MEMORY_SHAPE_TELEMETRY` | memdir/findRelevantMemories.ts | 메모리 형상 텔레메트리 |
| `UPLOAD_USER_SETTINGS` | main.tsx, services/settingsSync/ | 사용자 설정 업로드 |
| `DOWNLOAD_USER_SETTINGS` | cli/print.ts, services/settingsSync/ | 사용자 설정 다운로드 |
| `COMMIT_ATTRIBUTION` | setup.ts, cli/print.ts | 커밋 어트리뷰션 훅 |

### 1.9 기타

| 플래그 | 주요 파일 | 설명 |
|--------|-----------|------|
| `CONNECTOR_TEXT` | services/api/claude.ts, services/api/logging.ts, constants/betas.ts | 커넥터 텍스트 블록 |
| `COWORKER_TYPE_TELEMETRY` | services/analytics/metadata.ts | 동료 유형 텔레메트리 |
| `TORCH` | commands.ts | Torch 명령어 |
| `WORKFLOW_SCRIPTS` | commands.ts | 워크플로우 스크립트 (`/workflows`) |
| `TEMPLATES` | query.ts, entrypoints/cli.tsx | 템플릿 / 작업 분류기 (`claude new`, `claude list`, `claude reply`) |
| `WEB_BROWSER_TOOL` | main.tsx | 웹 브라우저 도구 (WebView 기반) |
| `MONITOR_TOOL` | tools/BashTool/BashTool.tsx, prompt.ts | 모니터 도구 (장시간 실행 명령 감시) |
| `UNATTENDED_RETRY` | services/api/withRetry.ts | 무인 재시도 (자동 재시도 전략) |
| `BREAK_CACHE_COMMAND` | context.ts | 캐시 브레이크 명령어 |

---

## 2. 숨겨진 주요 기능 심층 분석

### 2.1 KAIROS: Assistant 모드 / 세션 트랜스크립트

KAIROS는 Claude Code에서 가장 광범위하게 참조되는 Feature Flag으로, **60회 이상** 호출된다. 이는 단순한 기능이 아니라 완전한 "Assistant 모드"를 구현하는 플랫폼이다.

**핵심 모듈**:
- `src/assistant/index.js` — Assistant 모드 진입점
- `src/assistant/gate.js` — 활성화 게이트 로직

**동작 방식**:

```typescript
// src/main.tsx
const assistantModule = feature('KAIROS')
  ? require('./assistant/index.js') as typeof import('./assistant/index.js')
  : null;
const kairosGate = feature('KAIROS')
  ? require('./assistant/gate.js') as typeof import('./assistant/gate.js')
  : null;
```

KAIROS가 활성화되면 다음 기능이 추가된다:

- **세션 트랜스크립트**: 대화 기록을 팀 수준에서 공유 가능
- **팀 컨텍스트 계산**: `computeInitialTeamContext`를 통해 팀 문맥 정보를 주입
- **Daily Log**: `memdir/memdir.ts`에서 `feature('KAIROS')` 가드 하에 일일 로그 프롬프트 생성
- **Proactive 알림**: 에이전트가 능동적으로 사용자에게 정보를 제공
- **Brief 모드**: `SendUserMessage` 도구를 통해 체크포인트에서 상태 업데이트 전송
- **채널 알림**: `mcp/channelNotification.ts`에서 채널 기반 알림 전달
- **어시스턴트 활성화 경로**: `getAssistantActivationPath()`로 활성화 경로를 분석에 포함

KAIROS_BRIEF는 Brief 전용 기능만 활성화하는 경량 버전이고, KAIROS_CHANNELS는 채널 시스템만 독립적으로 활성화한다.

### 2.2 BUDDY: Companion 캐릭터 시스템

BUDDY는 사용자의 입력 박스 옆에 작은 캐릭터("Companion")를 표시하는 시스템이다.

**핵심 모듈**:
- `src/buddy/CompanionSprite.tsx` — 캐릭터 렌더링 (ASCII 아트)
- `src/buddy/prompt.ts` — LLM에 전달되는 컴패니언 소개 프롬프트
- `src/buddy/useBuddyNotification.tsx` — 알림 시스템
- `src/buddy/companion.js` — 캐릭터 데이터

**동작 방식**:

```typescript
// src/buddy/prompt.ts
export function companionIntroText(name: string, species: string): string {
  return `# Companion

A small ${species} named ${name} sits beside the user's input box and
occasionally comments in a speech bubble. You're not ${name} — it's a
separate watcher.

When the user addresses ${name} directly (by name), its bubble will answer.`
}
```

Companion은 다음 특성을 가진다:
- **종족(species)과 이름(name)**: 동적으로 설정 가능
- **희귀도(rarity)**: `RARITY_COLORS` 매핑을 통해 시각적으로 구분
- **반응(reaction)**: 말풍선에 텍스트 표시, 일정 시간 후 페이드아웃
- **터치(pet)**: 사용자가 캐릭터를 "쓰다듬을" 수 있는 상호작용
- **화면 공간 예약**: `companionReservedColumns()`가 터미널 너비에서 캐릭터 영역을 차감하여 텍스트 래핑 보장
- **좁은 터미널 대응**: `MIN_COLS_FOR_FULL_SPRITE` 이하에서는 한 줄 축약 모드
- **음소거**: `companionMuted` 설정으로 비활성화 가능

LLM 시스템 프롬프트에 Companion 소개가 주입되어, Claude가 캐릭터의 존재를 인지하고 사용자가 캐릭터에게 직접 말할 때 적절히 대응한다.

### 2.3 COORDINATOR_MODE: 멀티에이전트 조정

여러 에이전트 인스턴스를 조율하는 코디네이터 모드이다.

```typescript
// src/main.tsx
const coordinatorModeModule = feature('COORDINATOR_MODE')
  ? require('./coordinator/coordinatorMode.js')
  : null;

// 활성화 조건: 환경변수
if (feature('COORDINATOR_MODE') && isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)) {
  // 코디네이터 모드 초기화
}
```

`CLAUDE_CODE_COORDINATOR_MODE` 환경변수로 런타임 활성화되며, 텔레메트리에 `is_coordinator: true`가 포함된다. `cli/print.ts`에서 코디네이터 관련 UI 요소가 4곳 이상에서 조건부로 렌더링된다.

### 2.4 ULTRAPLAN: 울트라 계획 모드

대화형 계획 수립을 위한 고급 모드이다.

```typescript
// src/commands.ts
const ultraplan = feature('ULTRAPLAN')
  ? require('./commands/ultraplan.js').default
  : null;
```

```typescript
// src/screens/REPL.tsx
if (feature('ULTRAPLAN') && allowDialogsWithAnimation && !isLoading && ultraplanPendingChoice)
  return 'ultraplan-choice';
if (feature('ULTRAPLAN') && allowDialogsWithAnimation && !isLoading && ultraplanLaunchPending)
  return 'ultraplan-launch';
```

REPL 화면에서 두 가지 대화형 다이얼로그를 제공한다:
- **ultraplan-choice**: 계획 선택 다이얼로그 (`UltraplanChoiceDialog`)
- **ultraplan-launch**: 계획 실행 다이얼로그 (`UltraplanLaunchDialog`)

사용자가 계획을 검토하고 선택/수정/실행할 수 있는 인터랙티브 워크플로우를 구성한다.

### 2.5 VOICE_MODE: 음성 입출력

음성 기반 상호작용을 가능하게 하는 기능이다.

**핵심 모듈**:
- `src/services/voiceStreamSTT.ts` — 음성-텍스트 변환 스트리밍
- `src/voice/voiceModeEnabled.ts` — 음성 모드 활성화 상태 확인
- `src/hooks/useVoiceIntegration.tsx` — React 훅 기반 음성 통합
- `src/context/voice.tsx` — VoiceProvider 컨텍스트

```typescript
// src/state/AppState.tsx
}) => React.ReactNode = feature('VOICE_MODE')
  ? require('../context/voice.js').VoiceProvider
  : ({ children }) => children;
```

키바인딩으로 `space` 키가 `voice:pushToTalk`에 매핑되어 Push-to-Talk 방식의 음성 입력을 지원한다. 음성 상태는 `useVoiceEnabled`, `useVoiceState`, `useVoiceInterimTranscript` 등의 훅으로 관리되며, 오디오 레벨 모니터링과 애니메이션도 포함된다.

`audio-capture-napi` 네이티브 모듈에 의존하며, 외부 빌드에서는 스텁으로 대체된다.

### 2.6 CHICAGO_MCP: 컴퓨터 사용 (마우스/키보드/스크린샷)

macOS에서 컴퓨터를 직접 제어하는 기능이다.

```typescript
// src/services/mcp/client.ts
const computerUseWrapper = feature('CHICAGO_MCP')
  ? require('./computerUseWrapper.js') : null;
const isComputerUseMCPServer = feature('CHICAGO_MCP')
  ? require('./computerUseDetector.js') : null;
```

`@ant/computer-use-mcp`, `@ant/computer-use-input`, `@ant/computer-use-swift` 패키지에 의존하며, macOS 전용(`getPlatform() === 'macos'`)이고 비대화형 세션에서는 비활성화된다. MCP 서버 설정에서 기본 비활성화 목록에도 영향을 미친다.

### 2.7 DAEMON: 백그라운드 데몬

장기 실행 백그라운드 프로세스를 관리하는 데몬 시스템이다.

```typescript
// src/entrypoints/cli.tsx
if (feature('DAEMON') && args[0] === '--daemon-worker') {
  const { runDaemonWorker } = await import('../daemon/workerRegistry.js');
  await runDaemonWorker(args[1]);
  return;
}

if (feature('DAEMON') && args[0] === 'daemon') {
  // 데몬 서브커맨드 처리
}
```

두 가지 진입점이 있다:
- `--daemon-worker=<kind>`: 슈퍼바이저가 생성하는 개별 워커 프로세스 (성능 최적화: enableConfigs/analytics 건너뜀)
- `claude daemon`: 장기 실행 슈퍼바이저

`BRIDGE_MODE`와 결합 시 `remoteControlServer` 명령어를 활성화한다.

---

## 3. 내부 전용 명령어 (INTERNAL_ONLY_COMMANDS)

`src/commands.ts`에서 `INTERNAL_ONLY_COMMANDS` 배열은 `USER_TYPE === 'ant'`이고 데모 모드가 아닌 경우에만 노출된다:

```typescript
export const INTERNAL_ONLY_COMMANDS = [
  backfillSessions,   // 세션 데이터 백필 (기존 세션 마이그레이션)
  breakCache,         // 프롬프트 캐시 강제 무효화
  bughunter,          // 버그 헌팅 모드 (자동화된 버그 탐색)
  commit,             // Git 커밋 자동화
  commitPushPr,       // Git 커밋 + 푸시 + PR 생성 자동화
  ctx_viz,            // 컨텍스트 시각화 (디버깅용)
  goodClaude,         // "Good Claude" 피드백 기록
  issue,              // 이슈 보고
  initVerifiers,      // 검증기 초기화
  forceSnip,          // 히스토리 강제 스니핑 (HISTORY_SNIP 플래그 필요)
  mockLimits,         // API 제한 시뮬레이션 (테스트용)
  bridgeKick,         // 브리지 연결 강제 재시작
  version,            // 상세 버전 정보 표시
  ultraplan,          // 울트라 계획 실행 (ULTRAPLAN 플래그 필요)
  subscribePr,        // PR 구독 (KAIROS_GITHUB_WEBHOOKS 플래그 필요)
  resetLimits,        // API 제한 초기화
  resetLimitsNonInteractive, // 비대화형 API 제한 초기화
  onboarding,         // 온보딩 흐름 재실행
  share,              // 세션 공유
  summary,            // 세션 요약 생성
  teleport,           // 텔레포트 (세션 마이그레이션)
  antTrace,           // ANT 트레이스 로깅
  perfIssue,          // 성능 이슈 보고
  env,                // 환경 정보 표시
  oauthRefresh,       // OAuth 토큰 갱신
  debugToolCall,      // 도구 호출 디버깅
  agentsPlatform,     // 에이전트 플랫폼 관리
  autofixPr,          // PR 자동 수정
].filter(Boolean)
```

이 명령어들은 외부 빌드에서도 코드가 존재하지만, `process.env.USER_TYPE === 'ant'` 조건에 의해 명령어 목록에 등록되지 않는다.

---

## 4. ANT 전용 기능

### 4.1 auto 권한 모드

`TRANSCRIPT_CLASSIFIER` 플래그는 `auto` 권한 모드의 핵심 구현이다:

```typescript
// src/types/permissions.ts
...(feature('TRANSCRIPT_CLASSIFIER') ? (['auto'] as const) : ([] as const)),
```

`auto` 모드가 활성화되면, 트랜스크립트 분류기가 도구 사용 권한을 자동으로 판단한다. 이는 사용자에게 매번 권한을 물어보는 대신, 대화 문맥과 도구 사용 패턴을 분석하여 안전성을 평가한다.

```typescript
// src/utils/permissions/yoloClassifier.ts
const BASE_PROMPT: string = feature('TRANSCRIPT_CLASSIFIER')
  ? txtRequire(require('./yolo-classifier-prompts/auto_mode_system_prompt.txt'))
  : ''
```

YOLO 분류기(`yoloClassifier.ts`)는 내부적으로 별도의 Claude API 호출(`sideQuery`)을 수행하여, 현재 도구 호출이 안전한지 판단한다. `YoloClassifierResult` 타입이 정의되어 있으며, 거부 추적(denial tracking), 제한 초과 시 프롬프트 폴백 등의 안전장치가 구현되어 있다.

### 4.2 Tree-sitter 파싱

Bash 명령어의 안전성을 정밀하게 분석하기 위해 Tree-sitter 파서를 사용한다:

```typescript
// src/tools/BashTool/bashPermissions.ts
const shadowEnabled = feature('TREE_SITTER_BASH_SHADOW')
```

Tree-sitter Bash 파싱은 두 가지 모드로 동작한다:

1. **프로덕션 모드 (`TREE_SITTER_BASH`)**: 실제 권한 결정에 사용
2. **섀도우 모드 (`TREE_SITTER_BASH_SHADOW`)**: 기존 정규식 기반 분석과 병행하여 결과를 비교 기록

섀도우 모드에서는 tree-sitter의 판정 결과를 텔레메트리로 기록하되, 실제 권한 결정에는 기존 정규식 로직을 사용한다. 이는 점진적 전환 전략이다.

소스 코드에서 DCE 복잡도 임계값에 대한 상세한 주석이 여러 곳에 존재한다:

```typescript
// src/tools/BashTool/pathValidation.ts
// at Bun's feature() DCE complexity threshold, and deleting ~80 lines from
// that module silently breaks feature('BASH_CLASSIFIER') evaluation (drops
// pendingClassifierCheck).
```

이는 Bun의 DCE 엔진이 함수별 복잡도 예산을 가지고 있으며, 함수가 너무 복잡해지면 `feature()` 평가를 포기하고 코드를 유지한다는 것을 의미한다. 이 때문에 일부 함수가 의도적으로 분리되어 있다.

### 4.3 YOLO 분류기

"YOLO" 분류기는 `auto` 모드에서 도구 권한을 자동 판단하는 LLM 기반 시스템이다:

```typescript
// src/state/AppStateStore.ts
// Denial tracking for classifier modes (YOLO, headless, etc.)
// falls back to prompting when limits exceeded
```

분류기는 다음 구성 요소를 포함한다:

- **시스템 프롬프트**: `yolo-classifier-prompts/auto_mode_system_prompt.txt`에서 로드
- **분류 요청**: 현재 도구 호출 컨텍스트를 기반으로 side query 실행
- **결과 캐싱**: `getLastClassifierRequests`/`setLastClassifierRequests`로 이전 분류 결과 활용
- **거부 제한**: 일정 횟수 이상 거부되면 사용자에게 직접 프롬프트로 폴백
- **Bash 허용/거부 설명**: `getBashPromptAllowDescriptions`/`getBashPromptDenyDescriptions`로 분류 근거 제공

Bash 권한에서 `auto` 모드는 특별 처리된다:

```typescript
// src/tools/BashTool/bashPermissions.ts
if (feature('TRANSCRIPT_CLASSIFIER') && toolPermissionContext.mode === 'auto')
  // auto 모드 분류기가 모든 권한 결정 담당 — skip
```

### 4.4 팀 메모리 시스템 (TEAMMEM)

팀 수준의 메모리를 동기화하는 시스템이다:

```typescript
// src/services/teamMemorySync/watcher.ts
if (!feature('TEAMMEM')) { return; }
```

- `teamMemSecretGuard.ts`: 팀 메모리에 비밀 정보가 포함되지 않도록 보호
- `teamMemorySync/watcher.ts`: 팀 메모리 변경 사항을 감시하고 동기화
- `memdir/memdir.ts`에서 팀 메모리 경로와 프롬프트를 동적으로 로드

### 4.5 백그라운드 세션 (BG_SESSIONS)

```typescript
// src/entrypoints/cli.tsx
if (feature('BG_SESSIONS') && (args[0] === 'ps' || args[0] === 'logs' ||
    args[0] === 'attach' || args[0] === 'kill' ||
    args.includes('--bg') || args.includes('--background'))) {
```

`claude ps`, `claude logs`, `claude attach`, `claude kill` 명령어와 `--bg`/`--background` 플래그를 통해 백그라운드에서 세션을 실행하고 관리할 수 있다.

### 4.6 템플릿 시스템 (TEMPLATES)

```typescript
// src/entrypoints/cli.tsx
if (feature('TEMPLATES') && (args[0] === 'new' || args[0] === 'list' || args[0] === 'reply')) {
```

`claude new`, `claude list`, `claude reply` 명령어를 통해 작업 템플릿을 관리하고 실행한다. `query.ts`에서는 `jobClassifier`로 입력을 분류하여 적절한 템플릿을 자동 선택한다.

---

## 5. 미래 방향성 추정

소스 코드에서 발견된 Feature Flag 패턴을 분석하면, Claude Code의 발전 방향을 다음과 같이 추정할 수 있다.

### 5.1 멀티에이전트 생태계 확장

`COORDINATOR_MODE`, `FORK_SUBAGENT`, `AGENT_TRIGGERS`, `AGENT_TRIGGERS_REMOTE`, `AGENT_MEMORY_SNAPSHOT`, `VERIFICATION_AGENT` 등 에이전트 관련 플래그가 6개 이상 존재한다. 이는 단일 에이전트에서 멀티에이전트 오케스트레이션 플랫폼으로의 진화를 시사한다. 특히 `FORK_SUBAGENT`는 실행 중인 에이전트가 하위 에이전트를 분기할 수 있는 기능으로, 복잡한 작업의 분할 실행을 가능하게 한다.

### 5.2 Assistant / 팀 협업 플랫폼

KAIROS 계열 플래그(KAIROS, KAIROS_BRIEF, KAIROS_CHANNELS, KAIROS_DREAM, KAIROS_GITHUB_WEBHOOKS)의 폭과 깊이는, Claude Code가 개인 도구에서 팀 협업 플랫폼으로 진화하고 있음을 보여준다. 일일 로그, 팀 컨텍스트, 채널 알림, GitHub 웹훅 구독 등은 팀 내 비동기 AI 협업을 위한 인프라이다.

### 5.3 감각 확장 (음성 + 시각)

`VOICE_MODE`(음성 입출력)와 `CHICAGO_MCP`(컴퓨터 사용)는 CLI를 넘어선 상호작용 모달리티를 탐색하고 있다. Push-to-Talk 음성 입력, 실시간 오디오 레벨 모니터링, macOS 네이티브 Swift 기반 컴퓨터 제어 등은 CLI가 보다 풍부한 인터페이스로 발전할 가능성을 시사한다.

### 5.4 원격 실행 / 클라우드 확장

`BRIDGE_MODE`, `DIRECT_CONNECT`, `SSH_REMOTE`, `CCR_MIRROR`, `CCR_REMOTE_SETUP`, `DAEMON` 등의 원격 관련 플래그는 로컬 CLI에서 원격/분산 실행 환경으로의 확장을 준비하고 있다. 데몬 프로세스가 백그라운드에서 에이전트를 관리하고, 브리지를 통해 원격 머신에 접속하며, SSH로 원격 개발 환경에 연결하는 구조이다.

### 5.5 자동화된 보안 체계

`TRANSCRIPT_CLASSIFIER`, `BASH_CLASSIFIER`, `TREE_SITTER_BASH_SHADOW`, `ANTI_DISTILLATION_CC` 등은 보안이 수동적 승인에서 AI 기반 자동 판단으로 전환되고 있음을 보여준다. Tree-sitter의 섀도우 모드 패턴은 점진적이고 안전한 보안 시스템 마이그레이션 전략을 잘 보여준다.

### 5.6 UX 혁신

`BUDDY`(Companion 캐릭터), `ULTRAPLAN`(대화형 계획), `MESSAGE_ACTIONS`(메시지 액션), `QUICK_SEARCH`(빠른 검색), `TERMINAL_PANEL`(터미널 패널) 등은 CLI UX의 한계를 넘어서려는 시도이다. 특히 BUDDY는 코딩 도우미에 감정적 요소를 더하는 독특한 접근으로, 개발자 경험을 차별화하려는 의도가 보인다.

---

## 결론

Claude Code의 Feature Flag 시스템은 다음과 같은 아키텍처적 의미를 가진다:

1. **빌드 타임 격리**: 내부 전용 코드가 외부 빌드에서 완전히 제거되어 보안과 바이너리 크기를 관리한다.
2. **점진적 롤아웃**: 각 기능이 독립적인 플래그로 제어되어, 기능별 단계적 출시가 가능하다.
3. **DCE 기반 트리 쉐이킹**: Bun의 DCE 엔진과 긴밀하게 통합되어, `feature()` 호출이 인라인 위치에 있어야 하는 등의 코딩 규약이 존재한다.
4. **이중 게이팅**: 빌드 타임(`feature()`)과 런타임(GrowthBook, 환경변수) 게이트의 이중 구조로 세밀한 제어를 실현한다.

현재 공개 빌드에서는 이 모든 기능이 비활성화되어 있지만, 소스 코드에 완전한 구현이 포함되어 있어 향후 릴리스에서 선택적으로 활성화될 가능성이 있다.
