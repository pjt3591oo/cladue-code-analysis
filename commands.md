---
layout: default
title: "명령어(Commands) 시스템 심층 분석"
description: "Claude Code CLI의 80+ 슬래시 명령어, 등록 시스템, 실행 흐름 상세 분석"
---

# 명령어(Commands) 시스템 심층 분석

Claude Code CLI는 80개 이상의 슬래시 명령어를 통해 Git 작업, 세션 관리, 설정 변경, 도구 관리, 원격 제어, 디버깅 등 광범위한 기능을 제공한다. 이 문서는 `src/commands.ts`와 `src/types/command.ts`, 그리고 개별 명령어 소스 파일을 기반으로 명령어 시스템의 전체 아키텍처를 분석한다.

---

## 1. 명령어 등록 시스템

### 1.1 COMMANDS() 메모이즈드 함수

명령어 시스템의 핵심은 `src/commands.ts`에 정의된 `COMMANDS()` 함수이다. 이 함수는 lodash의 `memoize`를 사용하여 최초 호출 시에만 명령어 배열을 구성하고, 이후에는 캐시된 결과를 반환한다.

```typescript
import memoize from 'lodash-es/memoize.js'

const COMMANDS = memoize((): Command[] => [
  addDir,
  advisor,
  agents,
  branch,
  btw,
  chrome,
  clear,
  color,
  compact,
  config,
  // ... 60개 이상의 명령어
  ...(bridge ? [bridge] : []),
  ...(voiceCommand ? [voiceCommand] : []),
  // ... 조건부 명령어들
  ...(!isUsing3PServices() ? [logout, login()] : []),
  ...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
    ? INTERNAL_ONLY_COMMANDS
    : []),
])
```

함수로 선언한 이유는 주석에 명시되어 있다: "Declared as a function so that we don't run this until getCommands is called, since underlying functions read from config, which can't be read at module initialization time." 즉, 설정 파일을 모듈 초기화 시점에 읽을 수 없기 때문에 지연 실행(lazy evaluation)이 필요하다.

### 1.2 조건부 동적 임포트 (Dead Code Elimination)

빌드 시 번들 크기를 최적화하기 위해, 피처 플래그에 따라 조건부로 모듈을 임포트한다. `bun:bundle`의 `feature()` 함수를 사용하여 빌드 타임에 데드 코드를 제거한다.

```typescript
import { feature } from 'bun:bundle'

const proactive =
  feature('PROACTIVE') || feature('KAIROS')
    ? require('./commands/proactive.js').default
    : null

const bridge = feature('BRIDGE_MODE')
  ? require('./commands/bridge/index.js').default
  : null

const voiceCommand = feature('VOICE_MODE')
  ? require('./commands/voice/index.js').default
  : null

const forceSnip = feature('HISTORY_SNIP')
  ? require('./commands/force-snip.js').default
  : null

const forkCmd = feature('FORK_SUBAGENT')
  ? require('./commands/fork/index.js').default
  : null

const buddy = feature('BUDDY')
  ? require('./commands/buddy/index.js').default
  : null
```

이 패턴은 `require()`를 사용하는데, 이는 Bun 번들러의 데드 코드 제거(tree shaking)가 조건부 `require`에 대해 동작하기 때문이다. 피처 플래그가 `false`이면 해당 모듈은 번들에 포함되지 않는다.

피처 플래그 목록:
- `PROACTIVE` / `KAIROS`: 프로액티브 명령어
- `KAIROS_BRIEF`: 브리핑 명령어
- `BRIDGE_MODE`: 브릿지(원격 제어) 명령어
- `DAEMON` + `BRIDGE_MODE`: 원격 제어 서버
- `VOICE_MODE`: 음성 명령어
- `HISTORY_SNIP`: 히스토리 강제 스닙
- `WORKFLOW_SCRIPTS`: 워크플로우 명령어
- `CCR_REMOTE_SETUP`: 원격 설정
- `EXPERIMENTAL_SKILL_SEARCH`: 실험적 스킬 검색
- `KAIROS_GITHUB_WEBHOOKS`: GitHub 웹훅 구독
- `ULTRAPLAN`: 울트라플랜
- `TORCH`: 토치
- `UDS_INBOX`: 피어 명령어
- `FORK_SUBAGENT`: 포크 서브에이전트
- `BUDDY`: 버디

### 1.3 로드 우선순위

`loadAllCommands()` 함수는 모든 명령어 소스를 병렬로 로드하고 특정 순서로 합친다.

```typescript
const loadAllCommands = memoize(async (cwd: string): Promise<Command[]> => {
  const [
    { skillDirCommands, pluginSkills, bundledSkills, builtinPluginSkills },
    pluginCommands,
    workflowCommands,
  ] = await Promise.all([
    getSkills(cwd),
    getPluginCommands(),
    getWorkflowCommands ? getWorkflowCommands(cwd) : Promise.resolve([]),
  ])

  return [
    ...bundledSkills,        // 1순위: 번들 스킬
    ...builtinPluginSkills,  // 2순위: 내장 플러그인 스킬
    ...skillDirCommands,     // 3순위: 스킬 디렉토리 명령어
    ...workflowCommands,     // 4순위: 워크플로우 명령어
    ...pluginCommands,       // 5순위: 플러그인 명령어
    ...pluginSkills,         // 6순위: 플러그인 스킬
    ...COMMANDS(),           // 7순위: 내장 명령어
  ]
})
```

이 순서는 중요하다. 번들 스킬이 최우선으로 등록되고, 내장 명령어가 가장 마지막에 등록된다. `findCommand()` 함수는 배열을 순회하면서 첫 번째 매치를 반환하므로, 앞에 위치한 명령어가 동일 이름의 뒤쪽 명령어를 오버라이드한다.

### 1.4 가용성(Availability) 필터링

최종적으로 `getCommands()`는 두 가지 필터를 거친다:

```typescript
export async function getCommands(cwd: string): Promise<Command[]> {
  const allCommands = await loadAllCommands(cwd)
  const dynamicSkills = getDynamicSkills()
  const baseCommands = allCommands.filter(
    _ => meetsAvailabilityRequirement(_) && isCommandEnabled(_),
  )
  // ... 동적 스킬 중복 제거 및 삽입
}
```

`meetsAvailabilityRequirement()`는 인증/프로바이더 환경에 따라 명령어를 필터링한다:

```typescript
export function meetsAvailabilityRequirement(cmd: Command): boolean {
  if (!cmd.availability) return true
  for (const a of cmd.availability) {
    switch (a) {
      case 'claude-ai':
        if (isClaudeAISubscriber()) return true
        break
      case 'console':
        if (!isClaudeAISubscriber() && !isUsing3PServices()
            && isFirstPartyAnthropicBaseUrl())
          return true
        break
    }
  }
  return false
}
```

`availability` 필드가 없는 명령어는 모든 환경에서 사용 가능하고, `['claude-ai']`로 설정된 명령어는 Claude AI 구독자에게만, `['console']`은 Console API 키 사용자에게만 노출된다.

---

## 2. 명령어 3가지 타입

`src/types/command.ts`에서 명령어는 세 가지 타입으로 분류된다:

```typescript
export type Command = CommandBase &
  (PromptCommand | LocalCommand | LocalJSXCommand)
```

### 2.1 prompt 타입

`prompt` 타입 명령어는 모델에게 전송할 프롬프트를 생성한다. 핵심 인터페이스:

```typescript
export type PromptCommand = {
  type: 'prompt'
  progressMessage: string
  contentLength: number
  argNames?: string[]
  allowedTools?: string[]
  model?: string
  source: SettingSource | 'builtin' | 'mcp' | 'plugin' | 'bundled'
  context?: 'inline' | 'fork'
  agent?: string
  effort?: EffortValue
  paths?: string[]
  getPromptForCommand(
    args: string,
    context: ToolUseContext,
  ): Promise<ContentBlockParam[]>
}
```

주요 필드 설명:
- **`getPromptForCommand`**: 사용자 인자와 실행 컨텍스트를 받아 모델에 전송할 콘텐츠 블록 배열을 반환하는 핵심 메서드
- **`allowedTools`**: 이 명령어가 실행될 때 모델이 사용할 수 있는 도구 목록. 예: `['Bash(git add:*)', 'Bash(git commit:*)']`
- **`context: 'fork'`**: 서브에이전트로 별도 컨텍스트에서 실행. `'inline'`(기본값)은 현재 대화에 프롬프트를 확장
- **`source`**: 명령어의 출처 (`'builtin'`, `'plugin'`, `'mcp'`, `'bundled'` 등)
- **`paths`**: Glob 패턴으로 파일 경로 필터링. 설정 시 모델이 해당 파일을 접촉한 후에만 스킬이 표시

실제 구현 예시 - `/commit` 명령어:

```typescript
const command = {
  type: 'prompt',
  name: 'commit',
  description: 'Create a git commit',
  allowedTools: [
    'Bash(git add:*)',
    'Bash(git status:*)',
    'Bash(git commit:*)',
  ],
  contentLength: 0,
  progressMessage: 'creating commit',
  source: 'builtin',
  async getPromptForCommand(_args, context) {
    const promptContent = getPromptContent()
    const finalContent = await executeShellCommandsInPrompt(
      promptContent, context, '/commit',
    )
    return [{ type: 'text', text: finalContent }]
  },
} satisfies Command
```

`/commit`은 Git 상태, diff, 브랜치, 최근 커밋 로그를 `!\`command\`` 구문으로 셸 명령 실행 후 프롬프트에 삽입하여 모델에게 전달한다.

또 다른 예시 - `/review` 명령어:

```typescript
const review: Command = {
  type: 'prompt',
  name: 'review',
  description: 'Review a pull request',
  progressMessage: 'reviewing pull request',
  contentLength: 0,
  source: 'builtin',
  async getPromptForCommand(args): Promise<ContentBlockParam[]> {
    return [{ type: 'text', text: LOCAL_REVIEW_PROMPT(args) }]
  },
}
```

`/security-review`는 마크다운 프론트매터에서 `allowed-tools`를 파싱하는 패턴을 보여준다:

```markdown
---
allowed-tools: Bash(git diff:*), Bash(git status:*), Bash(git log:*), Read, Glob, Grep, LS, Task
description: Complete a security review of the pending changes
---
```

### 2.2 local 타입

`local` 타입 명령어는 서버 호출 없이 로컬에서 직접 실행되며, `LocalCommandResult`를 반환한다:

```typescript
export type LocalCommandResult =
  | { type: 'text'; value: string }
  | {
      type: 'compact'
      compactionResult: CompactionResult
      displayText?: string
    }
  | { type: 'skip' }
```

세 가지 반환 타입:
- **`text`**: 텍스트 결과를 사용자에게 표시
- **`compact`**: 컴팩션(대화 요약 및 컨텍스트 축소) 결과 반환
- **`skip`**: 아무것도 표시하지 않음

```typescript
type LocalCommand = {
  type: 'local'
  supportsNonInteractive: boolean
  load: () => Promise<LocalCommandModule>
}
```

`supportsNonInteractive`는 비대화형 세션(파이프, CI 환경)에서의 사용 가능 여부를 나타낸다.

실제 구현 예시 - `/compact`:

```typescript
const compact = {
  type: 'local',
  name: 'compact',
  description: 'Clear conversation history but keep a summary in context.',
  isEnabled: () => !isEnvTruthy(process.env.DISABLE_COMPACT),
  supportsNonInteractive: true,
  argumentHint: '<optional custom summarization instructions>',
  load: () => import('./compact.js'),
} satisfies Command
```

또 다른 예시 - `/vim`:

```typescript
const command = {
  name: 'vim',
  description: 'Toggle between Vim and Normal editing modes',
  supportsNonInteractive: false,
  type: 'local',
  load: () => import('./vim.js'),
} satisfies Command
```

### 2.3 local-jsx 타입

`local-jsx` 타입 명령어는 React(Ink) 컴포넌트를 렌더링하며, 터미널에 인터랙티브 UI를 표시한다:

```typescript
type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<LocalJSXCommandModule>
}
```

콜 시그니처는 `onDone` 콜백을 포함한다:

```typescript
export type LocalJSXCommandCall = (
  onDone: LocalJSXCommandOnDone,
  context: ToolUseContext & LocalJSXCommandContext,
  args: string,
) => Promise<React.ReactNode>
```

`onDone` 콜백의 옵션:

```typescript
export type LocalJSXCommandOnDone = (
  result?: string,
  options?: {
    display?: CommandResultDisplay  // 'skip' | 'system' | 'user'
    shouldQuery?: boolean           // 완료 후 모델에게 쿼리 전송 여부
    metaMessages?: string[]         // 모델에게 보이지만 사용자에게 숨겨진 메시지
    nextInput?: string              // 다음 입력 설정
    submitNextInput?: boolean       // 다음 입력 자동 제출
  },
) => void
```

실제 구현 예시 - `/config`:

```typescript
const config = {
  aliases: ['settings'],
  type: 'local-jsx',
  name: 'config',
  description: 'Open config panel',
  load: () => import('./config.js'),
} satisfies Command
```

`/model` 명령어는 동적 속성을 활용하는 패턴을 보여준다:

```typescript
export default {
  type: 'local-jsx',
  name: 'model',
  get description() {
    return `Set the AI model for Claude Code (currently ${renderModelName(getMainLoopModel())})`
  },
  argumentHint: '[model]',
  get immediate() {
    return shouldInferenceConfigCommandBeImmediate()
  },
  load: () => import('./model.js'),
} satisfies Command
```

`get description()`과 `get immediate()`은 getter를 사용하여 호출 시점에 현재 상태를 반영한다.

---

## 3. CommandBase 공통 속성

모든 명령어 타입이 공유하는 기본 속성:

```typescript
export type CommandBase = {
  availability?: CommandAvailability[]
  description: string
  hasUserSpecifiedDescription?: boolean
  isEnabled?: () => boolean
  isHidden?: boolean
  name: string
  aliases?: string[]
  isMcp?: boolean
  argumentHint?: string
  whenToUse?: string
  version?: string
  disableModelInvocation?: boolean
  userInvocable?: boolean
  loadedFrom?: 'commands_DEPRECATED' | 'skills' | 'plugin' | 'managed' | 'bundled' | 'mcp'
  kind?: 'workflow'
  immediate?: boolean
  isSensitive?: boolean
  userFacingName?: () => string
}
```

주요 필드:
- **`isEnabled`**: 런타임에 명령어 활성화 여부를 결정. 기본값 `true`
- **`isHidden`**: typeahead/help에서 숨김 여부
- **`aliases`**: 별칭 배열 (예: `/clear`는 `['reset', 'new']`)
- **`immediate`**: `true`이면 큐를 우회하여 즉시 실행
- **`isSensitive`**: `true`이면 인자를 대화 기록에서 마스킹
- **`disableModelInvocation`**: 모델이 이 명령어를 호출하지 못하게 차단
- **`userInvocable`**: 사용자가 `/skill-name`으로 직접 호출 가능 여부

---

## 4. 전체 명령어 카탈로그 (소스 코드 기반 상세)

> 아래 표는 `src/commands.ts`의 `COMMANDS()` 함수와 각 명령어의 `index.ts` 소스 파일에서 추출한 실제 메타데이터이다. `immediate`, `isSensitive`, `availability`, `argumentHint`, `isHidden` 등 특수 속성을 모두 포함한다.

**범례:**
- **immediate**: `true`이면 큐를 우회하여 즉시 실행 (모델 응답 중에도 실행 가능)
- **isSensitive**: `true`이면 인자가 대화 기록에서 마스킹됨
- **availability**: `claude-ai` = Claude AI 구독자, `console` = Console API 키 사용자. 빈칸이면 모든 환경에서 사용 가능
- **isHidden**: 숨김 처리 시 typeahead/help에서 노출되지 않음
- **getter**: `get` 키워드 사용 시 호출 시점의 런타임 상태를 동적으로 반영

### 4.1 Git / 개발 명령어

| 명령어 | 타입 | 별칭 | 설명 | argumentHint | immediate | availability | isHidden | 활성화 조건 | 소스 파일 |
|--------|------|------|------|-------------|-----------|-------------|----------|-------------|-----------|
| `/commit` | prompt | - | Git 커밋 생성. `git status`, `git diff HEAD`, 브랜치, 로그 수집 후 커밋 | - | - | - | - | 내부 전용 | `commands/commit.ts` |
| `/commit-push-pr` | prompt | - | 커밋, 푸시, PR 생성 일괄 수행 | - | - | - | - | 내부 전용 | `commands/commit-push-pr.ts` |
| `/diff` | local-jsx | - | 커밋되지 않은 변경사항과 턴별 diff 표시 | - | - | - | - | 항상 | `commands/diff/index.ts` |
| `/branch` | local-jsx | `fork` (FORK_SUBAGENT 미활성 시) | 현재 대화의 브랜치 생성 | `[name]` | - | - | - | 항상 | `commands/branch/index.ts` |
| `/review` | prompt | - | PR 코드 리뷰. `gh pr view`/`gh pr diff` 활용 | - | - | - | - | 항상 | `commands/review.ts` |
| `/ultrareview` | local-jsx | - | 심층 버그 탐색 (10-20분). Claude Code on the web | - | - | - | - | `isUltrareviewEnabled()` | `commands/review.ts` |
| `/security-review` | prompt | - | 보안 리뷰. 마크다운 프론트매터에서 `allowed-tools` 파싱 | - | - | - | - | 항상 | `commands/security-review.ts` |
| `/pr-comments` | prompt | - | GitHub PR 코멘트 가져오기 (플러그인 이전 래퍼) | - | - | - | - | 항상 | `commands/pr_comments/index.ts` |
| `/rewind` | local | `checkpoint` | 코드 및 대화를 이전 시점으로 복원 | `(빈칸)` | - | - | - | 항상 | `commands/rewind/index.ts` |
| `/init` | prompt | - | CLAUDE.md, 스킬, 훅 초기 설정 | - | - | - | - | `!DISABLE_INIT_COMMAND` | `commands/init.ts` |
| `/init-verifiers` | prompt | - | 검증기 초기화 | - | - | - | - | 내부 전용 | `commands/init-verifiers.ts` |
| `/bughunter` | - | - | 버그 탐색 도구 | - | - | - | - | 내부 전용 | `commands/bughunter/index.ts` |

`/commit` 명령어의 `allowedTools`:

```typescript
const ALLOWED_TOOLS = [
  'Bash(git add:*)',
  'Bash(git status:*)',
  'Bash(git commit:*)',
]
```

`/commit-push-pr` 명령어의 `allowedTools`:

```typescript
const ALLOWED_TOOLS = [
  'Bash(git checkout --branch:*)',
  'Bash(git checkout -b:*)',
  'Bash(git add:*)',
  'Bash(git status:*)',
  'Bash(git push:*)',
  'Bash(git commit:*)',
  'Bash(gh pr create:*)',
  'Bash(gh pr edit:*)',
  'Bash(gh pr view:*)',
  'Bash(gh pr merge:*)',
  'ToolSearch',
  'mcp__slack__send_message',
  'mcp__claude_ai_Slack__slack_send_message',
]
```

