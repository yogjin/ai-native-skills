# 로딩 (loading)

기다리는 동안 보여 주는 화면. 구분: 컴포넌트. 항목 9개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `skeleton` 스켈레톤: 실제 콘텐츠 모양의 회색 자리로 보여주는 로딩 상태
- `spinner` 스피너: 완료 시점을 알 수 없는 짧은 작업의 대기 상태
- `progress-bar` 프로그레스 바: 완료할 양을 알 때 현재 진행률을 표시
- `progress-ring` 원형 진행률: 공간이 좁을 때의 진행률
- `optimistic-ui` 낙관적 업데이트: 응답 전에 결과부터 보여 주기
- `delayed-spinner` 지연 표시 로더: 짧은 대기에는 아예 안 뜨는 로더
- `loading-overlay` 로딩 오버레이: 영역 전체를 막는 로딩
- `blur-up-image` 흐린 이미지 로딩: 흐린 미리보기에서 선명해지는 이미지
- `top-loading-bar` 상단 로딩 바: 페이지를 이동할 때 화면 상단의 가는 막대로 로딩 상태 표시

---
## skeleton — 스켈레톤 (Skeleton)

> 실제 콘텐츠 모양의 회색 자리로 보여주는 로딩 상태

데이터를 불러오는 동안 실제 콘텐츠와 비슷한 모양의 회색 블록을 먼저 보여주는 패턴입니다. 화면 구조를 미리 알려주어 기다림이 짧게 느껴지고, 로딩 후 레이아웃이 덜 흔들립니다.

- 다른 이름: 스켈레톤 로딩, 로딩 자리, placeholder, shimmer, 로딩, 로딩 중에 회색 박스 보여주기, 내용이 뜨기 전에 자리 표시
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/skeleton
- 이름의 유래: 건물의 골조처럼 콘텐츠의 뼈대(skeleton)만 먼저 그려 둔다는 뜻이에요. 2013년 루크 로블르스키(Luke Wroblewski)가 모바일 앱 Polar를 만들며 스피너 대신 쓰는 방법으로 '스켈레톤 스크린'을 소개하면서 이름이 퍼졌어요.

**언제 쓰나**
- 카드, 목록, 프로필처럼 모양이 예측 가능한 콘텐츠를 불러올 때
- 로딩 시간이 대략 0.3~3초 정도일 때
- 페이지 첫 진입에서 레이아웃 이동을 줄이고 싶을 때

**쓰면 안 될 때**
- 파일 업로드처럼 진행률을 알 수 있는 작업일 때(프로그레스 바 사용)
- 버튼 클릭 후 짧은 처리처럼 작은 영역의 대기일 때(스피너 사용)
- 실제 레이아웃과 전혀 다른 모양의 자리 표시일 때

**대안 패턴**
- Spinner: 작은 영역이나 짧은 처리
- Progress Bar: 진행률을 알 수 있는 긴 작업
- 빈 화면 (`empty-state` → empty-error.md): 불러온 결과가 없을 때

**접근성 체크**
- 회색 블록은 aria-hidden으로 숨기고, 대신 role="status"로 로딩 문구를 한 번 읽어줍니다.
- 로딩 중인 영역에 aria-busy를 설정합니다.
- pulse 애니메이션은 prefers-reduced-motion에서 멈춥니다.

**핵심 코드**
- 구현 키워드: aria-busy, Reduced motion
- 컴포넌트: `templates/skeleton/Skeleton.tsx`
- 사용 예: `templates/skeleton/SkeletonDemo.tsx`
- 내보내는 것: Skeleton, SkeletonRegion

```tsx
export interface SkeletonRegionProps {
  readonly loading: boolean;
  /** Placeholder layout shown while loading. */
  readonly fallback: ReactNode;
  readonly children: ReactNode;
  /** Announced once to screen reader users while loading. */
  readonly loadingLabel?: string;
}
```

---

## spinner — 스피너 (Spinner)

> 완료 시점을 알 수 없는 짧은 작업의 대기 상태

