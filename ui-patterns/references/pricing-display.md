# 가격과 할인 표시 (pricing-display)

가격, 혜택, 이용 조건을 이해하고 비교하는 UI. 구분: 컴포넌트. 항목 10개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `pricing-plan-comparison` 요금제 비교: 요금제의 전체 가격·청구 주기·혜택을 나란히 비교
- `strikethrough-price` 취소선 가격: 기준 가격과 실제 적용 가격을 함께 표시
- `discount-badge` 할인율 배지: 검증된 기준가로 계산한 할인율
- `countdown` 마감 타이머: 실제 종료 시각까지 남은 시간
- `coupon-claim` 쿠폰 받기: 조건을 보고 쿠폰을 받는 카드
- `bundle-deal` 묶음 할인: 몇 개부터 얼마가 싸지는지 표시
- `low-stock-indicator` 재고 표시: 실제 남은 재고와 품절을 안내
- `lowest-price-label` 최저가 표시: 비교 기간과 범위를 밝힌 최저가
- `reward-points` 적립금 표시: 적립 예정 금액과 지급 조건
- `free-shipping-progress` 무료배송 진행 바: 무료배송까지 남은 금액

---
## pricing-plan-comparison — 요금제 비교 (Pricing Plan Comparison)

> 요금제의 전체 가격·청구 주기·혜택을 나란히 비교

요금제마다 같은 항목과 가격 단위를 사용해 비용과 혜택을 빠르게 비교할 수 있게 합니다. 추천 표시와 실제 선택 상태를 구분합니다.

- 다른 이름: 요금표, Pricing Table, 요금 비교
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/pricing-plan-comparison

**언제 쓰나**
- 구독이나 멤버십에서 청구 단위가 같은 여러 옵션을 제시할 때

**쓰면 안 될 때**
- 요금제 간 혜택을 설명하기 전에 하나의 옵션을 자동 확정할 때

**대안 패턴**
- 타협 효과 (`compromise-effect` → pricing-psychology.md): 중간 옵션과 추천 강조가 어떻게 달리 보이는지 검토할 때

**접근성 체크**
- 라디오 그룹에서 한 요금제를 선택하도록 하고 청구 주기와 포함 여부를 말로도 표시합니다.

**핵심 코드**
- 컴포넌트: `templates/pricing-plan-comparison/PricingPlanComparison.tsx`
- 사용 예: `templates/pricing-plan-comparison/PricingPlanComparisonDemo.tsx`
- 내보내는 것: PricingPlanComparison

---

## strikethrough-price — 취소선 가격 (Strikethrough Price)

> 기준 가격과 실제 적용 가격을 함께 표시

취소선이 들어간 기준 가격 옆에 결제할 금액을 보여 줍니다. 할인 조건은 가격 옆에서 확인할 수 있게 합니다.

- 다른 이름: 할인가, 기준가, 정가
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/strikethrough-price

**언제 쓰나**
- 검증된 비교 기준가와 현재 적용 가격을 함께 보여 줄 때

**쓰면 안 될 때**
- 기준 가격을 확인하기 어려운 상품이나 이미 판매가에 포함된 혜택

**대안 패턴**
- 요금제 비교 (`pricing-plan-comparison` → pricing-display.md): 한 상품의 할인 대신 서로 다른 구성의 가격을 비교할 때

**접근성 체크**
- 기준 가격과 판매가를 텍스트 라벨로 구분하고 취소선이나 색만으로 의미를 전달하지 않습니다.

**핵심 코드**
- 컴포넌트: `templates/strikethrough-price/StrikethroughPrice.tsx`
- 사용 예: `templates/strikethrough-price/StrikethroughPriceDemo.tsx`
- 내보내는 것: StrikethroughPrice

---

## discount-badge — 할인율 배지 (Discount Badge)

> 검증된 기준가로 계산한 할인율

실제로 판매된 적 있는 기준가와 지금 가격으로 할인율을 계산해 보여 주는 배지입니다. 퍼센트 옆에 어떤 가격을 기준으로 했는지 함께 적고, 기준가가 없으면 배지를 그리지 않습니다.

- 다른 이름: 할인율 표시, 세일 배지, 퍼센트 할인, sale badge, percent off
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/discount-badge

