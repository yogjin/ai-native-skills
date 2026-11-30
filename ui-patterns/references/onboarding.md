# 첫 실행 (onboarding)

처음 온 사람이 길을 찾게 돕는 화면. 구분: 컴포넌트. 항목 14개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `onboarding-carousel` 온보딩 슬라이드: 넘기며 보는 서비스 소개
- `coach-mark` 코치마크: 버튼을 가리키는 한 번짜리 안내
- `product-tour` 프로덕트 투어: 여러 단계로 화면을 짚어 주기
- `setup-checklist` 설정 체크리스트: 처음 할 일 목록과 진행률
- `permission-priming` 권한 요청 안내: 시스템 요청 전에 권한이 필요한 이유 알리기
- `welcome-screen` 환영 화면: 첫 방문 인사와 시작 버튼
- `whats-new` 새 기능 소개: 업데이트 후 바뀐 점 안내
- `splash-screen` 스플래시 화면: 앱 시작 직후 준비하는 동안 보이는 화면
- `social-sign-in` 간편 로그인: 외부 계정으로 바로 가입하고 로그인
- `terms-agreement` 약관 동의: 필수와 선택 약관을 구분하는 동의 화면
- `profile-setup` 프로필 설정: 닉네임과 사진을 처음 정하기
- `system-permission-dialog` 시스템 권한 요청: 기기에서 권한 결정을 받는 단계
- `permission-recovery` 권한 거절 후 복구: 거절 뒤 다시 켜는 길과 대체 행동
- `limited-access` 일부만 허용: 허용받은 범위만 쓰고 필요할 때 범위 바꾸기

---
## onboarding-carousel — 온보딩 슬라이드 (Onboarding Carousel)

> 넘기며 보는 서비스 소개

앱을 처음 연 사람에게 서비스의 핵심을 서너 장의 화면으로 하나씩 소개하는 패턴입니다. 건너뛰기를 늘 보여 주고, 저절로 넘어가지 않으며, 마지막 화면의 버튼이 시작하기로 바뀝니다.

- 다른 이름: 온보딩, 튜토리얼 슬라이드, intro slides, walkthrough
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/onboarding-carousel

**언제 쓰나**
- 처음 보는 개념을 미리 알려야 하는 서비스
- 소개할 핵심이 세 가지 안팎일 때
- 가입 전에 무엇을 얻는지 보여 줄 때

**쓰면 안 될 때**
- 화면만 봐도 쓸 수 있는 단순한 앱(바로 시작하기)
- 기능 설명서처럼 긴 내용
- 건너뛸 수 없게 막을 때

**대안 패턴**
- 코치마크 (`coach-mark` → onboarding.md): 실제 화면에서 버튼 하나를 짚어 줄 때
- 환영 화면 (`welcome-screen` → onboarding.md): 한 화면으로 인사만 할 때

**접근성 체크**
- 건너뛰기, 점, 다음 버튼 모두 실제 button이라 키보드로 쓸 수 있습니다.
- 방향키로도 앞뒤 화면을 오갑니다.
- 제목은 aria-live로 바뀔 때 읽힙니다.
- 점 버튼에는 몇 번째 소개인지 이름이 있고 현재 점은 aria-current로 표시합니다.

**핵심 코드**
- 구현 키워드: aria-roledescription, Keyboard, aria-current
- 컴포넌트: `templates/onboarding-carousel/OnboardingCarousel.tsx`
- 사용 예: `templates/onboarding-carousel/OnboardingCarouselDemo.tsx`
- 내보내는 것: OnboardingCarousel

```tsx
export interface OnboardingCarouselProps {
  readonly slides: readonly OnboardingSlide[];
  readonly onFinish: () => void;
  readonly skipLabel?: string;
  readonly nextLabel?: string;
  readonly finishLabel?: string;
}
```

---

## coach-mark — 코치마크 (Coach Mark)

> 버튼을 가리키는 한 번짜리 안내

