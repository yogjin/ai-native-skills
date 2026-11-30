# 완료와 보상 (completion)

끝냈다는 감각을 주는 화면. 구분: 컴포넌트. 항목 9개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `success-screen` 완료 화면: 결제·가입 뒤 결과와 다음 단계
- `success-checkmark` 체크 애니메이션: 그려지는 체크 표시
- `confetti` 축하 효과: 목표 달성 순간의 종이 조각
- `receipt-summary` 영수증 요약: 주문 내역을 한눈에 정리
- `streak` 연속 기록: 며칠째 이어 가는 기록
- `achievement-badge` 업적 배지: 달성 전 잠금, 획득 순간, 배지 진열
- `completed-task-strikethrough` 할 일 줄긋기: 체크한 할 일에 줄을 긋기
- `completion-stamp` 완료 스탬프: 끝낸 카드에 도장 찍기
- `send-animation` 보냄 애니메이션: 보낸 순간을 짧은 움직임으로 표시

---
## success-screen — 완료 화면 (Success Screen)

> 결제·가입 뒤 결과와 다음 단계

결제나 가입을 마친 직후 결과를 분명한 제목으로 알리고, 주문 번호와 금액처럼 바로 확인하고 싶은 정보와 다음 행동을 함께 보여 주는 화면입니다. 화면 읽기 사용자가 결과를 바로 듣도록 제목으로 포커스를 옮깁니다.

- 다른 이름: 결제 완료, 주문 완료, 완료 페이지, confirmation page, thank you page
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/success-screen

**언제 쓰나**
- 결제, 주문, 가입, 예약처럼 되돌리기 어려운 일을 마친 직후
- 번호나 금액을 다시 확인하고 싶어 할 때
- 다음에 할 일이 정해져 있을 때

**쓰면 안 될 때**
- 저장처럼 가벼운 결과(토스트 사용)
- 같은 화면에서 계속 작업할 때(인라인 확인 메시지 사용)
- 광고와 추천으로 결과를 덮을 때

**대안 패턴**
- 제출 완료 안내 (`confirmation-message` → feedback.md): 화면 이동 없이 결과를 알릴 때
- 영수증 요약 (`receipt-summary` → completion.md): 금액 내역을 자세히 보여 줄 때

**접근성 체크**
- 화면이 열리면 제목으로 포커스를 옮겨 결과를 먼저 읽게 합니다.
- 확인할 정보는 dl 목록으로 이름과 값을 묶습니다.
- 체크 아이콘은 장식이라 aria-hidden입니다.
- 다음 행동 버튼은 주요와 보조를 모양으로 구분합니다.

**핵심 코드**
- 구현 키워드: Focus management, dl, Next step
- 컴포넌트: `templates/success-screen/SuccessScreen.tsx`
- 사용 예: `templates/success-screen/SuccessScreenDemo.tsx`
- 내보내는 것: SuccessScreen

```tsx
export interface SuccessScreenProps {
  readonly title: string;
  /** Key facts people want to check right away (order number, amount, arrival). */
  readonly details: readonly { readonly label: string; readonly value: string }[];
  readonly primary: ReactNode;
  readonly secondary?: ReactNode;
}
```

---

## success-checkmark — 체크 애니메이션 (Success Checkmark)

> 그려지는 체크 표시

원이 채워진 뒤 체크 표시가 한 획으로 그려지는 완료 표시입니다. 송금처럼 기다린 끝에 성공한 순간에 짧게 쓰고, 결과는 글자로도 함께 알립니다.

- 다른 이름: 체크 표시, 완료 체크, animated check, success tick
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/success-checkmark

**언제 쓰나**
- 송금, 결제처럼 잠깐 기다린 뒤 성공했을 때
- 결과 화면의 첫 시선
- 한 화면에 한 번

**쓰면 안 될 때**
- 목록의 항목마다 반복될 때
- 실패 가능성을 숨기고 성공처럼 보일 때
- 오래 끄는 화려한 연출

**대안 패턴**
- 완료 화면 (`success-screen` → completion.md): 결과와 다음 단계를 함께 보여 줄 때
- 축하 효과 (`confetti` → completion.md): 목표 달성처럼 큰 성취일 때

**접근성 체크**
- 체크 표시는 role=img와 이름(보냈어요)을 가집니다.
- 결과 문구를 role=status로 함께 알립니다.
- 동작 줄이기에서는 그리지 않고 완성된 표시를 바로 보여 줍니다.
- 보내는 중에는 버튼을 비활성으로 두어 두 번 보내지 않게 합니다.