**언제 쓰나**
- 최근 판매가보다 실제로 싸졌을 때
- 쿠폰처럼 할인이 겹쳐 최종 할인율이 바뀔 때
- 목록에서 할인 상품을 빠르게 구분할 때

**쓰면 안 될 때**
- 팔린 적 없는 정가를 기준으로 할 때(앵커링 참고)
- 금액 차이가 더 중요할 때(취소선 가격 사용)
- 모든 상품이 늘 할인 중일 때

**대안 패턴**
- 취소선 가격 (`strikethrough-price` → pricing-display.md): 기준가와 적용가를 함께 보여 줄 때
- 앵커링 (`anchoring` → pricing-psychology.md): 첫 숫자가 판단에 주는 영향을 알아볼 때

**접근성 체크**
- 퍼센트와 기준 문구는 화면에만 두고, 스크린 리더에는 한 문장으로 읽어 줍니다.
- 색만이 아니라 글자로 할인율을 보여 줍니다.
- 기준가가 없으면 배지를 그리지 않아 빈 숫자를 읽지 않습니다.

**핵심 코드**
- 구현 키워드: Intl.NumberFormat, sr-only
- 컴포넌트: `templates/discount-badge/DiscountBadge.tsx`
- 사용 예: `templates/discount-badge/DiscountBadgeDemo.tsx`
- 내보내는 것: DiscountBadge

```tsx
export interface DiscountBadgeProps {
  /** Verified reference price (e.g. the price it actually sold at for 30 days). */
  readonly referencePrice: number | null;
  readonly price: number;
  /** What the reference is, e.g. "최근 30일 판매가". */
  readonly referenceLabel: string;
  readonly format?: (value: number) => string;
  readonly labels?: {
    /** Visible basis, e.g. "최근 30일 판매가 39,000원 기준". */
    readonly basis: (reference: string) => string;
    /** Sentence read by screen readers. */
    readonly spoken: (reference: string, percent: number) => string;
  };
}
```

---

## countdown — 마감 타이머 (Countdown)

> 실제 종료 시각까지 남은 시간

정해진 종료 시각까지 남은 시간을 초 단위로 보여 주는 타이머입니다. 남은 시간과 함께 언제 끝나는지 날짜와 시각을 적고, 시간이 다 되면 처음으로 돌아가지 않고 끝났다고 알립니다.

- 다른 이름: 타임 세일 타이머, 남은 시간, 카운트다운, deal timer, countdown timer
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/countdown

**언제 쓰나**
- 타임 특가처럼 끝나는 시각이 정해진 혜택
- 예매, 신청 마감이 가까울 때
- 결제 대기 시간처럼 실제로 시간이 제한될 때

**쓰면 안 될 때**
- 새로고침하면 다시 시작하는 가짜 마감(가짜 긴급함 참고)
- 마감까지 며칠 이상 남았을 때(날짜만 표시)
- 압박을 줄 이유가 없는 화면

**대안 패턴**
- 가짜 긴급함 (`fake-urgency` → dark-patterns.md): 다시 시작하는 타이머가 왜 문제인지 볼 때
- 재고 표시 (`low-stock-indicator` → pricing-display.md): 시간 대신 수량이 제한될 때

**접근성 체크**
- 매초 바뀌는 숫자는 aria-hidden으로 두고, 종료 시각은 글자로 읽어 줍니다.
- 끝나면 role="status"로 한 번만 알립니다.
- 남은 시간을 글자와 숫자로 보여 줘 색에 기대지 않습니다.

**핵심 코드**
- 구현 키워드: setInterval, Date, role=status
- 컴포넌트: `templates/countdown/Countdown.tsx`
- 사용 예: `templates/countdown/CountdownDemo.tsx`
- 내보내는 것: Countdown

```tsx
export interface CountdownProps {
  /** The real end time; the countdown never restarts after it. */
  readonly endsAt: Date;
  /** Spoken and shown end time, e.g. "11월 30일 23:59". */
  readonly endLabel: string;
  readonly endedLabel?: string;
  readonly leftLabel?: string;
}
```

---

## coupon-claim — 쿠폰 받기 (Coupon Claim)

> 조건을 보고 쿠폰을 받는 카드