화면의 나머지를 어둡게 하고 버튼 하나만 밝혀 짧은 말풍선으로 쓰임을 알려 주는 패턴입니다. 처음 한 번만 보여 주고, 확인을 누르면 사라집니다.

- 다른 이름: 스포트라이트, 기능 안내 말풍선, spotlight, feature tip
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/coach-mark

**언제 쓰나**
- 새 메모, 공유처럼 처음엔 눈에 잘 띄지 않는 핵심 버튼
- 업데이트로 위치가 바뀐 버튼
- 한 화면에 한 번, 한 가지만

**쓰면 안 될 때**
- 여러 버튼을 차례로 설명할 때(프로덕트 투어 사용)
- 버튼 이름만으로 충분히 알 수 있을 때
- 들어올 때마다 다시 보여 줄 때

**대안 패턴**
- 프로덕트 투어 (`product-tour` → onboarding.md): 여러 곳을 순서대로 짚을 때
- 툴팁 (`tooltip` → overlay.md): 마우스를 올렸을 때만 짧게 설명할 때

**접근성 체크**
- 말풍선은 role=dialog이고 문구로 이름을 붙입니다.
- 열리면 확인 버튼으로 포커스가 가고 Esc로 닫힙니다.
- 어둡게 덮은 영역은 장식이라 aria-hidden이며, 가리킨 버튼은 그대로 누를 수 있습니다.
- 말풍선 문구는 한 문장으로 짧게 씁니다.

**핵심 코드**
- 구현 키워드: role=dialog, Focus management, box-shadow
- 컴포넌트: `templates/coach-mark/CoachMark.tsx`
- 사용 예: `templates/coach-mark/CoachMarkDemo.tsx`
- 내보내는 것: CoachMark

```tsx
export interface CoachMarkProps {
  readonly open: boolean;
  readonly message: string;
  readonly onClose: () => void;
  /** The control the tip points at. */
  readonly children: ReactNode;
  readonly closeLabel?: string;
  readonly align?: "start" | "end";
}
```

---

## product-tour — 프로덕트 투어 (Product Tour)

> 여러 단계로 화면을 짚어 주기

검색, 필터, 내보내기처럼 화면의 주요 기능을 순서대로 하나씩 밝히며 설명하는 패턴입니다. 몇 번째 단계인지 보여 주고, 이전, 다음, 건너뛰기로 언제든 그만둘 수 있습니다.

- 다른 이름: 가이드 투어, 기능 둘러보기, guided tour, walkthrough
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/product-tour

**언제 쓰나**
- 처음 쓰는 업무 도구의 핵심 흐름
- 기능 서너 개가 함께 쓰일 때
- 사용자가 직접 시작하는 둘러보기

**쓰면 안 될 때**
- 버튼 하나만 알리면 될 때(코치마크 사용)
- 다섯 단계가 넘는 긴 설명
- 처음 들어오자마자 강제로 시작할 때

**대안 패턴**
- 코치마크 (`coach-mark` → onboarding.md): 버튼 하나만 짚을 때
- 설정 체크리스트 (`setup-checklist` → onboarding.md): 직접 해 보며 익히게 할 때

**접근성 체크**
- 각 단계는 role=dialog이고 제목으로 이름을 붙입니다.
- 단계가 바뀌면 다음 버튼으로 포커스가 옮겨 갑니다.
- Esc나 건너뛰기로 바로 끝낼 수 있습니다.
- 1 / 3처럼 진행 단계를 글자로 보여 줍니다.

**핵심 코드**
- 구현 키워드: role=dialog, Focus management, Stepper
- 컴포넌트: `templates/product-tour/ProductTour.tsx`
- 사용 예: `templates/product-tour/ProductTourDemo.tsx`
- 내보내는 것: TourStop