**핵심 코드**
- 구현 키워드: SVG, stroke-dashoffset, Reduced motion
- 컴포넌트: `templates/success-checkmark/SuccessCheckmark.tsx`
- 사용 예: `templates/success-checkmark/SuccessCheckmarkDemo.tsx`
- 내보내는 것: SuccessCheckmark

```tsx
export interface SuccessCheckmarkProps {
  /** Spoken text, e.g. "보냈어요". */
  readonly label: string;
  readonly size?: number;
}
```

---

## confetti — 축하 효과 (Confetti)

> 목표 달성 순간의 종이 조각

30일 걷기처럼 오래 걸린 목표를 이룬 순간 종이 조각이 한 번 터져 흩어지는 효과입니다. 장식일 뿐이라 화면 읽기에서는 숨기고, 달성 문구를 함께 보여 줍니다.

- 다른 이름: 컨페티, 폭죽 효과, celebration, party popper
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/confetti

**언제 쓰나**
- 오랜 목표를 이룬 드문 순간
- 첫 결제, 첫 판매처럼 의미 있는 첫 경험
- 즐거운 분위기의 서비스

**쓰면 안 될 때**
- 자주 일어나는 일(축하가 소음이 됨)
- 업무 도구의 평범한 저장
- 실패나 경고와 같은 화면

**대안 패턴**
- 체크 애니메이션 (`success-checkmark` → completion.md): 조용히 성공을 알릴 때
- 업적 배지 (`achievement-badge` → completion.md): 달성을 기록으로 남길 때

**접근성 체크**
- 효과는 aria-hidden이고 달성은 role=status 문구로 알립니다.
- 동작 줄이기에서는 터뜨리지 않습니다.
- 한 번만 재생하고 1.2초 안에 사라집니다.
- pointer-events: none이라 아래 버튼을 가리지 않습니다.

**핵심 코드**
- 구현 키워드: Web Animations API, aria-hidden, Reduced motion
- 컴포넌트: `templates/confetti/Confetti.tsx`
- 사용 예: `templates/confetti/ConfettiDemo.tsx`
- 내보내는 것: Confetti

```tsx
export interface ConfettiProps {
  /** Increase it to burst again; 0 never bursts. */
  readonly trigger: number;
  readonly pieces?: number;
}
```

---

## receipt-summary — 영수증 요약 (Receipt Summary)

> 주문 내역을 한눈에 정리

결제 금액과 결제 수단을 맨 위에 두고, 품목은 한 번 눌러 펼쳐 보게 한 주문 요약입니다. 금액은 오른쪽 정렬과 고정폭 숫자로 맞추고, 할인은 색과 함께 빼기 기호로 표시합니다.

- 다른 이름: 주문 요약, 결제 내역, order summary, receipt
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/receipt-summary

**언제 쓰나**
- 주문 완료 화면이나 주문 내역 상세
- 품목이 여러 개라 합계부터 확인할 때
- 할인, 배송비가 금액에 영향을 줄 때

**쓰면 안 될 때**
- 품목이 하나뿐일 때(합계만 보여 주기)
- 결제 전 장바구니(수정할 수 있는 목록 사용)
- 세금 계산서처럼 형식이 정해진 문서

**대안 패턴**
- 완료 화면 (`success-screen` → completion.md): 결과와 다음 단계를 함께 보여 줄 때
- 데이터 테이블 (`data-table` → list-table.md): 많은 주문을 비교할 때

**접근성 체크**
- 품목 펼치기 버튼은 aria-expanded와 aria-controls를 가집니다.
- 합계 항목은 dl로 이름과 금액을 묶습니다.
- 할인은 빼기 기호를 붙여 색 없이도 알 수 있습니다.
- tabular-nums로 금액 자릿수를 맞춥니다.

**핵심 코드**
- 구현 키워드: dl, aria-expanded, tabular-nums
- 컴포넌트: `templates/receipt-summary/ReceiptSummary.tsx`
- 사용 예: `templates/receipt-summary/ReceiptSummaryDemo.tsx`
- 내보내는 것: ReceiptSummary

```tsx
export interface ReceiptSummaryProps {
  readonly items: readonly ReceiptLine[];
  readonly discount?: number;
  readonly shipping?: number;
  readonly paidWith: string;
  readonly currency?: (value: number) => string;
  readonly labels?: {
    readonly items: (count: number) => string;
    readonly subtotal: string;
    readonly discount: string;
    readonly shipping: string;
    readonly total: string;
    readonly free: string;
  };
}
```

---

## streak — 연속 기록 (Streak)

> 며칠째 이어 가는 기록

며칠째 이어 가고 있는지 숫자로 보여 주고, 이번 주의 기록한 날을 표시하는 패턴입니다. 오늘 기록하면 숫자가 한 번 살짝 튀어 늘어난 것을 알립니다.