작은 영역에서 얼마나 남았는지 계산하기 어려운 작업이 진행 중임을 표시합니다. 화면을 다시 불러오는 예시에서 작업이 완료되면 결과 안내로 바뀝니다.

- 다른 이름: 로딩 아이콘, Activity Indicator
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/spinner

**언제 쓰나**
- 새로고침이나 단일 요청이 처리되는 동안

**쓰면 안 될 때**
- 완료 비율을 계산할 수 있는 업로드나 다운로드

**대안 패턴**
- 스켈레톤 (`skeleton` → loading.md): 불러올 콘텐츠의 구조를 이미 알 때

**접근성 체크**
- 아이콘의 회전과 별도로 실제 대기 문구를 상태로 읽습니다.
- 동작 줄이기 설정에서는 아이콘이 회전하지 않습니다.

**핵심 코드**
- 컴포넌트: `templates/spinner/Spinner.tsx`
- 사용 예: `templates/spinner/SpinnerDemo.tsx`
- 내보내는 것: Spinner

---

## progress-bar — 프로그레스 바 (Progress Bar)

> 완료할 양을 알 때 현재 진행률을 표시

파일 업로드 같은 작업의 진행률을 연속적인 막대로 표시합니다. 완료되면 100%와 결과를 함께 보여 줍니다.

- 다른 이름: 진행 바, 진행률
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/progress-bar

**언제 쓰나**
- 총 작업량이 알려진 업로드나 처리 상태를 표시할 때

**쓰면 안 될 때**
- 현재 진행률을 측정할 수 없는 요청

**대안 패턴**
- 스피너 (`spinner` → loading.md): 진행률을 계산할 수 없는 짧은 작업

**접근성 체크**
- 네이티브 progress에 이름을 부여하고, 완료 시 텍스트로도 알립니다.

**핵심 코드**
- 컴포넌트: `templates/progress-bar/ProgressBar.tsx`
- 사용 예: `templates/progress-bar/ProgressBarDemo.tsx`
- 내보내는 것: ProgressBar

---

## progress-ring — 원형 진행률 (Progress Ring)

> 공간이 좁을 때의 진행률

진행률을 원의 둘레로 보여 주는 패턴입니다. 막대를 놓기 어려운 카드 모서리나 썸네일 위에서도 얼마나 끝났는지 한눈에 보여 줍니다.

- 다른 이름: 원형 프로그레스, 도넛 진행률, circular progress, progress circle
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/progress-ring

**언제 쓰나**
- 카드, 아이콘, 썸네일처럼 가로 공간이 좁은 곳
- 백업, 동기화처럼 진행률을 정확히 알 수 있는 작업
- 여러 항목의 진행 상태를 나란히 보여 줄 때

**쓰면 안 될 때**
- 진행률을 알 수 없는 작업(스피너 사용)
- 넓은 영역에서 정확한 비교가 필요할 때(진행 바가 더 읽기 쉽습니다)
- 목표 대비 달성률처럼 진행이 아닌 수치(도넛 차트 사용)

**대안 패턴**
- 프로그레스 바 (`progress-bar` → loading.md): 가로 공간이 충분할 때
- 스피너 (`spinner` → loading.md): 얼마나 남았는지 알 수 없을 때

**접근성 체크**
- role="progressbar"와 aria-valuenow로 현재 값을 알리고, aria-label로 무엇의 진행인지 밝힙니다.
- 가운데 퍼센트 숫자는 값과 중복되므로 aria-hidden으로 둡니다.
- 완료 색(초록)만으로 끝났음을 전하지 않도록 "백업 완료" 문구를 함께 보여 줍니다.
- 호 길이 변화는 동작 줄이기 설정에서 전환 없이 바뀝니다.

**핵심 코드**
- 구현 키워드: progressbar, SVG
- 컴포넌트: `templates/progress-ring/ProgressRing.tsx`
- 사용 예: `templates/progress-ring/ProgressRingDemo.tsx`
- 내보내는 것: ProgressRing