```tsx
export interface TourStopProps {
  /** True for the stop currently shown. */
  readonly active: boolean;
  readonly step: number;
  readonly total: number;
  readonly title: string;
  readonly body: string;
  readonly onNext: () => void;
  readonly onPrev: () => void;
  readonly onSkip: () => void;
  readonly children: ReactNode;
  readonly align?: "start" | "end";
  readonly labels?: {
    readonly prev: string;
    readonly next: string;
    readonly done: string;
    readonly skip: string;
  };
}
```

---

## setup-checklist — 설정 체크리스트 (Setup Checklist)

> 처음 할 일 목록과 진행률

처음 해야 할 일을 네 개 안팎의 목록과 진행 막대로 보여 주는 패턴입니다. 할 일마다 바로 시작하는 버튼이 있고, 끝낸 일은 그 자리에서 체크되어 목록이 흔들리지 않습니다.

- 다른 이름: 시작 체크리스트, 할 일 목록, onboarding checklist, getting started
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/setup-checklist

**언제 쓰나**
- 프로필, 팀 초대처럼 처음 한 번 해 두면 좋은 설정
- 직접 해 보며 익히는 것이 빠른 도구
- 홈 화면 한쪽에 둘 수 있을 때

**쓰면 안 될 때**
- 꼭 순서대로 해야 하는 가입 절차(단계 표시 사용)
- 할 일이 열 개를 넘을 때
- 모두 마친 뒤에도 계속 남겨 둘 때

**대안 패턴**
- 스테퍼 (`stepper` → navigation.md): 순서가 정해진 절차
- 프로그레스 바 (`progress-bar` → loading.md): 진행률만 보여 줄 때

**접근성 체크**
- 진행률은 progress 요소와 숫자(2 / 4) 둘 다로 보여 줍니다.
- 끝낸 항목은 취소선과 함께 화면 읽기에 완료라고 알립니다.
- 체크 원은 장식이라 aria-hidden입니다.
- 모두 마치면 role=status로 알립니다.

**핵심 코드**
- 구현 키워드: progress, role=status, Checklist
- 컴포넌트: `templates/setup-checklist/SetupChecklist.tsx`
- 사용 예: `templates/setup-checklist/SetupChecklistDemo.tsx`
- 내보내는 것: SetupChecklist

```tsx
export interface SetupChecklistProps {
  readonly title: string;
  readonly tasks: readonly SetupTask[];
  readonly onAction: (id: string) => void;
  readonly doneLabel?: string;
}
```

---

## permission-priming — 권한 요청 안내 (Permission Priming)

> 시스템 요청 전에 권한이 필요한 이유 알리기

알림, 위치, 카메라 같은 권한을 기기가 묻기 전에 앱이 먼저 왜 필요한지 알려 주는 화면입니다. 주문을 마친 직후처럼 필요한 순간에 보여 주고, 나중에를 고르면 시스템 요청을 띄우지 않아 기회를 아껴 둡니다.

- 다른 이름: 권한 사전 안내, 프리퍼미션, pre-permission, soft ask
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/permission-priming

**언제 쓰나**
- 배송 알림처럼 이유가 분명한 권한을 요청하기 직전
- 한 번 거절하면 다시 묻기 어려운 권한
- 권한이 없어도 쓸 수 있는 기능

**쓰면 안 될 때**
- 앱을 열자마자 여러 권한을 한꺼번에 물을 때
- 이유를 설명할 수 없는 권한
- 나중에를 고를 수 없게 만들 때

**대안 패턴**
- 시스템 권한 요청 (`system-permission-dialog` → onboarding.md): 안내 다음에 기기가 묻는 단계
- 권한 거절 후 복구 (`permission-recovery` → onboarding.md): 이미 거절한 뒤의 안내

**접근성 체크**
- 화면 전체에 제목으로 이름을 붙입니다.
- 이유는 목록으로 나눠 한 줄씩 읽힙니다.
- 허용과 나중에 두 버튼의 무게를 구분하되 둘 다 쉽게 누를 수 있습니다.
- 아이콘은 장식이라 aria-hidden입니다.

