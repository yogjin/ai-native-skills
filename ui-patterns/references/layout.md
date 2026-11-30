# 화면 배치 (layout)

화면을 나누고 고정하는 방법. 구분: 컴포넌트. 항목 17개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `fixed-header` 고정 헤더: 처음부터 끝까지 화면 맨 위에 항상 고정되는 헤더
- `sticky-header` 스티키 헤더: 원래 자리에 있다가 상단에 닿는 순간부터 붙는 헤더
- `hybrid-header` 하이브리드 헤더: 아래로 스크롤할 때 숨기고 위로 올리면 다시 나타나는 헤더
- `sticky-action-bar` 하단 고정 버튼: 모바일에서 늘 보이는 주요 버튼
- `split-view` 분할 보기: 목록과 상세를 나란히
- `sidebar-layout` 사이드바 레이아웃: 메뉴와 본문 두 단
- `responsive-grid` 반응형 그리드: 폭에 따라 열 수가 바뀌는 격자
- `bento-grid` 벤토 그리드: 크기가 다른 칸을 맞춰 채우기
- `safe-area` 안전 영역: 노치와 홈 바를 피하는 여백
- `hero-section` 히어로 섹션: 화면 첫 영역에 핵심 제목과 주요 행동 배치
- `card-grid` 카드 그리드: 반복되는 카드를 일정한 격자로 배치
- `dashboard-layout` 대시보드 레이아웃: 지표 카드와 차트를 읽는 순서대로 배치
- `magazine-layout` 매거진 레이아웃: 대표 콘텐츠와 보조 콘텐츠를 크기와 위치로 구분
- `z-pattern` Z 패턴: 단순한 화면에서 시선이 좌우로 이어지도록 정보 배치
- `f-pattern` F 패턴: 글이 많은 화면에서 위쪽 두 줄과 왼쪽 축을 따라 핵심 키워드를 배치
- `full-bleed` 풀블리드: 이미지나 배경을 화면 가장자리까지 확장
- `resizable-split-pane` 크기 조절 패널: 구분선을 끌거나 방향키로 두 패널의 너비 비율을 직접 조절하는 분할 레이아웃

---
## fixed-header — 고정 헤더 (Fixed Header)

> 처음부터 끝까지 화면 맨 위에 항상 고정되는 헤더

스크롤 위치와 관계없이 화면 최상단에 늘 고정되어 있는 헤더입니다. 문서 흐름에서 분리되므로 본문 상단에 헤더 높이만큼 여백을 함께 둡니다.

- 다른 이름: 상시 고정 헤더, 상단 고정, 고정 상단 바, fixed top bar, pinned header, position fixed
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/fixed-header

**언제 쓰나**
- 전역 탐색, 검색, 알림처럼 어느 위치에서든 즉시 눌러야 할 때
- 헤더 높이가 한 줄(48~56px)로 낮아 본문을 크게 가리지 않을 때
- 스크롤과 무관하게 현재 위치와 주요 도구를 늘 유지해야 하는 대시보드

**쓰면 안 될 때**
- 읽기 중심의 긴 글이나 작은 모바일 화면에서 세로 공간을 최대한 확보해야 할 때
- 상단 배너나 히어로가 지나간 뒤에만 필터·탭을 고정하고 싶을 때
- 여러 줄로 높이가 큰 헤더

**대안 패턴**
- 스티키 헤더 (`sticky-header` → layout.md): 원래 자리에 있다가 상단에 닿을 때만 붙일 때
- 하이브리드 헤더 (`hybrid-header` → layout.md): 아래로 내릴 땐 숨기고 위로 올릴 때만 다시 보일 때
- 하단 고정 버튼 (`sticky-action-bar` → layout.md): 주요 행동을 아래에 고정할 때

**접근성 체크**
- position: fixed는 문서 흐름에서 빠지므로 본문 시작 부분에 헤더 높이만큼 padding-top을 둬 첫 콘텐츠가 가려지지 않게 합니다.
- 앵커 링크나 키보드 초점이 고정 헤더 아래로 가려지지 않도록 scroll-margin-top을 설정합니다.
- 배경이 비치는 헤더는 본문 글자와 겹쳐도 대비가 유지되도록 충분한 불투명도를 둡니다.
- 헤더 안의 제목은 화면 이름이라 h 요소로 둡니다.

**핵심 코드**
- 구현 키워드: position: fixed, Header, Scroll
- 컴포넌트: `templates/fixed-header/FixedHeader.tsx`
- 사용 예: `templates/fixed-header/FixedHeaderDemo.tsx`
- 내보내는 것: useFixedHeaderScroll, FixedHeader

```tsx
export interface FixedHeaderProps {
  readonly title: string;
  readonly action?: ReactNode;
  /** Adds a subtle divider and shadow once content passes underneath. */
  readonly scrolled: boolean;
  /** Keep inside a local scroll box in embedded previews instead of pinning to the viewport. */
  readonly contained?: boolean;
}
```

---

