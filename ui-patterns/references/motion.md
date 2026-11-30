# 화면 전환과 움직임 (motion)

무엇이 바뀌었는지 보여 주는 움직임. 구분: 컴포넌트. 항목 15개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `reduced-motion` 동작 줄이기 대응: 움직임을 줄인 사용자를 위한 대안
- `page-transition` 페이지 전환: 새 화면이 어디서 왔는지 보여 주는 전환
- `expand-collapse-motion` 펼침 동작: 카드가 제자리에서 커지며 내용을 펼침
- `micro-interaction` 마이크로 인터랙션: 누른 순간의 작고 빠른 반응
- `shake-on-error` 흔들림 오류: 틀린 입력을 좌우로 흔들어 알리기
- `shared-element-transition` 공유 요소 전환: 썸네일이 상세 화면으로 커지기
- `scroll-reveal` 스크롤 등장: 스크롤해 보일 때 나타나기
- `parallax` 패럴랙스: 배경이 다른 속도로 움직이기
- `ease-in-out` 이즈 인·아웃: 시작과 끝의 속도를 조절하는 이징
- `fade` 페이드: 투명도로 나타나고 사라지기
- `slide` 슬라이드: 한쪽 가장자리에서 밀려 들어오기
- `spring` 스프링: 목표를 지나쳤다 돌아와 멈추기
- `bounce` 바운스: 바닥에 닿아 튀어 오르는 움직임
- `stagger` 순차 등장: 여러 요소를 짧은 간격으로 차례로 보여 주기
- `zoom-transition` 줌 전환: 아이콘에서 화면이 커져 나오기

---
## reduced-motion — 동작 줄이기 대응 (Reduced Motion)

> 움직임을 줄인 사용자를 위한 대안

기기에서 동작 줄이기를 켠 사람에게는 큰 이동 대신 짧은 페이드로 같은 변화를 알리는 패턴입니다. 움직임을 없애는 것이 아니라 덜 자극적인 방식으로 바꾸고, 전달하는 내용은 그대로 둡니다.

- 다른 이름: prefers-reduced-motion, 움직임 줄이기, 모션 감소, 멀미
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/reduced-motion

**언제 쓰나**
- 화면을 가로지르는 이동, 확대, 회전, 패럴랙스가 있을 때
- 자동으로 재생되는 애니메이션이 있을 때
- 모든 모션 컴포넌트의 기본값으로

**쓰면 안 될 때**
- 움직임이 곧 정보인 진행 표시(속도를 늦추는 대신 유지)
- 아주 작은 색 변화나 그림자 변화(이미 충분히 차분함)
- 설정을 무시하고 사이트 자체 토글만 두는 경우

**대안 패턴**
- 페이드 (`fade` → motion.md): 이동 없이 나타나고 사라지게 할 때
- 토스트 (`toast` → feedback.md): 결과를 글로 알릴 때

**접근성 체크**
- prefers-reduced-motion 미디어 쿼리를 useSyncExternalStore로 구독해 설정을 바꾸면 바로 반영합니다.
- 동작 줄이기에서는 이동, 확대 대신 160ms 페이드만 씁니다(WCAG 2.3.3).
- 움직임이 바뀌어도 내용과 순서는 같습니다.
- 미리 보기 체크박스는 설정을 흉내 낼 뿐 시스템 설정을 바꾸지 않습니다.

**핵심 코드**
- 구현 키워드: prefers-reduced-motion, Web Animations API, WCAG 2.3.3
- 컴포넌트: `templates/reduced-motion/MotionSafe.tsx`
- 사용 예: `templates/reduced-motion/MotionSafeDemo.tsx`
- 내보내는 것: usePrefersReducedMotion, MotionSafe

```tsx
export interface MotionSafeProps {
  readonly children: ReactNode;
  /** Entrance played normally, e.g. a slide with a small overshoot. */
  readonly full: Keyframe[];
  /** Entrance played when motion is reduced; a short fade by default, never movement. */
  readonly reduced?: Keyframe[];
  readonly duration?: number;
  /** Overrides the system setting (for previews and tests). */
  readonly forceReduced?: boolean;
  readonly className?: string;
}
```

---

## page-transition — 페이지 전환 (Page Transition)