`/security-review`의 프론트매터 기반 `allowed-tools`:

```markdown
---
allowed-tools: Bash(git diff:*), Bash(git status:*), Bash(git log:*),
  Bash(git show:*), Bash(git remote show:*), Read, Glob, Grep, LS, Task
description: Complete a security review of the pending changes on the current branch
---
```

### 4.2 세션 관리 명령어

| 명령어 | 타입 | 별칭 | 설명 | argumentHint | immediate | availability | isHidden | 활성화 조건 | 소스 파일 |
|--------|------|------|------|-------------|-----------|-------------|----------|-------------|-----------|
| `/session` | local-jsx | `remote` | 원격 세션 URL/QR 코드 표시 | - | - | - | `get` (리모트 미활성 시) | `getIsRemoteMode()` | `commands/session/index.ts` |
| `/resume` | local-jsx | `continue` | 이전 대화 이어서 진행 | `[conversation id or search term]` | - | - | - | 항상 | `commands/resume/index.ts` |
| `/clear` | local | `reset`, `new` | 대화 기록 초기화 및 컨텍스트 해제 | - | - | - | - | 항상 | `commands/clear/index.ts` |
| `/compact` | local | - | 대화 요약 후 컨텍스트 축소 | `<optional custom summarization instructions>` | - | - | - | `!DISABLE_COMPACT` | `commands/compact/index.ts` |
| `/export` | local-jsx | - | 대화를 파일/클립보드로 내보내기 | `[filename]` | - | - | - | 항상 | `commands/export/index.ts` |
| `/copy` | local-jsx | - | Claude 마지막 응답을 클립보드에 복사 | - | - | - | - | 항상 | `commands/copy/index.ts` |
| `/rename` | local-jsx | - | 현재 대화 이름 변경 | `[name]` | **true** | - | - | 항상 | `commands/rename/index.ts` |
| `/share` | - | - | 대화 공유 | - | - | - | - | 내부 전용 | - |
| `/summary` | - | - | 대화 요약 | - | - | - | - | 내부 전용 | - |

`/clear`의 `supportsNonInteractive: false` — 비대화형 세션에서는 새 세션을 생성하는 것이 올바른 접근이므로 clear를 지원하지 않는다.

### 4.3 비용/통계 명령어

| 명령어 | 타입 | 별칭 | 설명 | argumentHint | immediate | availability | isHidden | 활성화 조건 | 소스 파일 |
|--------|------|------|------|-------------|-----------|-------------|----------|-------------|-----------|
| `/cost` | local | - | 세션 비용/시간 표시 | - | - | - | `get` (Claude AI 구독자에게 숨김, ant 제외) | 항상 | `commands/cost/index.ts` |
| `/usage` | local-jsx | - | 플랜 사용량 한도 표시 | - | - | `claude-ai` | - | 항상 | `commands/usage/index.ts` |
| `/stats` | local-jsx | - | Claude Code 사용 통계 및 활동 | - | - | - | - | 항상 | `commands/stats/index.ts` |
| `/insights` | prompt | - | 세션 분석 리포트 (113KB 지연 로드) | - | - | - | - | 항상 | `commands/insights.ts` (lazy shim) |
| `/context` | local-jsx | - | 컨텍스트 사용량 컬러 그리드 시각화 | - | - | - | - | `!getIsNonInteractiveSession()` | `commands/context/index.ts` |
| `/context` (비대화형) | local | - | 컨텍스트 사용량 텍스트 출력 | - | - | - | `get` (대화형 시 숨김) | `getIsNonInteractiveSession()` | `commands/context/index.ts` |

`/cost`의 동적 숨김 로직:

```typescript
get isHidden() {
  // Keep visible for Ants even if they're subscribers (they see cost breakdowns)
  if (process.env.USER_TYPE === 'ant') {
    return false
  }
  return isClaudeAISubscriber()
},
```

### 4.4 모델/추론 설정 명령어

| 명령어 | 타입 | 별칭 | 설명 | argumentHint | immediate | availability | isHidden | 활성화 조건 | 소스 파일 |
|--------|------|------|------|-------------|-----------|-------------|----------|-------------|-----------|
| `/model` | local-jsx | - | AI 모델 변경 (동적 현재 모델명 표시) | `[model]` | `get` (동적) | - | - | 항상 | `commands/model/index.ts` |
| `/effort` | local-jsx | - | 모델 사용 노력 수준 설정 | `[low\|medium\|high\|max\|auto]` | `get` (동적) | - | - | 항상 | `commands/effort/index.ts` |
| `/fast` | local-jsx | - | 빠른 모드 토글 (동적 모델명 표시) | `[on\|off]` | `get` (동적) | `claude-ai`, `console` | `get` (비활성 시 숨김) | `isFastModeEnabled()` | `commands/fast/index.ts` |
| `/advisor` | local | - | 어드바이저 모델 설정/해제 | `[<model>\|off]` | - | - | `get` (설정 불가 시 숨김) | `canUserConfigureAdvisor()` | `commands/advisor.ts` |
| `/plan` | local-jsx | - | 플랜 모드 활성화 또는 세션 플랜 보기 | `[open\|<description>]` | - | - | - | 항상 | `commands/plan/index.ts` |

`/model`과 `/effort`의 `immediate` 속성은 `shouldInferenceConfigCommandBeImmediate()` 함수를 통해 동적으로 결정된다:

```typescript
get immediate() {
  return shouldInferenceConfigCommandBeImmediate()
},
```

### 4.5 UI/설정 명령어

| 명령어 | 타입 | 별칭 | 설명 | argumentHint | immediate | availability | isHidden | 활성화 조건 | 소스 파일 |
|--------|------|------|------|-------------|-----------|-------------|----------|-------------|-----------|
| `/config` | local-jsx | `settings` | 설정 패널 열기 | - | - | - | - | 항상 | `commands/config/index.ts` |
| `/theme` | local-jsx | - | 테마 변경 | - | - | - | - | 항상 | `commands/theme/index.ts` |
| `/color` | local-jsx | - | 프롬프트 바 색상 설정 | `<color\|default>` | **true** | - | - | 항상 | `commands/color/index.ts` |
| `/vim` | local | - | Vim/일반 편집 모드 전환 | - | - | - | - | 항상 | `commands/vim/index.ts` |
| `/output-style` | local-jsx | - | 출력 스타일 변경 (deprecated) | - | - | - | **true** (항상 숨김) | 항상 | `commands/output-style/index.ts` |
| `/keybindings` | local | - | 키바인딩 설정 파일 열기/생성 | - | - | - | - | `isKeybindingCustomizationEnabled()` | `commands/keybindings/index.ts` |
| `/terminal-setup` | local-jsx | - | Shift+Enter 키 바인딩 설치 | - | - | - | 네이티브 CSI u 터미널 | 항상 | `commands/terminalSetup/index.ts` |
| `/statusline` | prompt | - | 상태 라인 UI 설정 | - | - | - | - | 항상 | `commands/statusline.tsx` |

`/terminal-setup`은 터미널에 따라 설명이 동적으로 변경된다:

```typescript
description:
  env.terminal === 'Apple_Terminal'
    ? 'Enable Option+Enter key binding for newlines and visual bell'
    : 'Install Shift+Enter key binding for newlines',
isHidden: env.terminal !== null && env.terminal in NATIVE_CSIU_TERMINALS,
```

`NATIVE_CSIU_TERMINALS`: `Ghostty`, `Kitty`, `iTerm2`, `WezTerm` — 이 터미널들은 CSI u / Kitty keyboard protocol을 기본 지원하므로 `/terminal-setup`이 숨겨진다.

`/statusline`은 `prompt` 타입으로, `AgentTool`을 사용하여 서브에이전트로 상태 라인을 설정한다:

```typescript
const statusline = {
  type: 'prompt',
  name: 'statusline',
  progressMessage: 'setting up statusLine',
  allowedTools: [AGENT_TOOL_NAME, 'Read(~/**)', 'Edit(~/.claude/settings.json)'],
  source: 'builtin',
  disableNonInteractive: true,
  // ...
} satisfies Command
```

### 4.6 도구/확장 관리 명령어

| 명령어 | 타입 | 별칭 | 설명 | argumentHint | immediate | availability | isHidden | 활성화 조건 | 소스 파일 |
|--------|------|------|------|-------------|-----------|-------------|----------|-------------|-----------|
| `/mcp` | local-jsx | - | MCP 서버 관리 | `[enable\|disable [server-name]]` | **true** | - | - | 항상 | `commands/mcp/index.ts` |
| `/skills` | local-jsx | - | 사용 가능한 스킬 목록 표시 | - | - | - | - | 항상 | `commands/skills/index.ts` |
| `/plugin` | local-jsx | `plugins`, `marketplace` | 플러그인 관리 | - | **true** | - | - | 항상 | `commands/plugin/index.tsx` |
| `/reload-plugins` | local | - | 플러그인 변경사항 적용 | - | - | - | - | 항상 | `commands/reload-plugins/index.ts` |
| `/agents` | local-jsx | - | 에이전트 설정 관리 | - | - | - | - | 항상 | `commands/agents/index.ts` |
| `/hooks` | local-jsx | - | 도구 이벤트 훅 설정 보기 | - | **true** | - | - | 항상 | `commands/hooks/index.ts` |
| `/permissions` | local-jsx | `allowed-tools` | 도구 허용/거부 규칙 관리 | - | - | - | - | 항상 | `commands/permissions/index.ts` |
| `/tasks` | local-jsx | `bashes` | 백그라운드 작업 목록 및 관리 | - | - | - | - | 항상 | `commands/tasks/index.ts` |
| `/sandbox` | local-jsx | - | 샌드박스 모드 토글 (동적 상태 표시) | `exclude "command pattern"` | **true** | - | `get` (미지원 플랫폼) | 항상 | `commands/sandbox-toggle/index.ts` |

