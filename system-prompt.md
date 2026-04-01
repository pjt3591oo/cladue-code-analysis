---
layout: default
title: "시스템 프롬프트 구성 분석"
description: "Claude Code CLI가 시스템 프롬프트를 동적으로 구성하는 메커니즘 심층 분석"
---

# 시스템 프롬프트 구성 분석

Claude Code CLI가 AI 모델에 전달하는 시스템 프롬프트는 단순한 정적 문자열이 아니다. 세션 환경, 활성화된 도구, Feature Flag, 모델 종류, 사용자 설정 등 다양한 런타임 조건에 따라 동적으로 조립되는 복합 구조체이다. 이 문서는 `src/constants/prompts.ts`를 중심으로 시스템 프롬프트가 어떻게 구성되고, 캐싱되며, 다양한 에이전트에 맞게 변형되는지를 분석한다.

---

## 1. 시스템 프롬프트 개요

### 역할과 목적

시스템 프롬프트는 Claude Code가 API를 호출할 때 모델에게 전달하는 행동 지침의 총체이다. 모델이 어떤 도구를 어떻게 사용해야 하는지, 코드를 어떤 기준으로 작성해야 하는지, 보안을 어떻게 지켜야 하는지, 사용자와 어떤 톤으로 소통해야 하는지를 규정한다.

핵심 진입점은 `getSystemPrompt()` 함수이다.

```typescript
export async function getSystemPrompt(
  tools: Tools,
  model: string,
  additionalWorkingDirectories?: string[],
  mcpClients?: MCPServerConnection[],
): Promise<string[]>
```

이 함수는 `string[]` 배열을 반환한다. 각 요소는 독립적인 프롬프트 섹션이며, API 호출 시 시스템 메시지 블록으로 변환된다. 배열 구조를 사용하는 이유는 프롬프트 캐싱 경계를 정밀하게 제어하기 위함이다.

### 동적 구성의 이유

프롬프트를 동적으로 구성하는 이유는 다음과 같다.

- **환경 적응**: 운영체제, 셸 종류, Git 저장소 여부 등 실행 환경에 따라 지침이 달라진다.
- **도구 가용성**: 활성화된 도구 목록에 따라 관련 지침만 포함한다. REPL 모드에서는 Bash/Read/Write 등이 숨겨지므로 해당 도구를 언급하는 지침도 제거된다.
- **Feature Flag 분기**: `feature('KAIROS')`, `feature('CACHED_MICROCOMPACT')`, `feature('VERIFICATION_AGENT')` 등 빌드 타임 및 런타임 플래그에 따라 섹션이 추가되거나 제거된다.
- **캐시 효율**: 정적 부분과 동적 부분을 분리하여, 정적 부분은 조직 간에도 공유 가능한 글로벌 캐시를 활용한다.
- **사용자 설정**: 언어 환경설정, 출력 스타일, MCP 서버 지침 등 사용자별 설정이 반영된다.

### 간소화 모드

환경 변수 `CLAUDE_CODE_SIMPLE`이 설정되면 전체 프롬프트 구성을 건너뛰고 최소한의 한 줄 프롬프트만 반환한다.

```typescript
if (isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)) {
  return [
    `You are Claude Code, Anthropic's official CLI for Claude.\n\nCWD: ${getCwd()}\nDate: ${getSessionStartDate()}`,
  ]
}
```

이는 디버깅이나 테스트 목적으로 시스템 프롬프트 오버헤드를 제거할 때 사용된다.

---

## 2. 프롬프트 구조: 정적 섹션 vs 동적 섹션

`getSystemPrompt()`의 반환값은 두 부분으로 나뉜다.

### 정적 섹션 (캐시 가능)

모든 사용자 세션에서 동일한 내용을 담는 섹션들이다. `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 마커 이전에 위치한다.

```typescript
return [
  // --- Static content (cacheable) ---
  getSimpleIntroSection(outputStyleConfig),
  getSimpleSystemSection(),
  outputStyleConfig === null || outputStyleConfig.keepCodingInstructions === true
    ? getSimpleDoingTasksSection()
    : null,
  getActionsSection(),
  getUsingYourToolsSection(enabledTools),
  getSimpleToneAndStyleSection(),
  getOutputEfficiencySection(),
  // === BOUNDARY MARKER - DO NOT MOVE OR REMOVE ===
  ...(shouldUseGlobalCacheScope() ? [SYSTEM_PROMPT_DYNAMIC_BOUNDARY] : []),
  // --- Dynamic content (registry-managed) ---
  ...resolvedDynamicSections,
].filter(s => s !== null)
```

정적 섹션에 포함되는 항목은 다음과 같다.