> 새 화면이 어디서 왔는지 보여 주는 전환

목록에서 상세로 갈 때는 옆에서 밀려 들어오고, 돌아갈 때는 반대로 움직여 앞뒤 관계를 보여 주는 패턴입니다. 관계가 없는 화면은 페이드 스루, 잠깐 띄우는 화면은 아래에서 올라오는 모달 전환을 씁니다.

- 다른 이름: 화면 전환, 푸시 전환, 페이드 스루, screen transition, navigation transition
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/page-transition

**언제 쓰나**
- 목록과 상세처럼 깊이가 있는 화면 이동
- 탭이나 섹션을 바꿀 때(페이드 스루)
- 작업 화면을 잠깐 띄울 때(모달)

**쓰면 안 될 때**
- 같은 화면 안의 작은 변화(해당 요소만 움직이기)
- 빠르게 여러 번 오가는 화면(전환이 기다림이 됨)
- 300ms를 넘는 긴 전환

**대안 패턴**
- 공유 요소 전환 (`shared-element-transition` → motion.md): 누른 요소가 다음 화면으로 이어질 때
- 줌 전환 (`zoom-transition` → motion.md): 아이콘이나 카드에서 화면이 커져 나올 때

**접근성 체크**
- 화면이 바뀌면 새 화면으로 포커스를 옮겨 키보드와 화면 읽기 사용자가 위치를 잃지 않습니다.
- 돌아가기는 반대 방향으로 움직여 앞뒤 관계를 일관되게 보여 줍니다.
- 동작 줄이기에서는 모든 전환을 짧은 페이드로 바꿉니다.
- 전환 중에도 내용은 즉시 바뀌므로 애니메이션을 기다리지 않아도 됩니다.

**핵심 코드**
- 구현 키워드: Web Animations API, Focus management, Reduced motion
- 컴포넌트: `templates/page-transition/PageTransition.tsx`
- 사용 예: `templates/page-transition/PageTransitionDemo.tsx`
- 내보내는 것: PageTransition

```tsx
export interface PageTransitionProps {
  /** Changes whenever a different screen is shown. */
  readonly screenKey: string;
  readonly kind: PageTransitionKind;
  /** "back" reverses a push, so returning feels like going back. */
  readonly direction?: "forward" | "back";
  readonly children: ReactNode;
}
```

---

## expand-collapse-motion — 펼침 동작 (Expand/Collapse Motion)

> 카드가 제자리에서 커지며 내용을 펼침

접힌 카드를 누르면 그 자리에서 아래로 커지며 세부 내용을 보여 주는 패턴입니다. 높이를 재지 않고 grid-template-rows를 0fr에서 1fr로 바꿔 실제 내용 높이만큼 자연스럽게 펼칩니다.

- 다른 이름: 카드 펼치기, 높이 애니메이션, expand animation, grid-template-rows
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/expand-collapse-motion

**언제 쓰나**
- 주문, 알림처럼 요약 아래 세부 정보가 있는 카드
- 목록 안에서 화면 이동 없이 더 보여 줄 때
- 펼친 내용의 높이가 항목마다 다를 때

**쓰면 안 될 때**
- 세부 내용이 길어 화면을 다 덮을 때(상세 화면으로 이동)
- 여러 개를 동시에 비교해야 할 때(표 사용)
- 펼치는 동안 주변 레이아웃이 크게 흔들릴 때

**대안 패턴**
- 아코디언 (`accordion` → disclosure.md): 여러 섹션을 접고 펼칠 때
- 페이지 전환 (`page-transition` → motion.md): 내용이 길어 새 화면이 필요할 때

**접근성 체크**
- 버튼에 aria-expanded와 aria-controls를 둬 펼침 상태를 알립니다.
- 접힌 내용은 inert라 Tab과 화면 읽기에서 빠집니다.
- 펼침 표시 화살표는 장식이라 aria-hidden입니다.
- 동작 줄이기에서는 높이 변화를 즉시 적용합니다.

**핵심 코드**
- 구현 키워드: grid-template-rows, inert, aria-expanded
- 컴포넌트: `templates/expand-collapse-motion/ExpandCard.tsx`
- 사용 예: `templates/expand-collapse-motion/ExpandCardDemo.tsx`
- 내보내는 것: ExpandCard

