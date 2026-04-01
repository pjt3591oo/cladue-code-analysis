---
layout: default
title: "빌드 시스템 & 성능 최적화 분석"
description: "Claude Code CLI의 esbuild 빌드 파이프라인, 성능 최적화 전략, 프로파일링 상세 분석"
---

# 빌드 시스템 & 성능 최적화 분석

Claude Code CLI는 Anthropic 내부에서는 Bun 런타임으로 실행되지만, 외부 공개 빌드에서는 Node.js 기반으로 동작한다. 이 문서에서는 `build.mjs`를 중심으로 한 빌드 파이프라인, TypeScript 설정, Feature Flag 시스템, 그리고 다양한 성능 최적화 전략을 심층적으로 분석한다.

---

## 1. 빌드 파이프라인 상세 분석

### 1.1 esbuild 비번들 전략 (bundle: false)

Claude Code의 빌드 시스템은 의도적으로 **번들링을 하지 않는** 전략을 채택한다. `build.mjs` 파일의 핵심 esbuild 설정은 다음과 같다:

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
    'MACRO.PACKAGE_URL': JSON.stringify(pkg.homepage || '...'),
    'MACRO.NATIVE_PACKAGE_URL': JSON.stringify('...'),
    'MACRO.FEEDBACK_CHANNEL': JSON.stringify('...'),
  },
  logLevel: 'warning',
});
```

`bundle: false`를 사용하는 이유는 다음과 같다:

- **디렉토리 구조 보존**: `src/` 아래의 파일 구조가 그대로 `dist/`에 미러링된다. 이는 디버깅 시 소스 맵 없이도 파일 위치를 즉시 파악할 수 있게 해 준다.
- **플러그인 제약 회피**: esbuild의 플러그인은 번들 모드에서만 동작하므로, 비번들 모드를 선택하고 후처리(post-processing) 단계에서 `bun:bundle`과 `bun:ffi` 임포트를 직접 치환한다.
- **증분 빌드 친화성**: 개별 파일 단위의 트랜스파일만 수행하므로, 변경된 파일만 재컴파일하는 구조로 확장 가능하다.
- **MACRO 치환**: `MACRO.VERSION`, `MACRO.PACKAGE_URL` 등의 빌드 타임 상수가 `define` 옵션을 통해 실제 값으로 치환된다.

### 1.2 7단계 빌드 프로세스 상세

`build.mjs`의 전체 빌드 프로세스는 다음 7개 단계로 구성된다.

#### Step 0: Clean (이전 빌드 정리)

```javascript
if (existsSync(DIST)) {
  rmSync(DIST, { recursive: true });
}
```

이전 `dist/` 디렉토리를 완전히 제거하여 깔끔한 빌드를 보장한다.

#### Step 1: Discover (소스 파일 탐색)

`walkDir()` 함수가 `src/`와 `vendor/` 디렉토리를 재귀적으로 순회하면서 모든 `.ts`와 `.tsx` 파일을 수집한다. `node_modules`, `dist`, `.git`, `typings` 디렉토리는 명시적으로 제외된다.

#### Step 2: Transpile (TypeScript -> JavaScript 변환)

esbuild가 `bundle: false` 모드로 모든 파일을 ESM JavaScript로 트랜스파일한다. JSX는 `automatic` 모드(React 17+ JSX 트랜스폼)로 처리된다.

#### Step 3: Post-processing (후처리 — 4개 하위 단계)

**Step 3a: bun:bundle / bun:ffi 시임 치환**

Bun 전용 모듈 임포트를 Node.js 호환 코드로 교체한다:

```javascript
const BUN_BUNDLE_SHIM = `const feature = (name) => false;`;
```

이 시임이 핵심이다. 외부 빌드에서 `feature()` 함수는 항상 `false`를 반환한다. 이를 통해 Bun 내부 전용 기능이 데드 코드 제거(DCE) 대상이 된다. `bun:ffi` 시임은 `dlopen`, `ptr`, `toBuffer` 등의 FFI 함수를 no-op으로 대체한다.

**Step 3b: bare src/ 임포트 경로 재작성**

TypeScript의 `baseUrl` 기반 경로(`import ... from 'src/utils/foo.js'`)를 Node.js가 이해할 수 있는 상대 경로(`./utils/foo.js`)로 변환한다. 정적 임포트와 동적 `import()` 표현식 모두 처리된다.

**Step 3c: .jsx -> .js 확장자 수정**

esbuild가 `.tsx` 파일을 `.js`로 출력하지만, 일부 임포트가 `.jsx` 확장자를 명시적으로 참조하는 경우가 있다. 이를 `.js`로 통일한다. 추가로 `.d.ts` 임포트(타입 전용)도 런타임에서 유효하지 않으므로 제거된다.

**Step 3d: 누락 모듈 스텁 생성**

공개 소스에서 제거된 Anthropic 내부 모듈에 대해 빈 ES 모듈 스텁을 자동 생성한다:

```javascript
writeFileSync(resolved, '// Auto-generated empty stub for missing internal module\nexport default null;\n');
```

#### Step 4: Asset Copy (비-TS 자산 복사)

JSON, Markdown, YAML, HTML, CSS, SVG, PNG 등의 자산 파일을 `dist/`로 복사한다.

#### Step 5: Entry Point (진입점 생성)

루트 `cli.js` 파일을 생성하여 `dist/src/entrypoints/cli.js`를 로드하는 진입점으로 삼는다:

```javascript
writeFileSync(join(__dirname, 'cli.js'), `#!/usr/bin/env node
import './dist/src/entrypoints/cli.js';
`);
```

### 1.3 내부 패키지 시임 (Step 3e)

런타임에서 `@ant/*` 및 내부 패키지의 bare specifier 해석을 위해, `node_modules/`에 스텁 패키지를 생성한다. 대상 패키지 목록은 다음과 같다:

- `@ant/claude-for-chrome-mcp` — Chrome 브라우저 MCP 통합
- `@ant/computer-use-input` — 컴퓨터 사용 입력 처리
- `@ant/computer-use-mcp` (+ `/types`, `/sentinelApps`) — 컴퓨터 사용 MCP 서버
- `@ant/computer-use-swift` — macOS Swift 기반 컴퓨터 조작
- `@anthropic-ai/claude-agent-sdk` — 에이전트 SDK
- `@anthropic-ai/sandbox-runtime` — 샌드박스 런타임
- `image-processor-napi`, `audio-capture-napi`, `url-handler-napi`, `color-diff-napi` — 네이티브 NAPI 모듈

각 스텁 패키지는 `package.json`과 `index.js`를 포함하며, `export default null`을 반환한다.

---

## 2. TypeScript 설정 분석

### 2.1 ESNext + ESM + bundler moduleResolution

`tsconfig.json`의 핵심 설정:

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
    "isolatedModules": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

- **target/module: ESNext** — 최신 ECMAScript 기능을 그대로 유지하여 esbuild가 필요한 다운레벨링만 수행한다.
- **moduleResolution: bundler** — 번들러 해석 전략을 사용하여 `allowImportingTsExtensions`와 함께 `.ts` 확장자 임포트를 허용한다. 이는 Bun의 모듈 해석 방식과 호환된다.
- **noEmit: true** — TypeScript 컴파일러는 타입 체크만 수행하고, 실제 출력은 esbuild가 담당한다.
- **isolatedModules: true** — 파일 단위 트랜스파일(esbuild 방식)과의 호환성을 보장한다.

### 2.2 경로 별칭 (Path Aliases)

```json
{
  "paths": {
    "@ant/claude-for-chrome-mcp": ["./src/typings/@ant/claude-for-chrome-mcp/index.d.ts"],
    "@ant/computer-use-input": ["./src/typings/@ant/computer-use-input/index.d.ts"],
    "@ant/computer-use-mcp": ["./src/typings/@ant/computer-use-mcp/index.d.ts"],
    "bun:bundle": ["./src/typings/bun-bundle.d.ts"],
    "bun:ffi": ["./src/typings/bun-ffi.d.ts"],
    "src/*": ["./src/*"]
  }
}
```

세 종류의 경로 별칭이 존재한다:

1. **@ant/* 패키지**: Anthropic 내부 패키지의 타입 정의를 `src/typings/` 디렉토리에서 로컬로 제공한다.
2. **bun:bundle / bun:ffi**: Bun 전용 모듈의 타입 정의를 커스텀 `.d.ts` 파일로 제공한다.
3. **src/***: `baseUrl: "."`과 결합하여 프로젝트 루트 기준 절대 임포트를 가능하게 한다.

### 2.3 strict: false 선택 이유

```json
{
  "strict": false,
  "noImplicitAny": false,
  "noUnusedLocals": false,
  "noUnusedParameters": false,
  "skipLibCheck": true
}
```

Claude Code는 의도적으로 strict 모드를 비활성화한다. 이는 다음과 같은 이유로 추정된다:

- **점진적 마이그레이션**: 대규모 코드베이스를 strict 모드로 한 번에 전환하기 어렵다.
- **동적 패턴 허용**: `feature()` 기반 조건부 `require()`와 같은 패턴에서 암시적 `any` 타입이 필연적으로 발생한다.
- **빌드 타임 DCE 호환**: `feature()` 가드 내부의 `require()` 반환값은 타입 단언(`as typeof import(...)`)으로 처리되며, strict 모드에서는 이러한 패턴이 더 많은 타입 오류를 유발한다.
- **skipLibCheck**: 내부 패키지 타입 정의가 불완전할 수 있으므로 라이브러리 타입 검사를 건너뛴다.

---

## 3. Feature Flag 시스템

### 3.1 bun:bundle feature() 함수

Feature Flag 시스템의 핵심은 `bun:bundle` 모듈의 `feature()` 함수이다:

```typescript
// src/typings/bun-bundle.d.ts
declare module 'bun:bundle' {
  export function feature(name: string): boolean;
}
```

**Bun 내부 빌드**: `feature()` 함수가 빌드 타임에 평가되어, 활성화된 플래그는 `true`로, 비활성화된 플래그는 `false`로 인라인된다. Bun의 DCE(Dead Code Elimination)가 `false` 분기를 완전히 제거한다.

**외부 빌드 (Node.js)**: `build.mjs`의 시임이 `feature()` 함수를 항상 `false`를 반환하도록 교체한다:

```javascript
const BUN_BUNDLE_SHIM = `const feature = (name) => false;`;
```

이를 통해 모든 내부 전용 코드 경로가 외부 빌드에서 사실상 죽은 코드가 된다. JavaScript 엔진은 `if (false)` 블록을 최적화하여 제거할 수 있다.

### 3.2 Feature Flag 사용 패턴

Feature Flag는 두 가지 주요 패턴으로 사용된다:

**패턴 1: 조건부 require (지연 로딩 + DCE)**

```typescript
const coordinatorModeModule = feature('COORDINATOR_MODE')
  ? require('./coordinator/coordinatorMode.js') as typeof import('./coordinator/coordinatorMode.js')
  : null;
```

`feature()` 호출이 인라인 위치에 있어야 Bun의 DCE가 올바르게 동작한다. 변수에 할당하면 DCE 복잡도 임계값을 초과할 수 있다.

**패턴 2: 가드 조건문**

```typescript
if (feature('KAIROS') || feature('KAIROS_CHANNELS')) {
  // Kairos 관련 로직
}
```

### 3.3 주요 Feature Flag 목록

소스 코드에서 발견된 Feature Flag는 약 50개 이상이며, 주요 항목은 다음과 같다:

| 플래그 | 카테고리 | 설명 |
|--------|----------|------|
| KAIROS | 코어 | Assistant 모드, 세션 트랜스크립트, 팀 컨텍스트 |
| KAIROS_BRIEF | 코어 | Brief 모드 (간결한 사용자 알림) |
| KAIROS_CHANNELS | 코어 | 채널 기반 알림 시스템 |
| KAIROS_DREAM | 코어 | Dream 모드 (배경 세션) |
| KAIROS_GITHUB_WEBHOOKS | 코어 | GitHub 웹훅 구독 |
| BUDDY | UI | Companion 캐릭터 시스템 |
| COORDINATOR_MODE | 에이전트 | 멀티에이전트 조정 |
| ULTRAPLAN | 계획 | 울트라 계획 모드 |
| VOICE_MODE | 입력 | 음성 입출력 |
| DAEMON | 인프라 | 백그라운드 데몬 프로세스 |
| BRIDGE_MODE | 원격 | 원격 제어 브리지 |
| CHICAGO_MCP | MCP | 컴퓨터 사용 MCP 서버 |
| TRANSCRIPT_CLASSIFIER | 보안 | 트랜스크립트 기반 자동 권한 분류 |
| BASH_CLASSIFIER | 보안 | Bash 명령어 안전성 분류 |
| TREE_SITTER_BASH_SHADOW | 보안 | Tree-sitter 기반 Bash 파싱 |
| CACHED_MICROCOMPACT | 성능 | 캐시된 마이크로컴팩트 |
| CONTEXT_COLLAPSE | 성능 | 컨텍스트 축소 |
| HISTORY_SNIP | 성능 | 히스토리 스니핑 |
| TOKEN_BUDGET | 성능 | 토큰 예산 추적 |
| PROMPT_CACHE_BREAK_DETECTION | 성능 | 프롬프트 캐시 브레이크 탐지 |

---

## 4. 성능 최적화 전략

### 4.1 동적 import (지연 로딩)

Claude Code는 시작 시간 최적화를 위해 동적 `import()`를 광범위하게 활용한다. `setup.ts`에서 확인할 수 있는 패턴:

```typescript
// 플러그인 훅 비동기 로드
void import('./utils/plugins/loadPluginHooks.js').then(m => {
  if (!skipPluginPrefetch) {
    void m.loadPluginHooks()
    m.setupPluginHookHotReload()
  }
})

// 커밋 어트리뷰션 — setImmediate로 첫 렌더 이후로 지연
if (feature('COMMIT_ATTRIBUTION')) {
  setImmediate(() => {
    void import('./utils/attributionHooks.js').then(
      ({ registerAttributionHooks }) => {
        registerAttributionHooks()
      },
    )
  })
}
```

`setImmediate()`를 사용하여 git 서브프로세스 생성을 첫 렌더 이후로 명시적으로 지연시키는 점이 주목할 만하다. 이는 초기 렌더링 시간에 영향을 주지 않기 위한 설계이다.

`cli.tsx`의 진입점에서도 빠른 경로(fast-path)를 위해 동적 import를 적극 활용한다:

```typescript
if (feature('DAEMON') && args[0] === '--daemon-worker') {
  const { runDaemonWorker } = await import('../daemon/workerRegistry.js');
  await runDaemonWorker(args[1]);
  return;
}
```

데몬 워커, 브리지 모드, 컴퓨터 사용 MCP 서버 등은 CLI 인자에 따라 조건부로 로드되어, 불필요한 모듈 로딩을 방지한다.

### 4.2 Memoization 패턴

`lodash-es/memoize`를 활용한 메모이제이션이 프로젝트 전반에 걸쳐 사용된다:

```typescript
// src/context.ts
export const getGitStatus = memoize(async (): Promise<string | null> => { ... })
export const getSystemContext = memoize((...) => { ... })
export const getUserContext = memoize((...) => { ... })
```

```typescript
// src/commands.ts
const COMMANDS = memoize((): Command[] => [ ... ])
```

```typescript
// src/services/analytics/growthbook.ts
const getGrowthBookClient = memoize((...) => { ... })
export const initializeGrowthBook = memoize((...) => { ... })
```

메모이제이션은 특히 다음 영역에서 중요하다:
- **Git 상태 조회**: 파일시스템 작업 비용 절감
- **GrowthBook 클라이언트**: 실험 설정 캐싱
- **설정 로드**: 디스크 I/O 최소화
- **명령어 목록**: 한 번 구성하면 재사용

### 4.3 프로파일 체크포인트

`src/utils/startupProfiler.ts`는 시작 성능을 측정하기 위한 정교한 프로파일링 시스템을 제공한다:

```typescript
const PHASE_DEFINITIONS = {
  import_time: ['cli_entry', 'main_tsx_imports_loaded'],
  init_time: ['init_function_start', 'init_function_end'],
  settings_time: ['eagerLoadSettings_start', 'eagerLoadSettings_end'],
  total_time: ['cli_entry', 'main_after_run'],
} as const
```

**두 가지 모드**:
1. **샘플링 로깅**: ANT 사용자 100%, 외부 사용자 0.5% 비율로 Statsig에 성능 데이터 전송
2. **상세 프로파일링**: `CLAUDE_CODE_PROFILE_STARTUP=1` 환경변수 설정 시, 메모리 스냅샷을 포함한 전체 보고서 생성

```typescript
export function profileCheckpoint(name: string): void {
  if (!SHOULD_PROFILE) return
  const perf = getPerformance()
  perf.mark(name)
  if (DETAILED_PROFILING) {
    memorySnapshots.push(process.memoryUsage())
  }
}
```

프로파일링이 비활성화된 사용자에게는 비용이 전혀 발생하지 않도록 함수 첫 줄에서 early return한다. `setup.ts`에서는 `profileCheckpoint('setup_before_prefetch')`와 `profileCheckpoint('setup_after_prefetch')` 같은 체크포인트로 프리페치 단계의 소요 시간을 정밀하게 측정한다.

### 4.4 MDM/Keychain 병렬 프리페칭

`setup.ts`에서 확인할 수 있는 프리페치 전략:

```typescript
profileCheckpoint('setup_before_prefetch')

// 플러그인 명령어 프리로드
void getCommands(getProjectRoot())

// 플러그인 훅 프리로드 + 핫 리로드 설정
void import('./utils/plugins/loadPluginHooks.js').then(m => {
  void m.loadPluginHooks()
  m.setupPluginHookHotReload()
})

// API 키 프리페치 (신뢰 확인 완료된 경우에만)
void prefetchApiKeyFromApiKeyHelperIfSafe(getIsNonInteractiveSession())

profileCheckpoint('setup_after_prefetch')
```

`void` 키워드로 프라미스를 명시적으로 무시하여, 프리페치가 메인 흐름을 차단하지 않도록 한다. `prefetchApiKeyFromApiKeyHelperIfSafe`는 macOS Keychain 접근이 포함될 수 있으며, 이를 병렬로 실행하여 I/O 대기 시간을 최소화한다.

프리페치에는 `--bare` 모드 최적화도 포함된다:

```typescript
const skipPluginPrefetch = (getIsNonInteractiveSession() && ...) || isBareMode()
```

스크립팅/자동화 모드에서는 플러그인 프리페치, 릴리스 노트 체크, 세션 파일 분석 등을 모두 건너뛰어 최소 오버헤드를 달성한다.

### 4.5 프롬프트 캐싱

Claude API의 프롬프트 캐싱과 관련된 Feature Flag가 여러 개 존재한다:

- **CACHED_MICROCOMPACT**: 컴팩트 작업에서 캐시된 콘텐츠를 마이크로 수준으로 재사용
- **PROMPT_CACHE_BREAK_DETECTION**: 프롬프트 캐시가 의도치 않게 깨지는 상황을 탐지

`src/services/api/claude.ts`에서 이러한 기능이 API 호출 레벨에서 통합되어, 동일한 시스템 프롬프트와 이전 대화 내역에 대한 API 토큰 비용을 절감한다.

---

## 5. 렌더링 성능

### 5.1 Blit 최적화

`src/ink/screen.ts`의 `blitRegion()` 함수는 화면 버퍼 간 영역 복사를 최적화한다:

```typescript
export function blitRegion(
  dst: Screen,
  src: Screen,
  regionX: number,
  regionY: number,
  maxX: number,
  maxY: number,
): void {
  // Fast path: 전체 너비 행을 동일한 stride로 복사
  if (regionX === 0 && maxX === src.width && src.width === dst.width) {
    const srcStart = regionY * srcStride;
    const totalBytes = (maxY - regionY) * srcStride;
    dstCells.set(srcCells.subarray(srcStart, srcStart + totalBytes), srcStart);
  } else {
    // Per-row copy: 부분 너비 또는 stride 불일치 시
    for (let y = regionY; y < maxY; y++) {
      dstCells.set(srcCells.subarray(...), dstRowCI);
    }
  }
}
```

`TypedArray.set()`의 단일 호출로 전체 행 범위를 복사하는 fast path와, 부분 너비를 위한 행 단위 복사를 구분한다. 셀 데이터는 `Int32Array` 기반의 packed 포맷으로 저장되어, 셀당 2개의 Int32(8바이트)만 사용한다.

**CharPool 인터닝**: 문자열 비교 대신 정수 비교를 사용하기 위해, 모든 문자를 `CharPool`에 인터닝한다:

```typescript
export class CharPool {
  private strings: string[] = [' ', '']
  private ascii: Int32Array = initCharAscii()

  intern(char: string): number {
    if (char.length === 1) {
      const code = char.charCodeAt(0)
      if (code < 128) {
        const cached = this.ascii[code]!
        if (cached !== -1) return cached
        // ...
      }
    }
    // Map fallback for non-ASCII
  }
}
```

ASCII 문자에 대해 `Int32Array` 기반의 직접 인덱싱 fast path를 제공하여, `Map.get()` 호출을 회피한다. 공유 풀을 사용하므로 `blitRegion`에서 ID 재인터닝 없이 직접 복사가 가능하다.

### 5.2 Dirty 플래그와 Damage 트래킹

**Screen Damage**: 각 Screen 객체는 `damage: Rectangle | undefined` 속성을 가진다. 렌더링 중 셀이 기록되면 damage 영역이 확장되고, `diff()` 함수는 damage 영역 내부만 순회하여 변경된 셀을 찾는다.

**Yoga Layout Dirty 플래그**: `src/native-ts/yoga-layout/index.ts`에서 구현된 레이아웃 캐시 시스템:

```typescript
// Dirty-flag layout cache
// Re-layout bench: dirty one leaf, recompute root
// 성능: 2.7x → 1.1x (clean siblings skip straight through)
_hasL = false  // layout 캐시 유효 여부
_hasM = false  // measure 캐시 유효 여부

markDirty(): void {
  this.isDirty_ = true
  if (this.parent && !this.parent.isDirty_) this.parent.markDirty()
}
```

핵심 최적화는 **Flex Basis 캐시**이다:

```typescript
// 500-message content container is dirty, its 499 clean
// children each get measured ~20x as the dirty chain's measure/layout
// passes cascade. Basis cache short-circuits at the child boundary.
_fbBasis = NaN
_fbOwnerW = NaN
_fbGen = -1  // 세대 기반 캐시 무효화
```

500개 메시지 컨테이너에서 하나의 리프만 dirty일 때, 나머지 499개의 clean 자식 노드는 flex basis 캐시 덕분에 재계산을 건너뛴다. 세대(generation) 기반 캐시 무효화를 사용하여, 같은 `calculateLayout` 호출 내에서는 fresh mount도 캐시 히트를 얻는다(105k 방문 -> ~10k).

다중 엔트리 레이아웃 캐시도 구현되어 있다:

```typescript
// Multi-entry layout cache — 4 slots (upstream yoga uses 16)
// Packed as flat arrays to avoid per-entry object allocs
_cIn: Float64Array | null = null  // 8 floats per entry
_cOut: Float64Array | null = null // 2 floats per entry (w, h)
```

### 5.3 Screen 버퍼 재사용

Screen 객체는 `resetScreen()` 호출 시 새 배열을 할당하지 않고 기존 TypedArray를 0으로 채운다. `softWrap`, `noSelect`, `damage` 등의 메타데이터도 프레임마다 리셋된다. 이를 통해 GC 압력을 최소화한다.

`HyperlinkPool`과 `CharPool`은 Screen 간 공유되어, blit 작업에서 ID 기반 직접 복사가 가능하다.

### 5.4 React Compiler 호환성

Claude Code의 소스 코드에서 250개 이상의 `.tsx` 파일에 `react/compiler-runtime` 임포트가 존재한다:

```typescript
import { c as _c } from "react/compiler-runtime";
```

이는 React Compiler(이전 명칭: React Forget)가 적용되었음을 의미한다. React Compiler는 다음을 자동화한다:

- **자동 메모이제이션**: `useMemo`, `useCallback` 없이도 불필요한 재렌더링 방지
- **세밀한 의존성 추적**: 컴파일 타임에 각 컴포넌트의 의존성을 분석하여, 변경된 의존성이 없으면 재렌더링을 건너뜀

이는 250개 이상의 컴포넌트에 걸쳐 적용되어 있으며, 터미널 UI의 60fps 렌더링 목표를 달성하는 데 기여한다. Ink 기반의 터미널 렌더링에서 Yoga 레이아웃 + Screen diff + React Compiler가 결합되어, 변경된 셀만 효율적으로 업데이트하는 파이프라인을 구성한다.

### 5.5 Lazy Schema 패턴

`src/utils/lazySchema.js`를 통한 Zod 스키마 지연 초기화 패턴도 성능에 기여한다:

```typescript
export const ModelUsageSchema = lazySchema(() =>
  z.object({ ... })
)
```

SDK 엔트리포인트의 `coreSchemas.ts`에서 20개 이상의 스키마가 이 패턴으로 정의되어 있으며, 실제 검증이 필요할 때까지 스키마 객체 생성을 지연시킨다. 이는 모듈 로드 시간을 직접적으로 절감한다.

---

## 결론

Claude Code의 빌드 시스템과 성능 최적화는 몇 가지 핵심 원칙을 일관되게 따른다:

1. **빌드 타임 결정**: Feature Flag를 통해 코드 경로를 빌드 타임에 결정하고, 불필요한 코드를 제거한다.
2. **지연 실행**: 동적 import, lazy schema, memoization을 통해 실제 필요 시점까지 작업을 미룬다.
3. **최소 할당**: TypedArray 재사용, 문자열 인터닝, flat array 캐시 등으로 GC 압력을 최소화한다.
4. **정밀 측정**: 프로파일 체크포인트와 샘플링 기반 텔레메트리로 성능을 지속적으로 모니터링한다.
5. **조건부 최적화**: `--bare` 모드, 샘플링 비율, 환경변수 기반 프로파일링 등으로 상황에 맞는 최적화 수준을 적용한다.