**핵심 코드**
- 구현 키워드: Permissions, Notifications, Timing
- 컴포넌트: `templates/permission-priming/PermissionPriming.tsx`
- 사용 예: `templates/permission-priming/PermissionPrimingDemo.tsx`
- 내보내는 것: PermissionPriming

```tsx
export interface PermissionPrimingProps {
  readonly icon: ReactNode;
  readonly title: string;
  /** Concrete reasons: what people get, and what you will not do. */
  readonly reasons: readonly string[];
  readonly allowLabel: string;
  readonly laterLabel?: string;
  readonly onAllow: () => void;
  readonly onLater: () => void;
}
```

---

## welcome-screen — 환영 화면 (Welcome Screen / Modal)

> 첫 방문 인사와 시작 버튼

처음 들어온 사람에게 서비스가 무엇을 하는지 한 문장으로 인사하고 시작 버튼을 주는 모달입니다. 먼저 둘러보기를 고를 수 있고, Esc로 닫아도 둘러보기로 처리합니다.

- 다른 이름: 웰컴 모달, 첫 방문 인사, welcome modal, first-run
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/welcome-screen

**언제 쓰나**
- 가입 직후나 첫 방문의 첫 화면
- 시작 버튼 하나로 다음 행동을 정할 수 있을 때
- 한 번만 보여 줄 수 있을 때

**쓰면 안 될 때**
- 들어올 때마다 다시 띄울 때
- 소개할 내용이 여러 장일 때(온보딩 슬라이드 사용)
- 광고나 이벤트를 끼워 넣을 때

**대안 패턴**
- 온보딩 슬라이드 (`onboarding-carousel` → onboarding.md): 여러 장으로 소개할 때
- 모달 다이얼로그 (`modal-dialog` → overlay.md): 일반적인 확인 창

**접근성 체크**
- 기본 dialog 요소의 showModal로 열어 포커스가 안에 머뭅니다.
- 열리면 시작하기 버튼에 포커스가 갑니다.
- Esc로 닫으면 먼저 둘러보기와 같게 처리합니다.
- 제목을 aria-labelledby로 연결합니다.

**핵심 코드**
- 구현 키워드: dialog, showModal, Focus management
- 컴포넌트: `templates/welcome-screen/WelcomeScreen.tsx`
- 사용 예: `templates/welcome-screen/WelcomeScreenDemo.tsx`
- 내보내는 것: WelcomeScreen

```tsx
export interface WelcomeScreenProps {
  readonly open: boolean;
  readonly title: string;
  readonly body: string;
  readonly art?: ReactNode;
  readonly startLabel: string;
  readonly exploreLabel?: string;
  readonly onStart: () => void;
  readonly onExplore: () => void;
}
```

---

## whats-new — 새 기능 소개 (What's New)

> 업데이트 후 바뀐 점 안내

업데이트 직후 한 번, 바뀐 점을 세 개 이내로 쉬운 말로 보여 주는 패턴입니다. 닫은 뒤에도 새 소식 버튼으로 다시 볼 수 있습니다.

- 다른 이름: 업데이트 안내, 새로워진 점, release notes, changelog modal
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/whats-new

**언제 쓰나**
- 사용 방법이 달라지는 기능 추가
- 사용자가 반길 만한 개선
- 버전마다 한 번만

**쓰면 안 될 때**
- 버그 수정 목록처럼 사용자에게 의미 없는 변경
- 기능 하나만 알리면 될 때(코치마크 사용)
- 앱을 열 때마다

**대안 패턴**
- 코치마크 (`coach-mark` → onboarding.md): 바뀐 버튼 하나를 짚을 때
- 배너 알림 (`alert-banner` → feedback.md): 화면 위에 짧게 알릴 때

**접근성 체크**
- role=dialog와 제목으로 이름을 붙입니다.
- 열리면 확인 버튼에 포커스가 갑니다.
- 항목은 목록으로 묶어 몇 개인지 함께 전달합니다.
- 버전은 글자로 함께 보여 줍니다.

