# 글자 모션 (text-motion)

숫자와 글자가 움직이는 표현. 구분: 컴포넌트. 항목 10개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `count-up` 숫자 카운트업: 숫자가 올라가며 멈추기
- `typewriter` 타이핑 효과: 한 글자씩 써지는 문장
- `rotating-words` 단어 바꾸기: 한 자리의 단어가 차례로 바뀌기
- `marquee` 흐르는 글자: 옆으로 끝없이 흘러가는 띠
- `text-scramble` 글자 섞기: 섞였다가 맞춰지는 글자
- `staggered-text-reveal` 글자·줄 순차 등장: 줄이나 단어가 간격을 두고 나타나기
- `fade-up` 페이드 업: 글자가 위로 움직이며 선명해짐
- `animated-highlight` 강조 애니메이션: 핵심 구절에 형광펜이 칠해짐
- `mask-reveal` 마스크 리빌: 가림 아래에서 글자가 올라옴
- `blur-in` 블러 인: 흐린 글자가 선명해짐

---
## count-up — 숫자 카운트업 (Count Up)

> 숫자가 올라가며 멈추기

성과 숫자가 0부터 빠르게 올라가다 끝에서 천천히 멈추는 표현입니다. 큰 숫자에 눈길을 모으고, 화면 읽기에는 처음부터 최종 숫자만 들려줍니다.

- 다른 이름: 숫자 애니메이션, 카운터, number ticker, animated counter
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/count-up

**언제 쓰나**
- 가입자 수, 매출처럼 크기를 강조하고 싶은 핵심 숫자
- 소개 페이지나 결과 요약의 첫 화면
- 한 화면에 세 개 이하의 숫자

**쓰면 안 될 때**
- 사용자가 바로 읽고 비교해야 하는 표의 숫자
- 실시간으로 계속 바뀌는 값
- 작은 숫자(차이가 느껴지지 않음)

**대안 패턴**
- 대시보드 레이아웃 (`dashboard-layout` → layout.md): 여러 숫자를 움직임 없이 한 화면에 모을 때
- 페이드 업 (`fade-up` → text-motion.md): 숫자와 설명을 함께 차분히 보여 줄 때

**접근성 체크**
- 움직이는 숫자는 aria-hidden이고 sr-only로 최종 숫자만 읽힙니다.
- 동작 줄이기에서는 최종 숫자를 바로 보여 줍니다.
- tabular-nums로 자릿수 폭을 고정해 숫자가 흔들리지 않습니다.
- 단위(명, 건, %)를 숫자와 함께 표시합니다.

**핵심 코드**
- 구현 키워드: requestAnimationFrame, tabular-nums, Reduced motion
- 컴포넌트: `templates/count-up/CountUp.tsx`
- 사용 예: `templates/count-up/CountUpDemo.tsx`
- 내보내는 것: CountUp

```tsx
export interface CountUpProps {
  /** Final value. */
  readonly to: number;
  readonly from?: number;
  readonly duration?: number;
  readonly format?: (value: number) => string;
}
```

---

## typewriter — 타이핑 효과 (Typewriter)

> 한 글자씩 써지는 문장

문장이 한 글자씩 써지고 끝에서 커서가 깜빡이는 표현입니다. 대화형 도우미의 첫인사처럼 누군가 지금 말하는 느낌을 줄 때 씁니다.

- 다른 이름: 타자 효과, 타이핑 애니메이션, typing effect, typewriter text
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/typewriter

**언제 쓰나**
- 도우미, 챗봇의 첫 문장
- 짧은 한 문장의 소개 문구
- 다시 보기로 한 번 더 재생할 수 있을 때

**쓰면 안 될 때**
- 긴 문단이나 여러 문장(읽기를 기다리게 함)
- 버튼, 안내처럼 바로 읽어야 하는 글
- 계속 지웠다 다시 쓰는 반복

**대안 패턴**
- 글자·줄 순차 등장 (`staggered-text-reveal` → text-motion.md): 여러 줄을 차례로 보여 줄 때
- 단어 바꾸기 (`rotating-words` → text-motion.md): 한 단어만 바꿔 가며 보여 줄 때