`/sandbox`의 동적 `description` getter는 현재 샌드박스 상태를 실시간으로 반영한다:

```typescript
get description() {
  const currentlyEnabled = SandboxManager.isSandboxingEnabled()
  const autoAllow = SandboxManager.isAutoAllowBashIfSandboxedEnabled()
  const allowUnsandboxed = SandboxManager.areUnsandboxedCommandsAllowed()
  const isLocked = SandboxManager.areSandboxSettingsLockedByPolicy()
  const hasDeps = SandboxManager.checkDependencies().errors.length === 0

  let icon: string
  if (!hasDeps) icon = figures.warning
  else icon = currentlyEnabled ? figures.tick : figures.circle

  let statusText = 'sandbox disabled'
  if (currentlyEnabled) {
    statusText = autoAllow ? 'sandbox enabled (auto-allow)' : 'sandbox enabled'
    statusText += allowUnsandboxed ? ', fallback allowed' : ''
  }
  if (isLocked) statusText += ' (managed)'
  return `${icon} ${statusText} (⏎ to configure)`
},
```

### 4.7 원격/연결 명령어

| 명령어 | 타입 | 별칭 | 설명 | argumentHint | immediate | availability | isHidden | 활성화 조건 | 소스 파일 |
|--------|------|------|------|-------------|-----------|-------------|----------|-------------|-----------|
| `/remote-control` | local-jsx | `rc` | 터미널을 원격 제어 세션에 연결 | `[name]` | **true** | - | `get` (비활성 시 숨김) | `BRIDGE_MODE` 피처 + `isBridgeEnabled()` | `commands/bridge/index.ts` |
| `/desktop` | local-jsx | `app` | Claude Desktop에서 세션 계속 | - | - | `claude-ai` | `get` (미지원 플랫폼) | macOS / Windows(x64) | `commands/desktop/index.ts` |
| `/chrome` | local-jsx | - | Chrome 내 Claude 설정 (Beta) | - | - | `claude-ai` | - | `!getIsNonInteractiveSession()` | `commands/chrome/index.ts` |
| `/mobile` | local-jsx | `ios`, `android` | Claude 모바일 앱 QR 코드 표시 | - | - | - | - | 항상 | `commands/mobile/index.ts` |
| `/web-setup` | local-jsx | - | 웹에서 Claude Code 설정 (GitHub 연동) | - | - | `claude-ai` | `get` (정책 미허용 시) | `CCR_REMOTE_SETUP` 피처 + GrowthBook 게이트 | `commands/remote-setup/index.ts` |
| `/remote-env` | local-jsx | - | 텔레포트 세션 기본 원격 환경 설정 | - | - | - | `get` (비구독자/정책 미허용) | `isClaudeAISubscriber()` + `allow_remote_sessions` | `commands/remote-env/index.ts` |
| `/teleport` | - | - | 텔레포트 기능 | - | - | - | - | 내부 전용 | - |

주목할 점: 소스 코드에서 `/bridge` 명령어의 실제 `name`은 `'remote-control'`이고 별칭이 `'rc'`이다. 기존 문서에서 `/bridge`로 표기되었으나 이는 모듈 변수명이며, 사용자에게 노출되는 이름은 `/remote-control`이다.

`/desktop`의 플랫폼 체크:

```typescript
function isSupportedPlatform(): boolean {
  if (process.platform === 'darwin') return true
  if (process.platform === 'win32' && process.arch === 'x64') return true
  return false
}
```

### 4.8 계정/인증 명령어

| 명령어 | 타입 | 별칭 | 설명 | argumentHint | immediate | availability | isHidden | 활성화 조건 | 소스 파일 |
|--------|------|------|------|-------------|-----------|-------------|----------|-------------|-----------|
| `/login` | local-jsx | - | Anthropic 계정 로그인/전환 (동적 설명) | - | - | - | - | `!isUsing3PServices()` + `!DISABLE_LOGIN_COMMAND` | `commands/login/index.ts` |
| `/logout` | local-jsx | - | Anthropic 계정 로그아웃 | - | - | - | - | `!isUsing3PServices()` + `!DISABLE_LOGOUT_COMMAND` | `commands/logout/index.ts` |
| `/upgrade` | local-jsx | - | Max 플랜으로 업그레이드 | - | - | `claude-ai` | - | `!DISABLE_UPGRADE_COMMAND` + 엔터프라이즈 제외 | `commands/upgrade/index.ts` |
| `/passes` | local-jsx | - | Claude Code 무료 주간 공유/추가 사용량 | - | - | - | `get` (미적격 시 숨김) | 캐시 적격성 확인 | `commands/passes/index.ts` |
| `/privacy-settings` | local-jsx | - | 개인정보 설정 보기/변경 | - | - | - | - | `isConsumerSubscriber()` | `commands/privacy-settings/index.ts` |
| `/extra-usage` | local-jsx / local | - | 추가 사용량 설정 | - | - | - | `get` (비대화형 변형) | `isOverageProvisioningAllowed()` | `commands/extra-usage/index.ts` |
| `/rate-limit-options` | local-jsx | - | 요금 제한 시 옵션 표시 | - | - | - | **true** (내부 전용 UI) | `isClaudeAISubscriber()` | `commands/rate-limit-options/index.ts` |
| `/oauth-refresh` | - | - | OAuth 토큰 갱신 | - | - | - | - | 내부 전용 | - |

`/login`의 동적 설명 — 이미 API 키가 있으면 "Switch Anthropic accounts", 없으면 "Sign in with your Anthropic account":

```typescript
export default () =>
  ({
    type: 'local-jsx',
    name: 'login',
    description: hasAnthropicApiKeyAuth()
      ? 'Switch Anthropic accounts'
      : 'Sign in with your Anthropic account',
    isEnabled: () => !isEnvTruthy(process.env.DISABLE_LOGIN_COMMAND),
    load: () => import('./login.js'),
  }) satisfies Command
```

`/passes`의 동적 설명과 숨김:

```typescript
get description() {
  const reward = getCachedReferrerReward()
  if (reward) {
    return 'Share a free week of Claude Code with friends and earn extra usage'
  }
  return 'Share a free week of Claude Code with friends'
},
get isHidden() {
  const { eligible, hasCache } = checkCachedPassesEligibility()
  return !eligible || !hasCache
},
```

### 4.9 정보/도움 명령어

| 명령어 | 타입 | 별칭 | 설명 | argumentHint | immediate | availability | isHidden | 활성화 조건 | 소스 파일 |
|--------|------|------|------|-------------|-----------|-------------|----------|-------------|-----------|
| `/help` | local-jsx | - | 도움말 및 사용 가능한 명령어 표시 | - | - | - | - | 항상 | `commands/help/index.ts` |
| `/status` | local-jsx | - | 버전, 모델, 계정, API, 도구 상태 표시 | - | **true** | - | - | 항상 | `commands/status/index.ts` |
| `/release-notes` | local | - | 릴리스 노트 보기 | - | - | - | - | 항상 | `commands/release-notes/index.ts` |
| `/doctor` | local-jsx | - | 설치 및 설정 진단/검증 | - | - | - | - | `!DISABLE_DOCTOR_COMMAND` | `commands/doctor/index.ts` |
| `/version` | local | - | 빌드 버전 및 빌드 시간 출력 | - | - | - | - | `USER_TYPE === 'ant'` (내부 전용) | `commands/version.ts` |

### 4.10 컨텍스트/메모리 명령어

| 명령어 | 타입 | 별칭 | 설명 | argumentHint | immediate | availability | isHidden | 활성화 조건 | 소스 파일 |
|--------|------|------|------|-------------|-----------|-------------|----------|-------------|-----------|
| `/memory` | local-jsx | - | Claude 메모리 파일 편집 | - | - | - | - | 항상 | `commands/memory/index.ts` |
| `/add-dir` | local-jsx | - | 새 작업 디렉토리 추가 | `<path>` | - | - | - | 항상 | `commands/add-dir/index.ts` |
| `/files` | local | - | 현재 컨텍스트의 파일 목록 | - | - | - | - | `USER_TYPE === 'ant'` | `commands/files/index.ts` |
| `/ctx_viz` | - | - | 컨텍스트 시각화 | - | - | - | - | 내부 전용 | - |

### 4.11 IDE/환경 명령어

| 명령어 | 타입 | 별칭 | 설명 | argumentHint | immediate | availability | isHidden | 활성화 조건 | 소스 파일 |
|--------|------|------|------|-------------|-----------|-------------|----------|-------------|-----------|
| `/ide` | local-jsx | - | IDE 통합 관리 및 상태 표시 | `[open]` | - | - | - | 항상 | `commands/ide/index.ts` |
| `/install-github-app` | local-jsx | - | Claude GitHub Actions 설정 | - | - | `claude-ai`, `console` | - | `!DISABLE_INSTALL_GITHUB_APP_COMMAND` | `commands/install-github-app/index.ts` |
| `/install-slack-app` | local | - | Claude Slack 앱 설치 | - | - | `claude-ai` | - | 항상 | `commands/install-slack-app/index.ts` |
| `/env` | - | - | 환경 변수 관리 | - | - | - | - | 내부 전용 | - |

