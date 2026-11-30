# 전체 패턴 색인

한 줄에 패턴 하나입니다. 형식: `slug` 한글 이름 (영문 이름): 한 줄 요약. 자세한 판단 기준은 `references/<카테고리>.md` 의 `## <slug>` 절에 있습니다.

## 오버레이 — `references/overlay.md` (컴포넌트, 12개)

- `modal-dialog` 모달 다이얼로그 (Modal Dialog): 화면을 잠시 멈추고 중요한 결정을 받는 창
- `drawer` 드로어 (Drawer): 화면 가장자리에서 밀려 나오는 작업 패널
- `popover` 팝오버 (Popover): 버튼 옆에 떠서 부가 정보나 간단한 조작을 담는 패널
- `tooltip` 툴팁 (Tooltip): 마우스를 올리거나 포커스하면 나타나는 짧은 설명
- `bottom-sheet` 바텀시트 (Bottom Sheet): 화면 아래에서 올라오는 작업 패널
- `dropdown-menu` 드롭다운 메뉴 (Dropdown Menu): 버튼을 누르면 펼쳐지는 동작 목록
- `alert-dialog` 얼럿 다이얼로그 (Alert Dialog): 응답이 필요한 긴급한 알림 창
- `context-menu` 컨텍스트 메뉴 (Context Menu): 항목을 우클릭하거나 길게 눌러 여는 메뉴
- `command-palette` 커맨드 팔레트 (Command Palette): ⌘K로 열어 검색해서 실행하는 명령 창
- `hover-card` 호버 카드 (Hover Card): 링크에 올리면 뜨는 미리보기 카드
- `confirmation-dialog` 확인 다이얼로그 (Confirmation Dialog): 작업을 계속할지 한 번 더 묻는 창
- `keyboard-shortcuts-modal` 단축키 안내 모달 (Keyboard Shortcuts Modal): ? 키나 버튼으로 앱의 키보드 단축키 목록을 한눈에 보여 주는 안내 모달

## 카드와 갤러리 — `references/card-gallery.md` (컴포넌트, 8개)

- `image-hotspots` 이미지 핫스팟 (Image Hotspots): 이미지 위 표시를 눌러 그 부분의 설명 열기
- `card` 카드 (Card): 이미지, 제목, 요약을 묶은 한 칸
- `carousel` 캐러셀 (Carousel): 옆으로 넘기는 카드 묶음
- `image-gallery` 이미지 갤러리 (Image Gallery): 썸네일 격자
- `lightbox` 라이트박스 (Lightbox): 이미지를 크게 띄워 넘겨 보기
- `masonry-grid` 메이슨리 (Masonry Grid): 높이가 다른 카드를 벽돌처럼
- `before-after-slider` 전후 비교 (Before/After Slider): 가운데를 끌어 두 이미지 비교
- `stories` 스토리 (Stories): 눌러 넘기는 전체 화면 콘텐츠

## 화면 배치 — `references/layout.md` (컴포넌트, 17개)

- `fixed-header` 고정 헤더 (Fixed Header): 처음부터 끝까지 화면 맨 위에 항상 고정되는 헤더
- `sticky-header` 스티키 헤더 (Sticky Header): 원래 자리에 있다가 상단에 닿는 순간부터 붙는 헤더
- `hybrid-header` 하이브리드 헤더 (Hybrid Header): 아래로 스크롤할 때 숨기고 위로 올리면 다시 나타나는 헤더
- `sticky-action-bar` 하단 고정 버튼 (Sticky Action Bar): 모바일에서 늘 보이는 주요 버튼
- `split-view` 분할 보기 (Split View): 목록과 상세를 나란히
- `sidebar-layout` 사이드바 레이아웃 (Sidebar Layout): 메뉴와 본문 두 단
- `responsive-grid` 반응형 그리드 (Responsive Grid): 폭에 따라 열 수가 바뀌는 격자
- `bento-grid` 벤토 그리드 (Bento Grid): 크기가 다른 칸을 맞춰 채우기
- `safe-area` 안전 영역 (Safe Area): 노치와 홈 바를 피하는 여백
- `hero-section` 히어로 섹션 (Hero Section): 화면 첫 영역에 핵심 제목과 주요 행동 배치
- `card-grid` 카드 그리드 (Card Grid): 반복되는 카드를 일정한 격자로 배치
- `dashboard-layout` 대시보드 레이아웃 (Dashboard Layout): 지표 카드와 차트를 읽는 순서대로 배치
- `magazine-layout` 매거진 레이아웃 (Magazine Layout): 대표 콘텐츠와 보조 콘텐츠를 크기와 위치로 구분
- `z-pattern` Z 패턴 (Z-pattern): 단순한 화면에서 시선이 좌우로 이어지도록 정보 배치
- `f-pattern` F 패턴 (F-pattern): 글이 많은 화면에서 위쪽 두 줄과 왼쪽 축을 따라 핵심 키워드를 배치
- `full-bleed` 풀블리드 (Full Bleed): 이미지나 배경을 화면 가장자리까지 확장
- `resizable-split-pane` 크기 조절 패널 (Resizable Split Pane): 구분선을 끌거나 방향키로 두 패널의 너비 비율을 직접 조절하는 분할 레이아웃

## 데이터 시각화 — `references/data-viz.md` (컴포넌트, 28개)

- `chart-brushing` 차트 구간 선택 (Chart Brushing): 차트를 드래그해 고른 구간으로 연결된 목록 좁히기
- `bar-chart` 막대 그래프 (Bar Chart): 범주별 크기를 길이로 비교
- `line-chart` 선 그래프 (Line Chart): 순서 있는 축에서 값의 변화 추적
- `donut-chart` 도넛 차트 (Donut Chart): 전체를 이루는 항목의 비중
- `sparkline` 스파크라인 (Sparkline): 카드나 표 안의 작은 추세선
- `gauge` 게이지 (Gauge): 범위 안의 현재 값과 목표 표시
- `heatmap` 히트맵 (Heatmap): 격자의 색 농도로 값의 분포 표시
- `kpi-card` KPI 카드 (KPI Card): 핵심 지표와 비교 기간의 증감
- `stacked-bar-chart` 누적 막대 그래프 (Stacked Bar Chart): 막대 안에서 전체와 구성을 함께 비교
- `column-chart` 세로 막대 그래프 (Column Chart): 순서 있는 범주를 세로 막대 높이로 비교
- `pie-chart` 파이 차트 (Pie Chart): 전체를 이루는 몇 개 항목의 비중
- `venn-diagram` 벤 다이어그램 (Venn Diagram): 두세 집합이 겹치는 부분과 각 영역의 수
- `bubble-chart` 버블 차트 (Bubble Chart): 위치와 원 크기로 세 값을 비교
- `radar-chart` 방사형 차트 (Radar Chart): 여러 항목을 원 둘레에 놓아 강약 비교
- `scatter-plot` 산점도 (Scatter Plot): 두 값의 관계와 동떨어진 점
- `area-chart` 영역 그래프 (Area Chart): 시간에 따른 양을 선 아래 면적으로 표시
- `histogram` 히스토그램 (Histogram): 값을 같은 구간으로 나눠 분포의 모양 표시
- `treemap` 트리맵 (Treemap): 전체를 사각형 면적으로 나눠 크기 비교
- `waterfall-chart` 폭포 차트 (Waterfall Chart): 늘고 준 항목을 차례로 쌓아 결과까지 표시
- `box-plot` 상자 그림 (Box Plot): 중앙값, 가운데 50%, 범위로 분포 요약
- `bullet-chart` 불릿 차트 (Bullet Chart): 한 지표를 목표선과 평가 구간에 견줘 표시
- `waffle-chart` 와플 차트 (Waffle Chart): 100칸 격자로 비율을 개수처럼 표시
- `calendar-heatmap` 달력 히트맵 (Calendar Heatmap): 날짜별 값을 달력 칸의 농도로 표시
- `slope-chart` 기울기 차트 (Slope Chart): 두 시점 사이의 증감과 순위 변화
- `polar-area-chart` 극좌표 차트 (Polar Area Chart): 반복되는 값을 같은 각도의 조각 길이로 표시
- `gantt-chart` 간트 차트 (Gantt Chart): 작업 기간을 막대로 그리고, 한 작업이 늘면 이어진 작업도 함께 밀기
- `candlestick-chart` 캔들스틱 차트 (Candlestick Chart): 하루의 시가·고가·저가·종가를 봉 하나로 그리기
- `choropleth-map` 단계 구분도 (Choropleth Map): 지역마다 값을 몇 단계 색으로 칠해 비교하기

## 화면 전환과 움직임 — `references/motion.md` (컴포넌트, 15개)

