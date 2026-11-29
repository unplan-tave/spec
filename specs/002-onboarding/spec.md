# Feature Specification: 온보딩 (앱 소개 · 추천 개인화)

**Feature Branch**: `002-onboarding`

**Created**: 2026-11-24

**Status**: Draft

**Input**: 원본 기능명세서 R21~R50, R58, IA R7~R12

**관련 화면**: `ONB-WELCOME`, `ONB-INTRO-QUEUE`, `ONB-INTRO-PIN`, `ONB-INTRO-PERSONAL`, `ONB-RECOVERY`, `ONB-SLEEP-ZONE`, `ONB-ACTIVITY`, `ONB-TRANSPORT`, `ONB-SLEEP-WAKE`, `ONB-CALENDAR-IMPORT`, `ONB-AI-TUTORIAL`

> 온보딩은 앱 소개와 기존 개인화 설정 단계 뒤에 취침·기상 시각 입력 → 기존 일정 서비스 선택 및 계속 불러오기 여부 → AI 채팅 일정 생성 튜토리얼을 진행한다. 기존 개인화 설정 단계와의 결합 순서는 [NEEDS CLARIFICATION: Q-095].

## User Scenarios & Testing *(mandatory)*

### User Story 1 - 앱 소개 보기 (Priority: P2)

신규 사용자가 할 일와 일정의 차이를 이해하고 개인화 설정으로 넘어간다.

**Acceptance Scenarios**:

1. **Given** 온보딩 미완료 사용자, **When** 로그인을 마치면, **Then** `ONB-WELCOME`("만나서 반가워요!")이 표시된다.
2. **Given** 앱 소개 화면, **When** 다음으로 넘기면, **Then** `ONB-INTRO-QUEUE`("할 일은 할 일로 담고") → `ONB-INTRO-PIN`("정해진 시간은 일정으로") → `ONB-INTRO-PERSONAL`(개인화 추천 안내) 순서로 표시된다.
   - 넘기는 방식(버튼/스와이프), 건너뛰기 버튼 유무: [NEEDS CLARIFICATION: Q-060]

---

### User Story 2 - 추천 개인화 정보 입력 (Priority: P1)

사용자가 회복 방법, 수면 구간, 하루 활동 패턴, 이동 방식을 입력하면 이후 추천에 쓰인다.

**Why this priority**: 추천 기능(007)의 입력값이다.

**Independent Test**: 4단계를 마치고 설정 탭(009)에서 같은 값이 보이는지 확인한다.

**Acceptance Scenarios**:

1. **Given** `ONB-RECOVERY`, **When** 회복 방법을 하나도 고르지 않으면, **Then** 확인 버튼이 비활성이다.
2. **Given** `ONB-RECOVERY`에서 1개 이상 선택, **When** 확인을 누르면, **Then** `ONB-SLEEP-ZONE`으로 이동한다.
3. **Given** `ONB-SLEEP-ZONE` 첫 진입, **When** 화면이 열리면, **Then** 기본 구간(위험 0~3h / 부족 3~6h / 적정 6~9h / 과다 9h 초과)과 목표 수면 7시간 30분이 표시되고 확인 버튼이 활성이다.
4. **Given** `ONB-ACTIVITY`, **When** 수면 시간대가 1시간 이상 설정되지 않았으면, **Then** 확인 버튼이 비활성이다.
5. **Given** `ONB-TRANSPORT`, **When** 확인 또는 건너뛰기를 누르면, **Then** 새 온보딩 단계로 이어진다. 온보딩 완료 처리와 최종 화면은 AI 채팅 튜토리얼 완료 시점에 적용한다. (Q-010)

---

### User Story 3 - 기존 일정 데이터와 AI 채팅 체험 (Priority: P1)

사용자는 취침 시각과 기상 시각을 입력하고, 기존 일정 관리 서비스 데이터를 불러올지 선택한 뒤 AI 채팅으로 일정을 생성해 본다.

**Acceptance Scenarios**:

1. **Given** `ONB-SLEEP-WAKE`, **When** 사용자가 취침 시각과 기상 시각을 입력하면, **Then** 두 값이 사용자 개인화 설정에 저장된다. 입력 필수성·기본값·자정 경과 처리: [NEEDS CLARIFICATION: Q-095].
2. **Given** `ONB-CALENDAR-IMPORT`, **When** 사용자가 기존 일정 관리 서비스를 선택하면, **Then** Google Calendar, Apple Calendar, Apple Reminders 중 여러 서비스를 함께 선택할 수 있다.
3. **Given** `ONB-CALENDAR-IMPORT`, **When** 사용자가 불러올 서비스가 없다고 선택하면, **Then** '없음'을 선택한 상태로 표시하고 서비스 선택과 동시에 유지하지 않는다.
4. **Given** 하나 이상의 서비스를 선택한 상태, **When** 화면에 계속 불러오기 선택 항목이 표시되면, **Then** 사용자는 체크박스로 향후에도 데이터를 계속 불러올지 선택할 수 있다. 기본 체크 상태와 권한·동기화 동작: [NEEDS CLARIFICATION: Q-096].
5. **Given** `ONB-AI-TUTORIAL`, **When** 사용자가 AI 채팅으로 일정 생성을 체험하면, **Then** AI 채팅에서 일정을 생성하는 튜토리얼을 제공한다. 완료·건너뛰기·생성 결과 저장 기준: [NEEDS CLARIFICATION: Q-097].