```tsx
export interface ExpandCardProps {
  readonly title: string;
  readonly summary: ReactNode;
  readonly children: ReactNode;
  readonly expanded: boolean;
  readonly onExpandedChange: (expanded: boolean) => void;
}
```

---

## micro-interaction — 마이크로 인터랙션 (Micro-interaction)

> 누른 순간의 작고 빠른 반응

저장 버튼을 누르면 아이콘이 살짝 눌렸다가 튀어 오르며 채워지는 것처럼, 행동 하나에 바로 돌아오는 작은 반응입니다. 300ms 안에 끝나고, 결과는 아이콘과 글자로도 남겨 움직임을 놓쳐도 알 수 있게 합니다.

- 다른 이름: 작은 반응, 버튼 반응, micro interaction, tap feedback
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/micro-interaction

**언제 쓰나**
- 저장, 좋아요처럼 자주 누르는 토글
- 누른 것이 반영됐는지 바로 알려야 할 때
- 결과가 화면의 다른 곳에 보이지 않을 때

**쓰면 안 될 때**
- 한 화면에 같은 반응이 여러 개 동시에 일어날 때
- 결과를 기다려야 하는 요청(로딩 상태 사용)
- 브랜드를 드러내려고 길게 끄는 장식 애니메이션

**대안 패턴**
- 토글 버튼 (`toggle-button` → button.md): 눌린 상태를 유지하는 버튼 자체
- 바운스 (`bounce` → motion.md): 다른 곳의 변화로 눈길을 보낼 때

**접근성 체크**
- aria-pressed로 켜짐 상태를 알리고 글자도 저장에서 저장됨으로 바뀝니다.
- 아이콘은 장식이라 aria-hidden이고 버튼 이름은 글자에서 옵니다.
- 튀는 효과는 동작 줄이기에서 생략합니다.
- 효과는 320ms 안에 끝나 다음 입력을 막지 않습니다.

**핵심 코드**
- 구현 키워드: Web Animations API, aria-pressed, Reduced motion
- 컴포넌트: `templates/micro-interaction/MicroToggle.tsx`
- 사용 예: `templates/micro-interaction/MicroToggleDemo.tsx`
- 내보내는 것: MicroToggle

```tsx
export interface MicroToggleProps {
  readonly pressed: boolean;
  readonly onPressedChange: (pressed: boolean) => void;
  readonly label: string;
  readonly pressedLabel: string;
  readonly icon: (pressed: boolean) => ReactNode;
}
```

---

## shake-on-error — 흔들림 오류 (Shake on Error)

> 틀린 입력을 좌우로 흔들어 알리기

비밀번호가 틀렸을 때 입력란이 고개를 젓듯 좌우로 짧게 흔들리는 패턴입니다. 흔들림은 강조일 뿐이라 빨간 테두리와 오류 문구를 함께 보여 줍니다.

- 다른 이름: 흔들기, 고개 젓기, shake animation, error shake
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/shake-on-error

**언제 쓰나**
- 비밀번호, 인증 번호처럼 틀리면 다시 입력해야 하는 칸
- 제출 직후 오류를 바로 알려야 할 때
- 오류 위치가 시선에서 가까울 때

**쓰면 안 될 때**
- 여러 칸의 오류를 한꺼번에 알릴 때(오류 요약 사용)
- 입력 중에 실시간으로 검사할 때(인라인 검증 사용)
- 흔들림만 있고 오류 문구가 없을 때

**대안 패턴**
- 인라인 오류 (`inline-validation` → feedback.md): 칸마다 바로 오류를 보여 줄 때
- 오류 요약 (`error-summary` → feedback.md): 여러 오류를 한곳에 모을 때

**접근성 체크**
- aria-invalid와 aria-describedby로 오류 문구를 입력란에 연결합니다.
- 오류 문구는 role=status라 화면 읽기에서도 들립니다.
- 동작 줄이기에서는 흔들지 않고 색과 문구만 바꿉니다.
- 색 외에 글자로도 오류를 알려 색을 구분하기 어려운 사람도 알 수 있습니다.