- `reduced-motion` 동작 줄이기 대응 (Reduced Motion): 움직임을 줄인 사용자를 위한 대안
- `page-transition` 페이지 전환 (Page Transition): 새 화면이 어디서 왔는지 보여 주는 전환
- `expand-collapse-motion` 펼침 동작 (Expand/Collapse Motion): 카드가 제자리에서 커지며 내용을 펼침
- `micro-interaction` 마이크로 인터랙션 (Micro-interaction): 누른 순간의 작고 빠른 반응
- `shake-on-error` 흔들림 오류 (Shake on Error): 틀린 입력을 좌우로 흔들어 알리기
- `shared-element-transition` 공유 요소 전환 (Shared Element Transition): 썸네일이 상세 화면으로 커지기
- `scroll-reveal` 스크롤 등장 (Scroll Reveal): 스크롤해 보일 때 나타나기
- `parallax` 패럴랙스 (Parallax): 배경이 다른 속도로 움직이기
- `ease-in-out` 이즈 인·아웃 (Ease In / Ease Out): 시작과 끝의 속도를 조절하는 이징
- `fade` 페이드 (Fade): 투명도로 나타나고 사라지기
- `slide` 슬라이드 (Slide): 한쪽 가장자리에서 밀려 들어오기
- `spring` 스프링 (Spring): 목표를 지나쳤다 돌아와 멈추기
- `bounce` 바운스 (Bounce): 바닥에 닿아 튀어 오르는 움직임
- `stagger` 순차 등장 (Stagger): 여러 요소를 짧은 간격으로 차례로 보여 주기
- `zoom-transition` 줌 전환 (Zoom Transition): 아이콘에서 화면이 커져 나오기

## 글자 모션 — `references/text-motion.md` (컴포넌트, 10개)

- `count-up` 숫자 카운트업 (Count Up): 숫자가 올라가며 멈추기
- `typewriter` 타이핑 효과 (Typewriter): 한 글자씩 써지는 문장
- `rotating-words` 단어 바꾸기 (Rotating Words): 한 자리의 단어가 차례로 바뀌기
- `marquee` 흐르는 글자 (Marquee): 옆으로 끝없이 흘러가는 띠
- `text-scramble` 글자 섞기 (Text Scramble): 섞였다가 맞춰지는 글자
- `staggered-text-reveal` 글자·줄 순차 등장 (Staggered Text Reveal): 줄이나 단어가 간격을 두고 나타나기
- `fade-up` 페이드 업 (Fade Up): 글자가 위로 움직이며 선명해짐
- `animated-highlight` 강조 애니메이션 (Animated Highlight): 핵심 구절에 형광펜이 칠해짐
- `mask-reveal` 마스크 리빌 (Mask Reveal): 가림 아래에서 글자가 올라옴
- `blur-in` 블러 인 (Blur In): 흐린 글자가 선명해짐

## 제스처 — `references/gesture.md` (컴포넌트, 13개)

- `swipe-to-delete` 스와이프 삭제 (Swipe to Delete): 행을 옆으로 밀어 지우기
- `drag-and-drop` 드래그 앤 드롭 (Drag and Drop): 항목을 끌어 다른 곳에 놓기
- `pull-to-refresh` 당겨서 새로고침 (Pull to Refresh): 목록 상단을 아래로 당겨 최신 항목을 요청
- `long-press` 길게 누르기 (Long Press): 꾹 눌러 숨은 메뉴 열기
- `swipe-to-dismiss` 끌어서 닫기 (Swipe to Dismiss): 시트를 아래로 끌어 닫기
- `pinch-to-zoom` 핀치 줌 (Pinch to Zoom): 두 손가락으로 확대하기
- `swipe-navigation` 스와이프 이동 (Swipe Navigation): 옆으로 밀어 다음 화면으로
- `double-tap` 두 번 눌러 좋아요 (Double Tap): 사진을 두 번 눌러 좋아요
- `tap` 탭 제스처 (Tap): 한 번 눌러 열거나 고르기
- `edge-swipe` 가장자리 스와이프 (Edge Swipe): 가장자리에서 밀어 메뉴 열기
- `momentum-scrolling` 관성 스크롤 (Momentum Scrolling): 손을 떼도 이어지다 멈추는 스크롤
- `slide-to-unlock` 밀어서 잠금 해제 (Slide to Unlock): 끝까지 밀어야 실행되는 확인
- `scroll-bounce` 스크롤 바운스백 (Scroll Bounce): 끝에서 늘어났다 돌아오는 스크롤

## 이동 구조 — `references/navigation.md` (컴포넌트, 21개)

- `scroll-shadows` 스크롤 그림자 (Scroll Shadows): 더 읽을 내용이 남은 쪽 가장자리에만 그림자 표시
- `breadcrumb` 브레드크럼 (Breadcrumb): 지금 페이지가 어느 경로 아래에 있는지 보여주는 링크 묶음
- `pagination` 페이지네이션 (Pagination): 긴 목록을 페이지 단위로 나누어 이동하는 번호 버튼
- `navbar` 상단 내비게이션 (Navbar): 사이트 전체 메뉴
- `sidebar-navigation` 사이드바 (Sidebar Navigation): 왼쪽에 고정된 메뉴
- `bottom-tab-bar` 하단 탭 바 (Bottom Tab Bar): 모바일 주요 화면 전환
- `stepper` 스테퍼 (Stepper / Step Indicator): 단계형 흐름에서 현재 단계와 완료한 단계 표시
- `mobile-menu` 햄버거 메뉴 (Mobile Menu): 작은 화면에서 접어 둔 메뉴
- `infinite-scroll` 무한 스크롤 (Infinite Scroll): 끝에 닿으면 이어서 불러오기
- `load-more` 더 보기 버튼 (Load More): 눌러서 이어 보기
- `mega-menu` 메가 메뉴 (Mega Menu): 펼치면 여러 열이 나오는 메뉴
- `table-of-contents` 목차 (Table of Contents): 스크롤 위치를 따라가는 목차
- `back-to-top` 맨 위로 (Back to Top): 긴 페이지에서 처음으로 돌아가기
- `back-navigation` 뒤로 가기 (Back Navigation): 이전 위치로 돌아가고 목록의 스크롤 위치를 복원
- `history-back` 히스토리 뒤로 가기 (History Back): 방문한 순서대로 직전 화면으로 돌아가기
- `hierarchy-back` 계층 뒤로 가기 (Hierarchy Back): 진입 경로와 무관하게 현재 화면의 상위 계층으로 이동
- `horizontal-scroll` 가로 스크롤 (Horizontal Scroll): 넓은 콘텐츠를 좌우로 탐색
- `navigation-rail` 네비게이션 레일 (Navigation Rail): 태블릿·중간 화면 왼쪽에 얇게 고정해 주요 목적지를 전환하는 세로 아이콘 레일
- `skip-link` 건너뛰기 링크 (Skip Link): 키보드 사용자가 반복되는 상단 메뉴를 건너뛰고 본문으로 바로 이동하는 링크
- `minimap` 캔버스 미니맵 (Minimap): 넓은 캔버스의 전체 모습과 지금 보는 영역을 구석에 표시
- `interactive-transcript` 재생 연동 스크립트 (Interactive Transcript): 재생 중인 문장을 강조하고 문장을 눌러 그 시점으로 이동

## 콘텐츠 펼침 — `references/disclosure.md` (컴포넌트, 8개)

- `overflow-tabs` 넘치는 탭 접기 (Overflow Tabs): 자리가 모자라면 뒤쪽 탭을 더 보기로 옮기기
- `tabs` 탭 (Tabs): 같은 화면 안에서 관련 콘텐츠를 나눠 전환하는 메뉴
- `accordion` 아코디언 (Accordion): 제목을 눌러 내용을 펼치고 접는 세로 목록
- `read-more` 더 보기 접기 (Read More): 긴 글을 줄였다가 펼치기
- `disclosure` 디스클로저 (Disclosure): 한 덩어리만 펼치고 접기
- `tree-view` 트리 뷰 (Tree View): 폴더처럼 중첩된 목록
- `collapsible-panel` 접히는 패널 (Collapsible Panel): 옆으로 접히는 보조 영역
- `scrollable-tabs` 스크롤 탭 (Scrollable Tabs): 탭이 넘칠 때 가로로 넘기기

## 알림과 피드백 — `references/feedback.md` (컴포넌트, 10개)

