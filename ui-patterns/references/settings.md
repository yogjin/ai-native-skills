# 설정과 권한 (settings)

알림, 화면, 공개 범위처럼 내 계정을 내 뜻대로 바꾸는 화면. 구분: 컴포넌트. 항목 7개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `settings-list` 설정 목록: 바로 바뀌는 스위치와 다음 화면으로 가는 줄을 묶은 설정
- `notification-settings` 알림 설정: 받을 알림을 주제와 채널별로 고르는 표
- `theme-switcher` 화면 모드 선택: 시스템 설정이 지금 무엇인지 알려 주는 세 가지 선택
- `language-picker` 언어 선택: 각 언어를 그 언어로 적고 어느 말로도 찾게 하는 목록
- `privacy-settings` 공개 범위 설정: 공개 범위마다 누가 보는지 적고 내 데이터를 받게 하는 설정
- `connected-accounts` 연결된 계정: 마지막 로그인 수단은 해제하지 못하게 막는 계정 연결
- `cookie-consent-banner` 쿠키 동의 배너: 필수만 허용·모두 허용·항목별 설정을 공정하게 제공하는 쿠키 동의 배너

---
## settings-list — 설정 목록 (Settings List)

> 바로 바뀌는 스위치와 다음 화면으로 가는 줄을 묶은 설정

알림, 화면, 계정처럼 주제별로 묶은 설정 목록입니다. 스위치는 누르는 즉시 적용되고, 값이 있는 줄은 지금 값을 보여 준 채 고르는 화면으로 이어지며, 회원 탈퇴 같은 위험한 줄은 맨 아래에 다른 색으로 둡니다.

- 다른 이름: 설정 화면, 환경설정, preferences, settings page, grouped list
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/settings-list

**언제 쓰나**
- 설정 항목이 여러 주제에 걸쳐 있을 때
- 켜고 끄는 설정과 고르는 설정이 섞여 있을 때
- 모바일 앱의 설정 탭

**쓰면 안 될 때**
- 저장 버튼을 눌러야 반영되는 긴 입력 폼
- 항목이 두세 개뿐일 때
- 자주 바꾸는 설정을 깊숙이 숨길 때

**대안 패턴**
- 스위치 (`switch` → selection.md): 켜고 끄는 한 줄만 둘 때
- 리스트 (`list` → list-table.md): 설정이 아닌 일반 목록
- 알림 설정 (`notification-settings` → settings.md): 알림만 채널별로 자세히 고를 때

**접근성 체크**
- 스위치는 role="switch"인 체크박스라 켜짐 상태를 읽어 줍니다.
- 값이 있는 줄은 버튼이고 지금 값을 이름에 포함합니다.
- 주제마다 제목으로 묶어 제목 단위로 이동할 수 있습니다.

**핵심 코드**
- 구현 키워드: role=switch, section, grouped list
- 컴포넌트: `templates/settings-list/SettingsList.tsx`
- 사용 예: `templates/settings-list/SettingsListDemo.tsx`
- 내보내는 것: SettingsList

```tsx
export interface SettingsListProps {
  readonly sections: readonly SettingsSection[];
  readonly onToggle: (id: string, checked: boolean) => void;
  readonly onOpen: (id: string) => void;
}
```

---

## notification-settings — 알림 설정 (Notification Settings)

> 받을 알림을 주제와 채널별로 고르는 표

주문, 이벤트, 댓글 같은 주제를 줄로, 앱 푸시, 이메일, 문자를 칸으로 두고 받을 조합만 고르는 표입니다. 끌 수 없는 필수 알림은 체크된 채 잠가 이유를 적고, 방해 금지 시간을 함께 둡니다.

- 다른 이름: 알림 채널 설정, 알림 수신 설정, notification preferences, channel matrix
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/notification-settings

**언제 쓰나**
- 알림 주제와 채널이 여러 개일 때
- 광고성 알림 동의를 채널별로 받을 때
- 꼭 보내야 하는 알림이 섞여 있을 때

**쓰면 안 될 때**
- 알림이 하나뿐일 때(스위치 사용)
- 모든 알림을 한 번에 끄는 것만 필요할 때
- 필수가 아닌 알림을 끌 수 없게 막을 때