**핵심 코드**
- 구현 키워드: Web Animations API, aria-invalid, Reduced motion
- 컴포넌트: `templates/shake-on-error/Shake.tsx`
- 사용 예: `templates/shake-on-error/ShakeDemo.tsx`
- 내보내는 것: Shake

```tsx
export interface ShakeProps {
  /** Increase it on every failed attempt; 0 never shakes. */
  readonly trigger: number;
  readonly children: ReactNode;
}
```

---

## shared-element-transition — 공유 요소 전환 (Shared Element Transition)

> 썸네일이 상세 화면으로 커지기

목록의 사진을 누르면 그 사진이 그대로 커져 상세 화면의 큰 사진이 되는 패턴입니다. View Transitions API로 두 화면에서 같은 이름을 가진 요소를 이어 주고, API가 없는 브라우저에서는 그냥 화면을 바꿉니다.

- 다른 이름: 뷰 전환, 히어로 전환, View Transitions, hero animation, morph
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/shared-element-transition

**언제 쓰나**
- 사진, 상품 카드처럼 같은 대상이 목록과 상세에 모두 있을 때
- 어떤 항목을 열었는지 시각적으로 이어 줄 때
- 돌아갈 때 원래 자리를 다시 보여 줄 때

**쓰면 안 될 때**
- 두 화면에 같은 대상이 없을 때(페이지 전환 사용)
- 한 화면에 같은 이름의 요소가 여러 개 생길 때
- 전환이 잦은 작업 화면

**대안 패턴**
- 줌 전환 (`zoom-transition` → motion.md): 아이콘에서 화면 전체가 커질 때
- 라이트박스 (`lightbox` → card-gallery.md): 사진을 크게 띄워 볼 때

**접근성 체크**
- 상세 화면이 열리면 닫기 버튼으로, 닫으면 눌렀던 사진으로 포커스를 돌려줍니다.
- API가 없거나 동작 줄이기가 켜져 있으면 전환 없이 바로 바뀝니다.
- 사진마다 이름과 글자 설명이 함께 있습니다.
- view-transition-name은 한 시점에 한 요소에만 둡니다.

**핵심 코드**
- 구현 키워드: View Transitions API, flushSync, Reduced motion
- 컴포넌트: `templates/shared-element-transition/SharedElement.tsx`
- 사용 예: `templates/shared-element-transition/SharedElementDemo.tsx`
- 내보내는 것: withViewTransition, SharedElement

```tsx
export interface SharedElementProps {
  /** Same name on the small and the large element; unique on the page at any time. */
  readonly name: string;
  readonly children: ReactNode;
  readonly className?: string;
  readonly style?: CSSProperties;
}
```

---

## scroll-reveal — 스크롤 등장 (Scroll Reveal)

> 스크롤해 보일 때 나타나기

내용이 화면에 들어오는 순간 아래에서 살짝 올라오거나 커지며 나타나는 패턴입니다. IntersectionObserver로 처음 보일 때 한 번만 재생하고, 관찰을 지원하지 않으면 처음부터 보여 줍니다.

- 다른 이름: 스크롤 애니메이션, 페이드 업, reveal on scroll, scroll animation
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/scroll-reveal

**언제 쓰나**
- 소개, 상품 목록처럼 내려가며 훑는 긴 페이지
- 섹션이 바뀌는 것을 가볍게 알릴 때
- 한 번 재생되고 끝나는 효과

**쓰면 안 될 때**
- 자주 쓰는 앱 화면(볼 때마다 기다리게 됨)
- 검색 결과처럼 바로 읽어야 하는 내용
- 스크롤 위치마다 계속 바뀌는 큰 효과

**대안 패턴**
- 순차 등장 (`stagger` → motion.md): 여러 항목을 한 번에 차례로 보여 줄 때
- 패럴랙스 (`parallax` → motion.md): 스크롤에 따라 깊이를 줄 때

**접근성 체크**
- 관찰 기능이 없으면 처음부터 보여 내용이 숨겨진 채 남지 않습니다.
- 한 번 나타나면 다시 숨기지 않습니다.
- 동작 줄이기에서는 이동, 확대 없이 투명도만 바꿉니다.
- 스크롤 영역은 tabIndex와 이름이 있어 키보드로 내릴 수 있습니다.

