---
layout: default
title: "전체 모듈 레퍼런스"
description: "Claude Code CLI 1,915개 파일의 50+ 모듈 완전한 레퍼런스 가이드"
---

# 전체 모듈 레퍼런스

> Claude Code CLI v2.1.88 -- 1,915개 파일, 309개 디렉토리의 완전한 모듈 레퍼런스

---

## 1. 모듈 통계 개요

### 1.1 전체 통계

| 항목 | 수치 |
|------|------|
| 총 파일 수 | 1,915개 |
| 총 디렉토리 수 | 309개 |
| 최상위 소스 파일 | 18개 (.ts/.tsx) |
| 최상위 하위 디렉토리 | 50+개 |

### 1.2 모듈별 파일 수 통계표

| 모듈 (디렉토리) | 파일 수 (추정) | 설명 |
|-----------------|---------------|------|
| `src/utils/` | 300+ | 유틸리티 함수 및 헬퍼 모듈 |
| `src/components/` | 150+ | React UI 컴포넌트 |
| `src/tools/` | 140+ | AI 도구 정의 및 구현 |
| `src/commands/` | 130+ | 슬래시 명령어 |
| `src/hooks/` | 100+ | React 커스텀 훅 |
| `src/ink/` | 95+ | 터미널 UI 프레임워크 |
| `src/services/` | 100+ | 비즈니스 로직 서비스 |
| `src/bridge/` | 31 | 원격 세션 브리지 |
| `src/cli/` | 19 | CLI 전송 계층 |
| `src/constants/` | 21 | 상수 정의 |
| `src/keybindings/` | 14 | 키바인딩 시스템 |
| `src/skills/` | 20 | 스킬 시스템 |
| `src/typings/` | 13 | 타입 선언 파일 |
| `src/tasks/` | 12 | 백그라운드 태스크 |
| `src/types/` | 11 | 타입 정의 |
| `src/migrations/` | 11 | 데이터 마이그레이션 |
| `src/state/` | 6 | 앱 상태 관리 |
| `src/context/` | 9 | React 컨텍스트 프로바이더 |
| `src/entrypoints/` | 8 | 진입점 모듈 |
| `src/memdir/` | 8 | 메모리 디렉토리 시스템 |
| `src/buddy/` | 6 | 버디(동반자) 기능 |
| `src/vim/` | 5 | Vim 에뮬레이션 |
| `src/query/` | 4 | 쿼리 설정 |
| `src/native-ts/` | 4 | 네이티브 TypeScript 구현 |
| `src/remote/` | 4 | 원격 세션 관리 |
| `src/server/` | 3 | 직접 연결 서버 |
| `src/screens/` | 3 | 화면 컴포넌트 |
| `src/plugins/` | 2 | 플러그인 번들 |
| `src/upstreamproxy/` | 2 | 업스트림 프록시 |
| `src/bootstrap/` | 1 | 부트스트랩 상태 |
| `src/schemas/` | 1 | 스키마 정의 |
| `src/coordinator/` | 1 | 코디네이터 모드 |
| `src/assistant/` | 1 | 어시스턴트 세션 히스토리 |
| `src/outputStyles/` | 1 | 출력 스타일 로더 |
| `src/moreright/` | 1 | 더 보기 우측 패널 |
| `src/voice/` | 1 | 음성 모드 |

---

## 2. 최상위 모듈

`src/` 루트에 위치한 18개 핵심 파일들은 애플리케이션의 진입점과 핵심 추상화를 정의한다.

### 2.1 main.tsx -- 애플리케이션 진입점

| 항목 | 내용 |
|------|------|
| 파일 | `src/main.tsx` |
| 역할 | CLI 전체의 메인 진입점. Commander.js 기반 CLI 파서, 옵션 정의, REPL 실행, 비대화형 모드 처리 |
| 핵심 의존성 | `@commander-js/extra-typings`, `react`, `chalk` |
| 특징 | 성능 최적화를 위해 `startMdmRawRead()`, `startKeychainPrefetch()`를 최상단 사이드이펙트로 실행 |

main.tsx는 시작 시 다음을 순서대로 수행한다:
1. 프로파일링 체크포인트 마킹 (`profileCheckpoint`)
2. MDM 서브프로세스 병렬 시작 (macOS plutil/Windows reg query)
3. 키체인 프리패치 병렬 시작 (OAuth + 레거시 API 키)
4. Commander 명령행 파싱 및 옵션 처리
5. GrowthBook 초기화, 부트스트랩 데이터 패치
6. REPL 또는 비대화형 모드 실행

### 2.2 QueryEngine.ts -- AI 대화 엔진

| 항목 | 내용 |
|------|------|
| 파일 | `src/QueryEngine.ts` |
| 역할 | AI 모델과의 대화 루프 핵심 엔진. 메시지 조합, API 호출, 도구 실행 조율 |
| 핵심 의존성 | `Tool.ts`, `commands.ts`, `query.ts`, `services/api/claude.ts` |
| 특징 | 슬래시 명령어 스킬을 도구로 변환, 파일 히스토리 스냅샷, 자동 컴팩트, 세션 메모리 관리 |

QueryEngine은 다음 주요 기능을 포함한다:
- SDK 메시지 어댑터를 통한 권한 처리
- 비용 추적 (`cost-tracker.ts`)
- 프롬프트 캐시 브레이크 감지
- 어보트 컨트롤러 기반 취소 메커니즘
- 파일 상태 캐시를 통한 변경 추적

### 2.3 Tool.ts -- 도구 타입 시스템

| 항목 | 내용 |
|------|------|
| 파일 | `src/Tool.ts` |
| 역할 | 모든 도구의 기본 타입 정의. `ToolInputJSONSchema`, `ToolUseContext`, `Tools` 등의 핵심 타입 |
| 주요 타입 | `ToolInputJSONSchema`, `ToolUseContext`, `PermissionMode`, `PermissionResult` |
| 특징 | MCP 서버 연결, 에이전트 정의, 메시지 타입, 파일 상태 캐시 등 다양한 타입을 통합 |

### 2.4 Task.ts -- 태스크 타입 시스템

| 항목 | 내용 |
|------|------|
| 파일 | `src/Task.ts` |
| 역할 | 백그라운드 태스크의 타입 정의. `TaskType`, `TaskStatus`, `TaskHandle`, `TaskContext` 등 |
| 태스크 타입 | `local_bash`, `local_agent`, `remote_agent`, `in_process_teammate`, `local_workflow`, `monitor_mcp`, `dream` |
| 상태 | `pending`, `running`, `completed`, `failed`, `killed` |

### 2.5 commands.ts -- 명령어 레지스트리

| 항목 | 내용 |
|------|------|
| 파일 | `src/commands.ts` |
| 역할 | 모든 슬래시 명령어를 임포트하고 등록하는 중앙 레지스트리 |
| 특징 | 기능 플래그(`feature()`)를 통한 조건부 명령어 로딩, 스킬/플러그인/워크플로우 동적 로딩 |

### 2.6 tools.ts -- 도구 레지스트리

| 항목 | 내용 |
|------|------|
| 파일 | `src/tools.ts` |
| 역할 | 모든 AI 도구를 임포트하고 등록하는 중앙 레지스트리 |
| 특징 | 기능 플래그 기반 조건부 로딩, 도구 프리셋, 순환 의존성 회피를 위한 지연 로딩 |

### 2.7 기타 최상위 파일

| 파일 | 역할 |
|------|------|
| `context.ts` | 시스템/사용자 컨텍스트 (OS, 쉘, Git 정보 등) |
| `cost-tracker.ts` | API 사용량 및 비용 추적 |
| `costHook.ts` | 비용 관련 React 훅 |
| `dialogLaunchers.tsx` | 대화상자 실행 유틸리티 |
| `history.ts` | 세션 히스토리 관리 |
| `ink.ts` | Ink 프레임워크 래퍼 |
| `interactiveHelpers.tsx` | 대화형 도우미 컴포넌트 |
| `projectOnboardingState.ts` | 프로젝트 온보딩 상태 |
| `query.ts` | API 쿼리 함수 |
| `replLauncher.tsx` | REPL 실행기 |
| `setup.ts` | 초기 설정 |
| `tasks.ts` | 태스크 유틸리티 |

---

## 3. 인프라 모듈

### 3.1 entrypoints/ -- 진입점 (8개 파일)

| 파일 | 역할 |
|------|------|
| `cli.tsx` | CLI 메인 진입점 -- Bun 번들러에서 최초 실행되는 파일 |
| `init.ts` | 텔레메트리 초기화, 신뢰 체크 등 애플리케이션 초기화 |
| `mcp.ts` | MCP 서버 진입점 |
| `agentSdkTypes.ts` | Agent SDK 타입 정의 (PermissionMode, SDKMessage 등) |
| `sandboxTypes.ts` | 샌드박스 타입 정의 |
| `sdk/controlSchemas.ts` | SDK 제어 스키마 |
| `sdk/coreSchemas.ts` | SDK 핵심 스키마 |
| `sdk/coreTypes.ts` | SDK 핵심 타입 |

### 3.2 bootstrap/ -- 부트스트랩 (1개 파일)

| 파일 | 역할 |
|------|------|
| `state.ts` | 세션 ID, 세션 지속성 비활성화 여부 등 부트스트랩 상태 관리 |

### 3.3 state/ -- 앱 상태 관리 (6개 파일)

| 파일 | 역할 |
|------|------|
| `AppState.tsx` | 앱 전체 상태 타입 정의 |
| `AppStateStore.ts` | 상태 저장소 구현 |
| `onChangeAppState.ts` | 상태 변경 리스너 |
| `selectors.ts` | 상태 선택자 함수 |
| `store.ts` | 저장소 인스턴스 |
| `teammateViewHelpers.ts` | 팀메이트 뷰 헬퍼 |