### 4.12 기타/특수 명령어

| 명령어 | 타입 | 별칭 | 설명 | argumentHint | immediate | availability | isHidden | 활성화 조건 | 소스 파일 |
|--------|------|------|------|-------------|-----------|-------------|----------|-------------|-----------|
| `/btw` | local-jsx | - | 메인 대화 중단 없이 빠른 사이드 질문 | `<question>` | **true** | - | - | 항상 | `commands/btw/index.ts` |
| `/feedback` | local-jsx | `bug` | 피드백 제출 | `[report]` | - | - | - | Bedrock/Vertex/Foundry/ant 아님, 정책 허용 | `commands/feedback/index.ts` |
| `/stickers` | local | - | Claude Code 스티커 주문 | - | - | - | - | 항상 | `commands/stickers/index.ts` |
| `/exit` | local-jsx | `quit` | REPL 종료 | - | **true** | - | - | 항상 | `commands/exit/index.ts` |
| `/think-back` | local-jsx | - | 2025 Claude Code 회고 | - | - | - | - | `tengu_thinkback` GrowthBook 게이트 | `commands/thinkback/index.ts` |
| `/thinkback-play` | local | - | 회고 애니메이션 재생 | - | - | - | **true** (항상 숨김) | `tengu_thinkback` GrowthBook 게이트 | `commands/thinkback-play/index.ts` |
| `/tag` | local-jsx | - | 세션에 검색 가능한 태그 토글 | `<tag-name>` | - | - | - | `USER_TYPE === 'ant'` | `commands/tag/index.ts` |
| `/good-claude` | - | - | 내부 피드백 | - | - | - | - | 내부 전용 | - |
| `/heapdump` | local | - | JS 힙을 ~/Desktop에 덤프 | - | - | - | **true** (항상 숨김) | 항상 | `commands/heapdump/index.ts` |
| `/voice` | local | - | 음성 모드 토글 | - | - | `claude-ai` | `get` (비활성 시 숨김) | `VOICE_MODE` 피처 + `isVoiceGrowthBookEnabled()` | `commands/voice/index.ts` |

`/feedback`의 비활성화 조건은 복합적이다:

```typescript
isEnabled: () =>
  !(
    isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK) ||
    isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX) ||
    isEnvTruthy(process.env.CLAUDE_CODE_USE_FOUNDRY) ||
    isEnvTruthy(process.env.DISABLE_FEEDBACK_COMMAND) ||
    isEnvTruthy(process.env.DISABLE_BUG_COMMAND) ||
    isEssentialTrafficOnly() ||
    process.env.USER_TYPE === 'ant' ||
    !isPolicyAllowed('allow_product_feedback')
  ),
```

### 4.13 디버깅/내부 명령어

| 명령어 | 타입 | 설명 | 활성화 조건 |
|--------|------|------|-------------|
| `/backfill-sessions` | - | 세션 백필 | 내부 전용 |
| `/break-cache` | - | 캐시 초기화 | 내부 전용 |
| `/mock-limits` | - | 요금 제한 모의 설정 | 내부 전용 |
| `/bridge-kick` | - | 브릿지 킥 | 내부 전용 |
| `/reset-limits` | local-jsx / local | 요금 제한 초기화 | 내부 전용 (대화형/비대화형 분기) |
| `/onboarding` | - | 온보딩 플로우 | 내부 전용 |
| `/ant-trace` | - | 내부 트레이스 | 내부 전용 |
| `/perf-issue` | - | 성능 이슈 리포트 | 내부 전용 |
| `/debug-tool-call` | - | 도구 호출 디버깅 | 내부 전용 |
| `/agents-platform` | - | 에이전트 플랫폼 (ant 전용) | `USER_TYPE === 'ant'` |
| `/autofix-pr` | - | PR 자동 수정 | 내부 전용 |
| `/issue` | - | 이슈 관련 | 내부 전용 |

### 4.14 피처 플래그 조건부 명령어

| 명령어 | 피처 플래그 | 설명 | 데드 코드 제거 |
|--------|------------|------|---------------|
| `/proactive` | `PROACTIVE` / `KAIROS` | 프로액티브 모드 | 빌드 타임 제거 |
| `/brief` | `KAIROS` / `KAIROS_BRIEF` | 브리핑 명령어 | 빌드 타임 제거 |
| `/assistant` | `KAIROS` | 어시스턴트 명령어 | 빌드 타임 제거 |
| `/remote-control` | `BRIDGE_MODE` | 브릿지 원격 제어 | 빌드 타임 제거 |
| `/remote-control-server` | `DAEMON` + `BRIDGE_MODE` | 원격 제어 서버 | 빌드 타임 제거 |
| `/voice` | `VOICE_MODE` | 음성 모드 | 빌드 타임 제거 |
| `/force-snip` | `HISTORY_SNIP` | 히스토리 강제 스닙 | 빌드 타임 제거 |
| `/workflows` | `WORKFLOW_SCRIPTS` | 워크플로우 스크립트 | 빌드 타임 제거 |
| `/web-setup` | `CCR_REMOTE_SETUP` | 원격 설정 | 빌드 타임 제거 |
| `/subscribe-pr` | `KAIROS_GITHUB_WEBHOOKS` | PR 웹훅 구독 | 빌드 타임 제거 |
| `/ultraplan` | `ULTRAPLAN` | 울트라플랜 | 빌드 타임 제거 |
| `/torch` | `TORCH` | 토치 | 빌드 타임 제거 |
| `/peers` | `UDS_INBOX` | 피어 통신 | 빌드 타임 제거 |
| `/fork` | `FORK_SUBAGENT` | 포크 서브에이전트 | 빌드 타임 제거 |
| `/buddy` | `BUDDY` | 버디 기능 | 빌드 타임 제거 |

이 명령어들은 `bun:bundle`의 `feature()` 함수를 사용하여 빌드 타임에 조건부로 포함된다. 피처 플래그가 `false`이면 `require()` 호출 자체가 데드 코드로 제거되어 번들에 포함되지 않는다.

### 4.15 INTERNAL_ONLY_COMMANDS 상세

`USER_TYPE === 'ant'`이고 `IS_DEMO`가 아닌 경우에만 `COMMANDS()` 배열에 추가되는 내부 전용 명령어 배열이다:

```typescript
export const INTERNAL_ONLY_COMMANDS = [
  backfillSessions,
  breakCache,
  bughunter,
  commit,
  commitPushPr,
  ctx_viz,
  goodClaude,
  issue,
  initVerifiers,
  ...(forceSnip ? [forceSnip] : []),
  mockLimits,
  bridgeKick,
  version,
  ...(ultraplan ? [ultraplan] : []),
  ...(subscribePr ? [subscribePr] : []),
  resetLimits,
  resetLimitsNonInteractive,
  onboarding,
  share,
  summary,
  teleport,
  antTrace,
  perfIssue,
  env,
  oauthRefresh,
  debugToolCall,
  agentsPlatform,
  autofixPr,
].filter(Boolean)
```

`.filter(Boolean)`은 피처 플래그에 의해 `null`이 된 조건부 명령어를 제거한다. 이 배열은 `COMMANDS()` 함수 내에서 스프레드 연산자로 마지막에 추가된다:

```typescript
...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
  ? INTERNAL_ONLY_COMMANDS
  : []),
```

### 4.16 immediate 속성 전체 목록

큐를 우회하여 즉시 실행되는 `immediate: true` 명령어 전체 목록:

| 명령어 | immediate 방식 | 설명 |
|--------|---------------|------|
| `/btw` | 정적 `true` | 사이드 질문은 모델 응답 중에도 가능해야 함 |
| `/color` | 정적 `true` | 색상 변경은 즉시 반영 |
| `/exit` | 정적 `true` | 종료는 즉시 실행 |
| `/hooks` | 정적 `true` | 훅 설정 보기는 즉시 실행 |
| `/mcp` | 정적 `true` | MCP 서버 관리는 즉시 실행 |
| `/plugin` | 정적 `true` | 플러그인 관리는 즉시 실행 |
| `/remote-control` | 정적 `true` | 원격 제어 연결은 즉시 실행 |
| `/rename` | 정적 `true` | 대화 이름 변경은 즉시 실행 |
| `/sandbox` | 정적 `true` | 샌드박스 토글은 즉시 실행 |
| `/status` | 정적 `true` | 상태 확인은 즉시 실행 |
| `/model` | `get` (동적) | `shouldInferenceConfigCommandBeImmediate()` |
| `/effort` | `get` (동적) | `shouldInferenceConfigCommandBeImmediate()` |
| `/fast` | `get` (동적) | `shouldInferenceConfigCommandBeImmediate()` |

---

## 5. 명령어 실행 흐름

### 5.1 명령어 검색

사용자가 `/command args` 형태로 입력하면, 시스템은 다음 순서로 명령어를 찾는다:

```typescript
export function findCommand(
  commandName: string,
  commands: Command[],
): Command | undefined {
  return commands.find(
    _ =>
      _.name === commandName ||
      getCommandName(_) === commandName ||
      _.aliases?.includes(commandName),
  )
}
```

매칭 순서:
1. `name` 필드와 정확히 일치
2. `getCommandName()` (userFacingName 또는 name)과 일치
3. `aliases` 배열에 포함

`getCommand()`는 명령어를 찾지 못하면 사용 가능한 모든 명령어 목록과 함께 `ReferenceError`를 던진다:

```typescript
export function getCommand(commandName: string, commands: Command[]): Command {
  const command = findCommand(commandName, commands)
  if (!command) {
    throw ReferenceError(
      `Command ${commandName} not found. Available commands: ${commands
        .map(_ => {
          const name = getCommandName(_)
          return _.aliases ? `${name} (aliases: ${_.aliases.join(', ')})` : name
        })
        .sort((a, b) => a.localeCompare(b))
        .join(', ')}`,
    )
  }
  return command
}
```

### 5.2 타입별 실행

명령어를 찾은 후, 타입에 따라 실행 경로가 달라진다:

**prompt 타입:**
1. `getPromptForCommand(args, context)` 호출로 `ContentBlockParam[]` 획득
2. `progressMessage`를 사용자에게 표시 ("creating commit", "reviewing pull request" 등)
3. 결과 콘텐츠를 모델에게 전송
4. `allowedTools`가 설정되어 있으면 해당 도구만 모델이 사용 가능

**local 타입:**
1. `load()` 호출로 모듈 지연 로드
2. `module.call(args, context)` 실행
3. `LocalCommandResult` 반환값에 따라 처리:
   - `{ type: 'text', value }`: 텍스트 표시
   - `{ type: 'compact', compactionResult }`: 컴팩션 처리
   - `{ type: 'skip' }`: 아무 동작 없음

**local-jsx 타입:**
1. `load()` 호출로 모듈 지연 로드
2. `module.call(onDone, context, args)` 실행
3. React 노드를 터미널에 렌더링 (Ink 프레임워크)
4. 사용자 상호작용 후 `onDone()` 콜백 호출

### 5.3 포크(Fork) 모드 실행

`context: 'fork'`로 설정된 prompt 타입 명령어는 서브에이전트로 실행된다:

```typescript
// PromptCommand의 fork 관련 필드
context?: 'inline' | 'fork'
agent?: string  // 포크 시 사용할 에이전트 타입
```

- `'inline'` (기본값): 프롬프트가 현재 대화 컨텍스트에 직접 확장
- `'fork'`: 별도의 서브에이전트가 생성되어 독립적인 컨텍스트와 토큰 예산으로 실행

### 5.4 지연 로드 (Lazy Loading) 패턴

모든 `local`과 `local-jsx` 명령어는 `load()` 메서드를 통해 지연 로드된다:

```typescript
load: () => import('./compact.js')
load: () => import('./config.js')
load: () => import('./doctor.js')
```

이 패턴은 CLI 시작 시간을 최적화한다. 명령어의 메타데이터(이름, 설명, 타입)만 즉시 로드하고, 실제 구현 코드는 사용자가 명령어를 호출할 때 비로소 로드한다.

특히 `/insights` 명령어는 113KB(3200줄)의 무거운 모듈이므로, 별도의 지연 심(lazy shim)을 사용한다:

```typescript
const usageReport: Command = {
  type: 'prompt',
  name: 'insights',
  description: 'Generate a report analyzing your Claude Code sessions',
  contentLength: 0,
  progressMessage: 'analyzing your sessions',
  source: 'builtin',
  async getPromptForCommand(args, context) {
    const real = (await import('./commands/insights.js')).default
    if (real.type !== 'prompt') throw new Error('unreachable')
    return real.getPromptForCommand(args, context)
  },
}
```

---

## 6. 공통 패턴 분석

### 6.1 index.ts 구조 패턴

명령어의 `index.ts` 파일은 5가지 패턴으로 분류된다:

**패턴 1: 최소 메타데이터 (`satisfies Command`)**

가장 일반적인 패턴. 메타데이터만 정의하고 구현은 별도 파일에서 지연 로드.

```typescript
const compact = {
  type: 'local',
  name: 'compact',
  description: 'Clear conversation history but keep a summary in context.',
  supportsNonInteractive: true,
  load: () => import('./compact.js'),
} satisfies Command
export default compact
```

사용 예: `/compact`, `/vim`, `/help`, `/theme`, `/skills`, `/hooks`

**패턴 2: 동적 getter 활용**

런타임 상태를 반영하기 위해 getter를 사용.

```typescript
export default {
  type: 'local-jsx',
  name: 'model',
  get description() {
    return `Set the AI model (currently ${renderModelName(getMainLoopModel())})`
  },
  get immediate() {
    return shouldInferenceConfigCommandBeImmediate()
  },
  load: () => import('./model.js'),
} satisfies Command
```

사용 예: `/model`, `/effort`, `/fast`, `/cost`, `/sandbox`

**패턴 3: 조건부 활성화**

환경 변수, 피처 플래그, 인증 상태에 따라 활성화.

```typescript
const feedback = {
  type: 'local-jsx',
  name: 'feedback',
  aliases: ['bug'],
  description: 'Submit feedback about Claude Code',
  isEnabled: () => !(
    isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK) ||
    isEnvTruthy(process.env.DISABLE_FEEDBACK_COMMAND) ||
    isEssentialTrafficOnly()
  ),
  load: () => import('./feedback.js'),
} satisfies Command
```

사용 예: `/feedback`, `/doctor`, `/compact`, `/session`, `/fast`, `/chrome`, `/desktop`

**패턴 4: 프롬프트 명령어 (직접 정의)**

`.ts` 파일에서 직접 Command 객체를 정의하는 prompt 타입.

```typescript
const review: Command = {
  type: 'prompt',
  name: 'review',
  description: 'Review a pull request',
  progressMessage: 'reviewing pull request',
  contentLength: 0,
  source: 'builtin',
  async getPromptForCommand(args) {
    return [{ type: 'text', text: LOCAL_REVIEW_PROMPT(args) }]
  },
}
```

사용 예: `/commit`, `/review`, `/security-review`, `/init`

**패턴 5: 대화형/비대화형 분기**

동일 명령어가 환경에 따라 다른 타입으로 동작.

```typescript
export const context: Command = {
  name: 'context',
  description: 'Visualize current context usage as a colored grid',
  isEnabled: () => !getIsNonInteractiveSession(),
  type: 'local-jsx',
  load: () => import('./context.js'),
}

export const contextNonInteractive: Command = {
  type: 'local',
  name: 'context',
  supportsNonInteractive: true,
  description: 'Show current context usage',
  isEnabled() {
    return getIsNonInteractiveSession()
  },
  load: () => import('./context-noninteractive.js'),
}
```

사용 예: `/context`, `/extra-usage`, `/reset-limits`

### 6.2 REMOTE_SAFE 필터링

원격 모드(`--remote`)에서 안전하게 사용할 수 있는 명령어 집합:

```typescript
export const REMOTE_SAFE_COMMANDS: Set<Command> = new Set([
  session,     // 원격 세션 URL/QR
  exit,        // 종료
  clear,       // 화면 클리어
  help,        // 도움말
  theme,       // 테마
  color,       // 색상
  vim,         // Vim 모드
  cost,        // 비용
  usage,       // 사용량
  copy,        // 복사
  btw,         // 빠른 질문
  feedback,    // 피드백
  plan,        // 플랜
  keybindings, // 키바인딩
  statusline,  // 상태 라인
  stickers,    // 스티커
  mobile,      // 모바일
])
```

이 명령어들은 로컬 TUI 상태에만 영향을 미치며, 로컬 파일시스템, Git, 셸, IDE, MCP 등 로컬 실행 컨텍스트에 의존하지 않는다.

### 6.3 BRIDGE_SAFE 필터링

Remote Control 브릿지를 통해 수신된 입력에서 안전하게 실행할 수 있는 `local` 타입 명령어:

```typescript
export const BRIDGE_SAFE_COMMANDS: Set<Command> = new Set([
  compact,       // 컨텍스트 축소
  clear,         // 대화 초기화
  cost,          // 비용 표시
  summary,       // 대화 요약
  releaseNotes,  // 변경 로그
  files,         // 추적 파일 목록
])
```

브릿지 안전성 판단 로직:

```typescript
export function isBridgeSafeCommand(cmd: Command): boolean {
  if (cmd.type === 'local-jsx') return false  // JSX는 항상 차단
  if (cmd.type === 'prompt') return true       // prompt는 항상 허용
  return BRIDGE_SAFE_COMMANDS.has(cmd)         // local은 화이트리스트
}
```

`local-jsx` 명령어는 Ink UI를 렌더링하므로 브릿지에서 차단된다. `prompt` 명령어는 텍스트로 확장되므로 안전하다. `local` 명령어는 명시적 허용 목록이 필요하다.

### 6.4 플러그인 이전(Moved to Plugin) 패턴

일부 명령어는 플러그인으로 이전되었지만, 하위 호환성을 위해 래퍼가 남아있다:

```typescript
export function createMovedToPluginCommand({
  name, description, progressMessage,
  pluginName, pluginCommand,
  getPromptWhileMarketplaceIsPrivate,
}: Options): Command {
  return {
    type: 'prompt',
    name,
    description,
    progressMessage,
    contentLength: 0,
    source: 'builtin',
    async getPromptForCommand(args, context) {
      if (process.env.USER_TYPE === 'ant') {
        // 내부 사용자에게 플러그인 설치 안내
      }
      // 외부 사용자에게는 폴백 프롬프트 사용
      return getPromptWhileMarketplaceIsPrivate(args, context)
    },
  }
}
```

`/pr-comments`가 이 패턴을 사용한다.

---

## 7. 스킬 및 플러그인 명령어

### 7.1 스킬 디렉토리 로드

`src/skills/loadSkillsDir.ts`에서 스킬을 로드한다. 스킬은 마크다운 파일 기반의 prompt 타입 명령어이다.