**접근성 체크**
- 화면 읽기에는 sr-only로 문장 전체를 처음부터 줍니다.
- 써지는 글자와 커서는 aria-hidden입니다.
- 동작 줄이기에서는 문장 전체를 바로 보여 주고 커서도 깜빡이지 않습니다.
- 글자당 70ms로 짧은 문장이 1초 남짓에 끝납니다.

**핵심 코드**
- 구현 키워드: setInterval, sr-only, Reduced motion
- 컴포넌트: `templates/typewriter/Typewriter.tsx`
- 사용 예: `templates/typewriter/TypewriterDemo.tsx`
- 내보내는 것: Typewriter

```tsx
export interface TypewriterProps {
  readonly text: string;
  /** Milliseconds per character. */
  readonly speed?: number;
  readonly className?: string;
}
```

---

## rotating-words — 단어 바꾸기 (Rotating Words)

> 한 자리의 단어가 차례로 바뀌기

문장의 마지막 단어가 일정한 간격으로 위로 빠지고 다음 단어가 올라오는 표현입니다. 하나의 문장으로 여러 쓰임을 보여 줄 때 쓰고, 멈추기 버튼으로 언제든 멈출 수 있습니다.

- 다른 이름: 단어 회전, 바뀌는 문구, word rotator, text rotate
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/rotating-words

**언제 쓰나**
- 디자인, 문서, 발표처럼 같은 문장에 들어갈 쓰임이 여러 개일 때
- 소개 페이지의 큰 제목
- 단어 길이가 비슷할 때

**쓰면 안 될 때**
- 바뀌는 단어를 꼭 읽어야 하는 정보
- 버튼이나 링크 안의 글
- 멈출 방법 없이 5초 넘게 움직일 때

**대안 패턴**
- 타이핑 효과 (`typewriter` → text-motion.md): 한 문장을 한 번만 써 보일 때
- 흐르는 글자 (`marquee` → text-motion.md): 여러 항목을 계속 흘려 보낼 때

**접근성 체크**
- 화면 읽기에는 모든 단어를 한 번에 읽어 주고 바뀔 때마다 알리지 않습니다.
- 멈추기 버튼으로 움직임을 멈출 수 있습니다(WCAG 2.2.2).
- 동작 줄이기에서는 첫 단어에서 멈추고 버튼도 숨깁니다.
- 멈추기 버튼은 aria-pressed로 상태를 알립니다.

**핵심 코드**
- 구현 키워드: CSS transition, WCAG 2.2.2, Reduced motion
- 컴포넌트: `templates/rotating-words/RotatingWords.tsx`
- 사용 예: `templates/rotating-words/RotatingWordsDemo.tsx`
- 내보내는 것: RotatingWords

```tsx
export interface RotatingWordsProps {
  /** Text before the changing word. */
  readonly lead: string;
  readonly words: readonly string[];
  readonly interval?: number;
  readonly pauseLabel?: string;
  readonly playLabel?: string;
}
```

---

## marquee — 흐르는 글자 (Marquee)

> 옆으로 끝없이 흘러가는 띠

무료 배송, 오늘 출발 같은 짧은 문구가 띠 안에서 옆으로 끝없이 흘러가는 표현입니다. 같은 목록을 두 번 이어 붙여 이음매 없이 반복하고, 마우스를 올리거나 멈추기 버튼을 누르면 멈춥니다.

- 다른 이름: 마키, 티커, 흐르는 띠, ticker, scrolling text
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/marquee
- 이름의 유래: 극장 입구 차양 간판(marquee)에 공연 이름이 흘러가듯 표시되던 데서 온 이름이에요. 초기 웹에는 같은 이름의 HTML 태그 <marquee>도 있었어요.

**언제 쓰나**
- 배송, 혜택처럼 짧고 덜 중요한 문구 여러 개
- 로고나 고객사 이름을 나열할 때
- 페이지 맨 위의 얇은 띠

**쓰면 안 될 때**
- 꼭 읽어야 하는 공지(배너 사용)
- 누를 수 있는 링크가 많은 목록
- 본문 사이에 두어 읽기를 방해할 때