**핵심 코드**
- 구현 키워드: IntersectionObserver, CSS transition, Reduced motion
- 컴포넌트: `templates/scroll-reveal/Reveal.tsx`
- 사용 예: `templates/scroll-reveal/RevealDemo.tsx`
- 내보내는 것: Reveal

```tsx
export interface RevealProps {
  readonly children: ReactNode;
  readonly variant?: keyof typeof HIDDEN;
  /** Delay in ms, for revealing siblings one after another. */
  readonly delay?: number;
}
```

---

## parallax — 패럴랙스 (Parallax)

> 배경이 다른 속도로 움직이기

스크롤할 때 앞의 글보다 뒤의 그림이 느리게 움직여 깊이감을 주는 패턴입니다. 스크롤 위치를 상태로 다시 그리지 않고 스타일에 바로 써서 부드럽게 움직이고, 동작 줄이기에서는 함께 스크롤됩니다.

- 다른 이름: 시차 스크롤, 패럴렉스, parallax scrolling, depth scroll
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/parallax

**언제 쓰나**
- 여행, 캠페인처럼 분위기가 중요한 소개 페이지의 상단
- 큰 그림 위에 짧은 글이 올라갈 때
- 한 페이지에 한두 곳만

**쓰면 안 될 때**
- 읽기와 작업이 중심인 화면
- 여러 층이 서로 다른 방향으로 크게 움직일 때(멀미 유발)
- 저사양 기기가 많은 서비스

**대안 패턴**
- 스크롤 등장 (`scroll-reveal` → motion.md): 내용을 보일 때 한 번만 움직일 때
- 히어로 섹션 (`hero-section` → layout.md): 움직임 없이 첫 화면을 강조할 때

**접근성 체크**
- 배경은 장식이라 aria-hidden입니다.
- 동작 줄이기에서는 배경을 고정 속도로 함께 스크롤합니다(WCAG 2.3.3).
- 스크롤 영역은 tabIndex와 이름이 있어 키보드로 내릴 수 있습니다.
- 글은 배경과 겹치지 않는 흰 영역에 있어 대비가 유지됩니다.

**핵심 코드**
- 구현 키워드: Scroll events, will-change, Reduced motion
- 컴포넌트: `templates/parallax/Parallax.tsx`
- 사용 예: `templates/parallax/ParallaxDemo.tsx`
- 내보내는 것: Parallax

```tsx
export interface ParallaxProps {
  /** Layer that moves slower than the content (a photo, an illustration). */
  readonly background: ReactNode;
  readonly backgroundHeight: number;
  readonly children: ReactNode;
  readonly label: string;
  readonly height?: number;
  /** 0 scrolls with the page, 1 stays put; 0.5 moves at half speed. */
  readonly speed?: number;
}
```

---

## ease-in-out — 이즈 인·아웃 (Ease In / Ease Out)

> 시작과 끝의 속도를 조절하는 이징

같은 시간 동안 같은 거리를 움직여도 처음에 천천히, 끝에 천천히, 또는 양쪽 모두 천천히 움직이게 바꾸는 속도 곡선입니다. 들어오는 요소는 ease-out, 나가는 요소는 ease-in, 제자리에서 옮겨 가는 요소는 ease-in-out이 자연스럽습니다.

- 다른 이름: 이징, easing, 타이밍 함수, cubic-bezier, 가속 감속
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/ease-in-out

**언제 쓰나**
- 화면에 나타나는 요소(ease-out)
- 화면 밖으로 사라지는 요소(ease-in)
- 한 지점에서 다른 지점으로 옮겨 가는 요소(ease-in-out)

**쓰면 안 될 때**
- 진행률, 회전 로딩처럼 일정한 속도가 의미인 경우(linear)
- 아주 짧은 100ms 이하 변화(차이를 느끼기 어려움)
- 곡선을 화면마다 제각각 정할 때(토큰으로 통일하기)

**대안 패턴**
- 스프링 (`spring` → motion.md): 목표를 지나쳤다 돌아오는 움직임
- 바운스 (`bounce` → motion.md): 바닥에 닿아 튀는 움직임