**핵심 코드**
- 구현 키워드: role=dialog, Release notes, ul
- 컴포넌트: `templates/whats-new/WhatsNew.tsx`
- 사용 예: `templates/whats-new/WhatsNewDemo.tsx`
- 내보내는 것: WhatsNew

```tsx
export interface WhatsNewProps {
  readonly version: string;
  readonly items: readonly WhatsNewItem[];
  readonly onClose: () => void;
  readonly title?: string;
  readonly closeLabel?: string;
}
```

---

## splash-screen — 스플래시 화면 (Splash Screen)

> 앱 시작 직후 준비하는 동안 보이는 화면

앱을 여는 동안 로고를 보여 주다가 준비가 끝나면 바로 홈으로 넘어가는 화면입니다. 너무 빨리 깜빡이지 않도록 최소 시간만 두고, 준비가 끝났는데 일부러 붙잡아 두지 않습니다.

- 다른 이름: 시작 화면, 로딩 화면, launch screen, splash
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/splash-screen

**언제 쓰나**
- 앱을 처음 열 때 데이터를 준비해야 할 때
- 브랜드를 짧게 보여 줄 수 있을 때
- 준비 시간이 1초 안팎일 때

**쓰면 안 될 때**
- 준비가 끝났는데도 광고처럼 오래 보여 줄 때
- 웹 페이지 이동마다(스켈레톤 사용)
- 오래 걸리는 작업(진행률 표시 사용)

**대안 패턴**
- 스켈레톤 (`skeleton` → loading.md): 화면 모양을 먼저 보여 줄 때
- 스피너 (`spinner` → loading.md): 화면 일부만 기다릴 때

**접근성 체크**
- 준비 중에는 aria-busy와 role=status로 화면 읽기에 알립니다.
- 로고와 회전 표시는 장식이라 aria-hidden입니다.
- 동작 줄이기에서는 회전과 페이드를 멈춥니다.
- 최소 표시 시간은 600ms로 깜빡임을 막습니다.

**핵심 코드**
- 구현 키워드: aria-busy, @starting-style, Reduced motion
- 컴포넌트: `templates/splash-screen/SplashScreen.tsx`
- 사용 예: `templates/splash-screen/SplashScreenDemo.tsx`
- 내보내는 것: SplashScreen

```tsx
export interface SplashScreenProps {
  /** True once the app finished loading. */
  readonly ready: boolean;
  readonly logo: ReactNode;
  readonly label: string;
  readonly children: ReactNode;
  /** Shortest time on screen, so it does not flash by. */
  readonly minMs?: number;
}
```

---

## social-sign-in — 간편 로그인 (Social Sign-in)

> 외부 계정으로 바로 가입하고 로그인

이미 쓰는 외부 계정으로 가입과 로그인을 한 번에 하는 버튼 묶음입니다. 버튼마다 어느 계정인지 글자로 쓰고, 누른 버튼만 연결 중으로 바뀌며 나머지는 기다리게 해 두 번 시작되지 않게 합니다.

- 다른 이름: 소셜 로그인, 외부 계정 로그인, SSO, continue with
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/social-sign-in

**언제 쓰나**
- 가입 단계를 줄이고 싶은 서비스의 시작 화면
- 사용자층이 많이 쓰는 계정이 정해져 있을 때
- 이메일 가입도 함께 둘 수 있을 때

**쓰면 안 될 때**
- 외부 계정 정보가 필요 없는데 많은 권한을 요청할 때
- 버튼이 다섯 개를 넘을 때
- 회사 계정만 쓰는 업무 도구(단일 SSO 버튼 사용)

**대안 패턴**
- 약관 동의 (`terms-agreement` → onboarding.md): 가입 다음 단계
- 로딩 버튼 (`loading-button` → button.md): 버튼 하나의 처리 중 상태

**접근성 체크**
- 버튼 이름에 계정 이름을 글자로 넣어 로고만으로 구분하지 않게 합니다.
- 연결 중인 버튼은 aria-busy로, 나머지는 disabled로 표시합니다.
- 로고 자리 표시는 장식이라 aria-hidden입니다.
- 버튼 높이 44px로 누르기 쉽게 합니다.

