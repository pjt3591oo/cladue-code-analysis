---
layout: default
title: "다중 에이전트 시스템 심층 분석"
description: "Claude Code CLI의 코디네이터 모드, Swarm, 팀 시스템, 워커 관리 메커니즘 분석"
---

# 다중 에이전트 시스템 심층 분석

Claude Code CLI는 단일 에이전트 실행부터 수십 개의 병렬 워커를 관리하는 코디네이터 모드까지, 다양한 다중 에이전트 아키텍처를 제공한다. 이 문서는 소스 코드 분석을 기반으로 각 시스템의 내부 동작 메커니즘을 상세히 설명한다.

---

## 1. 다중 에이전트 아키텍처 개요

Claude Code는 세 가지 운영 모드를 제공하며, 각 모드는 서로 다른 수준의 병렬성과 조율 능력을 갖추고 있다.

### 1.1 단일 에이전트 모드 (Single Agent)

기본 모드로, 하나의 Claude 인스턴스가 사용자 요청을 직접 처리한다. `AgentTool`을 통해 서브에이전트를 생성할 수 있지만, 모든 조율은 메인 에이전트가 수행한다. Fork 서브에이전트 기능이 활성화되면 부모의 전체 대화 컨텍스트를 상속하는 포크 자식을 생성할 수 있다.

### 1.2 코디네이터 모드 (Coordinator Mode)

환경 변수 `CLAUDE_CODE_COORDINATOR_MODE`로 활성화되는 오케스트레이션 모드다. 코디네이터는 직접 코드를 수정하지 않고, 워커 에이전트들을 생성하여 작업을 위임한다. `coordinatorMode.ts`에서 활성화 여부를 확인한다:

```typescript
// src/coordinator/coordinatorMode.ts
export function isCoordinatorMode(): boolean {
  if (feature('COORDINATOR_MODE')) {
    return isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)
  }
  return false
}
```

### 1.3 Swarm 시스템

팀 기반의 분산 에이전트 시스템으로, 리더와 다수의 팀메이트가 메일박스 통신을 통해 협업한다. tmux/iTerm2 패널 기반 또는 인프로세스 실행을 지원하며, `TeamCreateTool`로 팀을 생성하고 `SendMessageTool`로 메시지를 교환한다.

### 모드 간 관계

```
사용자 요청
    |
    +--[단일 모드]-- AgentTool --> 서브에이전트 (foreground/background)
    |                                  |
    |                                  +-- Fork (부모 컨텍스트 상속)
    |                                  +-- 내장 에이전트 (Explore, Plan 등)
    |
    +--[코디네이터]-- AgentTool(worker) --> 워커 에이전트들 (병렬)
    |                SendMessageTool   --> 기존 워커 계속 실행
    |                TaskStopTool      --> 워커 중지
    |
    +--[Swarm]------ TeamCreateTool   --> 팀 생성
                     SendMessageTool  --> 메일박스 통신
                     TeamDeleteTool   --> 팀 해산
```

---

## 2. AgentTool: 서브에이전트 생성 엔진

`AgentTool`은 Claude Code 다중 에이전트 시스템의 핵심 도구로, 전문화된 서브에이전트를 생성하고 관리한다.

### 2.1 입력 스키마

`AgentTool.tsx`에 정의된 입력 스키마는 기본 파라미터와 다중 에이전트 확장 파라미터로 구성된다:

```typescript
// src/tools/AgentTool/AgentTool.tsx
const baseInputSchema = lazySchema(() => z.object({
  description: z.string().describe('A short (3-5 word) description of the task'),
  prompt: z.string().describe('The task for the agent to perform'),
  subagent_type: z.string().optional().describe('The type of specialized agent to use'),
  model: z.enum(['sonnet', 'opus', 'haiku']).optional(),
  run_in_background: z.boolean().optional()
}));
```

다중 에이전트 모드에서는 `name`, `team_name`, `mode`, `isolation`, `cwd` 파라미터가 추가된다. `isolation: "worktree"`를 설정하면 임시 git worktree에서 격리된 실행이 가능하다.

### 2.2 Worktree 격리

`isolation: "worktree"` 옵션은 `createAgentWorktree()` 함수를 호출하여 임시 git worktree를 생성한다. 에이전트는 리포지토리의 격리된 복사본에서 작업하므로 메인 브랜치에 영향을 주지 않는다. 작업이 완료되면 변경 사항이 없는 경우 자동으로 정리되고, 변경이 있으면 worktree 경로와 브랜치 정보가 결과에 포함된다.

### 2.3 배경 실행

