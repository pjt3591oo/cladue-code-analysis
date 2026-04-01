---
layout: default
title: "UI 컴포넌트 시스템 심층 분석"
description: "Claude Code CLI의 커스텀 Ink 프레임워크, 346개 컴포넌트, React Hooks 상세 분석"
---

# UI 컴포넌트 시스템 심층 분석

Claude Code CLI는 터미널 환경에서 완전한 GUI 수준의 인터랙티브 경험을 제공하기 위해, Facebook의 Ink 프레임워크를 근본적으로 재설계한 커스텀 렌더링 엔진 위에 구축되어 있다. 본 문서는 소스 코드에 기반하여 Ink 커스텀 프레임워크, 컴포넌트 아키텍처, React Hooks 시스템, Vim 모드 상태 머신, 그리고 Buddy/Companion 시스템까지 전체 UI 레이어를 심층 분석한다.

---

## 1. 커스텀 Ink 프레임워크

### 1.1 아키텍처 개요

Claude Code의 UI 시스템은 `src/ink/` 디렉토리에 위치한 48개 이상의 모듈로 구성된 커스텀 터미널 렌더링 프레임워크이다. 이 프레임워크는 다음과 같은 렌더링 파이프라인을 따른다:

```
React Tree → Reconciler → DOMElement Tree → Yoga Layout → Output Buffer → Screen → ANSI Diff → Terminal
```

핵심 설계 원칙은 브라우저 DOM의 패러다임을 터미널에 옮기되, 성능을 극한까지 최적화하는 것이다. 프레임 간격은 `src/ink/constants.ts`에서 `FRAME_INTERVAL_MS = 16`으로 정의되어 약 60fps를 목표로 한다.

### 1.2 React Reconciler 통합

`src/ink/reconciler.ts`는 `react-reconciler` 패키지를 사용하여 React의 Fiber 아키텍처와 커스텀 DOM을 연결한다. Reconciler는 React 19의 ConcurrentRoot 모드로 동작하며, 다음과 같은 호스트 구성을 제공한다:

```typescript
const reconciler = createReconciler<
  ElementNames,    // 'ink-root' | 'ink-box' | 'ink-text' | ...
  Props,
  DOMElement,
  DOMElement,
  TextNode,
  DOMElement,
  unknown,
  unknown,
  DOMElement,
  HostContext,
  null,            // UpdatePayload - React 19에서 미사용
  NodeJS.Timeout,
  -1,
  null
>({
  getRootHostContext: () => ({ isInsideText: false }),
  prepareForCommit: () => { ... return null },
  resetAfterCommit(rootNode) {
    // Yoga 레이아웃 계산 후 렌더링 트리거
    if (typeof rootNode.onComputeLayout === 'function') {
      rootNode.onComputeLayout()
    }
    rootNode.onRender?.()
  },
  ...
})
```

`resetAfterCommit`는 React의 커밋 페이즈 이후 호출되어 두 가지 핵심 작업을 수행한다:
1. `onComputeLayout()` - Yoga 레이아웃 엔진에 의한 레이아웃 계산
2. `onRender()` - 실제 터미널 출력 생성

Reconciler는 Props 변경을 감지하는 `diff()` 함수를 포함하며, 변경된 속성만 효율적으로 업데이트한다. 이벤트 핸들러는 `EVENT_HANDLER_PROPS`를 통해 별도로 관리되어 dirty 플래그를 트리거하지 않는다:

```typescript
function applyProp(node: DOMElement, key: string, value: unknown): void {
  if (key === 'style') {
    setStyle(node, value as Styles)
    if (node.yogaNode) applyStyles(node.yogaNode, value as Styles)
    return
  }
  if (EVENT_HANDLER_PROPS.has(key)) {
    setEventHandler(node, key, value)  // dirty 플래그 우회
    return
  }
  setAttribute(node, key, value as DOMNodeAttribute)
}
```

디버그 모드에서는 Fiber의 `_debugOwner` 체인을 추적하여 컴포넌트 오너 체인을 기록한다. `getOwnerChain()` 함수는 최대 50단계까지 Fiber 트리를 순회하며 디버그 정보를 수집한다.

### 1.3 DOMElement 구조

`src/ink/dom.ts`는 터미널용 가상 DOM을 정의한다. 7가지 엘리먼트 타입이 존재한다:

```typescript
export type ElementNames =
  | 'ink-root'         // 루트 노드
  | 'ink-box'          // Flexbox 컨테이너 (= <div>)
  | 'ink-text'         // 텍스트 노드
  | 'ink-virtual-text' // 가상 텍스트 (Yoga 노드 없음)
  | 'ink-link'         // 하이퍼링크 (Yoga 노드 없음)
  | 'ink-progress'     // 프로그레스 바 (Yoga 노드 없음)
  | 'ink-raw-ansi'     // 원시 ANSI 출력
```

DOMElement는 브라우저 DOM과 유사한 구조를 가지되, 터미널 특유의 속성들을 포함한다:

```typescript
export type DOMElement = {
  nodeName: ElementNames
  attributes: Record<string, DOMNodeAttribute>
  childNodes: DOMNode[]
  parentNode: DOMElement | undefined
  yogaNode?: LayoutNode
  style: Styles
  dirty: boolean                // 리렌더링 필요 여부
  isHidden?: boolean            // hideInstance/unhideInstance 생존
  _eventHandlers?: Record<string, unknown>  // 캡처/버블 이벤트

  // 스크롤 상태 (overflow: 'scroll' 박스용)
  scrollTop?: number
  pendingScrollDelta?: number    // 프레임당 최대 드레인 제한
  scrollClampMin?: number        // 가상 스크롤 범위 제한
  scrollClampMax?: number
  scrollHeight?: number
  scrollViewportHeight?: number
  stickyScroll?: boolean         // 하단 고정 스크롤
  scrollAnchor?: { el: DOMElement; offset: number }  // 엘리먼트 기준 스크롤

  focusManager?: FocusManager    // ink-root에만 설정
  debugOwnerChain?: string[]     // 디버그 모드 컴포넌트 추적
} & InkNode
```

노드 생성 시 `ink-virtual-text`, `ink-link`, `ink-progress`는 Yoga 노드를 생성하지 않아 레이아웃 비용을 절감한다. `ink-text`와 `ink-raw-ansi`는 커스텀 측정 함수(`measureTextNode`, `measureRawAnsiNode`)를 Yoga 노드에 바인딩한다.

### 1.4 Yoga WASM 레이아웃 엔진

레이아웃 시스템은 `src/ink/layout/` 디렉토리에서 추상화 레이어를 통해 관리된다.

`src/ink/layout/node.ts`는 레이아웃 엔진의 추상 인터페이스를 정의한다:

```typescript
export type LayoutNode = {
  insertChild(child: LayoutNode, index: number): void
  removeChild(child: LayoutNode): void
  getChildCount(): number
  calculateLayout(width: number, height?: number): void
  getComputedWidth(): number
  getComputedHeight(): number
  getComputedTop(): number
  getComputedLeft(): number
  setMeasureFunc(func: LayoutMeasureFunc): void
  // ... 패딩, 마진, 보더, 갭, 정렬 등 모든 Flexbox 속성
}
```

`src/ink/layout/yoga.ts`는 이 인터페이스를 네이티브 Yoga WASM 바인딩(`src/native-ts/yoga-layout/`)으로 구현한다:

```typescript
export class YogaLayoutNode implements LayoutNode {
  readonly yoga: YogaNode

  insertChild(child: LayoutNode, index: number): void {
    this.yoga.insertChild((child as YogaLayoutNode).yoga, index)
  }

  calculateLayout(width: number, height?: number): void {
    this.yoga.calculateLayout(width, height, Direction.LTR)
  }
  // ...
}
```

레이아웃 모드는 Display(Flex/None), FlexDirection(Row/Column/Reverse), Align, Justify, Wrap, PositionType(Relative/Absolute), Overflow(Visible/Hidden/Scroll)를 완전히 지원한다. 이 추상화 덕분에 Yoga 엔진을 다른 레이아웃 엔진으로 교체할 수 있는 구조이다.

### 1.5 렌더링 파이프라인

`src/ink/renderer.ts`의 `createRenderer()`는 전체 렌더링 파이프라인을 조율한다.

**1단계: 유효성 검증**
```typescript
const computedHeight = node.yogaNode?.getComputedHeight()
const computedWidth = node.yogaNode?.getComputedWidth()
// NaN, Infinity, 음수 검증 후 빈 프레임 반환
```

**2단계: Output 버퍼 준비**
```typescript
if (output) {
  output.reset(width, height, screen)  // 재사용으로 charCache 유지
} else {
  output = new Output({ width, height, stylePool, screen })
}
```

**3단계: 노드-투-아웃풋 변환**
```typescript
renderNodeToOutput(node, output, {
  prevScreen: absoluteRemoved || options.prevFrameContaminated
    ? undefined    // 전체 리렌더링 강제
    : prevScreen,  // blit 최적화 활성화
})
```

**4단계: 프레임 구성 및 커서 관리**
Alt 스크린에서는 커서를 뷰포트 내부에 유지하여 LF에 의한 스크롤 오염을 방지한다:
```typescript
y: options.altScreen
  ? Math.max(0, Math.min(screen.height, terminalRows) - 1)
  : screen.height
```

`src/ink/output.ts`의 `Output` 클래스는 Write, Clip, Blit, Clear, Shift, NoSelect 7가지 연산 타입을 관리한다. 특히 `ClusteredChar`는 그래핌 클러스터당 미리 계산된 너비, 스타일 ID, 하이퍼링크를 캐시하여 프레임 루프에서의 연산을 최소화한다:

```typescript
type ClusteredChar = {
  value: string        // 그래핌 클러스터
  width: number        // 터미널 너비
  styleId: number      // StylePool에서 인턴된 ID (세션 수명)
  hyperlink: string | undefined
}
```

### 1.6 Screen 버퍼와 더블 버퍼링

`src/ink/screen.ts`는 터미널 출력의 핵심인 Screen 버퍼를 관리한다. 메모리 효율을 위해 세 가지 인턴 풀을 사용한다:

- **CharPool**: 문자열 인턴. ASCII는 `Int32Array` 직접 룩업으로 O(1) 접근, 나머지는 `Map<string, number>`
- **HyperlinkPool**: 하이퍼링크 문자열 인턴. 5분마다 리셋하여 메모리 누수 방지
- **StylePool**: ANSI 스타일 코드 인턴. 세션 수명으로 유지

Ink 클래스(`src/ink/ink.tsx`)는 더블 버퍼링을 구현한다:
```typescript
private frontFrame: Frame    // 현재 표시 중인 프레임
private backFrame: Frame     // 다음 렌더링 대상
```

렌더링은 `throttle(deferredRender, FRAME_INTERVAL_MS)`로 16ms 간격 조절되며, `queueMicrotask`를 통해 React의 레이아웃 이펙트 이후에 실행된다. 이 설계 덕분에 `useDeclaredCursor`의 커서 위치가 1키스트로크 지연 없이 추적된다.

### 1.7 이벤트 시스템 (Capture/Bubble)

`src/ink/events/dispatcher.ts`는 W3C DOM Events 스펙을 충실히 구현한다.