- `toast` 토스트 (Toast): 잠깐 나타났다 사라지는 처리 결과 메시지
- `alert-banner` 배너 알림 (Alert Banner): 사용자가 닫기 전까지 남아 있는 페이지 상단 안내
- `inline-validation` 인라인 오류 (Inline Validation): 입력 필드 바로 아래에서 무엇이 잘못됐는지 알려주는 메시지
- `error-summary` 오류 요약 (Error Summary): 폼 위에 모은 오류 목록과 바로가기
- `undo` 되돌리기 (Undo): 삭제 등 작업을 되돌리는 스낵바
- `callout` 콜아웃 (Callout): 본문 속 참고·주의 상자
- `notification-center` 알림 센터 (Notification Center): 쌓인 알림을 모아 보는 패널
- `progress-toast` 진행 알림 (Progress Toast): 오래 걸리는 작업의 진행 알림
- `confirmation-message` 제출 완료 안내 (Confirmation Message): 폼을 보낸 뒤 다음 단계 안내
- `push-notification` 푸시 알림 (Push Notification): 앱 밖에서도 소식을 전하는 시스템 알림

## 로딩 — `references/loading.md` (컴포넌트, 9개)

- `skeleton` 스켈레톤 (Skeleton): 실제 콘텐츠 모양의 회색 자리로 보여주는 로딩 상태
- `spinner` 스피너 (Spinner): 완료 시점을 알 수 없는 짧은 작업의 대기 상태
- `progress-bar` 프로그레스 바 (Progress Bar): 완료할 양을 알 때 현재 진행률을 표시
- `progress-ring` 원형 진행률 (Progress Ring): 공간이 좁을 때의 진행률
- `optimistic-ui` 낙관적 업데이트 (Optimistic UI): 응답 전에 결과부터 보여 주기
- `delayed-spinner` 지연 표시 로더 (Delayed Spinner): 짧은 대기에는 아예 안 뜨는 로더
- `loading-overlay` 로딩 오버레이 (Loading Overlay): 영역 전체를 막는 로딩
- `blur-up-image` 흐린 이미지 로딩 (Blur-up Image): 흐린 미리보기에서 선명해지는 이미지
- `top-loading-bar` 상단 로딩 바 (Top Loading Bar): 페이지를 이동할 때 화면 상단의 가는 막대로 로딩 상태 표시

## 인디케이터 — `references/indicator.md` (컴포넌트, 11개)

- `badge` 배지 (Badge): 새 알림 개수
- `status-dot` 상태 점 (Status Dot): 성공, 경고, 오류를 색 점으로
- `tag` 태그 (Tag): 분류를 나타내는 작은 라벨
- `avatar` 아바타 (Avatar): 사람을 나타내는 사진이나 이니셜
- `avatar-group` 아바타 그룹 (Avatar Group): 겹쳐 보이는 여러 사람
- `page-indicator` 페이지 점 (Page Indicator): 캐러셀의 현재 위치 점
- `unread-indicator` 안 읽음 표시 (Unread Indicator): 새로 온 항목 표시
- `presence` 접속 상태 (Presence): 온라인, 자리 비움 표시
- `feature-dot` 새 기능 점 (Feature Dot): 새로 생긴 메뉴에 붙는 점
- `scroll-progress` 스크롤 진행 바 (Scroll Progress): 문서에서 읽은 위치를 위쪽 막대로 표시
- `password-strength-meter` 비밀번호 강도 표시 (Password Strength Meter): 입력한 비밀번호의 강도를 단계와 문구로 안내

## 목록과 표 — `references/list-table.md` (컴포넌트, 14개)

- `column-mapping` CSV 열 매핑 (Column Mapping): 업로드한 파일의 열을 서비스 필드에 연결하고 첫 행으로 확인
- `list` 리스트 (List): 아이콘, 제목, 부가 정보가 있는 행
- `data-table` 데이터 테이블 (Data Table): 열 기준으로 데이터를 비교하고 정렬
- `selectable-table` 선택 테이블 (Selectable Table): 여러 행을 골라 한 번에 처리
- `description-list` 정의 목록 (Description List): 항목명과 값의 짝
- `timeline` 타임라인 (Timeline): 시간순 기록
- `kanban-board` 칸반 보드 (Kanban Board): 상태별 열로 나눈 카드
- `sortable-list` 순서 바꾸기 목록 (Sortable List): 끌어서 순서 바꾸기
- `grouped-list` 그룹 목록 (Grouped List): 머리말이 따라붙는 묶음 목록
- `virtualized-list` 가상 스크롤 (Virtualized List): 수천 개 항목을 가볍게 그리기
- `diff-viewer` 변경 비교 뷰 (Diff Viewer): 이전 내용과 바뀐 내용을 삭제(-)·추가(+) 줄 단위로 대조해 보여 주는 뷰
- `marquee-selection` 영역 드래그 선택 (Marquee Selection): 빈 곳에서 사각형을 끌어 그 안의 항목을 한 번에 선택
- `fill-handle` 채우기 핸들 (Fill Handle): 선택 범위 모서리를 끌어 이어지는 값을 채우기
- `waypoint-reorder` 경유지 순서 편집 (Waypoint Reorder): 일정 목록의 순서를 바꾸면 지도 번호·경로·소요 시간이 함께 바뀜

## 특수 입력 — `references/special-input.md` (컴포넌트, 19개)

- `date-picker` 날짜 선택 (Date Picker): 달력에서 하루 고르기
- `file-upload` 파일 업로드 (File Upload): 끌어다 놓는 업로드 영역
- `date-range-picker` 기간 선택 (Date Range Picker): 시작일과 종료일 고르기
- `time-picker` 시간 선택 (Time Picker): 시와 분 고르기
- `calendar` 캘린더 (Calendar): 월 단위 일정 보기
- `image-cropper` 이미지 자르기 (Image Cropper): 프로필 사진 영역 맞추기
- `color-picker` 색상 선택 (Color Picker): 팔레트나 스펙트럼에서 색 고르기
- `signature-pad` 서명 패드 (Signature Pad): 손으로 그리는 서명
- `date-input` 날짜 직접 입력 (Date Input): 정해진 형식으로 날짜를 입력하고 확인
- `quick-date-chips` 빠른 날짜 선택 칩 (Quick Date Chips): 오늘, 내일, 이번 주말처럼 자주 쓰는 날짜를 바로 선택
- `time-slots` 시간 슬롯 (Time Slots): 예약 가능한 시간대 중 하나를 선택
- `month-picker` 월 선택 (Month Picker): 일자 없이 연도와 월만 선택
- `wheel-picker` 휠 피커 (Wheel Picker): 세로 휠을 굴려 날짜나 시간을 선택
- `recurrence-picker` 반복 설정 (Recurrence Picker): 반복 주기와 요일, 종료 조건을 설정
- `seat-map` 좌석 선택기 (Seat Map): 배치도에서 빈 좌석을 골라 예매 내역에 바로 반영
- `upload-queue` 파일 업로드 대기열 (Upload Queue): 여러 파일의 업로드 진행을 줄마다 보여 주고 실패한 것만 다시 시도
- `fare-calendar` 항공권 가격 달력 (Fare Calendar): 날짜마다 최저가를 보여 주어 고르기 전에 비교
- `stay-availability` 연속 숙박 가능일 선택 (Stay Availability): 체크인 뒤에는 매진된 밤을 건너지 않는 체크아웃만 남기기
- `time-zone-converter` 시간대 변환 시간 선택 (Time Zone Converter): 한 도시의 시간을 고르면 다른 도시의 날짜·시간을 함께 보여 주기

## 선택 컨트롤 — `references/selection.md` (컴포넌트, 11개)

- `switch` 스위치 (Switch): 누르는 즉시 켜지고 꺼지는 설정 버튼
- `segmented-control` 세그먼트 컨트롤 (Segmented Control): 2~5개의 선택지 중 하나를 고르는 붙어 있는 버튼 묶음
- `checkbox` 체크박스 (Checkbox): 여러 항목을 독립적으로 선택하고 부분 선택도 표시
- `radio-group` 라디오 그룹 (Radio Group): 여러 개 중 하나 고르기
- `select` 셀렉트 (Select): 목록에서 하나 고르는 드롭다운
- `combobox` 콤보박스 (Combobox): 입력하며 좁혀 고르는 자동완성
- `filter-chip` 필터 칩 (Filter Chip): 눌러서 켜고 끄는 필터
- `multi-select` 멀티 셀렉트 (Multi-select): 여러 개를 골라 칩으로 보여 주기
- `slider` 슬라이더 (Slider): 끌어서 값 고르기
- `range-slider` 범위 슬라이더 (Range Slider): 최솟값과 최댓값 함께 고르기
- `listbox` 리스트박스 (Listbox): 펼쳐진 목록에서 고르기

## 텍스트 입력 — `references/text-input.md` (컴포넌트, 14개)