`run_in_background: true`로 설정하면 에이전트가 비동기적으로 실행된다. 완료 시 `<task-notification>` XML 형식으로 결과가 전달된다:

```xml
<task-notification>
  <task-id>{agentId}</task-id>
  <status>completed|failed|killed</status>
  <summary>{human-readable status summary}</summary>
  <result>{agent's final text response}</result>
</task-notification>
```

자동 배경 전환 기능도 존재한다. `CLAUDE_AUTO_BACKGROUND_TASKS` 환경 변수나 GrowthBook 피처 게이트를 통해, 120초 이상 실행되는 에이전트를 자동으로 배경으로 전환할 수 있다:

```typescript
function getAutoBackgroundMs(): number {
  if (isEnvTruthy(process.env.CLAUDE_AUTO_BACKGROUND_TASKS) ||
      getFeatureValue_CACHED_MAY_BE_STALE('tengu_auto_background_agents', false)) {
    return 120_000;
  }
  return 0;
}
```

### 2.4 Fork 서브에이전트

Fork 기능은 코디네이터 모드와 상호 배타적이며, `subagent_type`을 생략하면 부모의 전체 대화 컨텍스트를 상속하는 포크 자식이 생성된다:

```typescript
// src/tools/AgentTool/forkSubagent.ts
export function isForkSubagentEnabled(): boolean {
  if (feature('FORK_SUBAGENT')) {
    if (isCoordinatorMode()) return false
    if (getIsNonInteractiveSession()) return false
    return true
  }
  return false
}
```

포크는 부모의 프롬프트 캐시를 공유하므로 비용 효율적이다. `permissionMode: 'bubble'`로 설정되어 권한 프롬프트가 부모 세션에 표시된다.

### 2.5 다섯 가지 내장 에이전트

`builtInAgents.ts`에서 관리되는 내장 에이전트 목록은 다음과 같다:

#### (1) General Purpose Agent

범용 에이전트로, 복잡한 질문 연구, 코드 검색, 다단계 작업 실행을 담당한다. 모든 도구(`tools: ['*']`)에 접근할 수 있으며, 기본 서브에이전트 모델을 사용한다.

```typescript
// src/tools/AgentTool/built-in/generalPurposeAgent.ts
export const GENERAL_PURPOSE_AGENT: BuiltInAgentDefinition = {
  agentType: 'general-purpose',
  whenToUse: 'General-purpose agent for researching complex questions...',
  tools: ['*'],
  source: 'built-in',
  baseDir: 'built-in',
  getSystemPrompt: getGeneralPurposeSystemPrompt,
}
```

#### (2) Explore Agent

읽기 전용 코드베이스 탐색 전문 에이전트다. 파일 수정이 명시적으로 금지되어 있으며, `Glob`, `Grep`, `FileRead` 도구만 사용한다. 외부 사용자에게는 `haiku` 모델이 적용되어 빠른 응답을 제공한다:

```typescript
// src/tools/AgentTool/built-in/exploreAgent.ts
export const EXPLORE_AGENT: BuiltInAgentDefinition = {
  agentType: 'Explore',
  disallowedTools: [AGENT_TOOL_NAME, FILE_EDIT_TOOL_NAME, FILE_WRITE_TOOL_NAME, ...],
  model: process.env.USER_TYPE === 'ant' ? 'inherit' : 'haiku',
  omitClaudeMd: true,
  getSystemPrompt: () => getExploreSystemPrompt(),
}
```

#### (3) Plan Agent

소프트웨어 아키텍트 및 계획 전문 에이전트로, 코드베이스를 탐색하고 구현 계획을 설계한다. 읽기 전용으로 동작하며, 탐색 에이전트와 동일한 도구 세트를 공유한다.

#### (4) Verification Agent

구현된 코드의 정확성을 검증하는 전문 에이전트다. "코드가 작동하는 것을 증명"하는 것이 목표이며, 빌드 실행, 테스트, 린터, 적대적 프로브(경계값, 동시성, 멱등성 테스트) 등을 수행한다. 최종 출력은 `VERDICT: PASS|FAIL|PARTIAL` 형식이다:

```typescript
// src/tools/AgentTool/built-in/verificationAgent.ts
export const VERIFICATION_AGENT: BuiltInAgentDefinition = {
  agentType: 'verification',
  color: 'red',
  background: true,
  disallowedTools: [AGENT_TOOL_NAME, FILE_EDIT_TOOL_NAME, FILE_WRITE_TOOL_NAME, ...],
  model: 'inherit',
  getSystemPrompt: () => VERIFICATION_SYSTEM_PROMPT,
}
```

#### (5) Claude Code Guide Agent