- 다른 이름: 스트릭, 연속 일수, daily streak, habit tracker
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/streak

**언제 쓰나**
- 운동, 공부, 물 마시기처럼 매일 하는 습관
- 하루 한 번 할 일이 분명할 때
- 끊기지 않게 돕고 싶을 때

**쓰면 안 될 때**
- 매일 할 필요가 없는 일
- 끊기면 벌을 주는 압박으로 쓸 때
- 하루 빠졌다고 모든 기록을 지우는 설계

**대안 패턴**
- 업적 배지 (`achievement-badge` → completion.md): 누적 목표를 기록할 때
- 프로그레스 바 (`progress-bar` → loading.md): 정해진 목표까지의 진행

**접근성 체크**
- 요일마다 기록함, 기록 없음을 글자로 붙여 색에만 기대지 않습니다.
- 연속 일수는 aria-live로 바뀌면 읽힙니다.
- 숫자가 튀는 효과는 동작 줄이기에서 생략합니다.
- 오늘 기록 버튼은 기록 뒤 비활성과 글자로 상태를 알립니다.

**핵심 코드**
- 구현 키워드: aria-live, Habit, Reduced motion
- 컴포넌트: `templates/streak/Streak.tsx`
- 사용 예: `templates/streak/StreakDemo.tsx`
- 내보내는 것: Streak

```tsx
export interface StreakProps {
  readonly count: number;
  readonly days: readonly StreakDay[];
  /** e.g. (count) => `${count}일 연속`. */
  readonly countLabel: (count: number) => string;
  readonly doneLabel?: string;
  readonly missedLabel?: string;
}
```

---

## achievement-badge — 업적 배지 (Achievement Badge)

> 달성 전 잠금, 획득 순간, 배지 진열

아직 잠긴 배지는 남은 진행(4/5)을 둥근 막대로 보여 주고, 달성하면 색이 채워지며 획득 날짜가 표시되는 배지입니다. 잠긴 목표를 숨기지 않아 무엇을 하면 되는지 알 수 있습니다.

- 다른 이름: 배지, 도전 과제, badge collection, achievements
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/achievement-badge

**언제 쓰나**
- 후기, 주문처럼 쌓이는 활동에 목표를 줄 때
- 내 정보 화면의 배지 진열
- 달성 조건을 숫자로 말할 수 있을 때

**쓰면 안 될 때**
- 의미 없는 행동을 부추길 때
- 조건을 숨긴 깜짝 배지만 있을 때
- 배지가 너무 많아 진열이 복잡할 때

**대안 패턴**
- 연속 기록 (`streak` → completion.md): 매일 이어 가는 습관
- 축하 효과 (`confetti` → completion.md): 획득 순간을 크게 축하할 때

**접근성 체크**
- 진행은 4/5처럼 글자로 보여 주고 잠김을 화면 읽기에 알립니다.
- 아이콘과 둥근 막대는 장식이라 aria-hidden입니다.
- 획득 소식은 role=status 문구로 알립니다.
- 각 배지는 figure와 figcaption으로 이름을 붙입니다.

**핵심 코드**
- 구현 키워드: SVG, figure, role=status
- 컴포넌트: `templates/achievement-badge/AchievementBadge.tsx`
- 사용 예: `templates/achievement-badge/AchievementBadgeDemo.tsx`
- 내보내는 것: AchievementBadge

```tsx
export interface AchievementBadgeProps {
  readonly title: string;
  readonly icon: ReactNode;
  readonly progress: number;
  readonly goal: number;
  /** e.g. "11월 3일 획득". */
  readonly earnedOn?: string;
  readonly lockedLabel?: string;
}
```

---

## completed-task-strikethrough — 할 일 줄긋기 (Completed Task Strikethrough)

> 체크한 할 일에 줄을 긋기

할 일을 체크하면 글자 위로 왼쪽부터 줄이 그어지고 회색으로 바뀌는 패턴입니다. 진짜 상태는 체크박스가 가지고, 줄은 끝냈다는 감각을 더하는 시각 표현입니다.

- 다른 이름: 취소선, 할 일 완료, todo strikethrough, check off
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/completed-task-strikethrough

**언제 쓰나**
- 할 일, 장보기처럼 하나씩 지워 가는 목록
- 끝낸 항목도 잠시 목록에 남겨 둘 때
- 진행 개수를 함께 보여 줄 때

**쓰면 안 될 때**
- 끝낸 항목을 바로 목록에서 빼야 할 때
- 삭제와 완료가 헷갈릴 수 있는 곳
- 읽어야 하는 내용을 흐리게 만들 때

**대안 패턴**
- 체크박스 (`checkbox` → selection.md): 완료 표시 없이 선택만 할 때
- 설정 체크리스트 (`setup-checklist` → onboarding.md): 처음 할 일과 진행률