- `repeatable-fields` 반복 입력 그룹 (Repeatable Fields): 함께 입력하는 필드 묶음을 한 행씩 추가하고 지우기
- `text-field` 텍스트 필드 (Text Field): 라벨, 안내, 오류, 필수 여부를 갖춘 기본 입력
- `password-field` 비밀번호 입력 (Password Field): 보기/숨기기와 규칙 확인
- `search-field` 검색창 (Search Field): 지우기 버튼과 단축키가 있는 검색 입력
- `otp-input` 인증번호 입력 (OTP Input): 칸이 나뉜 코드 입력
- `textarea` 텍스트 영역 (Textarea): 높이 자동 조절과 글자 수 표시
- `number-stepper` 숫자 입력 (Number Stepper): +/- 버튼으로 수량 조절
- `input-mask` 입력 마스크 (Input Mask): 전화번호, 카드번호 자동 하이픈
- `tag-input` 태그 입력 (Tag Input): 입력하면 칩으로 쌓이는 필드
- `multi-step-form` 단계형 폼 (Multi-step Form): 긴 폼을 여러 단계로 나누기
- `floating-label` 플로팅 라벨 (Floating Label): 입력하면 위로 올라가는 라벨
- `inline-edit` 인라인 편집 (Inline Edit): 텍스트를 눌러 별도 화면 없이 그 자리에서 바로 수정하고 저장하는 입력
- `formatting-toolbar` 서식 툴바 (Floating Formatting Toolbar): 텍스트를 선택할 때 바로 위에 나타나 굵게·기울임·코드 서식을 적용하는 툴바
- `slash-command-menu` 슬래시 명령 메뉴 (Slash Command Menu): 본문에서 /를 입력해 블록을 고르고, 입력한 글자는 명령으로 바꾸기

## 버튼과 상태 — `references/button.md` (컴포넌트, 9개)

- `button` 버튼 (Button): 주요, 보조, 텍스트 버튼의 위계와 상태
- `icon-button` 아이콘 버튼 (Icon Button): 글자 없이 아이콘만 있는 버튼
- `loading-button` 로딩 버튼 (Loading Button): 누른 뒤 처리 중을 알리고 결과에 따라 성공, 실패로 전환
- `disabled-button` 비활성 버튼 (Disabled Button): 못 누르는 이유를 알려 주는 버튼
- `toggle-button` 토글 버튼 (Toggle Button): 선택 여부를 누른 뒤에도 유지
- `fab` 플로팅 액션 버튼 (FAB): 화면 위에 떠 있는 주요 동작
- `copy-button` 복사 버튼 (Copy Button): 눌러서 복사하고 결과 표시
- `split-button` 분할 버튼 (Split Button): 기본 동작과 다른 선택지를 함께
- `hold-to-confirm` 길게 눌러 확인 (Hold to Confirm): 실수 방지를 위해 꾹 누르기

## AI 화면 — `references/ai.md` (컴포넌트, 17개)

- `chat-interface` 채팅 화면 (Chat Interface): 주고받는 말풍선 대화
- `streaming-text` 스트리밍 응답 (Streaming Text): 답이 써지듯 들어오기
- `prompt-input` 프롬프트 입력 (Prompt Input): 첨부와 전송·중지가 있는 입력창
- `suggested-prompts` 추천 질문 (Suggested Prompts): 눌러서 바로 묻는 예시
- `thinking-indicator` 생각 중 표시 (Thinking Indicator): 답을 만드는 중 표시
- `response-feedback` 답변 평가 (Response Feedback): 복사·좋아요·싫어요·다시 생성
- `citation` 출처 표시 (Citation): 답변 근거 링크
- `model-picker` 모델 선택 (Model Picker): 답할 모델 고르기
- `regenerate-response` 답변 다시 생성 (Regenerate Response): 새 답변을 만들고 이전 답변과 비교
- `edit-prompt` 고쳐 묻기 (Edit Prompt): 보낸 질문을 고쳐 그 지점부터 다시 묻기
- `file-attachment` 파일 첨부 (File Attachment): 보낼 자료를 첨부하고 확인하거나 빼기
- `agent-steps` 에이전트 단계 (Agent Steps): 진행 중인 작업과 끝낸 단계를 순서대로
- `tool-approval` 도구 실행 승인 (Tool Approval): AI 에이전트가 외부 작업을 실행하기 전 사용자 승인을 받는 카드
- `canvas-split-view` 캔버스 분할 뷰 (Canvas Split View): AI 대화와 생성된 문서·코드를 나란히 두고 함께 편집하는 분할 화면
- `inline-ai` 인라인 AI 호출 (Inline AI): 에디터 안에서 흐름을 끊지 않고 바로 AI 명령을 호출해 문장을 다듬는 패턴
- `voice-mode` 음성 대화 모드 (Voice Mode): 듣기·생각·말하기 상태와 실시간 자막으로 AI와 음성 대화를 이어 가는 화면
- `context-pills` 컨텍스트 관리 (Context Pills): AI가 참고 중인 파일과 기억을 칩으로 보여 주고 필요 없는 항목을 제외하는 UI

## 완료와 보상 — `references/completion.md` (컴포넌트, 9개)

- `success-screen` 완료 화면 (Success Screen): 결제·가입 뒤 결과와 다음 단계
- `success-checkmark` 체크 애니메이션 (Success Checkmark): 그려지는 체크 표시
- `confetti` 축하 효과 (Confetti): 목표 달성 순간의 종이 조각
- `receipt-summary` 영수증 요약 (Receipt Summary): 주문 내역을 한눈에 정리
- `streak` 연속 기록 (Streak): 며칠째 이어 가는 기록
- `achievement-badge` 업적 배지 (Achievement Badge): 달성 전 잠금, 획득 순간, 배지 진열
- `completed-task-strikethrough` 할 일 줄긋기 (Completed Task Strikethrough): 체크한 할 일에 줄을 긋기
- `completion-stamp` 완료 스탬프 (Completion Stamp): 끝낸 카드에 도장 찍기
- `send-animation` 보냄 애니메이션 (Send Animation): 보낸 순간을 짧은 움직임으로 표시

## 가격과 할인 표시 — `references/pricing-display.md` (컴포넌트, 10개)

- `pricing-plan-comparison` 요금제 비교 (Pricing Plan Comparison): 요금제의 전체 가격·청구 주기·혜택을 나란히 비교
- `strikethrough-price` 취소선 가격 (Strikethrough Price): 기준 가격과 실제 적용 가격을 함께 표시
- `discount-badge` 할인율 배지 (Discount Badge): 검증된 기준가로 계산한 할인율
- `countdown` 마감 타이머 (Countdown): 실제 종료 시각까지 남은 시간
- `coupon-claim` 쿠폰 받기 (Coupon Claim): 조건을 보고 쿠폰을 받는 카드
- `bundle-deal` 묶음 할인 (Bundle Deal): 몇 개부터 얼마가 싸지는지 표시
- `low-stock-indicator` 재고 표시 (Low Stock Indicator): 실제 남은 재고와 품절을 안내
- `lowest-price-label` 최저가 표시 (Lowest Price Label): 비교 기간과 범위를 밝힌 최저가
- `reward-points` 적립금 표시 (Reward Points): 적립 예정 금액과 지급 조건
- `free-shipping-progress` 무료배송 진행 바 (Free Shipping Progress): 무료배송까지 남은 금액

## 주문과 결제 — `references/checkout.md` (컴포넌트, 11개)

- `cart` 장바구니 (Cart): 고른 상품만 합계에 넣는 장바구니
- `checkout-summary` 결제 금액 확인 (Checkout Summary): 합계를 이루는 금액과 필수 동의를 한곳에
- `address-form` 배송지 입력 (Address Form): 검색해서 고르고 상세 주소만 입력
- `payment-method` 결제 수단 선택 (Payment Method): 고른 수단에만 필요한 선택을 펼치는 결제 수단
- `order-tracking` 배송 조회 (Order Tracking): 지난 단계의 시각과 지금 단계를 보여 주는 배송 상태
- `order-cancellation` 주문 취소 (Order Cancellation): 환불 금액을 미리 계산해 보여 주는 취소
- `product-variant-selector` 상품 옵션 조합 선택기 (Product Variant Selector): 색상·사이즈 조합의 재고에 맞춰 옵션을 고르고 구매 버튼 상태를 갱신
- `split-bill` 비용 나누기 (Split Bill): 총액을 여러 명에게 합계가 맞게 나누고 수정 시 남은 금액 표시
- `pickup-store-finder` 장바구니 픽업 지점 찾기 (Pickup Store Finder): 장바구니 전체를 픽업할 수 있는 지점을 지도와 목록에서 함께 찾기
- `subscribe-and-save` 정기 배송 주기 선택 (Subscribe and Save): 한 번 구매와 정기 배송 가격을 나란히 두고, 주기를 바꾸면 다음 배송일을 바로 갱신하기
- `return-exchange` 반품·교환 신청 (Return and Exchange): 주문 일부만 골라 교환·반품하고, 사유에 따라 배송비 부담을 미리 보여 주기