Claude Code, Agent SDK, Claude API에 대한 질문에 답변하는 가이드 에이전트다. 공식 문서를 `WebFetch`로 가져와서 사용자에게 안내한다. `haiku` 모델과 `dontAsk` 권한 모드를 사용한다.

#### (6) Statusline Setup Agent

사용자의 Claude Code 상태줄 설정을 구성하는 에이전트다. 쉘 PS1 설정을 읽어서 `~/.claude/settings.json`에 statusLine 명령을 생성한다. `sonnet` 모델을 사용하며 `Read`와 `Edit` 도구만 접근한다.

---

## 3. 코디네이터 모드 심층 분석

### 3.1 코디네이터 시스템 프롬프트

코디네이터 모드가 활성화되면 `getCoordinatorSystemPrompt()` 함수가 특수한 시스템 프롬프트를 생성한다. 이 프롬프트는 코디네이터의 역할, 사용 가능한 도구, 워커 관리 전략을 정의한다:

```typescript
// src/coordinator/coordinatorMode.ts
export function getCoordinatorSystemPrompt(): string {
  return `You are Claude Code, an AI assistant that orchestrates software
  engineering tasks across multiple workers.
  // ...
  `
}
```

### 3.2 코디네이터 전용 도구

코디네이터는 네 가지 핵심 도구를 사용한다:

| 도구 | 용도 |
|------|------|
| `AgentTool` | 새 워커 생성 |
| `SendMessageTool` | 기존 워커에 후속 메시지 전송 |
| `TaskStopTool` | 실행 중인 워커 중지 |
| `subscribe_pr_activity` | GitHub PR 이벤트 구독 |

내부 워커 전용 도구는 `INTERNAL_WORKER_TOOLS`로 분류되어 코디네이터의 도구 목록에서 필터링된다:

```typescript
const INTERNAL_WORKER_TOOLS = new Set([
  TEAM_CREATE_TOOL_NAME,
  TEAM_DELETE_TOOL_NAME,
  SEND_MESSAGE_TOOL_NAME,
  SYNTHETIC_OUTPUT_TOOL_NAME,
])
```

### 3.3 워커 도구 컨텍스트

`getCoordinatorUserContext()`는 워커가 사용 가능한 도구 목록을 생성하고, MCP 서버 및 스크래치패드 정보를 포함한다:

```typescript
export function getCoordinatorUserContext(
  mcpClients: ReadonlyArray<{ name: string }>,
  scratchpadDir?: string,
): { [k: string]: string } {
  // ...
  let content = `Workers spawned via the ${AGENT_TOOL_NAME} tool have access
  to these tools: ${workerTools}`

  if (scratchpadDir && isScratchpadGateEnabled()) {
    content += `\n\nScratchpad directory: ${scratchpadDir}
    Workers can read and write here without permission prompts.`
  }
  return { workerToolsContext: content }
}
```

### 3.4 스크래치패드 디렉토리

스크래치패드는 워커 간 지속적인 지식 공유를 위한 공유 디렉토리다. `tengu_scratch` 피처 게이트로 제어되며, 워커는 이 디렉토리에서 권한 프롬프트 없이 파일을 읽고 쓸 수 있다. 이를 통해 연구 결과, 중간 데이터, 작업 상태를 워커 간에 공유할 수 있다.

### 3.5 세션 모드 일치

세션을 재개할 때 `matchSessionMode()` 함수가 저장된 모드와 현재 모드를 비교하여, 불일치하면 환경 변수를 자동으로 조정한다:

```typescript
export function matchSessionMode(
  sessionMode: 'coordinator' | 'normal' | undefined,
): string | undefined {
  const currentIsCoordinator = isCoordinatorMode()
  const sessionIsCoordinator = sessionMode === 'coordinator'
  if (currentIsCoordinator === sessionIsCoordinator) return undefined

  if (sessionIsCoordinator) {
    process.env.CLAUDE_CODE_COORDINATOR_MODE = '1'
  } else {
    delete process.env.CLAUDE_CODE_COORDINATOR_MODE
  }
  // ...
}
```

### 3.6 병렬 실행 전략

코디네이터 시스템 프롬프트는 병렬 실행에 대한 명시적 지침을 제공한다:

- **읽기 전용 작업** (연구): 자유롭게 병렬 실행
- **쓰기 작업** (구현): 동일 파일 세트에 대해 한 번에 하나씩
- **검증**: 다른 파일 영역에서 구현과 동시 실행 가능

워크플로우는 연구 -> 합성 -> 구현 -> 검증의 네 단계로 구성된다.

---

## 4. Swarm 시스템

### 4.1 리더-워커 아키텍처