## sticky-header — 스티키 헤더 (Sticky Header)

> 원래 자리에 있다가 상단에 닿는 순간부터 붙는 헤더

상단 배너나 요약 영역 아래 원래 자리에 놓여 있다가, 스크롤해서 화면 상단에 닿으면 그때부터 고정되는 헤더입니다. 해당 구간이 끝나면 함께 밀려 올라갑니다.

- 다른 이름: 도달 시 고정, 스크롤 고정 헤더, 섹션 고정 바, sticky top bar, position sticky
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/sticky-header

**언제 쓰나**
- 상단 배너·프로필·요약 아래에 필터나 섹션 탭을 두고 본문 스크롤 중에만 고정할 때
- 특정 섹션 구간 안에서만 헤더를 붙이고 다음 섹션에서 자연스럽게 넘기고 싶을 때
- 문서 흐름을 깨지 않고 별도 상단 여백 계산 없이 고정 바를 구현할 때

**쓰면 안 될 때**
- 페이지 맨 처음부터 항상 화면 최상단에 고정해야 할 때
- 조상 요소에 overflow: hidden이 걸려 sticky가 동작하지 않는 구조
- 작은 화면에서 여러 줄의 높은 바를 붙일 때

**대안 패턴**
- 고정 헤더 (`fixed-header` → layout.md): 처음부터 끝까지 화면 맨 위에 항상 고정할 때
- 하이브리드 헤더 (`hybrid-header` → layout.md): 아래로 내릴 땐 숨기고 위로 올릴 때만 다시 보일 때
- 하단 고정 버튼 (`sticky-action-bar` → layout.md): 주요 행동을 아래에 고정할 때

**접근성 체크**
- position: sticky는 문서 흐름과 DOM 순서를 유지하므로 읽는 순서가 자연스럽습니다.
- 붙은 헤더가 앵커 이동 시 제목을 가리지 않도록 scroll-margin-top을 둡니다.
- 붙기 전후에 높이 변화가 없도록 설계해 레이아웃 흔들림을 막습니다.
- 헤더 안의 제목은 화면 이름이라 h 요소로 둡니다.

**핵심 코드**
- 구현 키워드: position: sticky, Header, Scroll
- 컴포넌트: `templates/sticky-header/StickyHeader.tsx`
- 사용 예: `templates/sticky-header/StickyHeaderDemo.tsx`
- 내보내는 것: useScrolled, StickyHeader

```tsx
export interface StickyHeaderProps {
  readonly title: string;
  readonly action?: ReactNode;
  /** Adds a divider and shadow once the header docks at the top edge. */
  readonly scrolled: boolean;
}
```

---

## hybrid-header — 하이브리드 헤더 (Hybrid Header)

> 아래로 스크롤할 때 숨기고 위로 올리면 다시 나타나는 헤더

콘텐츠를 아래로 읽을 때는 헤더를 숨겨 화면 공간을 넓히고, 위로 살짝 스크롤하면 즉시 헤더를 다시 보여 주는 절충형 상단 고정 방식입니다.

- 다른 이름: 자동 숨김 헤더, 스크롤 반응 헤더, 스마트 헤더, hide on scroll, headroom header, auto-hide header
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/hybrid-header

**언제 쓰나**
- 모바일 피드·뉴스·검색 목록처럼 아래로 읽는 공간 확보와 빠른 상단 복귀가 모두 필요할 때
- 항상 고정하기엔 화면이 좁지만 맨 위까지 돌아가긴 번거로운 긴 페이지
- 스크롤 방향 전환 임계값(8px 이상)을 둬 미세한 흔들림에 깜빡이지 않게 제어할 때

**쓰면 안 될 때**
- 현재 상태나 필터를 아래로 스크롤하는 중에도 계속 확인해야 할 때
- 짧은 페이지나 데스크톱의 넓은 화면에서 숨김 전환이 오히려 산만할 때
- 사용자가 헤더가 사라진 뒤 다시 찾는 방법을 떠올리기 어려운 도구형 화면

**대안 패턴**
- 고정 헤더 (`fixed-header` → layout.md): 방향과 무관하게 상단 헤더를 늘 보여 줄 때
- 스티키 헤더 (`sticky-header` → layout.md): 상단 배너가 지나간 뒤 구간 내에서만 고정할 때
- 맨 위로 (`back-to-top` → navigation.md): 헤더 대신 처음으로 돌아가는 버튼만 둘 때

**접근성 체크**
- 숨긴 상태에서도 키보드 초점이 헤더 안으로 들어오면 즉시 다시 표시합니다(has-focus-visible).
- 열려 있는 드롭다운·선택 상자가 있을 때는 스크롤로 헤더가 숨지 않게 유지합니다.
- 모션 감소 설정(prefers-reduced-motion)에서는 슬라이드 애니메이션 없이 즉시 전환합니다.
- 헤더 안의 제목은 화면 이름이라 h 요소로 둡니다.

