# 헷갈리는 UI (ui-comparison)

닮은 UI의 목적과 동작을 같은 상황에서 나란히 보기. 닮은 두 UI 중 무엇을 쓸지 정할 때 봅니다. 항목 56개.

형식: 두 이름, 고르는 기준, 직접 해 볼 장면, 관련 패턴 위치.

## 선택과 컴포넌트

### switch-checkbox — 토글 / 체크박스 (Switch / Checkbox)

- 고르는 기준: 설정을 즉시 반영할 때와 동의·목록 선택 값을 모을 때
- 직접 해 볼 장면: 이벤트 소식 수신을 켜고 저장이 필요한지 확인해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/switch-checkbox
- 관련 패턴: `switch` (selection.md), `checkbox` (selection.md)

### radio-group-checkbox — 라디오 / 체크박스 (Radio Group / Checkbox)

- 고르는 기준: 하나를 고를 때와 여러 항목을 고를 수 있을 때
- 직접 해 볼 장면: 주문서에서 배송 방법은 하나만, 배송 요청은 여러 개를 골라 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/radio-group-checkbox
- 관련 패턴: `radio-group` (selection.md), `checkbox` (selection.md)

### tabs-segmented-control — 탭 / 세그먼트 (Tabs / Segmented Control)

- 고르는 기준: 콘텐츠 패널을 전환할 때와 같은 화면에서 모드나 값을 고를 때
- 직접 해 볼 장면: 받은 알림의 분류를 바꾸거나 읽지 않은 항목만 모아 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/tabs-segmented-control
- 관련 패턴: `tabs` (disclosure.md), `segmented-control` (selection.md)

### modal-dialog-bottom-sheet — 모달 / 바텀시트 (Modal Dialog / Bottom Sheet)

- 고르는 기준: 화면 중앙에서 결정을 받을 때와 화면 아래에서 빠른 행동을 제공할 때
- 직접 해 볼 장면: 배송 알림에 되돌릴 수 없는 삭제를 요청하거나 보관 옵션을 열어 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/modal-dialog-bottom-sheet
- 관련 패턴: `modal-dialog` (overlay.md), `bottom-sheet` (overlay.md)

### chip-badge — 칩 / 배지 (Chip / Badge)

- 고르는 기준: 선택·삭제 가능한 조건이나 속성과 상태·개수를 읽는 표시
- 직접 해 볼 장면: 칩으로 배송 조건을 고르고, 배지로 읽지 않은 알림 수를 확인해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/chip-badge
- 관련 패턴: `badge` (indicator.md)

### spinner-skeleton — 스피너 / 스켈레톤 (Spinner / Skeleton)

- 고르는 기준: 작업 중임을 작게 알릴 때와 콘텐츠 배치가 알려진 영역을 채울 때
- 직접 해 볼 장면: 같은 프로필을 요청하고 기다리는 동안 표시되는 내용을 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/spinner-skeleton
- 관련 패턴: `spinner` (loading.md), `skeleton` (loading.md)

### number-stepper-slider — 수량 스테퍼 / 슬라이더 (Number Stepper / Slider)

- 고르는 기준: 정해진 단위로 정확히 조절할 때와 범위 안의 값을 빠르게 고를 때
- 직접 해 볼 장면: 수량은 하나씩 정확히, 가격 상한은 범위 안에서 빠르게 정해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/number-stepper-slider
- 관련 패턴: `number-stepper` (text-input.md), `slider` (selection.md)

### optimistic-ui-skeleton — 낙관적 UI / 스켈레톤 (Optimistic UI / Skeleton)

- 고르는 기준: 응답을 기다리지 않고 성공 결과를 먼저 반영할 때와 불러오는 동안 화면 뼈대를 먼저 보여 줄 때
- 직접 해 볼 장면: 좋아요 누르기와 목록 불러오기에서 기다리는 체감이 어떻게 다른지 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/optimistic-ui-skeleton
- 관련 패턴: `optimistic-ui` (loading.md), `skeleton` (loading.md)

## 메뉴와 아이콘

### hamburger-kebab — 햄버거 / 케밥 (Hamburger / Kebab)

- 고르는 기준: 전체 탐색 메뉴와 현재 항목의 추가 동작 메뉴
- 직접 해 볼 장면: 서비스 전체 메뉴와 주문 한 건의 추가 동작을 각각 열어 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/hamburger-kebab

### kebab-meatballs — 케밥 / 미트볼 (Kebab / Meatballs)

- 고르는 기준: 같은 추가 동작에 쓰이는 세로·가로 표시. 플랫폼과 배치의 일관성을 봄
- 직접 해 볼 장면: 같은 주문 메뉴를 세로 점과 가로 점으로 열어 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/kebab-meatballs