**리스너 수집 (2-phase accumulation):**
```typescript
function collectListeners(target: EventTarget, event: TerminalEvent): DispatchListener[] {
  // target → root 순회
  // Capture 핸들러: unshift (root-first)
  // Bubble 핸들러: push (target-first)
  // 결과: [root-cap, ..., parent-cap, target-cap, target-bub, parent-bub, ..., root-bub]
}
```

**전파 제어:** `stopPropagation()`과 `stopImmediatePropagation()` 모두 지원하며, 각 핸들러 호출 전 `event._prepareForTarget(node)`를 실행하여 노드별 설정을 가능하게 한다.

이벤트 우선순위는 React Reconciler의 `DiscreteEventPriority`, `ContinuousEventPriority`, `DefaultEventPriority`를 활용한다.

이벤트 타입으로는 `KeyboardEvent`, `ClickEvent`, `FocusEvent`, `InputEvent`, `TerminalFocusEvent`가 존재하며, 각각 전용 파일(`src/ink/events/`)에 정의되어 있다.

### 1.8 포커스 관리

`src/ink/focus.ts`의 `FocusManager`는 브라우저의 `document.activeElement` 패턴을 터미널에 구현한다:

```typescript
export class FocusManager {
  activeElement: DOMElement | null = null
  private focusStack: DOMElement[] = []  // 최대 32개 (MAX_FOCUS_STACK)

  focus(node: DOMElement): void {
    // 이전 포커스를 스택에 push (중복 제거)
    // blur 이벤트 디스패치
    // 새 노드에 focus 이벤트 디스패치
  }

  handleNodeRemoved(node: DOMElement, root: DOMElement): void {
    // 제거된 노드와 자손 노드를 스택에서 필터링
    // 스택에서 가장 최근 마운트된 요소로 포커스 복원
  }

  handleClickFocus(node: DOMElement): void {
    // tabIndex가 숫자인 노드만 클릭 포커스 허용
  }
}
```

FocusManager는 루트 DOMElement에 저장되어 트리의 어떤 노드든 `parentNode` 체인을 통해 접근할 수 있다. 노드 제거 시 자동으로 포커스 스택에서 정리되며, 가장 최근에 마운트된 요소로 포커스가 복원된다.

---

## 2. 핵심 컴포넌트

### 2.1 컴포넌트 규모

`src/components/` 디렉토리에는 약 300개 이상의 TypeScript/TSX 파일이 존재하며, 하위 디렉토리별로 구분된다:

| 디렉토리 | 파일 수 | 설명 |
|----------|---------|------|
| `messages/` | 38+ | 메시지 타입별 렌더링 |
| `PromptInput/` | 14 | 입력 시스템 |
| `permissions/` | 12 | 권한 관리 UI |
| `mcp/` | 11 | MCP 서버 관리 |
| `design-system/` | 17 | 공통 디자인 시스템 |
| `diff/` | 3+ | 파일 diff 표시 |
| `LogoV2/` | 13 | 브랜딩/로고 |
| `HelpV2/` | 3 | 도움말 시스템 |
| `agents/` | 다수 | 에이전트 관련 UI |
| (루트) | 80+ | 기타 다양한 UI 컴포넌트 |

### 2.2 PromptInput 시스템

`src/components/PromptInput/` 디렉토리는 Claude Code의 핵심 입력 인터페이스를 구성한다. 14개 파일로 이루어진 이 시스템은 멀티라인 편집, 자동완성, Vim 모드, 히스토리 검색, 음성 입력까지 지원한다.

**PromptInput.tsx** - 메인 입력 컴포넌트로 다음을 통합한다:
- `HistorySearchInput.tsx` - Ctrl+R 히스토리 검색 (atuin 스타일)
- `PromptInputFooter.tsx` / `PromptInputFooterLeftSide.tsx` / `PromptInputFooterSuggestions.tsx` - 하단 상태 표시줄
- `PromptInputHelpMenu.tsx` - 인라인 도움말 메뉴
- `PromptInputModeIndicator.tsx` - Vim 모드(INSERT/NORMAL) 표시
- `PromptInputQueuedCommands.tsx` - 대기 중인 명령 표시
- `PromptInputStashNotice.tsx` - 입력 스태시 알림
- `ShimmeredInput.tsx` - 타이핑 미리보기 효과
- `VoiceIndicator.tsx` - 음성 입력 상태 표시
- `SandboxPromptFooterHint.tsx` - 샌드박스 모드 힌트
- `IssueFlagBanner.tsx` - 이슈 플래그 배너
- `Notifications.tsx` - 알림 표시

### 2.3 Messages 컴포넌트 (38종)

`src/components/messages/` 디렉토리는 대화의 모든 메시지 타입을 처리한다:

**Assistant 메시지:**
- `AssistantTextMessage.tsx` - 텍스트 응답
- `AssistantThinkingMessage.tsx` - 사고 과정 표시
- `AssistantRedactedThinkingMessage.tsx` - 편집된 사고 과정
- `AssistantToolUseMessage.tsx` - 도구 사용 메시지

**User 메시지:**
- `UserTextMessage.tsx` - 사용자 텍스트 입력
- `UserImageMessage.tsx` - 이미지 첨부
- `UserBashInputMessage.tsx` / `UserBashOutputMessage.tsx` - Bash 명령 입출력
- `UserCommandMessage.tsx` - 슬래시 명령
- `UserPromptMessage.tsx` - 프롬프트 메시지
- `UserPlanMessage.tsx` - 계획 승인
- `UserMemoryInputMessage.tsx` - 메모리 입력
- `UserTeammateMessage.tsx` - 팀원 메시지
- `UserResourceUpdateMessage.tsx` - 리소스 업데이트
- `UserChannelMessage.tsx` - 채널 메시지

**도구 결과 메시지** (`UserToolResultMessage/` 서브디렉토리):
- `UserToolResultMessage.tsx` - 메인 디스패처
- `UserToolSuccessMessage.tsx` - 성공 결과
- `UserToolErrorMessage.tsx` - 에러 결과
- `UserToolRejectMessage.tsx` - 거부 결과
- `UserToolCanceledMessage.tsx` - 취소 결과
- `RejectedToolUseMessage.tsx` - 거부된 도구 사용
- `RejectedPlanMessage.tsx` - 거부된 계획

**시스템/특수 메시지:**
- `SystemTextMessage.tsx` - 시스템 텍스트
- `SystemAPIErrorMessage.tsx` - API 에러
- `RateLimitMessage.tsx` - 레이트 리밋 경고
- `ShutdownMessage.tsx` - 종료 메시지
- `HookProgressMessage.tsx` - 훅 진행 상태
- `TaskAssignmentMessage.tsx` - 태스크 할당
- `AdvisorMessage.tsx` - 어드바이저 메시지
- `CompactBoundaryMessage.tsx` - 컴팩트 경계
- `AttachmentMessage.tsx` - 첨부 파일
- `PlanApprovalMessage.tsx` - 계획 승인
- `GroupedToolUseContent.tsx` - 그룹화된 도구 사용 표시
- `CollapsedReadSearchContent.tsx` - 접힌 읽기/검색 내용
- `HighlightedThinkingText.tsx` - 하이라이트된 사고 텍스트

### 2.4 Permissions 컴포넌트 (12개)

`src/components/permissions/` 디렉토리는 도구별 권한 요청 UI를 관리한다:

- `PermissionRequest.tsx` - 메인 권한 요청 컨트롤러 (ToolUseConfirm 타입 기반 디스패치)
- `PermissionDialog.tsx` - 권한 대화상자 래퍼
- `PermissionPrompt.tsx` - 권한 프롬프트 표시
- `PermissionExplanation.tsx` - 권한 필요 사유 설명
- `PermissionRequestTitle.tsx` - 권한 요청 제목
- `PermissionRuleExplanation.tsx` - 적용된 규칙 설명
- `PermissionDecisionDebugInfo.tsx` - 권한 결정 디버그 정보
- `FallbackPermissionRequest.tsx` - 알 수 없는 도구 타입용 대체 UI
- `SandboxPermissionRequest.tsx` - 샌드박스 환경 권한
- `WorkerBadge.tsx` - 워커 식별 배지
- `WorkerPendingPermission.tsx` - 워커 대기 중 권한
- `shellPermissionHelpers.tsx` - 셸 권한 도우미 함수

### 2.5 MCP UI 컴포넌트 (11개)

`src/components/mcp/` 디렉토리는 Model Context Protocol 서버 관리 인터페이스이다:

- `MCPListPanel.tsx` - MCP 서버 목록 패널
- `MCPSettings.tsx` - MCP 설정 메뉴
- `MCPToolListView.tsx` - 도구 목록 뷰
- `MCPToolDetailView.tsx` - 도구 상세 정보
- `MCPStdioServerMenu.tsx` - stdio 서버 관리
- `MCPRemoteServerMenu.tsx` - 리모트 서버 관리
- `MCPAgentServerMenu.tsx` - 에이전트 서버 관리
- `MCPReconnect.tsx` - 서버 재연결 UI
- `CapabilitiesSection.tsx` - 서버 기능 표시
- `ElicitationDialog.tsx` - MCP 응답 요청 대화상자
- `McpParsingWarnings.tsx` - 설정 파싱 경고

### 2.6 디자인 시스템

`src/components/design-system/` 디렉토리는 재사용 가능한 기반 컴포넌트를 제공한다:

**ThemedBox** (`ThemedBox.tsx`): 테마 인식 Box 래퍼. 테마 키를 실제 Color 값으로 해석한다:
```typescript
function resolveColor(color: keyof Theme | Color | undefined, theme: Theme): Color | undefined {
  if (color.startsWith('rgb(') || color.startsWith('#') ||
      color.startsWith('ansi256(') || color.startsWith('ansi:')) {
    return color as Color  // 원시 색상
  }
  return theme[color as keyof Theme] as Color  // 테마 키 해석
}
```

**Dialog** (`Dialog.tsx`): 모달 대화상자. `useExitOnCtrlCDWithKeybindings`로 종료 제어, `useKeybinding("confirm:no", ...)`으로 취소 바인딩. `isCancelActive` prop으로 내장 텍스트 필드 편집 시 키 충돌을 방지한다.

**FuzzyPicker** (`FuzzyPicker.tsx`): 퍼지 검색 선택기. 양방향 리스트(`direction: 'up' | 'down'`), 프리뷰(`previewPosition: 'bottom' | 'right'`), 다중 액션(onSelect, onTab, onShiftTab), 매치 라벨을 지원한다.

**Tabs** (`Tabs.tsx`): 탭 네비게이션. 헤더/컨텐츠 포커스 분리, `navFromContent` 옵트인, `contentHeight` 고정으로 레이아웃 시프트 방지. `TabsContext`를 통한 탭 상태 공유.

기타 디자인 시스템 컴포넌트:
- `Pane.tsx` - 보더 있는 패널
- `Divider.tsx` - 수평 구분선
- `ListItem.tsx` - 리스트 항목
- `LoadingState.tsx` - 로딩 상태
- `ProgressBar.tsx` - 프로그레스 바
- `StatusIcon.tsx` - 상태 아이콘
- `Ratchet.tsx` - 래칫(한 방향 전환)
- `Byline.tsx` - 하단 안내 텍스트
- `KeyboardShortcutHint.tsx` - 키보드 단축키 힌트
- `ThemeProvider.tsx` - 테마 Context 제공자
- `ThemedText.tsx` - 테마 인식 텍스트
- `color.ts` - 색상 유틸리티