**핵심 코드**
- 구현 키워드: Hybrid, Hide on scroll, Scroll
- 컴포넌트: `templates/hybrid-header/HybridHeader.tsx`
- 사용 예: `templates/hybrid-header/HybridHeaderDemo.tsx`
- 내보내는 것: useHybridHeaderScroll, HybridHeader

```tsx
export interface HybridHeaderProps {
  readonly title: string;
  readonly action?: ReactNode;
  readonly scrolled: boolean;
  readonly hidden: boolean;
}
```

---

## sticky-action-bar — 하단 고정 버튼 (Sticky Action Bar)

> 모바일에서 늘 보이는 주요 버튼

상품 설명을 읽는 동안에도 화면 아래에 가격과 구매 버튼이 남아 있는 패턴입니다. 엄지가 닿는 자리에 있어 바로 행동할 수 있습니다.

- 다른 이름: 하단 CTA, 구매 바, bottom bar, sticky CTA
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/sticky-action-bar

**언제 쓰나**
- 상품, 예약처럼 긴 설명 끝에 행동이 하나 있을 때
- 모바일 화면
- 가격 같은 요약을 함께 보여 줄 때

**쓰면 안 될 때**
- 행동이 여러 개일 때
- 폼 입력 중 키보드가 올라올 때(가리지 않게 숨기기)
- 데스크톱의 넓은 화면(옆에 붙은 요약 상자 사용)

**대안 패턴**
- 플로팅 액션 버튼 (`fab` → button.md): 목록 화면의 대표 행동
- 스티키 헤더 (`sticky-header` → layout.md): 위쪽에 고정할 때

**접근성 체크**
- 홈 표시줄을 피하도록 safe-area-inset-bottom만큼 여백을 둡니다.
- 페이지 끝에 같은 높이의 여백을 둬 마지막 내용이 가려지지 않게 합니다.
- 버튼 결과("담았어요")를 글로 바꿔 보여 줍니다.
- 막대는 문서 순서상 내용 뒤에 있어 읽는 순서가 자연스럽습니다.

**핵심 코드**
- 구현 키워드: Mobile, Safe area
- 컴포넌트: `templates/sticky-action-bar/StickyActionBar.tsx`
- 사용 예: `templates/sticky-action-bar/StickyActionBarDemo.tsx`
- 내보내는 것: StickyActionBar

```tsx
export interface StickyActionBarProps {
  /** Short summary on the left, e.g. the price. */
  readonly summary: ReactNode;
  readonly action: ReactNode;
}
```

---

## split-view — 분할 보기 (Split View)

> 목록과 상세를 나란히

넓은 화면에서는 목록과 상세를 나란히 놓고, 좁은 화면에서는 하나씩 보여 주는 패턴입니다. 창 크기가 아니라 놓인 영역의 폭(컨테이너 쿼리)에 반응합니다.

- 다른 이름: 목록 상세, 마스터 디테일, master-detail, two pane
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/split-view

**언제 쓰나**
- 메일, 메신저, 설정처럼 목록에서 골라 자세히 보는 화면
- 항목을 빠르게 옮겨 가며 볼 때
- 태블릿, 데스크톱

**쓰면 안 될 때**
- 상세가 아주 길고 집중해야 할 때(별도 화면)
- 목록이 몇 개뿐일 때
- 모바일만 쓰는 서비스(목록 → 상세 이동)

**대안 패턴**
- 사이드바 레이아웃 (`sidebar-layout` → layout.md): 메뉴와 본문을 나눌 때
- 뒤로 가기 (`back-navigation` → navigation.md): 좁은 화면에서 목록으로 돌아올 때

**접근성 체크**
- 좁은 화면에서는 보이지 않는 쪽을 display: none으로 숨겨 키보드와 보조 기술에서도 빠집니다.
- 상세에는 "목록"으로 돌아가는 버튼을 둡니다.
- 고른 항목은 aria-current로 표시합니다.
- 컨테이너 쿼리라 패널 안에 넣어도 같은 규칙으로 동작합니다.

**핵심 코드**
- 구현 키워드: Container queries, Responsive
- 컴포넌트: `templates/split-view/SplitView.tsx`
- 사용 예: `templates/split-view/SplitViewDemo.tsx`
- 내보내는 것: SplitView

```tsx
export interface SplitViewProps {
  readonly list: ReactNode;
  readonly detail: ReactNode;
  /** On narrow containers only one pane shows; this picks which. */
  readonly showDetail: boolean;
  readonly onBack: () => void;
  readonly backLabel?: string;
}
```

---

## sidebar-layout — 사이드바 레이아웃 (Sidebar Layout)

> 메뉴와 본문 두 단

왼쪽에 메뉴, 오른쪽에 본문을 두는 두 단 구성입니다. 좁아지면 메뉴가 본문 위의 가로 줄로 옮겨 갑니다.

- 다른 이름: 두 단 레이아웃, 메뉴 본문, two column, app shell
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/sidebar-layout