## 예약 — `references/booking.md` (컴포넌트, 3개)

- `service-booking` 서비스·담당자·시간 예약 (Service Booking): 서비스를 바꿔도 맞는 담당자·시간은 유지하고 안 맞는 것만 풀기
- `reschedule` 예약 변경 (Reschedule): 새 시간을 확정하기 전까지 기존 예약을 유지하고, 요금 차이를 미리 보여 주기
- `waitlist` 대기 명단 등록 (Waitlist): 매진된 회차에 대기를 걸고, 순번과 결제 마감 조건을 미리 알리기

## 반응과 공유 — `references/reaction-share.md` (컴포넌트, 21개)

- `star-rating` 별점 (Star Rating): 정수·반 단위 별로 평가
- `like-button` 좋아요 (Like Button): 눌러서 반응 남기기
- `share-sheet` 공유 시트 (Share Sheet): 기기의 공유 창 열기
- `emoji-reaction` 이모지 반응 (Emoji Reaction): 여러 감정으로 반응
- `thumbs-feedback` 도움이 됐나요 (Thumbs Feedback): 도움 여부를 네·아니요로 평가
- `rating-summary` 평점 요약 (Rating Summary): 평균과 점수별 분포 막대
- `copy-link` 링크 복사 (Copy Link): 주소를 복사하고 알려 주기
- `nps-scale` NPS 점수 (NPS Scale): 0~10점 추천 의향 묻기
- `invite-dialog` 초대하기 (Invite Dialog): 이메일로 함께 쓸 사람 초대
- `mention` 멘션 (Mention): @로 사람 부르기
- `comment-thread` 댓글 스레드 (Comment Thread): 답글이 달리는 대화
- `emoji-rating` 이모지 평가 (Emoji Rating): 만족도를 순서 있는 얼굴로 입력
- `written-review` 리뷰 (Written Review): 별점과 함께 경험을 글로 남기기
- `rating-slider` 평점 슬라이더 (Rating Slider): 범위 안에서 만족도 점수 입력
- `rating-tags` 평가 태그 (Rating Tags): 별점과 함께 평가 이유를 고르기
- `rating-badge` 평점 배지 (Rating Badge): 카드에서 평점과 평가 개수 요약
- `wishlist-bookmark` 찜과 북마크 (Wishlist / Bookmark): 나중에 볼 항목을 내 목록에 저장
- `qr-sharing` QR 공유 (QR Sharing): 카메라로 읽는 코드로 링크 전달
- `send-forward` 보내기와 전달 (Send / Forward): 기존 항목을 다른 사람에게 전달
- `repost` 리포스트 (Repost): 기존 게시물을 내 피드에 다시 공유
- `nearby-share` 근처 공유 (Nearby Share): 가까운 기기로 바로 보내기

## 검색과 탐색 — `references/search-discovery.md` (컴포넌트, 9개)

- `rule-builder` 조건 빌더 (Rule Builder): 조건을 더하고 모두 충족·하나 이상 충족을 바꿔 대상을 정의
- `search-suggestions` 검색어 추천 (Search Suggestions): 입력 중인 검색어를 완성해 제안
- `recent-searches` 최근 검색어 (Recent Searches): 전에 쓴 검색어를 다시 실행하거나 삭제
- `trending-searches` 인기 검색어 (Trending Searches): 집계 기간과 함께 많이 찾는 검색어
- `search-filters` 검색 결과 필터 (Search Filters): 조건으로 결과를 좁히고 적용한 조건을 요약
- `search-sort` 검색 결과 정렬 (Search Sort): 추천순·가격순으로 결과 순서 바꾸기
- `search-term-highlight` 검색어 강조 (Search Term Highlight): 결과 문구에서 검색어와 맞는 부분 표시
- `search-scope-tabs` 검색 범위 탭 (Search Scope Tabs): 전체·상품·브랜드로 검색 범위 전환
- `search-this-area` 이 지역 다시 검색 (Search This Area): 지도를 옮겨도 결과는 유지하고 버튼을 눌러 새 영역으로 교체

## 첫 실행 — `references/onboarding.md` (컴포넌트, 14개)