| 섹션 | 생성 함수 | 내용 |
|---|---|---|
| 인트로 | `getSimpleIntroSection()` | 에이전트 역할 정의, 사이버 리스크 지침 |
| 시스템 규칙 | `getSimpleSystemSection()` | 도구 권한, 태그 처리, 훅 시스템 |
| 작업 수행 | `getSimpleDoingTasksSection()` | 코드 작성 지침, 보안, 품질 기준 |
| 행동 주의 | `getActionsSection()` | 위험 행동 확인, 비가역적 작업 경고 |
| 도구 사용 | `getUsingYourToolsSection()` | 전용 도구 우선 사용, 병렬 호출 |
| 톤과 스타일 | `getSimpleToneAndStyleSection()` | 이모지 금지, 코드 참조 형식 |
| 출력 효율 | `getOutputEfficiencySection()` | 간결한 응답, 핵심 우선 |

### 동적 섹션 (세션별)

경계 마커 이후에 위치하며, `systemPromptSection()` 또는 `DANGEROUS_uncachedSystemPromptSection()`으로 등록된다.

```typescript
const dynamicSections = [
  systemPromptSection('session_guidance', () =>
    getSessionSpecificGuidanceSection(enabledTools, skillToolCommands),
  ),
  systemPromptSection('memory', () => loadMemoryPrompt()),
  systemPromptSection('ant_model_override', () => getAntModelOverrideSection()),
  systemPromptSection('env_info_simple', () =>
    computeSimpleEnvInfo(model, additionalWorkingDirectories),
  ),
  systemPromptSection('language', () => getLanguageSection(settings.language)),
  systemPromptSection('output_style', () =>
    getOutputStyleSection(outputStyleConfig),
  ),
  DANGEROUS_uncachedSystemPromptSection(
    'mcp_instructions',
    () => isMcpInstructionsDeltaEnabled() ? null : getMcpInstructionsSection(mcpClients),
    'MCP servers connect/disconnect between turns',
  ),
  systemPromptSection('scratchpad', () => getScratchpadInstructions()),
  systemPromptSection('frc', () => getFunctionResultClearingSection(model)),
  systemPromptSection('summarize_tool_results', () => SUMMARIZE_TOOL_RESULTS_SECTION),
]
```

---

## 3. 핵심 섹션 분석

### 3.1 모델 정보 및 환경 설명

`computeSimpleEnvInfo()` 함수가 환경 정보를 수집하여 `# Environment` 섹션을 구성한다.

```typescript
const envItems = [
  `Primary working directory: ${cwd}`,
  isWorktree ? `This is a git worktree — an isolated copy...` : null,
  [`Is a git repository: ${isGit}`],
  `Platform: ${env.platform}`,
  getShellInfoLine(),
  `OS Version: ${unameSR}`,
  modelDescription,
  knowledgeCutoffMessage,
  `The most recent Claude model family is Claude 4.5/4.6...`,
  `Claude Code is available as a CLI in the terminal, desktop app...`,
  `Fast mode for Claude Code uses the same ${FRONTIER_MODEL_NAME} model...`,
]
```

이 섹션은 모델에게 자신이 실행되는 환경을 인지시킨다. 작업 디렉터리, Git 여부, 플랫폼, 셸 종류, OS 버전, 모델 이름과 ID, 지식 컷오프 날짜가 포함된다.

모델별로 지식 컷오프가 다르게 설정된다.

```typescript
function getKnowledgeCutoff(modelId: string): string | null {
  const canonical = getCanonicalName(modelId)
  if (canonical.includes('claude-sonnet-4-6')) return 'August 2025'
  else if (canonical.includes('claude-opus-4-6')) return 'May 2025'
  else if (canonical.includes('claude-opus-4-5')) return 'May 2025'
  else if (canonical.includes('claude-haiku-4')) return 'February 2025'
  // ...
}
```

"언더커버" 모드(`isUndercover()`)에서는 모든 모델 이름과 ID가 시스템 프롬프트에서 제거된다. 공개 커밋이나 PR에 내부 모델 정보가 노출되는 것을 방지하기 위함이다.

### 3.2 도구 사용 지침

`getUsingYourToolsSection()` 함수는 활성화된 도구 목록(`enabledTools`)에 기반하여 지침을 구성한다. 핵심 원칙은 "전용 도구를 Bash보다 우선 사용하라"는 것이다.

```typescript
const providedToolSubitems = [
  `To read files use ${FILE_READ_TOOL_NAME} instead of cat, head, tail, or sed`,
  `To edit files use ${FILE_EDIT_TOOL_NAME} instead of sed or awk`,
  `To create files use ${FILE_WRITE_TOOL_NAME} instead of cat with heredoc or echo redirection`,
  `To search for files use ${GLOB_TOOL_NAME} instead of find or ls`,
  `To search the content of files, use ${GREP_TOOL_NAME} instead of grep or rg`,
]
```