### share-export — 공유 / 내보내기 (Share / Export)

- 고르는 기준: 다른 사람이나 앱에 전달할 때와 별도 형식의 결과물을 만들 때
- 직접 해 볼 장면: 같은 주문 내역을 누군가에게 보내거나 파일로 만들어 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/share-export

### close-back — 닫기 / 뒤로 (Close / Back)

- 고르는 기준: 떠 있는 창을 종료할 때와 방문했던 탐색 단계로 돌아갈 때
- 직접 해 볼 장면: 떠 있는 창을 닫는 것과 이전 화면으로 돌아가는 것을 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/close-back

### refresh-undo — 새로고침 / 되돌리기 (Refresh / Undo)

- 고르는 기준: 최신 데이터를 다시 가져올 때와 직전 작업을 취소할 때
- 직접 해 볼 장면: 새 내용을 다시 불러오는 것과 방금 한 일을 취소하는 것을 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/refresh-undo
- 관련 패턴: `undo` (feedback.md)

### search-zoom-in — 검색 / 확대 (Search / Zoom In)

- 고르는 기준: 내용을 찾아갈 때와 현재 대상을 더 크게 볼 때
- 직접 해 볼 장면: 돋보기 모양 두 버튼이 무엇을 하는지 눌러 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/search-zoom-in

### filter-sort — 필터 / 정렬 (Filter / Sort)

- 고르는 기준: 결과에 포함될 항목을 바꿀 때와 같은 결과의 순서를 바꿀 때
- 직접 해 볼 장면: 같은 상품 목록에서 보이는 항목을 바꾸거나 순서만 바꿔 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/filter-sort

### edit-compose — 수정 / 새 글 (Edit / Compose)

- 고르는 기준: 기존 항목을 바꿀 때와 새 항목을 작성할 때
- 직접 해 볼 장면: 있는 글을 고치는 것과 새 글을 쓰는 것을 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/edit-compose

## 탐색과 배치

### dropdown-picker — 드롭다운 / 피커 (Dropdown / Picker)

- 고르는 기준: 간단한 옵션을 펼치거나 날짜·시간처럼 전용 선택 UI를 사용할 때
- 직접 해 볼 장면: 간단한 옵션은 펼쳐서, 날짜는 달력에서 골라 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/dropdown-picker

### carousel-horizontal-scroll — 캐러셀 / 가로 스크롤 (Carousel / Horizontal Scroll)

- 고르는 기준: 항목 단위로 넘길 때와 수평으로 이어진 내용을 자유롭게 탐색할 때
- 직접 해 볼 장면: 같은 추천 상품을 한 장씩 넘기거나 옆으로 밀어 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/carousel-horizontal-scroll
- 관련 패턴: `carousel` (card-gallery.md), `horizontal-scroll` (navigation.md)

### top-bar-bottom-tab-bar — 상단 바 / 하단 탭 바 (Top Bar / Bottom Tab Bar)

- 고르는 기준: 화면 제목과 관련 동작을 둘 때와 앱의 주요 목적지를 전환할 때
- 직접 해 볼 장면: 화면 위의 제목 영역과 화면 아래의 주요 메뉴를 써 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/top-bar-bottom-tab-bar
- 관련 패턴: `bottom-tab-bar` (navigation.md)

### pagination-infinite-scroll — 페이지네이션 / 무한 스크롤 (Pagination / Infinite Scroll)

- 고르는 기준: 특정 위치로 다시 갈 필요가 있을 때와 읽는 흐름에서 계속 불러올 때
- 직접 해 볼 장면: 같은 주문 내역을 쪽으로 넘기거나 아래로 이어 불러와 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/pagination-infinite-scroll
- 관련 패턴: `pagination` (navigation.md), `infinite-scroll` (navigation.md)

### floating-action-button-sticky-action-bar — 플로팅 버튼 / 하단 고정 바 (Floating Action Button / Sticky Action Bar)

- 고르는 기준: 주요 동작 하나를 띄울 때와 버튼·요약을 하단 영역에 함께 고정할 때
- 직접 해 볼 장면: 띄운 버튼 하나와 아래에 고정한 가격·구매 영역을 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/floating-action-button-sticky-action-bar
- 관련 패턴: `sticky-action-bar` (layout.md)

### progress-bar-step-indicator — 진행 바 / 단계 표시 (Progress Bar / Step Indicator)

