---
layout: default
title: "도구(Tools) 시스템 심층 분석"
description: "Claude Code CLI의 33개 도구 구현체, 권한 모델, 실행 파이프라인 상세 분석"
---

# 도구(Tools) 시스템 심층 분석

Claude Code CLI는 파일 시스템 조작, 코드 검색, 명령어 실행, 에이전트 조정, MCP 통합 등을 포괄하는 33개 이상의 도구 구현체를 갖추고 있다. 이 문서는 `src/Tool.ts`에 정의된 핵심 인터페이스부터 각 도구의 구현 세부사항, 실행 파이프라인, 권한 시스템까지 소스 코드를 기반으로 상세히 분석한다.

---

## 1. Tool 기반 인터페이스

### 1.1 핵심 타입 정의 (`src/Tool.ts`)

모든 도구의 기반이 되는 `Tool` 제네릭 타입은 세 가지 타입 파라미터를 갖는다:

```typescript
// src/Tool.ts:362-366
export type Tool<
  Input extends AnyObject = AnyObject,
  Output = unknown,
  P extends ToolProgressData = ToolProgressData,
> = {
  // ...
}
```

- `Input`: Zod 스키마로 정의된 입력 타입
- `Output`: 도구 실행 결과 타입
- `P`: 진행 상황 데이터 타입 (스트리밍 UI 업데이트에 사용)

### 1.2 Tool 인터페이스의 주요 속성

`Tool` 타입은 40개 이상의 속성과 메서드를 정의한다. 핵심 속성을 범주별로 분류하면 다음과 같다.

#### 식별 및 메타데이터

| 속성 | 설명 |
|------|------|
| `name` | 도구의 고유 식별자 (예: `"Bash"`, `"Read"`) |
| `aliases` | 이전 이름과의 호환을 위한 별칭 배열 |
| `searchHint` | ToolSearch 키워드 매칭에 사용되는 3-10 단어 역할 설명 |
| `shouldDefer` | `true`이면 지연 로딩 대상으로 ToolSearch를 통해서만 접근 |
| `alwaysLoad` | `true`이면 ToolSearch와 무관하게 항상 로드 |
| `isMcp` | MCP 프록시 도구 여부 |
| `maxResultSizeChars` | 결과 크기 제한. `Infinity`면 디스크 지속(persist) 비활성화 |

#### 스키마 정의

```typescript
// src/Tool.ts:398-401
readonly inputSchema: Input
readonly inputJSONSchema?: ToolInputJSONSchema  // MCP 도구용 JSON Schema
outputSchema?: z.ZodType<unknown>
```

`inputSchema`는 Zod v4 스키마로 정의되며, MCP 도구는 `inputJSONSchema`를 통해 JSON Schema를 직접 지정할 수 있다.

#### 실행 메서드

```typescript
// src/Tool.ts:379-385
call(
  args: z.infer<Input>,
  context: ToolUseContext,
  canUseTool: CanUseToolFn,
  parentMessage: AssistantMessage,
  onProgress?: ToolCallProgress<P>,
): Promise<ToolResult<Output>>
```

`call` 메서드는 도구의 핵심 실행 로직이다. `ToolUseContext`를 통해 메시지 히스토리, 앱 상태, 파일 캐시, 에이전트 설정 등에 접근한다.

#### 동시성 및 안전성 플래그

```typescript
// src/Tool.ts:402-406
isConcurrencySafe(input: z.infer<Input>): boolean
isReadOnly(input: z.infer<Input>): boolean
isDestructive?(input: z.infer<Input>): boolean
interruptBehavior?(): 'cancel' | 'block'
```

- `isConcurrencySafe`: `true`면 다른 도구와 병렬 실행 가능 (읽기 전용 도구에 해당)
- `isReadOnly`: 파일 시스템에 쓰기를 하지 않는 도구
- `isDestructive`: 삭제, 덮어쓰기 등 되돌릴 수 없는 작업
- `interruptBehavior`: 사용자 중단 시 `'cancel'`(중단) 또는 `'block'`(완료 대기)

#### 권한 검사

```typescript
// src/Tool.ts:489-503
validateInput?(input, context): Promise<ValidationResult>
checkPermissions(input, context): Promise<PermissionResult>
preparePermissionMatcher?(input): Promise<(pattern: string) => boolean>
```

3단계 검증 파이프라인:
1. `validateInput`: 입력값의 유효성 검사 (파일 존재 여부, 크기 제한 등)
2. `checkPermissions`: 도구별 권한 검사 로직
3. `preparePermissionMatcher`: 훅(hook) `if` 조건의 와일드카드 패턴 매칭 클로저 생성

#### 렌더링 메서드

도구는 UI의 다양한 상태를 렌더링하기 위해 여러 메서드를 제공한다:

| 메서드 | 설명 |
|--------|------|
| `renderToolUseMessage` | 도구 호출 시 표시 (입력 표시) |
| `renderToolResultMessage` | 실행 완료 후 결과 표시 |
| `renderToolUseProgressMessage` | 실행 중 진행 상황 표시 |
| `renderToolUseRejectedMessage` | 권한 거부 시 표시 |
| `renderToolUseErrorMessage` | 오류 발생 시 표시 |
| `renderGroupedToolUse` | 병렬 실행된 도구들을 그룹으로 표시 |
| `renderToolUseTag` | 추가 메타데이터 태그 (타임아웃, 모델 등) |

### 1.3 buildTool() 패턴

모든 도구는 `buildTool()` 팩토리 함수를 통해 생성된다. 이 함수는 안전한 기본값을 제공하여 반복적인 보일러플레이트를 제거한다:

```typescript
// src/Tool.ts:757-769
const TOOL_DEFAULTS = {
  isEnabled: () => true,
  isConcurrencySafe: (_input?: unknown) => false,
  isReadOnly: (_input?: unknown) => false,
  isDestructive: (_input?: unknown) => false,
  checkPermissions: (input, _ctx?) =>
    Promise.resolve({ behavior: 'allow', updatedInput: input }),
  toAutoClassifierInput: (_input?: unknown) => '',
  userFacingName: (_input?: unknown) => '',
}
```

핵심 설계 원칙은 **실패 시 닫힘(fail-closed)** 이다:
- `isConcurrencySafe` 기본값: `false` (안전하지 않다고 가정)
- `isReadOnly` 기본값: `false` (쓰기를 한다고 가정)
- `isDestructive` 기본값: `false`