**대안 패턴**
- 배너 알림 (`alert-banner` → feedback.md): 꼭 읽어야 하는 공지
- 캐러셀 (`carousel` → card-gallery.md): 사용자가 넘기며 볼 때

**접근성 체크**
- 두 번째 목록은 aria-hidden이라 화면 읽기에서 한 번만 들립니다.
- 마우스를 올리거나 포커스가 들어오면 멈추고, 멈추기 버튼도 있습니다(WCAG 2.2.2).
- 동작 줄이기에서는 흐르지 않고 줄바꿈해 모두 보여 줍니다.
- 띠 전체에 aria-label로 이름을 붙입니다.

**핵심 코드**
- 구현 키워드: CSS animation, WCAG 2.2.2, Reduced motion
- 컴포넌트: `templates/marquee/Marquee.tsx`
- 사용 예: `templates/marquee/MarqueeDemo.tsx`
- 내보내는 것: Marquee

```tsx
export interface MarqueeProps {
  readonly label: string;
  readonly items: readonly ReactNode[];
  /** Seconds for one full loop. */
  readonly duration?: number;
  readonly pauseLabel?: string;
  readonly playLabel?: string;
}
```

---

## text-scramble — 글자 섞기 (Text Scramble)

> 섞였다가 맞춰지는 글자

기호들이 빠르게 바뀌다가 왼쪽부터 한 글자씩 진짜 글자로 맞춰지는 표현입니다. 연결, 해독처럼 무언가 처리되어 결과가 나오는 순간을 연출합니다.

- 다른 이름: 스크램블, 해독 효과, decode effect, glitch text
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/text-scramble

**언제 쓰나**
- 연결 완료, 인증 성공처럼 처리 결과가 나오는 순간
- 기술, 보안 느낌의 브랜드
- 짧은 제목 한 줄

**쓰면 안 될 때**
- 긴 문장이나 본문
- 실제 처리 시간을 감추려고 길게 끌 때
- 자주 반복되는 상태 문구

**대안 패턴**
- 타이핑 효과 (`typewriter` → text-motion.md): 한 글자씩 차분히 써 보일 때
- 페이드 (`fade` → motion.md): 결과를 조용히 바꿀 때

**접근성 체크**
- 화면 읽기에는 sr-only로 진짜 문장만 줍니다.
- 섞이는 기호는 aria-hidden입니다.
- 결과 문구는 role=status 영역 안에 있어 바뀌면 알려 줍니다.
- 동작 줄이기에서는 섞지 않고 결과를 바로 보여 줍니다.

**핵심 코드**
- 구현 키워드: requestAnimationFrame, role=status, Reduced motion
- 컴포넌트: `templates/text-scramble/TextScramble.tsx`
- 사용 예: `templates/text-scramble/TextScrambleDemo.tsx`
- 내보내는 것: TextScramble

```tsx
export interface TextScrambleProps {
  readonly text: string;
  readonly duration?: number;
  readonly className?: string;
}
```

---

## staggered-text-reveal — 글자·줄 순차 등장 (Staggered Text Reveal)

> 줄이나 단어가 간격을 두고 나타나기

제목의 줄이나 단어가 짧은 간격을 두고 아래에서 올라오며 나타나는 표현입니다. 읽는 순서대로 등장해 문장의 리듬을 살립니다.

- 다른 이름: 줄 단위 등장, 단어 단위 등장, split text, line reveal
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/staggered-text-reveal

**언제 쓰나**
- 두세 줄짜리 큰 제목
- 소개 페이지의 첫 화면
- 문장의 리듬이 중요한 카피

**쓰면 안 될 때**
- 긴 문단(마지막 단어가 너무 늦게 나타남)
- 자주 보는 화면의 제목
- 글자 단위로 쪼갠 한글(받침과 모양이 어색해짐)

**대안 패턴**
- 마스크 리빌 (`mask-reveal` → text-motion.md): 줄이 가림 아래에서 올라올 때
- 순차 등장 (`stagger` → motion.md): 카드나 목록 항목을 차례로 보여 줄 때

**접근성 체크**
- 화면 읽기에는 sr-only로 문장 전체를 한 번에 줍니다.
- 쪼갠 줄과 단어는 aria-hidden이라 끊어 읽히지 않습니다.
- 동작 줄이기에서는 모두 한 번에 보여 줍니다.
- 단위 선택은 라디오 버튼이라 키보드로 바꿀 수 있습니다.