```tsx
export interface ProgressRingProps {
  /** 0–100. */
  readonly value: number;
  /** What is progressing, e.g. "사진 백업". Read as the progressbar's name. */
  readonly label: string;
  /** Outer size in px. */
  readonly size?: number;
  readonly strokeWidth?: number;
  /** How long the arc takes to reach a new value; match it to the update interval. */
  readonly smoothMs?: number;
}
```

---

## optimistic-ui — 낙관적 업데이트 (Optimistic UI)

> 응답 전에 결과부터 보여 주기

서버 응답을 기다리지 않고 성공했다고 가정해 결과를 먼저 보여 주는 패턴입니다. 요청이 실패하면 원래 상태로 되돌리고 짧게 알려 줍니다. 좋아요처럼 거의 실패하지 않는 작업을 즉각적으로 느끼게 합니다.

- 다른 이름: 낙관적 UI, 즉시 반영, optimistic update, useOptimistic
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/optimistic-ui

**언제 쓰나**
- 좋아요, 북마크, 체크처럼 거의 항상 성공하는 가벼운 작업
- 응답을 기다리는 시간이 반응이 느리다는 인상을 줄 때
- 실패해도 되돌리기 쉬운 작업

**쓰면 안 될 때**
- 결제, 송금처럼 결과가 확정돼야 의미가 있는 작업
- 서버에서 값이 바뀌어 돌아오는 작업(주문 번호 발급 등)
- 실패가 잦은 작업(계속 되돌아가면 더 혼란스럽습니다)

**대안 패턴**
- 스피너 (`spinner` → loading.md): 결과가 확정될 때까지 기다리게 해야 할 때
- 되돌리기 (`undo` → feedback.md): 먼저 반영하되 사용자가 직접 취소할 기회를 줄 때

**접근성 체크**
- 버튼의 aria-pressed가 바로 바뀌어 스크린 리더도 즉시 새 상태를 읽습니다.
- 실패하면 role="status" 문구("좋아요를 반영하지 못했어요")로 되돌아간 이유를 알립니다.
- 숫자가 되돌아가는 것만으로 실패를 전하지 않습니다.
- React 19의 useOptimistic으로 요청이 끝나면 확정된 값으로 자연스럽게 돌아갑니다.

**핵심 코드**
- 구현 키워드: useOptimistic, aria-pressed
- 컴포넌트: `templates/optimistic-ui/OptimisticLikeButton.tsx`
- 사용 예: `templates/optimistic-ui/OptimisticUiDemo.tsx`
- 내보내는 것: OptimisticLikeButton

```tsx
export interface OptimisticLikeButtonProps {
  /** Confirmed state from the server. */
  readonly liked: boolean;
  readonly count: number;
  /** Saves the new state. Resolve to confirm it; reject to roll the button back. */
  readonly onChange: (liked: boolean) => Promise<void>;
  readonly label?: string;
  readonly errorText?: string;
}
```

---

## delayed-spinner — 지연 표시 로더 (Delayed Spinner)

> 짧은 대기에는 아예 안 뜨는 로더

기다림이 일정 시간을 넘을 때만 스피너를 보여 주는 패턴입니다. 빨리 끝나는 요청에서는 스피너가 깜빡이지 않고, 한번 나타난 스피너는 최소 시간 동안 유지해 번쩍이지 않습니다.

- 다른 이름: 지연 스피너, 깜빡임 없는 로더, spinner delay, deferred loading
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/delayed-spinner

**언제 쓰나**
- 대부분 빠르지만 가끔 느려지는 요청
- 스피너가 잠깐 나타났다 사라지는 깜빡임이 거슬릴 때
- 필터나 탭 전환처럼 자주 반복되는 불러오기

**쓰면 안 될 때**
- 항상 오래 걸리는 작업(처음부터 진행 상태를 보여 주기)
- 버튼을 누른 직후 반응이 없으면 다시 누르게 되는 곳(버튼 상태를 바로 바꾸기)
- 레이아웃을 미리 잡아야 하는 목록(스켈레톤 사용)