취침·기상 시각 입력 → 일정 서비스 선택 및 계속 불러오기 여부 → AI 채팅 일정 생성 튜토리얼 순서로 진행한다. 기존 개인화 단계와의 결합 위치: [NEEDS CLARIFICATION: Q-095].

---

### Edge Cases

- 구간 경계선을 다른 경계선과 30분 미만으로 붙이려 하면 → 각 구간 최소 30분을 유지하며 더 이동하지 않는다. (R35)
- 12시간 초과 수면 → 화면 표시 범위를 넘으므로 시스템에서 과다 구간으로 분류한다. (R37, R38)
- 온보딩 중 앱 종료 후 다시 열면 첫 화면부터 시작한다. 뒤로가기 동작: [NEEDS CLARIFICATION: Q-012]
- 직접 입력 항목을 추가하고 내용을 비운 채 확인: [NEEDS CLARIFICATION: Q-014]

## Requirements *(mandatory)*

### Functional Requirements

**앱 소개**

- **FR-ONB-001**: 계정의 온보딩 완료 여부가 false이면 로그인 후 `ONB-WELCOME`을 표시해야 한다. 카드 데이터 유무와 관계없이 완료 여부 플래그로 판정한다. (R21, R22, Q-011)
- **FR-ONB-002**: 앱 소개는 환영 → 할 일 소개 → 일정 소개 → 개인화 추천 안내 순서로 표시해야 한다. (R22~R25)

**컨디션 회복 방법** (`ONB-RECOVERY`)

- **FR-ONB-010**: 기본 회복 방법 5개를 복수 선택·해제할 수 있어야 한다: 짧은 낮잠, 음악 감상, 가벼운 산책, 스트레칭, 음식/간식. (R27) [NEEDS CLARIFICATION: Q-013 설정 탭과 항목명 불일치, 순서 규칙]
- **FR-ONB-011**: 사용자가 직접 입력 항목을 **최대 1개** 추가할 수 있어야 한다. (R28)
- **FR-ONB-012**: 직접 입력 항목의 내용을 입력·수정하고, 선택·해제할 수 있어야 한다. (R29, R30) [NEEDS CLARIFICATION: Q-014 글자 수, 빈 값]
- **FR-ONB-013**: 1개 이상 선택되었을 때만 확인 버튼을 활성화해야 한다. (R31)
- **FR-ONB-014**: 확인을 누르면 `ONB-SLEEP-ZONE`으로 이동해야 한다. (R32)

**수면 시간별 컨디션** (`ONB-SLEEP-ZONE`)

- **FR-ONB-020**: 첫 진입 시 기본값을 표시해야 한다: 위험 0~3시간, 부족 3~6시간, 적정 6~9시간, 과다 9시간 초과, 목표 수면 7시간 30분. (R34)
  - 경계값이 정확히 3시간·6시간·9시간일 때 어느 구간인지: [NEEDS CLARIFICATION: Q-061]
- **FR-ONB-021**: 구간 경계선을 움직여 4개 구간을 설정할 수 있어야 한다. 경계선은 **30분 단위**로만 움직이고, 각 구간은 **최소 30분**이다. (R35)
- **FR-ONB-022**: 화면의 표시 범위는 0~12시간이며, 12시간 초과 수면은 과다 구간으로 분류해야 한다. (R37, R38)
- **FR-ONB-023**: 목표 수면 시간을 지정할 수 있어야 한다. (R36) [NEEDS CLARIFICATION: Q-056 단위·범위]
- **FR-ONB-024**: 기본값이 있으므로 변경 없이도 확인 버튼이 활성이어야 한다. (R39)
- **FR-ONB-025**: 확인을 누르면 `ONB-ACTIVITY`로 이동해야 한다. (R40)

**하루 활동 패턴** (`ONB-ACTIVITY`)

- **FR-ONB-030**: 집중 잘되는 시간, 졸린 시간, 수면 시간을 각각 설정·해제할 수 있어야 한다. 0~24시 범위, **1시간 단위**, 떨어진 여러 구간 설정 가능. (R42~R44)
- **FR-ONB-031**: 수면 시간은 필수이며, 합계 1시간 이상일 때만 확인 버튼을 활성화해야 한다. (R44, R45)
- **FR-ONB-032**: 같은 시간대를 집중·졸림·수면 중 둘 이상에 동시에 지정할 수 있는가: [NEEDS CLARIFICATION: Q-062]
- **FR-ONB-033**: 자정을 넘는 수면 시간대(예: 23~07시) 입력 방식: [NEEDS CLARIFICATION: Q-062]
- **FR-ONB-034**: 확인을 누르면 `ONB-TRANSPORT`로 이동해야 한다. (R46)