```typescript
// src/Tool.ts:783-792
export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
  return {
    ...TOOL_DEFAULTS,
    userFacingName: () => def.name,
    ...def,
  } as BuiltTool<D>
}
```

`BuiltTool<D>` 타입은 런타임의 `{ ...TOOL_DEFAULTS, ...def }` 스프레드를 타입 수준에서 미러링한다. 60개 이상의 도구가 이 패턴을 통해 타입 안전하게 생성된다.

### 1.4 ToolUseContext

`ToolUseContext` (src/Tool.ts:158-300)는 도구 실행 시 사용 가능한 풍부한 컨텍스트를 제공한다:

```typescript
export type ToolUseContext = {
  options: {
    commands: Command[]
    tools: Tools
    mcpClients: MCPServerConnection[]
    thinkingConfig: ThinkingConfig
    agentDefinitions: AgentDefinitionsResult
    // ...
  }
  abortController: AbortController
  readFileState: FileStateCache
  messages: Message[]
  fileReadingLimits?: { maxTokens?: number; maxSizeBytes?: number }
  globLimits?: { maxResults?: number }
  // ...
}
```

주요 기능:
- `readFileState`: LRU 파일 상태 캐시 (수정 시각 추적으로 파일 변경 감지)
- `abortController`: 도구 실행 중단 제어
- `setAppState`: 전역 애플리케이션 상태 업데이트
- `toolDecisions`: 도구 사용 허가/거부 결정 추적
- `contentReplacementState`: 도구 결과 예산 관리

### 1.5 ToolResult

```typescript
// src/Tool.ts:321-336
export type ToolResult<T> = {
  data: T
  newMessages?: (UserMessage | AssistantMessage | AttachmentMessage | SystemMessage)[]
  contextModifier?: (context: ToolUseContext) => ToolUseContext
  mcpMeta?: {
    _meta?: Record<string, unknown>
    structuredContent?: Record<string, unknown>
  }
}
```

`contextModifier`는 동시성 안전하지 않은 도구에서만 적용되며, 도구 실행 후 컨텍스트를 변경할 수 있게 한다.

---

## 2. 파일 시스템 도구 상세

### 2.1 FileReadTool (`src/tools/FileReadTool/FileReadTool.ts`)

파일 읽기 도구는 단순한 텍스트 파일 읽기를 넘어 PDF, Jupyter 노트북, 이미지, 바이너리 파일까지 지원하는 다용도 도구이다.

**핵심 특성:**
- `maxResultSizeChars = Infinity`: 결과가 절대 디스크에 저장되지 않음. 이는 Read 결과를 디스크에 저장하면 Read -> 파일 -> Read의 순환 참조가 발생하기 때문이다.
- `isConcurrencySafe: true`, `isReadOnly: true`: 병렬 실행 안전

**차단된 디바이스 경로:**

```typescript
// src/tools/FileReadTool/FileReadTool.ts:98-115
const BLOCKED_DEVICE_PATHS = new Set([
  '/dev/zero',      // 무한 출력
  '/dev/random',
  '/dev/urandom',
  '/dev/full',
  '/dev/stdin',     // 입력 대기로 블로킹
  '/dev/tty',
  '/dev/console',
  '/dev/stdout',    // 읽기 무의미
  '/dev/stderr',
  '/dev/fd/0', '/dev/fd/1', '/dev/fd/2',
])
```

프로세스 행(hang)을 방지하기 위해 I/O 없이 경로만으로 차단한다.

**이미지 처리:**

```typescript
// src/tools/FileReadTool/FileReadTool.ts:188
const IMAGE_EXTENSIONS = new Set(['png', 'jpg', 'jpeg', 'gif', 'webp'])
```

이미지 파일은 `compressImageBufferWithTokenLimit`으로 리사이즈 후 base64로 변환되어 Claude의 멀티모달 입력으로 전달된다. macOS 스크린샷 경로의 thin space(`U+202F`) 차이도 자동으로 처리한다:

```typescript
// src/tools/FileReadTool/FileReadTool.ts:147-159
function getAlternateScreenshotPath(filePath: string): string | undefined {
  const filename = path.basename(filePath)
  const amPmPattern = /^(.+)([ \u202F])(AM|PM)(\.png)$/
  // ...
}
```

**PDF 지원:**
- `PDF_MAX_PAGES_PER_READ`: 한 번에 읽을 수 있는 최대 페이지 수 제한
- `extractPDFPages`, `getPDFPageCount`로 페이지 범위 지정 읽기 지원
- `parsePDFPageRange`로 `"1-5"`, `"3"`, `"10-20"` 등의 범위 파싱

**토큰 제한:**

```typescript
// src/tools/FileReadTool/FileReadTool.ts:175-185
export class MaxFileReadTokenExceededError extends Error {
  constructor(public tokenCount: number, public maxTokens: number) {
    super(`File content (${tokenCount} tokens) exceeds maximum allowed tokens (${maxTokens}).`)
  }
}
```

파일이 토큰 제한을 초과하면 `offset`과 `limit` 파라미터 사용을 안내한다.

### 2.2 FileEditTool (`src/tools/FileEditTool/FileEditTool.ts`)

찾기-바꾸기(find-replace) 방식의 정밀한 파일 편집 도구이다.

**핵심 특성:**
- `maxResultSizeChars = 100_000`
- `strict: true` (엄격한 파라미터 검증)
- **1GB 파일 크기 제한:**

```typescript
// src/tools/FileEditTool/FileEditTool.ts:84
const MAX_EDIT_FILE_SIZE = 1024 * 1024 * 1024 // 1 GiB (stat bytes)
```

V8/Bun의 문자열 길이 제한(~2^30)에 맞춘 안전 가드이다.

**입력 검증 (`validateInput`):**

1. `old_string === new_string` 동일성 검사 -> 에러
2. 거부 규칙(deny rule) 경로 매칭 검사
3. UNC 경로 보안 검사 (Windows NTLM 자격증명 유출 방지)
4. 파일 크기 1GiB 초과 검사
5. 팀 메모리 파일 시크릿 검사 (`checkTeamMemSecrets`)

**Diff 생성:**
편집 결과는 `fetchSingleFileGitDiff`를 통해 Git diff를 생성하며, `countLinesChanged`로 변경된 줄 수를 추적한다. LSP 진단 업데이트를 위해 `diagnosticTracker`와 `clearDeliveredDiagnosticsForFile`이 편집 후 호출된다.

**권한 검사:**

```typescript
// src/tools/FileEditTool/FileEditTool.ts:125-132
async checkPermissions(input, context): Promise<PermissionDecision> {
  const appState = context.getAppState()
  return checkWritePermissionForTool(
    FileEditTool, input, appState.toolPermissionContext,
  )
}
```