**접근성 체크**
- 완료 상태는 체크박스 자체로 화면 읽기에 전달됩니다.
- 줄은 장식이라 aria-hidden입니다.
- 회색 글자도 배경과 대비를 유지합니다.
- 동작 줄이기에서는 줄을 바로 긋습니다.

**핵심 코드**
- 구현 키워드: Checkbox, CSS transition, Reduced motion
- 컴포넌트: `templates/completed-task-strikethrough/TaskItem.tsx`
- 사용 예: `templates/completed-task-strikethrough/TaskItemDemo.tsx`
- 내보내는 것: TaskItem

```tsx
export interface TaskItemProps {
  readonly label: string;
  readonly done: boolean;
  readonly onToggle: (done: boolean) => void;
}
```

---

## completion-stamp — 완료 스탬프 (Completion Stamp)

> 끝낸 카드에 도장 찍기

미션 카드나 쿠폰을 끝내면 카드 위에 도장이 약간 기울어진 채 꾹 찍히는 표현입니다. 살짝 크게 내려와 제자리에 앉아 종이에 찍히는 느낌을 주고, 완료는 글자로도 알립니다.

- 다른 이름: 도장, 미션 완료, stamp, done stamp
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/completion-stamp

**언제 쓰나**
- 미션, 쿠폰, 스탬프 카드처럼 종이 비유가 맞는 화면
- 끝낸 카드를 목록에 그대로 둘 때
- 가벼운 보상의 순간

**쓰면 안 될 때**
- 진지한 업무 문서의 승인 표시
- 글자를 가려 읽기 어려워질 때
- 여러 카드에 동시에 찍힐 때

**대안 패턴**
- 체크 애니메이션 (`success-checkmark` → completion.md): 도장 대신 체크로 알릴 때
- 업적 배지 (`achievement-badge` → completion.md): 달성을 진열할 때

**접근성 체크**
- 도장은 aria-hidden이고 완료는 role=status 문구로 알립니다.
- pointer-events: none이라 카드의 버튼을 가리지 않습니다.
- 동작 줄이기에서는 내려오는 효과 없이 바로 보입니다.
- 도장 색과 배경 대비를 충분히 둡니다.

**핵심 코드**
- 구현 키워드: @starting-style, aria-hidden, Reduced motion
- 컴포넌트: `templates/completion-stamp/CompletionStamp.tsx`
- 사용 예: `templates/completion-stamp/CompletionStampDemo.tsx`
- 내보내는 것: CompletionStamp

```tsx
export interface CompletionStampProps {
  readonly show: boolean;
  /** Word inside the stamp, e.g. "완료". */
  readonly text: string;
}
```

---

## send-animation — 보냄 애니메이션 (Send Animation)

> 보낸 순간을 짧은 움직임으로 표시

보내기를 누르면 종이비행기가 오른쪽 위로 날아가고 새 비행기가 돌아오며, 보낸 메시지가 대화 아래에서 올라오는 표현입니다. 움직임은 신호일 뿐이고 결과는 대화 목록에 메시지로 남습니다.

- 다른 이름: 전송 애니메이션, 종이비행기, send button, message sent
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/send-animation

**언제 쓰나**
- 채팅, 댓글처럼 보내기가 잦은 입력창
- 보냈다는 감각을 바로 주고 싶을 때
- 보낸 결과가 같은 화면에 나타날 때

**쓰면 안 될 때**
- 전송 실패 가능성이 큰데 성공처럼 보일 때
- 메일처럼 보낸 뒤 화면을 떠날 때
- 긴 비행 연출로 다음 입력을 막을 때

**대안 패턴**
- 로딩 버튼 (`loading-button` → button.md): 보내는 데 시간이 걸릴 때
- 체크 애니메이션 (`success-checkmark` → completion.md): 전송 완료를 크게 알릴 때

**접근성 체크**
- 보내기 버튼은 아이콘만 있어 aria-label로 이름을 붙입니다.
- 입력이 비면 버튼을 비활성으로 둡니다.
- 보낸 메시지는 대화 목록(ol)에 추가되어 화면 읽기로 확인할 수 있습니다.
- 동작 줄이기에서는 비행기와 말풍선 움직임을 생략합니다.

**핵심 코드**
- 구현 키워드: Web Animations API, @starting-style, Reduced motion
- 컴포넌트: `templates/send-animation/SendButton.tsx`
- 사용 예: `templates/send-animation/SendButtonDemo.tsx`
- 내보내는 것: SendButton

```tsx
export interface SendButtonProps {
  readonly label: string;
  readonly disabled?: boolean;
}
```