**접근성 체크**
- 점은 장식이고 곡선 이름과 값은 글자로 함께 보여 줍니다.
- 동작 줄이기에서는 재생하면 바로 끝 위치로 옮깁니다.
- 재생 버튼으로만 움직여 저절로 반복되지 않습니다.

**핵심 코드**
- 구현 키워드: CSS easing, Web Animations API, Reduced motion
- 컴포넌트: `templates/ease-in-out/EasingCompare.tsx`
- 사용 예: `templates/ease-in-out/EasingCompareDemo.tsx`
- 내보내는 것: EasingCompare

```tsx
export interface EasingCompareProps {
  readonly curves: readonly EasingCurve[];
  /** Increase it to play all tracks again from the start. */
  readonly runKey: number;
  readonly duration?: number;
}
```

---

## fade — 페이드 (Fade)

> 투명도로 나타나고 사라지기

투명도만 바꿔 요소가 부드럽게 나타나고 사라지는 가장 차분한 전환입니다. 나타날 때는 CSS @starting-style을 쓰고, 사라질 때는 전환이 끝난 뒤에 화면에서 뺍니다.

- 다른 이름: 페이드 인, 페이드 아웃, fade in, fade out, opacity transition
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/fade

**언제 쓰나**
- 저장 완료 같은 짧은 안내
- 위치는 그대로이고 내용만 바뀔 때
- 동작 줄이기에서 다른 움직임 대신

**쓰면 안 될 때**
- 어디서 왔는지 보여 줘야 할 때(슬라이드 사용)
- 긴 페이드로 내용을 늦게 보여 줄 때
- 깜빡이듯 반복되는 페이드

**대안 패턴**
- 슬라이드 (`slide` → motion.md): 나타나는 방향이 의미 있을 때
- 토스트 (`toast` → feedback.md): 결과 알림 전체 패턴

**접근성 체크**
- 안내는 role=status 영역 안에 있어 화면 읽기에서도 들립니다.
- 사라지는 동안에는 aria-hidden으로 표시합니다.
- 동작 줄이기에서는 전환 없이 바로 넣고 뺍니다.
- 자동으로 사라지는 안내는 2초 이상 보여 줍니다.

**핵심 코드**
- 구현 키워드: @starting-style, CSS transition, Reduced motion
- 컴포넌트: `templates/fade/Fade.tsx`
- 사용 예: `templates/fade/FadeDemo.tsx`
- 내보내는 것: Fade

```tsx
export interface FadeProps {
  readonly show: boolean;
  readonly children: ReactNode;
  readonly className?: string;
}
```

---

## slide — 슬라이드 (Slide)

> 한쪽 가장자리에서 밀려 들어오기

요소가 한쪽 가장자리에서 밀려 들어오고 같은 쪽으로 빠져나가는 전환입니다. 오고 간 방향이 같아서 어디에 숨어 있는지 알 수 있습니다.

- 다른 이름: 슬라이드 인, 밀려 들어오기, slide in, slide out
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/slide

**언제 쓰나**
- 아래에서 올라오는 알림, 옆에서 나오는 패널
- 나타나는 위치가 화면 가장자리와 연결될 때
- 닫으면 다시 그 방향으로 숨길 때

**쓰면 안 될 때**
- 화면 가운데의 작은 요소(페이드 사용)
- 들어오는 방향과 나가는 방향이 다를 때
- 긴 거리를 천천히 이동할 때

**대안 패턴**
- 페이드 (`fade` → motion.md): 위치는 그대로 두고 나타날 때
- 드로어 (`drawer` → overlay.md): 옆에서 나오는 메뉴 전체 패턴

**접근성 체크**
- 숨기기 버튼은 aria-pressed로 표시 상태를 알립니다.
- 사라지는 동안에는 aria-hidden으로 표시합니다.
- 동작 줄이기에서는 이동 없이 바로 넣고 뺍니다.
- 카드는 들어오는 가장자리에 붙여 처음부터 일부가 보이지 않게 합니다.

**핵심 코드**
- 구현 키워드: @starting-style, CSS transition, Reduced motion
- 컴포넌트: `templates/slide/Slide.tsx`
- 사용 예: `templates/slide/SlideDemo.tsx`
- 내보내는 것: Slide