### 3.4 constants/ -- 상수 정의 (21개 파일)

| 파일 | 역할 |
|------|------|
| `apiLimits.ts` | API 제한 상수 |
| `betas.ts` | 베타 기능 플래그 |
| `common.ts` | 공통 상수 |
| `cyberRiskInstruction.ts` | 사이버 위험 지시 |
| `errorIds.ts` | 에러 ID 상수 |
| `figures.ts` | 터미널 도형 문자 |
| `files.ts` | 파일 관련 상수 |
| `github-app.ts` | GitHub App 상수 |
| `keys.ts` | 키 상수 |
| `messages.ts` | 메시지 상수 |
| `oauth.ts` | OAuth 설정 상수 |
| `outputStyles.ts` | 출력 스타일 상수 |
| `product.ts` | 제품 이름, URL 등 |
| `prompts.ts` | 시스템 프롬프트 |
| `spinnerVerbs.ts` | 스피너 동사 목록 |
| `system.ts` | 시스템 관련 상수 |
| `systemPromptSections.ts` | 시스템 프롬프트 섹션 |
| `toolLimits.ts` | 도구 제한 상수 |
| `tools.ts` | 도구 관련 상수 (에이전트 허용/금지 도구 목록) |
| `turnCompletionVerbs.ts` | 턴 완료 동사 |
| `xml.ts` | XML 태그 상수 (LOCAL_COMMAND_STDOUT_TAG 등) |

### 3.5 types/ -- 타입 정의 (11개 파일)

| 파일 | 역할 |
|------|------|
| `command.ts` | 명령어 타입 (Command, CommandBase, PromptCommand 등) |
| `hooks.ts` | 훅 관련 타입 |
| `ids.ts` | ID 타입 (AgentId 등) |
| `logs.ts` | 로그 타입 |
| `permissions.ts` | 권한 타입 (PermissionMode, PermissionResult 등) |
| `plugin.ts` | 플러그인 타입 |
| `textInputTypes.ts` | 텍스트 입력 타입 |
| `generated/events_mono/...` | 자동 생성된 이벤트 타입 (Protobuf 기반) |

### 3.6 schemas/ -- 스키마 (1개 파일)

| 파일 | 역할 |
|------|------|
| `hooks.ts` | 훅 설정 스키마 (Zod 기반 검증) |

### 3.7 migrations/ -- 마이그레이션 (11개 파일)

| 파일 | 역할 |
|------|------|
| `migrateAutoUpdatesToSettings.ts` | 자동 업데이트 설정 마이그레이션 |
| `migrateBypassPermissionsAcceptedToSettings.ts` | 권한 우회 설정 마이그레이션 |
| `migrateEnableAllProjectMcpServersToSettings.ts` | MCP 서버 설정 마이그레이션 |
| `migrateFennecToOpus.ts` | Fennec에서 Opus 모델로 마이그레이션 |
| `migrateLegacyOpusToCurrent.ts` | 레거시 Opus에서 현재 버전으로 마이그레이션 |
| `migrateOpusToOpus1m.ts` | Opus에서 Opus 1M으로 마이그레이션 |
| `migrateReplBridgeEnabledToRemoteControlAtStartup.ts` | REPL 브리지 설정 마이그레이션 |
| `migrateSonnet1mToSonnet45.ts` | Sonnet 1M에서 Sonnet 4.5로 마이그레이션 |
| `migrateSonnet45ToSonnet46.ts` | Sonnet 4.5에서 Sonnet 4.6으로 마이그레이션 |
| `resetAutoModeOptInForDefaultOffer.ts` | 자동 모드 옵트인 초기화 |
| `resetProToOpusDefault.ts` | Pro 사용자 Opus 기본값 초기화 |

### 3.8 typings/ -- 타입 선언 (13개 파일)

| 파일 | 역할 |
|------|------|
| `@ant/claude-for-chrome-mcp/index.d.ts` | Chrome MCP 타입 |
| `@ant/computer-use-input/index.d.ts` | Computer Use 입력 타입 |
| `@ant/computer-use-mcp/index.d.ts` | Computer Use MCP 타입 |
| `@ant/computer-use-mcp/sentinelApps.d.ts` | Computer Use Sentinel 앱 타입 |
| `@ant/computer-use-mcp/types.d.ts` | Computer Use 공통 타입 |
| `@ant/computer-use-swift/index.d.ts` | Computer Use Swift 바인딩 타입 |
| `@anthropic-ai/claude-agent-sdk/index.d.ts` | Claude Agent SDK 타입 |
| `bun-bundle.d.ts` | Bun 번들러 타입 (`feature()` 함수 등) |
| `bun-ffi.d.ts` | Bun FFI 타입 |
| `globals.d.ts` | 전역 타입 선언 |
| `missing-modules.d.ts` | 미싱 모듈 선언 |
| `native-addons.d.ts` | 네이티브 애드온 타입 |
| `react-compiler.d.ts` | React 컴파일러 타입 |

---

## 4. 도구 모듈 (src/tools/)

`src/tools/` 디렉토리는 AI 어시스턴트가 사용할 수 있는 모든 도구를 정의한다. 각 도구는 독립된 디렉토리에 구현체, UI, 프롬프트, 상수를 포함한다. 총 **37개 도구 디렉토리**로 구성된다.

### 4.1 핵심 도구 (항상 활성)

| # | 도구명 | 파일 수 | 역할 | 읽기전용 | 파괴적 |
|---|--------|---------|------|----------|--------|
| 1 | **AgentTool** | 20 | 하위 에이전트 생성 및 실행. 탐색, 계획, 검증 등 내장 에이전트 포함 | - | - |
| 2 | **BashTool** | 18 | 셸 명령 실행. 보안 검증, 파괴적 명령 경고, sed 검증, 샌드박스 지원 | - | 가능 |
| 3 | **FileReadTool** | 5 | 파일 읽기. 이미지 처리, 줄 수 제한 지원 | 예 | - |
| 4 | **FileEditTool** | 6 | 파일 부분 편집. 문자열 치환 기반 | - | 예 |
| 5 | **FileWriteTool** | 3 | 파일 전체 쓰기 | - | 예 |
| 6 | **GlobTool** | 3 | 파일 패턴 매칭 검색 | 예 | - |
| 7 | **GrepTool** | 3 | 파일 내용 정규식 검색 (ripgrep 기반) | 예 | - |
| 8 | **NotebookEditTool** | 4 | Jupyter 노트북 셀 편집 | - | 예 |
| 9 | **WebFetchTool** | 5 | 웹 페이지 가져오기. 사전 승인 URL 지원 | 예 | - |
| 10 | **WebSearchTool** | 3 | 웹 검색 실행 | 예 | - |
| 11 | **AskUserQuestionTool** | 2 | 사용자에게 질문을 던지고 응답 수집 | 예 | - |
| 12 | **SkillTool** | 4 | 스킬(슬래시 명령) 실행 도구 | - | - |
| 13 | **LSPTool** | 6 | Language Server Protocol 기반 코드 분석 (심볼 검색, 정의 이동 등) | 예 | - |
| 14 | **TodoWriteTool** | 3 | 할 일 목록 관리 (todo.md 파일) | - | 예 |

### 4.2 MCP 관련 도구

| # | 도구명 | 파일 수 | 역할 | 읽기전용 |
|---|--------|---------|------|----------|
| 15 | **MCPTool** | 4 | MCP 서버 도구 호출. 축소 분류 지원 | - |
| 16 | **McpAuthTool** | 1 | MCP 인증 처리 | - |
| 17 | **ListMcpResourcesTool** | 3 | MCP 서버 리소스 목록 조회 | 예 |
| 18 | **ReadMcpResourceTool** | 3 | MCP 서버 리소스 읽기 | 예 |

### 4.3 태스크 관리 도구

| # | 도구명 | 파일 수 | 역할 |
|---|--------|---------|------|
| 19 | **TaskCreateTool** | 3 | 백그라운드 태스크 생성 |
| 20 | **TaskGetTool** | 3 | 태스크 상태 조회 |
| 21 | **TaskUpdateTool** | 3 | 태스크 업데이트 |
| 22 | **TaskListTool** | 3 | 태스크 목록 조회 |
| 23 | **TaskStopTool** | 3 | 태스크 중지 |
| 24 | **TaskOutputTool** | 2 | 태스크 출력 읽기 |

### 4.4 플랜 모드 도구

| # | 도구명 | 파일 수 | 역할 |
|---|--------|---------|------|
| 25 | **EnterPlanModeTool** | 4 | 계획 모드 진입 |
| 26 | **ExitPlanModeTool** | 4 | 계획 모드 종료 (ExitPlanModeV2Tool) |

### 4.5 워크트리 도구

| # | 도구명 | 파일 수 | 역할 |
|---|--------|---------|------|
| 27 | **EnterWorktreeTool** | 4 | Git 워크트리 진입 |
| 28 | **ExitWorktreeTool** | 4 | Git 워크트리 종료 |

### 4.6 팀 협업 도구 (Swarm 모드)

| # | 도구명 | 파일 수 | 역할 |
|---|--------|---------|------|
| 29 | **TeamCreateTool** | 4 | 팀메이트 에이전트 생성 |
| 30 | **TeamDeleteTool** | 4 | 팀메이트 에이전트 삭제 |
| 31 | **SendMessageTool** | 4 | 팀메이트 간 메시지 전송 |

### 4.7 설정 및 검색 도구

| # | 도구명 | 파일 수 | 역할 |
|---|--------|---------|------|
| 32 | **ConfigTool** | 5 | 설정 읽기/쓰기 (supportedSettings 기반) |
| 33 | **ToolSearchTool** | 3 | 지연된 도구 스키마 검색 |