할인 금액과 사용 조건을 쿠폰 위에 그대로 적고, 버튼 하나로 받게 하는 카드입니다. 받은 뒤에는 버튼이 받았어요로 바뀌어 다시 누를 수 없고, 어디서 쓰는지 바로 알려 줍니다.

- 다른 이름: 쿠폰 다운로드, 쿠폰 발급, 할인 쿠폰, coupon download, claim coupon
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/coupon-claim

**언제 쓰나**
- 최소 주문 금액, 기간, 적용 범위가 있는 쿠폰
- 상품 상세나 이벤트 화면에서 미리 받게 할 때
- 받은 쿠폰을 결제 단계에서 쓰게 할 때

**쓰면 안 될 때**
- 조건 없이 자동으로 적용되는 할인
- 조건이 길어 카드에 다 담을 수 없을 때(상세 안내 연결)
- 코드를 직접 입력해야 할 때(입력 필드 사용)

**대안 패턴**
- 할인율 배지 (`discount-badge` → pricing-display.md): 쿠폰을 적용한 결과를 보여 줄 때
- 숨은 비용 (`hidden-costs` → dark-patterns.md): 조건을 나중에 알리면 생기는 문제를 볼 때

**접근성 체크**
- 카드는 쿠폰 이름으로 된 section이라 내용 묶음으로 읽힙니다.
- 받은 뒤 버튼은 disabled가 되고 이름이 받았어요로 바뀝니다.
- 사용 조건은 목록으로 두어 하나씩 읽힙니다.

**핵심 코드**
- 구현 키워드: button, disabled, role=status
- 컴포넌트: `templates/coupon-claim/CouponClaim.tsx`
- 사용 예: `templates/coupon-claim/CouponClaimDemo.tsx`
- 내보내는 것: CouponClaim

```tsx
export interface CouponClaimProps {
  /** e.g. "5,000원 할인". */
  readonly title: string;
  /** Conditions people must meet: minimum order, period, products. */
  readonly conditions: readonly string[];
  readonly claimed: boolean;
  readonly onClaim: () => void;
  readonly claimLabel?: string;
  readonly claimedLabel?: string;
}
```

---

## bundle-deal — 묶음 할인 (Bundle Deal)

> 몇 개부터 얼마가 싸지는지 표시

수량을 바꾸면 묶음 할인이 언제부터 적용되는지, 적용되면 얼마가 되는지 바로 계산해 보여 주는 수량 선택기입니다. 기준 수량에 못 미치면 몇 개 더 담으면 되는지 알리고, 적용되면 원래 합계를 줄을 그어 함께 둡니다.

- 다른 이름: 수량 할인, 여러 개 구매 할인, 1+1, multi-buy, quantity discount
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/bundle-deal

**언제 쓰나**
- 2개, 3개부터 할인되는 소모품
- 수량에 따라 단가가 달라질 때
- 장바구니에 담기 전에 합계를 보여 줄 때

**쓰면 안 될 때**
- 묶음과 상관없이 단가가 같을 때(수량 선택기 사용)
- 원하지 않는 수량을 담게 유도할 때
- 서로 다른 상품을 묶는 세트 구성

**대안 패턴**
- 숫자 입력 (`number-stepper` → text-input.md): 할인 없이 수량만 고를 때
- 무료배송 진행 바 (`free-shipping-progress` → pricing-display.md): 수량 대신 결제 금액이 기준일 때

**접근성 체크**
- 빼기와 더하기 버튼에 이름이 있고, 한계에 닿으면 disabled가 됩니다.
- 합계는 aria-live로 바뀔 때마다 읽어 줍니다.
- 할인 적용 여부를 색이 아닌 글자로 알립니다.

**핵심 코드**
- 구현 키워드: output, aria-live, del
- 컴포넌트: `templates/bundle-deal/BundleDeal.tsx`
- 사용 예: `templates/bundle-deal/BundleDealDemo.tsx`
- 내보내는 것: BundleDeal

```tsx
export interface BundleDealProps {
  readonly unitPrice: number;
  /** Quantity from which the bundle rate applies. */
  readonly threshold: number;
  /** Discount rate, e.g. 0.1 for 10%. */
  readonly rate: number;
  readonly quantity: number;
  readonly onQuantityChange: (quantity: number) => void;
  readonly max?: number;
  readonly format?: (value: number) => string;
  readonly labels?: {
    readonly applied: (percent: number) => string;
    readonly left: (count: number, percent: number) => string;
  };
}
```

