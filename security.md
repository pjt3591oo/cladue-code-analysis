---
layout: default
title: "보안 아키텍처 심층 분석"
description: "Claude Code CLI의 다층 보안, 권한 관리, 샌드박스, Bash 보안, SSRF 방어 상세 분석"
---

# Claude Code CLI 보안 아키텍처 심층 분석

## 목차

1. [다층 보안 아키텍처 개요](#1-다층-보안-아키텍처-개요)
2. [권한 관리 시스템](#2-권한-관리-시스템)
3. [Bash 실행 보안](#3-bash-실행-보안)
4. [샌드박스 시스템](#4-샌드박스-시스템)
5. [SSRF 방어](#5-ssrf-방어)
6. [보안 저장소](#6-보안-저장소)
7. [JWT/토큰 관리](#7-jwt토큰-관리)
8. [읽기 전용 명령 검증](#8-읽기-전용-명령-검증)
9. [Swarm 권한 동기화](#9-swarm-권한-동기화)
10. [발견된 보안 고려사항](#10-발견된-보안-고려사항)
11. [샌드박스 구현 상세](#11-샌드박스-구현-상세)
12. [Swarm 권한 동기화 상세](#12-swarm-권한-동기화-상세)
13. [보안 강점 및 잠재적 위험 종합 분석](#13-보안-강점-및-잠재적-위험-종합-분석)

---

## 1. 다층 보안 아키텍처 개요

Claude Code CLI는 AI 에이전트가 사용자 시스템에서 코드를 실행하고 파일을 수정하는 도구이다. 이러한 특성상 강력한 보안 아키텍처가 필수적이며, Claude Code는 **4단계 방어 체계**를 통해 시스템을 보호한다.

### 1.1 4단계 방어 모델

```
┌─────────────────────────────────────────────────────────┐
│                    사용자 요청 (User Query)                │
└─────────────────────┬───────────────────────────────────┘
                      ▼
┌─────────────────────────────────────────────────────────┐
│  [1단계] 권한 관리 시스템 (Permission System)              │
│  - 7가지 권한 모드 (default, plan, acceptEdits, ...)      │
│  - 6단계 규칙 소스 우선순위                                 │
│  - 위험 패턴 차단 (dangerousPatterns.ts)                  │
│  - YOLO/Auto 모드 분류기                                   │
└─────────────────────┬───────────────────────────────────┘
                      ▼
┌─────────────────────────────────────────────────────────┐
│  [2단계] 경로 검증 시스템 (Path Validation)                │
│  - 파일 경로 안전성 검증                                    │
│  - 심링크 해석 (realpath)                                  │
│  - 보호 파일/디렉토리 차단                                  │
│  - UNC 경로 / 셸 확장 구문 차단                             │
│  - Windows 경로 패턴 탐지 (ADS, 8.3, 장경로)               │
└─────────────────────┬───────────────────────────────────┘
                      ▼
┌─────────────────────────────────────────────────────────┐
│  [3단계] 명령 파싱 및 검증 (Command Parsing & Validation)  │
│  - tree-sitter 기반 AST 파싱                              │
│  - shell-quote 폴백 파싱                                  │
│  - Heredoc 추출/복원                                       │
│  - 읽기 전용 명령 화이트리스트 (git, gh)                     │
│  - 위험 명령 분류기 (bashClassifier)                       │
└─────────────────────┬───────────────────────────────────┘
                      ▼
┌─────────────────────────────────────────────────────────┐
│  [4단계] OS 수준 샌드박스 (Sandbox Runtime)                │
│  - 파일시스템 접근 제어 (allowWrite/denyWrite/denyRead)    │
│  - 네트워크 도메인 제한 (allowedDomains/deniedDomains)     │
│  - SSRF 방어 (ssrfGuard.ts)                               │
│  - 프로세스 격리 (bwrap/seatbelt)                          │
└─────────────────────────────────────────────────────────┘
```

이 4단계 방어 모델은 **심층 방어(Defense in Depth)** 원칙에 따라 설계되었다. 한 계층이 우회되더라도 다음 계층에서 공격을 차단할 수 있다. 예를 들어, 권한 시스템을 통과한 명령이라도 경로 검증에서 위험 파일 접근이 차단되며, 경로 검증을 통과하더라도 샌드박스에서 OS 수준 접근 제어가 적용된다.

---

## 2. 권한 관리 시스템

권한 관리 시스템은 Claude Code의 첫 번째 방어 계층으로, 모든 도구 실행 전에 해당 작업의 허용 여부를 결정한다.

### 2.1 7가지 권한 모드

`src/types/permissions.ts`에 정의된 권한 모드는 다음과 같다:

```typescript
// src/types/permissions.ts
export const EXTERNAL_PERMISSION_MODES = [
  'acceptEdits',
  'bypassPermissions',
  'default',
  'dontAsk',
  'plan',
] as const

export type InternalPermissionMode = ExternalPermissionMode | 'auto' | 'bubble'
```

각 모드의 특성은 `src/utils/permissions/PermissionMode.ts`에서 구성된다:

| 모드 | 제목 | 색상 | 설명 |
|------|------|------|------|
| `default` | Default | text | 표준 모드. 모든 위험 작업에 사용자 승인 요구 |
| `plan` | Plan Mode | planMode | 읽기 전용. 파일 수정 및 명령 실행 불가 |
| `acceptEdits` | Accept edits | autoAccept | 파일 편집 자동 승인, 셸 명령은 여전히 승인 필요 |
| `bypassPermissions` | Bypass Permissions | error | 모든 권한 검사 우회 (위험) |
| `dontAsk` | Don't Ask | error | 사용자 확인 없이 자동 거부 |
| `auto` | Auto mode | warning | 분류기 기반 자동 판단 (Anthropic 내부 전용) |
| `bubble` | - | - | Swarm 워커의 권한 버블링 모드 (내부 전용) |

`auto`와 `bubble` 모드는 외부 사용자에게 노출되지 않는 내부 전용 모드이다:

```typescript
// src/utils/permissions/PermissionMode.ts:97-105
export function isExternalPermissionMode(
  mode: PermissionMode,
): mode is ExternalPermissionMode {
  if (process.env.USER_TYPE !== 'ant') {
    return true
  }
  return mode !== 'auto' && mode !== 'bubble'
}
```

### 2.2 6단계 규칙 소스 우선순위

권한 규칙은 여러 설정 소스에서 로드되며, 우선순위가 존재한다. `src/utils/permissions/permissionsLoader.ts`에서 이 로직을 관리한다:

```typescript
// src/utils/permissions/permissionsLoader.ts:120-133
export function loadAllPermissionRulesFromDisk(): PermissionRule[] {
  // If allowManagedPermissionRulesOnly is set, only use managed permission rules
  if (shouldAllowManagedPermissionRulesOnly()) {
    return getPermissionRulesForSource('policySettings')
  }

  // Otherwise, load from all enabled sources (backwards compatible)
  const rules: PermissionRule[] = []
  for (const source of getEnabledSettingSources()) {
    rules.push(...getPermissionRulesForSource(source))
  }
  return rules
}
```

규칙 소스의 우선순위 체계:

| 우선순위 | 소스 | 설명 |
|----------|------|------|
| 1 | `policySettings` | 조직 관리자 정책 (MDM 배포) |
| 2 | `flagSettings` | 기능 플래그 기반 설정 |
| 3 | `userSettings` | 사용자 전역 설정 (`~/.claude/settings.json`) |
| 4 | `projectSettings` | 프로젝트 설정 (`.claude/settings.json`) |
| 5 | `localSettings` | 로컬 설정 (`.claude/settings.local.json`) |
| 6 | `session`/`cliArg`/`command` | 세션, CLI 인자, 명령어 런타임 규칙 |

`policySettings`에서 `allowManagedPermissionRulesOnly: true`가 설정되면 관리자 정책 규칙만 적용되어 사용자가 권한 규칙을 임의로 추가하는 것을 방지한다:

```typescript
// src/utils/permissions/permissionsLoader.ts:31-36
export function shouldAllowManagedPermissionRulesOnly(): boolean {
  return (
    getSettingsForSource('policySettings')?.allowManagedPermissionRulesOnly ===
    true
  )
}
```

### 2.3 권한 규칙 구조

각 권한 규칙은 세 가지 행동(behavior) 중 하나를 가진다:

```typescript
// src/utils/permissions/PermissionRule.ts:24-27
export const permissionBehaviorSchema = lazySchema(() =>
  z.enum(['allow', 'deny', 'ask']),
)
```

- **allow**: 해당 도구/작업을 자동 승인
- **deny**: 해당 도구/작업을 자동 거부
- **ask**: 사용자에게 확인 프롬프트 표시

규칙 값(`PermissionRuleValue`)은 도구 이름과 선택적 규칙 내용으로 구성된다:

```typescript
// src/utils/permissions/PermissionRule.ts:34-39
export const permissionRuleValueSchema = lazySchema(() =>
  z.object({
    toolName: z.string(),
    ruleContent: z.string().optional(),
  }),
)
```

예를 들어 `Bash(npm test:*)` 규칙은 `toolName: "Bash"`, `ruleContent: "npm test:*"`로 파싱되어 `npm test`로 시작하는 모든 Bash 명령을 매칭한다.

### 2.4 위험 패턴 차단 (dangerousPatterns.ts)

Auto 모드에서 분류기를 우회할 수 있는 위험한 허용 규칙을 탐지하고 제거한다. `src/utils/permissions/dangerousPatterns.ts`에 정의된 위험 패턴:

```typescript
// src/utils/permissions/dangerousPatterns.ts:18-42
export const CROSS_PLATFORM_CODE_EXEC = [
  // Interpreters
  'python', 'python3', 'python2', 'node', 'deno', 'tsx', 'ruby', 'perl', 'php', 'lua',
  // Package runners
  'npx', 'bunx', 'npm run', 'yarn run', 'pnpm run', 'bun run',
  // Shells reachable from both
  'bash', 'sh',
  // Remote arbitrary-command wrapper
  'ssh',
] as const
```

Bash 전용 위험 패턴은 추가 명령어를 포함한다:

```typescript
// src/utils/permissions/dangerousPatterns.ts:44-80
export const DANGEROUS_BASH_PATTERNS: readonly string[] = [
  ...CROSS_PLATFORM_CODE_EXEC,
  'zsh', 'fish', 'eval', 'exec', 'env', 'xargs', 'sudo',
  // Anthropic 내부 전용 추가 패턴 (ant 사용자)
  ...(process.env.USER_TYPE === 'ant'
    ? ['fa run', 'coo', 'gh', 'gh api', 'curl', 'wget', 'git',
       'kubectl', 'aws', 'gcloud', 'gsutil']
    : []),
]
```

Anthropic 내부 사용자(`USER_TYPE === 'ant'`)에 대해서는 `gh`, `curl`, `wget`, `git`, `kubectl`, `aws` 등의 네트워크/클라우드 명령도 위험 패턴으로 분류된다. 이는 데이터 유출(`gh gist create --public`, `curl POST`), 임의 코드 실행(`git config core.sshCommand`), 클라우드 리소스 변경(`kubectl`, `aws`) 등을 방지하기 위함이다.

### 2.5 파일 경로 검증 시스템

`src/utils/permissions/pathValidation.ts`는 파일 작업의 경로 안전성을 다층으로 검증한다.

#### 2.5.1 경로 검증 흐름

`isPathAllowed()` 함수는 5단계 검증 프로세스를 수행한다:

```typescript
// src/utils/permissions/pathValidation.ts:141-263 (핵심 로직 요약)
export function isPathAllowed(
  resolvedPath: string,
  context: ToolPermissionContext,
  operationType: FileOperationType,
): PathCheckResult {
  // 1. deny 규칙 우선 검사
  const denyRule = matchingRuleForInput(resolvedPath, context, permissionType, 'deny')
  if (denyRule !== null) return { allowed: false, ... }

  // 2. 내부 편집 가능 경로 검사 (plan 파일, 스크래치패드, 에이전트 메모리)
  if (operationType !== 'read') {
    const internalEditResult = checkEditableInternalPath(resolvedPath, {})
    if (internalEditResult.behavior === 'allow') return { allowed: true, ... }
  }

  // 2.5. 안전성 종합 검증 (Windows 패턴, Claude 설정 파일, 위험 파일)
  if (operationType !== 'read') {
    const safetyCheck = checkPathSafetyForAutoEdit(resolvedPath)
    if (!safetyCheck.safe) return { allowed: false, ... }
  }

  // 3. 허용 작업 디렉토리 검사
  const isInWorkingDir = pathInAllowedWorkingPath(resolvedPath, context)
  if (isInWorkingDir && (operationType === 'read' || context.mode === 'acceptEdits'))
    return { allowed: true }

  // 3.5. 내부 읽기 가능 경로 검사 (프로젝트 임시 디렉토리, 세션 메모리)
  // 3.7. 샌드박스 쓰기 허용 목록 검사
  // 4. allow 규칙 검사
  // 5. 기본 거부
}
```

#### 2.5.2 셸 확장 구문 차단

TOCTOU(Time-Of-Check-Time-Of-Use) 취약점을 방지하기 위해 셸이 확장하는 모든 구문을 차단한다:

```typescript
// src/utils/permissions/pathValidation.ts:423-436
if (
  cleanPath.includes('$') ||    // $VAR, ${VAR}, $(cmd)
  cleanPath.includes('%') ||    // %VAR% (Windows)
  cleanPath.startsWith('=')     // =cmd (Zsh equals expansion)
) {
  return {
    allowed: false,
    resolvedPath: cleanPath,
    decisionReason: {
      type: 'other',
      reason: 'Shell expansion syntax in paths requires manual approval',
    },
  }
}
```

검증 시점에 `$HOME/secret`은 리터럴 문자열로 처리되지만, 셸 실행 시 `/Users/username/secret`으로 확장되어 검증을 우회할 수 있다. 이를 원천 차단한다.

#### 2.5.3 틸드 확장 변형 차단

```typescript
// src/utils/permissions/pathValidation.ts:401-411
if (cleanPath.startsWith('~')) {
  return {
    allowed: false,
    resolvedPath: cleanPath,
    decisionReason: {
      type: 'other',
      reason: 'Tilde expansion variants (~user, ~+, ~-) in paths require manual approval',
    },
  }
}
```

`~root`는 셸에서 `/var/root`로 확장되지만, 검증 시에는 `/cwd/~root`로 해석되어 TOCTOU 갭이 발생한다. `expandTilde()`가 이미 `~`와 `~/`를 절대 경로로 변환했으므로, 남아있는 `~`로 시작하는 경로는 모두 위험 변형이다.

### 2.6 보호 파일 및 디렉토리

`src/utils/permissions/filesystem.ts`에 정의된 보호 대상:

```typescript
// src/utils/permissions/filesystem.ts:57-79
export const DANGEROUS_FILES = [
  '.gitconfig', '.gitmodules',
  '.bashrc', '.bash_profile', '.zshrc', '.zprofile', '.profile',
  '.ripgreprc', '.mcp.json', '.claude.json',
] as const

export const DANGEROUS_DIRECTORIES = [
  '.git', '.vscode', '.idea', '.claude',
] as const
```

이 파일/디렉토리는 자동 편집이 차단된다. 이유는 다음과 같다:
- `.git`: Git 훅을 통한 임의 코드 실행, `core.sshCommand` 설정을 통한 데이터 유출
- `.vscode`: VS Code 설정 조작으로 코드 실행 가능
- `.bashrc`/`.zshrc`: 셸 시작 스크립트 변조로 지속적 백도어 설치 가능
- `.claude`: Claude Code 자체 설정 변조로 보안 우회 가능

#### 2.6.1 대소문자 무시 우회 방지

macOS와 Windows는 대소문자를 구분하지 않는 파일시스템을 사용한다. `.cLauDe/Settings.locaL.json`과 같은 혼합 대소문자 경로로 보안 검사를 우회할 수 있으므로, 모든 비교는 정규화된 소문자로 수행된다:

```typescript
// src/utils/permissions/filesystem.ts:90-92
export function normalizeCaseForComparison(path: string): string {
  return path.toLowerCase()
}
```

### 2.7 심링크 처리

파일 경로 검증 시 심링크가 가리키는 실제 경로(`realpath`)를 확인한다. `safeResolvePath()`를 통해 심링크를 해석하고, 해석된 모든 경로 표현에 대해 권한을 검증한다:

```typescript
// src/utils/permissions/pathValidation.ts:101-128
export function isPathInSandboxWriteAllowlist(resolvedPath: string): boolean {
  // ...
  const pathsToCheck = getPathsForPermissionCheck(resolvedPath)
  const resolvedAllow = allowOnly.flatMap(getResolvedSandboxConfigPath)
  const resolvedDeny = denyWithinAllow.flatMap(getResolvedSandboxConfigPath)
  return pathsToCheck.every(p => {
    for (const denyPath of resolvedDeny) {
      if (pathInWorkingPath(p, denyPath)) return false
    }
    return resolvedAllow.some(allowPath => pathInWorkingPath(p, allowPath))
  })
}
```

심링크 허용목록 항목도 해석(resolve)하여 양측 비교가 대칭적으로 이루어진다. 예를 들어 `/home/user/proj`가 `/data/proj`를 가리키는 심링크인 경우, 허용목록에 심링크 경로가 있어도 실제 경로와 정확히 매칭된다.

### 2.8 위험 삭제 경로 차단

```typescript
// src/utils/permissions/pathValidation.ts:331-367
export function isDangerousRemovalPath(resolvedPath: string): boolean {
  // 와일드카드 '*' 또는 '/*'로 끝나는 경로
  if (forwardSlashed === '*' || forwardSlashed.endsWith('/*')) return true
  // 루트 디렉토리
  if (normalizedPath === '/') return true
  // Windows 드라이브 루트 (C:\, D:\)
  if (WINDOWS_DRIVE_ROOT_REGEX.test(normalizedPath)) return true
  // 홈 디렉토리
  if (normalizedPath === normalizedHome) return true
  // 루트 직속 자식 (/usr, /tmp, /etc)
  if (parentDir === '/') return true
  // Windows 드라이브 직속 자식 (C:\Windows, C:\Users)
  if (WINDOWS_DRIVE_CHILD_REGEX.test(normalizedPath)) return true
  return false
}
```

`rm -rf /`, `rm -rf ~`, `rm -rf /usr` 등의 치명적 삭제 명령을 원천 차단한다.

---

## 3. Bash 실행 보안

Bash 명령 실행은 Claude Code에서 가장 위험한 작업이다. AI 모델이 생성한 셸 명령이 사용자 시스템에서 직접 실행되므로, 명령어 파싱과 검증에 극도의 정밀성이 요구된다.

### 3.1 tree-sitter 기반 명령 파싱

`src/utils/bash/parser.ts`는 tree-sitter 네이티브 파서를 사용하여 Bash 명령을 AST(Abstract Syntax Tree)로 정확하게 파싱한다:

```typescript
// src/utils/bash/parser.ts:56-84
export async function parseCommand(
  command: string,
): Promise<ParsedCommandData | null> {
  if (!command || command.length > MAX_COMMAND_LENGTH) return null

  if (feature('TREE_SITTER_BASH')) {
    await ensureParserInitialized()
    const mod = getParserModule()
    logLoadOnce(mod !== null)
    if (!mod) return null

    try {
      const rootNode = mod.parse(command)
      if (!rootNode) return null
      const commandNode = findCommandNode(rootNode, null)
      const envVars = extractEnvVars(commandNode)
      return { rootNode, envVars, commandNode, originalCommand: command }
    } catch {
      return null
    }
  }
  return null
}
```

명령어 최대 길이는 `MAX_COMMAND_LENGTH = 10000`으로 제한되며, 이를 초과하는 명령은 파싱을 거부한다.

#### 3.1.1 파싱 중단 보안 센티널

적대적 입력으로 파서가 타임아웃되거나 중단될 수 있다. 이 경우를 명시적으로 구분하여 레거시 파싱으로 폴백하지 않도록 한다:

```typescript
// src/utils/bash/parser.ts:92-93
export const PARSE_ABORTED = Symbol('parse-aborted')
```

`(( a[0][0]... ))`와 같이 약 2800개 첨자로 `PARSE_TIMEOUT_MICROS`를 트리거하는 입력이 존재한다. `PARSE_ABORTED`는 "너무 복잡하므로 fail-closed"로 처리되며, 레거시 파서로 라우팅하지 않는다.

### 3.2 tree-sitter AST 분석

`src/utils/bash/treeSitterAnalysis.ts`는 파싱된 AST에서 보안 관련 정보를 추출한다:

```typescript
// src/utils/bash/treeSitterAnalysis.ts:45-64
export type DangerousPatterns = {
  hasCommandSubstitution: boolean   // $() 또는 백틱 명령 치환
  hasProcessSubstitution: boolean   // <() 또는 >() 프로세스 치환
  hasParameterExpansion: boolean    // ${...} 매개변수 확장
  hasHeredoc: boolean               // heredoc
  hasComment: boolean               // 주석
}

export type TreeSitterAnalysis = {
  quoteContext: QuoteContext
  compoundStructure: CompoundStructure
  hasActualOperatorNodes: boolean   // 실제 연산자 노드 존재 여부
  dangerousPatterns: DangerousPatterns
}
```

이 분석은 인용 컨텍스트(어떤 텍스트가 작은따옴표/큰따옴표 안에 있는지), 복합 구조(파이프라인, 서브셸, 명령 그룹), 위험 패턴(명령 치환, 프로세스 치환)을 정밀하게 식별한다.

### 3.3 shell-quote 폴백

tree-sitter를 사용할 수 없는 경우, `src/utils/bash/shellQuote.ts`의 `shell-quote` 라이브러리가 폴백으로 사용된다:

```typescript
// src/utils/bash/shellQuote.ts:24-45
export function tryParseShellCommand(
  cmd: string,
  env?: Record<string, string | undefined> | ((key: string) => string | undefined),
): ShellParseResult {
  try {
    const tokens = typeof env === 'function'
      ? shellQuoteParse(cmd, env)
      : shellQuoteParse(cmd, env)
    return { success: true, tokens }
  } catch (error) {
    // ...
    return { success: false, error: ... }
  }
}
```

#### 3.3.1 shell-quote의 알려진 취약점 방어

shell-quote 라이브러리에는 작은따옴표 내부 백슬래시 처리에 대한 known 버그가 있다. Bash에서 작은따옴표는 모든 문자를 리터럴로 보존하지만, shell-quote는 `\`를 이스케이프 문자로 잘못 처리한다:

```typescript
// src/utils/bash/shellQuote.ts:190-265
export function hasShellQuoteSingleQuoteBug(command: string): boolean {
  // '\' <payload> '\' 패턴으로 shell-quote가 <payload>를 하나의 문자열로 오인
  // bash는 별도 토큰으로 처리하지만 shell-quote는 병합하여 보안 검사 우회 가능
  // 예: git ls-remote 'safe\\' '--upload-pack=evil' 'repo'
  //   shell-quote: ["git","ls-remote","safe\\\\ --upload-pack=evil repo"]
  //   bash:        ["git","ls-remote","safe\\\\","--upload-pack=evil","repo"]
}
```

또한 `hasMalformedTokens()` 함수는 shell-quote의 파싱 결과에서 불균형 괄호, 중괄호, 따옴표를 탐지하여 HackerOne #3482049에서 보고된 명령 주입 공격을 방지한다:

```typescript
// src/utils/bash/shellQuote.ts:117-176
export function hasMalformedTokens(command: string, parsed: ParseEntry[]): boolean {
  // 1. 원본 명령에서 종료되지 않은 따옴표 탐지
  // 2. 각 토큰에서 불균형 중괄호/괄호/대괄호/따옴표 탐지
}
```

### 3.4 Heredoc 처리 보안

`src/utils/bash/heredoc.ts`는 heredoc 구문을 추출하고 플레이스홀더로 대체하는 정교한 시스템이다. shell-quote가 `<<`를 두 개의 `<` 리다이렉트로 잘못 파싱하기 때문에 별도 처리가 필요하다.

#### 3.4.1 산술 평가 컨텍스트 차단

```typescript
// src/utils/bash/heredoc.ts:156-167
// Bash에서 (( x = 1 << 2 ))의 <<는 비트 시프트 연산자이지 heredoc이 아니다.
// 잘못 추출하면 후속 라인이 "heredoc 내용"이 되어 보안 검증에서 누락된다.
if (firstHeredocPos > 0) {
  const beforeHeredoc = command.slice(0, firstHeredocPos)
  const openArith = (beforeHeredoc.match(/\(\(/g) || []).length
  const closeArith = (beforeHeredoc.match(/\)\)/g) || []).length
  if (openArith > closeArith) {
    return { processedCommand: command, heredocs }
  }
}
```

#### 3.4.2 인용 문자열 내부 heredoc 차단

```typescript
// src/utils/bash/heredoc.ts:286-295
// 인용 문자열 내부의 <<는 실제 heredoc 연산자가 아니다
advanceScan(startIndex)
if (scanInSingleQuote || scanInDoubleQuote) {
  continue
}
// 주석 내부의 <<도 차단
if (scanInComment) {
  continue
}
```

#### 3.4.3 라인 연속 공격 방지

```typescript
// src/utils/bash/heredoc.ts:444-471
// cat <<'EOF' && \
// rm -rf /
// content
// EOF
// bash는 \<newline>으로 라인을 합쳐서 rm -rf /가 명령줄의 일부가 된다.
// 하지만 heredoc 추출기는 합치기 전에 실행되므로 rm -rf /를 heredoc 본문에 넣어버린다.
let trailingBackslashes = 0
for (let j = sameLineContent.length - 1; j >= 0; j--) {
  if (sameLineContent[j] === '\\') {
    trailingBackslashes++
  } else { break }
}
if (trailingBackslashes % 2 === 1) {
  continue  // 라인 연속 감지 - 추출 중단
}
```

#### 3.4.4 인용된 문자열 내부 줄바꿈 공격 방지

```typescript
// src/utils/bash/heredoc.ts:386-398
// 공격: echo <<'EOF' '${}\n' ; curl evil.com\nEOF
// '${}\n' 내부의 \n은 인용된 리터럴 줄바꿈이다.
// 인용 상태를 추적하면서 첫 번째 비인용 줄바꿈을 찾는다.
// 인용 상태 무시 시 curl evil.com이 heredoc 본문에 숨겨져 보안 검사 우회
```

### 3.5 플레이스홀더 주입 공격 방지

`src/utils/bash/commands.ts`에서 파싱 시 사용하는 플레이스홀더에 랜덤 솔트를 추가하여 주입 공격을 방지한다:

```typescript
// src/utils/bash/commands.ts:20-36
function generatePlaceholders() {
  const salt = randomBytes(8).toString('hex')
  return {
    SINGLE_QUOTE: `__SINGLE_QUOTE_${salt}__`,
    DOUBLE_QUOTE: `__DOUBLE_QUOTE_${salt}__`,
    NEW_LINE: `__NEW_LINE_${salt}__`,
    ESCAPED_OPEN_PAREN: `__ESCAPED_OPEN_PAREN_${salt}__`,
    ESCAPED_CLOSE_PAREN: `__ESCAPED_CLOSE_PAREN_${salt}__`,
  }
}
```

솔트 없이 `__SINGLE_QUOTE__`와 같은 고정 플레이스홀더를 사용하면, `sort __SINGLE_QUOTE__ hello --help __SINGLE_QUOTE__`와 같은 명령어로 인자를 주입할 수 있다.

### 3.6 리다이렉트 대상 검증

```typescript
// src/utils/bash/commands.ts:47-81
function isStaticRedirectTarget(target: string): boolean {
  // 공백/따옴표가 포함된 대상 거부 (병합된 토큰 탐지)
  if (/[\s'"]/.test(target)) return false
  // 빈 문자열 거부 (path.resolve(cwd, '')는 cwd를 반환)
  if (target.length === 0) return false
  // #으로 시작하는 대상 거부 (shell-quote 파서 차이 대응)
  if (target.startsWith('#')) return false
  return (
    !target.startsWith('!') &&  // 히스토리 확장 차단
    !target.startsWith('=') &&  // Zsh equals 확장 차단
    !target.includes('$') &&    // 변수 차단
    !target.includes('`') &&    // 명령 치환 차단
    !target.includes('*') &&    // 글로브 패턴 차단
    !target.includes('~') &&    // 틸드 확장 차단
    !target.includes('(') &&    // 프로세스 치환 차단
    !target.startsWith('&')     // 파일 디스크립터 차단
  )
}
```

### 3.7 명령 스펙 레지스트리

`src/utils/bash/registry.ts`는 명령어 스펙을 관리하는 레지스트리이다:

```typescript
// src/utils/bash/registry.ts:1-53
export type CommandSpec = {
  name: string
  description?: string
  subcommands?: CommandSpec[]
  args?: Argument | Argument[]
  options?: Option[]
}

export type Argument = {
  isDangerous?: boolean   // 위험한 인자인지
  isCommand?: boolean     // 래퍼 명령(timeout, sudo 등)인지
  isModule?: string | boolean  // python -m 같은 모듈 인자인지
  isScript?: boolean      // node script.js 같은 스크립트 파일인지
}
```

각 인자에 `isDangerous`, `isCommand`, `isScript` 등의 보안 메타데이터가 포함되어 있어, 명령어 수준에서 위험도를 판단할 수 있다.

---

## 4. 샌드박스 시스템

`src/utils/sandbox/sandbox-adapter.ts`는 `@anthropic-ai/sandbox-runtime` 패키지를 Claude CLI에 통합하는 어댑터 계층이다. OS 수준의 프로세스 격리를 통해 4번째 방어 계층을 제공한다.

### 4.1 샌드박스 설정 변환

Claude Code의 설정 형식을 `SandboxRuntimeConfig` 형식으로 변환한다:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:172-381
export function convertToSandboxRuntimeConfig(
  settings: SettingsJson,
): SandboxRuntimeConfig {
  // 네트워크 도메인 추출
  const allowedDomains: string[] = []
  const deniedDomains: string[] = []

  // 파일시스템 경로 추출
  const allowWrite: string[] = ['.', getClaudeTempDir()]
  const denyWrite: string[] = []
  const denyRead: string[] = []
  const allowRead: string[] = []
  // ...
}
```

### 4.2 파일시스템 접근 제어

#### 4.2.1 기본 쓰기 허용 경로
- 현재 작업 디렉토리 (`.`)
- Claude 임시 디렉토리 (`/tmp/claude-{uid}/`)

#### 4.2.2 기본 쓰기 거부 경로

설정 파일은 항상 쓰기 거부되어 샌드박스 탈출을 방지한다:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:232-244
// 설정 파일에 대한 쓰기를 항상 거부하여 샌드박스 탈출 방지
const settingsPaths = SETTING_SOURCES.map(source =>
  getSettingsFilePathForSource(source),
).filter((p): p is string => p !== undefined)
denyWrite.push(...settingsPaths)
denyWrite.push(getManagedSettingsDropInDir())

// 현재 디렉토리가 변경된 경우 해당 디렉토리의 설정도 차단
if (cwd !== originalCwd) {
  denyWrite.push(resolve(cwd, '.claude', 'settings.json'))
  denyWrite.push(resolve(cwd, '.claude', 'settings.local.json'))
}
```

#### 4.2.3 .claude/skills 보호

```typescript
// src/utils/sandbox/sandbox-adapter.ts:250-255
// .claude/skills은 commands/agents와 같은 권한 수준이므로 동일 보호 필요
denyWrite.push(resolve(originalCwd, '.claude', 'skills'))
```

#### 4.2.4 Bare Git Repository 공격 방어

```typescript
// src/utils/sandbox/sandbox-adapter.ts:259-280
// Git의 is_git_directory()는 HEAD + objects/ + refs/가 있으면 bare repo로 인식
// 공격자가 이 파일을 심어두고 core.fsmonitor를 설정하면 샌드박스 탈출 가능
const bareGitRepoFiles = ['HEAD', 'objects', 'refs', 'hooks', 'config']
for (const dir of cwd === originalCwd ? [originalCwd] : [originalCwd, cwd]) {
  for (const gitFile of bareGitRepoFiles) {
    const p = resolve(dir, gitFile)
    try {
      statSync(p)
      denyWrite.push(p)  // 존재하면 읽기 전용으로 바인드 마운트
    } catch {
      bareGitRepoScrubPaths.push(p)  // 없으면 명령 실행 후 제거
    }
  }
}
```

### 4.3 네트워크 접근 제어

```typescript
// src/utils/sandbox/sandbox-adapter.ts:359-381
return {
  network: {
    allowedDomains,
    deniedDomains,
    allowUnixSockets: settings.sandbox?.network?.allowUnixSockets,
    allowAllUnixSockets: settings.sandbox?.network?.allowAllUnixSockets,
    allowLocalBinding: settings.sandbox?.network?.allowLocalBinding,
    httpProxyPort: settings.sandbox?.network?.httpProxyPort,
    socksProxyPort: settings.sandbox?.network?.socksProxyPort,
  },
  filesystem: { denyRead, allowRead, allowWrite, denyWrite },
  ignoreViolations: settings.sandbox?.ignoreViolations,
  enableWeakerNestedSandbox: settings.sandbox?.enableWeakerNestedSandbox,
  enableWeakerNetworkIsolation: settings.sandbox?.enableWeakerNetworkIsolation,
}
```

### 4.4 경로 패턴 해석

Claude Code는 두 가지 경로 해석 규칙을 사용한다:

**권한 규칙 경로 (`resolvePathPatternForSandbox`)**:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:99-119
// //path -> 절대 경로 (/path)
// /path  -> 설정 파일 디렉토리 기준 상대 경로
// ~/path -> 패스스루 (sandbox-runtime이 처리)
// ./path -> 패스스루
```

**샌드박스 파일시스템 경로 (`resolveSandboxFilesystemPath`)**:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:138-146
// /path  -> 절대 경로 (그대로 사용)
// ~/path -> 홈 디렉토리로 확장
// ./path -> 설정 파일 디렉토리 기준 상대 경로
// //path -> /path (레거시 호환)
```

### 4.5 관리자 도메인 전용 모드

```typescript
// src/utils/sandbox/sandbox-adapter.ts:152-157
export function shouldAllowManagedSandboxDomainsOnly(): boolean {
  return (
    getSettingsForSource('policySettings')?.sandbox?.network
      ?.allowManagedDomainsOnly === true
  )
}
```

조직 관리자가 `allowManagedDomainsOnly`를 활성화하면 정책 설정의 도메인만 허용되어 사용자가 네트워크 접근 범위를 확장할 수 없다.

---

## 5. SSRF 방어

`src/utils/hooks/ssrfGuard.ts`는 HTTP 훅이 내부 인프라에 접근하는 것을 방지하는 SSRF(Server-Side Request Forgery) 가드이다.

### 5.1 차단 IPv4 범위

```typescript
// src/utils/hooks/ssrfGuard.ts:55-86
function isBlockedV4(address: string): boolean {
  const parts = address.split('.').map(Number)
  const [a, b] = parts

  // 루프백은 명시적으로 허용 (로컬 개발 훅)
  if (a === 127) return false

  if (a === 0) return true       // 0.0.0.0/8 - "this" 네트워크
  if (a === 10) return true      // 10.0.0.0/8 - 사설 네트워크
  if (a === 169 && b === 254) return true  // 169.254.0.0/16 - 링크 로컬 (클라우드 메타데이터)
  if (a === 172 && b >= 16 && b <= 31) return true  // 172.16.0.0/12 - 사설 네트워크
  if (a === 100 && b >= 64 && b <= 127) return true  // 100.64.0.0/10 - CGNAT
  if (a === 192 && b === 168) return true  // 192.168.0.0/16 - 사설 네트워크
  return false
}
```

특히 `169.254.169.254`는 AWS/GCP/Azure 등 클라우드 메타데이터 엔드포인트 주소로, 이를 통해 인스턴스 자격 증명을 탈취할 수 있다. `100.64.0.0/10` 범위도 차단되며, 이는 Alibaba Cloud가 `100.100.100.200`을 메타데이터 엔드포인트로 사용하기 때문이다.

### 5.2 차단 IPv6 범위

```typescript
// src/utils/hooks/ssrfGuard.ts:88-125
function isBlockedV6(address: string): boolean {
  if (lower === '::1') return false    // 루프백 허용
  if (lower === '::') return true      // 미지정 주소

  // IPv4-mapped IPv6 검사 (::ffff:a9fe:a9fe = 169.254.169.254)
  const mappedV4 = extractMappedIPv4(lower)
  if (mappedV4 !== null) return isBlockedV4(mappedV4)

  // fc00::/7 - 유니크 로컬 주소
  if (lower.startsWith('fc') || lower.startsWith('fd')) return true

  // fe80::/10 - 링크 로컬
  if (firstHextet >= 'fe80' && firstHextet <= 'febf') return true
  return false
}
```

#### 5.2.1 IPv4-mapped IPv6 우회 방지

```typescript
// src/utils/hooks/ssrfGuard.ts:187-204
function extractMappedIPv4(addr: string): string | null {
  const g = expandIPv6Groups(addr)
  if (!g) return null
  // IPv4-mapped: 처음 80비트 0, 다음 16비트 ffff, 마지막 32비트 = IPv4
  if (g[0] === 0 && g[1] === 0 && g[2] === 0 && g[3] === 0 &&
      g[4] === 0 && g[5] === 0xffff) {
    const hi = g[6]!
    const lo = g[7]!
    return `${hi >> 8}.${hi & 0xff}.${lo >> 8}.${lo & 0xff}`
  }
  return null
}
```

`::ffff:a9fe:a9fe`(16진수)는 `169.254.169.254`와 동일한 주소이다. 이러한 16진수 표현의 IPv4-mapped IPv6 주소를 정확하게 파싱하여 IPv4 차단 규칙을 적용한다.

### 5.3 DNS 검증 통합

```typescript
// src/utils/hooks/ssrfGuard.ts:216-283
export function ssrfGuardedLookup(
  hostname: string,
  options: object,
  callback: (...) => void,
): void {
  // IP 리터럴인 경우 직접 검증
  const ipVersion = isIP(hostname)
  if (ipVersion !== 0) {
    if (isBlockedAddress(hostname)) {
      callback(ssrfError(hostname, hostname), '')
      return
    }
    // ...
  }

  // 호스트명인 경우 DNS 조회 후 모든 해석 결과 검증
  dnsLookup(hostname, { all: true }, (err, addresses) => {
    for (const { address } of addresses) {
      if (isBlockedAddress(address)) {
        callback(ssrfError(hostname, address), '')
        return
      }
    }
    // ...
  })
}
```

이 함수는 axios의 `lookup` 옵션으로 사용되어 **검증된 IP가 실제 연결에 사용되는 IP와 동일**함을 보장한다. DNS 검증과 연결 사이에 DNS 리바인딩 윈도우가 없다.

루프백 주소(`127.0.0.0/8`, `::1`)는 명시적으로 허용된다. 로컬 개발 정책 서버가 HTTP 훅의 주요 사용 사례이기 때문이다.

---

## 6. 보안 저장소

`src/utils/secureStorage/`는 자격 증명(OAuth 토큰, API 키)을 안전하게 저장하는 계층화된 저장소 시스템이다.

### 6.1 플랫폼별 저장소 선택

```typescript
// src/utils/secureStorage/index.ts:9-17
export function getSecureStorage(): SecureStorage {
  if (process.platform === 'darwin') {
    return createFallbackStorage(macOsKeychainStorage, plainTextStorage)
  }
  // TODO: Linux용 libsecret 지원 예정
  return plainTextStorage
}
```

macOS에서는 Keychain을 기본 저장소로 사용하고, 실패 시 평문 저장소로 폴백한다. Linux에서는 현재 평문 저장소만 지원된다.

### 6.2 macOS Keychain 저장소

`src/utils/secureStorage/macOsKeychainStorage.ts`는 macOS Keychain을 활용한다.

#### 6.2.1 4096바이트 stdin 제한

```typescript
// src/utils/secureStorage/macOsKeychainStorage.ts:17-24
// `security -i`는 4096바이트 fgets() 버퍼를 사용한다.
// 이를 초과하면 명령이 잘려서 이전 키체인 항목이 유효한 것처럼 남아 있게 된다.
const SECURITY_STDIN_LINE_LIMIT = 4096 - 64  // 64바이트 여유분
```

#### 6.2.2 16진수 인코딩으로 프로세스 모니터 우회

```typescript
// src/utils/secureStorage/macOsKeychainStorage.ts:107-146
const hexValue = Buffer.from(jsonString, 'utf-8').toString('hex')

// stdin 사용을 선호하여 CrowdStrike 등 프로세스 모니터에 페이로드 노출 방지
const command = `add-generic-password -U -a "${username}" -s "${storageServiceName}" -X "${hexValue}"\n`

if (command.length <= SECURITY_STDIN_LINE_LIMIT) {
  result = execaSync('security', ['-i'], {
    input: command,
    stdio: ['pipe', 'pipe', 'pipe'],
    reject: false,
  })
} else {
  // stdin 제한 초과 시 argv로 폴백
  // argv의 16진수는 일반 텍스트 grep 규칙을 회피
  result = execaSync('security', [
    'add-generic-password', '-U', '-a', username,
    '-s', storageServiceName, '-X', hexValue,
  ], { stdio: ['ignore', 'pipe', 'pipe'], reject: false })
}
```

INC-3028 대응으로 `security -i` (stdin) 사용을 선호한다. CrowdStrike 등의 프로세스 모니터가 argv에서 자격 증명을 볼 수 없도록 한다.

#### 6.2.3 Stale-While-Error 캐시 전략

```typescript
// src/utils/secureStorage/macOsKeychainStorage.ts:51-63
// 이전에 유효한 값이 있었고 갱신 실패 시, null 캐싱 대신 오래된 값 유지
// 단일 security 스폰 실패가 "로그인되지 않음"으로 전파되는 것을 방지
if (prev.data !== null) {
  logForDebugging('[keychain] read failed; serving stale cache', { level: 'warn' })
  keychainCacheState.cache = { data: prev.data, cachedAt: Date.now() }
  return prev.data
}
```

일시적 `security` 명령 실패가 모든 하위 시스템에 "로그인되지 않음"으로 전파되는 것을 방지한다. 명시적 무효화(`clearKeychainCache`)는 여전히 정상 동작한다.

#### 6.2.4 Keychain 잠금 감지

```typescript
// src/utils/secureStorage/macOsKeychainStorage.ts:210-231
export function isMacOsKeychainLocked(): boolean {
  // 종료 코드 36 = 키체인 잠김 (SSH 세션에서 자동 잠금 해제 안됨)
  const result = execaSync('security', ['show-keychain-info'], { ... })
  keychainLockedCache = result.exitCode === 36
}
```

프로세스 수명 동안 캐시되어 `security(1)`의 ~27ms 동기 서브프로세스 스폰이 반복되지 않도록 한다.

### 6.3 평문 저장소 폴백

```typescript
// src/utils/secureStorage/plainTextStorage.ts:44-62
update(data: SecureStorageData): { success: boolean; warning?: string } {
  try {
    writeFileSync_DEPRECATED(storagePath, jsonStringify(data), {
      encoding: 'utf8', flush: false,
    })
    chmodSync(storagePath, 0o600)  // 소유자만 읽기/쓰기
    return { success: true, warning: 'Warning: Storing credentials in plaintext.' }
  } catch {
    return { success: false }
  }
}
```

파일 권한을 `0o600`으로 설정하여 소유자만 접근할 수 있게 한다. 경고 메시지를 반환하여 사용자에게 평문 저장 사실을 알린다.

### 6.4 폴백 저장소 메커니즘

```typescript
// src/utils/secureStorage/fallbackStorage.ts:27-60
update(data: SecureStorageData): { success: boolean; warning?: string } {
  const primaryDataBefore = primary.read()
  const result = primary.update(data)

  if (result.success) {
    // Keychain으로 처음 마이그레이션 시 평문 저장소 삭제
    if (primaryDataBefore === null) {
      secondary.delete()
    }
    return result
  }

  const fallbackResult = secondary.update(data)
  if (fallbackResult.success) {
    // 기본 저장소의 오래된 항목이 새 데이터를 가리게 되므로 삭제
    if (primaryDataBefore !== null) {
      primary.delete()
    }
    return { success: true, warning: fallbackResult.warning }
  }
  return { success: false }
}
```

기본 저장소(Keychain) 쓰기 실패 시 보조 저장소(평문)에 저장하되, 기본 저장소의 오래된 항목이 새 데이터를 가리는 것을 방지하기 위해 기본 저장소 삭제를 시도한다. 이는 토큰 갱신 시 서버가 이미 폐기한 갱신 토큰이 읽히는 로그인 루프(#30337)를 방지한다.

### 6.5 Keychain 프리페치

`src/utils/secureStorage/keychainPrefetch.ts`는 시작 시 키체인 읽기를 병렬화한다:

```typescript
// src/utils/secureStorage/keychainPrefetch.ts:69-88
export function startKeychainPrefetch(): void {
  if (process.platform !== 'darwin' || prefetchPromise || isBareMode()) return

  // 두 서브프로세스를 즉시 실행 (논블로킹)
  // main.tsx 임포트와 병렬 실행
  const oauthSpawn = spawnSecurity(
    getMacOsKeychainStorageServiceName(CREDENTIALS_SERVICE_SUFFIX),
  )
  const legacySpawn = spawnSecurity(getMacOsKeychainStorageServiceName())

  prefetchPromise = Promise.all([oauthSpawn, legacySpawn]).then(([oauth, legacy]) => {
    if (!oauth.timedOut) primeKeychainCacheFromPrefetch(oauth.stdout)
    if (!legacy.timedOut) legacyApiKeyPrefetch = { stdout: legacy.stdout }
  })
}
```

macOS 시작 시 두 개의 키체인 읽기(OAuth 토큰 ~32ms + 레거시 API 키 ~33ms)를 순차적으로 수행하던 것을 병렬화하여 ~65ms의 시작 시간을 단축한다. 타임아웃된 프리페치는 캐시에 저장하지 않아 동기 읽기가 재시도할 수 있게 한다.

---

## 7. JWT/토큰 관리

`src/bridge/jwtUtils.ts`는 세션 토큰의 자동 갱신을 관리하는 스케줄러를 제공한다.

### 7.1 JWT 페이로드 디코딩

```typescript
// src/bridge/jwtUtils.ts:21-32
export function decodeJwtPayload(token: string): unknown | null {
  // sk-ant-si- 접두사 제거 (세션 인그레스 토큰)
  const jwt = token.startsWith('sk-ant-si-')
    ? token.slice('sk-ant-si-'.length)
    : token
  const parts = jwt.split('.')
  if (parts.length !== 3 || !parts[1]) return null
  try {
    return jsonParse(Buffer.from(parts[1], 'base64url').toString('utf8'))
  } catch { return null }
}
```

서명 검증 없이 페이로드만 디코딩한다. 이는 클라이언트 측에서 만료 시간을 확인하기 위한 용도이며, 보안 결정에는 사용되지 않는다. `sk-ant-si-` 접두사가 있는 세션 인그레스 토큰도 처리한다.

### 7.2 토큰 갱신 스케줄러

```typescript
// src/bridge/jwtUtils.ts:72-256
export function createTokenRefreshScheduler({
  getAccessToken,
  onRefresh,
  label,
  refreshBufferMs = TOKEN_REFRESH_BUFFER_MS,  // 5분 기본값
}: { ... }) {
  const timers = new Map<string, ReturnType<typeof setTimeout>>()
  const failureCounts = new Map<string, number>()
  const generations = new Map<string, number>()
  // ...
}
```

핵심 설계 원칙:

- **사전 갱신 버퍼**: 만료 5분 전에 갱신 시도 (`TOKEN_REFRESH_BUFFER_MS = 5 * 60 * 1000`)
- **폴백 갱신 간격**: JWT 만료 시간을 알 수 없는 경우 30분 간격 (`FALLBACK_REFRESH_INTERVAL_MS = 30 * 60 * 1000`)
- **최대 연속 실패**: 3회 연속 실패 시 갱신 중단 (`MAX_REFRESH_FAILURES = 3`)
- **재시도 지연**: 토큰 미가용 시 60초 후 재시도 (`REFRESH_RETRY_DELAY_MS = 60_000`)
- **세대 카운터**: 비동기 갱신 중 세션이 취소/재스케줄되면 무효화

```typescript
// src/bridge/jwtUtils.ts:165-207
async function doRefresh(sessionId: string, gen: number): Promise<void> {
  let oauthToken: string | undefined
  try {
    oauthToken = await getAccessToken()
  } catch (err) { ... }

  // 세대 검사: 갱신 중 세션이 취소/재스케줄되었으면 중단
  if (generations.get(sessionId) !== gen) {
    logForDebugging(`stale (gen ${gen} vs ${generations.get(sessionId)}), skipping`)
    return
  }

  // 연속 실패 카운팅 및 재시도
  if (!oauthToken) {
    const failures = (failureCounts.get(sessionId) ?? 0) + 1
    if (failures < MAX_REFRESH_FAILURES) {
      const retryTimer = setTimeout(doRefresh, REFRESH_RETRY_DELAY_MS, sessionId, gen)
      timers.set(sessionId, retryTimer)
    }
    return
  }

  onRefresh(sessionId, oauthToken)

  // 후속 갱신 스케줄 (장시간 세션 보호)
  const timer = setTimeout(doRefresh, FALLBACK_REFRESH_INTERVAL_MS, sessionId, gen)
  timers.set(sessionId, timer)
}
```

### 7.3 TTL 기반 스케줄링

```typescript
// src/bridge/jwtUtils.ts:147-163
function scheduleFromExpiresIn(sessionId: string, expiresInSeconds: number): void {
  // 최소 30초 바닥값 - refreshBufferMs가 expires_in을 초과하는 경우 타이트 루프 방지
  const delayMs = Math.max(expiresInSeconds * 1000 - refreshBufferMs, 30_000)
  const timer = setTimeout(doRefresh, delayMs, sessionId, gen)
  timers.set(sessionId, timer)
}
```

서버에서 직접 `expires_in`을 반환하는 경우 JWT 디코딩 없이 TTL로 스케줄링한다. 30초 최소값을 설정하여 빈번한 갱신 설정이나 서버의 짧은 만료 시간으로 인한 타이트 루프를 방지한다.

---

## 8. 읽기 전용 명령 검증

`src/utils/shell/readOnlyCommandValidation.ts`는 사용자 승인 없이 실행할 수 있는 안전한 읽기 전용 명령의 화이트리스트를 관리한다.

### 8.1 Git 읽기 전용 명령 화이트리스트

```typescript
// src/utils/shell/readOnlyCommandValidation.ts:107-400+
export const GIT_READ_ONLY_COMMANDS: Record<string, ExternalCommandConfig> = {
  'git diff': { safeFlags: { '--cached': 'none', '--staged': 'none', ... } },
  'git log': { safeFlags: { '--oneline': 'none', '--graph': 'none', ... } },
  'git show': { safeFlags: { ... } },
  'git shortlog': { safeFlags: { ... } },
  'git reflog': { safeFlags: { ... }, additionalCommandIsDangerousCallback: ... },
  'git stash list': { safeFlags: { ... } },
  'git ls-remote': { safeFlags: { ... } },
  'git status': { safeFlags: { ... } },
  'git blame': { safeFlags: { ... } },
  // ... 추가 명령
}
```

각 명령에 대해 허용되는 안전 플래그가 명시적으로 정의되어 있다.

#### 8.1.1 git diff -S/-G 플래그 보안

```typescript
// src/utils/shell/readOnlyCommandValidation.ts:162-172
// 이전에 -S/-G가 'none'(인자 없음)으로 설정되어 파서 차이가 발생:
// `git diff -S -- --output=/tmp/pwned`
//   검증기: -S는 인자 없음 -> 1 토큰 전진 -> -- 에서 중단 -> --output 미검증
//   git: -S는 인자 필요 -> '--'를 pickaxe 문자열로 소비 -> --output 파싱 -> 임의 파일 쓰기
'-S': 'string',  // 수정: 필수 문자열 인자로 올바르게 선언
'-G': 'string',
'-O': 'string',
```

이 주석은 이전 보안 취약점의 구체적 사례를 설명한다. git의 `-S` 플래그는 필수 인자를 받지만, 검증기가 이를 인자 없음으로 처리하면 `--` 종료 표시 이후의 `--output` 플래그가 검증을 통과하여 임의 파일 쓰기가 가능했다.

#### 8.1.2 git reflog 쓰기 명령 차단

```typescript
// src/utils/shell/readOnlyCommandValidation.ts:283-303
'git reflog': {
  safeFlags: { ... },
  additionalCommandIsDangerousCallback: (_rawCommand, args) => {
    const DANGEROUS_SUBCOMMANDS = new Set(['expire', 'delete', 'exists'])
    for (const token of args) {
      if (!token || token.startsWith('-')) continue
      if (DANGEROUS_SUBCOMMANDS.has(token)) return true  // 위험
      return false  // 첫 위치 인자가 안전 (show/HEAD/ref)
    }
    return false  // 위치 인자 없음 = 'git reflog' = 안전
  },
},
```

#### 8.1.3 git ls-remote --server-option 차단

```typescript
// src/utils/shell/readOnlyCommandValidation.ts:332-339
// --server-option은 임의 문자열을 원격 git 서버에 전송한다.
// 읽기 전용 명령에서 네트워크 쓰기 프리미티브를 제공하게 된다.
// --server-option="sensitive-data"로 origin이 가리키는 곳으로 데이터 유출 가능.
```

### 8.2 UNC 경로 검증

```typescript
// src/utils/shell/readOnlyCommandValidation.ts (모듈 수준)
// containsVulnerableUncPath: 자격 증명 유출 방지를 위한 UNC 경로 탐지
```

Windows에서 `\\attacker.com\share\file` 형태의 UNC 경로는 NTLM 해시를 원격 서버에 전송할 수 있다. 이 함수는 모든 경로에서 이러한 취약 UNC 경로 패턴을 탐지한다.

### 8.3 플래그 인자 타입 시스템

```typescript
// src/utils/shell/readOnlyCommandValidation.ts:18-24
export type FlagArgType =
  | 'none'    // 인자 없음 (--color, -n)
  | 'number'  // 정수 인자 (--context=3)
  | 'string'  // 문자열 인자 (--relative=path)
  | 'char'    // 단일 문자 (구분자)
  | '{}'      // 리터럴 "{}" 전용
  | 'EOF'     // 리터럴 "EOF" 전용
```

각 플래그가 받는 인자의 타입을 엄격하게 정의하여 파서 차이를 방지한다. `'{}'`와 `'EOF'`는 특정 리터럴 값만 허용하는 극도로 제한적인 타입이다.

---

## 9. Swarm 권한 동기화

Claude Code는 다중 에이전트(Swarm) 환경을 지원하며, 리더-워커 간 권한 동기화 메커니즘이 있다.

### 9.1 bubble 권한 모드

`bubble` 모드는 Swarm 워커 에이전트를 위한 내부 전용 모드이다:

```typescript
// src/types/permissions.ts:28
export type InternalPermissionMode = ExternalPermissionMode | 'auto' | 'bubble'
```

`bubble` 모드의 워커는 자체적으로 권한 결정을 하지 않고, 리더 에이전트에게 권한 요청을 "버블링"한다.

### 9.2 매일박스 기반 동기화

`src/utils/permissions/classifierDecision.ts`에서 Swarm 조정 도구는 허용 목록에 포함된다:

```typescript
// src/utils/permissions/classifierDecision.ts:78-80
// Swarm 조정 (내부 매일박스/팀 상태만 -- 팀원은 자체 권한 검사가 있어 실제 보안 우회 없음)
TEAM_CREATE_TOOL_NAME,
```

팀 생성 도구는 분류기의 자동 승인 대상이다. 워커 에이전트는 자체 권한 검사를 수행하므로, 조정 도구 자체는 보안 우회를 구성하지 않는다.

### 9.3 Swarm 파일시스템 경로

```typescript
// src/utils/permissions/filesystem.ts:1727-1743
// Tasks 디렉토리 (~/.claude/tasks/) for swarm 작업 조정
const tasksDir = join(getClaudeConfigHomeDir(), 'tasks') + sep

// Teams 디렉토리 (~/.claude/teams/) for swarm 조정
const teamsReadDir = join(getClaudeConfigHomeDir(), 'teams') + sep
```

Swarm 조정을 위한 `~/.claude/tasks/`와 `~/.claude/teams/` 디렉토리는 내부 편집/읽기 가능 경로로 등록되어 별도 권한 승인 없이 접근할 수 있다.

---

## 10. 발견된 보안 고려사항

### 10.1 강점

1. **심층 방어 (Defense in Depth)**: 4단계 독립적 보안 계층이 상호 보완하여 단일 계층 우회 시에도 보호를 유지한다.

2. **정밀한 파서 차이 방어**: shell-quote 라이브러리의 알려진 버그(작은따옴표 백슬래시, HackerOne #3482049 등)에 대한 명시적 방어 코드가 구현되어 있다.

3. **TOCTOU 방지**: 셸 확장 구문(`$`, `%`, `~user`, `=cmd`)을 경로에서 원천 차단하여 검증-실행 시간 차이를 악용한 공격을 방지한다.

4. **IPv4-mapped IPv6 우회 방지**: SSRF 가드에서 `::ffff:a9fe:a9fe`와 같은 16진수 표현의 IPv4-mapped 주소를 정확히 파싱한다.

5. **랜덤 솔트 플레이스홀더**: 파싱 시 사용되는 모든 플레이스홀더에 `randomBytes(8).toString('hex')` 솔트를 추가하여 주입 공격을 방지한다.

6. **대소문자 정규화**: macOS/Windows의 대소문자 무시 파일시스템에서의 우회를 `normalizeCaseForComparison()`로 차단한다.

7. **Windows 경로 패턴 탐지**: ADS(Alternate Data Streams), 8.3 단축 이름, 장경로 접두사, 후행 점/공백, DOS 장치 이름 등 Windows 고유의 경로 우회 패턴을 포괄적으로 탐지한다.

8. **프로세스 모니터 대응**: macOS Keychain 접근 시 stdin을 통해 자격 증명을 전달하여 CrowdStrike 등의 프로세스 모니터 노출을 방지한다.

9. **Bare Git Repository 공격 방어**: 공격자가 CWD에 HEAD/objects/refs를 심어 Git이 bare repo로 인식하게 하는 샌드박스 탈출 공격을 방어한다.

10. **세대 카운터 기반 토큰 갱신**: JWT 갱신 스케줄러에서 비동기 작업의 경쟁 조건을 세대 카운터로 방지한다.

### 10.2 잠재적 위험 요소 및 고려사항

1. **Linux 보안 저장소 부재**: 현재 Linux에서는 평문 저장소만 지원된다(`// TODO: add libsecret support for Linux`). 파일 권한 `0o600`으로 보호되지만, 같은 사용자의 다른 프로세스나 루트 접근 시 자격 증명이 노출될 수 있다.

2. **bypassPermissions 모드의 위험성**: `bypassPermissions` 모드는 모든 권한 검사를 우회하며, UI에서 `error` 색상으로 표시된다. 킬스위치(`bypassPermissionsKillswitch.ts`)가 존재하지만, 원격 Statsig 게이트에 의존한다.

3. **tree-sitter 가용성 의존**: tree-sitter 네이티브 모듈 로드 실패 시 shell-quote 폴백을 사용한다. shell-quote는 알려진 파서 차이가 있으며, 이에 대한 방어 코드가 존재하지만 tree-sitter만큼의 정확성을 보장하지 못한다.

4. **프록시 환경에서의 SSRF 가드 우회**: 전역 프록시나 샌드박스 네트워크 프록시 사용 시 프록시가 DNS 해석을 수행하므로 SSRF 가드가 우회된다. 프록시는 자체 도메인 허용목록을 적용해야 한다.

5. **Heredoc 파서의 복잡성**: heredoc 추출기는 600줄 이상의 복잡한 상태 머신으로, 백틱 명령 치환, `$'...'`/`$"..."` 구문, 다중 heredoc 시나리오 등에서 제한이 있다. 추출 실패 시 안전하게 전체 명령을 단일 단위로 처리하지만, 이는 사용자 경험에 영향을 줄 수 있다.

6. **Keychain stdin 버퍼 오버플로**: 4096바이트 제한은 자격 증명 데이터가 커질수록 argv 폴백이 발생하여 프로세스 모니터 우회 효과가 감소한다. 데이터가 매우 커지면 `SECURITY_STDIN_LINE_LIMIT` 초과가 빈번해질 수 있다.

7. **Stale-While-Error의 토큰 갱신 지연**: 키체인 읽기 실패 시 오래된 캐시를 제공하는 전략은 갱신된 토큰이 즉시 반영되지 않을 수 있다. 그러나 이는 "로그인되지 않음" 오류 전파보다는 안전한 선택이다.

8. **관리자 정책 의존성**: `allowManagedPermissionRulesOnly`와 `allowManagedDomainsOnly`는 강력한 제어이지만, 정책 설정 배포(MDM)에 의존한다. MDM이 구성되지 않은 환경에서는 사용자가 권한을 자유롭게 확장할 수 있다.

---

## 부록: 보안 관련 파일 인덱스

| 파일 경로 | 핵심 기능 |
|-----------|-----------|
| `src/utils/permissions/PermissionMode.ts` | 7가지 권한 모드 정의 및 구성 |
| `src/utils/permissions/dangerousPatterns.ts` | 위험 패턴 목록 (인터프리터, 셸, 네트워크) |
| `src/utils/permissions/pathValidation.ts` | 파일 경로 안전성 검증 (5단계) |
| `src/utils/permissions/filesystem.ts` | 보호 파일/디렉토리, 경로 안전성 검사 |
| `src/utils/permissions/permissions.ts` | 권한 확인 및 규칙 매칭 엔진 |
| `src/utils/permissions/permissionsLoader.ts` | 6단계 규칙 소스 로딩 |
| `src/utils/permissions/shellRuleMatching.ts` | 셸 명령 규칙 매칭 (정확, 접두사, 와일드카드) |
| `src/utils/permissions/yoloClassifier.ts` | Auto 모드 분류기 |
| `src/utils/bash/parser.ts` | tree-sitter 기반 Bash 파싱 |
| `src/utils/bash/treeSitterAnalysis.ts` | AST 기반 보안 분석 |
| `src/utils/bash/heredoc.ts` | Heredoc 추출/복원 (600줄+) |
| `src/utils/bash/shellQuote.ts` | shell-quote 폴백 및 버그 방어 |
| `src/utils/bash/commands.ts` | 명령 분할, 리다이렉트 추출, 플레이스홀더 |
| `src/utils/bash/registry.ts` | 명령 스펙 레지스트리 |
| `src/utils/sandbox/sandbox-adapter.ts` | 샌드박스 런타임 어댑터 |
| `src/utils/hooks/ssrfGuard.ts` | SSRF 방어 (IPv4/IPv6/DNS) |
| `src/utils/secureStorage/index.ts` | 보안 저장소 팩토리 |
| `src/utils/secureStorage/macOsKeychainStorage.ts` | macOS Keychain 구현 |
| `src/utils/secureStorage/plainTextStorage.ts` | 평문 폴백 (0o600) |
| `src/utils/secureStorage/fallbackStorage.ts` | 계층화 폴백 메커니즘 |
| `src/utils/secureStorage/keychainPrefetch.ts` | 키체인 병렬 프리페치 |
| `src/utils/shell/readOnlyCommandValidation.ts` | 읽기 전용 명령 화이트리스트 |
| `src/bridge/jwtUtils.ts` | JWT 디코딩 및 토큰 갱신 스케줄러 |
| `src/types/permissions.ts` | 권한 타입 정의 |
| `src/utils/permissions/bypassPermissionsKillswitch.ts` | 우회 모드 비활성화 킬스위치 |
| `src/utils/swarm/leaderPermissionBridge.ts` | 리더-워커 권한 브릿지 |
| `src/utils/swarm/permissionSync.ts` | Swarm 권한 동기화 및 매일박스 프로토콜 |

---

## 11. 샌드박스 구현 상세

섹션 4에서 개요를 다루었다. 이 섹션에서는 `src/utils/sandbox/sandbox-adapter.ts`의 구현 세부사항을 심층 분석한다.

### 11.1 파일시스템 접근 제어 규칙

샌드박스 어댑터는 네 가지 카테고리의 파일시스템 접근 제어를 구성한다:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:225-228
const allowWrite: string[] = ['.', getClaudeTempDir()]
const denyWrite: string[] = []
const denyRead: string[] = []
const allowRead: string[] = []
```

**기본 쓰기 허용 경로**:
- `.` (현재 작업 디렉토리) -- 명령 실행의 기본 출력 대상
- `getClaudeTempDir()` -- Shell.ts cwd 추적 파일 등 내부 임시 파일 용도

**기본 쓰기 거부 경로** (샌드박스 탈출 방지):

```typescript
// src/utils/sandbox/sandbox-adapter.ts:232-255
// 모든 설정 소스의 settings.json 파일을 쓰기 거부
const settingsPaths = SETTING_SOURCES.map(source =>
  getSettingsFilePathForSource(source),
).filter((p): p is string => p !== undefined)
denyWrite.push(...settingsPaths)
denyWrite.push(getManagedSettingsDropInDir())

// cwd가 변경된 경우 해당 디렉토리의 설정 파일도 차단
if (cwd !== originalCwd) {
  denyWrite.push(resolve(cwd, '.claude', 'settings.json'))
  denyWrite.push(resolve(cwd, '.claude', 'settings.local.json'))
}

// .claude/skills 보호 - commands/agents와 동일 권한 수준
denyWrite.push(resolve(originalCwd, '.claude', 'skills'))
if (cwd !== originalCwd) {
  denyWrite.push(resolve(cwd, '.claude', 'skills'))
}
```

`.claude/skills`를 보호하는 이유는 sandbox-runtime의 `getDangerousDirectories()`가 `.claude/commands`와 `.claude/agents`는 보호하지만 `.claude/skills`는 보호하지 않기 때문이다. Skills는 자동 검색되고 자동 로드되며 전체 Claude 기능을 사용할 수 있으므로 동일 수준의 OS 레벨 샌드박스 보호가 필요하다.

**추가 디렉토리 허용**:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:295-299
// --add-dir CLI 플래그 또는 /add-dir 명령으로 추가된 디렉토리
const additionalDirs = new Set([
  ...(settings.permissions?.additionalDirectories || []),
  ...getAdditionalDirectoriesForClaudeMd(),
])
allowWrite.push(...additionalDirs)
```

**Git Worktree 지원**:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:286-289
// Worktree 환경에서 메인 리포지토리의 .git 디렉토리에 대한 쓰기 접근 허용
// (index.lock 등에 필요)
if (worktreeMainRepoPath && worktreeMainRepoPath !== cwd) {
  allowWrite.push(worktreeMainRepoPath)
}
```

Worktree 감지 로직은 초기화 시 한 번 실행되어 세션 동안 캐시된다:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:422-445
async function detectWorktreeMainRepoPath(cwd: string): Promise<string | null> {
  const gitPath = join(cwd, '.git')
  try {
    const gitContent = await readFile(gitPath, { encoding: 'utf8' })
    const gitdirMatch = gitContent.match(/^gitdir:\s*(.+)$/m)
    if (!gitdirMatch?.[1]) return null
    const gitdir = resolve(cwd, gitdirMatch[1].trim())
    // gitdir 형식: /path/to/main/repo/.git/worktrees/worktree-name
    const marker = `${sep}.git${sep}worktrees${sep}`
    const markerIndex = gitdir.lastIndexOf(marker)
    if (markerIndex > 0) {
      return gitdir.substring(0, markerIndex)
    }
    return null
  } catch {
    return null
  }
}
```

### 11.2 Bare Git Repository 공격 방어 상세

이 방어는 `anthropics/claude-code#29316`에서 보고된 심각한 샌드박스 탈출 취약점에 대응한다.

**공격 시나리오**: Git의 `is_git_directory()` 함수는 디렉토리에 `HEAD`, `objects/`, `refs/`가 존재하면 해당 디렉토리를 bare repository로 인식한다. 공격자가 이 파일들을 CWD에 심고 `config` 파일에 `core.fsmonitor`를 설정하면, Claude의 샌드박스 밖에서 실행되는 git 명령이 임의 코드를 실행할 수 있다.

**2단계 방어 전략**:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:267-280
bareGitRepoScrubPaths.length = 0
const bareGitRepoFiles = ['HEAD', 'objects', 'refs', 'hooks', 'config']
for (const dir of cwd === originalCwd ? [originalCwd] : [originalCwd, cwd]) {
  for (const gitFile of bareGitRepoFiles) {
    const p = resolve(dir, gitFile)
    try {
      statSync(p)         // 파일이 존재하면
      denyWrite.push(p)   // → 읽기 전용 바인드 마운트 (변조 방지)
    } catch {
      bareGitRepoScrubPaths.push(p) // 파일이 없으면 → 명령 후 스크럽 대상
    }
  }
}
```

**왜 무조건 거부하지 않는가**: 존재하지 않는 경로를 `denyWrite`에 추가하면 sandbox-runtime이 `/dev/null`을 해당 경로에 마운트하게 되어, (a) 호스트에 0바이트 `HEAD` 스텁이 남고, (b) bwrap 내에서 `git log HEAD`가 "ambiguous argument" 오류를 발생시킨다.

**명령 실행 후 스크럽**:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:404-414
function scrubBareGitRepoFiles(): void {
  for (const p of bareGitRepoScrubPaths) {
    try {
      rmSync(p, { recursive: true })
      logForDebugging(`[Sandbox] scrubbed planted bare-repo file: ${p}`)
    } catch {
      // ENOENT는 예상되는 일반적 경우 — 아무것도 심어지지 않았음
    }
  }
}
```

이 스크럽은 `SandboxManager.cleanupAfterCommand()`에서 호출된다:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:963-966
cleanupAfterCommand: (): void => {
  BaseSandboxManager.cleanupAfterCommand()
  scrubBareGitRepoFiles()
},
```

### 11.3 네트워크 접근 제어

네트워크 도메인은 WebFetch 도구의 권한 규칙에서 추출된다:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:201-209
for (const ruleString of permissions.allow || []) {
  const rule = permissionRuleValueFromString(ruleString)
  if (
    rule.toolName === WEB_FETCH_TOOL_NAME &&
    rule.ruleContent?.startsWith('domain:')
  ) {
    allowedDomains.push(rule.ruleContent.substring('domain:'.length))
  }
}
```

**관리자 도메인 전용 모드**가 활성화되면 정책 설정의 도메인만 사용된다:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:182-210
if (shouldAllowManagedSandboxDomainsOnly()) {
  const policySettings = getSettingsForSource('policySettings')
  for (const domain of policySettings?.sandbox?.network?.allowedDomains || []) {
    allowedDomains.push(domain)
  }
  // 정책 설정의 WebFetch 규칙만 사용
} else {
  // 모든 설정 소스의 도메인 병합
}
```

네트워크 구성은 프록시 포트, Unix 소켓, 로컬 바인딩 등 세밀한 제어를 포함한다:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:359-368
network: {
  allowedDomains,
  deniedDomains,
  allowUnixSockets: settings.sandbox?.network?.allowUnixSockets,
  allowAllUnixSockets: settings.sandbox?.network?.allowAllUnixSockets,
  allowLocalBinding: settings.sandbox?.network?.allowLocalBinding,
  httpProxyPort: settings.sandbox?.network?.httpProxyPort,
  socksProxyPort: settings.sandbox?.network?.socksProxyPort,
},
```

### 11.4 경로 패턴 해석 상세

Claude Code는 두 가지 서로 다른 경로 해석 규칙을 사용하며, 이를 혼동하면 보안 취약점이 발생할 수 있다.

**권한 규칙 경로** (`resolvePathPatternForSandbox`) -- Edit/Read 규칙에 사용:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:99-119
export function resolvePathPatternForSandbox(
  pattern: string,
  source: SettingSource,
): string {
  // // 접두사 -> 파일시스템 루트로부터의 절대 경로
  if (pattern.startsWith('//')) {
    return pattern.slice(1) // "//.aws/**" → "/.aws/**"
  }
  // / 접두사 -> 설정 파일 디렉토리 기준 상대 경로
  if (pattern.startsWith('/') && !pattern.startsWith('//')) {
    const root = getSettingsRootPathForSource(source)
    return resolve(root, pattern.slice(1))
  }
  // 그 외 (~/path, ./path) -> sandbox-runtime이 처리
  return pattern
}
```

**샌드박스 파일시스템 경로** (`resolveSandboxFilesystemPath`) -- `sandbox.filesystem.*` 설정에 사용:

```typescript
// src/utils/sandbox/sandbox-adapter.ts:138-146
export function resolveSandboxFilesystemPath(
  pattern: string,
  source: SettingSource,
): string {
  // // 접두사 -> 레거시 호환 (//Users/foo -> /Users/foo)
  if (pattern.startsWith('//')) return pattern.slice(1)
  // expandPath: ~ 확장 + 상대 경로 해석
  return expandPath(pattern, getSettingsRootPathForSource(source))
}
```

이 분리는 `#30067` 이슈 수정에서 도입되었다. `resolvePathPatternForSandbox`는 `/Users/foo/.cargo`를 설정 파일 기준 상대 경로로 처리하지만, 사용자는 `sandbox.filesystem.allowWrite`에서 절대 경로로 동작할 것을 기대한다.

### 11.5 설정 변경 동적 반영

```typescript
// src/utils/sandbox/sandbox-adapter.ts:776-781
settingsSubscriptionCleanup = settingsChangeDetector.subscribe(() => {
  const settings = getSettings_DEPRECATED()
  const newConfig = convertToSandboxRuntimeConfig(settings)
  BaseSandboxManager.updateConfig(newConfig)
  logForDebugging('Sandbox configuration updated from settings change')
})
```

설정 변경 감지기를 구독하여 런타임 중 설정이 변경되면 샌드박스 구성을 즉시 업데이트한다.

### 11.6 플랫폼 및 의존성 검사

```typescript
// src/utils/sandbox/sandbox-adapter.ts:532-547
function isSandboxingEnabled(): boolean {
  if (!isSupportedPlatform()) return false          // macOS, Linux, WSL2 지원
  if (checkDependencies().errors.length > 0) return false  // 의존성 검사
  if (!isPlatformInEnabledList()) return false       // enabledPlatforms 제한
  return getSandboxEnabledSetting()
}
```

`enabledPlatforms` 설정은 NVIDIA 엔터프라이즈 배포를 위해 추가된 비공개 설정으로, macOS에서만 샌드박스를 활성화하고 Linux/WSL에서는 비활성화할 수 있다.

**사용자에게 샌드박스 비가용 사유 통보** (`#34044` 수정):

```typescript
// src/utils/sandbox/sandbox-adapter.ts:562-592
function getSandboxUnavailableReason(): string | undefined {
  if (!getSandboxEnabledSetting()) return undefined  // 미설정이면 무시
  if (!isSupportedPlatform()) {
    return `sandbox.enabled is set but ${platform} is not supported`
  }
  if (!isPlatformInEnabledList()) {
    return `sandbox.enabled is set but ${getPlatform()} is not in sandbox.enabledPlatforms`
  }
  const deps = checkDependencies()
  if (deps.errors.length > 0) {
    return `sandbox.enabled is set but dependencies are missing: ${deps.errors.join(', ')}`
  }
  return undefined
}
```

이전에는 `isSandboxingEnabled()`가 의존성 누락 시 조용히 `false`를 반환하여, 사용자가 `allowedDomains`를 설정하고 네트워크 제한이 적용된다고 믿었지만 실제로는 적용되지 않는 보안 사각지대가 존재했다.

### 11.7 경로 검증과 샌드박스 쓰기 허용목록 통합

`src/utils/permissions/pathValidation.ts`의 `isPathInSandboxWriteAllowlist`는 샌드박스의 쓰기 허용목록을 경로 검증에 통합한다:

```typescript
// src/utils/permissions/pathValidation.ts:101-123
export function isPathInSandboxWriteAllowlist(resolvedPath: string): boolean {
  if (!SandboxManager.isSandboxingEnabled()) return false
  const { allowOnly, denyWithinAllow } = SandboxManager.getFsWriteConfig()

  // 심링크 해석으로 대칭 비교 보장
  const pathsToCheck = getPathsForPermissionCheck(resolvedPath)
  const resolvedAllow = allowOnly.flatMap(getResolvedSandboxConfigPath)
  const resolvedDeny = denyWithinAllow.flatMap(getResolvedSandboxConfigPath)

  return pathsToCheck.every(p => {
    // deny 목록에 있으면 차단 (settings.json 등)
    for (const denyPath of resolvedDeny) {
      if (pathInWorkingPath(p, denyPath)) return false
    }
    // allow 목록에 있어야 허용
    return resolvedAllow.some(allowPath => pathInWorkingPath(p, allowPath))
  })
}
```

이 함수는 `isPathAllowed`의 5단계 검증 중 3.7단계에서 호출된다:

```
1단계: deny 규칙 검사 (최우선)
2단계: 내부 편집 가능 경로 (.claude/plans, scratchpad 등)
2.5단계: 안전성 검증 (Windows 패턴, Claude 설정 파일, 위험 파일)
3단계: 작업 디렉토리 검사 (acceptEdits 모드 필요)
3.5단계: 내부 읽기 가능 경로
3.7단계: 샌드박스 쓰기 허용목록 ← 이 함수
4단계: allow 규칙 검사
5단계: 미허용
```

작업 디렉토리 내 경로는 의도적으로 3.7단계에서 제외된다. 샌드박스 허용목록은 항상 `.` (cwd)를 시드로 포함하므로, 이를 포함하면 `acceptEdits` 게이트(3단계)를 우회하게 된다.

### 11.8 셸 확장 구문 차단

`src/utils/permissions/pathValidation.ts`의 `validatePath`는 경로에 포함된 셸 확장 구문을 원천 차단한다:

```typescript
// src/utils/permissions/pathValidation.ts:401-436
// UNC 경로 차단 (NTLM 해시 유출 방지)
if (containsVulnerableUncPath(cleanPath)) {
  return { allowed: false, ... }
}

// 틸드 변형 차단 (~root → /var/root, ~+ → $PWD 등)
// expandTilde는 ~ 와 ~/만 처리하므로 나머지는 리터럴로 남아 TOCTOU 발생
if (cleanPath.startsWith('~')) {
  return { allowed: false, ... }
}

// 셸 확장 구문 차단 ($VAR, ${VAR}, $(cmd), %VAR%, =cmd)
// 검증 시점에는 리터럴이지만 셸 실행 시점에 확장되어 TOCTOU 취약점
if (cleanPath.includes('$') || cleanPath.includes('%') || cleanPath.startsWith('=')) {
  return { allowed: false, ... }
}

// 쓰기 작업에서 glob 패턴 차단
// 쓰기 도구는 glob을 확장하지 않고 리터럴로 사용하므로
// /allowed/dir/*.txt는 /allowed/dir만 검증하고 실제 파일은 다를 수 있음
if (GLOB_PATTERN_REGEX.test(cleanPath) && operationType !== 'read') {
  return { allowed: false, ... }
}
```

### 11.9 위험 제거 경로 탐지

```typescript
// src/utils/permissions/pathValidation.ts:331-367
export function isDangerousRemovalPath(resolvedPath: string): boolean {
  const forwardSlashed = resolvedPath.replace(/[\\/]+/g, '/')

  // 와일드카드 삭제 차단: *, dir/*
  if (forwardSlashed === '*' || forwardSlashed.endsWith('/*')) return true

  // 루트 디렉토리, Windows 드라이브 루트 (C:\, D:\)
  if (normalizedPath === '/') return true
  if (WINDOWS_DRIVE_ROOT_REGEX.test(normalizedPath)) return true

  // 홈 디렉토리
  if (normalizedPath === normalizedHome) return true

  // 루트 직속 자식 (/usr, /tmp, /etc)
  if (dirname(normalizedPath) === '/') return true

  // Windows 드라이브 직속 자식 (C:\Windows, C:\Users)
  if (WINDOWS_DRIVE_CHILD_REGEX.test(normalizedPath)) return true

  return false
}
```

---

## 12. Swarm 권한 동기화 상세

섹션 9에서 개요를 다루었다. 이 섹션에서는 `src/utils/swarm/permissionSync.ts`와 `src/utils/swarm/leaderPermissionBridge.ts`의 구현 세부사항을 분석한다.

### 12.1 SwarmPermissionRequestSchema 전체 구조

워커가 리더에게 보내는 권한 요청의 전체 스키마:

```typescript
// src/utils/swarm/permissionSync.ts:49-86
export const SwarmPermissionRequestSchema = lazySchema(() =>
  z.object({
    id: z.string(),                    // 고유 요청 ID
    workerId: z.string(),              // 워커의 CLAUDE_CODE_AGENT_ID
    workerName: z.string(),            // 워커의 CLAUDE_CODE_AGENT_NAME
    workerColor: z.string().optional(),// 워커의 CLAUDE_CODE_AGENT_COLOR
    teamName: z.string(),              // 라우팅용 팀 이름
    toolName: z.string(),              // 권한이 필요한 도구 ("Bash", "Edit" 등)
    toolUseId: z.string(),             // 워커 컨텍스트의 원본 toolUseID
    description: z.string(),           // 도구 사용에 대한 사람이 읽을 수 있는 설명
    input: z.record(z.string(), z.unknown()),  // 직렬화된 도구 입력
    permissionSuggestions: z.array(z.unknown()), // 권한 결과의 제안 규칙
    status: z.enum(['pending', 'approved', 'rejected']),
    resolvedBy: z.enum(['worker', 'leader']).optional(),
    resolvedAt: z.number().optional(),
    feedback: z.string().optional(),   // 거부 시 피드백 메시지
    updatedInput: z.record(z.string(), z.unknown()).optional(),
    permissionUpdates: z.array(z.unknown()).optional(), // "항상 허용" 규칙
    createdAt: z.number(),
  }),
)
```

요청 ID 생성은 타임스탬프 + 랜덤 문자열로 구성된다:

```typescript
// src/utils/swarm/permissionSync.ts:160-162
export function generateRequestId(): string {
  return `perm-${Date.now()}-${Math.random().toString(36).substring(2, 9)}`
}
```

### 12.2 매일박스 프로토콜

Swarm 권한 동기화는 두 가지 전달 메커니즘을 사용한다:

1. **파일 기반 시스템** (`pending/` → `resolved/` 디렉토리)
2. **매일박스 기반 시스템** (teammate mailbox 메시지)

**디렉토리 구조**:

```
~/.claude/teams/{teamName}/permissions/
├── pending/           # 대기 중인 권한 요청
│   ├── perm-1234-abc.json
│   └── .lock          # 디렉토리 수준 잠금 파일
└── resolved/          # 해결된 권한 요청
    └── perm-1234-abc.json
```

**파일 기반 요청 쓰기** (원자적 쓰기를 위한 파일 잠금 사용):

```typescript
// src/utils/swarm/permissionSync.ts:215-250
export async function writePermissionRequest(
  request: SwarmPermissionRequest,
): Promise<SwarmPermissionRequest> {
  await ensurePermissionDirsAsync(request.teamName)
  const pendingPath = getPendingRequestPath(request.teamName, request.id)
  const lockFilePath = join(getPendingDir(request.teamName), '.lock')
  await writeFile(lockFilePath, '', 'utf-8')

  let release: (() => Promise<void>) | undefined
  try {
    release = await lockfile.lock(lockFilePath)
    await writeFile(pendingPath, jsonStringify(request, null, 2), 'utf-8')
    return request
  } finally {
    if (release) await release()
  }
}
```

**매일박스 기반 요청 전송**:

```typescript
// src/utils/swarm/permissionSync.ts:676-722
export async function sendPermissionRequestViaMailbox(
  request: SwarmPermissionRequest,
): Promise<boolean> {
  const leaderName = await getLeaderName(request.teamName)
  if (!leaderName) return false

  const message = createPermissionRequestMessage({
    request_id: request.id,
    agent_id: request.workerName,
    tool_name: request.toolName,
    tool_use_id: request.toolUseId,
    description: request.description,
    input: request.input,
    permission_suggestions: request.permissionSuggestions,
  })

  await writeToMailbox(
    leaderName,
    {
      from: request.workerName,
      text: jsonStringify(message),
      timestamp: new Date().toISOString(),
      color: request.workerColor,
    },
    request.teamName,
  )
  return true
}
```

### 12.3 리더-워커 권한 요청 해결

리더가 권한 요청을 해결하는 프로세스:

```typescript
// src/utils/swarm/permissionSync.ts:360-443
export async function resolvePermission(
  requestId: string,
  resolution: PermissionResolution,
  teamName?: string,
): Promise<boolean> {
  // 1. 파일 잠금 획득
  release = await lockfile.lock(lockFilePath)

  // 2. pending 요청 읽기
  const content = await readFile(pendingPath, 'utf-8')
  const parsed = SwarmPermissionRequestSchema().safeParse(jsonParse(content))

  // 3. 해결 데이터 업데이트
  const resolvedRequest: SwarmPermissionRequest = {
    ...request,
    status: resolution.decision === 'approved' ? 'approved' : 'rejected',
    resolvedBy: resolution.resolvedBy,
    resolvedAt: Date.now(),
    feedback: resolution.feedback,
    updatedInput: resolution.updatedInput,
    permissionUpdates: resolution.permissionUpdates,
  }

  // 4. resolved 디렉토리에 쓰기
  await writeFile(resolvedPath, jsonStringify(resolvedRequest, null, 2), 'utf-8')

  // 5. pending에서 제거
  await unlink(pendingPath)
  return true
}
```

**해결 타입**:

```typescript
// src/utils/swarm/permissionSync.ts:95-106
export type PermissionResolution = {
  decision: 'approved' | 'rejected'
  resolvedBy: 'worker' | 'leader'
  feedback?: string                           // 거부 시 피드백
  updatedInput?: Record<string, unknown>      // 수정된 입력
  permissionUpdates?: PermissionUpdate[]      // "항상 허용" 규칙
}
```

### 12.4 리더 권한 브릿지

`src/utils/swarm/leaderPermissionBridge.ts`는 인프로세스 팀원이 리더의 UI를 통해 권한 요청을 처리할 수 있도록 하는 모듈 수준 브릿지이다:

```typescript
// src/utils/swarm/leaderPermissionBridge.ts:16-20
export type SetToolUseConfirmQueueFn = (
  updater: (prev: ToolUseConfirm[]) => ToolUseConfirm[],
) => void

export type SetToolPermissionContextFn = (
  context: ToolPermissionContext,
  options?: { preserveMode?: boolean },
) => void
```

**등록/조회/해제 패턴**:

```typescript
// src/utils/swarm/leaderPermissionBridge.ts:25-54
let registeredSetter: SetToolUseConfirmQueueFn | null = null
let registeredPermissionContextSetter: SetToolPermissionContextFn | null = null

// REPL이 시작될 때 등록
export function registerLeaderToolUseConfirmQueue(
  setter: SetToolUseConfirmQueueFn,
): void {
  registeredSetter = setter
}

// 인프로세스 팀원이 권한 요청 시 조회
export function getLeaderToolUseConfirmQueue(): SetToolUseConfirmQueueFn | null {
  return registeredSetter
}

// REPL 종료 시 해제
export function unregisterLeaderToolUseConfirmQueue(): void {
  registeredSetter = null
}
```

이 브릿지의 핵심은 인프로세스 팀원이 워커 권한 배지 대신 표준 `ToolUseConfirm` 다이얼로그를 사용할 수 있게 한다는 점이다. 리더의 REPL이 `setToolUseConfirmQueue`와 `setToolPermissionContext` 함수를 등록하면, 인프로세스 러너에서 비React 코드가 이를 사용할 수 있다.

### 12.5 샌드박스 권한 매일박스

네트워크 접근 승인을 위한 별도의 샌드박스 권한 매일박스 시스템:

```typescript
// src/utils/swarm/permissionSync.ts:805-869
export async function sendSandboxPermissionRequestViaMailbox(
  host: string,
  requestId: string,
  teamName?: string,
): Promise<boolean> {
  const message = createSandboxPermissionRequestMessage({
    requestId,
    workerId,
    workerName,
    workerColor,
    host,
  })
  await writeToMailbox(leaderName, { ... }, team)
  return true
}
```

리더의 응답:

```typescript
// src/utils/swarm/permissionSync.ts:882-928
export async function sendSandboxPermissionResponseViaMailbox(
  workerName: string,
  requestId: string,
  host: string,
  allow: boolean,          // 연결 허용 여부
  teamName?: string,
): Promise<boolean> {
  const message = createSandboxPermissionResponseMessage({
    requestId,
    host,
    allow,
  })
  await writeToMailbox(workerName, { ... }, team)
  return true
}
```

### 12.6 오래된 해결 파일 정리

파일 축적을 방지하기 위한 주기적 정리:

```typescript
// src/utils/swarm/permissionSync.ts:452-517
export async function cleanupOldResolutions(
  teamName?: string,
  maxAgeMs = 3600000,  // 기본 1시간
): Promise<number> {
  // resolved 디렉토리의 JSON 파일 순회
  const resolvedAt = request.resolvedAt || request.createdAt
  if (now - resolvedAt >= maxAgeMs) {
    await unlink(filePath)  // 오래된 파일 삭제
  }
  // 파싱 불가능한 파일도 정리
}
```

### 12.7 리더/워커 역할 판별

```typescript
// src/utils/swarm/permissionSync.ts:581-601
export function isTeamLeader(teamName?: string): boolean {
  const agentId = getAgentId()
  // 에이전트 ID가 없거나 'team-lead'이면 리더
  return !agentId || agentId === 'team-lead'
}

export function isSwarmWorker(): boolean {
  const teamName = getTeamName()
  const agentId = getAgentId()
  // 팀 이름과 에이전트 ID가 있고 리더가 아니면 워커
  return !!teamName && !!agentId && !isTeamLeader()
}
```

### 12.8 전체 권한 요청 흐름

```
┌─────────────────┐                    ┌─────────────────┐
│   워커 에이전트   │                    │   리더 에이전트   │
└────────┬────────┘                    └────────┬────────┘
         │                                      │
         │ 1. 도구 실행 시 권한 필요              │
         │ (bubble 모드에서 자체 결정 불가)        │
         │                                      │
         │ 2. createPermissionRequest()          │
         │    id: "perm-1234-abc"                │
         │    toolName: "Bash"                   │
         │    status: "pending"                  │
         │                                      │
         ├──── sendPermissionRequestViaMailbox ──►│
         │     (리더 매일박스에 메시지 전송)        │
         │                                      │
         │     또는 writePermissionRequest()      │
         │     (pending/ 디렉토리에 파일 쓰기)     │
         │                                      │
         │                          3. readPendingPermissions()
         │                             (대기 요청 폴링)
         │                                      │
         │                          4. 사용자 UI에서 승인/거부
         │                                      │
         │◄── sendPermissionResponseViaMailbox ──┤
         │    (워커 매일박스에 응답 전송)           │
         │                                      │
         │    또는 resolvePermission()            │
         │    (resolved/ 디렉토리로 이동)          │
         │                                      │
         │ 5. pollForResponse()                  │
         │    (해결된 요청 확인)                    │
         │                                      │
         │ 6. 도구 실행 계속 또는 중단             │
         │                                      │
```

---

## 13. 보안 강점 및 잠재적 위험 종합 분석

### 13.1 10가지 핵심 보안 강점

1. **심층 방어 (Defense in Depth)**: 권한 관리 → 경로 검증 → 명령 파싱 → OS 샌드박스의 4단계 독립적 방어 계층. 한 계층이 우회되더라도 다음 계층에서 차단된다. 예: 권한을 통과한 명령이 경로 검증에서 차단, 경로 검증을 통과해도 샌드박스에서 OS 수준 접근 제어 적용.

2. **정밀한 파서 차이 방어**: shell-quote 라이브러리의 알려진 버그(작은따옴표 백슬래시 처리, HackerOne #3482049 불균형 괄호)에 대한 명시적 방어 코드. `hasMalformedTokens()`와 `hasShellQuoteSingleQuoteBug()`으로 파서 차이를 통한 명령 주입을 차단.

3. **TOCTOU 원천 차단**: 경로 검증에서 모든 셸 확장 구문(`$VAR`, `${VAR}`, `$(cmd)`, `%VAR%`, `~user`, `~+`, `~-`, `=cmd`)을 원천 거부하여 검증 시점과 실행 시점의 경로 차이를 악용한 공격을 방지.

4. **IPv4-mapped IPv6 우회 방지**: SSRF 가드에서 `::ffff:a9fe:a9fe` 같은 16진수 표현의 IPv4-mapped 주소를 정확히 파싱하여 IPv4 차단 규칙을 적용. `expandIPv6Groups()`로 모든 IPv6 표현을 정규화.

5. **랜덤 솔트 플레이스홀더**: 파싱 시 사용하는 모든 플레이스홀더에 `randomBytes(8).toString('hex')` 솔트 추가. `__SINGLE_QUOTE_a1b2c3d4__` 형식으로, 고정 플레이스홀더를 통한 인자 주입 공격을 원천 방지.

6. **Bare Git Repository 공격 방어**: 공격자가 CWD에 `HEAD`/`objects`/`refs`를 심어 Git이 bare repo로 인식하게 하는 샌드박스 탈출 공격을 2단계(존재 시 읽기 전용 바인드, 미존재 시 명령 후 스크럽)로 방어.

7. **설정 파일 쓰기 보호**: 모든 settings.json 파일, 관리 설정 디렉토리, `.claude/skills`를 `denyWrite`에 등록하여 샌드박스 내부에서의 설정 변조를 통한 탈출을 방지.

8. **프로세스 모니터 대응**: macOS Keychain 접근 시 `security -i` (stdin)을 통해 자격 증명을 전달하고, 16진수 인코딩(`-X` 플래그)을 사용하여 CrowdStrike 등의 프로세스 모니터에 의한 자격 증명 노출을 방지.

9. **파일 잠금 기반 Swarm 동기화**: 권한 요청의 원자적 쓰기를 파일 잠금(`lockfile.lock`)으로 보장. 다중 워커가 동시에 요청을 생성하는 경쟁 조건을 방지하고, pending → resolved 이동의 원자성을 보장.

10. **5단계 경로 허용 검증**: `isPathAllowed`가 deny 규칙 → 내부 편집 경로 → 안전성 검사 → 작업 디렉토리 → 샌드박스 허용목록 → allow 규칙의 순서로 검증하며, 각 단계의 순서가 보안에 중요한 의미를 가짐. 특히 내부 편집 경로 검사(2단계)가 안전성 검사(2.5단계)보다 앞서야 `.claude` 하위의 합법적 경로가 "위험 디렉토리"로 차단되지 않음.

### 13.2 잠재적 위험 요소 분석

1. **Linux 보안 저장소 부재**: 현재 Linux에서는 평문 저장소(`0o600` 파일 권한)만 지원. `libsecret` 지원이 TODO로 남아 있으며, 같은 사용자의 다른 프로세스나 루트 접근 시 OAuth 토큰과 API 키가 노출될 수 있다.

2. **bypassPermissions 모드**: 모든 권한 검사를 우회하는 이 모드는 킬스위치(`bypassPermissionsKillswitch.ts`)가 존재하지만, 원격 Statsig 게이트에 의존한다. 네트워크 불가 환경에서는 킬스위치가 동작하지 않을 수 있다.

3. **tree-sitter 미가용 시 shell-quote 폴백**: tree-sitter 네이티브 모듈 로드 실패 시 shell-quote가 사용되며, 이는 알려진 파서 차이가 있다. `hasShellQuoteSingleQuoteBug()`과 `hasMalformedTokens()`로 방어하지만, 미발견 차이가 존재할 가능성이 있다.

4. **프록시 환경에서의 SSRF 가드 우회**: `ssrfGuardedLookup`은 DNS 해석 결과를 검증하지만, 전역 프록시나 샌드박스 네트워크 프록시 사용 시 프록시가 DNS 해석을 수행하므로 가드가 우회된다.

5. **Heredoc 파서의 복잡성**: 600줄 이상의 상태 머신으로, 백틱 명령 치환, `$'...'`/`$"..."` 구문, 다중 heredoc 시나리오에서 제한이 있다. 추출 실패 시 전체 명령을 단일 단위로 처리하여 안전하게 폴백하지만, 이는 사용성에 영향을 줄 수 있다.

6. **`allowManagedDomainsOnly` 우회 가능성**: 이 설정은 `sandboxAskCallback`을 래핑하여 적용되지만, 샌드박스가 비활성화된 환경에서는 네트워크 제한이 적용되지 않는다. 관리자는 `sandbox.enabled: true`와 `sandbox.failIfUnavailable: true`를 함께 설정해야 한다.

7. **매일박스 메시지의 인증 부재**: Swarm 권한 매일박스 메시지는 파일시스템 기반으로, 메시지의 `from` 필드를 신뢰한다. 같은 시스템의 다른 프로세스가 매일박스 파일에 접근하면 권한 응답을 위조할 수 있다. 그러나 이는 파일시스템 권한(`0o600` 등)과 팀 디렉토리 구조로 완화된다.

8. **설정 변경 감지의 경쟁 조건**: `settingsChangeDetector.subscribe`로 설정 변경을 감지하지만, 설정 변경과 샌드박스 구성 업데이트 사이에 미세한 시간 차이가 존재한다. `refreshConfig()`은 동기적으로 실행되어 이를 최소화하지만, 완전히 제거하지는 못한다.

9. **경로 검증과 샌드박스의 이중 기준**: 권한 규칙 경로(`//path` = 절대, `/path` = 설정 기준 상대)와 샌드박스 파일시스템 경로(`/path` = 절대)가 서로 다른 해석 규칙을 사용한다. `#30067`에서 수정되었지만, 새로운 경로 설정 추가 시 혼동이 발생할 수 있다.

10. **Keychain stdin 버퍼 한계**: `security(1)`의 4096바이트 `fgets()` 버퍼로 인해 자격 증명 데이터가 커지면 argv 폴백이 발생하여 프로세스 모니터 우회 효과가 감소한다. 64바이트 여유분(`SECURITY_STDIN_LINE_LIMIT = 4096 - 64`)을 두었지만, OAuth 토큰 크기가 증가하면 한계에 도달할 수 있다.
