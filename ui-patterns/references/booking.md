# 예약 (booking)

자리와 시간을 잡고, 옮기고, 빈자리를 기다리는 화면. 구분: 컴포넌트. 항목 3개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `service-booking` 서비스·담당자·시간 예약: 서비스를 바꿔도 맞는 담당자·시간은 유지하고 안 맞는 것만 풀기
- `reschedule` 예약 변경: 새 시간을 확정하기 전까지 기존 예약을 유지하고, 요금 차이를 미리 보여 주기
- `waitlist` 대기 명단 등록: 매진된 회차에 대기를 걸고, 순번과 결제 마감 조건을 미리 알리기

---
## service-booking — 서비스·담당자·시간 예약 (Service Booking)

> 서비스를 바꿔도 맞는 담당자·시간은 유지하고 안 맞는 것만 풀기

서비스, 담당자, 시작 시간을 차례로 고르는 예약 화면에서 세 선택이 서로 영향을 주는 패턴입니다. 서비스를 바꾸면 여전히 맞는 담당자와 시간은 그대로 두고, 맞지 않게 된 것만 풀어 이유와 다음 가능한 시간을 알려 줍니다.

- 다른 이름: 예약, 시술 예약, 담당자 선택, 예약 시간, service booking, appointment booking, staff and time booking
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/service-booking

**언제 쓰나**
- 미용실·병원·상담처럼 서비스마다 걸리는 시간과 담당자가 다를 때
- 앞에서 고른 값이 뒤의 선택지를 바꾸는 예약일 때
- 사용자가 서비스를 바꿔 보며 비교할 일이 많을 때

**쓰면 안 될 때**
- 서비스가 하나뿐이라 시간만 고르면 될 때(시간 슬롯 사용)
- 담당자를 고르지 않고 자동 배정할 때
- 선택지가 많아 한 화면에서 서로의 영향을 보여 주기 어려울 때(단계형 폼)

**대안 패턴**
- 시간 슬롯 (`time-slots` → special-input.md): 서비스와 담당자 없이 시간만 고를 때
- 단계형 폼 (`multi-step-form` → text-input.md): 선택을 여러 단계로 나눠 차례로 받을 때

**접근성 체크**
- 서비스·담당자·시간을 각각 fieldset·legend로 묶은 라디오 그룹으로 만듭니다.
- 고를 수 없는 담당자와 시간은 disabled로 두되 자리는 지켜 왜 안 되는지 짐작할 수 있게 합니다.
- 선택이 풀린 이유와 다음 가능 시간은 role="status"로 알립니다.
- 다음 가능 시간은 색 테두리만이 아니라 "다음 가능" 표시로도 알립니다.

**핵심 코드**
- 구현 키워드: Appointments, Dependent fields
- 컴포넌트: `templates/service-booking/ServiceBooking.tsx`
- 사용 예: `templates/service-booking/ServiceBookingDemo.tsx`
- 내보내는 것: ServiceBooking

```tsx
export interface ServiceBookingProps {
  readonly services: readonly BookingService[];
  readonly staff: readonly BookingStaff[];
  /** Start times offered, e.g. ["13:00", "13:30"]. */
  readonly slots: readonly string[];
  /** Closing time in minutes from midnight. */
  readonly closesAt: number;
  readonly initial: { readonly serviceId: string; readonly staffId: string; readonly time: string };
  readonly labels: ServiceBookingLabels;
}
```

---

## reschedule — 예약 변경 (Reschedule)

> 새 시간을 확정하기 전까지 기존 예약을 유지하고, 요금 차이를 미리 보여 주기

예약 변경은 이미 잡은 예약을 다른 날짜·시간으로 옮기는 화면입니다. 지금 예약을 위에 계속 보여 주고 새 시간을 확정하기 전까지 그대로 유지하며, 바뀌는 시간과 주말 요금 같은 차이를 버튼 앞에서 한 줄로 알립니다.

- 다른 이름: 예약 변경, 일정 변경, 예약 옮기기, 시간 변경, reschedule, change booking
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/reschedule