---

## low-stock-indicator — 재고 표시 (Low Stock Indicator)

> 실제 남은 재고와 품절을 안내

선택한 옵션의 실제 재고에 따라 재고 있음, 남은 수량, 품절을 나눠 보여 주는 표시입니다. 수량이 적을 때만 숫자를 보여 주고, 품절이면 구매 대신 재입고 알림처럼 다음에 할 수 있는 일로 바꿉니다.

- 다른 이름: 남은 수량, 품절 표시, 재고 부족, low stock, sold out
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/low-stock-indicator

**언제 쓰나**
- 사이즈, 색상마다 재고가 다를 때
- 남은 수량이 결정에 영향을 줄 때
- 품절 옵션을 고르기 전에 알려야 할 때

**쓰면 안 될 때**
- 재고와 상관없이 늘 적게 보일 때(가짜 희소성 참고)
- 디지털 상품처럼 재고가 없을 때
- 정확한 재고를 알 수 없을 때

**대안 패턴**
- 가짜 희소성 (`fake-scarcity` → dark-patterns.md): 거짓 재고 표시가 왜 문제인지 볼 때
- 희소성 (`scarcity` → cognitive-bias.md): 실제 제약을 알리는 방법을 볼 때

**접근성 체크**
- 상태마다 모양이 다른 아이콘과 글자를 함께 써 색에 기대지 않습니다.
- 옵션을 바꾸면 aria-live로 새 재고 상태를 읽어 줍니다.
- 품절 옵션은 고를 수 있되 다음 행동을 버튼 이름으로 알려 줍니다.

**핵심 코드**
- 구현 키워드: aria-live, radio, SVG
- 컴포넌트: `templates/low-stock-indicator/LowStockIndicator.tsx`
- 사용 예: `templates/low-stock-indicator/LowStockIndicatorDemo.tsx`
- 내보내는 것: LowStockIndicator

```tsx
export interface LowStockIndicatorProps {
  /** Real stock count. */
  readonly stock: number;
  /** At or below this, the count is shown. */
  readonly lowAt?: number;
  readonly labels?: {
    readonly soldOut: string;
    readonly inStock: string;
    readonly left: (count: number) => string;
  };
}
```

---

## lowest-price-label — 최저가 표시 (Lowest Price Label)

> 비교 기간과 범위를 밝힌 최저가

최저가라는 말 옆에 어떤 기간, 어떤 범위에서 비교했는지 확인할 수 있는 표시입니다. 배지는 짧게 두고 기준 보기를 누르면 비교 기간과 조건이 펼쳐집니다.

- 다른 이름: 역대 최저가, 최저가 배지, 가격 비교, lowest price, price history
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/lowest-price-label

**언제 쓰나**
- 최근 일정 기간의 판매가 중 가장 낮을 때
- 비교 범위가 판매처마다 다를 때
- 소비자가 근거를 확인하고 싶어 할 때

**쓰면 안 될 때**
- 비교 기간이나 범위를 밝힐 수 없을 때
- 단순히 할인 중이라는 뜻일 때(할인율 배지 사용)
- 모든 상품에 붙어 의미가 없어질 때

**대안 패턴**
- 할인율 배지 (`discount-badge` → pricing-display.md): 기준가 대비 할인 폭을 보여 줄 때
- 취소선 가격 (`strikethrough-price` → pricing-display.md): 이전 가격과 함께 보여 줄 때

**접근성 체크**
- 기준 보기는 aria-expanded와 aria-controls가 있는 버튼입니다.
- 닫힌 기준 목록은 hidden이라 읽히지 않습니다.
- 배지 글자는 배경과 충분한 대비를 둡니다.

**핵심 코드**
- 구현 키워드: aria-expanded, disclosure
- 컴포넌트: `templates/lowest-price-label/LowestPriceLabel.tsx`
- 사용 예: `templates/lowest-price-label/LowestPriceLabelDemo.tsx`
- 내보내는 것: LowestPriceLabel