**언제 쓰나**
- 설정, 관리 도구, 문서처럼 메뉴가 여러 개인 화면
- 메뉴를 늘 보여 줘야 할 때
- 넓은 화면 중심의 서비스

**쓰면 안 될 때**
- 메뉴가 몇 개뿐일 때(상단 내비게이션 사용)
- 읽기 중심의 콘텐츠
- 모바일 중심(하단 탭 바 사용)

**대안 패턴**
- 사이드바 (`sidebar-navigation` → navigation.md): 메뉴 자체의 구성
- 분할 보기 (`split-view` → layout.md): 목록과 상세를 나눌 때

**접근성 체크**
- 메뉴는 이름이 있는 nav, 본문은 main 랜드마크입니다.
- 좁아져도 DOM 순서는 메뉴 → 본문 그대로라 읽는 순서가 같습니다.
- 현재 메뉴는 aria-current="page"로 표시합니다.
- 컨테이너 쿼리로 놓인 영역 폭에 맞춰 바뀝니다.

**핵심 코드**
- 구현 키워드: Landmark, Container queries
- 컴포넌트: `templates/sidebar-layout/SidebarLayout.tsx`
- 사용 예: `templates/sidebar-layout/SidebarLayoutDemo.tsx`
- 내보내는 것: SidebarLayout

```tsx
export interface SidebarLayoutProps {
  readonly sidebar: ReactNode;
  readonly children: ReactNode;
  readonly sidebarLabel?: string;
}
```

---

## responsive-grid — 반응형 그리드 (Responsive Grid)

> 폭에 따라 열 수가 바뀌는 격자

칸의 최소 폭만 정해 두면 들어갈 수 있는 만큼 열이 자동으로 생기는 격자입니다. 중단점 없이 어떤 폭에서도 칸이 고르게 채워집니다.

- 다른 이름: 자동 열 그리드, auto-fill grid, fluid grid, responsive columns
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/responsive-grid

**언제 쓰나**
- 상품, 사진, 카드처럼 같은 크기의 항목이 반복될 때
- 화면 폭이 다양할 때
- 중단점을 따로 관리하고 싶지 않을 때

**쓰면 안 될 때**
- 항목 크기가 서로 달라야 할 때(벤토 그리드나 메이슨리 사용)
- 열 수가 디자인상 고정돼야 할 때
- 표처럼 행과 열을 비교할 때

**대안 패턴**
- 카드 그리드 (`card-grid` → layout.md): 카드 안의 줄을 맞출 때
- 메이슨리 (`masonry-grid` → card-gallery.md): 높이가 다른 항목

**접근성 체크**
- DOM 순서가 곧 보이는 순서라 읽는 순서가 어긋나지 않습니다.
- 목록에 이름을 붙여 항목 수가 함께 읽힙니다.
- 확대해도 열이 줄어들 뿐 내용이 잘리지 않습니다(WCAG 1.4.10).
- repeat(auto-fill, minmax())만 쓰고 JavaScript가 필요 없습니다.

**핵심 코드**
- 구현 키워드: CSS grid, Reflow
- 컴포넌트: `templates/responsive-grid/ResponsiveGrid.tsx`
- 사용 예: `templates/responsive-grid/ResponsiveGridDemo.tsx`
- 내보내는 것: ResponsiveGrid

```tsx
export interface ResponsiveGridProps {
  readonly children: ReactNode;
  /** Narrowest a column may get, in px; the number of columns follows from the width. */
  readonly minColumn?: number;
  readonly label: string;
}
```

---

## bento-grid — 벤토 그리드 (Bento Grid)

> 크기가 다른 칸을 맞춰 채우기

크기가 다른 타일을 도시락처럼 빈틈없이 채워 기능이나 특징을 소개하는 패턴입니다. 가장 큰 칸이 핵심을, 작은 칸이 보조 내용을 맡습니다.

- 다른 이름: 벤토 레이아웃, 타일 그리드, bento layout, feature tiles
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/bento-grid
- 이름의 유래: 칸칸이 나뉜 일본 도시락(벤토) 상자처럼 크기가 다른 칸을 한 판에 담는 배치라 붙은 이름이에요. 애플 제품 소개 화면에서 자주 쓰이며 널리 알려졌어요.

**언제 쓰나**
- 제품 소개 페이지의 기능 모음
- 중요도가 다른 정보를 한 화면에 묶을 때
- 넓은 화면

**쓰면 안 될 때**
- 항목 중요도가 모두 같을 때(반응형 그리드 사용)
- 읽는 순서가 중요한 설명(목록 사용)
- 좁은 화면에서 칸이 너무 작아질 때(한 열로 쌓기)

**대안 패턴**
- 반응형 그리드 (`responsive-grid` → layout.md): 같은 크기의 칸
- 매거진 레이아웃 (`magazine-layout` → layout.md): 대표 콘텐츠와 보조 콘텐츠