**자동 분류기 입력:**

```typescript
// src/tools/FileEditTool/FileEditTool.ts:109-111
toAutoClassifierInput(input) {
  return `${input.file_path}: ${input.new_string}`
}
```

### 2.3 FileWriteTool (`src/tools/FileWriteTool/FileWriteTool.ts`)

파일 전체를 작성하거나 덮어쓰는 도구이다.

**입력 스키마:**

```typescript
// src/tools/FileWriteTool/FileWriteTool.ts:57-65
z.strictObject({
  file_path: z.string().describe('The absolute path to the file to write'),
  content: z.string().describe('The content to write to the file'),
})
```

**출력 스키마:**

```typescript
// src/tools/FileWriteTool/FileWriteTool.ts:68-88
z.object({
  type: z.enum(['create', 'update']),
  filePath: z.string(),
  content: z.string(),
  structuredPatch: z.array(hunkSchema()),
  originalFile: z.string().nullable(),
  gitDiff: gitDiffSchema().optional(),
})
```

생성(create)과 업데이트(update)를 구분하며, 구조화된 패치와 Git diff를 포함한다.

**LSP 통합:**
파일 쓰기 후 `clearDeliveredDiagnosticsForFile`로 해당 파일의 기존 LSP 진단을 초기화하고, `notifyVscodeFileUpdated`로 VS Code에 파일 변경을 알린다.

### 2.4 GlobTool (`src/tools/GlobTool/GlobTool.ts`)

파일 패턴 매칭 도구로, 코드베이스 크기에 관계없이 빠르게 동작한다.

**입력 스키마:**

```typescript
// src/tools/GlobTool/GlobTool.ts:27-36
z.strictObject({
  pattern: z.string().describe('The glob pattern to match files against'),
  path: z.string().optional().describe('The directory to search in.'),
})
```

**출력 스키마 - 최대 100개 결과 제한:**

```typescript
// src/tools/GlobTool/GlobTool.ts:39-52
z.object({
  durationMs: z.number(),
  numFiles: z.number(),
  filenames: z.array(z.string()),
  truncated: z.boolean().describe('Whether results were truncated (limited to 100 files)'),
})
```

**특성:**
- `isConcurrencySafe: true`, `isReadOnly: true`
- `isSearchOrReadCommand`: `{ isSearch: true, isRead: false }`
- UNC 경로 보안 검사 포함
- `checkReadPermissionForTool`로 읽기 권한 확인

### 2.5 GrepTool (`src/tools/GrepTool/GrepTool.ts`)

ripgrep 백엔드를 사용하는 고성능 정규식 검색 도구이다.

**풍부한 입력 스키마:**

```typescript
// src/tools/GrepTool/GrepTool.ts:33-89
z.strictObject({
  pattern: z.string(),
  path: z.string().optional(),
  glob: z.string().optional(),         // 파일 필터링 (예: "*.js")
  output_mode: z.enum(['content', 'files_with_matches', 'count']).optional(),
  '-B': semanticNumber(z.number()),    // 전후 컨텍스트 줄
  '-A': semanticNumber(z.number()),
  '-C': semanticNumber(z.number()),
  context: semanticNumber(z.number()),
  '-n': semanticBoolean(z.boolean()),  // 줄 번호 표시
  '-i': semanticBoolean(z.boolean()),  // 대소문자 무시
  type: z.string().optional(),         // 파일 타입 필터 (예: "js", "py")
  head_limit: semanticNumber(z.number()), // 기본 250, 0이면 무제한
  offset: semanticNumber(z.number()),
  multiline: semanticBoolean(z.boolean()), // 멀티라인 모드
})
```

**VCS 디렉터리 자동 제외:**

```typescript
// src/tools/GrepTool/GrepTool.ts:95-100
const VCS_DIRECTORIES_TO_EXCLUDE = [
  '.git', '.svn', '.hg', '.bzr', '.jj',
]
```

**출력 모드:**
1. `content`: 매칭 줄 표시 (컨텍스트, 줄 번호 지원)
2. `files_with_matches`: 파일 경로만 표시 (기본값)
3. `count`: 매칭 수 표시

`semanticNumber`와 `semanticBoolean`은 모델이 때때로 숫자/불리언을 문자열로 전달하는 경우를 처리하기 위한 래퍼이다.

---

## 3. 실행 도구 상세

### 3.1 BashTool (`src/tools/BashTool/BashTool.tsx`)

가장 복잡한 도구로, 셸 명령어 실행의 전체 라이프사이클을 관리한다.

**명령어 분류:**

```typescript
// src/tools/BashTool/BashTool.tsx:60-72
const BASH_SEARCH_COMMANDS = new Set(['find', 'grep', 'rg', 'ag', 'ack', 'locate', 'which', 'whereis'])
const BASH_READ_COMMANDS = new Set(['cat', 'head', 'tail', 'less', 'more', 'wc', 'stat', 'file', 'strings', 'jq', 'awk', 'cut', 'sort', 'uniq', 'tr'])
const BASH_LIST_COMMANDS = new Set(['ls', 'tree', 'du'])
const BASH_SEMANTIC_NEUTRAL_COMMANDS = new Set(['echo', 'printf', 'true', 'false', ':'])
const BASH_SILENT_COMMANDS = new Set(['mv', 'cp', 'rm', 'mkdir', 'rmdir', 'chmod', 'chown', 'chgrp', 'touch', 'ln', 'cd', 'export', 'unset', 'wait'])
```

이 분류는 UI에서 접기/펼치기 표시와 "(No output)" 대신 "Done" 표시 여부를 결정한다.

**보안 분류 (`src/tools/BashTool/bashSecurity.ts`):**

명령어 치환(command substitution) 패턴 감지:

```typescript
// src/tools/BashTool/bashSecurity.ts:16-41
const COMMAND_SUBSTITUTION_PATTERNS = [
  { pattern: /<\(/, message: 'process substitution <()' },
  { pattern: />\(/, message: 'process substitution >()' },
  { pattern: /=\(/, message: 'Zsh process substitution =()' },
  { pattern: /\$\(/, message: '$() command substitution' },
  { pattern: /\$\{/, message: '${} parameter substitution' },
  { pattern: /\$\[/, message: '$[] legacy arithmetic expansion' },
  { pattern: /~\[/, message: 'Zsh-style parameter expansion' },
  { pattern: /<#/, message: 'PowerShell comment syntax' },
  // ...
]
```

