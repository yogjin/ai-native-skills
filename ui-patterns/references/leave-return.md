# 떠남과 다시 옴 (leave-return)

자리를 비우고, 해지하고, 오랜만에 돌아오는 순간의 화면. 구분: 컴포넌트. 항목 5개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `session-timeout` 자동 로그아웃 안내: 남은 시간을 알리고 한 번에 연장하게 하는 경고
- `resume-prompt` 이어서 하기 안내: 멈춘 곳과 진행률을 보여 주고 바로 이어 가게 하기
- `subscription-cancellation` 구독 해지: 끝나는 날짜를 먼저 알리고 한 화면에서 끝내는 해지
- `dormant-account` 휴면 계정 안내: 어느 계정이 언제 휴면됐고 무엇이 남았는지 알리는 안내
- `update-prompt` 업데이트 안내: 미룰 수 있는 업데이트와 꼭 해야 하는 업데이트를 나눠 알리기

---
## session-timeout — 자동 로그아웃 안내 (Session Timeout Warning)

> 남은 시간을 알리고 한 번에 연장하게 하는 경고

한동안 쓰지 않아 로그인이 끝나기 전에 남은 시간과 연장 버튼을 보여 주는 창입니다. 시간이 지나 로그아웃된 뒤에도 쓰던 내용을 저장해 두었는지 알리고, 다시 로그인하면 이어서 쓸 수 있게 합니다.

- 다른 이름: 세션 만료, 로그인 연장, session expiry, idle timeout, keep me signed in
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/session-timeout

**언제 쓰나**
- 금융, 공공처럼 오래 비우면 로그아웃해야 하는 서비스
- 긴 입력 중에 로그인이 끝날 수 있을 때
- 공용 기기에서 쓰는 화면

**쓰면 안 될 때**
- 로그인을 오래 유지해도 되는 서비스
- 남은 시간 없이 갑자기 로그아웃할 때
- 로그아웃하면서 쓰던 내용을 버릴 때

**대안 패턴**
- 마감 타이머 (`countdown` → pricing-display.md): 남은 시간만 보여 줄 때
- 얼럿 다이얼로그 (`alert-dialog` → overlay.md): 일반적인 경고 창

**접근성 체크**
- role="alertdialog"로 제목과 남은 시간을 이어 읽어 줍니다.
- WCAG 2.2.1에 따라 시간 제한을 연장할 방법을 줍니다.
- 로그아웃되면 다시 로그인 버튼으로 포커스를 옮깁니다.

**핵심 코드**
- 구현 키워드: alertdialog, timeout, WCAG 2.2.1
- 컴포넌트: `templates/session-timeout/SessionTimeout.tsx`
- 사용 예: `templates/session-timeout/SessionTimeoutDemo.tsx`
- 내보내는 것: SessionTimeout

```tsx
export interface SessionTimeoutProps {
  /** Seconds left before signing out; 0 means it already happened. */
  readonly remaining: number;
  readonly onExtend: () => void;
  readonly onSignOut: () => void;
  readonly onSignIn: () => void;
  readonly labels?: {
    readonly title: string;
    readonly body: (time: string) => string;
    readonly extend: string;
    readonly signOut: string;
    readonly expiredTitle: string;
    readonly expiredBody: string;
    readonly signIn: string;
  };
}
```

---

## resume-prompt — 이어서 하기 안내 (Resume Prompt)

> 멈춘 곳과 진행률을 보여 주고 바로 이어 가게 하기

다시 돌아온 사람에게 무엇을 어디까지 했는지 알려 주고 버튼 하나로 이어 가게 하는 카드입니다. 진행률을 함께 보여 주고, 처음부터 하거나 닫는 선택도 남깁니다.

- 다른 이름: 이어 보기, 다시 오셨네요, continue watching, pick up where you left off, welcome back
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/resume-prompt

**언제 쓰나**
- 강의, 영상, 긴 글처럼 나눠서 보는 콘텐츠
- 작성하다 만 글이나 주문이 있을 때
- 오랜만에 앱을 다시 열었을 때

**쓰면 안 될 때**
- 처음 온 사람(첫 화면 사용)
- 이어 할 것이 없을 때
- 닫아도 매번 다시 띄울 때