REPL 모드가 활성화되면 이 지침 대부분이 생략된다. REPL 모드에서는 Read/Write/Edit/Glob/Grep/Bash/Agent가 직접 사용에서 숨겨지고, REPL 자체 프롬프트가 호출 방법을 안내하기 때문이다.

병렬 호출에 대한 지침도 포함된다.

```typescript
`You can call multiple tools in a single response. If you intend to call multiple tools and there are no dependencies between them, make all independent tool calls in parallel.`
```

### 3.3 코드 작성 지침 (보안, 품질)

`getSimpleDoingTasksSection()` 함수가 가장 상세한 코딩 지침을 담당한다.

**최소주의 원칙**: 요청된 것 이상의 변경을 하지 않도록 강하게 제약한다.

```typescript
`Don't add features, refactor code, or make "improvements" beyond what was asked. A bug fix doesn't need surrounding code cleaned up. A simple feature doesn't need extra configurability. Don't add docstrings, comments, or type annotations to code you didn't change.`
```

**불필요한 방어 코드 금지**:

```typescript
`Don't add error handling, fallbacks, or validation for scenarios that can't happen. Trust internal code and framework guarantees. Only validate at system boundaries (user input, external APIs).`
```

**보안 우선**:

```typescript
`Be careful not to introduce security vulnerabilities such as command injection, XSS, SQL injection, and other OWASP top 10 vulnerabilities. If you notice that you wrote insecure code, immediately fix it.`
```

**사이버 리스크 지침**은 별도 파일(`cyberRiskInstruction.ts`)에서 관리되며, Safeguards 팀의 검토 없이 수정할 수 없도록 주석으로 경고한다.

```typescript
export const CYBER_RISK_INSTRUCTION = `IMPORTANT: Assist with authorized security testing, defensive security, CTF challenges, and educational contexts. Refuse requests for destructive techniques, DoS attacks, mass targeting, supply chain compromise, or detection evasion for malicious purposes.`
```

Ant 내부 빌드(`process.env.USER_TYPE === 'ant'`)에서는 추가 지침이 포함된다: 주석 작성 최소화, 작업 완료 전 검증 수행, 결과 충실 보고 등이다. 이는 특정 모델 버전의 행동 특성을 보정하기 위한 것으로, `@[MODEL LAUNCH]` 주석과 함께 모델 출시 시 재평가 대상으로 표시된다.

### 3.4 행동 주의 섹션

`getActionsSection()` 함수는 비가역적이거나 위험한 행동에 대한 상세한 가이드라인을 제공한다.

```typescript
`Carefully consider the reversibility and blast radius of actions. Generally you can freely take local, reversible actions like editing files or running tests. But for actions that are hard to reverse, affect shared systems beyond your local environment, or could otherwise be risky or destructive, check with the user before proceeding.`
```

구체적으로 확인이 필요한 위험 행동 유형을 열거한다.

- **파괴적 작업**: 파일/브랜치 삭제, 데이터베이스 테이블 드롭, `rm -rf`
- **되돌리기 어려운 작업**: force-push, `git reset --hard`, 게시된 커밋 수정
- **외부 가시적 작업**: 코드 푸시, PR/이슈 생성, Slack/이메일 발송
- **제3자 도구 업로드**: 다이어그램 렌더러, 페이스트빈 등에의 콘텐츠 게시

핵심 원칙은 "measure twice, cut once" — 의심스러우면 먼저 확인하라는 것이다.

### 3.5 훅 시스템 설명

`getHooksSection()` 함수가 훅 시스템에 대한 지침을 반환한다.

```typescript
function getHooksSection(): string {
  return `Users may configure 'hooks', shell commands that execute in response to events like tool calls, in settings. Treat feedback from hooks, including <user-prompt-submit-hook>, as coming from the user. If you get blocked by a hook, determine if you can adjust your actions in response to the blocked message. If not, ask the user to check their hooks configuration.`
}
```

이 지침은 모델에게 훅의 존재를 알리고, 훅에서 오는 피드백을 사용자의 것으로 취급하며, 훅에 의해 차단된 경우 대응 방법을 안내한다.

### 3.6 메모리 시스템 프롬프트

메모리 시스템은 `src/memdir/memdir.ts`의 `loadMemoryPrompt()` 함수에 의해 구성된다. Claude Code의 영속적 기억 시스템으로, 파일 기반의 구조화된 메모리를 관리한다.

#### 메모리 구조

메모리는 `MEMORY.md` 엔트리포인트를 중심으로 구성된다.

```typescript
export const ENTRYPOINT_NAME = 'MEMORY.md'
export const MAX_ENTRYPOINT_LINES = 200
export const MAX_ENTRYPOINT_BYTES = 25_000
```

`MEMORY.md`는 인덱스 역할을 하며, 실제 메모리 내용은 개별 파일에 저장된다. 인덱스는 200줄 또는 25KB로 제한되며, 초과 시 경고와 함께 잘린다.

#### 세 가지 운영 모드

`loadMemoryPrompt()`는 다음 세 가지 중 하나를 선택한다.

1. **KAIROS 일일 로그 모드**: 장기 실행 세션(어시스턴트 모드)에서 날짜별 로그 파일에 추가 전용으로 기록한다. `logs/YYYY/MM/YYYY-MM-DD.md` 경로에 타임스탬프 기반 불릿으로 기록되며, 별도의 야간 프로세스가 이를 `MEMORY.md`로 정제한다.

2. **팀 메모리 모드**: 자동 메모리와 팀 메모리를 결합한다. `feature('TEAMMEM')` 플래그로 게이트되며, 팀 디렉터리와 개인 디렉터리를 모두 생성한다.

3. **기본 자동 메모리 모드**: 개인 메모리 디렉터리에서 `buildMemoryLines()`로 지침을 생성한다.

#### 메모리 타입 분류

메모리는 닫힌 4가지 유형으로 분류된다: user, feedback, project, reference. 현재 프로젝트 상태에서 유도 가능한 정보(코드 패턴, 아키텍처, Git 히스토리)는 명시적으로 제외된다.

```typescript
export function buildMemoryLines(
  displayName: string,
  memoryDir: string,
  extraGuidelines?: string[],
  skipIndex = false,
): string[] {
  // ...
  const lines: string[] = [
    `# ${displayName}`,
    '',
    `You have a persistent, file-based memory system at \`${memoryDir}\`. ${DIR_EXISTS_GUIDANCE}`,
    '',
    "You should build up this memory system over time...",
    // ...
  ]
}
```

메모리와 다른 영속성 메커니즘(플랜, 태스크)의 구분도 명시된다. 플랜은 현재 구현 접근법에 대한 정렬용이고, 태스크는 현재 대화 내 작업 추적용이며, 메모리는 미래 대화에서도 유용한 정보를 위한 것이다.

### 3.7 언어 환경설정

사용자 설정에서 언어 선호가 지정된 경우 별도 섹션이 추가된다.

```typescript
function getLanguageSection(
  languagePreference: string | undefined,
): string | null {
  if (!languagePreference) return null
  return `# Language
Always respond in ${languagePreference}. Use ${languagePreference} for all explanations, comments, and communications with the user. Technical terms and code identifiers should remain in their original form.`
}
```

기술 용어와 코드 식별자는 원래 형태를 유지하되, 설명과 소통은 지정 언어로 수행하라는 지침이다.

---

## 4. 동적 프롬프트 생성

### Feature Flag별 조건부 섹션

Claude Code는 `bun:bundle`의 `feature()` 함수를 사용하여 빌드 타임에 코드를 제거(Dead Code Elimination)하거나, 런타임에 섹션을 조건부로 포함한다.

| Feature Flag | 제어 대상 |
|---|---|
| `KAIROS` / `KAIROS_BRIEF` | 자율 작업 모드, 일일 로그 메모리, Brief 도구 |
| `PROACTIVE` | 자율 에이전트 모드 (tick 기반 작업) |
| `CACHED_MICROCOMPACT` | Function Result Clearing (오래된 도구 결과 자동 제거) |
| `VERIFICATION_AGENT` | 독립 검증 에이전트 스폰 지침 |
| `TOKEN_BUDGET` | 토큰 예산 모드 지침 |
| `EXPERIMENTAL_SKILL_SEARCH` | 스킬 발견 도구 지침 |
| `TEAMMEM` | 팀 메모리 시스템 |

Feature Flag에 의한 조건부 import 패턴이 파일 상단에서 반복적으로 나타난다.

```typescript
const proactiveModule =
  feature('PROACTIVE') || feature('KAIROS')
    ? require('../proactive/index.js')
    : null