**핵심 코드**
- 구현 키워드: OAuth, aria-busy, disabled
- 컴포넌트: `templates/social-sign-in/SocialSignIn.tsx`
- 사용 예: `templates/social-sign-in/SocialSignInDemo.tsx`
- 내보내는 것: SocialSignIn

```tsx
export interface SocialSignInProps {
  readonly providers: readonly SignInProvider[];
  /** Provider whose sign-in is in progress. */
  readonly pending?: string | null;
  readonly onSelect: (id: string) => void;
  readonly pendingLabel?: string;
  readonly notice?: ReactNode;
}
```

---

## terms-agreement — 약관 동의 (Terms Agreement)

> 필수와 선택 약관을 구분하는 동의 화면

전체 동의 아래에 필수와 선택 약관을 나눠 보여 주고, 필수를 모두 체크해야 다음으로 넘어가는 가입 화면입니다. 일부만 체크하면 전체 동의가 중간 상태로 보이고, 약관마다 내용을 열어 볼 수 있습니다.

- 다른 이름: 전체 동의, 약관 체크, consent checkboxes, terms of service
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/terms-agreement

**언제 쓰나**
- 가입할 때 법적으로 동의를 받아야 할 때
- 필수와 선택 약관이 섞여 있을 때
- 약관 전문을 바로 열어 볼 수 있을 때

**쓰면 안 될 때**
- 선택 약관을 미리 체크해 둘 때
- 약관이 하나뿐일 때(한 줄 동의 문구)
- 필수와 선택을 같은 모양으로 섞을 때

**대안 패턴**
- 체크박스 (`checkbox` → selection.md): 동의 항목 하나
- 간편 로그인 (`social-sign-in` → onboarding.md): 동의 전 가입 방법 선택

**접근성 체크**
- 전체 동의는 일부만 체크하면 indeterminate로 혼합 상태를 알립니다.
- 필수와 선택을 글자로 표시해 색에만 기대지 않습니다.
- 보기 버튼 이름에 약관 이름을 넣습니다.
- 필수를 다 고르기 전에는 다음 버튼이 비활성입니다.

**핵심 코드**
- 구현 키워드: indeterminate, fieldset, Consent
- 컴포넌트: `templates/terms-agreement/TermsAgreement.tsx`
- 사용 예: `templates/terms-agreement/TermsAgreementDemo.tsx`
- 내보내는 것: TermsAgreement

```tsx
export interface TermsAgreementProps {
  readonly items: readonly TermsItem[];
  readonly checked: ReadonlySet<string>;
  readonly onChange: (checked: ReadonlySet<string>) => void;
  readonly onView: (id: string) => void;
  readonly allLabel?: string;
  readonly requiredLabel?: string;
  readonly optionalLabel?: string;
  readonly viewLabel?: string;
}
```

---

## profile-setup — 프로필 설정 (Profile Setup)

> 닉네임과 사진을 처음 정하기

가입 직후 닉네임과 사진을 정하는 단계입니다. 사진을 고르기 전에는 닉네임 첫 글자를 보여 주고, 글자 수 규칙을 입력 전부터 알려 주며, 나중에 하기로 건너뛸 수 있습니다.

- 다른 이름: 프로필 만들기, 닉네임 설정, onboarding profile, avatar setup
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/profile-setup

**언제 쓰나**
- 다른 사람에게 이름이 보이는 서비스
- 필요한 정보가 닉네임과 사진 정도일 때
- 건너뛰어도 쓸 수 있을 때

**쓰면 안 될 때**
- 이름이 필요 없는 서비스
- 생일, 주소처럼 지금 필요 없는 정보를 함께 받을 때
- 건너뛸 수 없게 막을 때