### 4.8 특수 및 조건부 도구

| # | 도구명 | 활성화 조건 | 역할 |
|---|--------|------------|------|
| 34 | **BriefTool** | KAIROS 피처 플래그 | 첨부파일 업로드 및 간단한 요약 |
| 35 | **SleepTool** | PROACTIVE/KAIROS 플래그 | 지정 시간 대기 |
| 36 | **ScheduleCronTool** (3종) | AGENT_TRIGGERS 플래그 | 크론 작업 생성/삭제/목록 (CronCreate, CronDelete, CronList) |
| 37 | **RemoteTriggerTool** | AGENT_TRIGGERS_REMOTE 플래그 | 원격 트리거 실행 |
| 38 | **REPLTool** | ant 사용자 전용 | REPL 환경에서의 프리미티브 도구 |
| 39 | **PowerShellTool** | Windows PowerShell 감지 | PowerShell 명령 실행 |
| 40 | **SyntheticOutputTool** | 항상 (조건부 생성) | 구조화된 출력 강제 |
| 41 | **TestingPermissionTool** | 테스트용 | 권한 테스트 도구 |
| 42 | **TungstenTool** | 항상 | Tungsten 기반 분석 도구 |

### 4.9 AgentTool 내장 에이전트

`src/tools/AgentTool/built-in/` 디렉토리에 5개의 내장 에이전트가 정의되어 있다:

| 에이전트 | 파일 | 역할 |
|---------|------|------|
| **claudeCodeGuideAgent** | `claudeCodeGuideAgent.ts` | Claude Code 사용법 가이드 |
| **exploreAgent** | `exploreAgent.ts` | 코드베이스 탐색 전문 |
| **generalPurposeAgent** | `generalPurposeAgent.ts` | 범용 에이전트 |
| **planAgent** | `planAgent.ts` | 작업 계획 수립 |
| **verificationAgent** | `verificationAgent.ts` | 결과 검증 |

---

## 5. 명령어 모듈 (src/commands/)

슬래시 명령어(`/command`)는 사용자가 대화 중 직접 호출할 수 있는 기능이다. 총 **80개 이상**의 명령어가 등록되어 있다.

### 5.1 일반 명령어 (항상 사용 가능)

| # | 명령어 | 디렉토리/파일 | 타입 | 역할 |
|---|--------|-------------|------|------|
| 1 | `/add-dir` | `add-dir/` | local_jsx | 추가 작업 디렉토리 등록 |
| 2 | `/advisor` | `advisor.ts` | prompt | AI 어드바이저 모드 토글 |
| 3 | `/agents` | `agents/` | local_jsx | 에이전트 디렉토리 관리 |
| 4 | `/branch` | `branch/` | local | Git 브랜치 생성/전환 |
| 5 | `/btw` | `btw/` | local_jsx | 부수적 메모/피드백 전달 |
| 6 | `/chrome` | `chrome/` | local_jsx | Chrome 통합 설정 |
| 7 | `/clear` | `clear/` | local | 대화/캐시 초기화 (하위: caches, conversation) |
| 8 | `/color` | `color/` | local | 색상 테마 변경 |
| 9 | `/compact` | `compact/` | local | 대화 내역 압축 |
| 10 | `/config` | `config/` | local_jsx | 설정 보기/변경 |
| 11 | `/context` | `context/` | local_jsx | 컨텍스트 파일 관리 (비대화형 모드 포함) |
| 12 | `/copy` | `copy/` | local_jsx | 마지막 응답 클립보드 복사 |
| 13 | `/cost` | `cost/` | local | 현재 세션 비용 표시 |
| 14 | `/desktop` | `desktop/` | local_jsx | 데스크톱 앱 연동 |
| 15 | `/diff` | `diff/` | local_jsx | 파일 변경 차이 보기 |
| 16 | `/doctor` | `doctor/` | local_jsx | 환경 진단 |
| 17 | `/effort` | `effort/` | local_jsx | 노력 수준 설정 |
| 18 | `/exit` | `exit/` | local_jsx | 세션 종료 |
| 19 | `/export` | `export/` | local_jsx | 대화 내보내기 |
| 20 | `/extra-usage` | `extra-usage/` | local_jsx | 추가 사용량 구매 (비대화형 포함) |
| 21 | `/fast` | `fast/` | local_jsx | 빠른 모드 토글 (Haiku 모델) |
| 22 | `/feedback` | `feedback/` | local_jsx | 피드백 제출 |
| 23 | `/files` | `files/` | local | 관련 파일 목록 |
| 24 | `/heapdump` | `heapdump/` | local | 힙 덤프 생성 (디버그) |
| 25 | `/help` | `help/` | local_jsx | 도움말 표시 |
| 26 | `/hooks` | `hooks/` | local_jsx | 훅 설정 관리 |
| 27 | `/ide` | `ide/` | local_jsx | IDE 통합 설정 |
| 28 | `/install-github-app` | `install-github-app/` (14파일) | local_jsx | GitHub App 설치 워크플로우 |
| 29 | `/install-slack-app` | `install-slack-app/` | local | Slack App 설치 |
| 30 | `/keybindings` | `keybindings/` | local | 키바인딩 설정 |
| 31 | `/login` | `login/` | local_jsx | 로그인 (1P 전용) |
| 32 | `/logout` | `logout/` | local_jsx | 로그아웃 (1P 전용) |
| 33 | `/mcp` | `mcp/` | local_jsx | MCP 서버 관리 (addCommand, xaaIdpCommand 포함) |
| 34 | `/memory` | `memory/` | local_jsx | CLAUDE.md 메모리 편집 |
| 35 | `/mobile` | `mobile/` | local_jsx | 모바일 연동 |
| 36 | `/model` | `model/` | local_jsx | 모델 변경 |
| 37 | `/onboarding` | `onboarding/` | local | 온보딩 실행 |
| 38 | `/output-style` | `output-style/` | local | 출력 스타일 변경 |
| 39 | `/permissions` | `permissions/` | local | 권한 관리 |
| 40 | `/plan` | `plan/` | local | 계획 모드 토글 |
| 41 | `/plugin` | `plugin/` | local_jsx | 플러그인 관리 |
| 42 | `/pr-comments` | `pr_comments/` | prompt | PR 코멘트 처리 |
| 43 | `/privacy-settings` | `privacy-settings/` | local | 프라이버시 설정 |
| 44 | `/rate-limit-options` | `rate-limit-options/` | local | 속도 제한 옵션 |
| 45 | `/release-notes` | `release-notes/` | prompt | 릴리스 노트 생성 |
| 46 | `/reload-plugins` | `reload-plugins/` | local | 플러그인 다시 로드 |
| 47 | `/remote-env` | `remote-env/` | local | 원격 환경 변수 설정 |
| 48 | `/rename` | `rename/` | local_jsx | 세션 이름 변경 |
| 49 | `/resume` | `resume/` | local | 이전 세션 재개 |
| 50 | `/review` | `review.js` | prompt | 코드 리뷰 |
| 51 | `/rewind` | `rewind/` | local | 파일 변경 되돌리기 |
| 52 | `/sandbox-toggle` | `sandbox-toggle/` | local | 샌드박스 모드 토글 |
| 53 | `/security-review` | `security-review.js` | prompt | 보안 리뷰 |
| 54 | `/session` | `session/` | local | 세션 관리 |
| 55 | `/skills` | `skills/` | local | 스킬 관리 |
| 56 | `/stats` | `stats/` | local | 세션 통계 |
| 57 | `/status` | `status/` | local | 상태 표시 |
| 58 | `/statusline` | `statusline.js` | local | 상태줄 설정 |
| 59 | `/stickers` | `stickers/` | local | 스티커(이모지) |
| 60 | `/tag` | `tag/` | local | 세션 태그 |
| 61 | `/tasks` | `tasks/` | local | 태스크 관리 |
| 62 | `/terminal-setup` | `terminalSetup/` | local | 터미널 설정 가이드 |
| 63 | `/theme` | `theme/` | local | 테마 변경 |
| 64 | `/thinkback` | `thinkback/` | local | 사고 과정 돌아보기 |
| 65 | `/thinkback-play` | `thinkback-play/` | local | 사고 과정 재생 |
| 66 | `/upgrade` | `upgrade/` | local | 버전 업그레이드 |
| 67 | `/usage` | `usage/` | local | 사용량 보기 |
| 68 | `/vim` | `vim/` | local | Vim 모드 토글 |
| 69 | `/passes` | `passes/` | local | 게스트 패스 관리 |
| 70 | `/insights` | `insights.ts` (지연 로딩) | prompt | 세션 분석 보고서 |

### 5.2 조건부 명령어 (기능 플래그 의존)

| 명령어 | 조건 | 역할 |
|--------|------|------|
| `/voice` | `VOICE_MODE` | 음성 모드 |
| `/force-snip` | `HISTORY_SNIP` | 히스토리 강제 잘라내기 |
| `/workflows` | `WORKFLOW_SCRIPTS` | 워크플로우 관리 |
| `/remote-setup` | `CCR_REMOTE_SETUP` | 원격 설정 |
| `/subscribe-pr` | `KAIROS_GITHUB_WEBHOOKS` | PR 구독 |
| `/ultraplan` | `ULTRAPLAN` | 울트라 계획 모드 |
| `/torch` | `TORCH` | 토치 기능 |
| `/peers` | `UDS_INBOX` | 피어 목록 |
| `/fork` | `FORK_SUBAGENT` | 서브에이전트 포크 |
| `/buddy` | `BUDDY` | 버디 컴패니언 |
| `/proactive` | `PROACTIVE`/`KAIROS` | 프로액티브 모드 |
| `/brief` | `KAIROS`/`KAIROS_BRIEF` | 간결 모드 |
| `/assistant` | `KAIROS` | 어시스턴트 모드 |
| `/bridge` | `BRIDGE_MODE` | 브리지 모드 |
| `/remote-control-server` | `DAEMON` + `BRIDGE_MODE` | 원격 제어 서버 |