**핵심 코드**
- 구현 키워드: @starting-style, transition-delay, Reduced motion
- 컴포넌트: `templates/staggered-text-reveal/StaggeredText.tsx`
- 사용 예: `templates/staggered-text-reveal/StaggeredTextDemo.tsx`
- 내보내는 것: StaggeredText

```tsx
export interface StaggeredTextProps {
  readonly lines: readonly string[];
  /** Reveal line by line or word by word. */
  readonly by?: "line" | "word";
  /** Gap between pieces in ms. */
  readonly gap?: number;
  readonly className?: string;
}
```

---

## fade-up — 페이드 업 (Fade Up)

> 글자가 위로 움직이며 선명해짐

글자가 아래에서 10px 남짓 올라오며 투명에서 선명해지는 가장 무난한 등장 효과입니다. 제목, 본문, 버튼을 조금씩 늦게 보여 읽는 순서를 안내합니다.

- 다른 이름: 위로 페이드, 올라오며 나타나기, fade in up, slide up fade
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/fade-up

**언제 쓰나**
- 새 기능 소개, 빈 화면 안내 같은 짧은 글 묶음
- 화면이 처음 열릴 때 핵심 문구
- 다른 효과가 과해 보일 때 기본값으로

**쓰면 안 될 때**
- 이미 읽고 있는 글이 바뀔 때(그 자리에서 바로 바꾸기)
- 긴 거리를 올라오는 큰 움직임
- 모든 요소에 일괄 적용

**대안 패턴**
- 블러 인 (`blur-in` → text-motion.md): 초점이 맞춰지는 느낌을 줄 때
- 스크롤 등장 (`scroll-reveal` → motion.md): 스크롤해 보일 때 나타날 때

**접근성 체크**
- 글은 처음부터 문서에 있어 화면 읽기는 기다리지 않습니다.
- 동작 줄이기에서는 이동 없이 투명도만 바꿉니다.
- 이동 거리는 CSS 변수로 조절하며 기본 12px입니다.
- 각 요소의 시작은 120ms 간격으로 짧게 둡니다.

**핵심 코드**
- 구현 키워드: @starting-style, CSS variables, Reduced motion
- 컴포넌트: `templates/fade-up/FadeUp.tsx`
- 사용 예: `templates/fade-up/FadeUpDemo.tsx`
- 내보내는 것: FadeUp

```tsx
export interface FadeUpProps {
  readonly children: ReactNode;
  /** Start delay in ms, to follow a heading with its body text. */
  readonly delay?: number;
  /** Distance travelled, in px. Keep it short (8–16). */
  readonly distance?: number;
}
```

---

## animated-highlight — 강조 애니메이션 (Animated Highlight)

> 핵심 구절에 형광펜이 칠해짐

문장 속 핵심 구절 뒤로 형광펜이 왼쪽부터 칠해지는 표현입니다. 화면에 처음 보일 때 한 번만 칠하고, 진짜 mark 요소라 움직임이 없어도 강조가 남습니다.

- 다른 이름: 형광펜 효과, 밑줄 강조, marker highlight, text highlight
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/animated-highlight

**언제 쓰나**
- 요금, 혜택 안내에서 가장 중요한 조건 하나
- 긴 문장 속 꼭 기억할 구절
- 스크롤로 내려와 처음 보는 섹션

**쓰면 안 될 때**
- 한 문단에 여러 곳(강조가 흐려짐)
- 링크처럼 보일 수 있는 색
- 불리한 조건을 숨기고 유리한 것만 강조할 때

**대안 패턴**
- 페이드 업 (`fade-up` → text-motion.md): 문장 전체를 차분히 보여 줄 때
- 배지 (`badge` → indicator.md): 짧은 꼬리표로 강조할 때

**접근성 체크**
- mark 요소라 강조가 의미로도 전달됩니다.
- 관찰 기능이 없거나 동작 줄이기에서는 처음부터 칠해진 상태로 보입니다.
- 글자색은 그대로 두고 배경만 칠해 대비를 유지합니다.
- 한 번 칠한 뒤에는 다시 지우지 않습니다.