- `onboarding-carousel` 온보딩 슬라이드 (Onboarding Carousel): 넘기며 보는 서비스 소개
- `coach-mark` 코치마크 (Coach Mark): 버튼을 가리키는 한 번짜리 안내
- `product-tour` 프로덕트 투어 (Product Tour): 여러 단계로 화면을 짚어 주기
- `setup-checklist` 설정 체크리스트 (Setup Checklist): 처음 할 일 목록과 진행률
- `permission-priming` 권한 요청 안내 (Permission Priming): 시스템 요청 전에 권한이 필요한 이유 알리기
- `welcome-screen` 환영 화면 (Welcome Screen / Modal): 첫 방문 인사와 시작 버튼
- `whats-new` 새 기능 소개 (What's New): 업데이트 후 바뀐 점 안내
- `splash-screen` 스플래시 화면 (Splash Screen): 앱 시작 직후 준비하는 동안 보이는 화면
- `social-sign-in` 간편 로그인 (Social Sign-in): 외부 계정으로 바로 가입하고 로그인
- `terms-agreement` 약관 동의 (Terms Agreement): 필수와 선택 약관을 구분하는 동의 화면
- `profile-setup` 프로필 설정 (Profile Setup): 닉네임과 사진을 처음 정하기
- `system-permission-dialog` 시스템 권한 요청 (System Permission Dialog): 기기에서 권한 결정을 받는 단계
- `permission-recovery` 권한 거절 후 복구 (Permission Recovery): 거절 뒤 다시 켜는 길과 대체 행동
- `limited-access` 일부만 허용 (Limited Access): 허용받은 범위만 쓰고 필요할 때 범위 바꾸기

## 가입과 로그인 — `references/auth.md` (컴포넌트, 9개)

- `login-form` 로그인 폼 (Login Form): 이메일과 비밀번호로 들어오기
- `signup-form` 회원가입 폼 (Signup Form): 중복 이메일과 비밀번호 규칙을 미리 알려 주는 가입
- `email-verification` 이메일 인증 안내 (Email Verification): 메일을 보낸 곳과 다시 보내기를 알려 주는 대기 화면
- `password-reset` 비밀번호 재설정 (Password Reset): 가입 여부를 드러내지 않는 재설정 요청
- `two-factor-auth` 2단계 인증 (Two-Factor Auth): 비밀번호 다음에 일회용 코드로 한 번 더 확인
- `account-deletion` 회원 탈퇴 (Account Deletion): 잃는 것을 보여 주고 입력해서 확인하는 탈퇴
- `passkey-login` 패스키 로그인 (Passkey Login): 비밀번호 대신 기기의 생체 인증과 패스키로 안전하게 로그인하는 화면
- `magic-link` 매직 링크 (Magic Link): 비밀번호 대신 이메일로 보낸 일회용 링크를 눌러 로그인하는 방식
- `active-sessions` 로그인 기기 관리 (Active Sessions): 계정에 로그인된 기기 목록을 확인하고 낯선 기기를 원격 로그아웃하는 화면

## 설정과 권한 — `references/settings.md` (컴포넌트, 7개)

- `settings-list` 설정 목록 (Settings List): 바로 바뀌는 스위치와 다음 화면으로 가는 줄을 묶은 설정
- `notification-settings` 알림 설정 (Notification Settings): 받을 알림을 주제와 채널별로 고르는 표
- `theme-switcher` 화면 모드 선택 (Theme Switcher): 시스템 설정이 지금 무엇인지 알려 주는 세 가지 선택
- `language-picker` 언어 선택 (Language Picker): 각 언어를 그 언어로 적고 어느 말로도 찾게 하는 목록
- `privacy-settings` 공개 범위 설정 (Privacy Settings): 공개 범위마다 누가 보는지 적고 내 데이터를 받게 하는 설정
- `connected-accounts` 연결된 계정 (Connected Accounts): 마지막 로그인 수단은 해제하지 못하게 막는 계정 연결
- `cookie-consent-banner` 쿠키 동의 배너 (Cookie Consent Banner): 필수만 허용·모두 허용·항목별 설정을 공정하게 제공하는 쿠키 동의 배너

## 빈 화면과 오류 — `references/empty-error.md` (컴포넌트, 11개)

- `empty-state` 빈 화면 (Empty State): 보여줄 내용이 없을 때 이유와 다음 행동을 안내하는 화면
- `no-results` 검색 결과 없음 (No Results): 조건을 바꾸도록 돕는 빈 결과
- `error-state` 오류 화면 (Error State): 콘텐츠를 불러오지 못했을 때 오류와 복구 방법을 안내하는 화면
- `offline-state` 오프라인 (Offline State): 연결이 끊겼을 때의 안내
- `not-found-page` 찾을 수 없는 페이지 (404 Page): 주소가 틀렸을 때 돌아갈 길
- `permission-denied` 권한 없음 (Permission Denied): 볼 수 없는 이유와 요청 방법
- `maintenance-page` 점검 중 (Maintenance Page): 서비스 점검 일정 안내
- `no-filter-results` 필터 결과 없음 (No Filter Results): 적용한 필터를 보여 주고 완화를 제안하는 빈 결과
- `all-caught-up` 모두 완료 (All Caught Up): 남은 할 일이나 새 알림이 없음을 안내
- `emptied-state` 삭제 직후 빈 화면 (Emptied State): 마지막 항목을 지운 뒤의 상태와 다음 행동
- `locked-content` 잠긴 콘텐츠 (Locked Content): 이용 조건과 해제 방법 안내

## 위험한 동작과 되돌리기 — `references/risky-actions.md` (컴포넌트, 7개)

- `type-to-confirm` 입력해서 확인 (Type to Confirm): 지울 대상의 이름을 입력해야 켜지는 삭제 버튼
- `trash` 휴지통 (Trash): 지운 항목을 정해진 기간 동안 되살릴 수 있는 곳
- `autosave-indicator` 자동 저장 표시 (Autosave Indicator): 저장 버튼 대신 저장 상태를 한 줄로 알려 주기
- `unsaved-changes` 저장하지 않은 변경 경고 (Unsaved Changes Warning): 바꾼 내용이 있을 때만 나가기 전에 묻기
- `bulk-actions` 일괄 작업 (Bulk Actions): 고른 개수를 보여 주며 여러 항목을 한 번에 처리
- `version-history` 버전 기록 (Version History): 예전 버전을 미리 보고 새 버전으로 되돌리기
- `edit-conflict` 동시 편집 충돌 해결 (Edit Conflict Resolution): 다른 사람이 먼저 저장했을 때 겹친 칸만 골라 합치기

## 떠남과 다시 옴 — `references/leave-return.md` (컴포넌트, 5개)

- `session-timeout` 자동 로그아웃 안내 (Session Timeout Warning): 남은 시간을 알리고 한 번에 연장하게 하는 경고
- `resume-prompt` 이어서 하기 안내 (Resume Prompt): 멈춘 곳과 진행률을 보여 주고 바로 이어 가게 하기
- `subscription-cancellation` 구독 해지 (Subscription Cancellation): 끝나는 날짜를 먼저 알리고 한 화면에서 끝내는 해지
- `dormant-account` 휴면 계정 안내 (Dormant Account Notice): 어느 계정이 언제 휴면됐고 무엇이 남았는지 알리는 안내
- `update-prompt` 업데이트 안내 (Update Prompt): 미룰 수 있는 업데이트와 꼭 해야 하는 업데이트를 나눠 알리기

## UX 법칙 — `references/ux-laws.md` (개념, 18개)

- `hicks-law` 힉의 법칙 (Hick's Law): 선택지가 많을수록 결정이 느려진다
- `fitts-law` 피츠의 법칙 (Fitts's Law): 크고 가까운 버튼이 누르기 쉽다
- `jakobs-law` 제이콥의 법칙 (Jakob's Law): 사람들은 익숙한 방식대로 기대한다
- `von-restorff-effect` 폰 레스토프 효과 (Von Restorff Effect): 튀는 하나가 기억에 남는다
- `peak-end-rule` 피크엔드 법칙 (Peak-End Rule): 가장 강한 순간과 끝이 기억을 정한다
- `zeigarnik-effect` 자이가르닉 효과 (Zeigarnik Effect): 끝내지 못한 일이 계속 떠오른다
- `choice-overload` 선택 과부하 (Choice Overload): 대안이 많고 비교가 어려우면 결정을 미룬다
- `millers-law` 밀러의 법칙 (Miller's Law): 한 번에 기억할 수 있는 정보는 7±2개 안팎이다
- `doherty-threshold` 도허티 임계 (Doherty Threshold): 0.4초 안에 반응해야 몰입이 끊기지 않는다
- `teslers-law` 테슬러의 법칙 (Tesler's Law): 줄일 수 없는 복잡성은 시스템이 대신 떠안는다
- `aesthetic-usability-effect` 심미적 사용성 효과 (Aesthetic-Usability Effect): 보기 좋게 정돈된 화면은 더 쓰기 쉽게 느껴진다
- `progressive-disclosure` 점진적 공개 (Progressive Disclosure): 지금 필요한 것만 보여 주고 나머지는 필요할 때 연다
- `law-of-proximity` 근접성의 법칙 (Law of Proximity): 가까이 놓인 요소일수록 서로 관련된 하나의 그룹으로 인식된다
- `law-of-common-region` 공통 영역의 법칙 (Law of Common Region): 같은 테두리나 배경 영역 안에 담긴 요소들은 하나의 그룹으로 인식된다
- `law-of-similarity` 유사성의 법칙 (Law of Similarity): 모양·색·크기가 비슷한 요소는 서로 같은 기능이나 성격으로 인식된다
- `serial-position-effect` 계열 위치 효과 (Serial Position Effect): 목록에서 맨 처음과 맨 마지막 항목이 가장 잘 기억된다
- `postels-law` 포스텔의 법칙 (Postel's Law): 받는 입력은 너그럽게 허용하고 내보내는 출력은 엄격하게 일관성을 유지한다
- `parkinsons-law` 파킨슨의 법칙 (Parkinson's Law): 작업은 완료하기 위해 주어진 시간만큼 끝없이 늘어난다

## 인지 편향 — `references/cognitive-bias.md` (개념, 8개)

- `loss-aversion` 손실 회피 (Loss Aversion): 같은 크기의 이득보다 손실을 더 크게 받아들인다
- `default-effect` 기본값 효과 (Default Effect): 미리 정해 둔 옵션을 그대로 선택하는 경향
- `social-proof` 사회적 증거 (Social Proof): 다른 사람의 행동이나 평가를 판단 근거로 참고
- `scarcity` 희소성 (Scarcity): 수량이나 시간 제약이 선택에 영향을 준다
- `framing-effect` 프레이밍 효과 (Framing Effect): 같은 정보도 표현 방식에 따라 판단이 달라진다
- `halo-effect` 후광 효과 (Halo Effect): 한 가지 두드러진 장점이 전체 품질까지 높게 평가하게 만드는 편향
- `status-quo-bias` 현상 유지 편향 (Status Quo Bias): 더 나은 대안이 있어도 익숙한 현재 상태를 그대로 유지하려는 경향
- `bandwagon-effect` 편승 효과 (Bandwagon Effect): 많은 사람이 선택했다는 이유만으로 같은 선택을 따르려는 편향

## 습관과 동기 — `references/habit-motivation.md` (개념, 5개)

- `goal-gradient-effect` 목표 경사 효과 (Goal-Gradient Effect): 목표에 가까워질수록 행동 속도가 빨라진다
- `variable-reward` 가변 보상 (Variable Reward): 예측할 수 없는 새 보상이 반복 탐색을 유도한다
- `ikea-effect` 이케아 효과 (IKEA Effect): 직접 손대어 만든 결과물에 더 큰 애착을 느낀다
- `endowment-effect` 보유 효과 (Endowment Effect): 이미 내 것이라고 느끼면 더 높은 가치를 매긴다
- `sunk-cost-effect` 매몰 비용 효과 (Sunk Cost Effect): 이미 들인 시간과 노력이 아까워 행동을 계속 이어 간다

## 가격의 심리 — `references/pricing-psychology.md` (개념, 4개)

- `anchoring` 앵커링 (Anchoring): 처음 본 숫자가 이후 판단 기준이 된다
- `compromise-effect` 타협 효과 (Compromise Effect): 옵션 구성에 따라 중간 선택지가 합리적으로 느껴지는 경향
- `decoy-effect` 미끼 효과 (Decoy Effect): 한 선택지에 밀리는 대안이 추가되면 상대적 선호가 달라질 수 있는 경향
- `left-digit-effect` 왼쪽 숫자 효과 (Left-Digit Effect): 맨 앞 숫자가 달라질 때 같은 금액 차이가 크게 느껴질 수 있는 효과

## 다크 패턴 — `references/dark-patterns.md` (개념, 10개)

- `confirmshaming` 컨펌셰이밍 (Confirmshaming): 거절 버튼에 죄책감을 씌우기
- `pre-checked-opt-in` 미리 체크된 동의 (Pre-checked Opt-in): 마케팅 동의를 기본으로 켜 두기
- `roach-motel` 해지 미로 (Roach Motel): 가입은 쉽고 해지는 어렵게
- `hidden-costs` 숨은 비용 (Hidden Costs): 마지막 단계에서 붙는 요금
- `fake-urgency` 가짜 긴급함 (Fake Urgency): 끝난 뒤에도 초기화되는 가짜 마감
- `disguised-ads` 위장 광고 (Disguised Ads): 콘텐츠처럼 보이는 광고
- `nagging` 반복 요청 (Nagging): 닫아도 계속 뜨는 요청
- `sneak-into-basket` 장바구니 몰래 담기 (Sneak into Basket): 동의 없이 상품이나 옵션을 장바구니에 추가
- `fake-scarcity` 가짜 희소성 (Fake Scarcity): 실제와 다른 재고·조회 수로 구매 압박
- `forced-continuity` 몰래 자동 결제 (Forced Continuity): 전환 조건을 숨긴 채 체험을 유료 결제로 넘기기

## 디자인 스타일 — `references/design-style.md` (개념, 11개)

- `flat-design` 플랫 (Flat Design): 그림자 없이 면과 색으로
- `material-design` 머티리얼 (Material Design): 종이 층과 그림자
- `glassmorphism` 글래스모피즘 (Glassmorphism): 흐린 유리 질감
- `neumorphism` 뉴모피즘 (Neumorphism): 튀어나오고 들어간 부드러운 면
- `skeuomorphism` 스큐어모피즘 (Skeuomorphism): 실제 물건을 흉내 낸 질감
- `claymorphism` 클레이모피즘 (Claymorphism): 점토처럼 둥근 입체
- `brutalism` 브루털리즘 (Brutalism): 거칠고 날것인 레이아웃
- `minimalism` 미니멀리즘 (Minimalism): 필요한 것만 남긴 화면
- `neo-brutalism` 네오 브루털리즘 (Neo-brutalism): 두꺼운 외곽선과 강한 대비, 단단한 그림자
- `three-d-icon` 3D 아이콘 (3D Icon): 부피와 빛으로 재질을 표현한 아이콘
- `liquid-glass` 리퀴드 글래스 (Liquid Glass): 빛과 색이 비치고 굴절되는 유리 표면

## 글자 스타일 — `references/typography-style.md` (개념, 27개)

- `acid-graphic` 애시드 그래픽 (Acid Graphic): 형광에 가까운 색과 거칠게 변형한 형태
- `glitch` 글리치 (Glitch): 채널 어긋남과 끊긴 획으로 디지털 오류를 표현
- `inflated-three-d` 인플레이트 3D (Inflated 3D): 공기를 넣은 듯 부풀고 둥근 입체 글자
- `bauhaus` 바우하우스 (Bauhaus): 원과 직선 등 기하학 형태를 활용한 글자
- `art-deco` 아르데코 (Art Deco): 대칭과 장식적인 기하학 선을 강조
- `outline` 아웃라인 (Outline): 내부보다 글자 외곽선으로 형태를 강조
- `monospace` 모노스페이스 (Monospace): 글자의 폭을 일정하게 배치
- `hand-lettering` 핸드레터링 (Hand Lettering): 손으로 그린 획이나 글자 배치를 활용
- `minimal-typography` 미니멀 타이포그래피 (Minimal Typography): 여백과 글자 대비로 핵심 문구를 드러냄
- `brutalist-typography` 브루털리즘 타이포그래피 (Brutalist Typography): 크고 거친 글자와 강한 절단·겹침
- `neo-brutalist-typography` 네오 브루털리즘 타이포그래피 (Neo-brutalist Typography): 두꺼운 테두리와 강한 대비를 제목과 라벨에 적용
- `swiss-style` 스위스 스타일 (Swiss Style): 규칙적인 그리드와 정렬로 정보 위계를 구성
- `editorial-typography` 에디토리얼 (Editorial Typography): 제목·본문 대비와 여백으로 지면의 읽는 순서 구성
- `chunky` 청키 (Chunky): 묵직하고 두꺼운 획으로 덩어리감 강조
- `retro-groovy` 레트로 그루비 (Retro Groovy): 두껍고 물결치는 획과 부드러운 곡선
- `chrome-typography` Y2K 크롬 (Y2K Chrome): 금속 반사와 광택을 활용한 글자
- `pixel-typography` 픽셀 (Pixel Typography): 픽셀 격자에 맞춘 계단 모양의 획
- `kinetic-typography` 키네틱 (Kinetic Typography): 움직임과 속도로 문장의 의미나 리듬 강조
- `neon-sign` 네온 사인 (Neon Sign): 발광하는 튜브와 같은 외곽과 번짐
- `graffiti` 그래피티 (Graffiti): 손글씨와 스프레이 벽화의 자유로운 획
- `blackletter` 블랙레터 (Blackletter): 각진 획과 장식이 들어간 서체
- `stencil` 스텐실 (Stencil): 판으로 찍어 낸 듯 획을 일부 끊어서 표현
- `comic-pop-art` 코믹 팝아트 (Comic Pop Art): 굵은 외곽선과 망점, 만화 효과선
- `cutout-collage` 콜라주 (Cutout Collage): 다른 글자 조각과 종이 질감을 한 문구로 조합
- `three-d-extrude` 3D 돌출 (3D Extrude): 글자를 뒤로 연장해 깊이와 옆면 표시
- `gradient-typography` 그라데이션 (Gradient Typography): 글자 안에서 색이나 밝기가 점진적으로 변화
- `emboss` 엠보싱 (Emboss): 빛과 그림자로 표면에 글자가 솟아오른 느낌

## 아이콘 이름 — `references/icon-names.md` (개념, 13개)

- `hamburger` 햄버거 (Hamburger ☰): 가로줄 세 개, 메뉴 열기
- `kebab` 케밥 (Kebab ⋮): 세로 점 세 개, 항목별 더보기
- `meatballs` 미트볼 (Meatballs ⋯): 가로 점 세 개, 더보기
- `bento` 벤토 (Bento): 사각형 아홉 개 격자, 앱 목록
- `chevron` 쉐브론 (Chevron ›): 꺾쇠, 다음·펼침
- `caret` 캐럿 (Caret ▾): 작은 삼각형, 드롭다운
- `grip` 그립 (Grip ⠿): 점 여섯 개, 끌어서 옮기기
- `sparkles` 반짝이 (Sparkles ✦): AI 기능 표시
- `doner` 되너 (Döner): 길이가 다른 가로줄, 필터·정렬
- `waffle` 와플 (Waffle): 둥근 점 아홉 개 격자, 앱 목록
- `veggie-burger` 베지 버거 (Veggie Burger): 가로줄 두 개로 된 메뉴
- `stairs` 계단 (Stairs): 엇갈린 가로줄이 계단처럼 보이는 아이콘
- `sliders` 슬라이더 (Sliders): 조절 손잡이를 그린 설정·필터

## UX 리서치 — `references/ux-research.md` (개념, 9개)

- `user-interview` 사용자 인터뷰 (User Interview): 행동의 이유를 물어 맥락을 파악
- `usability-test` 사용성 테스트 (Usability Test): 과제를 하는 모습을 보고 막히는 곳을 찾기
- `ab-test` A/B 테스트 (A/B Test): 무작위로 나눠 정한 지표를 비교
- `card-sorting` 카드 소팅 (Card Sorting): 사용자가 항목을 묶는 방식을 관찰
- `tree-testing` 트리 테스트 (Tree Testing): 글자로 된 구조에서 항목을 찾을 수 있는지 확인
- `survey` 설문 (Survey): 같은 문항으로 여러 응답의 분포를 파악
- `diary-study` 다이어리 스터디 (Diary Study): 일정 기간 실제 경험을 참가자가 기록
- `behavioral-heatmap` 행동 히트맵 (Behavioral Heatmap): 클릭과 스크롤 위치의 분포 비교
- `funnel-analysis` 퍼널 분석 (Funnel Analysis): 단계별 진행률과 이탈 지점 확인

## 헷갈리는 UI — `references/ui-comparison.md` (비교, 56개)

- `switch-checkbox` 토글 / 체크박스: 설정을 즉시 반영할 때와 동의·목록 선택 값을 모을 때
- `radio-group-checkbox` 라디오 / 체크박스: 하나를 고를 때와 여러 항목을 고를 수 있을 때
- `tabs-segmented-control` 탭 / 세그먼트: 콘텐츠 패널을 전환할 때와 같은 화면에서 모드나 값을 고를 때
- `modal-dialog-bottom-sheet` 모달 / 바텀시트: 화면 중앙에서 결정을 받을 때와 화면 아래에서 빠른 행동을 제공할 때
- `chip-badge` 칩 / 배지: 선택·삭제 가능한 조건이나 속성과 상태·개수를 읽는 표시
- `spinner-skeleton` 스피너 / 스켈레톤: 작업 중임을 작게 알릴 때와 콘텐츠 배치가 알려진 영역을 채울 때
- `number-stepper-slider` 수량 스테퍼 / 슬라이더: 정해진 단위로 정확히 조절할 때와 범위 안의 값을 빠르게 고를 때
- `optimistic-ui-skeleton` 낙관적 UI / 스켈레톤: 응답을 기다리지 않고 성공 결과를 먼저 반영할 때와 불러오는 동안 화면 뼈대를 먼저 보여 줄 때
- `hamburger-kebab` 햄버거 / 케밥: 전체 탐색 메뉴와 현재 항목의 추가 동작 메뉴
- `kebab-meatballs` 케밥 / 미트볼: 같은 추가 동작에 쓰이는 세로·가로 표시. 플랫폼과 배치의 일관성을 봄
- `share-export` 공유 / 내보내기: 다른 사람이나 앱에 전달할 때와 별도 형식의 결과물을 만들 때
- `close-back` 닫기 / 뒤로: 떠 있는 창을 종료할 때와 방문했던 탐색 단계로 돌아갈 때
- `refresh-undo` 새로고침 / 되돌리기: 최신 데이터를 다시 가져올 때와 직전 작업을 취소할 때
- `search-zoom-in` 검색 / 확대: 내용을 찾아갈 때와 현재 대상을 더 크게 볼 때
- `filter-sort` 필터 / 정렬: 결과에 포함될 항목을 바꿀 때와 같은 결과의 순서를 바꿀 때
- `edit-compose` 수정 / 새 글: 기존 항목을 바꿀 때와 새 항목을 작성할 때
- `dropdown-picker` 드롭다운 / 피커: 간단한 옵션을 펼치거나 날짜·시간처럼 전용 선택 UI를 사용할 때
- `carousel-horizontal-scroll` 캐러셀 / 가로 스크롤: 항목 단위로 넘길 때와 수평으로 이어진 내용을 자유롭게 탐색할 때
- `top-bar-bottom-tab-bar` 상단 바 / 하단 탭 바: 화면 제목과 관련 동작을 둘 때와 앱의 주요 목적지를 전환할 때
- `pagination-infinite-scroll` 페이지네이션 / 무한 스크롤: 특정 위치로 다시 갈 필요가 있을 때와 읽는 흐름에서 계속 불러올 때
- `floating-action-button-sticky-action-bar` 플로팅 버튼 / 하단 고정 바: 주요 동작 하나를 띄울 때와 버튼·요약을 하단 영역에 함께 고정할 때
- `progress-bar-step-indicator` 진행 바 / 단계 표시: 연속적인 완료 비율을 알릴 때와 이름 있는 단계의 현재 위치를 알릴 때
- `accordion-read-more` 아코디언 / 더 보기 접기: 여러 제목의 내용을 골라 펼칠 때와 하나의 긴 내용을 확장할 때
- `history-back-hierarchy-back` 히스토리 뒤로 가기 / 계층 뒤로 가기: 방문한 순서대로 직전 화면으로 돌아갈 때와 진입 경로와 무관하게 상위 계층으로 올라갈 때
- `fixed-header-sticky-header` 고정 헤더 / 스티키 헤더: 처음부터 화면 맨 위에 붙어 있을 때와 원래 자리에 있다가 상단에 닿으면 붙을 때
- `breadcrumb-hierarchy-back` 브레드크럼 / 계층 뒤로 가기: 전체 상위 경로를 펼쳐 원하는 단계로 바로 갈 때와 한 단계 위로만 단순하게 올라갈 때
- `placeholder-label` 플레이스홀더 / 라벨: 비어 있을 때 형식 예시를 보여 줄 때와 입력 후에도 필드의 의미를 알려 줄 때
- `helper-text-error-message` 안내 문구 / 오류 문구: 입력 전에 규칙을 안내할 때와 제출에 필요한 수정을 알려 줄 때
- `text-field-textarea` 한 줄 입력 / 여러 줄 입력: 짧은 이름·번호를 받을 때와 문단이나 줄바꿈을 받을 때
- `autocomplete-search-suggestion` 자동완성 / 추천 검색어: 입력 중인 검색어를 완성할 때와 관련 있거나 인기 있는 검색어를 제안할 때
- `password-otp` 비밀번호 / 인증번호: 반복 사용하는 비밀 문자열과 일회성 코드를 입력할 때
- `clear-show-password` 지우기 / 보기: 입력값을 비울 때와 값을 유지한 채 표시를 바꿀 때
- `character-counter-max-length` 글자 수 / 입력 제한: 현재 길이를 알려 줄 때와 허용 길이 규칙을 적용할 때
- `numeric-keypad-keyboard` 숫자 키패드 / 일반 키보드: 숫자 위주 입력을 받거나 글자와 기호를 받을 때
- `date-input-date-picker` 날짜 직접 입력 / 날짜 선택: 알고 있는 날짜를 바로 입력하거나 가능한 날짜를 탐색할 때
- `required-optional` 필수 / 선택: 제출에 필요한 정보와 사용자가 생략할 수 있는 정보
- `alert-confirmation-dialog` 얼럿 / 컨펌: 중요한 내용을 인지·확인하게 할 때와 진행·취소 결정을 받을 때
- `non-modal-popup-modal-dialog` 팝업 / 모달: 페이지와 계속 상호작용할 수 있는 작은 창과 응답 전까지 배경 조작을 막는 창. 팝업은 문맥에 따라 범위가 달라짐
- `toast-snackbar` 토스트 / 스낵바: 이 카탈로그에서는 짧은 결과 안내와 되돌리기 등 액션이 붙은 변형을 비교
- `tooltip-popover` 툴팁 / 팝오버: 짧은 보조 설명과 내부에 링크·버튼을 둘 수 있는 패널
- `bottom-sheet-drawer` 바텀시트 / 드로어: 화면 아래 작업 패널과 옆에서 여는 탐색·작업 패널
- `alert-banner-push-notification` 배너 / 푸시 알림: 사이트나 앱을 보는 중에 안내할 때와 시스템 알림 영역으로 전달할 때
- `badge-notification-dot` 배지 / 알림 점: 표시할 개수가 있을 때와 확인할 항목이 있다는 사실만 알릴 때
- `onboarding-coach-mark` 온보딩 / 코치마크: 처음에 서비스 흐름을 안내할 때와 현재 화면의 특정 요소를 짚어 줄 때
- `dim-blur` 딤 / 블러: 배경의 밝기를 낮출 때와 배경의 선명도를 낮출 때
- `alert-dialog-toast` 얼럿 / 토스트: 확인이 필요한 안내와 흐름을 이어 갈 수 있는 짧은 안내
- `popover-dropdown-menu` 팝오버 / 드롭다운 메뉴: 설명·입력·설정이 섞인 작은 패널을 띄울 때와 고르면 바로 실행되는 명령 목록을 열 때
- `like-wishlist` 좋아요 / 찜: 콘텐츠에 반응을 남길 때와 관심 상품을 모아 둘 때
- `wishlist-cart` 찜 / 장바구니: 나중에 다시 볼 상품과 지금 결제할 후보 상품
- `bookmark-like` 북마크 / 좋아요: 나중에 볼 항목을 개인 보관하는 북마크와 반응을 남기는 하트 아이콘
- `follow-subscribe-to-notifications` 팔로우 / 알림 설정: 피드에 새 글을 모을 때와 업데이트를 받을 조건을 정할 때
- `share-copy-link` 공유 / 링크 복사: 전달 대상을 고르게 할 때와 주소를 클립보드에 담을 때
- `rating-review` 별점 / 리뷰: 점수를 빠르게 받을 때와 구체적인 경험을 글로 받을 때
- `recently-viewed-wishlist` 최근 본 항목 / 찜 목록: 열어 본 기록과 사용자가 골라 모은 항목
- `like-reaction` 좋아요 / 리액션: 긍정 반응 하나와 여러 감정 중 하나를 표현
- `save-download` 저장 / 다운로드: 앱 목록에 보관할 때와 기기에 파일 사본을 내려받을 때