### 5.3 내부 전용 명령어 (ant 사용자)

| 명령어 | 역할 |
|--------|------|
| `/backfill-sessions` | 세션 백필 |
| `/break-cache` | 캐시 깨기 |
| `/bughunter` | 버그 사냥 |
| `/commit` | Git 커밋 |
| `/commit-push-pr` | 커밋+푸시+PR |
| `/ctx-viz` | 컨텍스트 시각화 |
| `/good-claude` | 좋은 Claude 피드백 |
| `/issue` | 이슈 생성 |
| `/init-verifiers` | 검증기 초기화 |
| `/mock-limits` | 제한 모의 |
| `/bridge-kick` | 브리지 킥 |
| `/version` | 버전 표시 |
| `/reset-limits` | 제한 초기화 |
| `/onboarding` | 온보딩 |
| `/share` | 공유 |
| `/summary` | 요약 |
| `/teleport` | 텔레포트 (세션 전송) |
| `/ant-trace` | Anthropic 추적 |
| `/perf-issue` | 성능 이슈 보고 |
| `/env` | 환경 변수 |
| `/oauth-refresh` | OAuth 갱신 |
| `/debug-tool-call` | 도구 호출 디버그 |
| `/agents-platform` | 에이전트 플랫폼 |
| `/autofix-pr` | PR 자동 수정 |
| `/ultrareview` | 울트라 리뷰 |

---

## 6. 서비스 모듈 (src/services/)

서비스 계층은 비즈니스 로직과 외부 연동을 담당하는 모듈이다. 총 **18개 서비스 하위 디렉토리**와 일부 독립 파일로 구성된다.

### 6.1 서비스 디렉토리 상세