**대안 패턴**
- 환영 화면 (`welcome-screen` → onboarding.md): 처음 온 사람을 맞을 때
- 프로그레스 바 (`progress-bar` → loading.md): 진행률만 보여 줄 때

**접근성 체크**
- 진행률은 progress 요소에 제목과 퍼센트를 이름으로 붙입니다.
- 닫기 버튼은 글자 이름이 있는 버튼입니다.
- 카드 전체를 이름이 있는 section으로 둡니다.

**핵심 코드**
- 구현 키워드: progress, section
- 컴포넌트: `templates/resume-prompt/ResumePrompt.tsx`
- 사용 예: `templates/resume-prompt/ResumePromptDemo.tsx`
- 내보내는 것: ResumePrompt

```tsx
export interface ResumePromptProps {
  /** What the person was doing, e.g. the course or document name. */
  readonly title: string;
  /** Where they stopped, e.g. "3강 12:40". */
  readonly position: string;
  /** How far through it, 0 to 1. */
  readonly progress: number;
  readonly onResume: () => void;
  readonly onRestart: () => void;
  readonly onDismiss: () => void;
  readonly labels?: {
    readonly heading: string;
    readonly stopped: (position: string) => string;
    readonly resume: string;
    readonly restart: string;
    readonly dismiss: string;
  };
}
```

---

## subscription-cancellation — 구독 해지 (Subscription Cancellation)

> 끝나는 날짜를 먼저 알리고 한 화면에서 끝내는 해지

해지해도 언제까지 쓸 수 있는지, 그 뒤로 무엇이 달라지는지를 먼저 보여 주고 한 화면에서 해지를 마치는 흐름입니다. 이유는 고르지 않아도 되고, 잠시 쉬기는 해지와 나란한 선택으로만 둡니다.

- 다른 이름: 정기 결제 해지, 멤버십 해지, cancel subscription, cancellation flow
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/subscription-cancellation

**언제 쓰나**
- 정기 결제를 끝낼 때
- 남은 기간이 있을 때
- 해지 대신 쉬기를 함께 제안할 때

**쓰면 안 될 때**
- 해지를 여러 화면 뒤에 숨길 때(해지 미로 참고)
- 이유를 꼭 고르게 막을 때
- 해지 버튼을 흐리게 두고 쉬기만 강조할 때

**대안 패턴**
- 해지 미로 (`roach-motel` → dark-patterns.md): 해지를 어렵게 만드는 다크 패턴
- 몰래 자동 결제 (`forced-continuity` → dark-patterns.md): 무료 체험 뒤 몰래 결제하는 다크 패턴
- 회원 탈퇴 (`account-deletion` → auth.md): 계정까지 지울 때

**접근성 체크**
- 이유는 선택 사항이라고 legend에 적은 라디오 버튼입니다.
- 해지와 쉬기 버튼을 같은 크기로 나란히 둡니다.
- 결과는 role="status"로 읽어 줍니다.

**핵심 코드**
- 구현 키워드: radio, fieldset, role=status
- 컴포넌트: `templates/subscription-cancellation/SubscriptionCancellation.tsx`
- 사용 예: `templates/subscription-cancellation/SubscriptionCancellationDemo.tsx`
- 내보내는 것: SubscriptionCancellation

```tsx
export interface SubscriptionCancellationProps {
  readonly plan: string;
  /** The last day already paid for, already formatted. */
  readonly paidUntil: string;
  /** What stops after that day, one line each. */
  readonly endings: readonly string[];
  readonly reasons: readonly string[];
  readonly onCancel: (reason: string | null) => void;
  readonly onPause: () => void;
  readonly labels?: {
    readonly title: (plan: string) => string;
    readonly until: (date: string) => string;
    readonly reasonLegend: string;
    readonly cancel: string;
    readonly pause: string;
  };
}
```

---

## dormant-account — 휴면 계정 안내 (Dormant Account Notice)

> 어느 계정이 언제 휴면됐고 무엇이 남았는지 알리는 안내