**대안 패턴**
- 아바타 (`avatar` → indicator.md): 프로필 사진 표시
- 인라인 오류 (`inline-validation` → feedback.md): 입력 규칙을 바로 알릴 때

**접근성 체크**
- 닉네임 칸은 label과 연결하고 규칙과 글자 수를 aria-describedby로 묶습니다.
- 규칙에 맞지 않으면 aria-invalid로 알립니다.
- 사진 선택은 label로 감싼 파일 입력이라 키보드로 열 수 있습니다.
- 아바타 미리 보기는 장식이라 aria-hidden입니다.

**핵심 코드**
- 구현 키워드: aria-describedby, File input, aria-invalid
- 컴포넌트: `templates/profile-setup/ProfileSetup.tsx`
- 사용 예: `templates/profile-setup/ProfileSetupDemo.tsx`
- 내보내는 것: ProfileSetup

```tsx
export interface ProfileSetupProps {
  readonly onDone: (profile: { name: string; photo: string | null }) => void;
  readonly onSkip: () => void;
  readonly minLength?: number;
  readonly maxLength?: number;
  readonly placeholder?: string;
  readonly labels?: {
    readonly name: string;
    readonly photo: string;
    readonly done: string;
    readonly skip: string;
    readonly hint: (min: number, max: number) => string;
  };
}
```

---

## system-permission-dialog — 시스템 권한 요청 (System Permission Dialog)

> 기기에서 권한 결정을 받는 단계

앱이 이유를 설명한 다음 기기가 직접 띄우는 권한 창입니다. 앱은 창의 모양을 바꿀 수 없고 설명 문구만 넣을 수 있으므로, 무엇에 쓰는지 한 문장으로 정확히 씁니다. 결과마다 다음 화면을 준비해 둡니다.

- 다른 이름: 권한 팝업, OS 권한 창, permission prompt, runtime permission
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/system-permission-dialog

**언제 쓰나**
- 권한이 필요한 기능을 사용자가 직접 눌렀을 때
- 앱의 권한 안내를 본 다음
- 허용, 일부 허용, 거절의 결과를 모두 처리할 수 있을 때

**쓰면 안 될 때**
- 앱을 열자마자 이유 없이
- 권한 없이도 되는 기능에서
- 거절하면 앱을 못 쓰게 막을 때

**대안 패턴**
- 권한 요청 안내 (`permission-priming` → onboarding.md): 기기가 묻기 전에 이유를 알릴 때
- 일부만 허용 (`limited-access` → onboarding.md): 고른 사진만 허용했을 때

**접근성 체크**
- 예시는 role=alertdialog와 제목, 설명을 연결합니다.
- 실제 기기 창은 운영체제가 접근성을 처리합니다.
- 결과는 role=status로 화면에 알립니다.
- 설명 문구는 무엇에 쓰는지 구체적으로 적습니다.

**핵심 코드**
- 구현 키워드: Permissions, role=alertdialog, Purpose string
- 컴포넌트: `templates/system-permission-dialog/SystemPermissionDialog.tsx`
- 사용 예: `templates/system-permission-dialog/SystemPermissionDialogDemo.tsx`
- 내보내는 것: SystemPermissionDialog

```tsx
export interface SystemPermissionDialogProps {
  /** What the device asks, e.g. "‘동네가게’에서 사진에 접근하려고 합니다". */
  readonly title: string;
  /** The app's purpose string, shown under the title by the system. */
  readonly message: string;
  readonly allowLabel: string;
  readonly denyLabel: string;
  readonly limitedLabel?: string;
  readonly onDecide: (decision: "allow" | "limited" | "deny") => void;
}
```

---

## permission-recovery — 권한 거절 후 복구 (Permission Recovery)

> 거절 뒤 다시 켜는 길과 대체 행동

권한을 거절한 뒤 무엇이 안 되는지 알리고, 기기가 아직 다시 물을 수 있으면 다시 허용하기를, 더는 묻지 않으면 설정 열기를 보여 주는 패턴입니다. 주소 직접 입력처럼 권한 없이 계속하는 길도 함께 둡니다.