Zsh 위험 명령어 차단:

```typescript
// src/tools/BashTool/bashSecurity.ts:45-74
const ZSH_DANGEROUS_COMMANDS = new Set([
  'zmodload',   // 위험한 모듈 로딩 게이트웨이
  'emulate',    // eval 동등 (-c 플래그)
  'sysopen', 'sysread', 'syswrite', 'sysseek',  // zsh/system 모듈
  'zpty',       // 의사 터미널 명령 실행
  'ztcp',       // TCP 연결 (데이터 유출)
  'zsocket',    // Unix/TCP 소켓
  'zf_rm', 'zf_mv', 'zf_ln', 'zf_chmod', 'zf_chown', // zsh/files 내장
  // ...
])
```

**샌드박스 (`src/tools/BashTool/shouldUseSandbox.ts`):**

```typescript
// src/tools/BashTool/shouldUseSandbox.ts:21
function containsExcludedCommand(command: string): boolean {
  // 1. 동적 설정(ants 전용)에서 비활성화된 명령어 확인
  // 2. 사용자 설정의 제외 명령어 확인
}
```

`SandboxManager`를 통해 명령어를 격리 환경에서 실행한다. 사용자는 `dangerouslyDisableSandbox`로 명시적으로 샌드박스를 비활성화할 수 있다.

**배경 실행:**

```typescript
// src/tools/BashTool/BashTool.tsx:57
const ASSISTANT_BLOCKING_BUDGET_MS = 15_000
```

어시스턴트 모드에서 메인 에이전트의 블로킹 Bash 실행은 15초 후 자동으로 백그라운드로 전환된다.

**진행 상황 표시:**

```typescript
// src/tools/BashTool/BashTool.tsx:55
const PROGRESS_THRESHOLD_MS = 2000 // 2초 후 진행 상황 표시
```

### 3.2 PowerShellTool (`src/tools/PowerShellTool/`)

Windows 환경을 위한 명령어 실행 도구로, BashTool과 유사한 구조를 가지지만 PowerShell 고유의 보안 검사를 포함한다:

- `powershellSecurity.ts`: PowerShell 특유의 보안 패턴 검사
- `powershellPermissions.ts`: PowerShell 명령어별 권한 규칙
- `gitSafety.ts`: Git 관련 안전 검사
- `clmTypes.ts`: Constrained Language Mode 타입
- `commonParameters.ts`: PowerShell 공통 파라미터 처리

### 3.3 REPLTool (`src/tools/REPLTool/`)

REPL 모드는 여러 기본 도구를 하나의 통합된 인터페이스로 묶는 "투명 래퍼(transparent wrapper)" 도구이다.

**REPL 전용 도구 숨김:**

```typescript
// src/tools/REPLTool/constants.ts:37-46
export const REPL_ONLY_TOOLS = new Set([
  FILE_READ_TOOL_NAME,
  FILE_WRITE_TOOL_NAME,
  FILE_EDIT_TOOL_NAME,
  GLOB_TOOL_NAME,
  GREP_TOOL_NAME,
  BASH_TOOL_NAME,
  NOTEBOOK_EDIT_TOOL_NAME,
  AGENT_TOOL_NAME,
])
```

REPL 모드가 활성화되면 이 도구들은 Claude의 직접 접근에서 숨겨지고, REPL VM 컨텍스트 내에서만 접근 가능하다.

**활성화 조건:**

```typescript
// src/tools/REPLTool/constants.ts:23-30
export function isReplModeEnabled(): boolean {
  if (isEnvDefinedFalsy(process.env.CLAUDE_CODE_REPL)) return false
  if (isEnvTruthy(process.env.CLAUDE_REPL_MODE)) return true
  return (
    process.env.USER_TYPE === 'ant' &&
    process.env.CLAUDE_CODE_ENTRYPOINT === 'cli'
  )
}
```

SDK 엔트리포인트에서는 기본 비활성화된다. SDK 사용자가 직접 도구를 스크립팅하기 때문이다.

**원시 도구 목록:**

```typescript
// src/tools/REPLTool/primitiveTools.ts:29-39
export function getReplPrimitiveTools(): readonly Tool[] {
  return (_primitiveTools ??= [
    FileReadTool, FileWriteTool, FileEditTool,
    GlobTool, GrepTool, BashTool,
    NotebookEditTool, AgentTool,
  ])
}
```

지연 초기화(lazy initialization)를 사용하여 순환 의존성의 TDZ(Temporal Dead Zone)를 회피한다.

---

## 4. 에이전트 및 조정 도구

### 4.1 AgentTool (`src/tools/AgentTool/`)

AgentTool은 서브 에이전트를 생성하고 관리하는 도구로, Claude Code의 멀티 에이전트 아키텍처의 핵심이다.

**에이전트 식별:**

```typescript
// src/tools/AgentTool/constants.ts:1-4
export const AGENT_TOOL_NAME = 'Agent'
export const LEGACY_AGENT_TOOL_NAME = 'Task'  // 이전 호환
export const VERIFICATION_AGENT_TYPE = 'verification'
```

**원샷 에이전트:**

```typescript
// src/tools/AgentTool/constants.ts:9-12
export const ONE_SHOT_BUILTIN_AGENT_TYPES: ReadonlySet<string> = new Set([
  'Explore', 'Plan',
])
```

Explore와 Plan 에이전트는 한 번 실행 후 보고서를 반환하며, agentId/SendMessage/사용량 트레일러를 생략하여 토큰을 절약한다.

**에이전트 색상 관리 (`src/tools/AgentTool/agentColorManager.ts`):**

```typescript
// src/tools/AgentTool/agentColorManager.ts:4-8
export type AgentColorName =
  | 'red' | 'blue' | 'green' | 'yellow'
  | 'purple' | 'orange' | 'pink' | 'cyan'

export const AGENT_COLORS: readonly AgentColorName[] = [
  'red', 'blue', 'green', 'yellow', 'purple', 'orange', 'pink', 'cyan',
]
```

각 에이전트 타입은 고유 색상을 할당받아 UI에서 시각적으로 구분된다. `general-purpose` 타입은 색상 없음(기본)으로 처리된다.

**에이전트 실행 (`src/tools/AgentTool/runAgent.ts`):**