```tsx
export interface SlideProps {
  readonly show: boolean;
  readonly from: SlideFrom;
  readonly children: ReactNode;
}
```

---

## spring — 스프링 (Spring)

> 목표를 지나쳤다 돌아와 멈추기

용수철에 매단 추처럼 목표를 조금 지나쳤다가 되돌아와 멈추는 움직임입니다. 시간 대신 당기는 힘과 마찰로 정해서, 움직이는 도중에 목표가 바뀌어도 속도를 이어받아 자연스럽게 방향을 바꿉니다.

- 다른 이름: 스프링 애니메이션, 탄성, spring physics, damping
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/spring

**언제 쓰나**
- 끌어서 놓은 요소가 제자리로 돌아갈 때
- 스위치, 시트처럼 손으로 다루는 요소
- 움직이는 도중에 다시 조작될 수 있을 때

**쓰면 안 될 때**
- 정해진 시간 안에 끝나야 하는 전환
- 진지한 정보(오류, 결제)를 보여 주는 요소
- 많이 튀어서 산만할 때(감쇠를 높이기)

**대안 패턴**
- 이즈 인·아웃 (`ease-in-out` → motion.md): 정해진 시간과 곡선으로 움직일 때
- 바운스 (`bounce` → motion.md): 바닥에 닿아 튀는 움직임

**접근성 체크**
- 동작 줄이기에서는 튀지 않고 바로 목표로 갑니다.
- 버튼 글자가 다음 동작(왼쪽으로, 오른쪽으로)을 알려 줍니다.
- 공은 장식이고 상태는 버튼 글자로 전달합니다.
- 프레임마다 요청을 취소해 화면을 벗어나면 계산을 멈춥니다.

**핵심 코드**
- 구현 키워드: requestAnimationFrame, Spring physics, Reduced motion
- 컴포넌트: `templates/spring/Spring.tsx`
- 사용 예: `templates/spring/SpringDemo.tsx`
- 내보내는 것: Spring

```tsx
export interface SpringProps {
  /** Target value; the rendered value springs toward it. */
  readonly to: number;
  /** Higher pulls harder (faster). */
  readonly stiffness?: number;
  /** Higher settles sooner with less overshoot. */
  readonly damping?: number;
  readonly children: (value: number) => ReactNode;
}
```

---

## bounce — 바운스 (Bounce)

> 바닥에 닿아 튀어 오르는 움직임

공이 바닥에 떨어져 점점 낮게 튀다 멈추듯 움직이는 효과입니다. 장바구니에 상품을 담으면 장바구니가 한 번 통통 튀어 숫자가 바뀐 곳으로 눈길을 보냅니다.

- 다른 이름: 튀기, 통통, bounce animation, hop
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/bounce

**언제 쓰나**
- 다른 곳에서 한 행동의 결과가 생긴 곳을 알릴 때
- 장바구니, 알림처럼 숫자가 늘어난 아이콘
- 가볍고 즐거운 분위기의 서비스

**쓰면 안 될 때**
- 오류나 경고(흔들림이나 문구 사용)
- 계속 반복되는 주의 끌기
- 누른 버튼 자체의 반응(마이크로 인터랙션 사용)

**대안 패턴**
- 스프링 (`spring` → motion.md): 목표를 지나쳤다 돌아오는 움직임
- 배지 (`badge` → indicator.md): 숫자만 바뀌어도 충분할 때

**접근성 체크**
- 늘어난 개수는 role=status로 알려 움직임을 보지 못해도 알 수 있습니다.
- 동작 줄이기에서는 튀지 않습니다.
- 한 번만 재생하고 저절로 반복하지 않습니다.
- 튀는 높이는 14px로 작게 둡니다.

**핵심 코드**
- 구현 키워드: Web Animations API, Keyframes, Reduced motion
- 컴포넌트: `templates/bounce/Bounce.tsx`
- 사용 예: `templates/bounce/BounceDemo.tsx`
- 내보내는 것: Bounce

```tsx
export interface BounceProps {
  /** Increase it to bounce again; 0 never bounces. */
  readonly trigger: number;
  readonly children: ReactNode;
}
```

---

## stagger — 순차 등장 (Stagger)