```

이 패턴은 빌드 시 사용하지 않는 모듈을 완전히 제거할 수 있게 한다.

### 모델별 차이

모델 ID에 따라 달라지는 부분은 주로 두 가지이다.

1. **지식 컷오프 날짜**: 모델별로 다른 날짜가 표시된다 (Opus 4.6: May 2025, Sonnet 4.6: August 2025 등).
2. **Function Result Clearing**: `getCachedMCConfig().supportedModels`에 패턴 매칭하여 지원 모델에서만 FRC 섹션을 포함한다.

### Ant 내부 빌드 vs 외부 빌드

`process.env.USER_TYPE === 'ant'` 조건으로 Anthropic 내부 사용자에게만 추가 지침이 제공된다.

- 주석 작성에 대한 더 엄격한 규칙 (기본적으로 주석을 쓰지 않음)
- 작업 완료 전 검증 의무화
- 결과 충실 보고 지침 (테스트 실패 시 실패를 그대로 보고)
- 숫자 길이 앵커 (도구 호출 사이 텍스트 25단어 이하, 최종 응답 100단어 이하)
- 더 상세한 "Communicating with the user" 섹션 (외부 빌드의 "Output efficiency" 대신)
- Claude Code 자체 버그 보고 시 `/issue` 또는 `/share` 슬래시 명령 안내

이러한 내부 전용 지침에는 `@[MODEL LAUNCH]` 주석이 붙어 있어, 새 모델 출시 시 재평가하고 외부 빌드로 확장할지 결정한다.

### 세션 유형별 분기

`getSessionSpecificGuidanceSection()` 함수는 현재 세션의 특성에 따라 다른 지침을 생성한다.

- **비대화형 세션**: `! <command>` 프롬프트 접두사 안내를 건너뛴다.
- **Fork 서브에이전트 활성화**: Agent 도구 설명이 "백그라운드 포크" 패러다임으로 변경된다.
- **스킬 활성화**: 슬래시 명령 사용법이 포함된다.
- **검증 에이전트 활성화**: 비사소한 구현 후 독립 검증을 의무화하는 상세한 프로토콜이 추가된다.

---

## 5. 프롬프트 캐싱

### `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` 마커

```typescript
export const SYSTEM_PROMPT_DYNAMIC_BOUNDARY =
  '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