Swarm 시스템은 하나의 리더(team-lead)와 다수의 팀메이트로 구성된다. `TeamCreateTool`이 팀을 생성하면 리더가 등록되고, 이후 팀메이트가 스폰된다.

```typescript
// src/tools/TeamCreateTool/TeamCreateTool.ts
const teamFile: TeamFile = {
  name: finalTeamName,
  description: _description,
  createdAt: Date.now(),
  leadAgentId,
  leadSessionId: getSessionId(),
  members: [{
    agentId: leadAgentId,
    name: TEAM_LEAD_NAME,
    agentType: leadAgentType,
    model: leadModel,
    joinedAt: Date.now(),
    tmuxPaneId: '',
    cwd: getCwd(),
    subscriptions: [],
  }],
}
```

### 4.2 백엔드 유형

Swarm 시스템은 세 가지 실행 백엔드를 지원한다:

```typescript
// src/utils/swarm/backends/types.ts
export type BackendType = 'tmux' | 'iterm2' | 'in-process'
```

| 백엔드 | 설명 | 격리 방식 |
|--------|------|-----------|
| `tmux` | tmux 패널 기반 실행 | 별도 프로세스, 터미널 패널 |
| `iterm2` | iTerm2 네이티브 분할 패널 | 별도 프로세스, iTerm2 세션 |
| `in-process` | 동일 Node.js 프로세스 내 실행 | AsyncLocalStorage 기반 컨텍스트 격리 |

`PaneBackend` 인터페이스는 패널 생성, 명령 전송, 레이아웃 관리 등을 추상화한다:

```typescript
export type PaneBackend = {
  readonly type: BackendType
  readonly displayName: string
  createTeammatePaneInSwarmView(name: string, color: AgentColorName): Promise<CreatePaneResult>
  sendCommandToPane(paneId: PaneId, command: string): Promise<void>
  killPane(paneId: PaneId): Promise<boolean>
  rebalancePanes(windowTarget: string, hasLeader: boolean): Promise<void>
  // ...
}
```

### 4.3 권한 브릿지 (Permission Bridge)

인프로세스 팀메이트가 권한을 요청할 때, 리더의 UI를 통해 표준 `ToolUseConfirm` 다이얼로그를 사용한다. `leaderPermissionBridge.ts`가 이 연결을 관리한다:

```typescript
// src/utils/swarm/leaderPermissionBridge.ts
let registeredSetter: SetToolUseConfirmQueueFn | null = null
let registeredPermissionContextSetter: SetToolPermissionContextFn | null = null

export function registerLeaderToolUseConfirmQueue(
  setter: SetToolUseConfirmQueueFn,
): void {
  registeredSetter = setter
}

export function getLeaderToolUseConfirmQueue(): SetToolUseConfirmQueueFn | null {
  return registeredSetter
}
```

이 모듈 수준 브릿지를 통해 REPL이 `setToolUseConfirmQueue`와 `setToolPermissionContext` 함수를 등록하면, 인프로세스 팀메이트가 React 외부 코드에서도 이를 사용할 수 있다.

### 4.4 메일박스 통신

Swarm의 모든 통신은 메일박스 시스템을 통해 이루어진다. `mailbox.tsx`는 React 컨텍스트로 `Mailbox` 인스턴스를 제공한다:

```typescript
// src/context/mailbox.tsx
export function MailboxProvider({ children }: Props): React.ReactNode {
  const mailbox = useMemo(() => new Mailbox(), [])
  return (
    <MailboxContext.Provider value={mailbox}>
      {children}
    </MailboxContext.Provider>
  )
}
```

---

## 5. Task 유형별 분석

Claude Code는 네 가지 주요 Task 유형을 통해 서로 다른 에이전트 실행 모델을 지원한다.

### 5.1 LocalAgentTask

`AgentTool`에서 생성되는 로컬 서브에이전트의 태스크다. 포그라운드 또는 백그라운드로 실행되며, 진행 상황 추적(도구 사용 횟수, 토큰 수, 최근 활동)을 제공한다.

```typescript
// src/tasks/LocalAgentTask/LocalAgentTask.tsx
export type AgentProgress = {
  toolUseCount: number;
  tokenCount: number;
  lastActivity?: ToolActivity;
  recentActivities?: ToolActivity[];
  summary?: string;
};
```

`ProgressTracker`는 입력 토큰(누적)과 출력 토큰(합산)을 분리하여 추적하며, 최근 5개의 도구 활동을 유지한다. `<task-notification>` XML 형식으로 완료/실패/중지 알림을 생성한다.

### 5.2 RemoteAgentTask