| # | 서비스 | 파일 수 | 역할 |
|---|--------|---------|------|
| 1 | **api/** | 18 | API 클라이언트 핵심. 부트스트랩, Claude API 호출, 오류 처리, 사용량 추적, 프롬프트 캐시 감지, 속도 제한, referral, 파일 API |
| 2 | **mcp/** | 22 | Model Context Protocol 연결 관리. 인증, 채널 권한, 설정, 공식 레지스트리, XAA IDP, VS Code SDK |
| 3 | **analytics/** | 8 | 분석/텔레메트리. GrowthBook A/B 테스팅, Datadog, 퍼스트파티 이벤트 로깅, 킬스위치 |
| 4 | **compact/** | 10 | 대화 압축. 자동 컴팩트, 마이크로 컴팩트, 시간 기반 설정, 세션 메모리 압축, 경고 상태 |
| 5 | **lsp/** | 7 | Language Server Protocol 관리. LSP 클라이언트, 서버 인스턴스, 진단 레지스트리, 패시브 피드백 |
| 6 | **oauth/** | 5 | OAuth 인증. 인증 코드 리스너, 암호화, 프로필 가져오기 |
| 7 | **plugins/** | 3 | 플러그인 설치/운영 관리 |
| 8 | **autoDream/** | 4 | 자동 드림(통합) 서비스. 통합 잠금, 통합 프롬프트 |
| 9 | **AgentSummary/** | 1 | 에이전트 요약 서비스 |
| 10 | **MagicDocs/** | 2 | 매직 문서 서비스 (프롬프트 포함) |
| 11 | **PromptSuggestion/** | 2 | 프롬프트 제안 및 추측 |
| 12 | **SessionMemory/** | 3 | 세션 메모리 관리 (프롬프트, 유틸리티) |
| 13 | **extractMemories/** | 2 | 메모리 추출 서비스 |
| 14 | **policyLimits/** | 2 | 정책 제한 관리 |
| 15 | **remoteManagedSettings/** | 5 | 원격 관리 설정 (동기 캐시, 보안 체크) |

### 6.2 독립 서비스 파일

| 파일 | 역할 |
|------|------|
| `awaySummary.ts` | 부재 중 요약 |
| `claudeAiLimits.ts` | Claude AI 제한 관리 |
| `claudeAiLimitsHook.ts` | Claude AI 제한 훅 |
| `diagnosticTracking.ts` | 진단 추적 |
| `internalLogging.ts` | 내부 로깅 |
| `mcpServerApproval.tsx` | MCP 서버 승인 대화상자 |
| `mockRateLimits.ts` | 모의 속도 제한 |
| `notifier.ts` | 알림 서비스 |

---

## 7. Bridge 모듈 (src/bridge/)

Bridge 모듈은 원격 세션 관리와 리모트 제어를 담당한다. 총 **31개 파일**로 구성된다.

| # | 파일 | 역할 |
|---|------|------|
| 1 | `bridgeMain.ts` | 브리지 메인 로직 |
| 2 | `bridgeApi.ts` | 브리지 API 클라이언트 |
| 3 | `bridgeConfig.ts` | 브리지 설정 |
| 4 | `bridgeDebug.ts` | 브리지 디버그 유틸리티 |
| 5 | `bridgeEnabled.ts` | 브리지 활성화 여부 확인 |
| 6 | `bridgeMessaging.ts` | 브리지 메시지 처리 |
| 7 | `bridgePermissionCallbacks.ts` | 브리지 권한 콜백 |
| 8 | `bridgePointer.ts` | 브리지 포인터 관리 |
| 9 | `bridgeStatusUtil.ts` | 브리지 상태 유틸리티 |
| 10 | `bridgeUI.ts` | 브리지 UI |
| 11 | `capacityWake.ts` | 용량 기반 웨이크 |
| 12 | `codeSessionApi.ts` | 코드 세션 API |
| 13 | `createSession.ts` | 세션 생성 |
| 14 | `debugUtils.ts` | 디버그 유틸리티 |
| 15 | `envLessBridgeConfig.ts` | 환경변수 없는 브리지 설정 |
| 16 | `flushGate.ts` | 플러시 게이트 |
| 17 | `inboundAttachments.ts` | 인바운드 첨부파일 처리 |
| 18 | `inboundMessages.ts` | 인바운드 메시지 처리 |
| 19 | `initReplBridge.ts` | REPL 브리지 초기화 |
| 20 | `jwtUtils.ts` | JWT 유틸리티 |
| 21 | `pollConfig.ts` | 폴링 설정 |
| 22 | `pollConfigDefaults.ts` | 폴링 기본값 |
| 23 | `remoteBridgeCore.ts` | 원격 브리지 코어 |
| 24 | `replBridge.ts` | REPL 브리지 |
| 25 | `replBridgeHandle.ts` | REPL 브리지 핸들 |
| 26 | `replBridgeTransport.ts` | REPL 브리지 전송 계층 |
| 27 | `sessionIdCompat.ts` | 세션 ID 호환성 |
| 28 | `sessionRunner.ts` | 세션 실행기 |
| 29 | `trustedDevice.ts` | 신뢰 디바이스 관리 |
| 30 | `types.ts` | 브리지 타입 정의 |
| 31 | `workSecret.ts` | 작업 비밀 관리 |

---

## 8. CLI 전송 모듈 (src/cli/)

CLI 모듈은 비대화형 모드의 입출력과 원격 전송 계층을 관리한다. 총 **19개 파일**로 구성된다.

### 8.1 핸들러

| 파일 | 역할 |
|------|------|
| `handlers/agents.ts` | 에이전트 모드 핸들러 |
| `handlers/auth.ts` | 인증 핸들러 |
| `handlers/autoMode.ts` | 자동 모드 핸들러 |
| `handlers/mcp.tsx` | MCP 핸들러 |
| `handlers/plugins.ts` | 플러그인 핸들러 |
| `handlers/util.tsx` | 유틸리티 핸들러 |

### 8.2 전송 계층

| 파일 | 역할 |
|------|------|
| `transports/HybridTransport.ts` | 하이브리드 전송 (SSE + WebSocket 자동 선택) |
| `transports/SSETransport.ts` | Server-Sent Events 전송 |
| `transports/WebSocketTransport.ts` | WebSocket 전송 |
| `transports/SerialBatchEventUploader.ts` | 직렬 배치 이벤트 업로더 |
| `transports/WorkerStateUploader.ts` | 워커 상태 업로더 |
| `transports/ccrClient.ts` | CCR 클라이언트 |
| `transports/transportUtils.ts` | 전송 유틸리티 |

### 8.3 기타

| 파일 | 역할 |
|------|------|
| `exit.ts` | 종료 처리 |
| `ndjsonSafeStringify.ts` | NDJSON 안전 직렬화 |
| `print.ts` | 출력 포맷팅 |
| `remoteIO.ts` | 원격 입출력 |
| `structuredIO.ts` | 구조화된 입출력 |
| `update.ts` | 업데이트 확인 |

---

## 9. UI 모듈 (src/components/)

총 **150개 이상**의 React 컴포넌트로 구성된 UI 계층이다. 주요 컴포넌트 그룹을 분류한다.

### 9.1 핵심 앱 컴포넌트

| 컴포넌트 | 역할 |
|---------|------|
| `App.tsx` | 최상위 앱 컴포넌트 |
| `FullscreenLayout.tsx` | 전체 화면 레이아웃 |
| `BaseTextInput.tsx` | 기본 텍스트 입력 |
| `DevBar.tsx` | 개발자 바 |

### 9.2 대화상자 컴포넌트

| 컴포넌트 | 역할 |
|---------|------|
| `AutoModeOptInDialog.tsx` | 자동 모드 옵트인 |
| `BridgeDialog.tsx` | 브리지 대화상자 |
| `BypassPermissionsModeDialog.tsx` | 권한 우회 대화상자 |
| `ChannelDowngradeDialog.tsx` | 채널 다운그레이드 |
| `CostThresholdDialog.tsx` | 비용 임계값 |
| `ExportDialog.tsx` | 내보내기 |
| `GlobalSearchDialog.tsx` | 전역 검색 |
| `HistorySearchDialog.tsx` | 히스토리 검색 |
| `IdeAutoConnectDialog.tsx` | IDE 자동 연결 |
| `IdeOnboardingDialog.tsx` | IDE 온보딩 |
| `IdleReturnDialog.tsx` | 유휴 복귀 |
| `InvalidConfigDialog.tsx` | 잘못된 설정 |
| `InvalidSettingsDialog.tsx` | 잘못된 설정값 |
| `MCPServerApprovalDialog.tsx` | MCP 서버 승인 |
| `MCPServerDesktopImportDialog.tsx` | MCP 서버 데스크톱 임포트 |
| `MCPServerMultiselectDialog.tsx` | MCP 서버 다중 선택 |
| `ClaudeMdExternalIncludesDialog.tsx` | CLAUDE.md 외부 포함 |

### 9.3 로고 및 브랜딩 (`LogoV2/`)

| 컴포넌트 | 역할 |
|---------|------|
| `LogoV2.tsx` | 메인 로고 |
| `AnimatedAsterisk.tsx` | 애니메이션 별표 |
| `AnimatedClawd.tsx` | 애니메이션 Clawd |
| `Clawd.tsx` | Clawd 캐릭터 |
| `CondensedLogo.tsx` | 축약 로고 |
| `WelcomeV2.tsx` | 환영 화면 |
| `Feed.tsx` / `FeedColumn.tsx` | 피드 레이아웃 |
| `feedConfigs.tsx` | 피드 설정 |

### 9.4 도구 관련 UI

| 컴포넌트 | 역할 |
|---------|------|
| `FileEditToolDiff.tsx` | 파일 편집 차이 표시 |
| `FileEditToolUpdatedMessage.tsx` | 파일 편집 완료 메시지 |
| `FileEditToolUseRejectedMessage.tsx` | 파일 편집 거부 메시지 |
| `FallbackToolUseErrorMessage.tsx` | 도구 에러 메시지 |
| `FallbackToolUseRejectedMessage.tsx` | 도구 거부 메시지 |
| `HighlightedCode.tsx` | 코드 하이라이팅 |
| `FilePathLink.tsx` | 파일 경로 링크 |

### 9.5 커스텀 셀렉트 (`CustomSelect/`)

| 컴포넌트 | 역할 |
|---------|------|
| `select.tsx` | 단일 선택 |
| `SelectMulti.tsx` | 다중 선택 |
| `select-input-option.tsx` | 입력 옵션 |
| `select-option.tsx` | 선택 옵션 |
| `use-select-state.ts` | 선택 상태 훅 |
| `use-select-navigation.ts` | 선택 내비게이션 훅 |
| `use-multi-select-state.ts` | 다중 선택 상태 훅 |
| `use-select-input.ts` | 선택 입력 훅 |
| `option-map.ts` | 옵션 맵핑 |

### 9.6 피드백 서베이 (`FeedbackSurvey/`)

| 컴포넌트 | 역할 |
|---------|------|
| `FeedbackSurvey.tsx` | 피드백 서베이 메인 |
| `FeedbackSurveyView.tsx` | 서베이 뷰 |
| `TranscriptSharePrompt.tsx` | 트랜스크립트 공유 프롬프트 |
| `useFeedbackSurvey.tsx` | 서베이 훅 |
| `useMemorySurvey.tsx` | 메모리 서베이 훅 |
| `usePostCompactSurvey.tsx` | 컴팩트 후 서베이 훅 |

### 9.7 기타 주요 컴포넌트

| 컴포넌트 | 역할 |
|---------|------|
| `AgentProgressLine.tsx` | 에이전트 진행 상태 |
| `AutoUpdater.tsx` / `AutoUpdaterWrapper.tsx` | 자동 업데이터 |
| `CompactSummary.tsx` | 압축 요약 |
| `ContextSuggestions.tsx` / `ContextVisualization.tsx` | 컨텍스트 제안/시각화 |
| `CoordinatorAgentStatus.tsx` | 코디네이터 상태 |
| `DesktopHandoff.tsx` | 데스크톱 핸드오프 |
| `DiagnosticsDisplay.tsx` | 진단 표시 |
| `ExitFlow.tsx` | 종료 플로우 |
| `Feedback.tsx` | 피드백 |
| `LanguagePicker.tsx` | 언어 선택 |
| `ProgressBar.tsx` | 프로그레스 바 |
| `Spinner.tsx` | 스피너 |
| `StatusLine.tsx` | 상태줄 |
| `Markdown.tsx` | 마크다운 렌더링 |
| `PermissionDialog.tsx` | 권한 대화상자 |
| `ManagedSettingsSecurityDialog/` | 관리 설정 보안 대화상자 |

---

## 10. Ink 프레임워크 (src/ink/)

커스텀 Ink 프레임워크는 터미널 UI 렌더링의 핵심이다. React Reconciler 기반으로 터미널에 UI를 그린다. 총 **95개 이상 파일**로 구성된다.

### 10.1 핵심 렌더링

| 파일 | 역할 |
|------|------|
| `ink.tsx` | Ink 인스턴스 생성 및 관리 |
| `reconciler.ts` | React Reconciler 구현 |
| `renderer.ts` | 렌더러 |
| `dom.ts` | 가상 DOM 노드 |
| `output.ts` | 출력 버퍼 |
| `render-node-to-output.ts` | 노드를 출력으로 변환 |
| `render-to-screen.ts` | 화면 렌더링 |
| `render-border.ts` | 테두리 렌더링 |
| `screen.ts` | 화면 관리 |
| `root.ts` | 루트 인스턴스 |
| `instances.ts` | 인스턴스 관리 |

### 10.2 레이아웃 엔진

| 파일 | 역할 |
|------|------|
| `layout/engine.ts` | Yoga 기반 레이아웃 엔진 |
| `layout/geometry.ts` | 기하학 계산 |
| `layout/node.ts` | 레이아웃 노드 |
| `layout/yoga.ts` | Yoga 레이아웃 바인딩 |

### 10.3 컴포넌트

| 컴포넌트 | 역할 |
|---------|------|
| `components/App.tsx` | Ink 앱 래퍼 |
| `components/Box.tsx` | 박스 레이아웃 (Flexbox) |
| `components/Text.tsx` | 텍스트 렌더링 |
| `components/Button.tsx` | 버튼 |
| `components/Link.tsx` | 하이퍼링크 |
| `components/ScrollBox.tsx` | 스크롤 박스 |
| `components/Spacer.tsx` | 스페이서 |
| `components/Newline.tsx` | 줄바꿈 |
| `components/NoSelect.tsx` | 선택 불가 영역 |
| `components/RawAnsi.tsx` | 원시 ANSI 출력 |
| `components/AlternateScreen.tsx` | 대체 화면 |
| `components/ErrorOverview.tsx` | 에러 개요 |

### 10.4 이벤트 시스템

| 파일 | 역할 |
|------|------|
| `events/dispatcher.ts` | 이벤트 디스패처 |
| `events/emitter.ts` | 이벤트 에미터 |
| `events/event.ts` | 기본 이벤트 |
| `events/click-event.ts` | 클릭 이벤트 |
| `events/focus-event.ts` | 포커스 이벤트 |
| `events/input-event.ts` | 입력 이벤트 |
| `events/keyboard-event.ts` | 키보드 이벤트 |
| `events/terminal-event.ts` | 터미널 이벤트 |
| `events/terminal-focus-event.ts` | 터미널 포커스 이벤트 |
| `events/event-handlers.ts` | 이벤트 핸들러 |

### 10.5 터미널 I/O (termio/)

| 파일 | 역할 |
|------|------|
| `termio/ansi.ts` | ANSI 이스케이프 코드 |
| `termio/csi.ts` | CSI 시퀀스 |
| `termio/dec.ts` | DEC 시퀀스 |
| `termio/esc.ts` | ESC 시퀀스 |
| `termio/osc.ts` | OSC 시퀀스 |
| `termio/parser.ts` | 터미널 시퀀스 파서 |
| `termio/sgr.ts` | SGR (색상/스타일) 시퀀스 |
| `termio/tokenize.ts` | 토크나이저 |
| `termio/types.ts` | 타입 정의 |

### 10.6 훅

| 훅 | 역할 |
|----|------|
| `hooks/use-input.ts` | 입력 처리 |
| `hooks/use-stdin.ts` | stdin 처리 |
| `hooks/use-app.ts` | 앱 컨텍스트 |
| `hooks/use-animation-frame.ts` | 애니메이션 프레임 |
| `hooks/use-interval.ts` | 인터벌 |
| `hooks/use-declared-cursor.ts` | 커서 선언 |
| `hooks/use-search-highlight.ts` | 검색 하이라이트 |
| `hooks/use-selection.ts` | 선택 영역 |
| `hooks/use-tab-status.ts` | 탭 상태 |
| `hooks/use-terminal-focus.ts` | 터미널 포커스 |
| `hooks/use-terminal-title.ts` | 터미널 제목 |
| `hooks/use-terminal-viewport.ts` | 터미널 뷰포트 |

### 10.7 텍스트 처리

| 파일 | 역할 |
|------|------|
| `Ansi.tsx` | ANSI 텍스트 처리 |
| `bidi.ts` | 양방향 텍스트 |
| `colorize.ts` | 색상화 |
| `measure-text.ts` | 텍스트 측정 |
| `stringWidth.ts` | 문자열 너비 계산 |
| `widest-line.ts` | 최대 너비 라인 |
| `wrap-text.ts` | 텍스트 줄바꿈 |
| `wrapAnsi.ts` | ANSI 줄바꿈 |
| `squash-text-nodes.ts` | 텍스트 노드 압축 |
| `searchHighlight.ts` | 검색 하이라이트 |

---

## 11. Hooks (src/hooks/)

총 **100개 이상**의 커스텀 React 훅이 정의되어 있다.

### 11.1 알림 훅 (notifs/)

| 훅 | 역할 |
|----|------|
| `useAutoModeUnavailableNotification.ts` | 자동 모드 불가 알림 |
| `useCanSwitchToExistingSubscription.tsx` | 구독 전환 가능 알림 |
| `useDeprecationWarningNotification.tsx` | 지원 중단 경고 |
| `useFastModeNotification.tsx` | 빠른 모드 알림 |
| `useIDEStatusIndicator.tsx` | IDE 상태 표시 |
| `useInstallMessages.tsx` | 설치 메시지 |
| `useLspInitializationNotification.tsx` | LSP 초기화 알림 |
| `useMcpConnectivityStatus.tsx` | MCP 연결 상태 |
| `useModelMigrationNotifications.tsx` | 모델 마이그레이션 알림 |
| `useNpmDeprecationNotification.tsx` | npm 지원 중단 알림 |
| `usePluginAutoupdateNotification.tsx` | 플러그인 자동 업데이트 알림 |
| `usePluginInstallationStatus.tsx` | 플러그인 설치 상태 |
| `useRateLimitWarningNotification.tsx` | 속도 제한 경고 |
| `useSettingsErrors.tsx` | 설정 오류 |
| `useStartupNotification.ts` | 시작 알림 |
| `useTeammateShutdownNotification.ts` | 팀메이트 종료 알림 |

### 11.2 도구 권한 훅 (toolPermission/)

| 파일 | 역할 |
|------|------|
| `PermissionContext.ts` | 권한 컨텍스트 |
| `handlers/coordinatorHandler.ts` | 코디네이터 권한 핸들러 |
| `handlers/interactiveHandler.ts` | 대화형 권한 핸들러 |
| `handlers/swarmWorkerHandler.ts` | 스웜 워커 권한 핸들러 |
| `permissionLogging.ts` | 권한 로깅 |

### 11.3 주요 개별 훅

| 훅 | 역할 |
|----|------|
| `useApiKeyVerification.ts` | API 키 검증 |
| `useArrowKeyHistory.tsx` | 화살표 키 히스토리 |
| `useAssistantHistory.ts` | 어시스턴트 히스토리 |
| `useAwaySummary.ts` | 부재 요약 |
| `useBackgroundTaskNavigation.ts` | 백그라운드 태스크 내비게이션 |
| `useCanUseTool.tsx` | 도구 사용 가능 여부 |
| `useCancelRequest.ts` | 요청 취소 |
| `useCommandKeybindings.tsx` | 명령 키바인딩 |
| `useCommandQueue.ts` | 명령 큐 |
| `useCopyOnSelect.ts` | 선택 시 복사 |
| `useDiffData.ts` | 차이 데이터 |
| `useDiffInIDE.ts` | IDE 차이 보기 |
| `useDirectConnect.ts` | 직접 연결 |
| `useDynamicConfig.ts` | 동적 설정 |
| `useExitOnCtrlCD.ts` | Ctrl+C/D 종료 |
| `useFileHistorySnapshotInit.ts` | 파일 히스토리 스냅샷 초기화 |
| `useGlobalKeybindings.tsx` | 전역 키바인딩 |
| `useHistorySearch.ts` | 히스토리 검색 |
| `useIDEIntegration.tsx` | IDE 통합 |
| `useInboxPoller.ts` | 인박스 폴러 |
| `useInputBuffer.ts` | 입력 버퍼 |
| `useMainLoopModel.ts` | 메인 루프 모델 |
| `useMergedClients.ts` | 병합된 클라이언트 |
| `useMergedCommands.ts` | 병합된 명령 |
| `useMergedTools.ts` | 병합된 도구 |
| `usePasteHandler.ts` | 붙여넣기 핸들러 |
| `usePromptSuggestion.ts` | 프롬프트 제안 |
| `useRemoteSession.ts` | 원격 세션 |
| `useReplBridge.tsx` | REPL 브리지 |
| `useScheduledTasks.ts` | 예약된 태스크 |
| `useSearchInput.ts` | 검색 입력 |
| `useSessionBackgrounding.ts` | 세션 백그라운딩 |
| `useSettings.ts` | 설정 |
| `useSwarmInitialization.ts` | 스웜 초기화 |
| `useSwarmPermissionPoller.ts` | 스웜 권한 폴러 |
| `useTasksV2.ts` | 태스크 V2 |
| `useTextInput.ts` | 텍스트 입력 |
| `useVimInput.ts` | Vim 입력 |
| `useTerminalSize.ts` | 터미널 크기 |
| `useTurnDiffs.ts` | 턴별 차이 |
| `useTypeahead.tsx` | 타이프어헤드 |

---

## 12. 유틸리티 (src/utils/)

유틸리티 모듈은 전체 애플리케이션에서 공유되는 함수와 헬퍼를 포함한다. 총 **300개 이상의 파일**, **30개 이상의 하위 디렉토리**로 구성된다.

### 12.1 주요 하위 디렉토리

| # | 디렉토리 | 파일 수 | 역할 |
|---|---------|---------|------|
| 1 | **plugins/** | 43 | 플러그인 로딩/관리/마켓플레이스/검증/블록리스트/자동업데이트 |
| 2 | **bash/** | 23 | Bash 파싱/AST/커맨드 레지스트리/쉘 완성/인용부호 |
| 3 | **settings/** | 19 | 설정 관리/MDM/검증/캐시/변경감지 |
| 4 | **permissions/** | 24 | 권한 시스템/분류기/규칙파서/위험 패턴/YOLO 분류기 |
| 5 | **hooks/** | 17 | 훅 실행 엔진/레지스트리/SSRF 가드/프롬프트 훅/세션 훅 |
| 6 | **model/** | 16 | 모델 관리/별칭/용량/지원중단/검증/공급자 |
| 7 | **computerUse/** | 13 | Computer Use 기능/입력/실행기/MCP 서버/Swift 로더 |
| 8 | **shell/** | 10 | 쉘 공급자/감지/읽기전용검증/PowerShell/접두사 |
| 9 | **claudeInChrome/** | 7 | Chrome 통합/네이티브 호스트/MCP 서버/설정 |
| 10 | **secureStorage/** | 6 | 보안 저장소/키체인/폴백/일반텍스트 |
| 11 | **task/** | 5 | 태스크 출력/디스크/프레임워크/SDK 진행 |
| 12 | **git/** | 3 | Git 설정 파서/파일시스템/gitignore |
| 13 | **messages/** | 2 | 메시지 매퍼/시스템 초기화 |
| 14 | **background/remote/** | 2 | 백그라운드 원격 세션/전제조건 |

### 12.2 주요 최상위 유틸리티 파일 (선택)

| 파일 | 역할 |
|------|------|
| `CircularBuffer.ts` | 순환 버퍼 자료구조 |
| `Cursor.ts` | 커서 관리 |
| `QueryGuard.ts` | 쿼리 가드 |
| `Shell.ts` | 쉘 인스턴스 |
| `ShellCommand.ts` | 쉘 명령 실행 |
| `abortController.ts` | AbortController 유틸리티 |
| `activityManager.ts` | 활동 관리 |
| `agentContext.ts` | 에이전트 컨텍스트 |
| `analyzeContext.ts` | 컨텍스트 분석 |
| `ansiToPng.ts` / `ansiToSvg.ts` | ANSI를 이미지로 변환 |
| `api.ts` | API 유틸리티 |
| `apiPreconnect.ts` | API 사전 연결 |
| `array.ts` | 배열 유틸리티 (count, uniq) |
| `asciicast.ts` | Asciicast 녹화 |
| `attachments.ts` | 첨부파일 처리 |
| `auth.ts` | 인증 유틸리티 |
| `autoUpdater.ts` | 자동 업데이터 |
| `aws.ts` | AWS 유틸리티 |
| `billing.ts` | 결제 유틸리티 |
| `browser.ts` | 브라우저 열기 |
| `caCerts.ts` / `caCertsConfig.ts` | CA 인증서 |
| `cachePaths.ts` | 캐시 경로 |
| `claudemd.ts` | CLAUDE.md 파일 처리 |
| `cleanup.ts` / `cleanupRegistry.ts` | 정리 레지스트리 |
| `cliArgs.ts` | CLI 인수 파싱 |
| `codeIndexing.ts` | 코드 인덱싱 |
| `collapseBackgroundBashNotifications.ts` | 백그라운드 Bash 알림 축소 |
| `collapseReadSearch.ts` | 읽기/검색 축소 |
| `commitAttribution.ts` | 커밋 귀속 |
| `config.ts` | 설정 관리 |
| `cwd.ts` | 현재 작업 디렉토리 |
| `debug.ts` | 디버그 유틸리티 |
| `envUtils.ts` | 환경변수 유틸리티 (isBareMode, isEnvTruthy) |
| `errors.ts` | 에러 유틸리티 |
| `fastMode.ts` | 빠른 모드 상태 |
| `fileHistory.ts` | 파일 히스토리 |
| `fileStateCache.ts` | 파일 상태 캐시 |
| `log.ts` | 로깅 |
| `thinking.ts` | 사고(Thinking) 설정 |
| `toolSearch.ts` | 도구 검색 |
| `worktreeModeEnabled.ts` | 워크트리 모드 |

---

## 13. Task (src/tasks/)

태스크 모듈은 백그라운드에서 실행되는 다양한 작업 유형을 정의한다. 총 **12개 파일**, **5가지 태스크 종류**로 구성된다.

### 13.1 태스크 유형

| # | 태스크 | 파일 | 역할 |
|---|--------|------|------|
| 1 | **DreamTask** | `DreamTask/DreamTask.ts` | 자동 드림 -- 백그라운드 통합/정리 작업 |
| 2 | **InProcessTeammateTask** | `InProcessTeammateTask/InProcessTeammateTask.tsx`, `types.ts` | 프로세스 내 팀메이트 에이전트 실행 |
| 3 | **LocalAgentTask** | `LocalAgentTask/LocalAgentTask.tsx` | 로컬 에이전트 태스크 실행 |
| 4 | **LocalMainSessionTask** | `LocalMainSessionTask.ts` | 로컬 메인 세션 태스크 |
| 5 | **LocalShellTask** | `LocalShellTask/LocalShellTask.tsx`, `guards.ts`, `killShellTasks.ts` | 로컬 쉘 백그라운드 명령 실행 |
| 6 | **RemoteAgentTask** | `RemoteAgentTask/RemoteAgentTask.tsx` | 원격 에이전트 태스크 실행 |

### 13.2 공유 파일

| 파일 | 역할 |
|------|------|
| `pillLabel.ts` | 태스크 UI 라벨 |
| `stopTask.ts` | 태스크 중지 로직 |
| `types.ts` | 태스크 공유 타입 |

---

## 14. 기타 모듈

### 14.1 screens/ -- 화면 (3개 파일)

| 파일 | 역할 |
|------|------|
| `Doctor.tsx` | 진단 화면 |
| `REPL.tsx` | REPL 메인 화면 |
| `ResumeConversation.tsx` | 대화 재개 화면 |

### 14.2 context/ -- React 컨텍스트 (9개 파일)

| 파일 | 역할 |
|------|------|
| `QueuedMessageContext.tsx` | 큐 메시지 컨텍스트 |
| `fpsMetrics.tsx` | FPS 메트릭 컨텍스트 |
| `mailbox.tsx` | 메일박스 컨텍스트 (에이전트 간 메시지) |
| `modalContext.tsx` | 모달 컨텍스트 |
| `notifications.tsx` | 알림 컨텍스트 |
| `overlayContext.tsx` | 오버레이 컨텍스트 |
| `promptOverlayContext.tsx` | 프롬프트 오버레이 컨텍스트 |
| `stats.tsx` | 통계 컨텍스트 |
| `voice.tsx` | 음성 컨텍스트 |

### 14.3 coordinator/ -- 코디네이터 모드 (1개 파일)

| 파일 | 역할 |
|------|------|
| `coordinatorMode.ts` | 코디네이터 모드 구현 (COORDINATOR_MODE 피처 플래그) |

### 14.4 remote/ -- 원격 세션 (4개 파일)

| 파일 | 역할 |
|------|------|
| `RemoteSessionManager.ts` | 원격 세션 매니저 |
| `SessionsWebSocket.ts` | 세션 WebSocket 관리 |
| `remotePermissionBridge.ts` | 원격 권한 브리지 |
| `sdkMessageAdapter.ts` | SDK 메시지 어댑터 |

### 14.5 buddy/ -- 버디 컴패니언 (6개 파일)

| 파일 | 역할 |
|------|------|
| `CompanionSprite.tsx` | 컴패니언 스프라이트 UI |
| `companion.ts` | 컴패니언 로직 |
| `prompt.ts` | 컴패니언 프롬프트 |
| `sprites.ts` | 스프라이트 정의 |
| `types.ts` | 타입 정의 |
| `useBuddyNotification.tsx` | 버디 알림 훅 |

### 14.6 vim/ -- Vim 에뮬레이션 (5개 파일)

| 파일 | 역할 |
|------|------|
| `motions.ts` | Vim 모션 (w, b, e, $ 등) |
| `operators.ts` | Vim 연산자 (d, c, y 등) |
| `textObjects.ts` | Vim 텍스트 객체 (iw, aw 등) |
| `transitions.ts` | 모드 전환 |
| `types.ts` | Vim 타입 |

### 14.7 voice/ -- 음성 모드 (1개 파일)

| 파일 | 역할 |
|------|------|
| `voiceModeEnabled.ts` | 음성 모드 활성화 여부 |

### 14.8 keybindings/ -- 키바인딩 (14개 파일)

| 파일 | 역할 |
|------|------|
| `KeybindingContext.tsx` | 키바인딩 React 컨텍스트 |
| `KeybindingProviderSetup.tsx` | 키바인딩 프로바이더 설정 |
| `defaultBindings.ts` | 기본 키바인딩 |
| `loadUserBindings.ts` | 사용자 키바인딩 로드 |
| `match.ts` | 키바인딩 매칭 |
| `parser.ts` | 키 조합 파서 |
| `reservedShortcuts.ts` | 예약된 단축키 |
| `resolver.ts` | 키바인딩 리졸버 |
| `schema.ts` | 키바인딩 스키마 |
| `shortcutFormat.ts` | 단축키 포맷 |
| `template.ts` | 키바인딩 템플릿 |
| `useKeybinding.ts` | 키바인딩 훅 |
| `useShortcutDisplay.ts` | 단축키 표시 훅 |
| `validate.ts` | 키바인딩 검증 |

### 14.9 plugins/ -- 플러그인 (2개 파일)

| 파일 | 역할 |
|------|------|
| `builtinPlugins.ts` | 내장 플러그인 등록 |
| `bundled/index.ts` | 번들된 플러그인 인덱스 |

### 14.10 skills/ -- 스킬 시스템 (20개 파일)

| 파일 | 역할 |
|------|------|
| `bundledSkills.ts` | 번들 스킬 등록 |
| `loadSkillsDir.ts` | 스킬 디렉토리 로딩 |
| `mcpSkillBuilders.ts` | MCP 스킬 빌더 |

**번들된 스킬 (`bundled/`):**

| 스킬 | 역할 |
|------|------|
| `batch.ts` | 배치 작업 |
| `claudeApi.ts` / `claudeApiContent.ts` | Claude API 사용 가이드 |
| `claudeInChrome.ts` | Chrome 통합 |
| `debug.ts` | 디버그 |
| `keybindings.ts` | 키바인딩 도움말 |
| `loop.ts` | 반복 실행 |
| `loremIpsum.ts` | 로렘 입숨 생성 |
| `remember.ts` | 기억하기 |
| `scheduleRemoteAgents.ts` | 원격 에이전트 예약 |
| `simplify.ts` | 코드 단순화 |
| `skillify.ts` | 스킬 생성 |
| `stuck.ts` | 막힌 상태 해결 |
| `updateConfig.ts` | 설정 업데이트 |
| `verify.ts` / `verifyContent.ts` | 결과 검증 |

### 14.11 query/ -- 쿼리 설정 (4개 파일)

| 파일 | 역할 |
|------|------|
| `config.ts` | 쿼리 설정 |
| `deps.ts` | 쿼리 의존성 |
| `stopHooks.ts` | 정지 훅 |
| `tokenBudget.ts` | 토큰 예산 관리 |

### 14.12 server/ -- 서버 (3개 파일)

| 파일 | 역할 |
|------|------|
| `createDirectConnectSession.ts` | 직접 연결 세션 생성 |
| `directConnectManager.ts` | 직접 연결 매니저 |
| `types.ts` | 서버 타입 |

### 14.13 memdir/ -- 메모리 디렉토리 (8개 파일)

| 파일 | 역할 |
|------|------|
| `memdir.ts` | 메모리 디렉토리 핵심 (loadMemoryPrompt) |
| `findRelevantMemories.ts` | 관련 메모리 검색 |
| `memoryAge.ts` | 메모리 수명 관리 |
| `memoryScan.ts` | 메모리 스캔 |
| `memoryTypes.ts` | 메모리 타입 |
| `paths.ts` | 메모리 경로 |
| `teamMemPaths.ts` | 팀 메모리 경로 |
| `teamMemPrompts.ts` | 팀 메모리 프롬프트 |

### 14.14 native-ts/ -- 네이티브 TypeScript (4개 파일)

| 파일 | 역할 |
|------|------|
| `color-diff/index.ts` | 색상 차이 계산 (네이티브 구현) |
| `file-index/index.ts` | 파일 인덱스 (네이티브 구현) |
| `yoga-layout/enums.ts` | Yoga 레이아웃 열거형 |
| `yoga-layout/index.ts` | Yoga 레이아웃 바인딩 |

### 14.15 기타 단일 모듈

| 디렉토리/파일 | 파일 수 | 역할 |
|-------------|---------|------|
| `assistant/sessionHistory.ts` | 1 | 어시스턴트 세션 히스토리 |
| `outputStyles/loadOutputStylesDir.ts` | 1 | 출력 스타일 디렉토리 로더 |
| `moreright/useMoreRight.tsx` | 1 | "더 보기" 우측 패널 훅 |
| `upstreamproxy/relay.ts`, `upstreamproxy.ts` | 2 | HTTP/HTTPS 업스트림 프록시 릴레이 |

---

## 15. 의존성 맵 (package.json)

Claude Code CLI v2.1.88의 주요 의존성을 역할별로 분류한다.

### 15.1 AI/ML SDK (6개)

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `@anthropic-ai/sdk` | ^0.74.0 | Anthropic Claude API 공식 SDK |
| `@anthropic-ai/bedrock-sdk` | ^0.26.4 | AWS Bedrock을 통한 Claude API |
| `@anthropic-ai/vertex-sdk` | ^0.14.4 | Google Vertex AI를 통한 Claude API |
| `@anthropic-ai/foundry-sdk` | ^0.2.3 | Anthropic Foundry SDK |
| `@anthropic-ai/mcpb` | ^2.1.2 | MCP Bridge 라이브러리 |
| `@modelcontextprotocol/sdk` | ^1.29.0 | Model Context Protocol 공식 SDK |

### 15.2 AWS SDK (4개)

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `@aws-sdk/client-bedrock` | ^3.1020.0 | Bedrock 서비스 클라이언트 |
| `@aws-sdk/client-bedrock-runtime` | ^3.1020.0 | Bedrock 런타임 클라이언트 |
| `@aws-sdk/credential-provider-node` | ^3.972.28 | Node.js 자격 증명 공급자 |
| `@aws-sdk/credential-providers` | ^3.1020.0 | 자격 증명 공급자 컬렉션 |

### 15.3 Azure (1개)

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `@azure/identity` | ^4.13.1 | Azure 인증/자격 증명 |

### 15.4 Google Cloud (1개)

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `google-auth-library` | ^10.6.2 | Google Cloud 인증 |

### 15.5 OpenTelemetry (7개)

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `@opentelemetry/api` | ^1.9.0 | 텔레메트리 API |
| `@opentelemetry/api-logs` | ^0.214.0 | 로그 API |
| `@opentelemetry/core` | ^2.2.0 | 핵심 유틸리티 |
| `@opentelemetry/exporter-logs-otlp-http` | ^0.214.0 | OTLP HTTP 로그 내보내기 |
| `@opentelemetry/exporter-trace-otlp-http` | ^0.214.0 | OTLP HTTP 트레이스 내보내기 |
| `@opentelemetry/resources` | ^2.2.0 | 리소스 |
| `@opentelemetry/sdk-logs` | ^0.214.0 | 로그 SDK |
| `@opentelemetry/sdk-metrics` | ^2.2.0 | 메트릭 SDK |
| `@opentelemetry/sdk-trace-base` | ^2.2.0 | 트레이스 SDK |

### 15.6 CLI/터미널 (9개)

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `@commander-js/extra-typings` | ^14.0.0 | Commander.js 타입 확장 |
| `commander` | ^14.0.3 | CLI 명령 파서 |
| `chalk` | ^5.6.2 | 터미널 색상 출력 |
| `cli-boxes` | ^4.0.1 | CLI 박스 그리기 |
| `figures` | ^6.1.0 | 유니코드 도형 문자 |
| `strip-ansi` | ^7.2.0 | ANSI 이스케이프 코드 제거 |
| `wrap-ansi` | ^10.0.0 | ANSI 문자열 줄바꿈 |
| `supports-hyperlinks` | ^4.4.0 | 터미널 하이퍼링크 지원 감지 |
| `cli-highlight` | ^2.1.11 | CLI 구문 하이라이팅 |

### 15.7 React/UI (3개)

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `react` | ^19.2.0 | UI 프레임워크 |
| `react-reconciler` | ^0.33.0 | 커스텀 React 렌더러 (Ink) |
| `usehooks-ts` | ^3.1.1 | TypeScript React 훅 컬렉션 |

### 15.8 파일/텍스트 처리 (12개)

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `diff` | ^8.0.4 | 텍스트 차이 비교 |
| `code-excerpt` | ^4.0.0 | 코드 발췌 |
| `highlight.js` | ^11.11.1 | 구문 하이라이팅 |
| `indent-string` | ^5.0.0 | 문자열 들여쓰기 |
| `marked` | ^17.0.5 | Markdown 파서 |
| `turndown` | ^7.2.2 | HTML을 Markdown으로 변환 |
| `yaml` | ^2.8.3 | YAML 파서 |
| `jsonc-parser` | ^3.3.1 | JSONC 파서 |
| `picomatch` | ^4.0.4 | Glob 패턴 매칭 |
| `ignore` | ^7.0.5 | .gitignore 패턴 매칭 |
| `emoji-regex` | ^10.6.0 | 이모지 정규식 |
| `get-east-asian-width` | ^1.5.0 | 동아시아 문자 너비 |

### 15.9 네트워크/HTTP (5개)

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `axios` | 1.14.0 | HTTP 클라이언트 |
| `undici` | ^7.24.6 | HTTP/1.1 및 HTTP/2 클라이언트 |
| `ws` | ^8.20.0 | WebSocket 클라이언트/서버 |
| `https-proxy-agent` | ^8.0.0 | HTTPS 프록시 에이전트 |
| `fflate` | ^0.8.2 | 압축/해제 (gzip, zlib) |

### 15.10 보안/인증 (2개)

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `xss` | ^1.0.15 | XSS 방어 |
| `qrcode` | ^1.5.4 | QR 코드 생성 (모바일 연동) |

### 15.11 유틸리티 (15개)

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `lodash-es` | ^4.17.21 | 범용 유틸리티 함수 |
| `lru-cache` | ^11.2.7 | LRU 캐시 |
| `cacache` | ^20.0.4 | 컨텐츠 주소 지정 캐시 |
| `fuse.js` | ^7.1.0 | 퍼지 검색 |
| `p-map` | ^7.0.4 | 동시 비동기 매핑 |
| `auto-bind` | ^5.0.1 | 자동 메서드 바인딩 |
| `env-paths` | ^4.0.0 | OS별 경로 |
| `execa` | ^7.2.0 | 프로세스 실행 |
| `tree-kill` | ^1.2.2 | 프로세스 트리 종료 |
| `signal-exit` | ^4.1.0 | 종료 시그널 핸들러 |
| `stack-utils` | ^2.0.6 | 스택 트레이스 유틸리티 |
| `semver` | ^7.7.4 | 시맨틱 버전 비교 |
| `type-fest` | ^5.5.0 | TypeScript 타입 유틸리티 |
| `plist` | ^3.1.0 | macOS plist 파서 |
| `proper-lockfile` | ^4.1.2 | 파일 락 |

### 15.12 데이터 검증 (2개)

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `zod` | ^4.0.0 | 스키마 검증 |
| `ajv` | ^8.18.0 | JSON Schema 검증 |

### 15.13 기타 (5개)

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `@alcalzone/ansi-tokenize` | ^0.3.0 | ANSI 토크나이저 |
| `@growthbook/growthbook` | ^1.6.5 | A/B 테스팅 (GrowthBook) |
| `@smithy/core` | ^3.23.13 | AWS Smithy 코어 |
| `@smithy/node-http-handler` | ^4.5.1 | Smithy HTTP 핸들러 |
| `asciichart` | ^1.5.25 | ASCII 차트 생성 |
| `bidi-js` | ^1.0.3 | 양방향 텍스트 |
| `shell-quote` | ^1.8.3 | 쉘 인용부호 처리 |
| `vscode-languageserver-protocol` | ^3.17.5 | LSP 프로토콜 타입 |

### 15.14 선택적 의존성 -- 이미지 처리

| 패키지 | 역할 |
|--------|------|
| `sharp` (+ 플랫폼별 바이너리 10종) | 이미지 처리 (리사이징, 포맷 변환) |

플랫폼별 바이너리: `darwin-arm64`, `darwin-x64`, `linux-arm`, `linux-arm64`, `linux-x64`, `linuxmusl-arm64`, `linuxmusl-x64`, `win32-arm64`, `win32-x64`

### 15.15 개발 의존성

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `typescript` | ^5.8.0 | TypeScript 컴파일러 |
| `esbuild` | ^0.27.4 | 빌드 도구 |
| `bun-types` | ^1.2.0 | Bun 런타임 타입 |
| `@types/lodash-es` | ^4.17.12 | lodash-es 타입 |
| `@types/node` | ^22.0.0 | Node.js 타입 |
| `@types/qrcode` | ^1.5.6 | qrcode 타입 |
| `@types/react` | ^19.0.0 | React 타입 |
| `@types/semver` | ^7.7.1 | semver 타입 |
| `@types/shell-quote` | ^1.7.5 | shell-quote 타입 |
| `@types/ws` | ^8.18.1 | ws 타입 |

---

## 부록: 아키텍처 다이어그램 (텍스트)

```
                    ┌─────────────┐
                    │  main.tsx   │  CLI 진입점
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
        ┌─────┴─────┐ ┌───┴────┐ ┌────┴─────┐
        │ REPL.tsx  │ │ CLI    │ │ Bridge   │
        │ (대화형) │ │(비대화)│ │ (원격)   │
        └─────┬─────┘ └───┬────┘ └────┬─────┘
              │            │            │
              └────────────┼────────────┘
                           │
                    ┌──────┴──────┐
                    │ QueryEngine │  AI 대화 루프
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
        ┌─────┴─────┐ ┌───┴────┐ ┌────┴─────┐
        │  Tools    │ │Commands│ │ Services │
        │ (42 종)  │ │(80+종) │ │ (18 종)  │
        └───────────┘ └────────┘ └──────────┘
              │            │            │
              └────────────┼────────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
        ┌─────┴─────┐ ┌───┴────┐ ┌────┴─────┐
        │   Ink     │ │ State  │ │  Utils   │
        │(터미널UI)│ │(상태)  │ │(300+파일)│
        └───────────┘ └────────┘ └──────────┘
```

---

## 변경 이력

| 날짜 | 버전 | 내용 |
|------|------|------|
| 2026-04-01 | 1.0.0 | 초기 작성 (Claude Code v2.1.88 기준) |