**언제 쓰나**
- 미용실·병원·식당처럼 예약을 옮기는 일이 잦을 때
- 날짜에 따라 요금이나 조건이 달라질 때
- 취소 후 다시 예약하면 자리를 잃을 수 있을 때

**쓰면 안 될 때**
- 처음 예약하는 화면일 때(서비스·담당자·시간 예약)
- 변경이 불가능하고 취소만 되는 예약일 때
- 참석자 여럿의 일정을 함께 맞춰야 할 때

**대안 패턴**
- 서비스·담당자·시간 예약 (`service-booking` → booking.md): 처음 예약할 때
- 시간 슬롯 (`time-slots` → special-input.md): 날짜 없이 시간만 다시 고를 때

**접근성 체크**
- 날짜와 시간을 각각 fieldset·legend로 묶은 라디오 그룹으로 만듭니다.
- 지금 예약한 시간은 비활성화하고 "지금" 표시를 글자로 붙입니다.
- 바뀌는 시간과 요금 차이를 role="status"로 알립니다.
- 버튼 문구에 옮길 날짜와 시간을 넣습니다.

**핵심 코드**
- 구현 키워드: Appointments, Change flows
- 컴포넌트: `templates/reschedule/Reschedule.tsx`
- 사용 예: `templates/reschedule/RescheduleDemo.tsx`
- 내보내는 것: Reschedule

```tsx
export interface RescheduleProps {
  readonly days: readonly RescheduleDay[];
  readonly times: readonly string[];
  readonly booking: Booking;
  readonly labels: RescheduleLabels;
  readonly onConfirm?: (booking: Booking) => void;
}
```

---

## waitlist — 대기 명단 등록 (Waitlist)

> 매진된 회차에 대기를 걸고, 순번과 결제 마감 조건을 미리 알리기

대기 명단 등록은 매진된 회차에 빈자리 알림을 신청하게 하는 화면입니다. 아직 자리가 남은 회차가 있으면 먼저 알려 주고, 신청하면 지금 대기 순번과 알림을 받은 뒤 언제까지 결제해야 하는지 보여 주며, 취소는 한 번에 할 수 있게 합니다.

- 다른 이름: 대기 신청, 빈자리 알림, 취소표 알림, 대기 순번, waitlist, waiting list
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/waitlist

**언제 쓰나**
- 공연·수업·숙소처럼 정원이 있고 취소가 생기는 예약일 때
- 매진 뒤에도 수요를 받아 두고 싶을 때
- 빈자리를 공정한 순서로 나눠야 할 때

**쓰면 안 될 때**
- 자리가 남아 있어 바로 예매하면 될 때(좌석 선택기)
- 재입고 시기가 정해지지 않은 상품일 때(재입고 알림)
- 순번을 알려 줄 수 없는 추첨 방식일 때

**대안 패턴**
- 좌석 선택기 (`seat-map` → special-input.md): 자리가 남아 있을 때 바로 고르게 할 때
- 권한 요청 안내 (`permission-priming` → onboarding.md): 빈자리 알림을 보내기 전 알림 권한을 요청할 때

**접근성 체크**
- 매진된 회차는 라디오 그룹으로, 대기 인원은 글자로 함께 씁니다.
- 좌석 수 버튼에 "좌석 줄이기"·"좌석 늘리기" 이름을 줍니다.
- 신청 후 순번을 role="status"로 알립니다.
- 결제 마감 조건과 취소 버튼을 순번 바로 아래에 둡니다.

**핵심 코드**
- 구현 키워드: Sold out, Notifications
- 컴포넌트: `templates/waitlist/Waitlist.tsx`
- 사용 예: `templates/waitlist/WaitlistDemo.tsx`
- 내보내는 것: Waitlist

```tsx
export interface WaitlistProps {
  readonly sessions: readonly WaitlistSession[];
  readonly maxSeats: number;
  readonly labels: WaitlistLabels;
  readonly onBook?: (sessionId: string) => void;
}
```