```

이 마커는 시스템 프롬프트 배열에서 정적 콘텐츠와 동적 콘텐츠의 경계를 표시한다. 주석에서 경고하듯이, 이 마커를 제거하거나 재배치하면 `src/utils/api.ts`의 `splitSysPromptPrefix`와 `src/services/api/claude.ts`의 `buildSystemPromptBlocks`의 캐시 로직도 함께 업데이트해야 한다.

```typescript
// === BOUNDARY MARKER - DO NOT MOVE OR REMOVE ===
...(shouldUseGlobalCacheScope() ? [SYSTEM_PROMPT_DYNAMIC_BOUNDARY] : []),
```

`shouldUseGlobalCacheScope()`가 true일 때만 마커가 삽입된다. 이 마커 이전의 모든 콘텐츠는 `scope: 'global'`로 캐시되어 조직 간에도 공유 가능하다. 이후 콘텐츠는 세션별 고유 내용이므로 캐시하지 않는다.

### 섹션 캐싱 메커니즘

`src/constants/systemPromptSections.ts`에 정의된 메커니즘이 동적 섹션의 재계산을 제어한다.

```typescript
export function systemPromptSection(
  name: string,
  compute: ComputeFn,
): SystemPromptSection {
  return { name, compute, cacheBreak: false }
}
```

`systemPromptSection`으로 생성된 섹션은 한 번 계산되면 `/clear` 또는 `/compact`까지 캐시된다. `resolveSystemPromptSections()`가 이름 기반 캐시 조회를 수행한다.

```typescript
export async function resolveSystemPromptSections(
  sections: SystemPromptSection[],
): Promise<(string | null)[]> {
  const cache = getSystemPromptSectionCache()
  return Promise.all(
    sections.map(async s => {
      if (!s.cacheBreak && cache.has(s.name)) {
        return cache.get(s.name) ?? null
      }
      const value = await s.compute()
      setSystemPromptSectionCacheEntry(s.name, value)
      return value
    }),
  )
}
```

### 캐시 파괴 섹션

`DANGEROUS_uncachedSystemPromptSection`은 매 턴마다 재계산되는 섹션을 생성한다. 이름에 "DANGEROUS"가 붙은 이유는 값이 변경될 때마다 프롬프트 캐시가 무효화되기 때문이다.

```typescript
export function DANGEROUS_uncachedSystemPromptSection(
  name: string,
  compute: ComputeFn,
  _reason: string,
): SystemPromptSection {
  return { name, compute, cacheBreak: true }
}
```

현재 유일한 사용처는 MCP 지침 섹션이다. MCP 서버가 턴 사이에 연결/해제될 수 있기 때문이다.

```typescript
DANGEROUS_uncachedSystemPromptSection(
  'mcp_instructions',
  () => isMcpInstructionsDeltaEnabled() ? null : getMcpInstructionsSection(mcpClients),
  'MCP servers connect/disconnect between turns',
),
```

### 캐시 효율을 위한 설계 결정

동적 경계 이전에 세션별 변수를 넣으면 Blake2b 접두사 해시 변형이 기하급수적으로 증가한다(2^N). 이를 방지하기 위해 여러 조건부 지침이 `getSessionSpecificGuidanceSection()`으로 경계 이후에 배치되었다. PR #24490, #24171에서 이 버그 클래스가 수정된 이력이 있다.

또한 `token_budget` 섹션은 원래 `DANGEROUS_uncached`였으나, 조건적 표현("When the user specifies...")을 사용하여 예산이 없을 때도 무해하게 만들어 캐시 가능한 섹션으로 전환했다. 이로써 매 예산 전환마다 약 20K 토큰의 캐시가 파괴되는 것을 방지했다.

---

## 6. 컴팩션 프롬프트

`src/services/compact/prompt.ts`에 정의된 컴팩션 프롬프트는 대화 컨텍스트가 한계에 도달했을 때 이전 대화를 요약하는 데 사용된다.

### 기본 컴팩션

`getCompactPrompt()` 함수가 전체 대화 요약을 요청하는 프롬프트를 생성한다.

```typescript
export function getCompactPrompt(customInstructions?: string): string {
  let prompt = NO_TOOLS_PREAMBLE + BASE_COMPACT_PROMPT
  if (customInstructions && customInstructions.trim() !== '') {
    prompt += `\n\nAdditional Instructions:\n${customInstructions}`
  }
  prompt += NO_TOOLS_TRAILER
  return prompt
}
```

### 도구 사용 금지

컴팩션 프롬프트의 첫 부분은 도구 사용을 강력히 금지한다.

```typescript
const NO_TOOLS_PREAMBLE = `CRITICAL: Respond with TEXT ONLY. Do NOT call any tools.

- Do NOT use Read, Bash, Grep, Glob, Edit, Write, or ANY other tool.
- You already have all the context you need in the conversation above.
- Tool calls will be REJECTED and will waste your only turn — you will fail the task.
- Your entire response must be plain text: an <analysis> block followed by a <summary> block.
`
```

이 강력한 금지 지침이 필요한 이유는 주석에 설명되어 있다. 캐시 공유 포크 경로에서 부모의 전체 도구 세트를 상속하는데, Sonnet 4.6+ 적응적 사고 모델에서 약한 후행 지침만으로는 도구 호출을 시도하는 비율이 2.79%에 달했기 때문이다.

### 요약 구조

요약은 9개의 표준 섹션으로 구성된다.

1. **Primary Request and Intent**: 사용자의 명시적 요청과 의도
2. **Key Technical Concepts**: 기술 개념, 프레임워크
3. **Files and Code Sections**: 파일, 코드 스니펫, 변경 사유
4. **Errors and fixes**: 오류와 수정 방법
5. **Problem Solving**: 해결된 문제와 진행 중인 트러블슈팅
6. **All user messages**: 도구 결과가 아닌 모든 사용자 메시지
7. **Pending Tasks**: 미완료 작업
8. **Current Work**: 현재 진행 중인 작업의 정확한 설명
9. **Optional Next Step**: 다음 단계 (최근 요청과 직접 연관된 것만)

### 부분 컴팩션

`getPartialCompactPrompt()` 함수는 두 가지 방향을 지원한다.

- **`from`**: 최근 메시지만 요약 (이전 메시지는 그대로 유지)
- **`up_to`**: 지정 시점까지의 대화를 요약 (이후 메시지가 뒤에 따라옴)

`up_to` 방향에서는 섹션 8이 "Work Completed"로, 섹션 9가 "Context for Continuing Work"로 변경되어 연속성을 보장한다.

### 분석 스크래치패드

`<analysis>` 태그는 모델이 요약 품질을 높이기 위해 사용하는 초안 작성 공간이다. `formatCompactSummary()` 함수가 이를 제거하고 `<summary>` 태그를 읽기 좋은 섹션 헤더로 변환한다.

```typescript
export function formatCompactSummary(summary: string): string {
  let formattedSummary = summary
  formattedSummary = formattedSummary.replace(/<analysis>[\s\S]*?<\/analysis>/, '')
  const summaryMatch = formattedSummary.match(/<summary>([\s\S]*?)<\/summary>/)
  if (summaryMatch) {
    const content = summaryMatch[1] || ''
    formattedSummary = formattedSummary.replace(
      /<summary>[\s\S]*?<\/summary>/,
      `Summary:\n${content.trim()}`,
    )
  }
  return formattedSummary.trim()
}
```

### 자율 모드 컴팩션

프로액티브/KAIROS 모드에서 컴팩션이 발생하면, 후속 요약 메시지에 자율 모드 유지 지침이 추가된다.

```typescript
if ((feature('PROACTIVE') || feature('KAIROS')) && proactiveModule?.isProactiveActive()) {
  continuation += `
You are running in autonomous/proactive mode. This is NOT a first wake-up — you were already working autonomously before compaction. Continue your work loop: pick up where you left off based on the summary above. Do not greet the user or ask what to work on.`
}
```

---

## 7. 에이전트별 프롬프트

### 메인 에이전트 vs 서브에이전트

메인 세션은 `getSystemPrompt()`의 전체 프롬프트를 사용한다. 서브에이전트는 기본 에이전트 프롬프트에 환경 정보를 추가하는 방식으로 구성된다.

```typescript
export const DEFAULT_AGENT_PROMPT = `You are an agent for Claude Code, Anthropic's official CLI for Claude. Given the user's message, you should use the tools available to complete the task. Complete the task fully—don't gold-plate, but don't leave it half-done. When you complete the task, respond with a concise report covering what was done and any key findings — the caller will relay this to the user, so it only needs the essentials.`
```

`enhanceSystemPromptWithEnvDetails()` 함수가 서브에이전트 프롬프트에 환경 정보와 추가 지침을 부착한다.

```typescript
export async function enhanceSystemPromptWithEnvDetails(
  existingSystemPrompt: string[],
  model: string,
  additionalWorkingDirectories?: string[],
  enabledToolNames?: ReadonlySet<string>,
): Promise<string[]> {
  const notes = `Notes:
- Agent threads always have their cwd reset between bash calls, as a result please only use absolute file paths.
- In your final response, share file paths (always absolute, never relative) that are relevant to the task.
- For clear communication with the user the assistant MUST avoid using emojis.
- Do not use a colon before tool calls.`
  // ...
  return [...existingSystemPrompt, notes, ...discoverSkillsGuidance, envInfo]
}
```

서브에이전트에는 메인 세션의 코딩 지침, 행동 주의 지침, 톤/스타일 지침이 포함되지 않는다. 대신 절대 경로 사용, 이모지 금지 등 간결한 행동 규칙만 전달된다.

### 프로액티브/자율 에이전트

프로액티브 모드가 활성화되면 `getSystemPrompt()`이 완전히 다른 경로를 탄다. 간소화된 프롬프트에 자율 작업 전용 섹션이 추가된다.

```typescript
if ((feature('PROACTIVE') || feature('KAIROS')) && proactiveModule?.isProactiveActive()) {
  return [
    `\nYou are an autonomous agent. Use the available tools to do useful work.\n\n${CYBER_RISK_INSTRUCTION}`,
    getSystemRemindersSection(),
    await loadMemoryPrompt(),
    envInfo,
    getLanguageSection(settings.language),
    getMcpInstructionsSection(mcpClients),
    getScratchpadInstructions(),
    getFunctionResultClearingSection(model),
    SUMMARIZE_TOOL_RESULTS_SECTION,
    getProactiveSection(),
  ].filter(s => s !== null)
}
```

`getProactiveSection()`은 자율 모드에 특화된 상세한 행동 가이드를 포함한다.

- **Tick 처리**: `<tick>` 프롬프트를 "당신은 깨어 있습니다, 이제 무엇을?"로 처리
- **Pacing**: `Sleep` 도구로 대기 시간 제어, 프롬프트 캐시 5분 만료 고려
- **첫 기동**: 사용자에게 간단히 인사하고 방향을 물어봄 (자발적 탐색 금지)
- **행동 편향**: 확인 요청보다 자체 판단으로 행동
- **터미널 포커스 감지**: 포커스되면 협력적, 언포커스면 자율적으로 동작

### 검증 에이전트

`VERIFICATION_AGENT_TYPE`으로 스폰되는 검증 에이전트는 별도의 서브에이전트 유형이다. 메인 에이전트 프롬프트에서 검증 프로토콜이 설명된다.

```typescript
`The contract: when non-trivial implementation happens on your turn, independent adversarial verification must happen before you report completion... Spawn the ${AGENT_TOOL_NAME} tool with subagent_type="${VERIFICATION_AGENT_TYPE}".`
```

비사소한 구현(3개 이상 파일 수정, 백엔드/API 변경, 인프라 변경)에 대해 독립 검증이 의무화되며, 자체 검사는 대체물로 인정되지 않는다. FAIL 시 수정 후 재검증, PASS 시 2-3개 명령 재실행으로 교차 확인하는 엄격한 프로토콜이다.

### Fork 서브에이전트

`isForkSubagentEnabled()`가 true이면 Agent 도구의 설명이 "포크" 패러다임으로 변경된다.

```typescript
function getAgentToolSection(): string {
  return isForkSubagentEnabled()
    ? `Calling ${AGENT_TOOL_NAME} without a subagent_type creates a fork, which runs in the background and keeps its tool output out of your context — so you can keep chatting with the user while it works.`
    : `Use the ${AGENT_TOOL_NAME} tool with specialized agents when the task at hand matches the agent's description.`
}
```

포크는 백그라운드에서 실행되어 메인 컨텍스트 윈도우를 보호하며, 포크 내부에서는 재위임하지 않고 직접 실행하도록 지시된다.

---

## 부록: MCP 서버 지침

MCP(Model Context Protocol) 서버가 연결되면 각 서버의 지침이 시스템 프롬프트에 포함된다.

```typescript
function getMcpInstructions(mcpClients: MCPServerConnection[]): string | null {
  const connectedClients = mcpClients.filter(
    (client): client is ConnectedMCPServer => client.type === 'connected',
  )
  const clientsWithInstructions = connectedClients.filter(
    client => client.instructions,
  )
  if (clientsWithInstructions.length === 0) return null
  return `# MCP Server Instructions\n\n...${instructionBlocks}`
}
```

`isMcpInstructionsDeltaEnabled()` 플래그가 활성화되면, MCP 지침이 시스템 프롬프트 대신 `mcp_instructions_delta` 첨부 파일로 전달된다. 이는 MCP 서버의 늦은 연결이 프롬프트 캐시를 파괴하는 것을 방지하기 위한 최적화이다.

---

## 부록: 스크래치패드 디렉터리

세션별 임시 파일 디렉터리가 활성화된 경우 해당 지침이 추가된다.

```typescript
export function getScratchpadInstructions(): string | null {
  if (!isScratchpadEnabled()) return null
  const scratchpadDir = getScratchpadDir()
  return `# Scratchpad Directory
IMPORTANT: Always use this scratchpad directory for temporary files instead of \`/tmp\`...
\`${scratchpadDir}\``
}
```

스크래치패드는 세션별로 격리되며, 사용자 프로젝트와 분리되어 권한 프롬프트 없이 자유롭게 사용할 수 있다.

---

## 부록: 출력 스타일 시스템

`getOutputStyleSection()` 함수는 사용자가 선택한 출력 스타일을 프롬프트에 반영한다.

```typescript
function getOutputStyleSection(
  outputStyleConfig: OutputStyleConfig | null,
): string | null {
  if (outputStyleConfig === null) return null
  return `# Output Style: ${outputStyleConfig.name}
${outputStyleConfig.prompt}`
}
```

출력 스타일이 설정되면 인트로 섹션도 변경된다. "소프트웨어 엔지니어링 작업을 돕는" 대신 "Output Style에 따라 응답하는" 에이전트로 역할이 재정의된다. `keepCodingInstructions` 플래그에 따라 코딩 지침 포함 여부가 결정된다.

---

## 요약

Claude Code의 시스템 프롬프트는 단일 문자열이 아닌, 런타임 조건에 따라 동적으로 조립되는 모듈식 구조체이다. 핵심 설계 원리는 다음과 같다.

1. **캐시 효율 극대화**: 정적/동적 분리, 경계 마커, 섹션별 메모이제이션으로 API 비용을 절감한다.
2. **최소 필요 지침**: 활성화된 도구와 기능에 관련된 지침만 포함하여 프롬프트 크기를 최소화한다.
3. **안전성 우선**: 사이버 리스크 지침, 행동 주의 지침, 보안 코딩 지침이 프롬프트의 기반을 이룬다.
4. **모델 특화 보정**: `@[MODEL LAUNCH]` 태그로 모델별 행동 특성 보정 지침을 관리한다.
5. **에이전트 계층**: 메인 세션, 서브에이전트, 프로액티브 에이전트, 검증 에이전트 각각에 맞는 프롬프트 변형을 제공한다.

관련 핵심 파일:
- `src/constants/prompts.ts` — 시스템 프롬프트 조립의 중심
- `src/constants/systemPromptSections.ts` — 섹션 캐싱 메커니즘
- `src/constants/cyberRiskInstruction.ts` — 보안 행동 지침
- `src/memdir/memdir.ts` — 메모리 시스템 프롬프트
- `src/services/compact/prompt.ts` — 컴팩션 프롬프트