**대안 패턴**
- 설정 목록 (`settings-list` → settings.md): 주제별 스위치 몇 개로 충분할 때
- 체크박스 (`checkbox` → selection.md): 체크박스 하나의 기본 형태

**접근성 체크**
- table과 caption으로 주제와 채널 제목을 칸마다 읽어 줍니다.
- 체크박스마다 주제와 채널을 합친 이름을 붙입니다.
- 필수 알림은 disabled이고 이유를 aria-describedby로 이어 둡니다.

**핵심 코드**
- 구현 키워드: table, checkbox, disabled
- 컴포넌트: `templates/notification-settings/NotificationSettings.tsx`
- 사용 예: `templates/notification-settings/NotificationSettingsDemo.tsx`
- 내보내는 것: NotificationSettings

```tsx
export interface NotificationSettingsProps {
  readonly topics: readonly NotificationTopic[];
  readonly channels: readonly NotificationChannel[];
  /** Enabled pairs as "topic:channel". */
  readonly enabled: ReadonlySet<string>;
  readonly onChange: (enabled: ReadonlySet<string>) => void;
  readonly caption: string;
  readonly requiredNote?: string;
  readonly checkboxLabel?: (topic: string, channel: string) => string;
}
```

---

## theme-switcher — 화면 모드 선택 (Theme Switcher)

> 시스템 설정이 지금 무엇인지 알려 주는 세 가지 선택

시스템 설정, 라이트, 다크 가운데 하나를 미리 보기 카드로 고르는 영역입니다. 시스템 설정을 골랐을 때 지금 어느 쪽으로 보이는지 함께 적어, 고른 결과를 바로 알 수 있게 합니다.

- 다른 이름: 다크 모드 설정, 테마 선택, dark mode toggle, appearance, color scheme
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/theme-switcher

**언제 쓰나**
- 다크 모드를 지원하는 서비스
- 기기 설정을 따르는 기본값을 둘 때
- 고르기 전에 모습을 보여 주고 싶을 때

**쓰면 안 될 때**
- 라이트와 다크만 오가는 아이콘 버튼 하나로 충분할 때
- 테마가 하나뿐일 때
- 색 말고 글자 크기 같은 다른 설정

**대안 패턴**
- 세그먼트 컨트롤 (`segmented-control` → selection.md): 짧은 선택지를 한 줄로 고를 때
- 라디오 그룹 (`radio-group` → selection.md): 선택지 하나를 고르는 기본 형태

**접근성 체크**
- fieldset과 legend로 묶은 라디오 버튼이라 방향키로 옮겨 다닙니다.
- 미리 보기는 장식이라 aria-hidden입니다.
- 시스템 설정의 지금 상태를 글자로 함께 읽어 줍니다.

**핵심 코드**
- 구현 키워드: radio, prefers-color-scheme, fieldset
- 컴포넌트: `templates/theme-switcher/ThemeSwitcher.tsx`
- 사용 예: `templates/theme-switcher/ThemeSwitcherDemo.tsx`
- 내보내는 것: ThemeSwitcher

```tsx
export interface ThemeSwitcherProps {
  readonly value: ThemeChoice;
  readonly onChange: (value: ThemeChoice) => void;
  /** What the system setting resolves to right now, shown next to the system option. */
  readonly systemTheme: "light" | "dark";
  readonly labels?: {
    readonly legend: string;
    readonly system: string;
    readonly light: string;
    readonly dark: string;
    readonly now: (theme: string) => string;
  };
}
```

---

## language-picker — 언어 선택 (Language Picker)

> 각 언어를 그 언어로 적고 어느 말로도 찾게 하는 목록

언어 이름을 그 언어로 적고 지금 언어로 된 이름을 함께 두는 선택 목록입니다. 어느 쪽 이름으로 검색해도 찾을 수 있어, 읽지 못하는 언어로 바뀌었을 때도 돌아올 수 있습니다.

- 다른 이름: 언어 설정, 언어 변경, language switcher, locale picker
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/language-picker

**언제 쓰나**
- 지원하는 언어가 여러 개일 때
- 잘못 바뀐 언어에서 되돌아와야 할 때
- 언어 수가 많아 검색이 필요할 때

**쓰면 안 될 때**
- 언어가 두 개뿐일 때(토글 링크 사용)
- 국기로 언어를 표시할 때
- 위치만 보고 언어를 강제로 정할 때

