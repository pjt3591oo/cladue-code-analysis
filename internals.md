---
layout: default
title: "내부 시스템 심층 분석"
description: "Claude Code CLI의 CCR 프록시, 네이티브 모듈, 키바인딩, 컨텍스트 관리, 출력 스타일 분석"
---

# 내부 시스템 심층 분석

이 문서는 Claude Code CLI의 핵심 내부 시스템을 분석한다. 업스트림 프록시 아키텍처, 순수 TypeScript 네이티브 모듈 포트, 키바인딩 엔진, 컨텍스트 관리 계층, 출력 스타일 시스템, 직접 연결 서버, 세션 히스토리 API를 다룬다.

---

## 1. CCR 업스트림 프록시

CCR(Claude Code Remote) 세션 컨테이너 내에서 실행될 때, 업스트림 프록시 시스템은 에이전트 서브프로세스(curl, gh, kubectl 등)의 HTTPS 트래픽을 안전하게 중계한다. 이 시스템은 `src/upstreamproxy/upstreamproxy.ts`와 `src/upstreamproxy/relay.ts` 두 모듈로 구성된다.

### 1.1 초기화 흐름

`initUpstreamProxy()` 함수는 CLI 시작 시 한 번 호출되며, 다음 6단계를 순차 실행한다:

1. **세션 토큰 읽기**: `/run/ccr/session_token` 파일에서 토큰을 로드한다.
2. **ptrace 차단**: `prctl(PR_SET_DUMPABLE, 0)`으로 같은 UID의 ptrace를 막아, 프롬프트 인젝션을 통한 `gdb -p $PPID` 공격에서 힙 메모리의 토큰 탈취를 방지한다.
3. **CA 인증서 다운로드**: MITM 프록시의 CA 인증서를 서버에서 가져와 시스템 CA 번들과 결합한다.
4. **로컬 릴레이 시작**: CONNECT-over-WebSocket 릴레이를 localhost에서 기동한다.
5. **토큰 파일 삭제**: 릴레이가 확인된 후에야 토큰 파일을 unlink한다. 토큰은 힙에만 남는다.
6. **환경변수 노출**: `HTTPS_PROXY`, `SSL_CERT_FILE` 등을 설정해 모든 서브프로세스가 프록시를 경유하도록 한다.

ptrace 방지의 핵심 코드는 Bun의 FFI를 통해 libc를 직접 호출한다:

```typescript
const ffi = require('bun:ffi') as typeof import('bun:ffi')
const lib = ffi.dlopen('libc.so.6', {
  prctl: {
    args: ['int', 'u64', 'u64', 'u64', 'u64'],
    returns: 'int',
  },
} as const)
const PR_SET_DUMPABLE = 4
const rc = lib.symbols.prctl(PR_SET_DUMPABLE, 0n, 0n, 0n, 0n)
```

이 호출은 Linux 전용이며, 다른 플랫폼에서는 조용히 무시된다.

### 1.2 NO_PROXY 목록

프록시가 가로채지 않아야 하는 호스트 목록은 루프백, RFC1918 사설망, IMDS 범위, 그리고 패키지 레지스트리를 포함한다. 특히 Anthropic API는 세 가지 형식으로 지정된다:

```typescript
'anthropic.com',      // apex domain 폴백
'.anthropic.com',     // Python urllib/httpx (서픽스 매칭)
'*.anthropic.com',    // Bun, curl, Go (글로브 매칭)
```

이는 런타임별로 `NO_PROXY` 파싱 방식이 다르기 때문이다. Python의 httpx/certifi는 위조된 CA를 신뢰하지 않으므로 MITM이 비-Bun 런타임을 깨뜨릴 수 있다.

### 1.3 CONNECT-over-WebSocket 릴레이

`relay.ts`의 릴레이는 localhost TCP에서 HTTP CONNECT 요청을 수신하고, WebSocket을 통해 CCR 업스트림 프록시 엔드포인트로 바이트를 터널링한다.

**왜 WebSocket인가?** CCR 인그레스는 GKE L7이며, path-prefix 라우팅을 사용한다. cdk-constructs에 `connect_matcher`가 없어서 raw CONNECT를 직접 라우팅할 수 없다. 세션 인그레스 터널(`tunnel.proto`)이 이미 같은 패턴을 사용하고 있다.