스킬 출처 (`LoadedFrom` 타입):
```typescript
export type LoadedFrom =
  | 'commands_DEPRECATED'  // 구형 /commands/ 디렉토리
  | 'skills'               // /skills/ 디렉토리
  | 'plugin'               // 플러그인
  | 'managed'              // 관리형 설정
  | 'bundled'              // 번들 스킬
  | 'mcp'                  // MCP 서버
```

#### 7.1.1 스킬 디렉토리 경로 매핑

`getSkillsPath()` 함수는 설정 소스에 따라 스킬/커맨드 디렉토리 경로를 결정한다:

```typescript
export function getSkillsPath(
  source: SettingSource | 'plugin',
  dir: 'skills' | 'commands',
): string {
  switch (source) {
    case 'policySettings':
      return join(getManagedFilePath(), '.claude', dir)  // 관리형 정책 경로
    case 'userSettings':
      return join(getClaudeConfigHomeDir(), dir)         // ~/.claude/skills/ 또는 ~/.claude/commands/
    case 'projectSettings':
      return `.claude/${dir}`                            // .claude/skills/ 또는 .claude/commands/ (프로젝트 루트 상대)
    case 'plugin':
      return 'plugin'                                    // 플러그인 전용 경로
    default:
      return ''
  }
}
```

스킬 디렉토리 경로 요약:

| 설정 소스 | skills 경로 | commands 경로 (레거시) |
|-----------|------------|----------------------|
| `userSettings` | `~/.claude/skills/` | `~/.claude/commands/` |
| `projectSettings` | `.claude/skills/` | `.claude/commands/` |
| `policySettings` | `{managed}/.claude/skills/` | `{managed}/.claude/commands/` |
| `plugin` | 플러그인 내부 경로 | - |

`commands/` 디렉토리는 `commands_DEPRECATED` 로드 타입으로 표시되며, `skills/` 디렉토리가 권장된다.

#### 7.1.2 스킬 토큰 추정

스킬의 프론트매터만으로 토큰 수를 추정하여 스킬 인덱스 성능을 최적화한다:

```typescript
export function estimateSkillFrontmatterTokens(skill: Command): number {
  const frontmatterText = [skill.name, skill.description, skill.whenToUse]
    .filter(Boolean)
    .join(' ')
  return roughTokenCountEstimation(frontmatterText)
}
```

#### 7.1.3 파일 중복 제거

심볼릭 링크나 겹치는 부모 디렉토리를 통해 동일한 파일이 여러 경로로 접근될 수 있다. `getFileIdentity()`는 `realpath`를 사용하여 정규 경로를 해석하고 중복 스킬 로드를 방지한다:

```typescript
async function getFileIdentity(filePath: string): Promise<string | null> {
  try {
    return await realpath(filePath)
  } catch {
    return null
  }
}
```

`getSkills()` 함수는 4가지 소스를 병렬로 로드한다:

```typescript
async function getSkills(cwd: string) {
  const [skillDirCommands, pluginSkills] = await Promise.all([
    getSkillDirCommands(cwd),   // 스킬 디렉토리
    getPluginSkills(),          // 플러그인 스킬
  ])
  const bundledSkills = getBundledSkills()           // 번들 스킬
  const builtinPluginSkills = getBuiltinPluginSkillCommands() // 내장 플러그인
  return { skillDirCommands, pluginSkills, bundledSkills, builtinPluginSkills }
}
```

각 소스에서 에러가 발생해도 빈 배열을 반환하며 다른 소스의 로드를 차단하지 않는다.

### 7.2 스킬 도구 명령어 필터링

모델이 호출할 수 있는 스킬은 `getSkillToolCommands()`로 필터링된다:

```typescript
export const getSkillToolCommands = memoize(
  async (cwd: string): Promise<Command[]> => {
    const allCommands = await getCommands(cwd)
    return allCommands.filter(
      cmd =>
        cmd.type === 'prompt' &&
        !cmd.disableModelInvocation &&
        cmd.source !== 'builtin' &&
        (cmd.loadedFrom === 'bundled' ||
          cmd.loadedFrom === 'skills' ||
          cmd.loadedFrom === 'commands_DEPRECATED' ||
          cmd.hasUserSpecifiedDescription ||
          cmd.whenToUse),
    )
  },
)
```

조건:
1. `prompt` 타입이어야 함
2. `disableModelInvocation`이 `false`여야 함
3. `source`가 `'builtin'`이 아니어야 함
4. `bundled`, `skills`, `commands_DEPRECATED`에서 로드되었거나 사용자 지정 설명/whenToUse가 있어야 함

### 7.3 슬래시 명령어 도구 스킬

사용자가 `/skill-name`으로 직접 호출하는 스킬은 별도로 필터링된다:

```typescript
export const getSlashCommandToolSkills = memoize(
  async (cwd: string): Promise<Command[]> => {
    const allCommands = await getCommands(cwd)
    return allCommands.filter(
      cmd =>
        cmd.type === 'prompt' &&
        cmd.source !== 'builtin' &&
        (cmd.hasUserSpecifiedDescription || cmd.whenToUse) &&
        (cmd.loadedFrom === 'skills' ||
          cmd.loadedFrom === 'plugin' ||
          cmd.loadedFrom === 'bundled' ||
          cmd.disableModelInvocation),
    )
  },
)
```

### 7.4 MCP 스킬 필터링

MCP(Model Context Protocol) 서버에서 제공하는 스킬은 별도로 관리된다:

```typescript
export function getMcpSkillCommands(
  mcpCommands: readonly Command[],
): readonly Command[] {
  if (feature('MCP_SKILLS')) {
    return mcpCommands.filter(
      cmd =>
        cmd.type === 'prompt' &&
        cmd.loadedFrom === 'mcp' &&
        !cmd.disableModelInvocation,
    )
  }
  return []
}
```

MCP 스킬은 `getCommands()` 외부에서 `AppState.mcp.commands`를 통해 관리되며, 스킬 인덱스가 필요한 호출자에게 별도로 전달된다.

### 7.5 동적 스킬

파일 작업 중 발견된 동적 스킬은 `getDynamicSkills()`로 가져온다. 이 스킬들은 기본 명령어 목록에 중복이 없는 경우에만 추가되며, 플러그인 스킬 뒤이자 내장 명령어 앞에 삽입된다:

```typescript
const builtInNames = new Set(COMMANDS().map(c => c.name))
const insertIndex = baseCommands.findIndex(c => builtInNames.has(c.name))

return [
  ...baseCommands.slice(0, insertIndex),
  ...uniqueDynamicSkills,
  ...baseCommands.slice(insertIndex),
]
```

### 7.6 플러그인 네임스페이스

플러그인 명령어는 `formatDescriptionWithSource()`에서 출처를 표시한다:

```typescript
export function formatDescriptionWithSource(cmd: Command): string {
  if (cmd.source === 'plugin') {
    const pluginName = cmd.pluginInfo?.pluginManifest.name
    if (pluginName) {
      return `(${pluginName}) ${cmd.description}`
    }
    return `${cmd.description} (plugin)`
  }
  if (cmd.kind === 'workflow') {
    return `${cmd.description} (workflow)`
  }
  if (cmd.source === 'bundled') {
    return `${cmd.description} (bundled)`
  }
  // ...
}
```

출처별 표시 형식 요약:

| `source` | `kind` | 표시 형식 예시 |
|----------|--------|--------------|
| `'plugin'` (이름 있음) | - | `(my-plugin) Do something` |
| `'plugin'` (이름 없음) | - | `Do something (plugin)` |
| - | `'workflow'` | `Do something (workflow)` |
| `'builtin'` | - | `Do something` (접미사 없음) |
| `'mcp'` | - | `Do something` (접미사 없음) |
| `'bundled'` | - | `Do something (bundled)` |
| 기타 (`SettingSource`) | - | `Do something (User)` 등 (`getSettingSourceName()` 사용) |

플러그인 명령어에는 `pluginInfo` 속성이 포함되어 있으며, 이를 통해 플러그인 매니페스트 정보와 저장소 경로를 참조할 수 있다:

```typescript
pluginInfo?: {
  pluginManifest: PluginManifest
  repository: string
}
```

### 7.7 getSkillToolCommands vs getSlashCommandToolSkills 비교

두 함수 모두 스킬 필터링을 수행하지만 용도가 다르다:

| 함수 | 용도 | `disableModelInvocation` 조건 | `source` 조건 | `loadedFrom` 조건 |
|------|------|------------------------------|--------------|-------------------|
| `getSkillToolCommands` | 모델이 `SkillTool`을 통해 호출 | `false`여야 함 | `!= 'builtin'` | `bundled`, `skills`, `commands_DEPRECATED` 또는 설명/whenToUse 있음 |
| `getSlashCommandToolSkills` | `/skill-name`으로 사용자가 직접 호출 | 조건 아님 (포함 기준) | `!= 'builtin'` | `skills`, `plugin`, `bundled` 또는 `disableModelInvocation === true` |

핵심 차이: `getSlashCommandToolSkills`는 `disableModelInvocation`이 `true`인 스킬도 포함한다. 이는 모델이 호출할 수 없지만 사용자가 수동으로 `/skill-name`으로 실행할 수 있는 스킬을 지원하기 위함이다.

---

## 8. 캐시 관리

### 8.1 메모이제이션 전략 개요

명령어 시스템은 3계층의 메모이제이션 캐시를 사용한다. 모두 lodash의 `memoize`를 기반으로 하며, 각 계층은 서로 다른 인자(key)로 캐싱된다.