**대안 패턴**
- 콤보박스 (`combobox` → selection.md): 입력하며 목록에서 고를 때
- 라디오 그룹 (`radio-group` → selection.md): 선택지가 적을 때

**접근성 체크**
- 언어 이름마다 lang 속성을 붙여 그 언어 발음으로 읽습니다.
- 검색 칸은 type="search"이고 결과가 없으면 안내를 읽어 줍니다.
- 선택지는 라디오 버튼이라 방향키로 옮겨 다닙니다.

**핵심 코드**
- 구현 키워드: lang, radio, search
- 컴포넌트: `templates/language-picker/LanguagePicker.tsx`
- 사용 예: `templates/language-picker/LanguagePickerDemo.tsx`
- 내보내는 것: LanguagePicker

```tsx
export interface LanguagePickerProps {
  readonly languages: readonly Language[];
  readonly value: string;
  readonly onChange: (code: string) => void;
  readonly legend?: string;
  readonly searchLabel?: string;
  readonly emptyLabel?: string;
  readonly searchPlaceholder?: string;
}
```

---

## privacy-settings — 공개 범위 설정 (Privacy Settings)

> 공개 범위마다 누가 보는지 적고 내 데이터를 받게 하는 설정

프로필을 누구에게 보여 줄지 고르는 선택지마다 실제로 누가 볼 수 있는지 한 줄로 적는 화면입니다. 검색 노출 같은 세부 스위치와 내 데이터 사본을 요청하는 버튼을 함께 둡니다.

- 다른 이름: 개인정보 설정, 프로필 공개 설정, privacy controls, visibility settings, data download
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/privacy-settings

**언제 쓰나**
- 프로필이나 게시물을 다른 사람이 볼 수 있을 때
- 개인정보 처리 선택권을 줘야 할 때
- 내 데이터를 내려받게 해야 할 때

**쓰면 안 될 때**
- 공개 여부가 없는 개인용 서비스
- 선택지 이름만 두고 뜻을 적지 않을 때
- 공개 쪽 선택지를 미리 체크해 둘 때(미리 체크된 동의 참고)

**대안 패턴**
- 미리 체크된 동의 (`pre-checked-opt-in` → dark-patterns.md): 동의를 미리 체크해 두는 다크 패턴
- 설정 목록 (`settings-list` → settings.md): 스위치 몇 개로 충분할 때

**접근성 체크**
- 공개 범위는 라디오 버튼이고 설명을 aria-describedby로 이어 읽습니다.
- 세부 설정은 role="switch"입니다.
- 요청 결과는 role="status"로 읽어 줍니다.

**핵심 코드**
- 구현 키워드: radio, role=switch, role=status
- 컴포넌트: `templates/privacy-settings/PrivacySettings.tsx`
- 사용 예: `templates/privacy-settings/PrivacySettingsDemo.tsx`
- 내보내는 것: PrivacySettings

```tsx
export interface PrivacySettingsProps {
  readonly visibility: readonly PrivacyOption[];
  readonly value: string;
  readonly onVisibilityChange: (id: string) => void;
  readonly toggles: readonly PrivacyToggle[];
  readonly onToggle: (id: string, checked: boolean) => void;
  readonly onRequestData: () => void;
  readonly labels?: {
    readonly visibility: string;
    readonly data: string;
    readonly request: string;
    readonly requested: string;
  };
}
```

---

## connected-accounts — 연결된 계정 (Connected Accounts)

> 마지막 로그인 수단은 해제하지 못하게 막는 계정 연결

카카오, 구글처럼 로그인에 쓰는 외부 계정을 연결하고 해제하는 목록입니다. 비밀번호 없이 연결된 계정이 하나뿐이면 해제 버튼을 잠그고 이유를 적어, 실수로 계정에 들어올 방법을 모두 잃지 않게 합니다.

- 다른 이름: 소셜 계정 연결, 계정 연동, linked accounts, sign-in methods
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/connected-accounts

**언제 쓰나**
- 소셜 로그인을 여러 개 지원할 때
- 가입한 뒤 로그인 방법을 늘리거나 줄일 때
- 비밀번호 없이 가입한 계정이 있을 때

**쓰면 안 될 때**
- 로그인 방법이 하나뿐인 서비스
- 기기 권한을 다룰 때(권한 요청 안내 사용)
- 해제하면 무엇이 바뀌는지 알리지 않을 때