- 고르는 기준: 연속적인 완료 비율을 알릴 때와 이름 있는 단계의 현재 위치를 알릴 때
- 직접 해 볼 장면: 사진 올리기의 진행률과 주문의 현재 단계를 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/progress-bar-step-indicator
- 관련 패턴: `progress-bar` (loading.md)

### accordion-read-more — 아코디언 / 더 보기 접기 (Accordion / Read More)

- 고르는 기준: 여러 제목의 내용을 골라 펼칠 때와 하나의 긴 내용을 확장할 때
- 직접 해 볼 장면: 여러 질문 중 하나를 펼치는 것과 긴 설명 하나를 펼치는 것을 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/accordion-read-more
- 관련 패턴: `accordion` (disclosure.md), `read-more` (disclosure.md)

### history-back-hierarchy-back — 히스토리 뒤로 가기 / 계층 뒤로 가기 (History Back / Hierarchy Back)

- 고르는 기준: 방문한 순서대로 직전 화면으로 돌아갈 때와 진입 경로와 무관하게 상위 계층으로 올라갈 때
- 직접 해 볼 장면: 알림으로 바로 열린 무선 이어폰 화면에서 두 뒤로 버튼을 각각 눌러 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/history-back-hierarchy-back
- 관련 패턴: `history-back` (navigation.md), `hierarchy-back` (navigation.md)

### fixed-header-sticky-header — 고정 헤더 / 스티키 헤더 (Fixed Header / Sticky Header)

- 고르는 기준: 처음부터 화면 맨 위에 붙어 있을 때와 원래 자리에 있다가 상단에 닿으면 붙을 때
- 직접 해 볼 장면: 두 화면에서 아래로 스크롤해 상단 바가 언제 고정되는지 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/fixed-header-sticky-header
- 관련 패턴: `fixed-header` (layout.md), `sticky-header` (layout.md)

### breadcrumb-hierarchy-back — 브레드크럼 / 계층 뒤로 가기 (Breadcrumb / Hierarchy Back)

- 고르는 기준: 전체 상위 경로를 펼쳐 원하는 단계로 바로 갈 때와 한 단계 위로만 단순하게 올라갈 때
- 직접 해 볼 장면: 같은 무선 이어폰 화면에서 홈으로 바로 가거나 한 단계씩 올라가 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/breadcrumb-hierarchy-back
- 관련 패턴: `breadcrumb` (navigation.md), `hierarchy-back` (navigation.md)

## 입력과 폼

### placeholder-label — 플레이스홀더 / 라벨 (Placeholder / Label)

- 고르는 기준: 비어 있을 때 형식 예시를 보여 줄 때와 입력 후에도 필드의 의미를 알려 줄 때
- 직접 해 볼 장면: 두 칸에 번호를 입력한 뒤에도 무엇을 쓰는 칸인지 알 수 있는지 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/placeholder-label

### helper-text-error-message — 안내 문구 / 오류 문구 (Helper Text / Error Message)

- 고르는 기준: 입력 전에 규칙을 안내할 때와 제출에 필요한 수정을 알려 줄 때
- 직접 해 볼 장면: 입력 전 규칙 안내와, 짧은 비밀번호로 변경했을 때의 오류를 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/helper-text-error-message

### text-field-textarea — 한 줄 입력 / 여러 줄 입력 (Text Field / Textarea)

- 고르는 기준: 짧은 이름·번호를 받을 때와 문단이나 줄바꿈을 받을 때
- 직접 해 볼 장면: 받는 분 이름과 여러 줄 배송 메모를 입력해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/text-field-textarea
- 관련 패턴: `text-field` (text-input.md), `textarea` (text-input.md)

### autocomplete-search-suggestion — 자동완성 / 추천 검색어 (Autocomplete / Search Suggestion)

- 고르는 기준: 입력 중인 검색어를 완성할 때와 관련 있거나 인기 있는 검색어를 제안할 때
- 직접 해 볼 장면: 입력 중에 완성해 주는 검색어와 결과 화면의 관련 검색어를 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/autocomplete-search-suggestion

### password-otp — 비밀번호 / 인증번호 (Password / OTP)

- 고르는 기준: 반복 사용하는 비밀 문자열과 일회성 코드를 입력할 때
- 직접 해 볼 장면: 정해 둔 비밀번호와 문자로 받은 인증번호 칸을 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/password-otp

### clear-show-password — 지우기 / 보기 (Clear / Show Password)

- 고르는 기준: 입력값을 비울 때와 값을 유지한 채 표시를 바꿀 때
- 직접 해 볼 장면: 입력값을 지우는 버튼과 값을 보이게 하는 버튼을 눌러 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/clear-show-password

### character-counter-max-length — 글자 수 / 입력 제한 (Character Counter / Max Length)