서브 에이전트 실행은 다음 구성 요소를 포함한다:
- `createSubagentContext`: 부모 컨텍스트를 복제하여 서브 에이전트용 격리 컨텍스트 생성
- `cloneFileStateCache`: 파일 상태 캐시 복제
- `recordSidechainTranscript`: 서브 에이전트 대화 트랜스크립트 기록
- `registerFrontmatterHooks`, `clearSessionHooks`: 세션 훅 관리
- `executeSubagentStartHooks`: 서브 에이전트 시작 훅 실행
- Perfetto 추적 통합: `registerPerfettoAgent`/`unregisterPerfettoAgent`

**내장 에이전트:**
- `exploreAgent.ts`: 코드베이스 탐색 에이전트
- `planAgent.ts`: 작업 계획 에이전트
- `verificationAgent.ts`: 검증 에이전트
- `generalPurposeAgent.ts`: 범용 에이전트
- `claudeCodeGuideAgent.ts`: Claude Code 안내 에이전트

### 4.2 SendMessageTool (`src/tools/SendMessageTool/SendMessageTool.ts`)

팀 간 통신 도구로, 에이전트 간 메시지 전달과 브로드캐스트를 지원한다.

**구조화된 메시지 타입:**

```typescript
// src/tools/SendMessageTool/SendMessageTool.ts:47-65
const StructuredMessage = z.discriminatedUnion('type', [
  z.object({
    type: z.literal('shutdown_request'),
    reason: z.string().optional(),
  }),
  z.object({
    type: z.literal('shutdown_response'),
    request_id: z.string(),
    approve: semanticBoolean(),
    reason: z.string().optional(),
  }),
  z.object({
    type: z.literal('plan_approval_response'),
    request_id: z.string(),
    approve: semanticBoolean(),
    feedback: z.string().optional(),
  }),
])
```

**수신자 지정:**

```typescript
// src/tools/SendMessageTool/SendMessageTool.ts:68-75
to: z.string().describe(
  'Recipient: teammate name, "*" for broadcast, ' +
  '"uds:<socket-path>" for a local peer, ' +
  'or "bridge:<session-id>" for a Remote Control peer'
)
```

- 특정 팀원 이름으로 직접 전달
- `"*"`로 모든 팀원에게 브로드캐스트
- `uds:<socket-path>`: 로컬 Unix 도메인 소켓 피어
- `bridge:<session-id>`: 원격 제어 피어

### 4.3 SkillTool (`src/tools/SkillTool/SkillTool.ts`)

슬래시 명령어를 통해 스킬을 호출하는 도구이다.

**핵심 구조:**
- 로컬 스킬: 파일 시스템의 `.claude/skills/` 디렉터리에 정의
- MCP 스킬: MCP 서버에서 제공하는 프롬프트/스킬
- 마켓플레이스 스킬: 공식 마켓플레이스에서 설치

**스킬 실행 파이프라인:**
1. `findCommand`로 스킬 명령어 검색
2. `parseFrontmatter`로 프론트매터 파싱 (모델 오버라이드 등)
3. `prepareForkedCommandContext`로 격리된 실행 컨텍스트 준비
4. `runAgent`로 에이전트 기반 실행
5. `recordSkillUsage`로 사용 기록 추적

**권한:**

```typescript
// src/tools/SkillTool/SkillTool.ts:29-30
import { getRuleByContentsForTool } from 'src/utils/permissions/permissions.js'
```

스킬별 세밀한 권한 규칙을 지원한다.

---

## 5. MCP 도구

### 5.1 MCPTool (`src/tools/MCPTool/MCPTool.ts`)

Model Context Protocol(MCP) 서버의 도구를 프록시하는 동적 도구이다.

```typescript
// src/tools/MCPTool/MCPTool.ts:27-77
export const MCPTool = buildTool({
  isMcp: true,
  name: 'mcp',
  maxResultSizeChars: 100_000,

  // 모든 주요 메서드는 mcpClient.ts에서 오버라이드됨:
  // - name, description, prompt, call, userFacingName, isOpenWorld

  get inputSchema(): InputSchema {
    return inputSchema()   // z.object({}).passthrough() - 모든 입력 허용
  },
  async checkPermissions(): Promise<PermissionResult> {
    return {
      behavior: 'passthrough',
      message: 'MCPTool requires permission.',
    }
  },
})
```

**핵심 설계:**
- `inputSchema`는 `z.object({}).passthrough()`로 정의되어 MCP 서버가 자체 스키마를 정의할 수 있게 한다
- 권한 검사는 항상 `passthrough`를 반환하여 일반 권한 시스템에 위임한다
- `mcpClient.ts`에서 실제 MCP 서버 연결 후 `name`, `call`, `description` 등을 오버라이드한다
- `mcpInfo` 속성으로 `{ serverName, toolName }` 원본 정보를 보존한다

**MCP 도구 이름 규칙:**
- 일반 모드: `mcp__<server>__<tool>` 형식으로 접두사 부착
- `CLAUDE_AGENT_SDK_MCP_NO_PREFIX` 모드: 접두사 없이 원본 이름 사용

### 5.2 ListMcpResourcesTool / ReadMcpResourceTool

MCP 서버의 리소스를 탐색하고 읽는 도구 쌍이다:

- `ListMcpResourcesTool`: 연결된 MCP 서버의 사용 가능한 리소스 목록을 조회
- `ReadMcpResourceTool`: 특정 MCP 리소스의 내용을 읽기

---

## 6. Task 관리 도구

### 6.1 TaskCreateTool (`src/tools/TaskCreateTool/TaskCreateTool.ts`)

```typescript
// src/tools/TaskCreateTool/TaskCreateTool.ts:18-33
z.strictObject({
  subject: z.string().describe('A brief title for the task'),
  description: z.string().describe('What needs to be done'),
  activeForm: z.string().optional()
    .describe('Present continuous form shown in spinner when in_progress'),
  metadata: z.record(z.string(), z.unknown()).optional()
    .describe('Arbitrary metadata to attach to the task'),
})
```

**특성:**
- `shouldDefer: true` - ToolSearch를 통한 지연 로딩
- `isConcurrencySafe: true` - 병렬 생성 안전
- `isEnabled`: `isTodoV2Enabled()` 플래그에 의존

**완전한 Task 도구 세트:**

| 도구 | 설명 |
|------|------|
| `TaskCreateTool` | 새 작업 생성 |
| `TaskGetTool` | 특정 작업 상세 조회 |
| `TaskListTool` | 작업 목록 조회 |
| `TaskUpdateTool` | 작업 상태/내용 업데이트 |
| `TaskStopTool` | 실행 중인 작업 중지 |
| `TaskOutputTool` | 작업 출력 조회 |

