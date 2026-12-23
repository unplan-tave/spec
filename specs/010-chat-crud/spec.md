# Feature Specification: 챗봇 CRUD

**Feature Branch**: `010-chat-crud`

**Created**: 2026-12-23

**Status**: Draft

**Input**: [챗봇 CRUD 기능명세서](https://app.notion.com/p/422e0b927e7580858cccc60392db0679) (요청 Issue: #108)

**관련 화면**: `AI-CHAT`, `AI-CHAT-NEW`, `PIN`, `QUEUE`

## User Scenarios & Testing *(mandatory)*

### User Story 1 - 자연어로 일정과 할 일 등록 (Priority: P1)

사용자는 날짜와 시간을 말해 핀카드를 등록하거나 마감을 말해 큐카드를 등록한다. 저장 전 카드에서 값을 확인하고 수정하거나 취소한다.

**Why this priority**: 대화에서 일정을 등록하는 핵심 흐름이다.

**Independent Test**: 내일 15시 회의와 금요일까지 보고서 2시간을 각각 입력해 확인·등록·취소 결과를 살핀다.

**Acceptance Scenarios**:

1. **Given** 빈 대화, **When** 내일 15시 회의를 요청하고 등록을 선택하면, **Then** 확인 카드가 등록됨 상태로 바뀐다.
2. **Given** 큐카드 확인 단계, **When** 소요시간을 수정하고 완료하면, **Then** 수정값이 같은 확인 카드에 표시된다.

### User Story 2 - 일정 조회와 변경 (Priority: P2)

사용자는 기간이나 조건으로 일정을 찾고 대상을 선택해 수정·삭제하거나 카드 종류를 변환한다.

**Why this priority**: 저장된 일정을 대화에서 관리한다.

**Independent Test**: 같은 제목의 일정 두 개를 조회한 뒤 하나를 선택해 변경하고 취소·확인 결과를 확인한다.

**Acceptance Scenarios**:

1. **Given** 이번 주 일정이 여러 개, **When** 이번 주 일정을 요청하면, **Then** 기간에 해당하는 결과를 날짜순으로 보여준다.
2. **Given** 반복 일정, **When** 삭제를 요청하면, **Then** 적용 범위를 선택하고 삭제를 확인해야 한다.

### User Story 3 - 대화 이어가기 (Priority: P3)

사용자는 여러 요청을 한 번에 말하거나 진행 중인 요청을 보류하고 다시 이어간다.

**Why this priority**: 복합 요청과 재진입에서 대화 맥락을 유지한다.

**Independent Test**: 확인 중 다른 조회를 요청한 뒤 이전 등록을 다시 언급하고 복원 여부를 확인한다.

**Acceptance Scenarios**:

1. **Given** 등록 확인 중, **When** 무관한 조회를 요청하고 이전 등록을 다시 언급하면, **Then** 보류 당시 확인 카드를 보여준다.
2. **Given** 실행 요청이 둘 이상, **When** 일부를 선택해 실행하면, **Then** 선택한 요청만 처리하고 나머지는 취소됨으로 표시한다.

### Edge Cases

- 카드 종류를 판단할 수 없으면 시간 정해짐·마감까지 중 선택하게 한다.
- 대상 후보가 없거나 보류 요청이 만료되면 안내하고 임의로 실행하지 않는다.
- 필수값이 비거나 종료가 시작보다 이르면 편집 완료를 비활성화하고 해당 입력칸을 안내한다.
- 대화 복원이 실패하면 재시도를 제공하고 입력창을 유지한다.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-CHAT-001**: 질문·확인 중 무관한 새 요청이 들어오면 기존 요청을 보류하고 새 요청을 처리해야 한다. 사용자가 보류 요청을 다시 언급하면 당시 단계로 복원한다. 보류 요청은 4턴 후 만료되며 여러 후보는 선택하게 한다. (Notion CHAT-1)
- **FR-CHAT-002**: 자연어로 핀카드를 생성해야 한다. 제목이 없으면 질문하고 시작·종료 일시와 선택한 위치·메모를 확인 카드로 보여준다. 날짜·시각 기본값은 아래 일시 규칙을 따른다. (Notion CHAT-2)
- **FR-CHAT-003**: 재진입 시 유효한 대화의 최근 말풍선과 마지막 질문·확인 카드를 복원해야 한다. 마지막 활동 후 30분이 지나면 새 대화를 시작한다. 복원 실패 시 다시 시도 배너와 입력창을 제공한다. (Notion CHAT-3)
- **FR-CHAT-004**: 기간 조회는 주를 월요일~일요일, 달을 첫날~말일로 해석해야 한다. 핀카드는 기간과 겹치면, 큐카드는 마감일이 기간 안이면 포함한다. 반복 일정은 묶어서 표시한다. (Notion CHAT-4)
- **FR-CHAT-005**: 반복 핀카드는 일·주·월·년 단위로 생성할 수 있어야 한다. 종료 날짜·횟수·계속 반복 중 하나를 확인한다. 없는 날짜는 말일로 보정하고 간격이 있는 월·연 반복은 지원하지 않는다. (Notion CHAT-5)
- **FR-CHAT-006**: MVP에서 지원하지 않는 요청에는 생성·조회·수정·삭제 범위와 입력 예시를 안내해야 한다. 필수값 삭제는 거절한다. (Notion CHAT-6)
- **FR-CHAT-007**: 마감 표현이 있는 요청은 큐카드로 생성해야 한다. 제목·마감일·소요시간을 확인한다. 챗봇에서 큐카드를 생성할 때 마감일을 말하지 않으면 현재 날짜에 1일을 더한 날짜를, 소요시간을 말하지 않으면 1시간을 기본값으로 적용한다. (Q-102) 큐카드는 반복을 지원하지 않는다. (Notion CHAT-7)
- **FR-CHAT-008**: 한 메시지의 요청은 최대 5개까지 처리해야 한다. 조회는 즉시 보여주고 실행 요청은 필요한 질문을 하나씩 받은 뒤 함께 확인한다. 실행 요청이 둘 이상이면 전체 실행·선택 실행·취소를 제공하고 실패 시 실행한 요청을 모두 취소한다. (Notion CHAT-8)
- **FR-CHAT-009**: 수정·삭제 대상이 불확실하면 본인 일정에서 후보를 모아 신뢰도순 최대 5개를 가로 카드로 보여줘야 한다. 명확하면 대상 확인을 받고 후보가 없으면 찾지 못했음을 안내한다. (Notion CHAT-9)
- **FR-CHAT-010**: 기존 일정의 제목·일시·위치·메모·마감일·소요시간·반복을 자연어로 수정할 수 있어야 한다. 언급하지 않은 값은 유지하고 변경 전후 확인 후 저장한다. 시작 시각만 바꾸면 기존 소요시간을 유지한다. (Notion CHAT-10)
- **FR-CHAT-011**: 제목·위치·메모와 날짜·시간대·카드 종류·소요시간·마감일·반복 조건으로 검색해야 한다. 명시한 필수 조건을 적용하고 정확한 텍스트 결과가 없을 때만 유사 결과를 안내한다. 기간 미언급 시 과거 3개월부터 미래 3개월을 검색한다. (Notion CHAT-11)
- **FR-CHAT-012**: 저장된 일정에 대한 지시어는 최근 언급된 10개 일정에서 먼저 찾아야 한다. 명확하지 않으면 후보를 보여주고, 언급된 일정이 없으면 질문한다. 수정·삭제는 확인 후 실행한다. (Notion CHAT-12)
- **FR-CHAT-013**: 조건이 포함된 요청은 MVP에서 조건 조회 1개와 실행 1개로 분리해야 한다. 조회 결과를 먼저 보여주고 조건의 참·거짓과 실행 여부는 사용자가 판단한다. 다른 요청과 섞이면 나누어 요청하도록 안내한다. (Notion CHAT-13)
- **FR-CHAT-014**: 일정 삭제는 대상을 찾고 반복 범위를 선택한 뒤 삭제 확인을 받아야 한다. 대상이 없거나 사용자가 취소하면 삭제하지 않는다. (Notion CHAT-14)
- **FR-CHAT-015**: 반복 일정 수정·삭제 시 이 일정만·이후 일정 전부·전체를 항상 질문해야 한다. 범위는 칩으로 선택하고 선택한 범위를 확인 카드에 표시한다. (Notion CHAT-15)
- **FR-CHAT-016**: 핀카드와 큐카드를 변환하기 전에 변경 전후를 보여주고 확인받아야 한다. 핀에서 큐로 바꾸면 종료 날짜를 마감일로, 일시 차이를 소요시간으로 사용하고 반복 해제를 안내한다. 큐에서 핀으로 바꾸면 시작 일시와 기존 소요시간으로 종료를 정한다. (Notion CHAT-16)
- **FR-CHAT-017**: 생성·수정·삭제·변환은 사용자 확인 후 실행해야 한다. 단건 확인 카드에서 수정하면 같은 카드가 편집 모드로 바뀌며 완료·취소로 돌아간다. 말로 값을 바꾸거나 확인할 수 있다. 실행·취소 결과는 같은 카드에 표시하고 완료 카드에는 실행 버튼을 두지 않는다. (Notion CHAT-17)

### 일시 및 확인 규칙

- **FR-CHAT-018**: 핀카드에서 시각만 말하면 24시간제로 해석하고 시간대와 함께 말하면 해당 시간대에 맞춘다. 시간대만 말하면 새벽 00시, 아침 09시, 오후 12시, 점심 13시, 저녁 18시, 밤 21시를 사용한다.
- **FR-CHAT-019**: 시작값이 없으면 날짜와 문맥에 맞춰 채우고 판단할 수 없으면 해당 날짜의 가까운 정각·30분을 사용한다. 날짜와 시각이 모두 없으면 현재 이후 가까운 정각·30분을 사용한다. 종료가 없으면 소요시간 또는 1시간을 더하고 자정을 넘으면 다음 날짜를 표시한다.
- **FR-CHAT-020**: 확인 카드에는 카드 종류, 제목, 핀카드 시작·종료 또는 큐카드 마감일·소요시간, 위치·메모와 반복 규칙을 표시한다. 위치·메모는 비울 수 있고 필수값은 비울 수 없다.
- **FR-CHAT-021**: 다중 요청에서 조회를 제외한 실행 요청이 하나면 단건 확인을 제공한다. 둘 이상이면 기본으로 모두 선택하고 전체 실행·선택 실행·취소를 제공한다. 선택 실행은 일부만 선택했을 때 활성화한다.
- **FR-CHAT-022**: 검색 조건 중 날짜·마감일·종류·시간대·소요시간·반복은 반드시 일치해야 한다. 제목·위치·메모는 정확한 결과가 없을 때 유사 결과임을 안내한다. 다음·지난 일정 하나를 요청하면 시간상 가장 가까운 결과를 보여준다.
- **FR-CHAT-023**: 조회 결과가 없으면 찾지 못했음을 안내하고 기간을 해석하지 못하면 기간을 다시 묻거나 오늘·이번 주·다음 주를 제시한다.
- **FR-CHAT-024**: 큐카드에 시각 변경을 요청하면 핀카드 변환 여부를 묻는다. 변환 후에도 이전 값과 변경값을 보여준다.
- **FR-CHAT-025**: 수정·삭제 후보가 여러 개이거나 불확실하면 사용자가 카드 또는 말로 선택할 수 있어야 한다. 후보에 없는 일정은 선택할 수 없다.
- **FR-CHAT-026**: 완료·취소된 카드의 실행 요청을 중복 적용하지 않는다.

- 조회 결과는 기본으로 가로 스크롤 카드로 표시한다. 일정과 할 일이 함께 조회되면 두 줄로 나누고, 하나의 종류만 조회되면 해당 종류만 표시한다. 캘린더·타임라인 버튼을 누르면 조회 기간에 해당하는 캘린더·타임라인으로 이동한다. 리스트를 누르면 세로 목록 바텀시트를 열고 바깥을 누르거나 아래로 내려 닫을 수 있다. (Q-099)
- 조회 결과가 6개 이상이면 세로 목록 보기 버튼을 표시한다. (Q-103)
- 가로 스크롤 카드는 최대 50개까지 표시한다. 더 많은 결과는 캘린더·타임라인 버튼으로 이동해 확인한다. (Q-100)
- 대화 기록 보관 기간은 [NEEDS CLARIFICATION: Q-101 대화 기록 보관 기간].

### Key Entities

- 핀카드·큐카드의 공통 규칙은 004-card를 따른다.
- 대화 세션은 최근 대화, 진행 중인 질문·확인, 보류 요청과 최근 언급된 일정 맥락을 포함한다. 회원당 진행 중인 세션은 하나다.

## UI Notes *(디자인 소유)*

[AI 채팅 탭](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6355-64244)과 아래 섹션을 참고한다. 섹션에는 여러 상태가 포함될 수 있어 개별 프레임의 승인 여부는 디자인 리뷰에서 확인한다.

| 기능 | 출처 | 디자인 |
|---|---|---|
| CHAT-1 · 보류·재개 | [Notion](https://app.notion.com/p/d80e0b927e7583778a23013843dc0c2d) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-4411) |
| CHAT-2 · 핀카드 생성 | [Notion](https://app.notion.com/p/e3be0b927e758257a63e816f537ae70f) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=5692-46083) |
| CHAT-3 · 대화 복원 | [Notion](https://app.notion.com/p/d6be0b927e75829ea6728194d642ad7b) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-4335) |
| CHAT-4 · 기간 조회 | [Notion](https://app.notion.com/p/806e0b927e7583e69e220155936696fa) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=5781-59697) |
| CHAT-5 · 반복 일정 생성 | [Notion](https://app.notion.com/p/aafe0b927e758296baf601fd4b759070) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6447-93646) |
| CHAT-6 · 범위 밖 요청 안내 | [Notion](https://app.notion.com/p/8f3e0b927e7582ae947e016f4e30daea) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-4259) |
| CHAT-7 · 큐카드 생성 | [Notion](https://app.notion.com/p/8a2e0b927e75821080e701371febb1a8) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-3550) |
| CHAT-8 · 다중 요청 | [Notion](https://app.notion.com/p/a59e0b927e758210b21381444106a919) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-3854) |
| CHAT-9 · 대상 일정 선택 | [Notion](https://app.notion.com/p/a02e0b927e758370ae3601fa310cc24c) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-3989) |
| CHAT-10 · 일정 수정 | [Notion](https://app.notion.com/p/d79e0b927e758255a54a81fb6b57abb1) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-3930) |
| CHAT-11 · 조건 검색 | [Notion](https://app.notion.com/p/bb5e0b927e7582c99d30014fa5928a25) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-3626) |
| CHAT-12 · 이전 일정 참조 | [Notion](https://app.notion.com/p/9a9e0b927e75820097cd0116b1821624) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-3702) |
| CHAT-13 · 조건 포함 요청 | [Notion](https://app.notion.com/p/278e0b927e758345b5fa814a48a9b31d) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-3778) |
| CHAT-14 · 일정 삭제 | [Notion](https://app.notion.com/p/440e0b927e7582489ebd0125d1e4d416) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-4065) |
| CHAT-15 · 반복 범위 선택 | [Notion](https://app.notion.com/p/a1be0b927e7582fca13881dcd71f8eb9) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-4124) |
| CHAT-16 · 카드 변환 | [Notion](https://app.notion.com/p/61de0b927e7583f1b088814963138d8d) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-4200) |
| CHAT-17 · 확인 및 수정 | [Notion](https://app.notion.com/p/e75e0b927e7583df871581dbefc34647) | [Figma 섹션](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6180-4487) |

확인 카드는 같은 위치에서 편집·완료·취소 상태로 바뀐다. 생성은 등록·수정·취소, 변경은 변경·수정·취소, 삭제는 삭제·취소를 제공한다.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-CHAT-001**: 생성·수정·삭제·변환 시 사용자 확인 없이 저장되는 사례가 0건이다.
- **SC-CHAT-002**: 한 메시지의 실행 요청이 최대 5개일 때 선택한 요청만 반영되고 실패 시 해당 실행 전체가 취소된다.
- **SC-CHAT-003**: 유효한 대화 재진입 시 마지막 질문 또는 확인 카드를 이어서 사용할 수 있다.

## Assumptions

- MVP 범위는 자연어 일정·할 일 생성·조회·수정·삭제 및 관련 대화 흐름이다. Task → Action 변환은 제외한다.
- 대화 보관 기간은 Q-101에서 리뷰한다. 추천·재조정은 기존 007 명세를 참조한다.

## Changelog

- 2026-12-24: 챗봇 큐카드 생성 시 미언급 마감일과 소요시간의 기본값을 확정했다. (Q-102)

- 2026-12-24: 조회 이동 버튼, 6개 이상 목록 보기, 가로 카드 최대 50개를 확정했다. (Q-099, Q-100, Q-103)

- 2026-12-24: 기간 조회 Figma의 가로 카드, 종류별 줄 구분, 세로 목록 바텀시트와 보기 이동 버튼을 반영했다. (Q-099, Q-103)

- 2026-12-23: Notion CHAT-1~17을 초안으로 이관하고 Figma 섹션을 연결했다. (#108)