### 2.7 Ink 기본 컴포넌트

`src/ink/components/` 디렉토리는 프레임워크 레벨의 기본 컴포넌트를 포함한다:

- **Box** (`Box.tsx`): 터미널의 `<div>`. Flexbox 레이아웃의 핵심 컨테이너. `tabIndex`, `autoFocus`, `onClick`, `onKeyDown`, `onMouseEnter/Leave` 등 브라우저 수준의 인터랙션을 지원한다.
- **Text** (`Text.tsx`): 텍스트 렌더링. bold, italic, underline, strikethrough, dimColor, inverse 지원.
- **ScrollBox** (`ScrollBox.tsx`): 스크롤 가능 컨테이너. `scrollTo`, `scrollBy`, `scrollToElement`, `scrollToBottom` 등의 명령적 API와 `stickyScroll`(하단 고정), `scrollClamp`(가상 스크롤 범위 제한)를 제공한다.
- **Link** (`Link.tsx`): OSC 8 하이퍼링크 렌더링
- **AlternateScreen** (`AlternateScreen.tsx`): 터미널 대안 화면 모드
- **RawAnsi** (`RawAnsi.tsx`): 원시 ANSI 이스케이프 코드 표시
- **Spacer** (`Spacer.tsx`): 유연한 공간
- **Newline** (`Newline.tsx`): 줄바꿈

---

## 3. Screen 구성

### 3.1 REPL.tsx - 메인 대화 루프

`src/screens/REPL.tsx`는 Claude Code의 핵심 화면으로, 100개 이상의 import와 방대한 기능을 통합한다. 주요 의존성:

- **상태 관리**: `useAppState`, `useSetAppState` (전역 앱 상태)
- **대화 히스토리**: `useAssistantHistory` (세션 히스토리)
- **입력 처리**: `PromptInput`, `useSearchInput`, `useInput`
- **메시지 표시**: `VirtualMessageList` (가상 스크롤 메시지 목록)
- **권한 관리**: `PermissionRequest`, `ToolUseConfirm`
- **비용 추적**: `useCostSummary`, `getTotalCost`, `CostThresholdDialog`
- **IDE 연동**: `useIDEIntegration`, `useIdeLogging`
- **팀/스웜**: `setMemberActive`, `WorkerPendingPermission`, `registerLeaderToolUseConfirmQueue`
- **MCP**: `ElicitationDialog`
- **알림**: `useNotifications`, `useTerminalNotification`
- **FPS 모니터링**: `useFpsMetrics`
- **원격 세션**: `useRemoteSession`, `useDirectConnect`, `useSSHSession`
- **음성**: `useVoice` (음성 모드)
- **검색**: `useSearchHighlight`, `renderMessagesToPlainText`
- **백그라운드**: `startBackgroundHousekeeping`
- **분석**: `logEvent`, `endInteractionSpan`

REPL은 `MessageSelector` 컴포넌트를 통해 대화 메시지를 편집/재시도할 수 있으며, `PromptDialog`와 `ElicitationDialog`로 훅과 MCP 응답을 처리한다.

### 3.2 Doctor.tsx - 진단 화면

`src/screens/Doctor.tsx`는 Claude Code 설치 상태 진단 도구이다:
- `getDoctorDiagnostic()` - 시스템 진단 정보 수집
- `checkContextWarnings()` - 컨텍스트 경고 확인
- `ValidationErrorsList` - 설정 유효성 오류 표시
- `SandboxDoctorSection` - 샌드박스 진단
- `DistTagsDisplay` - npm/GCS 배포 태그 표시
- `KeybindingWarnings` - 키바인딩 경고
- `McpParsingWarnings` - MCP 파싱 경고
- PID 기반 잠금 정보, 에이전트 정보, 환경 변수 검증 등

### 3.3 ResumeConversation.tsx - 세션 재개

`src/screens/ResumeConversation.tsx`는 이전 대화 세션을 복원하는 화면이다:
- `LogSelector` - 이전 세션 목록에서 선택
- `loadConversationForResume()` - 대화 데이터 로드
- `restoreAgentFromSession()` - 에이전트 상태 복원
- `restoreWorktreeForResume()` - 워크트리 복원
- `checkCrossProjectResume()` - 크로스 프로젝트 재개 검사
- `agenticSessionSearch()` - PR 번호/URL로 세션 검색
- `switchSession()` - 세션 전환
- 프로그레시브 로딩: `loadSameRepoMessageLogsProgressive()`, `loadAllProjectsMessageLogsProgressive()`

---

## 4. React Hooks (85+개)

### 4.1 개요

`src/hooks/` 디렉토리에는 85개 이상의 커스텀 훅이 있으며, 기능별로 분류할 수 있다.

### 4.2 상태 및 입력 훅

| 훅 | 설명 |
|----|------|
| `useTextInput.ts` | 기본 텍스트 입력 처리 (커서, 선택, 클립보드) |
| `useVimInput.ts` | Vim 모드 텍스트 입력 (useTextInput 확장) |
| `useInputBuffer.ts` | 입력 버퍼링 |
| `useSearchInput.ts` | 검색 입력 상태 관리 |
| `usePasteHandler.ts` | 붙여넣기 이벤트 처리 |
| `useTypeahead.tsx` | 타입어헤드/자동완성 |
| `useArrowKeyHistory.tsx` | 화살표 키 히스토리 탐색 |
| `useHistorySearch.ts` | Ctrl+R 히스토리 검색 |
| `useCopyOnSelect.ts` | 선택 시 자동 복사 |

### 4.3 대화 및 히스토리 훅

| 훅 | 설명 |
|----|------|
| `useAssistantHistory.ts` | 어시스턴트 대화 히스토리 관리 |
| `useLogMessages.ts` | 로그 메시지 관리 |
| `useDeferredHookMessages.ts` | 지연된 훅 메시지 처리 |
| `useAwaySummary.ts` | 부재 중 요약 |
| `useTurnDiffs.ts` | 턴 간 diff 계산 |

### 4.4 권한 및 도구 훅

| 훅 | 설명 |
|----|------|
| `useCanUseTool.tsx` | 도구 사용 가능 여부 확인 |
| `toolPermission/` | 도구 권한 관리 (하위 디렉토리) |
| `useMergedTools.ts` | 병합된 도구 목록 |
| `useMergedCommands.ts` | 병합된 명령 목록 |
| `useMergedClients.ts` | 병합된 MCP 클라이언트 목록 |

### 4.5 IDE 연동 훅

| 훅 | 설명 |
|----|------|
| `useIDEIntegration.tsx` | IDE 통합 메인 훅 |
| `useIdeConnectionStatus.ts` | IDE 연결 상태 |
| `useIdeLogging.ts` | IDE 로깅 |
| `useIdeSelection.ts` | IDE 텍스트 선택 |
| `useIdeAtMentioned.ts` | IDE에서의 @멘션 |
| `useDiffInIDE.ts` | IDE에서 diff 열기 |

### 4.6 백그라운드 및 네트워크 훅

| 훅 | 설명 |
|----|------|
| `useSessionBackgrounding.ts` | 세션 백그라운딩 관리 |
| `useBackgroundTaskNavigation.ts` | 백그라운드 태스크 네비게이션 |
| `useRemoteSession.ts` | 원격 세션 관리 |
| `useDirectConnect.ts` | 직접 연결 |
| `useSSHSession.ts` | SSH 세션 |
| `useMailboxBridge.ts` | 메일박스 브릿지 |
| `useInboxPoller.ts` | 인박스 폴러 |
| `useQueueProcessor.ts` | 큐 프로세서 |

### 4.7 팀/스웜 훅

| 훅 | 설명 |
|----|------|
| `useSwarmInitialization.ts` | 스웜 초기화 |
| `useSwarmPermissionPoller.ts` | 스웜 권한 폴링 |
| `useTeammateViewAutoExit.ts` | 팀원 뷰 자동 종료 |
| `useTaskListWatcher.ts` | 태스크 리스트 감시 |
| `useTasksV2.ts` | 태스크 관리 v2 |

### 4.8 UI 상태 훅

| 훅 | 설명 |
|----|------|
| `useTerminalSize.ts` | 터미널 크기 감시 |
| `useElapsedTime.ts` | 경과 시간 추적 |
| `useMinDisplayTime.ts` | 최소 표시 시간 보장 |
| `useTimeout.ts` | 타임아웃 관리 |
| `useBlink.ts` | 깜빡임 애니메이션 |
| `useDoublePress.ts` | 더블 프레스 감지 |
| `useAfterFirstRender.ts` | 첫 렌더링 후 실행 |
| `useNotifyAfterTimeout.ts` | 타임아웃 후 알림 |
| `useVirtualScroll.ts` | 가상 스크롤 |

### 4.9 설정 및 알림 훅

| 훅 | 설명 |
|----|------|
| `useSettings.ts` | 설정 읽기 |
| `useSettingsChange.ts` | 설정 변경 감지 |
| `useDynamicConfig.ts` | 동적 설정 |
| `useApiKeyVerification.ts` | API 키 검증 |
| `useUpdateNotification.ts` | 업데이트 알림 |
| `useIssueFlagBanner.ts` | 이슈 플래그 배너 |
| `useCommandKeybindings.tsx` | 명령 키바인딩 |
| `useGlobalKeybindings.tsx` | 전역 키바인딩 |

### 4.10 기타 특수 훅

| 훅 | 설명 |
|----|------|
| `useVoice.ts` / `useVoiceEnabled.ts` / `useVoiceIntegration.tsx` | 음성 입력 |
| `useMemoryUsage.ts` | 메모리 사용량 모니터링 |
| `useMainLoopModel.ts` | 메인 루프 모델 선택 |
| `usePrStatus.ts` | PR 상태 추적 |
| `useScheduledTasks.ts` | 예약 태스크 |
| `useTeleportResume.tsx` | 텔레포트 재개 |
| `useManagePlugins.ts` | 플러그인 관리 |
| `useSkillsChange.ts` | 스킬 변경 감지 |
| `usePromptsFromClaudeInChrome.tsx` | Chrome 확장에서의 프롬프트 |
| `useChromeExtensionNotification.tsx` | Chrome 확장 알림 |
| `useClaudeCodeHintRecommendation.tsx` | 힌트 추천 |
| `useLspPluginRecommendation.tsx` | LSP 플러그인 추천 |
| `useReplBridge.tsx` | REPL 브릿지 |

### 4.11 Ink 프레임워크 내장 훅

`src/ink/hooks/`(또는 `src/ink/components/` 내) 디렉토리의 프레임워크 레벨 훅:

- `use-input.ts` - 키보드 입력 처리
- `use-stdin.ts` - stdin 접근
- `use-app.ts` - 앱 컨텍스트
- `use-interval.ts` - 인터벌
- `use-animation-frame.ts` - 애니메이션 프레임
- `use-declared-cursor.ts` - 네이티브 커서 위치 선언
- `use-selection.ts` - 텍스트 선택
- `use-search-highlight.ts` - 검색 하이라이트
- `use-terminal-focus.ts` - 터미널 포커스
- `use-terminal-title.ts` - 터미널 타이틀
- `use-terminal-viewport.ts` - 터미널 뷰포트
- `use-tab-status.ts` - 탭 상태

