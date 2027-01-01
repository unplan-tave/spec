# 화면 맵 (Screen Map)

> 원본 시트의 `화면 ID` 열이 비어 있어 이번 이관 때 새로 부여했다. Figma 프레임 이름은 `[화면 ID] 화면명` 으로 맞춘다.
> `유형`: Full = 전체 화면, BS = 바텀시트, Modal, Toast
> `하단 탭`: 표시 / 숨김. 전체 화면 카드 추가·편집 페이지는 숨김 (Q-002 결정)

| 화면 ID | 화면명 | 유형 | 하단 탭 | spec | Figma |
|---|---|---|---|---|---|
| **인증** | | | | | |
| `AUTH-SPLASH` | 스플래시 | Full | 숨김 | 001 | |
| `AUTH-LOGIN` | 소셜 로그인 | Full | 숨김 | 001 | |
| `AUTH-TERMS` | 약관 선택 | BS | 숨김 | 001 | |
| `AUTH-TERMS-SERVICE` | 서비스 이용약관 | BS | 숨김 | 001 | |
| `AUTH-TERMS-PRIVACY` | 개인정보 수집 및 이용약관 | BS | 숨김 | 001 | |
| `AUTH-DONE` | 로그인 완료 | Full | 숨김 | 001 | |
| **온보딩** | | | | | |
| `ONB-AI-MSG-1` | AI 온보딩 소개 메시지 1 | Full | 숨김 | 002 | |
| `ONB-AI-MSG-2` | AI 온보딩 소개 메시지 2 | Full | 숨김 | 002 | |
| `ONB-RECOVERY` | ~~컨디션 회복 방법~~ (2026-11-30, #104 제거) | Full | 숨김 | 002 | |
| `ONB-SLEEP-ZONE` | ~~수면 시간별 컨디션~~ (2026-11-30, #104 제거) | Full | 숨김 | 002 | |
| `ONB-ACTIVITY` | ~~하루 활동 패턴~~ (2026-11-30, #104 제거) | Full | 숨김 | 002 | |
| `ONB-TRANSPORT` | ~~선호 이동방식~~ (2026-11-30, #104 제거) | Full | 숨김 | 002 | |
| `ONB-SLEEP-WAKE` | 취침·기상 시각 입력 | Full | 숨김 | 002 | |
| `ONB-CALENDAR-IMPORT` | 기존 일정 관리 앱 선택 | Full | 숨김 | 002 | |
| `ONB-CALENDAR-CONTINUE` | 데이터 계속 불러오기 선택 | Full | 숨김 | 002 | |
| `ONB-AI-TUTORIAL` | AI 채팅 일정 생성 튜토리얼 | Full | 숨김 | 002 | |
| **홈** | | | | | |
| `HOME` | 홈 대시보드 | Full | 표시 | 001, 002, 003 | [프레임](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6444-76791) · [날짜별 메모](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/Unplan?node-id=6445-81571) · [날짜 변경](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/Unplan?node-id=6646-84969) |
| `HOME-EXTEND` | 종료 시간 연장 | BS | 숨김 | 003 | [기본](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/Unplan?node-id=6624-107814) · [겹침](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/Unplan?node-id=6624-108542) |
| `HOME-REC-EDIT` | 오늘 할 일 추천 수정 | Modal | 숨김 | 003 | [수정](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/Unplan?node-id=6450-96023) · [시간 오류](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/Unplan?node-id=6450-97486) |
| `HOME-SEARCH` | 홈 검색 | Full | 숨김 | 003 | [최근 검색어](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/Unplan?node-id=6634-65704) · [빈 상태](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/Unplan?node-id=6634-65726) · [결과](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/Unplan?node-id=6634-65738) |
| **일정** | | | | | |
| `PIN` | 일정 탭 (일간/주간/월간) | Full | 표시 | 003 | [프레임](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=5826-55622) |
| `HOME-EMPTY` | 일정 탭 초기 상태 | Full | 표시 | 003 | |
| `HOME-NOTI-PERMISSION` | 알림 허용 안내 | Modal | ⚠️ | 003 | |
| `HOME-DATE-PICKER` | 날짜 선택 달력 | BS | ⚠️ | 003 | |
| `HOME-MEMO` | 날짜별 메모 | BS | ⚠️ | 003 | |
| `NOTI-LIST` | 알림 페이지 | Full | 숨김 | 008 | [전체](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/Unplan?node-id=6450-98805) · [읽지 않음](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/Unplan?node-id=6432-71753) · [묶음 펼침](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/Unplan?node-id=6611-106254) |
| **할 일** | | | | | |
| `QUEUE` | 할 일 탭 (전체 보기·우선순위 매트릭스·개인 태그별 보기) | Full | 표시 | 005 | [프레임](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=5795-54414) |
| `CARD-SEARCH` | 할 일 검색 | Full | ⚠️ | 005 | |
| `CARD-DETAIL-PIN` | 일정 상세 | Full | ⚠️ | 004 | |
| `CARD-DETAIL-QUEUE` | 할 일 상세 | Full | ⚠️ | 004 | |
| `CARD-REC-TIME` | 할 일 추천 시간 확인 | BS | ⚠️ | 004 | |
| `CARD-CONVERT` | 일정 전환 확인 | BS | ⚠️ | 004 | |
| `CARD-CONVERT-MANUAL` | 마감일·소요시간 입력 (전환용) | BS | ⚠️ | 004 | |
| **항목 추가·편집** | | | | | |
| `EDIT-CARD` | 일정·할 일 추가·편집 | Full | 숨김 | 004 | |
| `EDIT-TAG` | 개인 태그 바텀시트 | BS | 숨김 | 004 | |
| `EDIT-DATETIME` | 날짜/시간 바텀시트 | BS | 숨김 | 004 | |
| `EDIT-TIME-UNSET` | 시간 미설정 일정 확인 | Modal | 숨김 | 004 | |
| `EDIT-LOCATION` | 위치 바텀시트 | BS | 숨김 | 004 | |
| `EDIT-DEADLINE` | 마감일/소요시간 바텀시트 | BS | 숨김 | 004 | |
| **리포트** | | | | | |
| `COND-MAIN` | 리포트 대시보드 | Full | 표시 | 006 | |
| `COND-HISTORY` | 컨디션·수면 기록 내역 (체력/집중력, 수면 탭) | Full | ⚠️ | 006 | |
| `COND-ENERGY` | 에너지 측정 | Full | ⚠️ | 006 | |
| `COND-SLEEP-INPUT` | 수면 측정 | Full | ⚠️ | 006 | |
| **AI** | | | | | |
| `COND-REC` | 할 일 추천 (AI 진입 방식 Q-093) | BS | ⚠️ | 007 | |
| `AI-CHAT` | AI 채팅 탭 (오늘 일정 현황 · 주요 기능 프롬프트) | Full | 표시 | 003, 010 | [프레임](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/TAVE--Unplan-?node-id=6355-64244) |
| `AI-CHAT-NEW` | AI 채팅 새 대화 | Full | 숨김 | 003 | [일정 선택 상태](https://www.figma.com/design/jMT5EeslV5aJqUZ3hPXvzu/Unplan?node-id=6447-93153) |
| **설정** | | | | | |
| `SET-MAIN` | 설정 메인 | Full | 표시 | 009 | |
| `SET-ACCOUNT` | 계정 정보 수정 | Full | ⚠️ | 009 | |
| `SET-PERSONAL-*` | 추천 개인화 하위 화면들 | Full | ⚠️ | 009 | |

홈 대시보드에서는 하단 탭을 표시한다. 홈 자체는 탭 목록에서 제외한다. 다른 탭에서 홈으로 돌아가는 방식은 [NEEDS CLARIFICATION: Q-098 홈 복귀 방식].

`AI-CHAT-NEW`는 대상 없이 시작하거나 일정 또는 할 일이 선택된 상태로 시작할 수 있다. Figma 프레임을 나눌 때는 `[AI-CHAT-NEW] AI 채팅 새 대화 · 일정 선택`, `[AI-CHAT-NEW] AI 채팅 새 대화 · 할 일 선택`으로 표기한다.

## 화면 이동 그래프 (요약)

```mermaid
flowchart LR
  AUTH-SPLASH -->|로그인 필요| AUTH-LOGIN
  AUTH-SPLASH -->|로그인됨 + 온보딩 완료| HOME
  AUTH-LOGIN --> AUTH-DONE
  AUTH-DONE -->|온보딩 미완료| ONB-AI-MSG-1
  AUTH-DONE -->|온보딩 완료| HOME
  ONB-AI-MSG-1 -->|다음 버튼| ONB-AI-MSG-2
  ONB-AI-MSG-2 --> ONB-SLEEP-WAKE --> ONB-CALENDAR-IMPORT -->|서비스 선택 시| ONB-CALENDAR-CONTINUE --> ONB-AI-TUTORIAL
  ONB-CALENDAR-IMPORT -.->|서비스 미선택| ONB-AI-TUTORIAL
  ONB-AI-TUTORIAL -->|온보딩 완료| HOME
  HOME-EMPTY -.->|최초 1회| HOME-NOTI-PERMISSION
  탭 내비게이션 --> PIN & QUEUE & AI-CHAT & COND-MAIN & SET-MAIN
  PIN -->|추가 버튼 · 기본 종류=일정| EDIT-CARD
  QUEUE -->|추가 버튼 · 기본 종류=할 일| EDIT-CARD
  HOME -->|날짜별 메모| HOME-MEMO
  HOME -->|시간 연장| HOME-EXTEND
  HOME -->|추천 수정| HOME-REC-EDIT
  HOME -->|돋보기| HOME-SEARCH
  HOME -->|알림 아이콘| NOTI-LIST
  HOME -->|현재 일정 로고| AI-CHAT-NEW
  HOME -->|일정 수정| CARD-DETAIL-PIN
  HOME-EMPTY -->|일정 추가 유도 카드| EDIT-CARD
  EDIT-CARD -->|완료| CARD-DETAIL-PIN
  QUEUE --> CARD-DETAIL-PIN & CARD-DETAIL-QUEUE
  CARD-DETAIL-QUEUE --> CARD-REC-TIME --> CARD-CONVERT --> CARD-DETAIL-PIN
  COND-MAIN --> COND-HISTORY
  AI-CHAT -->|새 대화 버튼| AI-CHAT-NEW
  AI-CHAT --> COND-REC (Q-093)
  COND-HISTORY --> COND-ENERGY & COND-SLEEP-INPUT
  NOTI-LIST -->|일정 알림| CARD-DETAIL-PIN
  NOTI-LIST -->|할 일 사전 안내·마감| CARD-DETAIL-QUEUE
  NOTI-LIST -->|하루 마무리·오늘 일간 보기| COND-MAIN
  NOTI-LIST -->|추천 일정| HOME[홈 대시보드 · 오늘 할 일 추천]
```