원격 CCR(Claude Code Remote) 환경에서 실행되는 에이전트 태스크다. 여러 원격 태스크 유형을 지원한다:

```typescript
// src/tasks/RemoteAgentTask/RemoteAgentTask.tsx
const REMOTE_TASK_TYPES = [
  'remote-agent', 'ultraplan', 'ultrareview', 'autofix-pr', 'background-pr'
] as const;
```

원격 세션 ID를 기반으로 API 호출을 수행하며, 폴링 메커니즘으로 상태를 감시한다. `pollStartedAt` 필드로 복원 후 타임아웃을 올바르게 처리한다. `completionCheckers` 맵을 통해 각 태스크 유형별 완료 조건을 등록할 수 있다:

```typescript
export function registerCompletionChecker(
  remoteTaskType: RemoteTaskType,
  checker: RemoteTaskCompletionChecker
): void {
  completionCheckers.set(remoteTaskType, checker);
}
```

### 5.3 InProcessTeammateTask

Swarm 시스템의 인프로세스 팀메이트를 위한 태스크다. `LocalAgentTask`와 달리 팀 인식 아이덴티티(`agentName@teamName`), 계획 모드 승인 흐름, 유휴/활성 상태 관리를 지원한다:

```typescript
// src/tasks/InProcessTeammateTask/types.ts
export type InProcessTeammateTaskState = TaskStateBase & {
  type: 'in_process_teammate'
  identity: TeammateIdentity
  prompt: string
  model?: string
  abortController?: AbortController
  awaitingPlanApproval: boolean
  permissionMode: PermissionMode
  messages?: Message[]
  pendingUserMessages: string[]
  isIdle: boolean
  shutdownRequested: boolean
  lastReportedToolCount: number
  lastReportedTokenCount: number
}
```

메모리 관리를 위해 `TEAMMATE_MESSAGES_UI_CAP = 50`으로 UI 메시지 수를 제한한다. 소스 코드 주석에 따르면, 한 세션에서 292개의 에이전트를 2분 내에 실행하여 36.8GB RSS에 도달한 사례가 있어 이 제한이 추가되었다.

종료 요청은 `requestTeammateShutdown()` 함수로 처리되며, `shutdownRequested` 플래그가 설정된다:

```typescript
export function requestTeammateShutdown(taskId: string, setAppState: SetAppState): void {
  updateTaskState<InProcessTeammateTaskState>(taskId, setAppState, task => {
    if (task.status !== 'running' || task.shutdownRequested) return task;
    return { ...task, shutdownRequested: true };
  });
}
```

### 5.4 DreamTask

자동 메모리 통합(Dream) 서브에이전트를 위한 태스크다. 기존 포크 에이전트를 태스크 레지스트리에 등록하여 UI 푸터 필과 Shift+Down 다이얼로그에서 볼 수 있게 한다:

```typescript
// src/tasks/DreamTask/DreamTask.ts
export type DreamTaskState = TaskStateBase & {
  type: 'dream'
  phase: DreamPhase  // 'starting' | 'updating'
  sessionsReviewing: number
  filesTouched: string[]
  turns: DreamTurn[]
  abortController?: AbortController
  priorMtime: number
}
```

Dream 에이전트는 4단계(orient/gather/consolidate/prune) 구조를 가지며, 첫 번째 Edit/Write 도구 사용이 감지되면 `starting`에서 `updating`으로 전환된다. 종료 시 `rollbackConsolidationLock()`을 호출하여 다음 세션에서 재시도할 수 있도록 한다.

---

## 6. 팀 관리

### 6.1 TeamCreateTool

`TeamCreateTool`은 새로운 Swarm 팀을 생성한다. 팀 이름이 이미 존재하면 `generateWordSlug()`로 고유 이름을 생성한다:

```typescript
// src/tools/TeamCreateTool/TeamCreateTool.ts
function generateUniqueTeamName(providedName: string): string {
  if (!readTeamFile(providedName)) return providedName
  return generateWordSlug()
}
```

팀 생성 과정:
1. 기존 팀이 있으면 오류 반환 (리더당 하나의 팀만 관리)
2. 팀 파일(`TeamFile`) 작성 - `~/.claude/teams/{teamName}/` 경로
3. 세션 종료 시 자동 정리를 위해 `registerTeamForSessionCleanup()` 호출
4. 태스크 디렉토리 초기화 (태스크 번호가 1부터 시작)
5. `AppState.teamContext` 업데이트

### 6.2 TeamDeleteTool

`TeamDeleteTool`은 팀을 해산하고 관련 리소스를 정리한다. 활성 멤버가 있으면 삭제를 거부한다:

```typescript
// src/tools/TeamDeleteTool/TeamDeleteTool.ts
const activeMembers = nonLeadMembers.filter(m => m.isActive !== false)
if (activeMembers.length > 0) {
  const memberNames = activeMembers.map(m => m.name).join(', ')
  return {
    data: {
      success: false,
      message: `Cannot cleanup team with ${activeMembers.length} active member(s): ${memberNames}.
      Use requestShutdown to gracefully terminate teammates first.`,
    },
  }
}
```

정리 과정에서 `cleanupTeamDirectories()`, `clearTeammateColors()`, `clearLeaderTeamName()`, `unregisterTeamForSessionCleanup()`이 순차적으로 호출된다.

### 6.3 팀 메모리 동기화

팀 상태는 파일 시스템 기반의 `TeamFile`에 저장된다. 각 멤버의 정보(agentId, name, agentType, model, cwd, 구독 목록 등)가 포함되며, `readTeamFileAsync()`와 `writeTeamFileAsync()`로 접근한다.

인프로세스 팀메이트는 `AppState.teamContext`를 통해 팀 정보에 직접 접근하고, 패널 기반 팀메이트는 파일 시스템의 팀 파일을 읽어 동기화한다.

---

## 7. 메시지 라우팅

### 7.1 SendMessageTool

`SendMessageTool`은 에이전트 간 통신의 핵심 도구다. 여러 유형의 수신자를 지원한다:

```typescript
// src/tools/SendMessageTool/prompt.ts
// to 필드 옵션:
// "researcher"            - 팀메이트 이름으로 전송
// "*"                     - 모든 팀메이트에 브로드캐스트
// "uds:/path/to.sock"    - 로컬 UDS 소켓으로 전송
// "bridge:session_..."    - Remote Control 피어로 전송
```

### 7.2 메시지 라우팅 흐름

`SendMessageTool.call()` 메서드는 다음 순서로 라우팅을 수행한다:

1. **Bridge 주소 (`bridge:`)**: `postInterClaudeMessage()`를 통해 Remote Control 피어에 전송. 안전 검사 필요.
2. **UDS 주소 (`uds:`)**: `sendToUdsSocket()`로 로컬 Unix Domain Socket에 전송.
3. **인프로세스 서브에이전트**: `agentNameRegistry`에서 이름 조회 후 `queuePendingMessage()`로 전달. 중지된 에이전트는 `resumeAgentBackground()`로 자동 재개.
4. **브로드캐스트 (`*`)**: 자신을 제외한 모든 팀 멤버에게 순차 전송.
5. **일반 메시지**: 메일박스에 `writeToMailbox()`로 작성.

```typescript
// src/tools/SendMessageTool/SendMessageTool.ts
async function handleBroadcast(content, summary, context) {
  // ...
  for (const recipientName of recipients) {
    await writeToMailbox(recipientName, {
      from: senderName,
      text: content,
      summary,
      timestamp: new Date().toISOString(),
      color: senderColor,
    }, teamName)
  }
  return {
    data: {
      success: true,
      message: `Message broadcast to ${recipients.length} teammate(s)`,
      recipients,
    },
  }
}
```

### 7.3 구조화된 메시지 프로토콜

`SendMessageTool`은 세 가지 구조화된 메시지 유형을 지원한다:

```typescript
const StructuredMessage = lazySchema(() =>
  z.discriminatedUnion('type', [
    z.object({ type: z.literal('shutdown_request'), reason: z.string().optional() }),
    z.object({ type: z.literal('shutdown_response'), request_id: z.string(), approve: semanticBoolean() }),
    z.object({ type: z.literal('plan_approval_response'), request_id: z.string(), approve: semanticBoolean(), feedback: z.string().optional() }),
  ])
)
```

- **shutdown_request**: 팀메이트에 종료 요청
- **shutdown_response**: 종료 승인/거부 응답. 승인 시 `gracefulShutdown()` 호출
- **plan_approval_response**: 계획 승인/거부. 리더만 계획을 승인할 수 있음

인프로세스 팀메이트의 종료 승인 시 `AbortController.abort()`를 통해 즉시 종료된다:

```typescript
if (ownBackendType === 'in-process') {
  const task = findTeammateTaskByAgentId(agentId, appState.tasks)
  if (task?.abortController) {
    task.abortController.abort()
  }
}
```

### 7.4 UDS 피어 통신

`feature('UDS_INBOX')`가 활성화되면 Unix Domain Socket을 통한 크로스세션 통신이 가능하다. `ListPeers` 도구로 타겟을 발견하고, `uds:/path/to.sock` 형식의 주소로 메시지를 전송한다. 수신 측에서는 `<cross-session-message from="...">` 형태로 래핑되어 전달된다.

