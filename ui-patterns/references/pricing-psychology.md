# 가격의 심리 (pricing-psychology)

같은 가격과 구성을 보여 주는 방식이 선택에 주는 영향. 구분: 개념. 항목 4개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `anchoring` 앵커링: 처음 본 숫자가 이후 판단 기준이 된다
- `compromise-effect` 타협 효과: 옵션 구성에 따라 중간 선택지가 합리적으로 느껴지는 경향
- `decoy-effect` 미끼 효과: 한 선택지에 밀리는 대안이 추가되면 상대적 선호가 달라질 수 있는 경향
- `left-digit-effect` 왼쪽 숫자 효과: 맨 앞 숫자가 달라질 때 같은 금액 차이가 크게 느껴질 수 있는 효과

---
## anchoring — 앵커링 (Anchoring)

> 처음 본 숫자가 이후 판단 기준이 된다

처음 제시된 숫자가 닻처럼 기준이 되어 이후 판단에 영향을 준다는 원리입니다. 정가를 먼저 보여 주면 할인가가 더 싸게 느껴지므로, 실제로 판매된 적 있는 가격만 기준으로 써야 합니다.

- 다른 이름: 앵커 효과, 닻 내림 효과, 스팀, Steam, anchoring bias, reference price
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/anchoring
- 실서비스 예시: 스팀 · 정가 취소선과 할인율 먼저 보여 주기 — 할인 상품에 실제 판매된 정가 취소선과 할인율 배지(-50%)를 할인가 옆에 나란히 둬요. 정가가 기준점(앵커)이 되어 할인 폭을 한눈에 체감할 수 있고, 실제로 판매된 적 있는 가격만 기준으로 허용해요. (참고: [Steamworks 공식 할인 규정](https://partner.steamgames.com/doc/marketing/discounts))
- 이름의 유래: 배가 닻(anchor)을 내리면 그 근처에 머물듯, 처음 본 숫자 근처에서 판단한다는 뜻이에요. 1974년 아모스 트버스키(Amos Tversky)와 대니얼 카너먼이 소개했어요.

**언제 쓰나**
- 할인 전 가격, 비교 가격을 보여 줄 때
- 요금제 순서를 정할 때
- 가격 표시의 정직성을 검토할 때

**쓰면 안 될 때**
- 판매한 적 없는 부풀린 정가를 보여 줄 때
- 기준 가격의 출처를 숨길 때
- 비교 대상이 다른 상품일 때

**대안 패턴**
- 취소선 가격 (`strikethrough-price` → pricing-display.md): 할인 전후 가격 표시
- 미끼 효과 (`decoy-effect` → pricing-psychology.md): 선택지 구성으로 판단이 달라질 때

**접근성 체크**
- 취소선 가격은 정가라는 글자를 함께 둬 화면 읽기에서도 뜻이 전해지게 합니다.
- 할인 금액을 글로 적습니다.
- 색과 취소선만으로 의미를 전하지 않습니다.
- 가격은 tabular-nums로 정렬합니다.

**핵심 코드**
- 구현 키워드: 기준점
- 데모 구현: `templates/anchoring/AnchoringDemo.tsx`

---

## compromise-effect — 타협 효과 (Compromise Effect)

> 옵션 구성에 따라 중간 선택지가 합리적으로 느껴지는 경향

가격과 혜택의 상·하한이 바뀌면 같은 요금제가 중간 선택지로 보일 수 있습니다. 상위 요금제를 추가하거나 추천 표시를 켜서 구성이 주는 인상과 라벨의 강조를 따로 살펴볼 수 있습니다.

- 다른 이름: 가운데 요금제, 중간 옵션, 스타벅스, Starbucks
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/compromise-effect
- 실서비스 예시: 스타벅스 · Tall · Grande · Venti 3단계 컵 크기 — Tall과 Grande만 있을 때는 Grande가 가장 큰 옵션이지만, Venti가 더해지면 Grande가 가장 작은 것과 가장 큰 것 사이의 무난한 중간 선택지로 느껴져요. (참고: [Starbucks 공식 메뉴](https://www.starbucks.com/menu))
- 이름의 유래: 1989년 이타마르 시몬슨(Itamar Simonson)의 연구로 알려진 개념이에요. 양 끝 사이의 중간 안이 무난한 타협(compromise)처럼 느껴진다는 뜻이에요.

**언제 쓰나**
- 같은 요금제가 비교 대상의 구성에 따라 어떻게 보이는지 확인할 때

**쓰면 안 될 때**
- 추천 표시 하나만 보고 요금제의 실제 선택 비율을 단정할 때

**대안 패턴**
- 미끼 효과 (`decoy-effect` → pricing-psychology.md): 한 옵션보다 뚜렷하게 불리한 대안을 추가했을 때의 비교
- 요금제 비교 (`pricing-plan-comparison` → pricing-display.md): 청구 주기와 포함 혜택을 같은 기준으로 표시

**접근성 체크**
- 추천은 텍스트로 표시하고 요금제를 대신 선택하지 않습니다.

**핵심 코드**
- 구현 키워드: 선택 맥락
- 데모 구현: `templates/compromise-effect/CompromiseEffectDemo.tsx`

---

## decoy-effect — 미끼 효과 (Decoy Effect)

> 한 선택지에 밀리는 대안이 추가되면 상대적 선호가 달라질 수 있는 경향

한 선택지가 가격이 같으면서 혜택이 적은 대안보다 우위에 있으면 그 선택지가 더 좋아 보일 수 있습니다. 정기 구독에서 비교 옵션을 추가해 구성을 직접 확인합니다.

- 다른 이름: 유인 효과, 이코노미스트, The Economist, Attraction Effect
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/decoy-effect
- 실서비스 예시: 이코노미스트 · 디지털 · 종이 · 종이와 디지털 3구독 — 이코노미스트 구독 가격표에서 ‘종이+디지털’과 같은 가격의 ‘종이 전용’ 옵션을 추가하면, 같은 돈에 온라인 기사까지 받는 묶음 구독이 훨씬 유리해 보여요. 댄 애리얼리의 실험으로 널리 알려진 대표 사례예요. (참고: [The Economist 구독 안내](https://myaccount.economist.com/s/subscribe))
- 이름의 유래: 미끼(decoy) 선택지를 하나 더 두면 다른 선택지가 돋보인다는 뜻이에요. 1982년 조엘 후버(Joel Huber) 등의 연구로 알려졌고, 비대칭 지배 효과라고도 해요.

**언제 쓰나**
- 선택지를 더했을 때 기존 옵션의 상대적 매력이 어떻게 달라 보이는지 설명할 때

**쓰면 안 될 때**
- 구매자가 이용할 수 없는 허위 옵션을 노출하거나 특정 요금제를 고르도록 오도할 때

**대안 패턴**
- 타협 효과 (`compromise-effect` → pricing-psychology.md): 중간 옵션이 보이는 위치에 초점을 맞출 때

**접근성 체크**
- 가격과 포함 혜택을 각 옵션에 동일한 구조의 텍스트로 표시합니다.

**핵심 코드**
- 구현 키워드: 비대칭 지배
- 데모 구현: `templates/decoy-effect/DecoyEffectDemo.tsx`

---

## left-digit-effect — 왼쪽 숫자 효과 (Left-Digit Effect)

> 맨 앞 숫자가 달라질 때 같은 금액 차이가 크게 느껴질 수 있는 효과

5,800원에서 5,900원으로 오를 때와 5,900원에서 6,000원으로 오를 때의 차이는 모두 100원입니다. 첫 자리만 바뀌는 조건의 가격 쌍을 비교할 수 있습니다.

- 다른 이름: 끝자리 가격, 첫 자리 효과, 이케아, IKEA
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/left-digit-effect
- 실서비스 예시: 이케아 · 10,000원 대신 9,900원 끝자리 가격표 — 매장과 온라인 가격표에서 10,000원·20,000원 대신 9,900원·19,900원처럼 앞자리 숫자를 한 단계 낮춰 표기해요. 실제 차이는 100원뿐이지만 맨 앞 숫자가 달라 체감 가격대가 한 단계 낮게 읽혀요. (참고: [IKEA 공식 온라인 스토어](https://www.ikea.com/kr/ko/))

**언제 쓰나**
- 표시 숫자가 가격 지각에 주는 영향을 설명할 때

**쓰면 안 될 때**
- 표시 방식 때문에 실제 가격이나 차액을 확인하기 어렵게 만들 때

**대안 패턴**
- 취소선 가격 (`strikethrough-price` → pricing-display.md): 실제 할인 금액의 기준값과 적용가를 정확히 전달할 때

**접근성 체크**
- 첫 자리 강조에 색상 외에도 굵기와 설명을 함께 쓰고 차액을 읽을 수 있게 합니다.

**핵심 코드**
- 구현 키워드: 가격 인식
- 데모 구현: `templates/left-digit-effect/LeftDigitEffectDemo.tsx`