모든 Task 도구는 `shouldDefer: true`로 설정되어 필요할 때만 로딩된다.

---

## 7. 도구 실행 파이프라인

### 7.1 도구 오케스트레이션 (`src/services/tools/toolOrchestration.ts`)

도구 실행의 핵심 오케스트레이터는 **동시성 안전성에 기반한 배치 파티셔닝**을 수행한다.

```typescript
// src/services/tools/toolOrchestration.ts:8-11
function getMaxToolUseConcurrency(): number {
  return (
    parseInt(process.env.CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY || '', 10) || 10
  )
}
```

기본 최대 동시성: **10개**. `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` 환경변수로 조정 가능.

**runTools 제너레이터:**

```typescript
// src/services/tools/toolOrchestration.ts:19-82
export async function* runTools(
  toolUseMessages: ToolUseBlock[],
  assistantMessages: AssistantMessage[],
  canUseTool: CanUseToolFn,
  toolUseContext: ToolUseContext,
): AsyncGenerator<MessageUpdate, void> {
  let currentContext = toolUseContext
  for (const { isConcurrencySafe, blocks } of partitionToolCalls(...)) {
    if (isConcurrencySafe) {
      // 읽기 전용 배치: 병렬 실행
      for await (const update of runToolsConcurrently(blocks, ...)) {
        // contextModifier 대기열에 추가
        yield { message: update.message, newContext: currentContext }
      }
      // 배치 완료 후 컨텍스트 수정자 일괄 적용
    } else {
      // 비읽기 전용 배치: 직렬 실행
      for await (const update of runToolsSerially(blocks, ...)) {
        if (update.newContext) currentContext = update.newContext
        yield { message: update.message, newContext: currentContext }
      }
    }
  }
}
```

### 7.2 배치 파티셔닝

```typescript
// src/services/tools/toolOrchestration.ts:91-116
function partitionToolCalls(toolUseMessages, toolUseContext): Batch[] {
  return toolUseMessages.reduce((acc, toolUse) => {
    const tool = findToolByName(toolUseContext.options.tools, toolUse.name)
    const parsedInput = tool?.inputSchema.safeParse(toolUse.input)
    const isConcurrencySafe = parsedInput?.success
      ? (() => {
          try { return Boolean(tool?.isConcurrencySafe(parsedInput.data)) }
          catch { return false }  // 파싱 실패 시 보수적으로 처리
        })()
      : false
    // 연속된 동시성 안전 도구들을 하나의 배치로 합침
    if (isConcurrencySafe && acc[acc.length - 1]?.isConcurrencySafe) {
      acc[acc.length - 1].blocks.push(toolUse)
    } else {
      acc.push({ isConcurrencySafe, blocks: [toolUse] })
    }
    return acc
  }, [])
}
```

**파티셔닝 규칙:**
1. 연속된 `isConcurrencySafe === true` 도구들은 하나의 병렬 배치로 합침
2. `isConcurrencySafe === false` 도구는 각각 독립 직렬 배치로 분리
3. `isConcurrencySafe`가 예외를 던지면 `false`로 보수적 처리

예시: `[Read, Read, Bash, Read, Read, Edit]` -> `[{parallel: [Read, Read]}, {serial: Bash}, {parallel: [Read, Read]}, {serial: Edit}]`

### 7.3 병렬 실행

```typescript
// src/services/tools/toolOrchestration.ts:152-177
async function* runToolsConcurrently(...): AsyncGenerator<MessageUpdateLazy, void> {
  yield* all(
    toolUseMessages.map(async function* (toolUse) {
      toolUseContext.setInProgressToolUseIDs(prev => new Set(prev).add(toolUse.id))
      yield* runToolUse(toolUse, ...)
      markToolUseAsComplete(toolUseContext, toolUse.id)
    }),
    getMaxToolUseConcurrency(),
  )
}
```

`all()` 유틸리티를 통해 최대 동시성 제한 내에서 AsyncGenerator를 병렬 실행한다.

### 7.4 직렬 실행

```typescript
// src/services/tools/toolOrchestration.ts:118-150
async function* runToolsSerially(...): AsyncGenerator<MessageUpdate, void> {
  let currentContext = toolUseContext
  for (const toolUse of toolUseMessages) {
    toolUseContext.setInProgressToolUseIDs(prev => new Set(prev).add(toolUse.id))
    for await (const update of runToolUse(toolUse, ...)) {
      if (update.contextModifier) {
        currentContext = update.contextModifier.modifyContext(currentContext)
      }
      yield { message: update.message, newContext: currentContext }
    }
    markToolUseAsComplete(toolUseContext, toolUse.id)
  }
}
```

직렬 실행에서는 각 도구의 `contextModifier`가 즉시 적용되어 다음 도구에 반영된다.

### 7.5 도구 실행 단위 (`src/services/tools/toolExecution.ts`)

개별 도구 실행은 `runToolUse`에서 처리되며 다음 단계를 거친다:

1. 도구 이름으로 `findToolByName` 조회
2. `inputSchema.safeParse`로 입력 파싱
3. `backfillObservableInput`으로 관찰용 입력 보강
4. 스펙ulative 분류기 검사 시작 (`startSpeculativeClassifierCheck`)
5. `validateInput`으로 입력 유효성 검사
6. `canUseTool`로 권한 검사
7. `tool.call()`로 실제 실행
8. 결과 크기에 따른 디스크 저장 여부 결정
9. `mapToolResultToToolResultBlockParam`으로 API 응답 형식 변환
10. 파일 변경 추적, 커밋 어트리뷰션, 진행 메시지 방출

---

## 8. 권한 시스템

### 8.1 개요

Claude Code의 권한 시스템은 다층 방어(defense in depth) 전략을 채택한다. 도구 사용 요청이 발생하면 여러 단계의 검사를 순차적으로 통과해야 한다.

### 8.2 hasPermissionsToUseTool (`src/utils/permissions/permissions.ts`)

중앙 집중식 권한 판단 함수이다:

```typescript
// src/utils/permissions/permissions.ts:473-479
export const hasPermissionsToUseTool: CanUseToolFn = async (
  tool, input, context, assistantMessage, toolUseID,
): Promise<PermissionDecision> => {
  const result = await hasPermissionsToUseToolInner(tool, input, context)
  // ...
}
```

### 8.3 권한 규칙 소스

```typescript
// src/utils/permissions/permissions.ts:109-114
const PERMISSION_RULE_SOURCES = [
  ...SETTING_SOURCES,   // 설정 파일 기반 소스들
  'cliArg',             // CLI 인수
  'command',            // 명령어 레벨
  'session',            // 세션 레벨
] as const satisfies readonly PermissionRuleSource[]
```