- 다른 이름: 권한 다시 요청, 설정으로 안내, permission denied recovery, open settings
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/permission-recovery

**언제 쓰나**
- 위치, 카메라처럼 거절해도 다른 방법이 있는 기능
- 사용자가 다시 그 기능을 누른 순간
- 기기 설정으로 보내야 할 때

**쓰면 안 될 때**
- 거절했는데 계속 다시 물을 때
- 대체 방법 없이 막기만 할 때
- 앱 전체를 막는 전면 화면

**대안 패턴**
- 권한 없음 (`permission-denied` → empty-error.md): 화면 전체가 권한에 묶여 있을 때
- 권한 요청 안내 (`permission-priming` → onboarding.md): 처음 요청하기 전

**접근성 체크**
- 안내 영역은 role=status로 나타날 때 읽힙니다.
- 버튼 이름이 다시 허용하기와 설정 열기로 실제 동작을 말합니다.
- 대체 행동 버튼은 aria-expanded로 입력칸이 열렸는지 알립니다.
- 주소 입력칸에는 aria-label로 이름을 붙입니다.

**핵심 코드**
- 구현 키워드: Permissions, role=status, Fallback
- 컴포넌트: `templates/permission-recovery/PermissionRecovery.tsx`
- 사용 예: `templates/permission-recovery/PermissionRecoveryDemo.tsx`
- 내보내는 것: PermissionRecovery

```tsx
export interface PermissionRecoveryProps {
  readonly title: string;
  readonly body: string;
  /** "retry" when the app may ask again; "settings" once the system will not ask. */
  readonly mode: "retry" | "settings";
  readonly retryLabel?: string;
  readonly settingsLabel?: string;
  readonly onRetry: () => void;
  readonly onOpenSettings: () => void;
  /** The way to go on without the permission. */
  readonly fallback: ReactNode;
}
```

---

## limited-access — 일부만 허용 (Limited Access)

> 허용받은 범위만 쓰고 필요할 때 범위 바꾸기

사용자가 사진 몇 장처럼 일부만 허용했을 때, 받은 범위만으로 화면을 그리고 그 사실을 한 줄로 알려 주는 패턴입니다. 더 필요하면 그 자리에서 선택 변경으로 범위를 다시 고르게 합니다.

- 다른 이름: 선택한 사진만, 제한된 접근, limited photo access, partial permission
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/limited-access

**언제 쓰나**
- 사진, 연락처처럼 일부만 허용할 수 있는 권한
- 일부만으로도 기능이 동작할 때
- 범위를 바꾸는 시스템 화면을 열 수 있을 때

**쓰면 안 될 때**
- 전체 허용을 거듭 조를 때
- 일부만 허용했다고 기능을 막을 때
- 범위를 바꿀 방법을 숨길 때

**대안 패턴**
- 시스템 권한 요청 (`system-permission-dialog` → onboarding.md): 처음 권한을 받을 때
- 파일 업로드 (`file-upload` → special-input.md): 권한 없이 파일을 고르게 할 때

**접근성 체크**
- 몇 장을 볼 수 있는지는 role=status 한 줄로 알립니다.
- 사진 버튼마다 몇 번째 사진인지 이름을 붙입니다.
- 선택 화면의 체크박스는 fieldset과 legend로 묶습니다.
- 선택한 사진은 테두리와 체크 표시 두 가지로 보여 줍니다.

**핵심 코드**
- 구현 키워드: Permissions, fieldset, role=status
- 컴포넌트: `templates/limited-access/LimitedAccess.tsx`
- 사용 예: `templates/limited-access/LimitedAccessDemo.tsx`
- 내보내는 것: LimitedAccess

```tsx
export interface LimitedAccessProps {
  /** e.g. "사진 3장만 볼 수 있어요". */
  readonly summary: string;
  readonly manageLabel?: string;
  readonly onManage: () => void;
  readonly children: ReactNode;
}
```