**접근성 체크**
- DOM 순서를 읽는 순서로 두고, 칸 크기는 grid span으로만 바꿉니다.
- 가장 중요한 내용을 가장 큰 칸이자 첫 번째 칸에 둡니다.
- 타일 안의 글과 배경 대비를 지킵니다.
- 좁은 화면에서는 한 열로 쌓아 확대해도 읽기 쉽게 합니다.

**핵심 코드**
- 구현 키워드: CSS grid, Marketing
- 컴포넌트: `templates/bento-grid/BentoGrid.tsx`
- 사용 예: `templates/bento-grid/BentoGridDemo.tsx`
- 내보내는 것: BentoGrid

---

## safe-area — 안전 영역 (Safe Area)

> 노치와 홈 바를 피하는 여백

휴대폰의 노치, 둥근 모서리, 홈 표시줄에 내용이 가리지 않도록 env(safe-area-inset-*)만큼 여백을 주는 패턴입니다.

- 다른 이름: 노치 여백, 홈 바 여백, safe area insets, viewport-fit
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/safe-area

**언제 쓰나**
- 화면 끝까지 쓰는 모바일 웹, PWA
- 위아래에 고정된 헤더와 입력창이 있을 때
- 가로 모드에서 옆 노치를 피해야 할 때

**쓰면 안 될 때**
- 데스크톱 전용 화면
- 브라우저 주소창이 늘 보이는 일반 페이지(이미 안전합니다)
- 모든 요소에 무조건 적용할 때(필요한 가장자리에만)

**대안 패턴**
- 하단 고정 버튼 (`sticky-action-bar` → layout.md): 아래 여백을 함께 처리하는 버튼 막대

**접근성 체크**
- viewport 메타에 viewport-fit=cover를 넣어야 값이 채워집니다.
- max()로 최소 여백을 둬 노치가 없는 기기에서도 답답하지 않게 합니다.
- 필요한 가장자리에만 여백을 줘 내용 공간을 아낍니다.
- 가로 모드에서는 left와 right 여백도 확인합니다.

**핵심 코드**
- 구현 키워드: env(), Mobile
- 컴포넌트: `templates/safe-area/SafeArea.tsx`
- 사용 예: `templates/safe-area/SafeAreaDemo.tsx`
- 내보내는 것: SafeArea

```tsx
export interface SafeAreaProps {
  readonly children: ReactNode;
  /** Which edges to pad. */
  readonly edges?: readonly ("top" | "bottom" | "left" | "right")[];
  readonly className?: string;
}
```

---

## hero-section — 히어로 섹션 (Hero Section)

> 화면 첫 영역에 핵심 제목과 주요 행동 배치

방문자가 처음 보는 영역에 무엇을 하는 서비스인지 한 줄 제목과 한 문장 설명, 하나의 주요 버튼으로 보여 주는 패턴입니다.

- 다른 이름: 첫 화면, 메인 비주얼, hero, above the fold
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/hero-section

**언제 쓰나**
- 랜딩 페이지, 제품 소개 페이지의 첫 화면
- 한 가지 행동으로 이끌고 싶을 때
- 핵심 메시지가 분명할 때

**쓰면 안 될 때**
- 로그인한 사용자의 작업 화면(바로 할 일을 보여 주기)
- 행동이 여러 개로 나뉠 때
- 꾸밈 이미지만 크고 정보가 없을 때

**대안 패턴**
- Z 패턴 (`z-pattern` → layout.md): 단순한 화면에서 시선 흐름을 설계할 때
- 벤토 그리드 (`bento-grid` → layout.md): 기능을 여러 칸으로 소개할 때

**접근성 체크**
- 제목은 페이지의 h1입니다.
- 주요 버튼은 하나만 두고 보조 행동은 덜 강조합니다.
- 비주얼은 장식이라 aria-hidden입니다.
- text-balance로 제목 줄바꿈을 고르게 합니다.

**핵심 코드**
- 구현 키워드: Landing page, h1
- 컴포넌트: `templates/hero-section/HeroSection.tsx`
- 사용 예: `templates/hero-section/HeroSectionDemo.tsx`
- 내보내는 것: HeroSection

```tsx
export interface HeroSectionProps {
  readonly title: string;
  readonly description: string;
  readonly primary: ReactNode;
  readonly secondary?: ReactNode;
  /** Decorative visual on the side. */
  readonly visual?: ReactNode;
}
```

---

## card-grid — 카드 그리드 (Card Grid)

> 반복되는 카드를 일정한 격자로 배치

같은 모양의 카드를 일정한 격자에 놓고, 제목 길이가 달라도 버튼 줄이 맞도록 카드 안을 세로로 정렬하는 패턴입니다.

- 다른 이름: 카드 목록, 상품 그리드, card list, product grid
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/card-grid

**언제 쓰나**
- 상품, 요금제, 글 목록처럼 같은 구조가 반복될 때
- 카드 아래쪽 버튼을 줄 맞춰 보여 줄 때
- 열 수가 폭에 따라 바뀔 때