---

## 5. Vim 모드

### 5.1 아키텍처 개요

`src/vim/` 디렉토리는 5개의 모듈로 구성된 완전한 Vim 에뮬레이션 시스템이다:
- `types.ts` - 상태 머신 타입 정의
- `transitions.ts` - 상태 전이 테이블
- `motions.ts` - 순수 함수 모션
- `operators.ts` - 순수 함수 오퍼레이터
- `textObjects.ts` - 텍스트 오브젝트 찾기

### 5.2 상태 머신

Vim 상태 머신은 두 개의 최상위 모드와 11개의 명령 상태를 가진다:

```
VimState
├── INSERT (insertedText 추적)
└── NORMAL (CommandState 머신)
    ├── idle
    ├── count (숫자 입력 중)
    ├── operator (d/c/y 후 모션 대기)
    ├── operatorCount (연산자 후 숫자 입력)
    ├── operatorFind (연산자 후 f/F/t/T 대기)
    ├── operatorTextObj (연산자 후 i/a 텍스트 오브젝트 대기)
    ├── find (f/F/t/T 문자 대기)
    ├── g (g 접두사 명령)
    ├── operatorG (연산자 후 g 접두사)
    ├── replace (r 후 대체 문자 대기)
    └── indent (>/>< 들여쓰기)
```

상태 전이 다이어그램:

```
idle ─┬─[d/c/y]──► operator ─┬─[motion]──► execute → idle
      ├─[1-9]────► count     ├─[0-9]────► operatorCount
      ├─[fFtT]───► find      ├─[ia]─────► operatorTextObj
      ├─[g]──────► g         └─[fFtT]───► operatorFind
      ├─[r]──────► replace
      └─[><]─────► indent

count ─┬─[0-9]────► count (숫자 누적)
       └─[기타]────► handleNormalInput(count포함) → idle

operator ── [같은 키] ──► lineOp (dd, cc, yy)
```

### 5.3 모션 (Motions)

`src/vim/motions.ts`의 `resolveMotion()`은 순수 함수로 커서 위치를 계산한다. count 적용은 반복 실행으로 처리되며, 이전 결과와 같으면 조기 중단한다:

```typescript
export function resolveMotion(key: string, cursor: Cursor, count: number): Cursor {
  let result = cursor
  for (let i = 0; i < count; i++) {
    const next = applySingleMotion(key, result)
    if (next.equals(result)) break
    result = next
  }
  return result
}
```

지원 모션:
- **기본**: `h`(좌), `l`(우), `j`(논리행 하), `k`(논리행 상), `gj/gk`(화면행)
- **단어**: `w`(다음 vim 단어), `b`(이전 vim 단어), `e`(단어 끝), `W/B/E`(WORD)
- **행**: `0`(행 시작), `^`(첫 비공백), `$`(행 끝), `G`(마지막 행)

모션 분류:
- **포함(inclusive)**: `e`, `E`, `$` - 목적지 문자를 포함
- **행 단위(linewise)**: `j`, `k`, `G` - 오퍼레이터 적용 시 전체 행 처리
- `gj`/`gk`는 `:help gj`에 따라 행 단위가 아닌 문자 단위 exclusive

### 5.4 오퍼레이터 (Operators)

`src/vim/operators.ts`는 delete, change, yank 세 가지 기본 연산자를 구현한다:

```typescript
export type OperatorContext = {
  cursor: Cursor
  text: string
  setText: (text: string) => void
  setOffset: (offset: number) => void
  enterInsert: (offset: number) => void
  getRegister: () => string
  setRegister: (content: string, linewise: boolean) => void
  getLastFind: () => { type: FindType; char: string } | null
  setLastFind: (type: FindType, char: string) => void
  recordChange: (change: RecordedChange) => void
}
```