**대안 패턴**
- 스피너 (`spinner` → loading.md): 기다림이 항상 눈에 띌 만큼 길 때
- 스켈레톤 (`skeleton` → loading.md): 불러올 내용의 자리를 미리 보여 줄 때

**접근성 체크**
- 스피너는 role="status"와 "불러오는 중" 문구로 나타날 때만 읽힙니다.
- 짧은 요청에서는 아무 알림도 하지 않아 스크린 리더 사용자도 불필요한 안내를 듣지 않습니다.
- 최소 표시 시간으로 빠르게 깜빡이는 화면을 막습니다.
- 회전은 동작 줄이기 설정에서 멈춥니다.

**핵심 코드**
- 구현 키워드: role=status, Reduced motion
- 컴포넌트: `templates/delayed-spinner/DelayedSpinner.tsx`
- 사용 예: `templates/delayed-spinner/DelayedSpinnerDemo.tsx`
- 내보내는 것: useDelayedLoading, DelayedSpinner

```tsx
export interface DelayedSpinnerProps extends DelayedLoadingOptions {
  readonly loading: boolean;
  readonly label?: string;
  /** The loaded content. Hidden while loading and while the spinner finishes its minimum time. */
  readonly children: ReactNode;
}
```

---

## loading-overlay — 로딩 오버레이 (Loading Overlay)

> 영역 전체를 막는 로딩

저장하는 동안 해당 영역을 반투명하게 덮어 입력을 막는 패턴입니다. 중간에 값이 바뀌거나 버튼을 두 번 누르는 일을 막고, 무엇을 하는 중인지 함께 보여 줍니다.

- 다른 이름: 로딩 덮개, 저장 중 오버레이, busy overlay, blocking loader
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/loading-overlay

**언제 쓰나**
- 저장 중에 값을 바꾸면 결과가 꼬이는 폼
- 한 영역의 여러 조작을 동시에 막아야 할 때
- 작업이 몇 초 안에 끝날 때

**쓰면 안 될 때**
- 페이지 전체를 막는 경우(필요한 영역만 덮기)
- 오래 걸리는 작업(진행 알림으로 다른 일을 하게 두기)
- 버튼 하나만 막으면 되는 경우(버튼 비활성과 상태 문구로 충분)

**대안 패턴**
- 진행 알림 (`progress-toast` → feedback.md): 작업 중에도 다른 일을 할 수 있을 때
- 스피너 (`spinner` → loading.md): 버튼이나 작은 영역의 상태만 보여 줄 때

**접근성 체크**
- 덮인 내용에 inert를 걸어 클릭, 포커스, 보조 기술 접근을 모두 막습니다.
- 영역에 aria-busy를 주고, "저장하는 중" 문구는 inert 바깥의 role="status"에 둡니다.
- 끝나면 결과 문구("저장했어요")를 status로 알립니다.
- 전환과 회전은 동작 줄이기 설정에서 꺼집니다.

**핵심 코드**
- 구현 키워드: inert, aria-busy
- 컴포넌트: `templates/loading-overlay/LoadingOverlay.tsx`
- 사용 예: `templates/loading-overlay/LoadingOverlayDemo.tsx`
- 내보내는 것: LoadingOverlay

```tsx
export interface LoadingOverlayProps {
  readonly loading: boolean;
  /** Says what is happening, e.g. "저장하는 중". */
  readonly label?: string;
  readonly children: ReactNode;
}
```

---

## blur-up-image — 흐린 이미지 로딩 (Blur-up Image)

> 흐린 미리보기에서 선명해지는 이미지

아주 작은 미리보기 이미지를 흐리게 먼저 보여 주고, 원본이 도착하면 부드럽게 바꾸는 패턴입니다. 빈 회색 상자 대신 사진의 색과 구도를 먼저 보여 줘 기다림이 짧게 느껴집니다.

- 다른 이름: 블러 업, LQIP, 프로그레시브 이미지, image placeholder, blurhash
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/blur-up-image

**언제 쓰나**
- 사진이 화면의 중심인 갤러리, 상품, 기사 이미지
- 느린 네트워크에서도 레이아웃과 분위기를 먼저 잡아야 할 때
- 서버가 작은 미리보기를 함께 내려줄 수 있을 때