**쓰면 안 될 때**
- 카드 높이가 크게 다를 때(메이슨리 사용)
- 비교할 값이 많을 때(표 사용)
- 카드가 한두 개뿐일 때

**대안 패턴**
- 반응형 그리드 (`responsive-grid` → layout.md): 단순한 칸 배치
- 카드 (`card` → card-gallery.md): 카드 하나의 구성

**접근성 체크**
- 카드 목록은 이름이 있는 ul이라 항목 수가 함께 읽힙니다.
- 카드를 flex 세로 배치로 두고 버튼에 mt-auto를 줘 줄을 맞춥니다.
- 열 수는 컨테이너 폭에 따라 바뀌고 DOM 순서는 유지됩니다.
- 버튼 이름이 같다면 aria-label로 어떤 상품인지 덧붙입니다.

**핵심 코드**
- 구현 키워드: CSS grid, Flexbox
- 컴포넌트: `templates/card-grid/CardGrid.tsx`
- 사용 예: `templates/card-grid/CardGridDemo.tsx`
- 내보내는 것: CardGrid

```tsx
export interface CardGridProps {
  readonly label: string;
  readonly children: ReactNode;
  /** Columns on a wide container. */
  readonly columns?: 2 | 3;
}
```

---

## dashboard-layout — 대시보드 레이아웃 (Dashboard Layout)

> 지표 카드와 차트를 읽는 순서대로 배치

가장 중요한 숫자를 맨 위 카드로, 그 흐름을 보여 주는 차트를 가운데, 자세한 표를 아래에 두는 대시보드 구성입니다. 기간을 바꾸면 모두 함께 바뀝니다.

- 다른 이름: 관리자 대시보드, 지표 화면, dashboard, KPI layout
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/dashboard-layout
- 이름의 유래: 원래는 마차 앞에서 튀어 오르는(dash) 흙탕물을 막던 판을 가리켰어요. 자동차 계기판을 거쳐, 여러 상태를 한눈에 보는 화면이라는 뜻이 됐어요.

**언제 쓰나**
- 매출, 방문 같은 지표를 정기적으로 확인하는 화면
- 요약 → 추이 → 상세 순서로 읽혀야 할 때
- 기간을 바꿔 비교할 때

**쓰면 안 될 때**
- 지표가 한두 개뿐일 때(카드 하나로 충분)
- 작업이 중심인 화면
- 모든 차트를 같은 크기로 늘어놓을 때(중요도가 사라짐)

**대안 패턴**
- 데이터 테이블 (`data-table` → list-table.md): 상세 숫자를 비교할 때
- 벤토 그리드 (`bento-grid` → layout.md): 중요도가 다른 칸을 묶을 때

**접근성 체크**
- 지표 카드는 목록이라 개수가 함께 읽히고, 변화는 "증가/감소"를 글로 씁니다.
- 화살표와 색은 보조 수단이라 aria-hidden입니다.
- 차트에는 figcaption으로 무엇을 보여 주는지 씁니다.
- 기간 버튼은 aria-pressed로 상태를 알립니다.

**핵심 코드**
- 구현 키워드: Data, Reading order
- 컴포넌트: `templates/dashboard-layout/DashboardLayout.tsx`
- 사용 예: `templates/dashboard-layout/DashboardLayoutDemo.tsx`
- 내보내는 것: DashboardLayout

```tsx
export interface DashboardLayoutProps {
  readonly metrics: readonly Metric[];
  readonly chart: ReactNode;
  readonly detail: ReactNode;
  readonly toolbar?: ReactNode;
}
```

---

## magazine-layout — 매거진 레이아웃 (Magazine Layout)

> 대표 콘텐츠와 보조 콘텐츠를 크기와 위치로 구분

대표 기사 하나를 크게, 나머지를 작게 옆에 쌓아 크기와 위치로 중요도를 보여 주는 편집형 레이아웃입니다. 좁아지면 대표 기사부터 한 줄로 쌓입니다.

- 다른 이름: 에디토리얼 레이아웃, 뉴스 레이아웃, editorial layout, lead story
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/magazine-layout

**언제 쓰나**
- 매거진, 뉴스, 블로그 첫 화면
- 대표 콘텐츠가 분명할 때
- 이미지가 있는 콘텐츠

**쓰면 안 될 때**
- 모든 글이 같은 중요도일 때(카드 그리드 사용)
- 시간순 목록이 중요한 경우(리스트 사용)
- 이미지가 없는 글

**대안 패턴**
- 카드 그리드 (`card-grid` → layout.md): 같은 중요도의 글
- 벤토 그리드 (`bento-grid` → layout.md): 기능 소개

**접근성 체크**
- DOM 순서가 대표 기사 → 보조 기사라 보이는 순서와 같습니다.
- 제목이 링크이고 각 기사는 article로 묶습니다.
- 이미지는 장식이라 aria-hidden이고 제목으로 내용을 전합니다.
- 좁은 화면에서는 한 열로 쌓아 확대해도 읽기 쉽습니다.