> 여러 요소를 짧은 간격으로 차례로 보여 주기

목록의 항목들이 한꺼번에 나타나지 않고 짧은 간격을 두고 위에서부터 차례로 올라오는 패턴입니다. 간격은 항목당 수십 ms로 짧게 두고, 전체가 400ms 안에 끝나게 합니다.

- 다른 이름: 순차 애니메이션, 스태거, staggered animation, cascade
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/stagger

**언제 쓰나**
- 새로 불러온 목록, 검색 결과의 첫 표시
- 카드 몇 장을 한 번에 보여 줄 때
- 읽는 순서를 가볍게 안내할 때

**쓰면 안 될 때**
- 항목이 많아 마지막 항목이 늦게 나타날 때
- 같은 목록을 다시 그릴 때마다(처음 한 번만)
- 긴 간격으로 내용을 일부러 늦게 보여 줄 때

**대안 패턴**
- 스크롤 등장 (`scroll-reveal` → motion.md): 스크롤해 보일 때 나타날 때
- 스켈레톤 (`skeleton` → loading.md): 불러오는 동안 자리를 보여 줄 때

**접근성 체크**
- 모든 항목은 처음부터 문서에 있어 화면 읽기는 기다리지 않습니다.
- 동작 줄이기에서는 한꺼번에 나타납니다.
- 간격 선택은 라디오 버튼이라 키보드로 바꿀 수 있습니다.
- 목록에는 aria-label로 이름을 붙입니다.

**핵심 코드**
- 구현 키워드: @starting-style, transition-delay, Reduced motion
- 컴포넌트: `templates/stagger/Stagger.tsx`
- 사용 예: `templates/stagger/StaggerDemo.tsx`
- 내보내는 것: Stagger

```tsx
export interface StaggerProps {
  readonly children: ReactNode;
  /** Gap between the start of each item, in ms. Keep the total under about 400 ms. */
  readonly gap?: number;
  readonly label?: string;
}
```

---

## zoom-transition — 줌 전환 (Zoom Transition)

> 아이콘에서 화면이 커져 나오기

홈 화면의 앱 아이콘을 누르면 그 아이콘 위치에서 화면이 커져 나오고, 닫으면 다시 그 아이콘으로 줄어드는 전환입니다. transform-origin을 누른 위치에 맞춰 어디서 열린 화면인지 보여 줍니다.

- 다른 이름: 확대 전환, 스케일 전환, zoom in transition, app launch animation
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/zoom-transition

**언제 쓰나**
- 아이콘, 카드에서 전체 화면이 열릴 때
- 닫은 뒤 원래 자리로 돌아가는 것을 보여 줄 때
- 같은 종류의 화면을 여러 입구에서 열 때

**쓰면 안 될 때**
- 열린 화면과 누른 요소의 관계가 없을 때
- 큰 확대가 멀미를 줄 수 있는 넓은 데스크톱 화면
- 누른 요소가 그대로 커져야 할 때(공유 요소 전환 사용)

**대안 패턴**
- 공유 요소 전환 (`shared-element-transition` → motion.md): 같은 대상이 두 화면에 있을 때
- 페이지 전환 (`page-transition` → motion.md): 목록에서 상세로 깊이 들어갈 때

**접근성 체크**
- 열리면 홈으로 버튼으로, 닫히면 눌렀던 아이콘으로 포커스를 돌려줍니다.
- 열린 동안 뒤의 아이콘은 inert라 Tab이 들어가지 않습니다.
- 동작 줄이기에서는 확대 없이 바로 열고 닫습니다.
- 열린 화면은 aria-label로 이름을 붙입니다.

**핵심 코드**
- 구현 키워드: @starting-style, transform-origin, Reduced motion
- 컴포넌트: `templates/zoom-transition/ZoomTransition.tsx`
- 사용 예: `templates/zoom-transition/ZoomTransitionDemo.tsx`
- 내보내는 것: ZoomTransition

```tsx
export interface ZoomTransitionProps {
  readonly open: boolean;
  /** Point the screen grows from and shrinks back to, in px inside the container. */
  readonly origin: { readonly x: number; readonly y: number };
  readonly children: ReactNode;
  readonly label: string;
}
```