**쓰면 안 될 때**
- 아이콘이나 로고처럼 작은 이미지
- 미리보기를 만들 수 없는 사용자 업로드 직후
- 정확한 내용이 중요한 이미지(흐린 상태에서 잘못 읽을 수 있음)

**대안 패턴**
- 스켈레톤 (`skeleton` → loading.md): 이미지 외 내용까지 자리만 먼저 잡을 때

**접근성 체크**
- 흐린 미리보기는 장식이라 alt=""와 aria-hidden으로 두고, 원본 이미지에만 대체 텍스트를 씁니다.
- 처음부터 최종 비율로 자리를 잡아 이미지가 도착해도 레이아웃이 밀리지 않습니다(CLS).
- 선명해지는 전환은 동작 줄이기 설정에서 바로 바뀝니다.
- 캐시된 이미지는 onLoad보다 먼저 끝날 수 있어 complete 값도 확인합니다.

**핵심 코드**
- 구현 키워드: Images, CLS
- 컴포넌트: `templates/blur-up-image/BlurUpImage.tsx`
- 사용 예: `templates/blur-up-image/BlurUpImageDemo.tsx`
- 내보내는 것: BlurUpImage

```tsx
export interface BlurUpImageProps {
  /** Full image. Leave undefined while its URL is still being fetched. */
  readonly src?: string;
  /** A tiny version of the same image (about 16–32 px wide, often inlined as a data URL). */
  readonly placeholderSrc: string;
  readonly alt: string;
  readonly width: number;
  readonly height: number;
  readonly className?: string;
}
```

---

## top-loading-bar — 상단 로딩 바 (Top Loading Bar)

> 페이지를 이동할 때 화면 상단의 가는 막대로 로딩 상태 표시

페이지나 화면을 옮길 때 맨 위에 가는 막대가 차오르며 불러오는 중임을 알리는 패턴입니다. 기존 화면을 그대로 두어 깜빡임이 없고, 빠르게 끝나는 이동에서는 아예 나타나지 않습니다.

- 다른 이름: 페이지 로딩 바, 진행 막대, nprogress, route progress, loading bar
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/top-loading-bar

**언제 쓰나**
- SPA에서 다음 화면의 데이터를 불러오는 동안
- 기존 화면을 지우지 않고 기다리게 할 때
- 대부분 1~2초 안에 끝나는 이동

**쓰면 안 될 때**
- 화면 일부만 새로 불러올 때(스켈레톤이나 스피너 사용)
- 진행률을 정확히 알 수 있을 때(진행 바 사용)
- 몇 초 이상 걸리는 작업(진행 알림 사용)

**대안 패턴**
- 스켈레톤 (`skeleton` → loading.md): 새 화면의 자리를 먼저 그릴 때
- 지연 표시 로더 (`delayed-spinner` → loading.md): 영역 안에서 기다릴 때
- 프로그레스 바 (`progress-bar` → loading.md): 진행률을 알 때

**접근성 체크**
- 막대는 이름이 있는 progressbar이고, 보이지 않을 때는 aria-hidden입니다.
- 불러오는 영역에 aria-busy를 걸어 바뀌는 중임을 알립니다.
- 짧은 지연 뒤에만 나타나 빠른 이동에서 깜빡이지 않습니다.
- 움직임은 transform만 쓰고 동작 줄이기 설정에서 전환을 끕니다.

**핵심 코드**
- 구현 키워드: progressbar, aria-busy
- 컴포넌트: `templates/top-loading-bar/TopLoadingBar.tsx`
- 사용 예: `templates/top-loading-bar/TopLoadingBarDemo.tsx`
- 내보내는 것: TopLoadingBar

```tsx
export interface TopLoadingBarProps {
  readonly loading: boolean;
  /** Read by screen readers while the bar is shown. */
  readonly label?: string;
  /** Wait this long before showing anything, so fast navigations do not flash. */
  readonly delayMs?: number;
  readonly className?: string;
}
```