**핵심 코드**
- 구현 키워드: Editorial, Container queries
- 컴포넌트: `templates/magazine-layout/MagazineLayout.tsx`
- 사용 예: `templates/magazine-layout/MagazineLayoutDemo.tsx`
- 내보내는 것: MagazineLayout

```tsx
export interface MagazineLayoutProps {
  readonly lead: MagazineStory;
  readonly stories: readonly MagazineStory[];
  readonly onOpen?: (story: MagazineStory) => void;
}
```

---

## z-pattern — Z 패턴 (Z-pattern)

> 단순한 화면에서 시선이 좌우로 이어지도록 정보 배치

정보가 적은 화면에서 시선이 왼쪽 위 → 오른쪽 위 → 왼쪽 아래 → 오른쪽 아래로 흐르는 Z 모양을 따라 요소를 놓는 패턴입니다. 마지막 지점에 주요 행동을 둡니다.

- 다른 이름: Z 레이아웃, 시선 흐름, z layout, scanning pattern
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/z-pattern

**언제 쓰나**
- 랜딩 페이지 첫 화면처럼 요소가 적은 화면
- 주요 행동으로 시선을 끝맺고 싶을 때
- 광고, 배너

**쓰면 안 될 때**
- 글이 많은 화면(F 패턴처럼 읽힘)
- 목록, 표
- 요소가 많아 흐름이 흐려질 때

**대안 패턴**
- F 패턴 (`f-pattern` → layout.md): 글이 많은 화면의 F자 시선 흐름
- 히어로 섹션 (`hero-section` → layout.md): 제목과 행동 중심의 첫 화면

**접근성 체크**
- DOM 순서를 Z 흐름과 같게 둬 읽는 순서와 보이는 순서가 같습니다.
- 시선 흐름 표시는 장식이라 aria-hidden입니다.
- 주요 행동은 실제 버튼이고 마지막에 옵니다.
- 격자 배치만 쓰고 절대 위치를 피해 확대해도 겹치지 않습니다.

**핵심 코드**
- 구현 키워드: Visual hierarchy, CSS grid
- 컴포넌트: `templates/z-pattern/ZPattern.tsx`
- 사용 예: `templates/z-pattern/ZPatternDemo.tsx`
- 내보내는 것: ZPattern

```tsx
export interface ZPatternProps {
  /** Top left: who this is (logo). */
  readonly brand: ReactNode;
  /** Top right: a secondary action (로그인). */
  readonly topAction: ReactNode;
  /** Middle: the message the eye crosses on the diagonal. */
  readonly message: ReactNode;
  /** Bottom left: supporting visual or proof. */
  readonly visual: ReactNode;
  /** Bottom right: the main action, where the Z ends. */
  readonly mainAction: ReactNode;
}
```

---

## f-pattern — F 패턴 (F-pattern)

> 글이 많은 화면에서 위쪽 두 줄과 왼쪽 축을 따라 핵심 키워드를 배치

검색 결과·블로그·문서처럼 텍스트가 많은 화면에서 사람이 위쪽을 가로로 두 번 훑고 왼쪽 가장자리를 따라 내려가는 F 모양 시선 흐름에 맞춰 제목과 핵심 단어를 앞쪽에 배치하는 패턴입니다.

- 다른 이름: F 레이아웃, F형 시선 흐름, 읽기 패턴, f layout, f-shaped reading
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/f-pattern

**언제 쓰나**
- 검색 결과, 뉴스 피드, 기술 문서처럼 텍스트 항목이 많은 화면
- 독자가 문단을 전부 읽지 않고 소제목과 첫 단어로 원하는 항목을 골라낼 때
- 핵심 결론을 맨 위 두 줄에, 각 항목의 구분 키워드를 왼쪽 앞에 배치할 때

**쓰면 안 될 때**
- 요소가 적은 랜딩 페이지나 프로모션 배너(Z 패턴이 더 적합)
- 이미지 중심의 갤러리나 메이슨리 그리드
- 모든 항목에 같은 서두를 반복해 왼쪽 축에서 구분이 안 될 때

**대안 패턴**
- Z 패턴 (`z-pattern` → layout.md): 요소가 적은 랜딩 화면의 시선 흐름
- 매거진 레이아웃 (`magazine-layout` → layout.md): 대표 기사와 보조 콘텐츠를 크기와 위치로 구분할 때

**접근성 체크**
- 제목 계층(h3, h4)과 목록(ul, li) 구조를 그대로 써 스크린 리더 탐색과 시각적 스캔 순서를 일치시킵니다.
- 시선 흐름 표시는 장식 요소이므로 aria-hidden을 붙입니다.
- 핵심 키워드를 각 제목의 첫 1~2단어에 두면 음성 읽기나 확대 환경에서도 빠르게 파악됩니다.
- 줄 길이를 과도하게 넓히지 않고 왼쪽 정렬을 유지해 읽기 피로를 줄입니다.