**대안 패턴**
- 간편 로그인 (`social-sign-in` → onboarding.md): 처음 로그인할 때 외부 계정을 고를 때
- 권한 요청 안내 (`permission-priming` → onboarding.md): 기능에 필요한 권한을 물을 때

**접근성 체크**
- 버튼 이름에 계정 이름을 넣어 어느 줄의 버튼인지 읽어 줍니다.
- 잠긴 해제 버튼은 disabled이고 이유를 aria-describedby로 이어 둡니다.
- 연결 상태는 글자로도 적어 색에 기대지 않습니다.

**핵심 코드**
- 구현 키워드: aria-describedby, disabled, list
- 컴포넌트: `templates/connected-accounts/ConnectedAccounts.tsx`
- 사용 예: `templates/connected-accounts/ConnectedAccountsDemo.tsx`
- 내보내는 것: ConnectedAccounts

```tsx
export interface ConnectedAccountsProps {
  readonly accounts: readonly ConnectedAccount[];
  /** Whether a password is set; without one the last connection is the only way in. */
  readonly hasPassword: boolean;
  readonly onChange: (id: string, connected: boolean) => void;
  readonly labels?: {
    readonly title: string;
    readonly connect: (name: string) => string;
    readonly disconnect: (name: string) => string;
    readonly connectShort: string;
    readonly disconnectShort: string;
    readonly lastOne: string;
  };
}
```

---

## cookie-consent-banner — 쿠키 동의 배너 (Cookie Consent Banner)

> 필수만 허용·모두 허용·항목별 설정을 공정하게 제공하는 쿠키 동의 배너

분석·맞춤 추천 같은 비필수 쿠키를 사용하기 전에 사용자 동의를 받는 배너입니다. 거절(필수만 허용)과 수락(모두 허용)을 같은 단계에 나란히 두고 항목별 세부 설정도 열어 둡니다.

- 다른 이름: 쿠키 배너, 쿠키 설정, 개인정보 쿠키 동의, cookie banner, GDPR consent, 필수만 허용 모두 허용 쿠키 창
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/cookie-consent-banner

**언제 쓰나**
- 분석·광고·개인화 같은 비필수 쿠키를 저장하기 전에 GDPR·개인정보 보호 규정에 따라 동의를 받을 때
- 필수만 허용과 모두 허용을 같은 단계와 대등한 무게로 제공해 공정한 선택을 보장할 때
- 사용자가 나중에 쿠키 설정을 다시 열어 동의를 철회하거나 수정할 수 있게 할 때

**쓰면 안 될 때**
- 로그인 유지·장바구니 같은 필수 기능성 쿠키만 사용해 별도 동의가 필요 없을 때
- 거절 버튼을 숨기거나 여러 단계 뒤에 감춰 다크 패턴으로 유도하려 할 때

**대안 패턴**
- 공개 범위 설정 (`privacy-settings` → settings.md): 계정 내 개인정보·기록 저장 옵션을 세밀하게 관리할 때
- 모달 다이얼로그 (`modal-dialog` → overlay.md): 법적 동의 없이는 서비스를 전혀 열 수 없는 차단형 동의일 때

**접근성 체크**
- 배너 영역을 <section aria-label="쿠키 동의 설정">으로 감싸고 키보드 사용자가 모든 선택 버튼에 바로 도달하게 합니다.
- 필수만 허용과 모두 허용을 동일한 깊이(1클릭)와 동등한 대비로 배치합니다.
- 선택 저장 결과는 role="status"로 알려 설정이 반영되었음을 확인시킵니다.

**핵심 코드**
- 구현 키워드: Privacy, GDPR, Consent
- 컴포넌트: `templates/cookie-consent-banner/CookieConsentBanner.tsx`
- 사용 예: `templates/cookie-consent-banner/CookieConsentBannerDemo.tsx`
- 내보내는 것: CookieConsentBanner

```tsx
export interface CookieConsentBannerProps {
  readonly preferences: CookiePreferences;
  readonly onChange: (next: CookiePreferences) => void;
  readonly onAcceptAll: () => void;
  readonly onEssentialOnly: () => void;
  readonly onSave: () => void;
  readonly customizing: boolean;
  readonly onToggleCustomize: () => void;
}
```