구현된 연산:
- `executeOperatorMotion()` - 모션과 결합된 연산자 (dw, c$, yb 등)
- `executeOperatorFind()` - 찾기와 결합된 연산자 (df{char}, ct{char} 등)
- `executeOperatorTextObj()` - 텍스트 오브젝트와 결합 (diw, ca", yi( 등)
- `executeLineOp()` - 행 연산 (dd, cc, yy)
- `executeX()` - x 삭제
- `executeReplace()` - r 대체
- `executeToggleCase()` - ~ 대소문자 전환
- `executeOpenLine()` - o/O 새 행
- `executeJoin()` - J 행 합치기
- `executePaste()` - p/P 붙여넣기
- `executeIndent()` - >>/<< 들여쓰기

### 5.5 텍스트 오브젝트 (Text Objects)

`src/vim/textObjects.ts`의 `findTextObject()`는 그래핌 세그먼트를 사용하여 유니코드를 올바르게 처리한다:

지원 텍스트 오브젝트:
- `iw`/`aw` - vim 단어 (isVimWordChar 기준)
- `iW`/`aW` - WORD (비공백 기준)
- `i"`, `a"`, `i'`, `a'`, `` i` ``, `` a` `` - 인용부호
- `i(`, `a(`, `i)`, `a)`, `ib`, `ab` - 소괄호
- `i[`, `a[`, `i]`, `a]` - 대괄호
- `i{`, `a{`, `i}`, `a}`, `iB`, `aB` - 중괄호
- `i<`, `a<`, `i>`, `a>` - 꺾쇠괄호

괄호 매칭은 중첩 수준을 추적하며 (`findBracketObject`), 인용부호는 커서 기준 좌우 탐색으로 처리한다 (`findQuoteObject`).

### 5.6 useVimInput 훅 통합

`src/hooks/useVimInput.ts`는 Vim 상태 머신을 React 입력 시스템에 통합한다:

```typescript
export function useVimInput(props: UseVimInputProps): VimInputState {
  const vimStateRef = React.useRef<VimState>(createInitialVimState())
  const [mode, setMode] = useState<VimMode>('INSERT')
  const persistentRef = React.useRef<PersistentState>(createInitialPersistentState())

  // useTextInput을 래핑하되, inputFilter는 handleVimInput에서 한 번만 적용
  const textInput = useTextInput({ ...props, inputFilter: undefined })
  // ...
}
```

`PersistentState`는 명령 간 생존하는 메모리로, 레지스터(register), 마지막 찾기(lastFind), 마지막 변경(lastChange) 등을 보관하여 `.`(dot-repeat)과 붙여넣기를 지원한다.

---

## 6. Buddy/Companion 시스템

### 6.1 아키텍처 개요

`src/buddy/` 디렉토리는 6개의 파일로 구성된 컴패니언(동반자) 시스템이다. 사용자별로 결정론적으로 생성되는 ASCII 캐릭터가 입력 박스 옆에 표시되며, 대화에 반응한다.

### 6.2 Mulberry32 PRNG

`src/buddy/companion.ts`는 결정론적 캐릭터 생성을 위해 Mulberry32 PRNG를 사용한다:

```typescript
function mulberry32(seed: number): () => number {
  let a = seed >>> 0
  return function () {
    a |= 0
    a = (a + 0x6d2b79f5) | 0
    let t = Math.imul(a ^ (a >>> 15), 1 | a)
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296
  }
}
```

시드는 `hashString(userId + SALT)`로 생성되며, `SALT = 'friend-2026-401'`이다. Bun 환경에서는 `Bun.hash()`를, 그 외에는 FNV-1a 해시를 사용한다. 결과는 `rollCache`로 캐시되어 동일 userId에 대한 반복 호출을 최적화한다.

### 6.3 Rarity 시스템

5단계 희귀도 시스템이 존재한다:

```typescript
export const RARITIES = ['common', 'uncommon', 'rare', 'epic', 'legendary'] as const
```

희귀도에 따른 스탯 바닥값:
| 희귀도 | 바닥값 | 모자 |
|--------|--------|------|
| common | 5 | none |
| uncommon | 15 | 가능 |
| rare | 25 | 가능 |
| epic | 35 | 가능 |
| legendary | 50 | 가능 |

스탯은 `DEBUGGING`, `PATIENCE`, `CHAOS`, `WISDOM`, `SNARK` 5가지로, 하나의 피크 스탯(+50~80)과 하나의 덤프 스탯(-10~5), 나머지는 바닥값+0~40 범위에서 결정된다.

모자는 `none`, `crown`, `tophat`, `propeller`, `halo`, `wizard`, `beanie`, `tinyduck` 8종이며, common 희귀도에서는 항상 `none`이다.

shiny 확률은 1%(rng() < 0.01)이다.

### 6.4 종족과 외모

18종의 종족이 존재한다:
- duck, goose, blob, cat, dragon, octopus, owl, penguin, turtle, snail, ghost, axolotl, capybara, cactus, robot, rabbit, mushroom, chonk

눈 스타일 6가지: `'·', '✦', '×', '◉', '@', '°'`

종족 이름은 보안 문자열 검사를 우회하기 위해 `String.fromCharCode()`로 인코딩되어 있다:
```typescript
export const duck = c(0x64,0x75,0x63,0x6b) as 'duck'
export const goose = c(0x67, 0x6f, 0x6f, 0x73, 0x65) as 'goose'
```

### 6.5 ASCII 스프라이트

`src/buddy/sprites.ts`는 각 종족별 3프레임의 애니메이션 스프라이트를 정의한다. 각 스프라이트는 5행 x 12열이며, `{E}`는 눈 플레이스홀더이다:

```
duck (프레임 0):

    __
  <(· )___
   (  ._>
    `--´

goose (프레임 0):

     (·>
     ||
   _(__)_
    ^^^^
```

### 6.6 CompanionSprite 컴포넌트

`src/buddy/CompanionSprite.tsx`는 스프라이트 렌더링과 대화 버블을 담당한다:

- **타이밍**: 500ms 틱 간격 (`TICK_MS = 500`)
- **버블 표시**: 20틱(~10초) 동안 표시 후 6틱(~3초) 페이드
- **쓰다듬기**: `/buddy pet` 명령 시 2.5초간 하트 파티클
- **유휴 시퀀스**: `[0, 0, 0, 0, 1, 0, 0, 0, -1, 0, 0, 2, 0, 0, 0]` (-1은 깜빡임)
- **SpeechBubble**: 30자 줄바꿈, 라운드 보더, 페이드 시 dimColor

### 6.7 Companion 생성 플로우

```
userId → hashString(userId + SALT) → mulberry32(hash) → roll()
  ├── rollRarity(rng) → common/uncommon/rare/epic/legendary
  ├── pick(rng, SPECIES) → 종족
  ├── pick(rng, EYES) → 눈
  ├── pick(rng, HATS) → 모자 (common은 none)
  ├── rng() < 0.01 → shiny 여부
  └── rollStats(rng, rarity) → 5개 스탯
```

`getCompanion()`은 저장된 소울(이름 등)과 새로 생성된 뼈대(bones)를 병합하여 반환한다. 뼈대는 영구 저장하지 않으므로 종족 이름이나 배열 변경이 기존 컴패니언을 깨뜨리지 않는다.

### 6.8 프롬프트 통합

`src/buddy/prompt.ts`는 컴패니언을 시스템 프롬프트에 주입한다:
```typescript
export function companionIntroText(name: string, species: string): string {
  return `# Companion\n\nA small ${species} named ${name} sits beside the user's input box...`
}
```

사용자가 컴패니언 이름을 부르면 버블이 응답하고, Claude는 최소한의 개입만 한다.

---

## 7. 성능 최적화

### 7.1 Blit 최적화

`src/ink/render-node-to-output.ts`에서 구현된 blit 최적화는 프레임 간 변경되지 않은 노드를 이전 Screen에서 직접 복사한다:

- `prevScreen`이 존재하면 노드의 이전 프레임 위치와 비교
- 위치/크기가 동일하고 `dirty` 플래그가 false이면 `blitRegion()`으로 직접 복사
- 절대 위치 노드 제거 시 `consumeAbsoluteRemovedFlag()`로 blit을 비활성화

`layoutShifted` 플래그는 Yoga 위치/크기가 캐시된 값과 다를 때 설정되며, 프레임 전체 재렌더링이 필요한지 판단한다. 안정 상태(스피너 틱, 텍스트 스트림)에서는 `layoutShifted = false`이므로 변경된 셀만 diff하여 O(changed) 성능을 달성한다.

### 7.2 Dirty 플래그 시스템

DOM 노드의 `dirty` 플래그는 리렌더링 범위를 최소화한다:

```typescript
export function markDirty(node: DOMElement): void {
  // 조상 체인을 따라 올라가며 dirty 표시
  // 이미 dirty인 노드를 만나면 중단 (상위도 이미 dirty)
}
```

이벤트 핸들러는 `_eventHandlers`에 별도 저장되어 핸들러 ID 변경만으로는 dirty가 트리거되지 않는다. 이는 blit 최적화를 보존하는 핵심 설계이다.

### 7.3 Screen 재사용과 더블 버퍼링

`src/ink/ink.tsx`에서 frontFrame/backFrame을 교대 사용한다:
```typescript
private frontFrame: Frame    // 현재 표시 중
private backFrame: Frame     // 다음 렌더링 대상
```

Output 객체는 프레임 간 재사용되어 `charCache`(토크나이즈 + 그래핌 클러스터링 결과)가 유지된다. 대부분의 행이 프레임 간 변경되지 않으므로 캐시 히트율이 높다.

### 7.4 스크롤 최적화

ScrollBox의 `pendingScrollDelta`는 프레임당 최대 드레인량(`SCROLL_MAX_PER_FRAME`)을 제한하여 빠른 스크롤에도 중간 프레임을 표시한다. 방향 반전은 누적기(accumulator) 방식으로 자연스럽게 상쇄된다.

`scrollHint`를 통한 DECSTBM 하드웨어 스크롤 최적화:
```typescript
export type ScrollHint = { top: number; bottom: number; delta: number }
```
ScrollBox의 scrollTop만 변경되었을 때 `log-update.ts`가 CSI SU/SD 시퀀스를 사용하여 뷰포트 전체를 다시 쓰는 대신 하드웨어 스크롤을 발동시킨다.

### 7.5 Diff 최적화 (optimizer.ts)

`src/ink/optimizer.ts`는 터미널에 쓰기 전 diff 패치를 단일 패스로 최적화한다:

```typescript
export function optimize(diff: Diff): Diff {
  // 적용 규칙:
  // - 빈 stdout 패치 제거
  // - 연속 cursorMove 병합 (좌표 합산)
  // - cursorMove(0,0) 제거
  // - 연속 cursorTo는 마지막만 유지
  // - 인접 스타일 패치 연결
  // - 연속 동일 하이퍼링크 중복 제거
  // - 커서 숨기기/보이기 쌍 상쇄
  // - count=0인 clear 패치 제거
}
```

### 7.6 인턴 풀 (Interning Pools)

세 가지 인턴 풀이 메모리 효율을 극대화한다:

**CharPool**: ASCII 문자는 `Int32Array[128]`로 O(1) 접근. 비ASCII는 `Map<string, number>`. 인턴된 ID는 Screen 간 유효하므로 blit 시 재인턴 불필요, diff 시 정수 비교로 문자열 비교 회피.

**StylePool**: 세션 수명. ANSI 스타일 코드를 `styleId` 정수로 매핑. SGR 7(inverse) 코드의 endCode에 `VISIBLE_ON_SPACE` 플래그를 설정하여 반전된 공백이 투명 처리되지 않도록 한다.

**HyperlinkPool**: 5분마다 리셋. `setCellAt`에서 프레임마다 인턴(Map.get 수준의 비용).

### 7.7 React Compiler 최적화

컴포넌트 전반에 `react/compiler-runtime`의 `_c` 함수가 사용되어 React Compiler의 자동 메모이제이션이 적용된다:

```typescript
import { c as _c } from "react/compiler-runtime"
function Box(t0) {
  const $ = _c(42)  // 42개 슬롯의 메모이제이션 캐시
  // ...
  if ($[0] !== someDep) {
    // 의존성이 변경된 경우에만 재계산
    $[0] = someDep
    $[1] = result
  }
}
```

이 자동 메모이제이션은 수동 `useMemo`/`useCallback`보다 더 세밀한 수준에서 불필요한 재계산을 방지한다.

### 7.8 discreteUpdates

Reconciler의 이벤트 우선순위 시스템을 활용하여 키보드 입력 같은 discrete 이벤트는 `DiscreteEventPriority`로, 마우스 이동은 `ContinuousEventPriority`로 처리된다. 이를 통해 React의 배치 업데이트가 이벤트 특성에 맞게 최적화된다.

### 7.9 Yoga 프로파일링

커밋 인스트루멘테이션이 내장되어 있다:
```typescript
export function recordYogaMs(ms: number): void { _lastYogaMs = ms }
export function getLastYogaMs(): number { return _lastYogaMs }
```

`CLAUDE_CODE_COMMIT_LOG` 환경 변수 설정 시 커밋 간격, Yoga 레이아웃 시간, 페인트 시간이 파일에 기록되며, 20ms 이상의 느린 Yoga 호출과 10ms 이상의 느린 페인트를 자동 감지한다.

---

## 요약

Claude Code의 UI 시스템은 터미널이라는 제한된 환경에서 브라우저 수준의 인터랙티브 경험을 제공하기 위해, React의 Reconciler부터 Yoga WASM 레이아웃, 커스텀 이벤트 디스패칭, 더블 버퍼 Screen 관리, 하드웨어 스크롤 최적화까지 전 스택을 자체 구현한 프레임워크이다.

300개 이상의 컴포넌트와 85개 이상의 커스텀 훅은 메시지 렌더링, 권한 관리, MCP 서버 관리, IDE 연동, 팀 협업, 음성 입력 등 현대적 개발 도구에 필요한 모든 UI를 커버한다.

Vim 모드의 완전한 상태 머신 구현과 Buddy 시스템의 결정론적 캐릭터 생성은 CLI 도구가 가질 수 있는 깊이와 재미를 보여주며, blit 최적화, 인턴 풀, React Compiler, DECSTBM 하드웨어 스크롤 등의 성능 기법은 60fps 터미널 렌더링을 현실로 만든다.

---

## 부록 A. Vim 모드 상태 머신 심층 분석

### A.1 상태 전이 테이블 (Transition Table)

`src/vim/transitions.ts`의 `transition()` 함수는 현재 `CommandState`의 `type`에 따라 11개의 전이 함수로 디스패치한다. 이 구조는 TypeScript의 판별 유니온(discriminated union)을 활용하여 컴파일 타임에 모든 상태를 빠짐없이 처리하도록 강제한다:

```typescript
export type TransitionResult = {
  next?: CommandState    // 다음 상태 (없으면 idle로 복귀)
  execute?: () => void   // 즉시 실행할 연산
}

export function transition(
  state: CommandState,
  input: string,
  ctx: TransitionContext,
): TransitionResult {
  switch (state.type) {
    case 'idle':            return fromIdle(input, ctx)
    case 'count':           return fromCount(state, input, ctx)
    case 'operator':        return fromOperator(state, input, ctx)
    case 'operatorCount':   return fromOperatorCount(state, input, ctx)
    case 'operatorFind':    return fromOperatorFind(state, input, ctx)
    case 'operatorTextObj': return fromOperatorTextObj(state, input, ctx)
    case 'find':            return fromFind(state, input, ctx)
    case 'g':               return fromG(state, input, ctx)
    case 'operatorG':       return fromOperatorG(state, input, ctx)
    case 'replace':         return fromReplace(state, input, ctx)
    case 'indent':          return fromIndent(state, input, ctx)
  }
}
```

`TransitionContext`는 `OperatorContext`를 확장하여 `onUndo`(u 키)와 `onDotRepeat`(. 키)를 추가한다.

### A.2 handleNormalInput: 공유 입력 핸들러

`idle`와 `count` 상태에서 공유하는 `handleNormalInput()`은 NORMAL 모드의 핵심 디스패처이다. 입력별 처리:

| 입력 | 동작 |
|------|------|
| `d`/`c`/`y` | `operator` 상태 진입 (`OPERATORS` 맵에서 `Operator` 타입 조회) |
| `h`/`l`/`j`/`k`/`w`/`b`/`e`/`W`/`B`/`E`/`0`/`^`/`$` | `resolveMotion()` 호출 후 커서 이동 |
| `f`/`F`/`t`/`T` | `find` 상태 진입 (다음 키 대기) |
| `g` | `g` 상태 진입 (`gg`, `gj`, `gk` 처리) |
| `r` | `replace` 상태 진입 |
| `>`/`<` | `indent` 상태 진입 |
| `~` | `executeToggleCase(count, ctx)` |
| `x` | `executeX(count, ctx)` |
| `J` | `executeJoin(count, ctx)` |
| `p`/`P` | `executePaste(input === 'p', count, ctx)` |
| `D` | `executeOperatorMotion('delete', '$', 1, ctx)` (행 끝까지 삭제) |
| `C` | `executeOperatorMotion('change', '$', 1, ctx)` (행 끝까지 변경) |
| `Y` | `executeLineOp('yank', count, ctx)` (행 전체 복사) |
| `G` | count 없으면 마지막 행, 있으면 N번째 행으로 이동 |
| `.` | `ctx.onDotRepeat?.()` (dot-repeat) |
| `;`/`,` | `executeRepeatFind()` (마지막 찾기 반복/역방향) |
| `u` | `ctx.onUndo?.()` |
| `i`/`I`/`a`/`A` | INSERT 모드 진입 (위치별) |
| `o`/`O` | `executeOpenLine()` (새 행 삽입 후 INSERT) |

### A.3 14개 모션 상세

`src/vim/motions.ts`의 `applySingleMotion()`은 `Cursor` 객체의 메서드를 호출하는 순수 함수이다:

```typescript
function applySingleMotion(key: string, cursor: Cursor): Cursor {
  switch (key) {
    case 'h':  return cursor.left()
    case 'l':  return cursor.right()
    case 'j':  return cursor.downLogicalLine()
    case 'k':  return cursor.upLogicalLine()
    case 'gj': return cursor.down()        // 화면행 (wrapped line) 이동
    case 'gk': return cursor.up()          // 화면행 이동
    case 'w':  return cursor.nextVimWord()
    case 'b':  return cursor.prevVimWord()
    case 'e':  return cursor.endOfVimWord()
    case 'W':  return cursor.nextWORD()
    case 'B':  return cursor.prevWORD()
    case 'E':  return cursor.endOfWORD()
    case '0':  return cursor.startOfLogicalLine()
    case '^':  return cursor.firstNonBlankInLogicalLine()
    case '$':  return cursor.endOfLogicalLine()
    case 'G':  return cursor.startOfLastLine()
    default:   return cursor
  }
}
```

모션 분류 함수:
- `isInclusiveMotion(key)`: `'eE$'` - 목적지 문자를 포함 (오퍼레이터 범위 계산 시 `nextOffset()` 적용)
- `isLinewiseMotion(key)`: `'jkG'` 또는 `'gg'` - 오퍼레이터와 결합 시 전체 행 단위로 처리

count 적용은 반복 실행 방식이며, 이전 결과와 동일하면 조기 중단하여 무한 루프를 방지한다:

```typescript
export function resolveMotion(key: string, cursor: Cursor, count: number): Cursor {
  let result = cursor
  for (let i = 0; i < count; i++) {
    const next = applySingleMotion(key, result)
    if (next.equals(result)) break  // 벽에 도달하면 중단
    result = next
  }
  return result
}
```

### A.4 11개 오퍼레이터 함수 상세

`src/vim/operators.ts`의 `OperatorContext`는 오퍼레이터 실행에 필요한 모든 의존성을 주입 가능한 인터페이스로 추상화한다:

```typescript
export type OperatorContext = {
  cursor: Cursor
  text: string
  setText: (text: string) => void       // 텍스트 변경
  setOffset: (offset: number) => void   // 커서 이동
  enterInsert: (offset: number) => void // INSERT 모드 전환
  getRegister: () => string             // 레지스터 읽기
  setRegister: (content: string, linewise: boolean) => void  // 레지스터 쓰기
  getLastFind: () => { type: FindType; char: string } | null
  setLastFind: (type: FindType, char: string) => void
  recordChange: (change: RecordedChange) => void  // dot-repeat 기록
}
```

11개 공개 함수:

| 함수 | 설명 | 핵심 동작 |
|------|------|-----------|
| `executeOperatorMotion()` | `dw`, `c$`, `yb` 등 | 모션 해석 -> 범위 계산 -> `applyOperator()` |
| `executeOperatorFind()` | `df{char}`, `ct{char}` 등 | `cursor.findCharacter()` -> 범위 계산 -> `applyOperator()` |
| `executeOperatorTextObj()` | `diw`, `ca"`, `yi(` 등 | `findTextObject()` -> `applyOperator()` |
| `executeLineOp()` | `dd`, `cc`, `yy` | 논리행 범위 계산 -> 행 단위 처리 |
| `executeX()` | `x` | 그래핌 단위 삭제 (코드 유닛이 아닌 그래핌) |
| `executeReplace()` | `r{char}` | 그래핌 단위 교체 |
| `executeToggleCase()` | `~` | 대소문자 전환 (그래핌 단위) |
| `executeJoin()` | `J` | 행 합치기 (선행 공백 제거 후 스페이스 삽입) |
| `executePaste()` | `p`/`P` | 레지스터 내용 붙여넣기 (행 단위/문자 단위 구분) |
| `executeIndent()` | `>>`/`<<` | 2칸 스페이스 들여쓰기/내어쓰기 |
| `executeOpenLine()` | `o`/`O` | 새 행 삽입 후 INSERT 모드 진입 |

`cw`/`cW` 특수 처리: Vim과 동일하게 `change` + `w`는 다음 단어 시작이 아니라 현재 단어 끝까지를 범위로 잡는다:

```typescript
// Special case: cw/cW changes to end of word, not start of next word
if (op === 'change' && (motion === 'w' || motion === 'W')) {
  let wordCursor = cursor
  for (let i = 0; i < count - 1; i++) {
    wordCursor = motion === 'w' ? wordCursor.nextVimWord() : wordCursor.nextWORD()
  }
  const wordEnd = motion === 'w' ? wordCursor.endOfVimWord() : wordCursor.endOfWORD()
  to = cursor.measuredText.nextOffset(wordEnd.offset)
}
```

이미지 참조 안전 처리: 단어 모션이 `[Image #N]` 칩 내부에 착지할 수 있으므로, 범위를 칩 전체로 확장한다:

```typescript
from = cursor.snapOutOfImageRef(from, 'start')
to = cursor.snapOutOfImageRef(to, 'end')
```

### A.5 15개 텍스트 오브젝트 상세

`src/vim/textObjects.ts`의 `findTextObject()`는 그래핌 세그먼터(`Intl.Segmenter`)를 사용하여 유니코드를 올바르게 처리한다.

**PAIRS 정의** (구분자 쌍):
```typescript
const PAIRS: Record<string, [string, string]> = {
  '(': ['(', ')'],  ')': ['(', ')'],  'b': ['(', ')'],
  '[': ['[', ']'],  ']': ['[', ']'],
  '{': ['{', '}'],  '}': ['{', '}'],  'B': ['{', '}'],
  '<': ['<', '>'],  '>': ['<', '>'],
  '"': ['"', '"'],  "'": ["'", "'"],   '`': ['`', '`'],
}
```

**단어 오브젝트** (`findWordObject`):
- 그래핌 배열로 사전 분할하여 서로게이트 쌍, 결합 문자 안전 처리
- `isVimWordChar`, `isVimWhitespace`, `isVimPunctuation`으로 문자 분류
- `inner`: 단어 경계만 포함
- `around`: 후행 공백 우선, 후행 공백 없으면 선행 공백 포함

**인용부호 오브젝트** (`findQuoteObject`):
- 현재 행 내에서만 탐색 (줄바꿈을 넘지 않음)
- 인용부호를 0-1, 2-3, 4-5 방식으로 쌍을 지어 매칭
- `inner`: 인용부호 내부만, `around`: 인용부호 포함

**괄호 오브젝트** (`findBracketObject`):
- 커서 위치에서 좌측으로 여는 괄호 탐색 (중첩 depth 추적)
- 매칭되는 닫는 괄호를 우측으로 탐색
- 두 단계 모두 중첩을 정확히 추적

### A.6 Dot-Repeat (.명령) 메커니즘

`useVimInput`에서 dot-repeat는 `PersistentState.lastChange`에 기록된 `RecordedChange`를 재실행하는 방식으로 구현된다:

```typescript
export type RecordedChange =
  | { type: 'insert'; text: string }
  | { type: 'operator'; op: Operator; motion: string; count: number }
  | { type: 'operatorTextObj'; op: Operator; objType: string; scope: TextObjScope; count: number }
  | { type: 'operatorFind'; op: Operator; find: FindType; char: string; count: number }
  | { type: 'replace'; char: string; count: number }
  | { type: 'x'; count: number }
  | { type: 'toggleCase'; count: number }
  | { type: 'indent'; dir: '>' | '<'; count: number }
  | { type: 'openLine'; direction: 'above' | 'below' }
  | { type: 'join'; count: number }
```

`replayLastChange()`는 `createOperatorContext(cursor, true)`를 호출하여 `isReplay=true`를 전달한다. 이 경우 `recordChange`는 빈 함수가 되어, 재실행이 `lastChange`를 덮어쓰지 않는다:

```typescript
recordChange: isReplay
  ? () => {}  // replay 중에는 기록하지 않음
  : (change: RecordedChange) => {
      persistentRef.current.lastChange = change
    }
```

INSERT 모드에서의 텍스트 입력도 `insertedText` 필드로 추적되어, Escape로 NORMAL 모드 전환 시 `{ type: 'insert', text: insertedText }`로 기록된다.

---

## 부록 B. React Hooks 카탈로그 심층 분석

### B.1 입력 시스템 훅

**useTextInput** (`src/hooks/useTextInput.ts`)

텍스트 입력의 기반 훅으로, 다음을 관리한다:
- `Cursor` 객체를 통한 커서 위치/선택 범위 관리
- Emacs 스타일 kill ring (`pushToKillRing`, `getLastKill`, `yankPop`)
- 입력 필터 (`inputFilter`) 체인
- 이미지 붙여넣기 (`onImagePaste`)
- 인라인 고스트 텍스트 (`inlineGhostText`)
- 멀티라인 편집, 히스토리 탐색

```typescript
export type UseTextInputProps = {
  value: string
  onChange: (value: string) => void
  onSubmit?: (value: string) => void
  columns: number
  cursorChar: string
  multiline?: boolean
  inputFilter?: (input: string, key: Key) => string
  inlineGhostText?: InlineGhostText
  maxVisibleLines?: number
  externalOffset: number
  onOffsetChange: (offset: number) => void
  // ... 기타 20개 이상의 props
}
```

**useVimInput** (`src/hooks/useVimInput.ts`)

`useTextInput`을 래핑하여 Vim 모드를 추가한다. 핵심 설계:
- `vimStateRef`로 Vim 상태를 React 외부에서 관리 (리렌더 최소화)
- `persistentRef`로 레지스터, lastFind, lastChange를 명령 간 보존
- `inputFilter`는 `handleVimInput` 진입 시 한 번만 적용하여 상태 필터가 모드 전환을 거쳐도 정상 동작
- Ctrl 키는 항상 기본 `textInput.onInput`으로 패스스루
- Enter는 모드와 무관하게 패스스루 (NORMAL 모드에서도 제출 가능)

**useInputBuffer** (`src/hooks/useInputBuffer.ts`)

Undo 스택을 위한 입력 버퍼:

```typescript
export type BufferEntry = {
  text: string
  cursorOffset: number
  pastedContents: Record<number, PastedContent>
  timestamp: number
}
```

디바운스(`debounceMs`)로 빠른 타이핑 중 중간 상태를 병합하여 Undo 단위를 의미 있게 유지한다.

### B.2 히스토리 관리 훅

**useAssistantHistory** (`src/hooks/useAssistantHistory.ts`)
- 어시스턴트 대화 히스토리를 세션 간 영구 저장/복원
- 프로그레시브 로딩 지원

**useHistorySearch** (`src/hooks/useHistorySearch.ts`)
- Ctrl+R로 트리거되는 역방향 히스토리 검색 (atuin 스타일)

**useArrowKeyHistory** (`src/hooks/useArrowKeyHistory.tsx`)
- 위/아래 화살표 키로 입력 히스토리 탐색

### B.3 권한 및 도구 훅

**useCanUseTool** (`src/hooks/useCanUseTool.tsx`)
- 도구 사용 가능 여부를 결정
- `ToolPermissionContext`와 `Tool` 타입 기반

**useMergedTools/useMergedClients/useMergedCommands**
- MCP 서버에서 제공하는 도구/클라이언트/명령을 내장 도구와 병합
- `mergeAndFilterTools()`로 중복 제거 및 필터링

### B.4 IDE 연동 훅

**useIDEIntegration** (`src/hooks/useIDEIntegration.tsx`)
- IDE(VS Code 등)와의 양방향 통신 메인 훅
- 파일 열기, diff 표시, 선택 동기화

**useIdeSelection** (`src/hooks/useIdeSelection.ts`)
- IDE에서의 텍스트 선택 상태를 실시간 동기화

**useIdeConnectionStatus** (`src/hooks/useIdeConnectionStatus.ts`)
- IDE 연결 상태 모니터링 (connected/disconnected/reconnecting)

**useDiffInIDE** (`src/hooks/useDiffInIDE.ts`)
- IDE 내장 diff 뷰어로 파일 변경 사항 표시

### B.5 팀/스웜 훅

**useSwarmInitialization** (`src/hooks/useSwarmInitialization.ts`)
- 스웜 모드 초기화 (리더/워커 역할 설정)

**useSwarmPermissionPoller** (`src/hooks/useSwarmPermissionPoller.ts`)
- 워커의 권한 요청을 리더에게 전달하는 폴링 메커니즘
- `registerSandboxPermissionCallback()`으로 샌드박스 권한 콜백 등록

**useTeammateViewAutoExit** (`src/hooks/useTeammateViewAutoExit.ts`)
- 팀원 뷰에서 자동 종료 타이밍 관리

**useTasksV2** (`src/hooks/useTasksV2.ts`)
- 태스크 관리 v2 (생성, 상태 전이, 완료 처리)
- `useTasksV2WithCollapseEffect`로 UI 접기 효과 포함

### B.6 UI 상태 훅

**useVirtualScroll** (`src/hooks/useVirtualScroll.ts`)

가상 스크롤 최적화 훅으로, 다음 상수들이 성능을 결정한다:

```typescript
const DEFAULT_ESTIMATE = 3    // 미측정 항목의 추정 높이 (의도적으로 낮게)
const OVERSCAN_ROWS = 80      // 뷰포트 상하 여분 렌더링 행
const COLD_START_COUNT = 30   // 레이아웃 전 초기 렌더링 항목 수
const SCROLL_QUANTUM = 40     // scrollTop 양자화 (OVERSCAN >> 1)
const MAX_MOUNTED_ITEMS = 300 // 마운트된 아이템 상한
const SLIDE_STEP = 25         // 한 커밋당 최대 새 마운트 수
```

`SCROLL_QUANTUM`은 `useSyncExternalStore` 스냅샷의 양자화 단위이다. 매 휠 틱마다 React 커밋을 트리거하는 대신, 40행 단위로 범위가 변경될 때만 재렌더링한다. ScrollBox의 `forceRender`는 실제 scrollTop으로 시각적 스크롤을 유지하므로, React가 인지하는 것과 무관하게 부드러운 스크롤이 보장된다.

**useTerminalSize** (`src/hooks/useTerminalSize.ts`)
- `process.stdout.columns`/`rows` 변경 감지

**useBlink** (`src/hooks/useBlink.ts`)
- 깜빡임 애니메이션 (커서 등)

**useDoublePress** (`src/hooks/useDoublePress.ts`)
- 빠른 연속 입력 감지 (Ctrl+C 더블 프레스 종료 등)

### B.7 백그라운드 및 네트워크 훅

**useSessionBackgrounding** (`src/hooks/useSessionBackgrounding.ts`)
- 세션을 백그라운드로 전환/복원
- `isBgSession()` 상태 추적

**useMailboxBridge** (`src/hooks/useMailboxBridge.ts`)
- 워커와 리더 간 메시지 브릿지

**useInboxPoller** (`src/hooks/useInboxPoller.ts`)
- 인박스 메시지 폴링 (팀 협업 메시지)

**useQueueProcessor** (`src/hooks/useQueueProcessor.ts`)
- 명령 큐 순차 처리

**useRemoteSession/useDirectConnect/useSSHSession**
- 원격 세션, 직접 연결, SSH 세션 관리

### B.8 설정 및 알림 훅

**useSettings/useSettingsChange/useDynamicConfig**
- 설정 읽기, 변경 감지, 동적 구성

**useCommandKeybindings** (`src/hooks/useCommandKeybindings.tsx`)
- 명령별 키바인딩 등록/해제

**useGlobalKeybindings** (`src/hooks/useGlobalKeybindings.tsx`)
- 전역 키바인딩 (Ctrl+L, Ctrl+R 등)

### B.9 음성 및 특수 훅

**useVoice/useVoiceEnabled/useVoiceIntegration**
- 음성 입력 모드 (feature flag `VOICE_MODE`로 조건부 로드)
- `VoiceKeybindingHandler`로 키바인딩 통합
- Dead code elimination: `feature('VOICE_MODE')` false이면 모듈 전체 제거

**useMemoryUsage** (`src/hooks/useMemoryUsage.ts`)
- `process.memoryUsage()` 기반 모니터링

**usePrStatus** (`src/hooks/usePrStatus.ts`)
- PR 상태 실시간 추적

**useReplBridge** (`src/hooks/useReplBridge.tsx`)
- REPL과 외부 시스템 간 브릿지

---

## 부록 C. Screen 구성 심층 분석

### C.1 REPL.tsx 의존성 지도

`src/screens/REPL.tsx`는 100개 이상의 import를 가진 Claude Code의 핵심 화면이다. 조건부 import를 통한 dead code elimination이 적극 활용된다:

```typescript
// feature flag 기반 조건부 로드
const useVoiceIntegration = feature('VOICE_MODE')
  ? require('../hooks/useVoiceIntegration.js').useVoiceIntegration
  : () => ({ stripTrailing: () => 0, handleKeyEvent: () => {}, resetAnchor: () => {} })

const useFrustrationDetection = "external" === 'ant'
  ? require('../components/FeedbackSurvey/useFrustrationDetection.js').useFrustrationDetection
  : () => ({ state: 'closed', handleTranscriptSelect: () => {} })

const getCoordinatorUserContext = feature('COORDINATOR_MODE')
  ? require('../coordinator/coordinatorMode.js').getCoordinatorUserContext
  : () => ({})

const useScheduledTasks = feature('AGENT_TRIGGERS')
  ? require('../hooks/useScheduledTasks.js').useScheduledTasks
  : null
```

이 패턴은 `bun:bundle`의 `feature()` 함수를 사용하여 빌드 타임에 미사용 코드를 완전히 제거한다. 외부 빌드에서는 Anthropic 내부 전용 기능(좌절 감지, 조직 경고 등)이 번들에 포함되지 않는다.

### C.2 REPL.tsx 주요 기능 영역

REPL 화면의 기능을 계층별로 정리한다:

**상태 관리 계층:**
- `useAppState`/`useSetAppState` - 전역 앱 상태
- `useMainLoopModel` - 모델 선택
- `useCostSummary` - 비용 추적

**입력 계층:**
- `PromptInput` - 메인 입력 컴포넌트
- `useSearchInput` - Ctrl+F 검색
- `useInput` - 저수준 키보드 입력
- `CancelRequestHandler` - 요청 취소

**메시지 표시 계층:**
- `Messages`/`VirtualMessageList` - 메시지 목록 (가상 스크롤)
- `MessageSelector` - 메시지 편집/재시도
- `useSearchHighlight` - 검색 하이라이트

**권한/도구 계층:**
- `PermissionRequest` - 도구 권한 요청 UI
- `useCanUseTool` - 도구 사용 가능 여부
- `useMergedTools`/`useMergedClients`/`useMergedCommands` - 병합된 도구 풀

**팀 협업 계층:**
- `useSwarmInitialization` - 스웜 초기화
- `WorkerPendingPermission` - 워커 권한 대기
- `TeammateViewHeader` - 팀원 뷰 헤더
- `TaskListV2` - 태스크 목록

**외부 연동 계층:**
- `useIDEIntegration`/`useIdeLogging` - IDE 연동
- `useRemoteSession`/`useDirectConnect`/`useSSHSession` - 원격 세션
- `useVoiceIntegration` - 음성 모드
- `KeybindingSetup`/`GlobalKeybindingHandlers`/`CommandKeybindingHandlers` - 키바인딩

### C.3 Doctor.tsx 진단 항목

`src/screens/Doctor.tsx`는 다음 진단 정보를 수집한다:
- `getDoctorDiagnostic()` - 시스템 환경 진단
- `checkContextWarnings()` - 컨텍스트 구성 경고
- `ValidationErrorsList` - CLAUDE.md 등 설정 파일 유효성 오류
- `SandboxDoctorSection` - 샌드박스 상태 확인
- `DistTagsDisplay` - npm/GCS 배포 태그 비교
- `KeybindingWarnings` - 충돌하는 키바인딩
- `McpParsingWarnings` - MCP 설정 파싱 오류
- PID 기반 잠금 상태, 환경 변수 검증, 에이전트 정보

### C.4 ResumeConversation.tsx 세션 복원 플로우

`src/screens/ResumeConversation.tsx`의 세션 복원 과정:

1. `LogSelector`로 이전 세션 목록 표시
2. `loadConversationForResume()` - 대화 데이터 로드
3. `restoreAgentFromSession()` - 에이전트 상태 복원
4. `restoreWorktreeForResume()` - git 워크트리 복원
5. `checkCrossProjectResume()` - 다른 프로젝트의 세션인지 확인

검색 기능:
- `agenticSessionSearch()` - PR 번호/URL 기반 세션 검색
- 프로그레시브 로딩: `loadSameRepoMessageLogsProgressive()`, `loadAllProjectsMessageLogsProgressive()`

---

## 부록 D. Buddy/Companion 시스템 심층 분석

### D.1 Mulberry32 PRNG 상세

`src/buddy/companion.ts`의 Mulberry32는 32비트 시드에서 결정론적 난수를 생성하는 경량 PRNG이다:

```typescript
function mulberry32(seed: number): () => number {
  let a = seed >>> 0
  return function () {
    a |= 0
    a = (a + 0x6d2b79f5) | 0
    let t = Math.imul(a ^ (a >>> 15), 1 | a)
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296
  }
}
```

시드 생성은 환경에 따라 분기한다:
```typescript
function hashString(s: string): number {
  if (typeof Bun !== 'undefined') {
    return Number(BigInt(Bun.hash(s)) & 0xffffffffn)  // Bun 네이티브 해시
  }
  // FNV-1a 해시 (폴백)
  let h = 2166136261
  for (let i = 0; i < s.length; i++) {
    h ^= s.charCodeAt(i)
    h = Math.imul(h, 16777619)
  }
  return h >>> 0
}
```

캐시 전략: `rollCache`는 단일 엔트리 캐시로, 동일 `userId`에 대한 반복 호출(500ms 틱, 키스트로크, 턴 옵저버)을 최적화한다.

### D.2 Rarity 가중치와 스탯 시스템

**가중치 기반 희귀도 결정:**
```typescript
export const RARITY_WEIGHTS = {
  common: 60,      // 60%
  uncommon: 25,     // 25%
  rare: 10,         // 10%
  epic: 4,          // 4%
  legendary: 1,     // 1%
} as const
```

**희귀도별 시각 표현:**
```typescript
export const RARITY_STARS = {
  common: '★', uncommon: '★★', rare: '★★★', epic: '★★★★', legendary: '★★★★★',
}

export const RARITY_COLORS = {
  common: 'inactive',    uncommon: 'success',
  rare: 'permission',    epic: 'autoAccept',   legendary: 'warning',
}
```

**스탯 롤링 알고리즘:**
```typescript
function rollStats(rng: () => number, rarity: Rarity): Record<StatName, number> {
  const floor = RARITY_FLOOR[rarity]  // common:5, uncommon:15, rare:25, epic:35, legendary:50
  const peak = pick(rng, STAT_NAMES)
  let dump = pick(rng, STAT_NAMES)
  while (dump === peak) dump = pick(rng, STAT_NAMES)  // peak과 dump는 다른 스탯

  const stats = {} as Record<StatName, number>
  for (const name of STAT_NAMES) {
    if (name === peak) {
      stats[name] = Math.min(100, floor + 50 + Math.floor(rng() * 30))  // 피크: +50~80
    } else if (name === dump) {
      stats[name] = Math.max(1, floor - 10 + Math.floor(rng() * 15))    // 덤프: -10~5
    } else {
      stats[name] = floor + Math.floor(rng() * 40)                       // 일반: +0~40
    }
  }
  return stats
}
```

5개 스탯: `DEBUGGING`, `PATIENCE`, `CHAOS`, `WISDOM`, `SNARK`

### D.3 종족과 타입 시스템

18종의 종족은 보안 문자열 검사를 우회하기 위해 `String.fromCharCode()`로 인코딩된다. 이는 빌드 출력에서 코드네임 문자열이 grep되는 것을 방지하기 위함이다:

```typescript
const c = String.fromCharCode
export const duck = c(0x64,0x75,0x63,0x6b) as 'duck'
export const goose = c(0x67,0x6f,0x6f,0x73,0x65) as 'goose'
// ... 18종 모두 동일 패턴
```

`CompanionBones`(결정론적 부분)와 `CompanionSoul`(모델 생성 부분)의 분리:

```typescript
// 결정론적 - hash(userId)에서 재생성
export type CompanionBones = {
  rarity: Rarity; species: Species; eye: Eye; hat: Hat;
  shiny: boolean; stats: Record<StatName, number>
}

// 모델 생성 - config에 저장
export type CompanionSoul = { name: string; personality: string }

// 실제 사용 타입
export type Companion = CompanionBones & CompanionSoul & { hatchedAt: number }
```

이 분리 덕분에 `SPECIES` 배열 변경이나 종족 이름 수정이 기존 컴패니언을 깨뜨리지 않으며, 사용자가 config 파일을 편집하여 희귀도를 위조할 수 없다.

### D.4 ASCII 스프라이트 시스템

`src/buddy/sprites.ts`는 각 종족별 3프레임 애니메이션을 정의한다. 각 프레임은 5행 x 12열이며, `{E}`는 눈 플레이스홀더이다:

```
duck (프레임 0/1/2):
    __            __            __
  <(· )___      <(· )___      <(· )___
   (  ._>        (  ._>        (  .__>
    `--´          `--´~         `--´

goose (프레임 0/1/2):
     (·>          (·>           (·>>
     ||            ||           ||
   _(__)_        _(__)_       _(__)_
    ^^^^          ^^^^         ^^^^
```

유휴 애니메이션 시퀀스:
```typescript
const IDLE_SEQUENCE = [0, 0, 0, 0, 1, 0, 0, 0, -1, 0, 0, 2, 0, 0, 0]
// -1 = 깜빡임 (프레임 0에서 눈을 닫음)
```

### D.5 CompanionSprite 컴포넌트 타이밍

`src/buddy/CompanionSprite.tsx`의 타이밍 상수:

```typescript
const TICK_MS = 500           // 기본 틱 간격
const BUBBLE_SHOW = 20        // 말풍선 표시 시간 (~10초)
const FADE_WINDOW = 6         // 말풍선 페이드 시간 (~3초)
const PET_BURST_MS = 2500     // /buddy pet 하트 파티클 지속 시간
const MIN_COLS_FOR_FULL_SPRITE = 100  // 전체 스프라이트 표시 최소 터미널 너비
```

쓰다듬기 하트 애니메이션:
```typescript
const H = figures.heart
const PET_HEARTS = [
  `   ${H}    ${H}   `,
  `  ${H}  ${H}   ${H}  `,
  ` ${H}   ${H}  ${H}   `,
  `${H}  ${H}      ${H} `,
  '·    ·   ·  '
]
```

`SpeechBubble`은 30자 줄바꿈, 라운드 보더, 페이드 시 `dimColor`와 `inactive` 색상으로 전환된다. 좁은 터미널(`< MIN_COLS_FOR_FULL_SPRITE`)에서는 스프라이트를 숨기고 한 줄짜리 표시로 대체한다.

`companionReservedColumns()`는 PromptInput이 텍스트 줄바꿈을 올바르게 계산할 수 있도록 스프라이트가 차지하는 열 수를 반환한다.

---

## 부록 E. 성능 최적화 기법 심층 분석

### E.1 Blit 최적화 상세

`src/ink/render-node-to-output.ts`의 `layoutShifted` 플래그는 프레임 단위 최적화의 핵심이다:

```typescript
// 프레임 시작 시 리셋
let layoutShifted = false

export function resetLayoutShifted(): void { layoutShifted = false }
export function didLayoutShift(): boolean { return layoutShifted }
```

노드 렌더링 시 이전 프레임의 위치/크기와 비교하여:
- 동일하고 `dirty === false`이면 `blitRegion()`으로 이전 Screen에서 직접 복사
- 다르면 `layoutShifted = true`로 설정

안정 상태(스피너 틱, 텍스트 스트림)에서는 `layoutShifted = false`이므로, 변경된 셀만 diff하여 O(changed cells) 성능을 달성한다. 레이아웃 시프트가 발생하면 전체 프레임 재렌더링(full-damage)으로 폴백한다.

### E.2 DECSTBM 하드웨어 스크롤

ScrollBox의 scrollTop만 변경되었을 때 터미널 하드웨어 스크롤을 활용한다:

```typescript
export type ScrollHint = { top: number; bottom: number; delta: number }
// top/bottom: 0-indexed 화면 행 (inclusive)
// delta > 0: 컨텐츠가 위로 이동 (scrollTop 증가, CSI n S)
```

`log-update.ts`가 `ScrollHint`를 받으면 DECSTBM(Set Top and Bottom Margins) + CSI SU/SD 시퀀스를 발행하여 뷰포트 전체를 다시 쓰는 대신 하드웨어 레벨에서 스크롤한다.

절대 위치 노드의 이전/현재 프레임 위치를 `absoluteRectsPrev`/`absoluteRectsCur`로 추적하여, blit+shift 후 절대 위치 노드가 올바르게 복원되도록 한다.

### E.3 Dirty 플래그와 이벤트 핸들러 분리

DOM 노드의 `dirty` 플래그 전파:

```typescript
export function markDirty(node: DOMElement): void {
  // 조상 체인을 따라 올라가며 dirty 표시
  // 이미 dirty인 노드를 만나면 중단 (상위도 이미 dirty)
}
```

이벤트 핸들러는 `_eventHandlers`에 별도 저장되어 핸들러 참조 변경만으로는 dirty가 트리거되지 않는다. `EVENT_HANDLER_PROPS`는 Reconciler의 `applyProp()`에서 체크되어 `setEventHandler()`로 우회한다:

```typescript
if (EVENT_HANDLER_PROPS.has(key)) {
  setEventHandler(node, key, value)  // dirty 플래그 우회
  return
}
```

이 설계는 blit 최적화를 보존하는 핵심이다. 이벤트 핸들러가 매 렌더마다 새 클로저로 생성되어도 DOM이 dirty로 표시되지 않으므로, 변경되지 않은 노드의 blit이 유지된다.

### E.4 인턴 풀 (Interning Pools) 상세

**CharPool** (`src/ink/screen.ts`):

```typescript
export class CharPool {
  private strings: string[] = [' ', '']  // 0=공백, 1=빈 문자열(스페이서)
  private stringMap = new Map<string, number>()
  private ascii: Int32Array = initCharAscii()  // charCode -> index, -1=미등록

  intern(char: string): number {
    // ASCII 문자: Int32Array[128] 직접 룩업 -> O(1)
    if (char.length === 1) {
      const code = char.charCodeAt(0)
      if (code < 128) {
        const cached = this.ascii[code]!
        if (cached !== -1) return cached
        // 최초 등록
        const index = this.strings.length
        this.strings.push(char)
        this.ascii[code] = index
        return index
      }
    }
    // 비ASCII: Map 기반
    const existing = this.stringMap.get(char)
    if (existing !== undefined) return existing
    const index = this.strings.length
    this.strings.push(char)
    this.stringMap.set(char, index)
    return index
  }
}
```

인턴된 ID는 Screen 간 유효하므로:
- blit 시 재인턴 불필요 (ID를 그대로 복사)
- diff 시 정수 비교로 문자열 비교 회피

**StylePool**: 세션 수명. SGR 7(inverse) 코드의 endCode에 `VISIBLE_ON_SPACE` 플래그를 설정하여 반전된 공백이 투명으로 처리되지 않도록 한다.

**HyperlinkPool**: 5분마다 리셋하여 메모리 누수 방지. `setCellAt`에서 프레임마다 인턴된다.

### E.5 Diff 최적화 (optimizer.ts) 규칙

`src/ink/optimizer.ts`의 단일 패스 최적화 규칙:

```typescript
export function optimize(diff: Diff): Diff {
  // 1. 빈 stdout 패치 제거 (patch.content === '')
  // 2. 연속 cursorMove 병합 (좌표 합산: x+x, y+y)
  // 3. cursorMove(0,0) 제거 (no-op)
  // 4. 연속 cursorTo는 마지막만 유지 (이전 것은 무의미)
  // 5. 인접 스타일 패치 연결 (transition diff이므로 둘 다 유지 필요)
  // 6. 연속 동일 하이퍼링크 중복 제거
  // 7. 커서 숨기기/보이기 쌍 상쇄
  // 8. count=0인 clear 패치 제거
}
```

### E.6 가상 스크롤 성능 전략

`useVirtualScroll`의 핵심 성능 전략:

1. **SCROLL_QUANTUM 양자화**: scrollTop을 40행 단위로 양자화하여 React 커밋 빈도를 줄임
2. **OVERSCAN_ROWS = 80**: 뷰포트 상하 80행을 여분으로 렌더링하여 빠른 스크롤에도 빈 영역 방지
3. **SLIDE_STEP = 25**: 한 커밋당 최대 25개의 새 항목만 마운트하여 프레임 블로킹 방지 (~37.5ms 상한)
4. **PESSIMISTIC_HEIGHT = 1**: 미측정 항목을 최소 높이로 가정하여 충분한 뷰포트 커버리지 보장
5. **MAX_MOUNTED_ITEMS = 300**: 퇴화 케이스에서도 메모리 상한 보장
6. **scrollClampMin/Max**: 마운트된 콘텐츠 범위를 벗어나지 않도록 스크롤 범위 제한

### E.7 React Compiler와 discreteUpdates

React Compiler의 `_c` 함수는 컴포넌트 내부에 자동 메모이제이션 캐시를 생성한다:

```typescript
import { c as _c } from "react/compiler-runtime"
function SpeechBubble(t0) {
  const $ = _c(31)  // 31개 슬롯의 메모이제이션 캐시
  const { text, color, fading, tail } = t0
  if ($[0] !== color || $[1] !== fading || $[2] !== text) {
    // 의존성 변경 시에만 재계산
    // ...
    $[0] = color; $[1] = fading; $[2] = text
  }
}
```

Reconciler의 이벤트 우선순위:
- `DiscreteEventPriority` - 키보드 입력 (즉시 처리)
- `ContinuousEventPriority` - 마우스 이동 (배치 처리)
- `DefaultEventPriority` - 기타

`discreteUpdates`를 통해 키보드 입력은 프레임 경계를 기다리지 않고 즉시 커밋되어 1키스트로크 지연을 방지한다.