- 고르는 기준: 현재 길이를 알려 줄 때와 허용 길이 규칙을 적용할 때
- 직접 해 볼 장면: 두 칸에 길게 입력해 보고 무엇이 다른지 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/character-counter-max-length

### numeric-keypad-keyboard — 숫자 키패드 / 일반 키보드 (Numeric Keypad / Keyboard)

- 고르는 기준: 숫자 위주 입력을 받거나 글자와 기호를 받을 때
- 직접 해 볼 장면: 두 칸을 눌러 어떤 키보드가 뜨는지 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/numeric-keypad-keyboard

### date-input-date-picker — 날짜 직접 입력 / 날짜 선택 (Date Input / Date Picker)

- 고르는 기준: 알고 있는 날짜를 바로 입력하거나 가능한 날짜를 탐색할 때
- 직접 해 볼 장면: 아는 날짜는 직접 입력하고, 배송일은 달력에서 골라 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/date-input-date-picker
- 관련 패턴: `date-input` (special-input.md), `date-picker` (special-input.md)

### required-optional — 필수 / 선택 (Required / Optional)

- 고르는 기준: 제출에 필요한 정보와 사용자가 생략할 수 있는 정보
- 직접 해 볼 장면: 두 칸을 비워 둔 채로 다음을 눌러 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/required-optional

## 알림과 오버레이

### alert-confirmation-dialog — 얼럿 / 컨펌 (Alert / Confirmation Dialog)

- 고르는 기준: 중요한 내용을 인지·확인하게 할 때와 진행·취소 결정을 받을 때
- 직접 해 볼 장면: 확인만 하면 되는 안내와 진행 여부를 고르는 질문을 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/alert-confirmation-dialog
- 관련 패턴: `confirmation-dialog` (overlay.md)

### non-modal-popup-modal-dialog — 팝업 / 모달 (Non-modal Popup / Modal Dialog)

- 고르는 기준: 페이지와 계속 상호작용할 수 있는 작은 창과 응답 전까지 배경 조작을 막는 창. 팝업은 문맥에 따라 범위가 달라짐
- 직접 해 볼 장면: 같은 쿠폰 안내를 연 채로 뒤의 담기 버튼을 눌러 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/non-modal-popup-modal-dialog
- 관련 패턴: `modal-dialog` (overlay.md)

### toast-snackbar — 토스트 / 스낵바 (Toast / Snackbar)

- 고르는 기준: 이 카탈로그에서는 짧은 결과 안내와 되돌리기 등 액션이 붙은 변형을 비교
- 직접 해 볼 장면: 같은 알림을 보관한 뒤 되돌릴 수 있는지 확인해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/toast-snackbar
- 관련 패턴: `toast` (feedback.md)

### tooltip-popover — 툴팁 / 팝오버 (Tooltip / Popover)

- 고르는 기준: 짧은 보조 설명과 내부에 링크·버튼을 둘 수 있는 패널
- 직접 해 볼 장면: 예상 배송일의 기준을 읽거나 배송일 계산 옵션을 바꿔 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/tooltip-popover
- 관련 패턴: `tooltip` (overlay.md), `popover` (overlay.md)

### bottom-sheet-drawer — 바텀시트 / 드로어 (Bottom Sheet / Drawer)

- 고르는 기준: 화면 아래 작업 패널과 옆에서 여는 탐색·작업 패널
- 직접 해 볼 장면: 상품을 공유하는 짧은 작업과 카테고리를 옮기는 탐색을 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/bottom-sheet-drawer
- 관련 패턴: `bottom-sheet` (overlay.md), `drawer` (overlay.md)

### alert-banner-push-notification — 배너 / 푸시 알림 (Alert Banner / Push Notification)

- 고르는 기준: 사이트나 앱을 보는 중에 안내할 때와 시스템 알림 영역으로 전달할 때
- 직접 해 볼 장면: 화면 안에서 보이는 안내와 휴대폰 알림 영역으로 가는 안내를 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/alert-banner-push-notification
- 관련 패턴: `alert-banner` (feedback.md), `push-notification` (feedback.md)

### badge-notification-dot — 배지 / 알림 점 (Badge / Notification Dot)

- 고르는 기준: 표시할 개수가 있을 때와 확인할 항목이 있다는 사실만 알릴 때
- 직접 해 볼 장면: 새 알림이 올 때 숫자와 점이 어떻게 다른지 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/badge-notification-dot
- 관련 패턴: `badge` (indicator.md)

### onboarding-coach-mark — 온보딩 / 코치마크 (Onboarding / Coach Mark)