**핵심 코드**
- 구현 키워드: IntersectionObserver, mark, Reduced motion
- 컴포넌트: `templates/animated-highlight/AnimatedHighlight.tsx`
- 사용 예: `templates/animated-highlight/AnimatedHighlightDemo.tsx`
- 내보내는 것: AnimatedHighlight

```tsx
export interface AnimatedHighlightProps {
  readonly children: ReactNode;
  readonly delay?: number;
}
```

---

## mask-reveal — 마스크 리빌 (Mask Reveal)

> 가림 아래에서 글자가 올라옴

각 줄이 보이지 않는 가장자리 아래에 숨어 있다가 위로 미끄러져 드러나는 표현입니다. 줄마다 overflow-hidden 상자 안에서 한 줄 높이만큼 아래에서 시작합니다.

- 다른 이름: 가림 효과, 라인 리빌, text mask, clip reveal
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/mask-reveal

**언제 쓰나**
- 캠페인, 컬렉션 공개처럼 무게감 있는 큰 제목
- 어두운 배경의 짧은 두세 줄
- 공개 날짜처럼 순서가 있는 줄

**쓰면 안 될 때**
- 작은 글씨(움직임이 잘 보이지 않음)
- 줄바꿈 위치가 화면마다 달라지는 긴 문장
- 읽기 중심의 본문

**대안 패턴**
- 글자·줄 순차 등장 (`staggered-text-reveal` → text-motion.md): 가림 없이 투명도로 나타날 때
- 블러 인 (`blur-in` → text-motion.md): 흐린 글자가 선명해질 때

**접근성 체크**
- 화면 읽기에는 sr-only로 모든 줄을 한 번에 줍니다.
- 움직이는 줄은 aria-hidden입니다.
- 동작 줄이기에서는 바로 보여 줍니다.
- 줄 상자 아래 여백을 둬 받침이 잘리지 않습니다.

**핵심 코드**
- 구현 키워드: @starting-style, overflow-hidden, Reduced motion
- 컴포넌트: `templates/mask-reveal/MaskReveal.tsx`
- 사용 예: `templates/mask-reveal/MaskRevealDemo.tsx`
- 내보내는 것: MaskReveal

```tsx
export interface MaskRevealProps {
  readonly lines: readonly string[];
  readonly gap?: number;
  readonly className?: string;
}
```

---

## blur-in — 블러 인 (Blur In)

> 흐린 글자가 선명해짐

흐리고 옅은 글자가 초점이 맞춰지듯 선명해지는 표현입니다. 짧은 문장을 차분하고 고급스럽게 보여 주며, blur 필터는 비용이 커서 제목 한 줄에만 씁니다.

- 다른 이름: 흐림 효과, 초점 맞추기, focus in, blur reveal
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/blur-in

**언제 쓰나**
- 오늘의 문장, 인용처럼 짧고 분위기가 중요한 글
- 사진 위 큰 제목
- 화면을 처음 열 때 한 번

**쓰면 안 될 때**
- 넓은 영역이나 긴 본문(성능 부담)
- 저사양 기기가 많은 서비스
- 빠르게 읽어야 하는 안내

**대안 패턴**
- 페이드 업 (`fade-up` → text-motion.md): 더 가볍게 나타나게 할 때
- 마스크 리빌 (`mask-reveal` → text-motion.md): 줄이 가림에서 올라올 때

**접근성 체크**
- 글은 처음부터 문서에 있어 화면 읽기는 기다리지 않습니다.
- 동작 줄이기에서는 흐림 없이 바로 보여 줍니다.
- 흐림은 700ms 안에 끝나 읽기를 오래 막지 않습니다.
- 배경과 글자 대비는 최종 상태 기준 4.5:1 이상입니다.

**핵심 코드**
- 구현 키워드: @starting-style, CSS filter, Reduced motion
- 컴포넌트: `templates/blur-in/BlurIn.tsx`
- 사용 예: `templates/blur-in/BlurInDemo.tsx`
- 내보내는 것: BlurIn

```tsx
export interface BlurInProps {
  readonly children: ReactNode;
  readonly delay?: number;
}
```