#### Protobuf 인코딩

바이트는 `UpstreamProxyChunk` protobuf 메시지로 감싼다. 단일 필드 메시지이므로 protobufjs 없이 수동 인코딩한다:

```typescript
export function encodeChunk(data: Uint8Array): Uint8Array {
  const len = data.length
  const varint: number[] = []
  let n = len
  while (n > 0x7f) {
    varint.push((n & 0x7f) | 0x80)
    n >>>= 7
  }
  varint.push(n)
  const out = new Uint8Array(1 + varint.length + len)
  out[0] = 0x0a  // tag = (1 << 3) | 2
  out.set(varint, 1)
  out.set(data, 1 + varint.length)
  return out
}
```

wire format은 `tag(0x0a) + varint(length) + data`이다. `message UpstreamProxyChunk { bytes data = 1; }`의 field_number=1, wire_type=2(length-delimited)이므로 tag는 `(1 << 3) | 2 = 0x0a`가 된다.

서버 측은 `gateway.NewWebSocketStreamAdapter`를 사용하므로, upgrade 요청에 `Content-Type: application/proto` 헤더가 필수다. 이 헤더가 없으면 서버가 `protojson.Unmarshal`을 시도하여 binary 청크를 파싱할 수 없다.

#### 연결 상태 머신

릴레이의 각 연결은 `ConnState`로 관리되며, 두 가지 페이즈로 동작한다:

- **Phase 1**: CONNECT 요청 헤더를 누적한다(`\r\n\r\n` 종료까지). 8KB를 초과하면 400을 반환한다.
- **Phase 2**: WebSocket이 열리면 클라이언트 바이트를 `MAX_CHUNK_BYTES`(512KB) 단위로 분할하여 WS로 전달한다.

TCP가 CONNECT와 ClientHello를 하나의 패킷으로 병합할 수 있으므로, WS 핸드셰이크 중 도착하는 바이트를 `pending` 버퍼에 저장하고 `ws.onopen` 시 플러시한다.

#### Bun vs Node 런타임 분기

릴레이는 Bun과 Node 양쪽을 모두 지원한다. Bun의 `sock.write()`는 partial write를 반환하므로 `writeBuf` 큐를 관리해야 하지만, Node의 `net.Socket`은 내부적으로 버퍼링한다:

```typescript
const relay =
  typeof Bun !== 'undefined'
    ? startBunRelay(opts.wsUrl, authHeader, wsAuthHeader)
    : await startNodeRelay(opts.wsUrl, authHeader, wsAuthHeader)
```

킵얼라이브는 30초 간격으로 빈 청크(`encodeChunk(new Uint8Array(0))`)를 전송한다. 사이드카의 idle timeout이 50초이므로 그 안에 핑을 보내야 한다.

---

## 2. 네이티브 TypeScript 모듈

Claude Code는 원래 Rust NAPI 모듈로 구현된 세 가지 핵심 기능을 순수 TypeScript로 포팅했다. 이를 통해 네이티브 의존성 없이 동일한 API를 제공한다.

### 2.1 color-diff: 구문 강조 diff 엔진

`src/native-ts/color-diff/index.ts`는 syntect+bat(Rust)의 구문 강조와 similar 크레이트의 단어 diff를 highlight.js와 npm diff 패키지로 대체한 포트다.

**지연 로딩 패턴**: highlight.js는 190개 이상의 언어 문법을 등록 시간에 로드하여 ~50MB, 100-200ms가 소요된다. 이를 피하기 위해 lazy 로딩한다:

```typescript
let cachedHljs: HLJSApi | null = null
function hljs(): HLJSApi {
  if (cachedHljs) return cachedHljs
  const mod = require('highlight.js')
  cachedHljs = 'default' in mod && mod.default ? mod.default : mod
  return cachedHljs!
}
```