각 소스에서 `allow`, `deny`, `ask` 세 가지 행동(behavior) 규칙을 정의할 수 있다.

**규칙 조회 함수:**

```typescript
// src/utils/permissions/permissions.ts:122-132
export function getAllowRules(context: ToolPermissionContext): PermissionRule[] {
  return PERMISSION_RULE_SOURCES.flatMap(source =>
    (context.alwaysAllowRules[source] || []).map(ruleString => ({
      source,
      ruleBehavior: 'allow',
      ruleValue: permissionRuleValueFromString(ruleString),
    })),
  )
}
```

`getDenyRules`와 `getAskRules`도 동일한 패턴으로 구현된다.

### 8.4 규칙 매칭 체계

**도구 수준 매칭:**

```typescript
// src/utils/permissions/permissions.ts:238-269
function toolMatchesRule(tool, rule): boolean {
  if (rule.ruleValue.ruleContent !== undefined) return false
  const nameForRuleMatch = getToolNameForPermissionCheck(tool)
  if (rule.ruleValue.toolName === nameForRuleMatch) return true
  // MCP 서버 수준 매칭: "mcp__server1" -> "mcp__server1__tool1" 매칭
  const ruleInfo = mcpInfoFromString(rule.ruleValue.toolName)
  const toolInfo = mcpInfoFromString(nameForRuleMatch)
  return (ruleInfo !== null && toolInfo !== null &&
    (ruleInfo.toolName === undefined || ruleInfo.toolName === '*') &&
    ruleInfo.serverName === toolInfo.serverName)
}
```

**내용 수준 매칭:**

```typescript
// src/utils/permissions/permissions.ts:349-389
export function getRuleByContentsForTool(
  context, tool, behavior
): Map<string, PermissionRule> {
  // "Bash(prefix:*)" 형태의 규칙에서 "prefix:*" 부분으로 매칭
}
```

예시:
- `Bash` -> BashTool 전체에 매칭
- `Bash(git *)` -> `git`으로 시작하는 Bash 명령어에만 매칭
- `mcp__server1` -> server1의 모든 MCP 도구에 매칭
- `Agent(Explore)` -> Explore 에이전트에만 매칭

### 8.5 useCanUseTool 훅 (`src/hooks/useCanUseTool.tsx`)

React 훅 기반의 권한 판단 UI 통합 레이어이다:

```typescript
// src/hooks/useCanUseTool.tsx:27
export type CanUseToolFn<Input> = (
  tool: ToolType, input: Input, toolUseContext: ToolUseContext,
  assistantMessage: AssistantMessage, toolUseID: string,
  forceDecision?: PermissionDecision<Input>
) => Promise<PermissionDecision<Input>>
```

**판단 흐름:**

1. **중단(abort) 체크**: `ctx.resolveIfAborted(resolve)` - 요청이 이미 중단되었는지 확인
2. **강제 결정**: `forceDecision`이 제공되면 바로 적용
3. **자동 허가 (allow)**: 규칙 기반으로 자동 허가된 경우
   - 분류기 승인 기록 (`setYoloClassifierApproval`)
   - 결정 로깅 후 즉시 반환
4. **자동 거부 (deny)**: 규칙 기반으로 자동 거부된 경우
   - 자동 모드 거부 기록 (`recordAutoModeDenial`)
   - 알림 표시
5. **사용자 확인 필요 (ask)**: 3단계 핸들러 체인
   - **코디네이터 핸들러** (`handleCoordinatorPermission`): `awaitAutomatedChecksBeforeDialog`가 `true`면 자동화 검사를 먼저 실행
   - **스웜 워커 핸들러** (`handleSwarmWorkerPermission`): 스웜 모드에서의 권한 처리
   - **인터랙티브 핸들러** (`handleInteractivePermission`): 사용자에게 직접 확인 요청

```typescript
// src/hooks/useCanUseTool.tsx:126-150
// 스펙ulative 분류기 검사 (Bash 도구 전용)
if (feature("BASH_CLASSIFIER") && result.pendingClassifierCheck) {
  const speculativePromise = peekSpeculativeClassifierCheck(input.command)
  if (speculativePromise) {
    const raceResult = await Promise.race([
      speculativePromise.then(...),
      new Promise(...)  // 타임아웃
    ])
    // 높은 신뢰도로 매칭되면 사용자 프롬프트 없이 자동 승인
    if (raceResult.result.confidence === "high") {
      consumeSpeculativeClassifierCheck(input.command)
      resolve(ctx.buildAllow(...))
      return
    }
  }
}
```

### 8.6 ToolPermissionContext

```typescript
// src/Tool.ts:123-138
export type ToolPermissionContext = DeepImmutable<{
  mode: PermissionMode
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>
  alwaysAllowRules: ToolPermissionRulesBySource
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  isAutoModeAvailable?: boolean
  strippedDangerousRules?: ToolPermissionRulesBySource
  shouldAvoidPermissionPrompts?: boolean
  awaitAutomatedChecksBeforeDialog?: boolean
  prePlanMode?: PermissionMode
}>
```

`DeepImmutable`로 불변성이 강제되어 런타임에서의 실수로 인한 권한 상태 변경을 방지한다.

### 8.7 자동 분류기 통합

BashTool의 `toAutoClassifierInput`이 반환하는 문자열이 보안 분류기의 입력이 된다:

```typescript
// 각 도구별 분류기 입력 예시:
// BashTool: "ls -la /tmp"
// FileEditTool: "/tmp/x: new content"
// GlobTool: "**/*.ts"
// TaskCreateTool: "task subject"
```

분류기는 명령어의 위험성을 평가하여 `allow`, `deny`, `ask` 결정을 내린다.

### 8.8 헤드리스 에이전트 권한

```typescript
// src/utils/permissions/permissions.ts:400-471
async function runPermissionRequestHooksForHeadlessAgent(
  tool, input, toolUseID, context, permissionMode, suggestions,
): Promise<PermissionDecision | null> {
  for await (const hookResult of executePermissionRequestHooks(...)) {
    if (hookResult.permissionRequestResult) {
      const decision = hookResult.permissionRequestResult
      if (decision.behavior === 'allow') {
        // 권한 업데이트 지속화
        if (decision.updatedPermissions?.length) {
          persistPermissionUpdates(decision.updatedPermissions)
        }
        return { behavior: 'allow', ... }
      }
      if (decision.behavior === 'deny') {
        if (decision.interrupt) context.abortController.abort()
        return { behavior: 'deny', ... }
      }
    }
  }
  return null  // 훅이 결정하지 않으면 자동 거부로 폴백
}
```