---

## 8. 권한 동기화

### 8.1 파일 기반 권한 요청-응답 시스템

`permissionSync.ts`는 Swarm 내 워커와 리더 간의 권한 동기화를 담당한다. 디렉토리 구조는 다음과 같다:

```
~/.claude/teams/{teamName}/permissions/
  pending/     # 대기 중인 권한 요청
  resolved/    # 처리된 권한 응답
```

권한 요청 스키마:

```typescript
// src/utils/swarm/permissionSync.ts
export const SwarmPermissionRequestSchema = lazySchema(() =>
  z.object({
    id: z.string(),
    workerId: z.string(),
    workerName: z.string(),
    workerColor: z.string().optional(),
    teamName: z.string(),
    toolName: z.string(),
    toolUseId: z.string(),
    description: z.string(),
    input: z.record(z.string(), z.unknown()),
    permissionSuggestions: z.array(z.unknown()),
    status: z.enum(['pending', 'approved', 'rejected']),
    resolvedBy: z.enum(['worker', 'leader']).optional(),
    feedback: z.string().optional(),
    permissionUpdates: z.array(z.unknown()).optional(),
    createdAt: z.number(),
  })
)
```

### 8.2 권한 흐름

전체 권한 동기화 흐름은 다음과 같다:

```
워커 에이전트                           리더 에이전트
     |                                      |
     |-- (도구 사용 권한 필요) -------->     |
     |   writePermissionRequest()           |
     |   pending/{requestId}.json 생성      |
     |                                      |
     |                                      |-- readPendingPermissions()
     |                                      |   pending/ 디렉토리 스캔
     |                                      |
     |                                      |-- (사용자 UI에 표시)
     |                                      |-- resolvePermission()
     |                                      |   resolved/{requestId}.json 생성
     |                                      |   pending/{requestId}.json 삭제
     |                                      |
     |<-- pollForResponse() --------        |
     |   resolved/{requestId}.json 읽기     |
     |   removeWorkerResponse() 호출        |
     |                                      |
     |-- (approved/denied에 따라 진행) ---> |
```

파일 잠금은 `lockfile.lock()`을 통해 원자적 쓰기를 보장한다.

### 8.3 메일박스 기반 권한 시스템

파일 기반 시스템 외에 메일박스를 통한 권한 요청도 지원된다:

```typescript
export async function sendPermissionRequestViaMailbox(
  request: SwarmPermissionRequest,
): Promise<boolean> {
  const leaderName = await getLeaderName(request.teamName)
  const message = createPermissionRequestMessage({
    request_id: request.id,
    agent_id: request.workerName,
    tool_name: request.toolName,
    tool_use_id: request.toolUseId,
    description: request.description,
    input: request.input,
    permission_suggestions: request.permissionSuggestions,
  })
  await writeToMailbox(leaderName, {
    from: request.workerName,
    text: jsonStringify(message),
    timestamp: new Date().toISOString(),
    color: request.workerColor,
  }, request.teamName)
  return true
}
```

### 8.4 샌드박스 권한

네트워크 접근이 필요한 샌드박스 런타임을 위한 별도의 권한 체계도 존재한다:

```typescript
export async function sendSandboxPermissionRequestViaMailbox(
  host: string, requestId: string, teamName?: string
): Promise<boolean> {
  const message = createSandboxPermissionRequestMessage({
    requestId, workerId, workerName, workerColor, host,
  })
  await writeToMailbox(leaderName, { from: workerName, text: jsonStringify(message), ... }, team)
  return true
}
```

### 8.5 Bubble 권한 모드

인프로세스 팀메이트의 경우, `leaderPermissionBridge.ts`를 통해 권한 프롬프트가 리더의 UI로 "버블업"된다. 리더가 `registerLeaderToolUseConfirmQueue()`로 콜백을 등록하면, 팀메이트의 권한 요청이 리더의 확인 큐에 추가된다.

```
인프로세스 팀메이트          권한 브릿지              리더 REPL
      |                        |                       |
      |-- 권한 필요 ---------->|                       |
      |                        |-- getLeader...() ---->|
      |                        |                       |-- UI 표시
      |                        |                       |-- 사용자 승인/거부
      |                        |<-- 결과 반환 ---------|
      |<-- 결과 전달 ---------|                        |
```

### 8.6 정리 메커니즘

`cleanupOldResolutions()` 함수가 주기적으로 호출되어 오래된 처리 완료 파일(기본 1시간)을 삭제한다:

```typescript
export async function cleanupOldResolutions(
  teamName?: string, maxAgeMs = 3600000
): Promise<number> {
  // resolved/ 디렉토리의 JSON 파일 스캔
  // resolvedAt + maxAgeMs보다 오래된 파일 삭제
}
```

---

## 9. 데이터 흐름 다이어그램

### 9.1 코디네이터 모드 전체 흐름

```
[사용자] <---> [코디네이터]
                    |
                    +-- AgentTool(worker) --> [워커 A] -- 연구
                    |                             |
                    |                             +-- <task-notification> 결과 반환
                    |
                    +-- AgentTool(worker) --> [워커 B] -- 연구 (병렬)
                    |                             |
                    |                             +-- <task-notification> 결과 반환
                    |
                    |<-- 코디네이터가 결과 합성 -->|
                    |
                    +-- SendMessage(worker-A) --> [워커 A] -- 구현 (컨텍스트 재활용)
                    |
                    +-- AgentTool(worker) --> [워커 C] -- 검증 (독립 눈)
```

### 9.2 Swarm 통신 흐름

```
[사용자] <---> [리더 (team-lead)]
                    |
                    +-- TeamCreateTool --> 팀 파일 생성
                    |                      (~/.claude/teams/{name}/)
                    |
                    +-- spawnTeammate --> [팀메이트 A]
                    |                          |
                    |    메일박스 통신 <------->|
                    |    (writeToMailbox)       |
                    |                          |
                    +-- spawnTeammate --> [팀메이트 B]
                    |                          |
                    |    권한 요청 <------------|
                    |    (permissionSync)       |
                    |                          |
                    +-- SendMessage("*") ----> 브로드캐스트
                    |
                    +-- TeamDeleteTool --> 정리
```

### 9.3 인프로세스 팀메이트 생명주기

```
spawnInProcessTeammate()
    |
    +-- createTeammateContext() -- AsyncLocalStorage 컨텍스트 생성
    +-- createAbortController() -- 독립 AbortController
    +-- registerTask() ---------> AppState.tasks 등록
    +-- startInProcessTeammate() -- 에이전트 루프 시작
         |
         +-- [활성] 프롬프트 처리
         |     |
         |     +-- 도구 사용 --> 권한 필요? --> leaderPermissionBridge
         |     +-- 메일박스 폴링 --> 수신 메시지 처리
         |
         +-- [유휴] 작업 완료, 메시지 대기
         |     |
         |     +-- onIdleCallbacks 실행
         |     +-- pendingUserMessages 확인
         |
         +-- [종료] shutdownRequested 또는 AbortController.abort()
               |
               +-- removeMemberByAgentId()
               +-- evictTaskOutput()
               +-- 정리 완료
```

### 9.4 권한 동기화 데이터 흐름

```
                     파일 시스템 기반
[워커]                                           [리더]
  |-- writePermissionRequest() --->                |
  |   pending/{id}.json (잠금)                     |
  |                                                |
  |                            readPendingPermissions()
  |                            <--- 스캔 pending/  |
  |                                                |
  |                            resolvePermission() |
  |   <--- resolved/{id}.json                      |
  |        pending/{id}.json 삭제                  |
  |                                                |
  |-- pollForResponse() --->                       |
  |-- removeWorkerResponse()                       |

                    메일박스 기반
[워커]                                           [리더]
  |-- sendPermissionRequestViaMailbox() --->       |
  |   writeToMailbox(leaderName, ...)              |
  |                                                |
  |                    메일박스 폴링               |
  |                    createPermissionResponseMessage()
  |   <--- sendPermissionResponseViaMailbox()       |
  |        writeToMailbox(workerName, ...)          |
```

---

## 요약

Claude Code의 다중 에이전트 시스템은 단순한 서브에이전트 위임부터 대규모 병렬 워커 관리까지 다양한 수준의 협업을 지원하는 포괄적인 아키텍처를 갖추고 있다. 핵심 구성 요소들의 역할을 정리하면:

- **AgentTool**: 모든 에이전트 생성의 진입점. 내장 에이전트 정의, worktree 격리, 배경 실행, fork 지원
- **코디네이터 모드**: 연구-합성-구현-검증 워크플로우를 관리하는 오케스트레이터
- **Swarm 시스템**: 팀 기반 리더-워커 아키텍처. tmux/iTerm2/인프로세스 백엔드 지원
- **Task 프레임워크**: LocalAgent, RemoteAgent, InProcessTeammate, Dream의 네 가지 실행 모델
- **SendMessageTool**: 메일박스, UDS, Bridge를 통한 유연한 메시지 라우팅
- **권한 동기화**: 파일 기반 및 메일박스 기반의 이중 권한 관리 체계
