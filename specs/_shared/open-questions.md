# 결정이 필요한 질문 (Open Questions)

> 원본 시트를 이관하면서 발견한 **모순**(같은 내용을 다르게 정의)과 **빈틈**(정의 없음).
> 각 spec의 `[NEEDS CLARIFICATION: Q-###]`은 여기 ID를 가리킨다.
>
> **처리 방법**: 질문 1개 = GitHub Issue 1개 (`clarification` 라벨, ID를 누르면 이슈로 이동). 결정되면
> ① 이 표의 `결정` 열을 채우고 ② 관련 spec의 표시를 실제 요구사항으로 바꾸고 ③ Issue를 닫는다.
>
> 유형: 🔴 모순 / 🟡 빈틈 / ⚖️ 법무·정책 검토
> 담당: 기획 / 디자인 / BE / FE (결정 책임자)

## 🔴 모순 (구현자마다 다르게 만들 위험)

| ID | 질문 | 근거 | 선택지 | 담당 | 결정 |
|---|---|---|---|---|---|
| [Q-001](https://github.com/unplan-tave/spec/issues/1) | GNB의 일정 추가 버튼이 사라지고 각 탭의 추가 버튼이 해당 탭 기본 종류로 카드 추가 페이지를 여는 것으로 결정 | 2차 기획 결정 (#1) | 각 탭에서 `EDIT-CARD`를 연다. 일정 탭 기본값은 일정, 할 일 탭 기본값은 할 일. | 기획 | 각 탭의 추가 버튼에서 전체 화면 카드 추가 페이지를 연다. AI 채팅으로 생성하는 방식은 별도 진입점으로 둔다. |
| [Q-002](https://github.com/unplan-tave/spec/issues/2) | 기존 일정 추가 페이지는 바텀시트가 아닌 전체 화면이며 각 탭의 추가 버튼에서 진입 | 2차 기획 결정 (#2) | 카드 추가 페이지는 하단 탭을 숨긴다. 기존 바텀시트 진입은 제거한다. | 기획·디자인 | 전체 화면 `EDIT-CARD`로 진입한다. 페이지 안에서 종류를 바꿀 수 있고, 진입한 탭에 따라 초기 종류를 설정한다. |
| [Q-003](https://github.com/unplan-tave/spec/issues/3) | 카드 편집 취소 시 편집 화면을 열기 전 화면으로 돌아가며 수정 내용을 저장하지 않음 | 2차 기획 결정 (#3) | 진입 직전 화면으로 복귀 | 기획 | 취소하면 이전 화면으로 돌아간다. |
| [Q-004](https://github.com/unplan-tave/spec/issues/4) | 진행도 표기는 시작 전 / 진행중 / 완료로 통일 | 2차 기획 결정 (#4) | 앱 표기: 시작 전, 진행중, 완료 | 기획 | 코드 `not_started` / `in_progress` / `done`을 각각 시작 전 / 진행중 / 완료로 표시한다. |
| [Q-005](https://github.com/unplan-tave/spec/issues/5) | 시작 시각 전인 핀 카드의 진행도를 바꿀 수 있는가? 시각이 지나면 자동으로 바뀌는가? | 초기명세 "upcoming pin card: 진행 상태 선택 불가" ↔ R152 제약 없음 | A. 언제나 변경 가능 / B. 시작 후에만 / C. 자동 전환 + 수동 변경 | 기획 | |
| [Q-006](https://github.com/unplan-tave/spec/issues/6) | 날짜만 있고 시각이 없는 핀 카드를 저장할 수 있는가? | R215 "이대로 저장하기" ↔ R183·R239·R255 시작·종료 시각 필수 | A. 허용 (시각 미정 핀 카드: 타임라인 표시 방식 정의 필요) / B. 불허 ("이대로 저장하기" 삭제) | 기획 | |
| [Q-007](https://github.com/unplan-tave/spec/issues/7) | Weekly View는 기준 날짜가 포함된 주를 표시하고 주의 시작 요일은 월요일로 결정 | 2차 기획 결정 (#7) | 선택 날짜가 기본값이며 최초 선택 날짜는 오늘이다. | 기획 | 선택 날짜가 포함된 주를 월요일부터 7일간 표시한다. |
| [Q-008](https://github.com/unplan-tave/spec/issues/8) | 일정 탭과 리포트 탭 모두 보기 모드 버튼을 제공하고, Daily→Weekly→Monthly→Daily 순환으로 통일한다. | 2차 기획 결정 (#8) | D-W-M 반복 순환 | 기획·디자인 | 일정·리포트 탭의 보기 모드 버튼은 같은 순서로 순환한다. |
| [Q-009](https://github.com/unplan-tave/spec/issues/9) | 보기 모드를 저장했다가 다음 진입 때 복원하는가? | 초기명세 "보기 모드 저장" ↔ 현재 명세 언급 없음 | A. 앱 재시작해도 유지 / B. 항상 Daily | 기획 | |
| [Q-010](https://github.com/unplan-tave/spec/issues/10) | 온보딩은 환영·앱 소개 후 취침·기상 시각 입력, 기존 일정 서비스 선택/계속 불러오기 선택, AI 채팅 일정 생성 튜토리얼 순서로 진행한다. 튜토리얼 완료 후 AI 탭의 오늘 일정 현황 화면으로 이동한다. | 2차 기획 결정 (#10) | 기존 개인화 설정 단계와의 결합 위치는 Q-095에 남긴다. | 기획 | 취침·기상 → 서비스 선택 및 계속 불러오기 여부 → AI 채팅 일정 생성 튜토리얼 → AI 탭 오늘 일정 현황 |
| [Q-011](https://github.com/unplan-tave/spec/issues/11) | 온보딩 완료 플래그로 진입 여부를 판정하며, 카드 데이터 유무는 기준으로 삼지 않는다. | R19 및 2차 기획 결정 (#11) | 계정에 저장된 온보딩 완료 여부를 확인한다. | 기획·BE | 온보딩 완료 여부 플래그를 유일한 판정 기준으로 사용한다. |
| [Q-013](https://github.com/unplan-tave/spec/issues/12) | 컨디션 회복 방법 항목 이름과 순서는? | 온보딩 R27 "가벼운 산책, 음식/간식" ↔ 설정 IA "산책, 간식". R284 "설정된 순서대로 표시"인데 순서 지정 UI 없음 | 이름 통일 + 순서 규칙(선택 순서/고정 순서) | 기획 | |
| [Q-015](https://github.com/unplan-tave/spec/issues/13) | 밤샘 유형의 총 수면 시간 입력·표시 규칙은 무엇인가? | R331 총 수면 시간 필수 ↔ R314 목록 표기 미정 | 제안: 미정 | 기획 | 낮잠과 밤샘은 동시에 설정할 수 없다. |
| [Q-021](https://github.com/unplan-tave/spec/issues/14) | 일정·할 일 카드에는 컨디션 태그를 사용하지 않으며 제목 자동 분류도 제공하지 않음 | 2차 기획 결정 (#14) | 해당 기능 없음 | 기획 | 카드 컨디션 태그를 사용하지 않는다. |
| [Q-051](https://github.com/unplan-tave/spec/issues/15) | 카드 컨디션 태그를 사용하지 않으므로 표시 순서는 없음 | Q-021 결정 (#14) | 해당 기능 없음 | 디자인 | 카드 컨디션 태그를 사용하지 않는다. |
| [Q-067](https://github.com/unplan-tave/spec/issues/16) | 완료 버튼을 누르면 누락 항목을 안내하고 강조하며 저장하지 않는다. 버튼은 필수값 누락 중에도 누를 수 있다. | R255~R260 및 2차 기획 결정 (#16) | B. 항상 활성 + 누르면 안내 | 기획·디자인 | 완료 버튼을 누르면 누락 필수값을 토스트와 강조 표시로 안내한다. |

## 🟡 빈틈 (정의 없음)

### 인증·계정

| ID | 질문 | 근거 | 담당 | 결정 |
|---|---|---|---|---|
| [Q-012](https://github.com/unplan-tave/spec/issues/17) | 뒤로가기를 허용하며 이동해도 설정한 값은 유지한다. 앱을 종료하면 진행 과정은 지우고 다시 시작 시 첫 화면으로 이동한다. | 2차 기획 결정 (#17) | 뒤로 가기 허용, 입력 유지. 앱 종료 후 진행 과정 초기화 | 기획 | 뒤로가기는 입력값을 보존하고, 앱 종료 후에는 처음부터 시작한다. |
| [Q-037](https://github.com/unplan-tave/spec/issues/18) | 설정 > 내 계정: 닉네임 규칙(기본값 출처, 글자 수, 중복), 로그아웃 후 이동, 계정 삭제(확인 절차, 데이터 파기 범위, Apple 로그인 토큰 철회) | R335~R338 IA만 존재 | 기획·BE | |
| [Q-039](https://github.com/unplan-tave/spec/issues/19) | 한 Unplan 계정에 서로 다른 소셜 계정을 연결할 수 있는가? 같은 이메일의 다른 소셜 로그인을 어떻게 처리하는가? | IA R3~R5, R336 | 기획·BE | 각 소셜 계정은 하나의 Unplan 계정에만 연결된다. 한 Unplan 계정에 여러 소셜 계정을 연결하는 정책은 미정이다. |
| [Q-040](https://github.com/unplan-tave/spec/issues/20) | 컨디션 기록과 무관하게 일정·할 일 카드 데이터가 없으면 초기 홈 상태 표시 | R59 및 2차 기획 결정 (#20) | 카드 데이터 유무 | 기획 | 카드 데이터가 없는 경우 초기 상태를 표시하며 컨디션 기록은 판정에 사용하지 않는다. |

### 홈·캘린더

| ID | 질문 | 근거 | 담당 | 결정 |
|---|---|---|---|---|
| [Q-033](https://github.com/unplan-tave/spec/issues/21) | Weekly/Monthly View에 무엇을 표시하는가? 큐 카드도 표시하는가? 한 칸에 몇 개까지? | R82·R83 "일정 표시"만 | 기획·디자인 | |
| [Q-034](https://github.com/unplan-tave/spec/issues/22) | 날짜별 메모 최대 개수, 표시 순서 기준(작성순?) | R91~R103 | 기획 | |
| [Q-042](https://github.com/unplan-tave/spec/issues/23) | 일정·수면·리포트 계산에 사용할 기준 시간대(타임존)는 무엇인가? | R216 다음 날 종료 일정 | 기획·BE | 자정을 넘기는 일정은 Daily View에서 자정 전·후 구간 모두 표시한다. 기준 시간대는 미정이다. |
| [Q-044](https://github.com/unplan-tave/spec/issues/24) | Daily View 타임라인은 시간 비례 방식으로 표시 | 2차 기획 결정 (#24) | 시간대 축을 시간 비례로 표시한다. | 기획·디자인 | 시간 흐름에 비례해 타임라인을 표시한다. |

### 카드

| ID | 질문 | 근거 | 담당 | 결정 |
|---|---|---|---|---|
| [Q-022](https://github.com/unplan-tave/spec/issues/25) | 서로 실행 시간이 겹치는 일정은 금지하되, 한 일정이 끝나고 다음 일정이 바로 시작하는 경계는 허용. 추천 일정도 버퍼 시간을 반영해 같은 기준 적용 | R218 및 2차 기획 결정 (#25) | 일정 실행 시간은 겹칠 수 없지만 경계가 맞닿는 것은 허용한다. 추천 시간은 버퍼 시간을 포함한다. | 기획 | 끝 시각과 다음 시작 시각이 같은 경우 허용한다. 추천 계산은 버퍼 시간을 포함한다. |
| [Q-023](https://github.com/unplan-tave/spec/issues/26) | 시작·종료 시각이 같아도 허용하며, 기간 일정은 최대 3년이고 과거 날짜도 등록 가능 | 2차 기획 결정 (#26) | 시작 시각 = 종료 시각 허용 / 기간 최대 3년 / 과거 날짜 허용 | 기획 | 동일 시각과 과거 날짜 등록을 허용하고 기간의 최대 길이는 3년이다. |
| [Q-024](https://github.com/unplan-tave/spec/issues/27) | 달력에서 시작일·종료일을 고른 상태에서 세 번째 날짜를 누르면? | R206~R208 | 기획·디자인 | |
| [Q-025](https://github.com/unplan-tave/spec/issues/28) | 큐→핀 전환의 "직접 시간 설정"은 마감일·소요시간만 받는다. 핀 카드의 시작·종료 시각은 어떻게 정하는가? | R162~R167 | 기획 | |
| [Q-026](https://github.com/unplan-tave/spec/issues/29) | "추천 시간 선택이 필요한 경우"는 언제인가? | R159 | 기획 | |
| [Q-027](https://github.com/unplan-tave/spec/issues/30) | "기존 큐 카드 유지하기" 체크 시: 큐 카드는 그대로 남아 계속 추천되는가? 둘 사이에 연결이 있는가? | R275, R279 | 기획 | |
| [Q-028](https://github.com/unplan-tave/spec/issues/31) | 기존 카드 **수정** 흐름: 편집 화면 기본값, 카드 종류(핀↔큐) 변경 가능 여부, 완료 후 이동 | R147은 진입만 정의. 등록 흐름만 상세 | 기획 | |
| [Q-029](https://github.com/unplan-tave/spec/issues/32) | 카드 **삭제**: 확인 모달 여부, 삭제 후 이동, 되돌리기 | R153 버튼 표시만 | 기획·디자인 | |
| [Q-030](https://github.com/unplan-tave/spec/issues/33) | 핀 카드의 **반복**과 **알림**은 이번 범위인가? | IA R38·R40, 초기명세 "반복 여부" | 기획 | |
| [Q-031](https://github.com/unplan-tave/spec/issues/34) | 개인 태그 이름 수정·삭제 기능이 있는가? 삭제하면 카드에서도 빠지는가? 같은 이름 중복은? | R199 생성만 | 기획 | |
| [Q-032](https://github.com/unplan-tave/spec/issues/35) | 카드 목록: 같은 월 안의 정렬, 검색 대소문자/공백 처리, 최근 검색어 최대 개수·저장 위치(기기/계정) | R125~R139, R225 | 기획·BE | |
| [Q-045](https://github.com/unplan-tave/spec/issues/36) | 추천 제외 "당일"의 경계는 자정인가? | R174 | 기획 | |
| [Q-046](https://github.com/unplan-tave/spec/issues/37) | 큐 카드 마감일을 과거로 고를 수 있는가? 마감이 지난 큐 카드는 어떻게 보이는가(D+N)? | R243~R245 | 기획 | |
| [Q-047](https://github.com/unplan-tave/spec/issues/38) | 소요 시간 최대값은? 0시간 0분으로 완료하면 유효한가? | R246~R247 | 기획 | |
| [Q-050](https://github.com/unplan-tave/spec/issues/39) | 카드 목록에서 개인 태그 "글자 수에 따라 1~2개" 표시 기준 | R140, R141 | 디자인 | |
| [Q-054](https://github.com/unplan-tave/spec/issues/40) | 일정 제목 최대 글자 수 | R184 | 기획 | |
| [Q-057](https://github.com/unplan-tave/spec/issues/41) | 위치는 장소 검색 API 결과(좌표 포함)인가, 입력한 문자열 그대로인가? 검색 결과 목록이 있는가? | R224~R230 (검색어를 그대로 위치로 저장) | 기획·BE | |
| [Q-058](https://github.com/unplan-tave/spec/issues/42) | 큐→핀 전환 시 같은 카드(ID 유지)인가, 새 카드인가? | R167 | BE | |

### 컨디션·수면

| ID | 질문 | 근거 | 담당 | 결정 |
|---|---|---|---|---|
| [Q-014](https://github.com/unplan-tave/spec/issues/43) | 회복 방법 직접 입력은 최대 20자이며, 빈 값이면 입력 항목 추가를 취소한다. | 2차 기획 결정 (#43) | 최대 20자, 빈 값은 입력 취소 | 기획 | 빈 값은 저장하지 않고 직접 입력을 취소한다. |
| [Q-016](https://github.com/unplan-tave/spec/issues/44) | 총 수면 시간을 직접 고치면 점수 계산에는 어느 값을 쓰는가? 시작·종료 시각을 다시 바꾸면 직접 입력값은? | R330 "별도로 관리" | 기획 | |
| [Q-017](https://github.com/unplan-tave/spec/issues/45) | 수면 기록끼리는 시간이 겹칠 수 없고 미래 시각으로 기록할 수 없다. | 2차 기획 결정 (#45) | 시간 중복 금지, 미래 기록 금지 | 기획 | 겹치는 기록과 미래 시각 기록을 허용하지 않는다. |
| [Q-048](https://github.com/unplan-tave/spec/issues/46) | 컨디션 기록 내역의 "편집 모드"(R290)는 무엇을 하는가? 마커 선택 후 수정/삭제(R298)와 어떻게 다른가? | R290 | 기획 | |
| [Q-049](https://github.com/unplan-tave/spec/issues/47) | Body/Mind 사분면 값의 범위와 단위(예: -5~+5, 정수?) | R303 | 기획·BE | |
| [Q-056](https://github.com/unplan-tave/spec/issues/48) | 목표 수면 시간 설정 단위·범위 | R36 | 기획 | |

### 추천

| ID | 질문 | 근거 | 담당 | 결정 |
|---|---|---|---|---|
| [Q-018](https://github.com/unplan-tave/spec/issues/49) | 컨디션 점수 산정, 컨디션 멘트 로직 (Notion "추천 로직" 문서) 을 이 레포로 옮긴다 | R104~R108 | 기획 | |
| [Q-019](https://github.com/unplan-tave/spec/issues/50) | 추천 진입점 3곳(일정 추가 바텀시트, 큐 카드 추천 시간, 컨디션 기반 추천)은 같은 로직인가? 집중/졸린 시간·이동 방식은 추천에 어떻게 쓰이는가? | R172, R154, R272, R42~R48 | 기획 | |
| [Q-020](https://github.com/unplan-tave/spec/issues/51) | 최소 빈 시간은 15분이다. 제외할 시간대의 의미·초기값·설정 규칙은 무엇인가? | 설정 IA R342·R343 및 2차 기획 결정 (#51) | 최소 빈 시간 15분 | 기획 | 최소 빈 시간은 15분으로 결정. 제외할 시간대 규칙은 미정이다. |

### 알림

| ID | 질문 | 근거 | 담당 | 결정 |
|---|---|---|---|---|
| [Q-035](https://github.com/unplan-tave/spec/issues/52) | 알림 종류별 발송 조건·시각, 알림 페이지 항목 구성, 읽음 표시, 삭제, 보관 기간, 눌렀을 때 이동 | R64, R111~R116 | 기획 | |
| [Q-036](https://github.com/unplan-tave/spec/issues/53) | OS 권한을 거부한 상태에서 설정의 알림 토글을 켜면? | R72 | 기획 | |

### 공통

| ID | 질문 | 근거 | 담당 | 결정 |
|---|---|---|---|---|
| [Q-041](https://github.com/unplan-tave/spec/issues/54) | 행동 버튼이 있는 토스트도 3초 뒤 사라진다. 사라져도 되는 안내에만 토스트를 사용한다. | 2차 기획 결정 (#54) | 모든 토스트는 3초 후 닫힘 | 디자인 | 안전하게 사라질 수 있는 내용만 토스트로 안내한다. |
| [Q-043](https://github.com/unplan-tave/spec/issues/55) | 오프라인일 때 동작, 여러 기기 동시 사용 시 동기화 | 정의 없음 | 기획·BE | |
| [Q-052](https://github.com/unplan-tave/spec/issues/56) | 바텀시트 바깥 탭 또는 아래로 스와이프해 닫으면 취소와 동일하게 처리한다. | 2차 기획 결정 (#56) | 변경 사항을 버리고 닫음 | 디자인 | 바텀시트 바깥 탭/스와이프 닫기는 취소와 같다. |
| [Q-053](https://github.com/unplan-tave/spec/issues/57) | 글자 수 계산 단위 (이모지 등) | POL-005 | FE·BE | |
| [Q-055](https://github.com/unplan-tave/spec/issues/58) | 조회 실패 시 화면 형태와 재시도 방식 | POL-006 | 디자인 | |

### spec 작성 중 추가로 발견

| ID | 질문 | spec | 담당 | 결정 |
|---|---|---|---|---|
| [Q-059](https://github.com/unplan-tave/spec/issues/59) | 로그인 완료 화면(`AUTH-DONE`)의 문구, 표시 시간, 넘어가는 방식(자동/버튼) | 001 | 기획·디자인 | |
| [Q-060](https://github.com/unplan-tave/spec/issues/60) | 앱 소개 메시지의 건너뛰기 버튼을 제공하는가? | 002 및 2차 기획 결정 (#60) | 앱 소개는 AI 메시지 2개로 제공하고 입력창 위의 다음 버튼으로 진행한다. | 기획·디자인 | 앱 소개 건너뛰기 여부만 미정이다. |
| [Q-061](https://github.com/unplan-tave/spec/issues/61) | 수면 구간 경계값(정확히 3h·6h·9h)은 어느 구간에 속하는가 | 002 | 기획 | |
| [Q-062](https://github.com/unplan-tave/spec/issues/62) | 같은 시간대를 집중·졸림·수면에 중복 지정할 수 있는가? 자정을 넘는 수면 시간대(23~07시) 입력 방식 | 002 | 기획·디자인 | |
| [Q-063](https://github.com/unplan-tave/spec/issues/63) | 이동 방식을 0개 선택한 상태에서 확인 버튼이 활성인가 (건너뛰기와 차이) | 002 | 기획 | |
| [Q-064](https://github.com/unplan-tave/spec/issues/64) | 날짜별 메모 20자 초과 입력은 막고 경고 토스트를 표시한다. | 2차 기획 결정 (#64) | 입력은 20자까지 허용하며 초과 입력 시 경고한다. | 디자인 | 20자 이후 문자는 입력되지 않고 경고 토스트를 표시한다. |
| [Q-065](https://github.com/unplan-tave/spec/issues/65) | 알림 허용 안내 모달을 일반 홈(데이터 있음)에서도 띄우는가 | 003 | 기획 | |
| [Q-066](https://github.com/unplan-tave/spec/issues/66) | Weekly/Monthly에서 컨디션 점수·멘트는 어느 기간을 어떻게 집계하는가, 날짜 버튼은 어떻게 표시하는가 | 003, 006, 007 | 기획 | |
| [Q-068](https://github.com/unplan-tave/spec/issues/67) | 할 일 추천을 수락한 뒤에는 추가된 일정을 보여주는 일정 탭 Daily View로 이동한다. | 2차 기획 결정 (#67) | 추천된 날짜의 일정 탭 Daily View | 기획 | 추천된 일정이 추가된 날짜의 Daily View를 표시한다. |
| [Q-069](https://github.com/unplan-tave/spec/issues/68) | 일정·할 일 종류 전환 시 기존 날짜·시각·마감일 입력을 지우고, 일정에서 할 일로 바꾸면 소요 시간을 시작·종료 시각 차이로 채운다. | 2차 기획 결정 (#68) | 종류 전환 시 날짜·시각·마감일은 삭제한다. 일정에서 할 일로 전환할 때 소요 시간은 시작~종료 시각 차이다. | 기획 | 일정→할 일 전환 시 소요 시간을 시각 차이로 자동 입력하고, 날짜·시각·마감일은 지운다. |
| [Q-070](https://github.com/unplan-tave/spec/issues/69) | 개인 태그 검색 일치 기준은 포함이다. | 2차 기획 결정 (#69) | 검색어가 이름에 포함되면 일치로 본다. | 기획 | 포함 기준으로 검색한다. |
| [Q-071](https://github.com/unplan-tave/spec/issues/70) | 태그 바텀시트에서 컨디션 태그 탭과 개인 태그 탭의 완료/취소가 각 탭에만 적용되는가 | 004 | 기획·디자인 | |
| [Q-072](https://github.com/unplan-tave/spec/issues/71) | 시각 휠 피커의 분 단위 간격 (1분/5분/10분) | 004 | 디자인 | |
| [Q-073](https://github.com/unplan-tave/spec/issues/72) | 큐 카드 상세 화면의 표시 항목, 큐 카드에도 진행도가 있는가 | 004 | 기획 | |
| [Q-074](https://github.com/unplan-tave/spec/issues/73) | 검색 결과에도 필터를 적용할 수 있는가 | 005 | 기획 | |
| [Q-075](https://github.com/unplan-tave/spec/issues/74) | 카드 목록에서 소요 시간 미정 큐 카드 표시 | 005 | 디자인 | |
| [Q-076](https://github.com/unplan-tave/spec/issues/75) | 필터 결합 방식(칩 안 OR, 칩끼리 AND 제안), "전체 카드"와 다른 유형을 같이 고를 때 | 005 | 기획 | |
| [Q-077](https://github.com/unplan-tave/spec/issues/76) | 필터는 세션 종료 전까지 화면 이동 후 돌아와도 유지한다. | 2차 기획 결정 (#76) | 세션 동안 유지 | 기획 | 세션이 끝날 때까지 필터 상태를 유지한다. |
| [Q-078](https://github.com/unplan-tave/spec/issues/77) | 컨디션 메인의 그래프 종류, 축, 집계 단위 | 006 | 기획·디자인 | |
| [Q-079](https://github.com/unplan-tave/spec/issues/78) | 컨디션·수면 기록 삭제 시 확인 절차 | 006 | 디자인 | |
| [Q-080](https://github.com/unplan-tave/spec/issues/79) | 수면 측정 신규 기록의 초기값 | 006 | 기획 | |
| [Q-081](https://github.com/unplan-tave/spec/issues/80) | 소요 시간 미정 할 일도 추천 범위에 포함하지만, 소요 시간이 있는 항목보다 추천 순위를 낮춘다. | 2차 기획 결정 (#80) | 포함, 우선순위 낮춤 | 기획 | 미정 항목도 추천 대상이며 순위를 낮춘다. |
| [Q-082](https://github.com/unplan-tave/spec/issues/81) | 회복 방법을 골라 수락하면 만들어지는 핀 카드의 제목·태그·시간 | 007 | 기획 | |
| [Q-083](https://github.com/unplan-tave/spec/issues/82) | 체크박스 문구는 "할 일로도 남겨두기"이며 기본값은 해제다. | 2차 기획 결정 (#82) | 해제 | 기획 | 체크박스 기본값은 선택되지 않음이다. |
| [Q-084](https://github.com/unplan-tave/spec/issues/83) | 추천 제외는 같은 시간대의 추천에만 적용한다. | 2차 기획 결정 (#83) | 동일 시간대에서만 제외 | 기획 | 다른 시간대의 추천에는 다시 포함할 수 있다. |
| [Q-085](https://github.com/unplan-tave/spec/issues/84) | 제목 → 컨디션 태그 자동 분류 방식 (키워드 규칙 / 외부 AI) | 007 | 기획·BE | |
| [Q-086](https://github.com/unplan-tave/spec/issues/85) | 알림 페이지의 뒤로가기와 완료 버튼이 같은 동작인데 둘 다 둘 것인가 | 008 | 디자인 | |
| [Q-087](https://github.com/unplan-tave/spec/issues/86) | 알림 아이콘에 읽지 않은 알림 배지를 표시한다. | 2차 기획 결정 (#86) | 읽지 않은 알림 수/여부 배지 | 기획·디자인 | 읽지 않은 알림이 있으면 아이콘에 배지를 표시한다. |
| [Q-088](https://github.com/unplan-tave/spec/issues/87) | 수면 시간대 등 방해 금지 시간에 알림을 보내지 않는가 | 008 | 기획 | |
| [Q-089](https://github.com/unplan-tave/spec/issues/88) | 추천 개인화 설정 변경은 추천·점수에 즉시 반영한다. | 2차 기획 결정 (#88) | 즉시 반영 | 기획 | 저장된 설정 변경을 즉시 반영한다. |

## ⚖️ 법무·정책 검토

| ID | 질문 | 근거 | 담당 | 결정 |
|---|---|---|---|---|
| [Q-038](https://github.com/unplan-tave/spec/issues/89) | 로그인 화면의 "약관 동의 간주" 방식이 개인정보 수집·이용 동의 요건(별도·명시적 동의)을 충족하는가? 수면·컨디션 데이터가 민감정보에 해당하는지도 확인 필요 | R12 | 기획 | |


## 2차 기획서 반영 질문 (2026-11-29)

| ID | 질문 | 근거 | 담당 | 결정 |
|---|---|---|---|---|
| [Q-090](https://github.com/unplan-tave/spec/issues/99) | 할 일 중요도·긴급도는 필수인가? 기본값, 입력·수정 방식, 아이젠하워 매트릭스 배치와 목록·매트릭스의 기본 보기·정렬·마감 표시·필터·검색 적용 방식은 무엇인가? | 2차 기획서 및 #96 | 기획·디자인 | |
| [Q-091](https://github.com/unplan-tave/spec/issues/97) | 계획이 틀어졌을 때 오늘 현재 시각 이후 일정을 언제 재조정하고, 자동 적용할지 사용자 확인을 받을지? 재조정과 지금 실행할 할 일 제안의 흐름은 어떻게 연결되는가? | 2차 기획서 및 #96 | 기획·FE·BE | |
| [Q-092](https://github.com/unplan-tave/spec/issues/98) | 일간·주간·월간 리포트의 일정 수행률·지표·AI 인사이트·하루 평가 산식과 데이터 부족 기준은 무엇인가? 체력·집중력의 높음/낮음 판정은 어떻게 하는가? | 2차 기획서 및 #96 | 기획·BE | |
| [Q-093](https://github.com/unplan-tave/spec/issues/100) | AI 채팅 탭의 기능 범위와 로그인·온보딩 완료 후 기본 진입 탭은 무엇인가? | 2차 기획서 및 #96 | 기획·디자인 | |
| [Q-094](https://github.com/unplan-tave/spec/issues/101) | 일정 데이터가 없는 일정 탭 초기 상태의 안내 문구와 구성은 무엇인가? | 2차 기획서 및 #96 | 기획·디자인 | |
| [Q-095](https://github.com/unplan-tave/spec/issues/104) | 온보딩에서 입력하는 취침 시각과 기상 시각은 어떤 기간·기준을 나타내는가? 기본값, 허용 범위, 자정 경과 처리, 입력 필수성, 기존 개인화 단계와의 순서는 무엇인가? | #96 온보딩 변경 | 기획·디자인 | |
| [Q-096](https://github.com/unplan-tave/spec/issues/105) | Google Calendar, Apple Calendar, Apple Reminders를 선택해 일정을 불러올 때 필요한 권한과 실제 불러올 데이터 범위는 무엇인가? '계속 불러오기' 체크의 기본값, 동기화 주기·충돌·해제 동작과 설정에서 관리하는 방법은 무엇인가? | #96 온보딩 변경 | 기획·BE | |
| [Q-097](https://github.com/unplan-tave/spec/issues/103) | AI 채팅 일정 생성 튜토리얼에서 사용자가 완료해야 하는 단계, 생성 결과 저장·수정, 건너뛰기, 완료 조건과 페이지 수는 무엇인가? | #96 온보딩 변경 | 페이지 수는 미정 | 기획·디자인 | 튜토리얼 페이지 수와 완료·건너뛰기 규칙은 미정이다. |
|