오래 쓰지 않아 휴면으로 바뀐 계정으로 로그인했을 때 보여 주는 화면입니다. 어느 계정인지, 언제 휴면이 됐는지, 따로 보관해 둔 적립금과 주문 내역을 알려 주고 한 번에 다시 쓰게 합니다.

- 다른 이름: 휴면 해제, 장기 미사용 계정, dormant account, inactive account, reactivate account
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/dormant-account

**언제 쓰나**
- 오래 쓰지 않은 계정의 정보를 따로 보관하는 서비스
- 휴면 계정으로 로그인했을 때
- 남아 있는 적립금이나 내역을 알려야 할 때

**쓰면 안 될 때**
- 휴면 없이 계정을 그대로 두는 서비스
- 본인 확인 단계를 길게 늘어놓을 때
- 무엇이 남았는지 알리지 않을 때

**대안 패턴**
- 이어서 하기 안내 (`resume-prompt` → leave-return.md): 휴면 없이 다시 온 사람을 맞을 때
- 로그인 폼 (`login-form` → auth.md): 앞 단계의 로그인

**접근성 체크**
- 보관한 정보는 목록으로 읽힙니다.
- 체크 표시는 장식이라 aria-hidden입니다.
- 결과는 role="status"로 읽어 줍니다.

**핵심 코드**
- 구현 키워드: list, role=status
- 컴포넌트: `templates/dormant-account/DormantAccount.tsx`
- 사용 예: `templates/dormant-account/DormantAccountDemo.tsx`
- 내보내는 것: DormantAccount

```tsx
export interface DormantAccountProps {
  /** The sign-in shown so the person knows which account this is. */
  readonly account: string;
  /** When it became dormant, already formatted. */
  readonly since: string;
  /** What was kept while dormant, one line each. */
  readonly kept: readonly string[];
  readonly onReactivate: () => void;
  readonly labels?: {
    readonly title: string;
    readonly body: (since: string) => string;
    readonly keptTitle: string;
    readonly reactivate: string;
  };
}
```

---

## update-prompt — 업데이트 안내 (Update Prompt)

> 미룰 수 있는 업데이트와 꼭 해야 하는 업데이트를 나눠 알리기

새 버전에서 달라지는 점을 짧게 보여 주는 업데이트 안내입니다. 선택 업데이트는 나중에를 두고, 필수 업데이트는 닫기 대신 왜 꼭 해야 하는지를 적어 막힌 이유를 알게 합니다.

- 다른 이름: 강제 업데이트, 선택 업데이트, force update, app update prompt, new version
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/update-prompt

**언제 쓰나**
- 새 기능을 알리며 업데이트를 권할 때
- 보안 문제로 이전 버전을 막아야 할 때
- 서버가 바뀌어 이전 버전이 동작하지 않을 때

**쓰면 안 될 때**
- 사소한 수정마다 띄울 때
- 필수가 아닌데 닫기를 없앨 때
- 이유 없이 앱을 막을 때

**대안 패턴**
- 배너 알림 (`alert-banner` → feedback.md): 화면을 막지 않고 알릴 때
- 얼럿 다이얼로그 (`alert-dialog` → overlay.md): 일반적인 경고 창

**접근성 체크**
- 필수 업데이트는 role="alertdialog", 선택 업데이트는 role="dialog"입니다.
- 제목을 창의 이름으로 이어 둡니다.
- 필수일 때는 닫기 대신 이유를 글자로 적습니다.

**핵심 코드**
- 구현 키워드: dialog, alertdialog
- 컴포넌트: `templates/update-prompt/UpdatePrompt.tsx`
- 사용 예: `templates/update-prompt/UpdatePromptDemo.tsx`
- 내보내는 것: UpdatePrompt

```tsx
export interface UpdatePromptProps {
  /** Optional updates can be skipped; required ones say why they cannot. */
  readonly kind: "optional" | "required";
  readonly version: string;
  readonly notes: readonly string[];
  readonly onUpdate: () => void;
  readonly onLater: () => void;
  readonly labels?: {
    readonly optionalTitle: (version: string) => string;
    readonly requiredTitle: (version: string) => string;
    readonly requiredReason: string;
    readonly update: string;
    readonly later: string;
  };
}
```