```tsx
export interface LowestPriceLabelProps {
  /** e.g. "최근 30일 최저가". */
  readonly label: string;
  /** How it was checked: period and scope. */
  readonly basis: readonly string[];
  readonly basisLabel?: string;
}
```

---

## reward-points — 적립금 표시 (Reward Points)

> 적립 예정 금액과 지급 조건

결제 금액과 적립률로 계산한 적립 예정 금액을 보여 주는 표시입니다. 결제 수단처럼 적립률이 바뀌는 선택을 하면 금액이 바로 바뀌고, 언제 지급되고 어디에 쓸 수 없는지도 함께 적습니다.

- 다른 이름: 포인트 적립, 적립 예정, 캐시백, reward points, cashback
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/reward-points

**언제 쓰나**
- 결제 수단, 등급에 따라 적립률이 다를 때
- 주문 전에 받을 혜택을 알려 줄 때
- 지급 시점과 사용 조건이 있을 때

**쓰면 안 될 때**
- 적립이 확정되지 않은 금액을 확정처럼 보일 때
- 적립 조건이 너무 복잡해 한 줄로 설명되지 않을 때
- 결제와 상관없는 화면

**대안 패턴**
- 할인율 배지 (`discount-badge` → pricing-display.md): 지금 바로 깎이는 혜택일 때
- 무료배송 진행 바 (`free-shipping-progress` → pricing-display.md): 금액 기준을 채우는 혜택일 때

**접근성 체크**
- 적립 예정 금액은 aria-live로 바뀔 때마다 읽어 줍니다.
- 지급 조건은 금액 바로 아래 글자로 둡니다.
- 퍼센트와 금액을 함께 적어 계산 근거를 보여 줍니다.

**핵심 코드**
- 구현 키워드: aria-live, Intl.NumberFormat
- 컴포넌트: `templates/reward-points/RewardPoints.tsx`
- 사용 예: `templates/reward-points/RewardPointsDemo.tsx`
- 내보내는 것: RewardPoints

```tsx
export interface RewardPointsProps {
  readonly price: number;
  /** Earn rate, e.g. 0.01 for 1%. */
  readonly rate: number;
  /** When the points arrive and other conditions. */
  readonly condition: string;
  readonly format?: (value: number) => string;
  readonly earnLabel?: (points: string, percent: number) => string;
}
```

---

## free-shipping-progress — 무료배송 진행 바 (Free Shipping Progress)

> 무료배송까지 남은 금액

장바구니 금액이 무료배송 기준까지 얼마나 남았는지 금액과 막대로 보여 주는 진행 바입니다. 상품을 담을 때마다 남은 금액이 줄고, 기준을 넘으면 무료배송이라고 바뀝니다.

- 다른 이름: 무료배송까지, 배송비 진행률, 장바구니 진행 바, free shipping bar, shipping threshold
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/free-shipping-progress

**언제 쓰나**
- 일정 금액 이상 무료배송일 때
- 장바구니와 상품 추천 옆
- 남은 금액이 크지 않아 채울 만할 때

**쓰면 안 될 때**
- 모든 주문이 무료배송일 때
- 기준이 너무 높아 막대가 거의 비어 있을 때
- 배송비가 지역마다 크게 다를 때

**대안 패턴**
- 프로그레스 바 (`progress-bar` → loading.md): 작업 진행률을 보여 줄 때
- 묶음 할인 (`bundle-deal` → pricing-display.md): 금액 대신 수량이 기준일 때

**접근성 체크**
- 막대는 progress 요소이고 이름이 있습니다.
- 남은 금액은 글자로 함께 보여 주고 aria-live로 알립니다.
- 기준을 넘으면 색과 함께 글자로 무료배송이라고 알립니다.

**핵심 코드**
- 구현 키워드: progress, aria-live
- 컴포넌트: `templates/free-shipping-progress/FreeShippingProgress.tsx`
- 사용 예: `templates/free-shipping-progress/FreeShippingProgressDemo.tsx`
- 내보내는 것: FreeShippingProgress

```tsx
export interface FreeShippingProgressProps {
  readonly total: number;
  readonly threshold: number;
  readonly format?: (value: number) => string;
  readonly labels?: {
    readonly left: (amount: string) => string;
    readonly done: string;
    readonly bar: string;
  };
}
```