**선호 이동방식** (`ONB-TRANSPORT`)

- **FR-ONB-040**: 도보, 자전거, 대중교통, 자동차 중 복수 선택·해제할 수 있어야 한다. (R48)
  - 0개 선택 상태에서 확인 버튼 활성 여부: [NEEDS CLARIFICATION: Q-063]
- ~~**FR-ONB-041**: 확인 또는 "이동 방식 설정 건너뛰기"를 누르면 온보딩 완료를 저장하고 `HOME-EMPTY`로 이동해야 한다. (R49, R50, R57)~~ (2026-11-29, #96) 온보딩 완료 단계가 새로 추가되어 완료 시점과 진입 화면을 새 요구사항으로 정의한다.

**취침·기상 시각** (`ONB-SLEEP-WAKE`)

- **FR-ONB-052**: 사용자가 취침 시각과 기상 시각을 온보딩에서 입력할 수 있어야 한다. 필수 여부, 기본값, 자정 경과 처리와 기존 개인화 단계와의 순서는 [NEEDS CLARIFICATION: Q-095].

**일정 데이터 불러오기** (`ONB-CALENDAR-IMPORT`)

- **FR-ONB-053**: 기존 일정 관리 서비스를 Google Calendar, Apple Calendar, Apple Reminders 중에서 복수 선택할 수 있어야 하며, 불러올 서비스가 없는 경우 '없음'을 선택할 수 있어야 한다.
- **FR-ONB-054**: 하나 이상의 서비스를 선택한 경우, 향후에도 해당 서비스 데이터를 계속 불러올지 선택하는 체크박스를 제공해야 한다. 체크 기본값, 권한 요청, 데이터 범위 및 동기화 규칙은 [NEEDS CLARIFICATION: Q-096].
- **FR-ONB-055**: '없음' 선택과 서비스 선택은 동시에 유지될 수 없어야 한다.

**AI 채팅 일정 생성 튜토리얼** (`ONB-AI-TUTORIAL`)

- **FR-ONB-056**: 온보딩에서 AI 채팅을 사용해 일정을 생성해 보는 튜토리얼을 제공해야 한다.
- **FR-ONB-057**: AI 채팅 일정 생성 튜토리얼을 마치면 온보딩 완료를 저장하고 AI 탭의 오늘 일정 현황 화면(`AI-MAIN`)으로 이동해야 한다. 튜토리얼 건너뛰기와 생성 결과 저장·수정 기준은 [NEEDS CLARIFICATION: Q-097]. (Q-010)
- **FR-ONB-058**: 취침·기상 입력부터 AI 채팅 일정 생성 튜토리얼까지의 순서는 취침·기상 → 서비스 선택/계속 불러오기 여부 → 튜토리얼이다. 이 흐름과 기존 개인화 단계의 결합 위치는 [NEEDS CLARIFICATION: Q-095].

**공통**

- **FR-ONB-050**: 온보딩에서 입력한 값은 설정 > 추천 개인화 설정(009)의 초기값이 되어야 한다.
- **FR-ONB-051**: 이동 방식과 집중/졸린 시간이 어떤 기능에 쓰이는지 007에 정의되어야 한다. [NEEDS CLARIFICATION: Q-019]

### Key Entities

- **UserPreference**: `specs/_shared/domain-model.md` 참조.

## UI Notes *(디자인 소유)*

- 문구: 환영 "만나서 반가워요!", 할 일 "할 일은 할 일로 담고", 일정 "정해진 일정은 일정로"
- 개인화 추천 안내 문구: TBD

## Success Criteria *(mandatory)*

- **SC-ONB-001**: 온보딩 완료 후 AI 탭의 오늘 일정 현황 화면이 열린다. 완료 전 취침·기상 입력, 기존 일정 서비스 선택, AI 채팅 일정 생성 튜토리얼 순서를 거친다. 튜토리얼 건너뛰기와 기존 개인화 단계의 결합 위치는 [NEEDS CLARIFICATION: Q-095, Q-097].
- **SC-ONB-002**: 온보딩에서 입력한 개인화 값과 외부 일정 불러오기 선택은 설정에서 확인할 수 있다. 설정에서 연결·지속 불러오기를 관리하는 범위는 [NEEDS CLARIFICATION: Q-096].

## Assumptions

- 알림 권한 요청은 온보딩이 아니라 일정 탭 초기 상태의 모달(003)에서 한다. (명세 기준, IA와 다름)

## Changelog

- 2026-11-30: 온보딩 완료 후 AI 탭 이동, 완료 플래그 판정 및 앱 종료 후 처음부터 시작 반영 (#10, #11, #17)
- 2026-11-29: 취침·기상 입력, 기존 일정 데이터 불러오기, AI 채팅 튜토리얼 반영 (#96)
- 2026-11-24: 원본 스프레드시트에서 이관 (Draft)