백그라운드 에이전트처럼 UI를 표시할 수 없는 환경에서는 `PermissionRequest` 훅에게 기회를 주고, 훅이 결정하지 않으면 자동 거부한다.

### 8.9 거부 추적

```typescript
// src/utils/permissions/denialTracking.ts 참조
import {
  createDenialTrackingState,
  DENIAL_LIMITS,
  recordDenial,
  recordSuccess,
  shouldFallbackToPrompting,
} from './denialTracking.js'
```

연속 거부 횟수를 추적하여 임계값 초과 시 사용자에게 프롬프트로 폴백한다. `recordSuccess`로 성공한 도구 사용이 연속 거부 카운터를 리셋한다.

### 8.10 권한 결정 흐름 요약

```
도구 호출 요청
    |
    v
[1] tool.validateInput()     -- 입력 유효성 검사
    |
    v
[2] tool.checkPermissions()  -- 도구별 권한 로직 (파일 경로, 샌드박스 등)
    |
    v
[3] hasPermissionsToUseTool() -- 중앙 권한 시스템
    |
    +-- alwaysDenyRules 매칭?  --> DENY
    +-- alwaysAllowRules 매칭? --> ALLOW
    +-- alwaysAskRules 매칭?   --> ASK
    +-- 모드별 기본 동작 적용
    |
    v
[4] useCanUseTool (UI 레이어)
    |
    +-- allow --> 즉시 실행
    +-- deny  --> 거부 메시지 + 거부 추적
    +-- ask   --> [5] 핸들러 체인
                  |
                  +-- 코디네이터 핸들러 (자동화 검사)
                  +-- 스웜 워커 핸들러
                  +-- 스펙ulative 분류기 (Bash 전용)
                  +-- 인터랙티브 프롬프트 (사용자 확인)
```

---

## 9. 추가 도구

### 9.1 WebSearchTool (`src/tools/WebSearchTool/`)

웹 검색을 수행하는 도구로, Anthropic API의 `BetaWebSearchTool20250305`를 활용한다:

```typescript
// src/tools/WebSearchTool/WebSearchTool.ts:25-37
z.strictObject({
  query: z.string().min(2).describe('The search query to use'),
  allowed_domains: z.array(z.string()).optional(),
  blocked_domains: z.array(z.string()).optional(),
})
```

### 9.2 ToolSearchTool (`src/tools/ToolSearchTool/`)

지연 로딩된 도구의 스키마를 검색하고 로드하는 메타 도구이다. `shouldDefer: true`로 표시된 도구들은 초기 프롬프트에 전체 스키마 대신 이름만 포함되며, 모델이 ToolSearch를 호출해야 실제 스키마가 로드된다.

### 9.3 NotebookEditTool

Jupyter 노트북(.ipynb) 편집 전용 도구이다. `shouldDefer: true`로 지연 로딩된다.

### 9.4 ConfigTool

Claude Code 설정을 관리하는 도구이다.

### 9.5 EnterPlanModeTool / ExitPlanModeTool

계획 모드 진입/종료를 제어하는 도구 쌍이다. 계획 모드에서는 읽기 전용 작업만 허용되며, `prePlanMode`에 이전 권한 모드를 저장하여 종료 시 복원한다.

### 9.6 EnterWorktreeTool / ExitWorktreeTool

Git worktree 기반 격리 환경 진입/종료를 관리하는 도구 쌍이다.

### 9.7 SleepTool

에이전트의 대기를 위한 도구이다.

### 9.8 TeamCreateTool / TeamDeleteTool

팀 생성 및 삭제를 관리하는 도구이다.

### 9.9 AskUserQuestionTool

사용자에게 질문을 던지는 상호작용 도구이다.

### 9.10 TodoWriteTool

할 일 목록 관리 도구이다. Task 도구 세트와는 별개의 레거시 시스템이다.

---

## 10. 도구 등록 및 지연 로딩

### 10.1 도구 등록

모든 기본 도구는 `src/tools.ts`의 `getAllBaseTools()`에서 등록된다. 이 함수는 현재 환경과 설정에 따라 활성화할 도구 목록을 결정한다.

### 10.2 지연 로딩 (Deferred Loading)

`shouldDefer: true`로 표시된 도구들은 초기 API 요청에서 `defer_loading: true`로 전송되어 프롬프트 크기를 절약한다:

- TaskCreateTool, TaskGetTool, TaskListTool, TaskUpdateTool, TaskStopTool, TaskOutputTool
- NotebookEditTool
- 일부 MCP 도구 (서버 설정에 따라)

`alwaysLoad: true`가 설정된 도구는 지연 로딩 대상에서 제외된다 (MCP `_meta['anthropic/alwaysLoad']` 지원).

### 10.3 toolMatchesName 유틸리티

```typescript
// src/Tool.ts:348-353
export function toolMatchesName(
  tool: { name: string; aliases?: string[] },
  name: string,
): boolean {
  return tool.name === name || (tool.aliases?.includes(name) ?? false)
}
```

별칭을 통한 이전 호환성을 보장한다. 예를 들어 AgentTool은 `"Agent"` 이름과 함께 `"Task"`라는 레거시 별칭을 갖고 있다.

---

## 11. 아키텍처 요약

Claude Code의 도구 시스템은 다음과 같은 핵심 설계 원칙을 따른다:

1. **타입 안전한 팩토리 패턴**: `buildTool()`을 통한 일관된 도구 생성, 60개 이상의 도구에서 검증
2. **실패 시 닫힘(fail-closed)**: 기본값은 항상 보수적 (동시성 비안전, 읽기 전용 아님)
3. **다층 권한 방어**: 입력 검증 -> 도구별 권한 -> 중앙 권한 -> UI 확인의 4단계
4. **동시성 인식 배치 실행**: 읽기 도구는 병렬, 쓰기 도구는 직렬로 자동 파티셔닝
5. **스트리밍 실행**: AsyncGenerator 기반으로 진행 상황을 실시간 방출
6. **지연 로딩**: 프롬프트 크기 최적화를 위한 선택적 도구 지연
7. **격리된 서브 에이전트**: 컨텍스트 복제와 파일 캐시 포크를 통한 안전한 병렬 에이전트 실행
8. **MCP 프록시**: 동적 스키마 지원으로 외부 도구 서버 통합