**핵심 코드**
- 구현 키워드: Visual hierarchy, Scanning, CSS grid
- 컴포넌트: `templates/f-pattern/FPattern.tsx`
- 사용 예: `templates/f-pattern/FPatternDemo.tsx`
- 내보내는 것: FPattern

```tsx
export interface FPatternProps {
  /** Top horizontal bar: the main headline scanned across the full width. */
  readonly headline: ReactNode;
  /** Second horizontal bar: lead copy or key summary scanned slightly shorter. */
  readonly lead: ReactNode;
  /** Vertical left spine: scannable headings with keywords front-loaded on the left. */
  readonly items: readonly FPatternItem[];
}
```

---

## full-bleed — 풀블리드 (Full Bleed)

> 이미지나 배경을 화면 가장자리까지 확장

글은 읽기 좋은 폭에 두고, 사진이나 배경만 화면 가장자리까지 넓게 펼치는 패턴입니다. 이름 붙인 그리드 줄을 써서 음수 여백 없이 만듭니다.

- 다른 이름: 가장자리까지, 와이드 이미지, edge to edge, breakout
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/full-bleed

**언제 쓰나**
- 기사 중간의 큰 사진, 지도, 인용 배경
- 글 폭은 좁게 유지하면서 시각적 쉼표를 줄 때
- 랜딩 페이지의 섹션 배경

**쓰면 안 될 때**
- 사진이 작아 늘리면 흐려질 때
- 글 폭이 이미 화면 전체일 때
- 표나 코드처럼 넓어지면 읽기 어려운 내용

**대안 패턴**
- 히어로 섹션 (`hero-section` → layout.md): 첫 화면의 큰 비주얼

**접근성 체크**
- 글은 읽기 좋은 폭(약 60자)을 지켜 줄이 너무 길어지지 않습니다.
- 100vw를 쓰지 않아 가로 스크롤바가 생기지 않습니다.
- 장식 이미지는 aria-hidden, 정보가 있는 이미지는 대체 텍스트를 둡니다.
- DOM 순서는 그대로라 읽는 흐름이 끊기지 않습니다.

**핵심 코드**
- 구현 키워드: CSS grid, Typography
- 컴포넌트: `templates/full-bleed/FullBleed.tsx`
- 사용 예: `templates/full-bleed/FullBleedDemo.tsx`
- 내보내는 것: FullBleedLayout, Bleed

---

## resizable-split-pane — 크기 조절 패널 (Resizable Split Pane)

> 구분선을 끌거나 방향키로 두 패널의 너비 비율을 직접 조절하는 분할 레이아웃

나란히 놓인 두 영역 사이에 드래그와 키보드로 움직일 수 있는 구분선(separator)을 두어, 사용자가 작업에 맞게 좌우 폭을 조절할 수 있게 하는 레이아웃 패턴입니다.

- 다른 이름: 리사이즈 분할 패널, 드래그 패널 분할, 스플리터, split pane, resizable panels, 구분선 끌어서 패널 너비 조절
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/resizable-split-pane

**언제 쓰나**
- IDE, 메일 클라이언트, 문서 도구처럼 사용자가 작업 성격에 따라 좌우 패널 비중을 직접 조절해야 할 때
- 긴 파일 이름이나 미리보기를 보려고 탐색 패널을 넓혔다가 다시 줄이는 반복 작업이 많을 때
- 최소·최대 폭 제한 안에서 레이아웃이 깨지지 않게 유연한 분할을 제공할 때

**쓰면 안 될 때**
- 고정 비율만으로도 충분한 일반 콘텐츠 페이지
- 드래그 조절이 불편한 좁은 모바일 화면(단일 화면 전환으로 대체)

**대안 패턴**
- 분할 보기 (`split-view` → layout.md): 크기 조절 없이 고정 비율로 목록과 상세를 나란히 둘 때
- 사이드바 (`sidebar-navigation` → navigation.md): 탐색 메뉴만 접고 펼치면 충분할 때

**접근성 체크**
- 구분선 핸들에 role="separator", tabIndex={0}, aria-orientation, aria-valuemin/max/valuenow를 모두 지정합니다.
- 마우스 드래그뿐 아니라 좌우(또는 상하) 방향키로 비율을 조절할 수 있게 합니다.
- 최소·최대 폭을 제한해 한쪽 패널이 완전히 찌그러져 내용을 읽지 못하는 상태를 막습니다.

**핵심 코드**
- 구현 키워드: Separator, Split pane, Keyboard resize
- 컴포넌트: `templates/resizable-split-pane/ResizableSplitPane.tsx`
- 사용 예: `templates/resizable-split-pane/ResizableSplitPaneDemo.tsx`
- 내보내는 것: ResizableSplitPane

```tsx
export interface ResizableSplitPaneProps {
  /** Left pane percentage width between `min` and `max`. */
  readonly ratio: number;
  readonly min?: number;
  readonly max?: number;
  readonly onChange: (nextRatio: number) => void;
  readonly left: ReactNode;
  readonly right: ReactNode;
}
```