이 패턴은 NAPI 래퍼가 `dlopen`에 사용하던 것과 동일하다. Windows CI에서 이전의 top-level import가 GC 일시정지를 유발하여 테스트 타임아웃이 발생했던 문제(`officialRegistry.test.ts`, PR #24150)를 해결했다.

**256색 팔레트 변환**: RGB를 xterm-256 팔레트로 근사하는 `ansi256FromRgb` 함수는 Rust의 `ansi_colours` 크레이트 알고리즘을 포팅했다. 6x6x6 큐브와 24단계 그레이 램프 후보를 비교하여 지각적으로 가장 가까운 인덱스를 선택한다:

```typescript
function ansi256FromRgb(r: number, g: number, b: number): number {
  const q = (c: number) =>
    c < 48 ? 0 : c < 115 ? 1 : c < 155 ? 2 : c < 195 ? 3 : c < 235 ? 4 : 5
  const qr = q(r), qg = q(g), qb = q(b)
  const cubeIdx = 16 + 36 * qr + 6 * qg + qb
  // 그레이 램프 후보와 큐브 후보의 거리를 비교
  const dCube = (r - cr) ** 2 + (g - cg) ** 2 + (b - cb) ** 2
  const dGrey = (r - greyRgb) ** 2 + (g - greyRgb) ** 2 + (b - greyRgb) ** 2
  return dGrey < dCube ? greyIdx : cubeIdx
}
```

**네이티브와의 차이점**: highlight.js의 문법은 syntect보다 범위가 좁아서, 일반 식별자와 `=`, `:` 같은 연산자는 스코프가 지정되지 않으므로 기본 전경색으로 렌더링된다. 그러나 출력 구조(줄 번호, 마커, 배경, 단어 diff)는 동일하다.

### 2.2 file-index: 퍼지 파일 검색

`src/native-ts/file-index/index.ts`는 Rust의 nucleo(Helix 에디터의 퍼지 매칭 엔진)를 TypeScript로 재구현했다.

**비트맵 사전 필터링**: 각 경로에 대해 a-z 소문자 비트맵을 미리 계산한다. 검색 시 O(1)로 needle의 모든 문자를 포함하지 않는 경로를 즉시 제거할 수 있다:

```typescript
private indexPath(i: number): void {
  const lp = this.paths[i]!.toLowerCase()
  this.lowerPaths[i] = lp
  let bits = 0
  for (let j = 0; j < len; j++) {
    const c = lp.charCodeAt(j)
    if (c >= 97 && c <= 122) bits |= 1 << (c - 97)
  }
  this.charBits[i] = bits
}
```

넓은 쿼리("test" 등)에서도 89%의 경로가 통과하지만, 희귀한 문자에서는 90% 이상을 즉시 거부하여 성능을 확보한다.

**스코어링 시스템**: nucleo의 fzf-v2 스타일 점수 상수를 사용한다:

| 상수 | 값 | 설명 |
|------|-----|------|
| `SCORE_MATCH` | 16 | 기본 매치 점수 |
| `BONUS_BOUNDARY` | 8 | 경로 구분자/언더스코어 뒤 매치 |
| `BONUS_CAMEL` | 6 | camelCase 경계 매치 |
| `BONUS_CONSECUTIVE` | 4 | 연속 문자 매치 |
| `BONUS_FIRST_CHAR` | 8 | 첫 문자 매치 |
| `PENALTY_GAP_START` | 3 | 갭 시작 페널티 |
| `PENALTY_GAP_EXTENSION` | 1 | 갭 확장 페널티 |

**스마트 케이스**: 쿼리가 모두 소문자면 대소문자 무시, 대문자가 포함되면 대소문자 구분 검색을 수행한다. 결과에서 "test"를 포함하는 경로에는 1.05배 페널티를 적용하여 비테스트 파일이 약간 더 높은 순위를 갖도록 한다.

**비동기 인덱싱**: `loadFromFileListAsync()`는 270k+ 파일의 대규모 인덱스에서 메인 스레드를 블로킹하지 않도록, `CHUNK_MS`(4ms) 간격으로 이벤트 루프에 양보한다:

```typescript
if ((i & 0xff) === 0xff && performance.now() - chunkStart > CHUNK_MS) {
  this.readyCount = i + 1
  await yieldToEventLoop()
  chunkStart = performance.now()
}
```

`readyCount`를 통해 빌드 중에도 이미 인덱싱된 접두사 범위에서 부분 검색 결과를 반환할 수 있다.

**Top-K 알고리즘**: 전체 결과를 정렬하지 않고, 크기 `limit`의 정렬된 배열을 유지하면서 이진 탐색 삽입으로 O(n log limit) 복잡도를 달성한다. gap-bound 거부를 통해 현재 임계값을 이길 수 없는 경로는 경계/camelCase 점수 계산 전에 건너뛴다.

### 2.3 yoga-layout: Flexbox 레이아웃 엔진

`src/native-ts/yoga-layout/index.ts`는 Meta의 yoga-layout C++ 엔진(~2500줄의 `CalculateLayout.cpp`)을 Ink에서 실제로 사용하는 기능 서브셋으로 단순화한 TypeScript 포트다.

지원하는 Flexbox 기능:
- `flex-direction` (row/column + reverse)
- `flex-grow` / `flex-shrink` / `flex-basis`
- `align-items` / `align-self` (stretch, flex-start, center, flex-end)
- `justify-content` (6가지 값 모두)
- `margin` / `padding` / `border` / `gap`
- `width` / `height` / `min` / `max` (point, percent, auto)
- `position: relative` / `absolute`
- `display: flex` / `none` / `contents`
- `flex-wrap: wrap` / `wrap-reverse`
- `align-content`, baseline alignment
- measure function (텍스트 노드용)

구현하지 않은 기능(Ink에서 미사용): `aspect-ratio`, `box-sizing: content-box`, RTL direction.

Yoga의 9-edge 모델을 4개의 물리적 edge로 축소한다:

```typescript
type Layout = {
  left: number; top: number; width: number; height: number;
  border: [number, number, number, number]  // left, top, right, bottom
  padding: [number, number, number, number]
  margin: [number, number, number, number]
}
```

스타일 값은 `Unit` 열거형(`Undefined`, `Point`, `Percent`, `Auto`)으로 구분되며, `resolveValue()`가 부모 크기를 기준으로 퍼센트 값을 해석한다:

```typescript
function resolveValue(v: Value, ownerSize: number): number {
  switch (v.unit) {
    case Unit.Point: return v.value
    case Unit.Percent: return isNaN(ownerSize) ? NaN : (v.value * ownerSize) / 100
    default: return NaN
  }
}
```

---

## 3. 키바인딩 시스템

키바인딩 시스템은 터미널 키 입력을 액션으로 매핑하는 완전한 파이프라인을 제공한다. `src/keybindings/` 디렉토리에 5개의 핵심 모듈이 있다.

### 3.1 컨텍스트 기반 바인딩 구조

바인딩은 `KeybindingBlock` 배열로 조직되며, 각 블록은 UI 컨텍스트와 해당 컨텍스트의 키-액션 매핑을 포함한다. 17개의 컨텍스트가 정의되어 있다:

```typescript
export const KEYBINDING_CONTEXTS = [
  'Global', 'Chat', 'Autocomplete', 'Confirmation', 'Help',
  'Transcript', 'HistorySearch', 'Task', 'ThemePicker', 'Settings',
  'Tabs', 'Attachments', 'Footer', 'MessageSelector', 'DiffDialog',
  'ModelPicker', 'Select', 'Plugin',
] as const
```

`Global` 컨텍스트는 어디서나 활성화되고, 더 구체적인 컨텍스트가 우선권을 갖는다.

### 3.2 플랫폼별 기본값

기본 바인딩(`defaultBindings.ts`)은 플랫폼 감지에 따라 동적으로 구성된다:

```typescript
const IMAGE_PASTE_KEY = getPlatform() === 'windows' ? 'alt+v' : 'ctrl+v'
```

Windows Terminal의 VT 모드 지원 여부도 런타임에 감지한다. Node 24.2.0+, Bun 1.2.23+ 이상에서 VT 모드가 활성화되어 `shift+tab` 같은 수정자 전용 코드가 정상 동작한다. VT 모드가 없는 Windows에서는 `meta+m`을 폴백으로 사용한다:

```typescript
const SUPPORTS_TERMINAL_VT_MODE =
  getPlatform() !== 'windows' ||
  (isRunningWithBun()
    ? satisfies(process.versions.bun, '>=1.2.23')
    : satisfies(process.versions.node, '>=22.17.0 <23.0.0 || >=24.2.0'))
const MODE_CYCLE_KEY = SUPPORTS_TERMINAL_VT_MODE ? 'shift+tab' : 'meta+m'
```

### 3.3 예약 단축키

`ctrl+c`와 `ctrl+d`는 시간 기반 이중 누름 처리를 사용하며, 사용자가 재바인딩할 수 없다. `reservedShortcuts.ts`에서 유효성 검사를 통해 이 키들의 오버라이드 시도를 에러로 표시한다.

### 3.4 코드 시퀀스(Chord) 매칭

파서(`parser.ts`)는 `"ctrl+k ctrl+s"` 같은 코드 문자열을 `ParsedKeystroke[]` 배열로 분해한다. 지원하는 수정자 별칭:

| 입력 | 매핑 |
|------|------|
| `ctrl`, `control` | ctrl |
| `alt`, `opt`, `option` | alt |
| `meta` | meta |
| `cmd`, `command`, `super`, `win` | super |
| `esc` | escape |
| `return` | enter |
| `space` | ` ` (공백) |

매칭 엔진(`match.ts`)은 Ink의 Key 객체에서 수정자를 추출하여 파싱된 키스트로크와 비교한다:

```typescript
function modifiersMatch(inkMods: InkModifiers, target: ParsedKeystroke): boolean {
  if (inkMods.ctrl !== target.ctrl) return false
  if (inkMods.shift !== target.shift) return false
  const targetNeedsMeta = target.alt || target.meta
  if (inkMods.meta !== targetNeedsMeta) return false
  if (inkMods.super !== target.super) return false
  return true
}
```

Ink는 역사적으로 Alt/Option에 `key.meta`를 설정했으므로, `alt`와 `meta`는 동일하게 취급된다. `super`(Cmd/Win)는 kitty 키보드 프로토콜을 지원하는 터미널에서만 전달되는 별도의 수정자다. 또한 escape 키 자체에 대해 Ink가 `key.meta=true`를 설정하는 quirk가 있어, escape 매칭 시 meta 수정자를 무시한다.

### 3.5 React 훅: useKeybinding

`useKeybinding.ts`는 액션과 핸들러를 바인딩하는 React 훅을 제공한다. 코드 시퀀스를 자동 관리하며, `stopImmediatePropagation()`으로 이벤트 전파를 제어한다:

```typescript
export function useKeybinding(
  action: string,
  handler: () => void | false | Promise<void>,
  options: Options = {},
): void
```

`resolve()` 결과에 따른 5가지 상태 전이:
- `match`: 코드 완료, 핸들러 실행
- `chord_started`: 코드 시퀀스 시작, pending 상태 업데이트
- `chord_cancelled`: 코드 취소(escape 또는 유효하지 않은 키)
- `unbound`: 명시적으로 바인딩 해제됨
- `none`: 매칭 없음, 다른 핸들러에 전달

`useKeybindings()`는 복수의 액션을 하나의 `useInput` 호출로 처리하여 오버헤드를 줄인다. 핸들러가 `false`를 반환하면 이벤트가 전파되어, 스크롤이 불필요한 경우 하위 컴포넌트에 위임하는 등의 fall-through 패턴을 지원한다.

### 3.6 Zod 스키마와 사용자 커스터마이징

`schema.ts`는 `keybindings.json` 파일의 유효성 검증 스키마를 정의한다. 사용자는 다음 형식으로 커스터마이징할 수 있다:

```json
{
  "$schema": "...",
  "bindings": [
    {
      "context": "Chat",
      "bindings": {
        "ctrl+k ctrl+s": "chat:submit",
        "ctrl+x": null
      }
    }
  ]
}
```

액션을 `null`로 설정하면 기본 단축키를 해제할 수 있다. `command:` 접두사로 슬래시 명령을 바인딩할 수도 있다 (예: `"ctrl+h": "command:help"`).

---

## 4. 컨텍스트 관리

### 4.1 알림 큐: 우선순위와 폴딩

`src/context/notifications.tsx`는 우선순위 기반 알림 시스템을 구현한다. 네 가지 우선순위 레벨이 있다:

```typescript
type Priority = 'low' | 'medium' | 'high' | 'immediate'
```

알림은 `BaseNotification` 인터페이스를 따르며, 텍스트 또는 JSX 형태로 제공된다:

```typescript
type BaseNotification = {
  key: string;
  invalidates?: string[];
  priority: Priority;
  timeoutMs?: number;
  fold?: (accumulator: Notification, incoming: Notification) => Notification;
};
```

핵심 메커니즘:

- **즉시(immediate) 알림**: 현재 알림을 큐로 밀어내고 즉시 표시한다. 기존 타임아웃을 취소하고 새 타임아웃을 설정한다.
- **무효화(invalidates)**: 특정 키의 알림을 큐에서 제거하고, 현재 표시 중이면 즉시 클리어한다.
- **폴딩(fold)**: 같은 키의 알림이 반복되면 `Array.reduce()` 패턴으로 병합한다. 예를 들어 파일 저장 알림이 연속으로 발생하면 "3 files saved"로 합칠 수 있다.
- **타임아웃**: 기본값 8초(`DEFAULT_TIMEOUT_MS = 8000`). 알림별로 재정의 가능하다.

큐 처리 로직은 `useCallback`으로 메모이제이션되며, 현재 알림이 없을 때 큐에서 다음 알림을 꺼내 표시한다. `setAppState`를 통해 React 상태와 동기화된다.

### 4.2 Mailbox IPC

`src/utils/mailbox.ts`의 `Mailbox` 클래스는 Erlang 스타일의 메시지 패싱을 구현한다. React 컨텍스트 계층(`src/context/mailbox.tsx`)을 통해 컴포넌트 트리 전체에서 접근 가능하다.

```typescript
export type Message = {
  id: string
  source: MessageSource  // 'user' | 'teammate' | 'system' | 'tick' | 'task'
  content: string
  from?: string
  color?: string
  timestamp: string
}
```

세 가지 수신 패턴을 지원한다:

1. **send(msg)**: 메시지를 큐에 추가하거나, 대기 중인 waiter가 있으면 직접 전달한다.
2. **poll(fn)**: 동기적으로 큐에서 조건에 맞는 메시지를 꺼낸다. 없으면 `undefined`를 반환한다.
3. **receive(fn)**: 비동기적으로 조건에 맞는 메시지를 기다린다. 큐에 있으면 즉시 반환하고, 없으면 Promise로 대기한다.

```typescript
send(msg: Message): void {
  this._revision++
  const idx = this.waiters.findIndex(w => w.fn(msg))
  if (idx !== -1) {
    const waiter = this.waiters.splice(idx, 1)[0]
    if (waiter) {
      waiter.resolve(msg)
      this.notify()
      return
    }
  }
  this.queue.push(msg)
  this.notify()
}
```

`revision` 카운터와 `subscribe`(signal 기반)를 통해 외부에서 변경을 감지할 수 있다. `MailboxProvider`는 React 컴포넌트 트리의 최상위에 배치되어 `useMailbox()` 훅으로 어디서든 접근 가능하다.

### 4.3 통계 수집: Reservoir Sampling

`src/context/stats.tsx`의 `StatsStore`는 네 가지 메트릭 유형을 지원한다:

```typescript
export type StatsStore = {
  increment(name: string, value?: number): void;  // 카운터
  set(name: string, value: number): void;          // 게이지
  observe(name: string, value: number): void;      // 히스토그램
  add(name: string, value: string): void;          // 집합(카디널리티)
};
```

히스토그램은 **Algorithm R**(Reservoir Sampling)을 사용하여 고정 크기 1024의 저수지에서 백분위수를 계산한다:

```typescript
const RESERVOIR_SIZE = 1024
// Reservoir sampling (Algorithm R)
if (h.reservoir.length < RESERVOIR_SIZE) {
  h.reservoir.push(value)
} else {
  const j = Math.floor(Math.random() * h.count)
  if (j < RESERVOIR_SIZE) {
    h.reservoir[j] = value
  }
}
```

`getAll()` 호출 시 각 히스토그램에서 count, min, max, avg, p50, p95, p99를 계산한다. 집합 메트릭은 `Set`의 size를 반환하여 고유 값 개수를 추적한다.

프로세스 종료 시 `process.on("exit")` 핸들러가 모든 메트릭을 프로젝트 설정의 `lastSessionMetrics`에 저장한다. `StatsProvider`는 외부 스토어를 주입할 수 있어 테스트에서 메트릭 수집을 모킹할 수 있다.

---

## 5. 출력 스타일

`src/outputStyles/loadOutputStylesDir.ts`는 마크다운 파일 기반의 출력 스타일 시스템을 구현한다.

### 5.1 디렉토리 구조

```
.claude/output-styles/concise.md      (프로젝트 스타일)
~/.claude/output-styles/detailed.md   (사용자 스타일)
```

프로젝트 스타일이 사용자 스타일을 오버라이드한다.

### 5.2 Frontmatter 파싱

각 마크다운 파일의 frontmatter에서 메타데이터를 추출한다:

```yaml
---
name: "간결한 응답"
description: "짧고 핵심적인 답변을 제공합니다"
keep-coding-instructions: true
---
```

- `name`: 스타일 이름 (기본값: 파일명에서 `.md` 제거)
- `description`: 설명 (없으면 마크다운 본문에서 추출)
- `keep-coding-instructions`: `true`이면 코딩 지시사항을 유지, `false`이면 대체
- `force-for-plugin`: 플러그인 전용 옵션. 일반 출력 스타일에 설정하면 경고를 로깅한다.

```typescript
const styles = markdownFiles.map(({ filePath, frontmatter, content, source }) => {
  const styleName = fileName.replace(/\.md$/, '')
  const name = (frontmatter['name'] || styleName) as string
  const description = coerceDescriptionToString(frontmatter['description'], styleName)
    ?? extractDescriptionFromMarkdown(content, `Custom ${styleName} output style`)
  return { name, description, prompt: content.trim(), source, keepCodingInstructions }
})
```

로드 함수는 `memoize`로 캐싱되며, `clearOutputStyleCaches()`로 전체 캐시를 초기화할 수 있다. 플러그인 출력 스타일은 별도의 `clearPluginOutputStyleCache()`로 관리된다.

---

## 6. 직접 연결 서버

`src/server/directConnectManager.ts`의 `DirectConnectSessionManager`는 WebSocket을 통해 원격 Claude Code 세션에 직접 연결하는 SDK 클라이언트를 구현한다.

### 6.1 연결 설정

```typescript
export type DirectConnectConfig = {
  serverUrl: string
  sessionId: string
  wsUrl: string
  authToken?: string
}
```

WebSocket 연결 시 Bearer 토큰으로 인증한다. Bun의 WebSocket은 `headers` 옵션을 지원하지만 DOM 타입 정의에는 없으므로 타입 캐스팅으로 우회한다:

```typescript
this.ws = new WebSocket(this.config.wsUrl, {
  headers,
} as unknown as string[])
```

### 6.2 메시지 프로토콜

수신 메시지는 줄 단위로 분리된 JSON이며, `StdoutMessage` 형식을 따른다. 메시지 유형별 처리:

- **`control_request`** (subtype: `can_use_tool`): 권한 요청을 콜백으로 전달한다. 인식되지 않는 subtype에는 에러 응답을 보내 서버가 무한 대기하지 않도록 한다.
- **SDK 메시지** (assistant, result, system 등): `onMessage` 콜백으로 전달한다.
- **필터링 대상**: `control_response`, `keep_alive`, `control_cancel_request`, `streamlined_text`, `streamlined_tool_use_summary`, `post_turn_summary`는 무시한다.

### 6.3 제어 메시지 전송

사용자 메시지 전송은 `SDKUserMessage` 형식을 따른다:

```typescript
sendMessage(content: RemoteMessageContent): boolean {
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

권한 응답은 `SDKControlResponse` 형식으로 `allow`(updatedInput 포함) 또는 거부(message 포함)를 전송한다. 인터럽트는 `control_request` with subtype `interrupt`를 전송하며, `crypto.randomUUID()`로 요청 ID를 생성한다.

---

## 7. 세션 히스토리

`src/assistant/sessionHistory.ts`는 원격 세션의 이벤트 히스토리를 커서 기반 페이징으로 조회하는 API 클라이언트를 구현한다.

### 7.1 인증 컨텍스트

```typescript
export async function createHistoryAuthCtx(sessionId: string): Promise<HistoryAuthCtx> {
  const { accessToken, orgUUID } = await prepareApiRequest()
  return {
    baseUrl: `${getOauthConfig().BASE_API_URL}/v1/sessions/${sessionId}/events`,
    headers: {
      ...getOAuthHeaders(accessToken),
      'anthropic-beta': 'ccr-byoc-2025-07-29',
      'x-organization-uuid': orgUUID,
    },
  }
}
```

OAuth 토큰과 조직 UUID로 인증하며, `anthropic-beta` 헤더로 CCR BYOC 베타 기능을 활성화한다. 인증 컨텍스트는 한 번 생성하여 여러 페이지 조회에 재사용한다.

### 7.2 커서 기반 페이징

두 가지 조회 패턴을 제공한다:

```typescript
export const HISTORY_PAGE_SIZE = 100

export type HistoryPage = {
  events: SDKMessage[]      // 시간순 정렬
  firstId: string | null    // 이 페이지의 가장 오래된 이벤트 ID (다음 커서)
  hasMore: boolean           // 더 오래된 이벤트 존재 여부
}
```

- **`fetchLatestEvents(ctx, limit)`**: `anchor_to_latest: true` 파라미터로 최신 `limit`개 이벤트를 시간순으로 조회한다. `hasMore`가 `true`이면 더 오래된 이벤트가 존재한다.
- **`fetchOlderEvents(ctx, beforeId, limit)`**: `before_id` 커서를 기준으로 그보다 오래된 이벤트를 조회한다. `firstId`를 다음 호출의 `beforeId`로 사용하여 역방향 페이징을 구현한다.

```typescript
export async function fetchOlderEvents(
  ctx: HistoryAuthCtx,
  beforeId: string,
  limit = HISTORY_PAGE_SIZE,
): Promise<HistoryPage | null> {
  return fetchPage(ctx, { limit, before_id: beforeId }, 'fetchOlderEvents')
}
```

내부 `fetchPage()` 함수는 15초 타임아웃으로 HTTP GET 요청을 보내며, `validateStatus: () => true`로 모든 HTTP 상태를 수용한 후 200이 아니면 `null`을 반환한다. 서버 응답의 `SessionEventsResponse` 형식:

```typescript
type SessionEventsResponse = {
  data: SDKMessage[]
  has_more: boolean
  first_id: string | null
  last_id: string | null
}
```

이 설계는 무한 스크롤 UI에 적합하다. 사용자가 위로 스크롤하면 `fetchOlderEvents`를 호출하여 점진적으로 히스토리를 로드할 수 있고, `hasMore`가 `false`가 될 때까지 반복한다.

---

## 요약

| 시스템 | 핵심 파일 | 주요 특징 |
|--------|-----------|-----------|
| CCR 프록시 | `upstreamproxy.ts`, `relay.ts` | CONNECT-over-WS, ptrace 방지, 수동 protobuf 인코딩 |
| color-diff | `native-ts/color-diff/index.ts` | highlight.js 지연 로딩, 256색 팔레트 변환 |
| file-index | `native-ts/file-index/index.ts` | 비트맵 필터, nucleo 스코어링, 비동기 인덱싱 |
| yoga-layout | `native-ts/yoga-layout/index.ts` | 단순화된 Flexbox, 9-edge 모델 |
| 키바인딩 | `keybindings/*.ts` | 코드 시퀀스, 17개 컨텍스트, Zod 스키마 |
| 알림 | `context/notifications.tsx` | 우선순위 큐, 폴딩, 무효화 |
| Mailbox | `utils/mailbox.ts` | Erlang 스타일 메시지 패싱 |
| 통계 | `context/stats.tsx` | Reservoir Sampling, 백분위수 계산 |
| 출력 스타일 | `outputStyles/loadOutputStylesDir.ts` | 마크다운 frontmatter, 캐싱 |
| 직접 연결 | `server/directConnectManager.ts` | WebSocket SDK, 제어 메시지 |
| 세션 히스토리 | `assistant/sessionHistory.ts` | 커서 기반 페이징, OAuth 인증 |