- 고르는 기준: 처음에 서비스 흐름을 안내할 때와 현재 화면의 특정 요소를 짚어 줄 때
- 직접 해 볼 장면: 처음 안내 화면과 지금 화면의 한 곳을 짚는 안내를 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/onboarding-coach-mark
- 관련 패턴: `coach-mark` (onboarding.md)

### dim-blur — 딤 / 블러 (Dim / Blur)

- 고르는 기준: 배경의 밝기를 낮출 때와 배경의 선명도를 낮출 때
- 직접 해 볼 장면: 같은 창을 띄우고 배경이 어떻게 가려지는지 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/dim-blur

### alert-dialog-toast — 얼럿 / 토스트 (Alert Dialog / Toast)

- 고르는 기준: 확인이 필요한 안내와 흐름을 이어 갈 수 있는 짧은 안내
- 직접 해 볼 장면: 확인해야 넘어가는 안내와 흐름을 끊지 않는 안내를 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/alert-dialog-toast
- 관련 패턴: `alert-dialog` (overlay.md), `toast` (feedback.md)

### popover-dropdown-menu — 팝오버 / 드롭다운 메뉴 (Popover / Dropdown Menu)

- 고르는 기준: 설명·입력·설정이 섞인 작은 패널을 띄울 때와 고르면 바로 실행되는 명령 목록을 열 때
- 직접 해 볼 장면: 같은 버튼에서 옵션을 조합하는 패널과 바로 실행되는 메뉴를 각각 열어 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/popover-dropdown-menu
- 관련 패턴: `popover` (overlay.md), `dropdown-menu` (overlay.md)

## 반응·저장·공유

### like-wishlist — 좋아요 / 찜 (Like / Wishlist)

- 고르는 기준: 콘텐츠에 반응을 남길 때와 관심 상품을 모아 둘 때
- 직접 해 볼 장면: 사진에 반응하는 하트와 상품을 모아 두는 하트를 눌러 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/like-wishlist

### wishlist-cart — 찜 / 장바구니 (Wishlist / Cart)

- 고르는 기준: 나중에 다시 볼 상품과 지금 결제할 후보 상품
- 직접 해 볼 장면: 같은 셔츠를 찜하거나 장바구니에 담아 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/wishlist-cart
- 관련 패턴: `cart` (checkout.md)

### bookmark-like — 북마크 / 좋아요 (Bookmark / Like)

- 고르는 기준: 나중에 볼 항목을 개인 보관하는 북마크와 반응을 남기는 하트 아이콘
- 직접 해 볼 장면: 같은 글을 저장하거나 좋아요를 눌러 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/bookmark-like

### follow-subscribe-to-notifications — 팔로우 / 알림 설정 (Follow / Subscribe to Notifications)

- 고르는 기준: 피드에 새 글을 모을 때와 업데이트를 받을 조건을 정할 때
- 직접 해 볼 장면: 계정을 팔로우하는 것과 알림 조건을 정하는 것을 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/follow-subscribe-to-notifications

### share-copy-link — 공유 / 링크 복사 (Share / Copy Link)

- 고르는 기준: 전달 대상을 고르게 할 때와 주소를 클립보드에 담을 때
- 직접 해 볼 장면: 받을 곳을 고르는 공유와 주소만 담는 링크 복사를 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/share-copy-link
- 관련 패턴: `copy-link` (reaction-share.md)

### rating-review — 별점 / 리뷰 (Rating / Review)

- 고르는 기준: 점수를 빠르게 받을 때와 구체적인 경험을 글로 받을 때
- 직접 해 볼 장면: 점수만 남기는 별점과 경험을 적는 리뷰를 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/rating-review

### recently-viewed-wishlist — 최근 본 항목 / 찜 목록 (Recently Viewed / Wishlist)

- 고르는 기준: 열어 본 기록과 사용자가 골라 모은 항목
- 직접 해 볼 장면: 상품을 열어 보거나 직접 찜해 두 목록이 어떻게 쌓이는지 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/recently-viewed-wishlist

### like-reaction — 좋아요 / 리액션 (Like / Reaction)

- 고르는 기준: 긍정 반응 하나와 여러 감정 중 하나를 표현
- 직접 해 볼 장면: 좋아요 하나와 여러 감정 중 고르는 리액션을 비교해 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/like-reaction

### save-download — 저장 / 다운로드 (Save / Download)

- 고르는 기준: 앱 목록에 보관할 때와 기기에 파일 사본을 내려받을 때
- 직접 해 볼 장면: 같은 영수증을 앱에 저장하거나 기기에 내려받아 보세요.
- 나란히 비교하는 데모: https://ui-pattern-atlas.pages.dev/compare/save-download