```
┌─────────────────────────────────────────┐
│  Layer 3: skillSearch/localSearch.ts    │  ← getSkillIndex (스킬 검색 인덱스)
│                                         │     clearSkillIndexCache() 로 초기화
├─────────────────────────────────────────┤
│  Layer 2: commands.ts                   │  ← getSkillToolCommands(cwd)
│                                         │     getSlashCommandToolSkills(cwd)
│                                         │     .cache?.clear?.() 로 초기화
├─────────────────────────────────────────┤
│  Layer 1: commands.ts                   │  ← loadAllCommands(cwd)
│                                         │     COMMANDS() (인자 없음)
│                                         │     builtInCommandNames() (인자 없음)
├─────────────────────────────────────────┤
│  Layer 0: 플러그인/스킬 소스 캐시       │  ← getPluginCommands(), getPluginSkills()
│                                         │     getSkillDirCommands(cwd)
│                                         │     clearPluginCommandCache() 등으로 초기화
└─────────────────────────────────────────┘
```

**중요**: lodash `memoize`는 캐시 키가 동일하면 내부 함수를 호출하지 않고 캐시된 결과를 반환한다. 따라서 Layer 1의 캐시를 클리어해도 Layer 3이 여전히 캐시된 결과를 보유하면, Layer 3에서 Layer 1을 재호출하지 않는다. 이것이 모든 계층을 명시적으로 클리어해야 하는 이유이다.

### 8.2 clearCommandMemoizationCaches — 메모이제이션만 초기화

동적 스킬이 추가될 때 호출된다. 소스 캐시는 유지하고 메모이제이션 레이어만 무효화한다:

```typescript
export function clearCommandMemoizationCaches(): void {
  loadAllCommands.cache?.clear?.()        // Layer 1
  getSkillToolCommands.cache?.clear?.()   // Layer 2
  getSlashCommandToolSkills.cache?.clear?.() // Layer 2
  clearSkillIndexCache?.()                // Layer 3
}
```

`clearSkillIndexCache`는 `EXPERIMENTAL_SKILL_SEARCH` 피처 플래그가 활성일 때만 존재한다. 피처가 비활성이면 `null`이므로 optional chaining(`?.`)으로 안전하게 호출한다.

### 8.3 clearCommandsCache — 전체 초기화

플러그인 변경, 스킬 파일 수정 등 외부 소스가 변경될 때 호출된다. 모든 계층을 완전히 초기화한다:

```typescript
export function clearCommandsCache(): void {
  clearCommandMemoizationCaches()  // Layer 1-3
  clearPluginCommandCache()        // Layer 0: 플러그인 명령어
  clearPluginSkillsCache()         // Layer 0: 플러그인 스킬
  clearSkillCaches()               // Layer 0: 스킬 디렉토리
}
```

### 8.4 내장 명령어 이름 캐시

```typescript
export const builtInCommandNames = memoize(
  (): Set<string> =>
    new Set(COMMANDS().flatMap(_ => [_.name, ...(_.aliases ?? [])])),
)
```

이 캐시는 내장 명령어의 이름과 별칭을 `Set`으로 보유한다. 용도:
1. 플러그인/스킬 명령어가 내장 명령어와 이름 충돌이 있는지 빠르게 감지
2. 동적 스킬 삽입 위치 결정 (`getCommands()`에서 내장 명령어 앞에 삽입)

### 8.5 meetsAvailabilityRequirement의 비캐싱

`meetsAvailabilityRequirement()`는 의도적으로 메모이즈하지 않는다. 소스 코드 주석에 명시:

> "Not memoized -- auth state can change mid-session (e.g. after /login), so this must be re-evaluated on every getCommands() call."

`/login` 또는 `/logout` 실행 후 인증 상태가 변경될 수 있으므로, `getCommands()`가 호출될 때마다 `meetsAvailabilityRequirement()`와 `isCommandEnabled()`를 새로 평가한다. `loadAllCommands()`는 메모이즈하되, 필터링 단계는 항상 fresh하게 실행하는 분리 설계이다:

```typescript
export async function getCommands(cwd: string): Promise<Command[]> {
  const allCommands = await loadAllCommands(cwd)  // 캐시됨 (비싼 디스크 I/O)
  // ...
  const baseCommands = allCommands.filter(       // 매번 새로 평가
    _ => meetsAvailabilityRequirement(_) && isCommandEnabled(_),
  )
  // ...
}
```

---

## 9. 명령어 필터링 상세

### 9.1 REMOTE_SAFE_COMMANDS 화이트리스트

원격 모드(`--remote`)에서 사용 가능한 명령어를 제한한다. CCR(Claude Code Remote) 초기화 전에 로컬 전용 명령어가 잠시 노출되는 것을 방지하기 위해, 명시적 화이트리스트로 사전 필터링한다.

```typescript
export const REMOTE_SAFE_COMMANDS: Set<Command> = new Set([
  session,     // 원격 세션 URL/QR — 원격 모드의 핵심
  exit,        // 종료 — 로컬 TUI 상태만 변경
  clear,       // 화면 클리어 — 로컬 TUI 상태만 변경
  help,        // 도움말 — 읽기 전용
  theme,       // 테마 — 로컬 TUI 상태만 변경
  color,       // 색상 — 로컬 TUI 상태만 변경
  vim,         // Vim 모드 — 로컬 TUI 상태만 변경
  cost,        // 비용 — 로컬 비용 추적
  usage,       // 사용량 — 읽기 전용
  copy,        // 복사 — 클립보드 조작
  btw,         // 빠른 질문 — 모델 요청
  feedback,    // 피드백 — 외부 API 호출
  plan,        // 플랜 — 로컬 TUI 상태
  keybindings, // 키바인딩 — 로컬 설정
  statusline,  // 상태 라인 — 로컬 TUI
  stickers,    // 스티커 — 외부 URL 열기
  mobile,      // 모바일 — QR 코드 표시
])
```

사용 위치:
1. `main.tsx` — REPL 렌더링 전 사전 필터링 (CCR 초기화 경쟁 조건 방지)
2. REPL의 `handleRemoteInit` — CCR 필터 적용 후 로컬 전용 명령어 보존

```typescript
export function filterCommandsForRemoteMode(commands: Command[]): Command[] {
  return commands.filter(cmd => REMOTE_SAFE_COMMANDS.has(cmd))
}
```

### 9.2 BRIDGE_SAFE_COMMANDS 화이트리스트

Remote Control 브릿지(모바일/웹 클라이언트)를 통해 수신된 입력에서 실행 가능한 `local` 타입 명령어를 제한한다.

```typescript
export const BRIDGE_SAFE_COMMANDS: Set<Command> = new Set([
  compact,       // 컨텍스트 축소 — 텍스트 결과 반환
  clear,         // 대화 초기화 — 텍스트 결과 반환
  cost,          // 비용 표시 — 텍스트 결과 반환
  summary,       // 대화 요약 — 텍스트 결과 반환
  releaseNotes,  // 변경 로그 — 텍스트 결과 반환
  files,         // 추적 파일 목록 — 텍스트 결과 반환
])
```

브릿지 안전성 판단 매트릭스:

| 명령어 타입 | 브릿지 안전 여부 | 이유 |
|------------|----------------|------|
| `local-jsx` | **항상 차단** | Ink UI를 렌더링하므로 모바일/웹에서 표시 불가 |
| `prompt` | **항상 허용** | 텍스트로 확장되어 모델에 전송되므로 안전 |
| `local` | **화이트리스트** | `BRIDGE_SAFE_COMMANDS`에 있어야 허용 |

```typescript
export function isBridgeSafeCommand(cmd: Command): boolean {
  if (cmd.type === 'local-jsx') return false  // JSX는 항상 차단
  if (cmd.type === 'prompt') return true       // prompt는 항상 허용
  return BRIDGE_SAFE_COMMANDS.has(cmd)         // local은 화이트리스트
}
```

이 설계는 PR #19134에서 도입되었다. iOS에서 `/model`을 전송하면 로컬 Ink 피커가 팝업되는 문제를 해결하기 위해 모든 슬래시 명령어를 브릿지에서 차단한 후, 명시적 허용 목록으로 완화한 것이다.

---

## 10. 설계 원칙 요약

1. **지연 로드**: 모든 명령어 구현은 `load()` 또는 동적 `import()`를 통해 실제 사용 시점에 로드. 시작 시간 최적화.

2. **조건부 포함**: 피처 플래그, 환경 변수, 인증 상태에 따라 명령어를 동적으로 포함/제외. 빌드 타임 데드 코드 제거와 런타임 필터링의 이중 전략.

3. **타입 안전성**: `satisfies Command` 패턴을 사용하여 TypeScript의 구조적 타입 검사를 활용하면서도 리터럴 타입 추론을 유지.

4. **방어적 오류 처리**: 스킬/플러그인 로드 실패 시 빈 배열 반환. 한 소스의 실패가 전체 시스템을 중단시키지 않음.

5. **보안 계층**: `REMOTE_SAFE_COMMANDS`와 `BRIDGE_SAFE_COMMANDS`로 원격 입력의 명령어 실행을 명시적 화이트리스트로 제어.

6. **확장성**: 스킬 디렉토리, 플러그인, MCP, 워크플로우 등 다양한 소스에서 명령어를 동적으로 로드할 수 있는 아키텍처.

7. **캐시 분리**: 비싼 디스크 I/O (loadAllCommands)는 메모이즈하되, 인증/활성화 필터링은 매번 fresh하게 평가하여 `/login` 등으로 인한 상태 변경을 즉시 반영.

---

*이 문서는 `src/commands.ts`, `src/types/command.ts`, `src/skills/loadSkillsDir.ts`, 그리고 `src/commands/` 디렉토리의 66개 이상 개별 명령어 소스 파일을 기반으로 작성되었다.*
