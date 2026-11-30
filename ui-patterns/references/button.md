# 버튼과 상태 (button)

누를 수 있는 것과 그 상태. 구분: 컴포넌트. 항목 9개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `button` 버튼: 주요, 보조, 텍스트 버튼의 위계와 상태
- `icon-button` 아이콘 버튼: 글자 없이 아이콘만 있는 버튼
- `loading-button` 로딩 버튼: 누른 뒤 처리 중을 알리고 결과에 따라 성공, 실패로 전환
- `disabled-button` 비활성 버튼: 못 누르는 이유를 알려 주는 버튼
- `toggle-button` 토글 버튼: 선택 여부를 누른 뒤에도 유지
- `fab` 플로팅 액션 버튼: 화면 위에 떠 있는 주요 동작
- `copy-button` 복사 버튼: 눌러서 복사하고 결과 표시
- `split-button` 분할 버튼: 기본 동작과 다른 선택지를 함께
- `hold-to-confirm` 길게 눌러 확인: 실수 방지를 위해 꾹 누르기

---
## button — 버튼 (Button)

> 주요, 보조, 텍스트 버튼의 위계와 상태

강조 정도가 다른 세 가지 버튼으로 한 화면의 행동에 순서를 매기는 패턴입니다. 가장 중요한 행동 하나만 주요 버튼으로 두고, 마우스를 올렸을 때, 누를 때, 키보드로 왔을 때 모습을 각각 다르게 보여 줍니다.

- 다른 이름: 주요 버튼, 보조 버튼, 텍스트 버튼, 버튼 위계, 버튼 강조, 나란히 놓인 버튼, 버튼 우선순위, 이중 강조 방지, 똑같이 강조하지 않기, primary button, CTA
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/button

**언제 쓰나**
- 저장, 보내기처럼 화면에서 가장 중요한 행동
- 대안 행동(나중에, 취소)을 함께 보여 줄 때
- 누를 수 있다는 것을 분명히 보여 줘야 할 때

**쓰면 안 될 때**
- 다른 페이지로 이동할 때(링크 사용)
- 켜고 끄는 상태(토글 버튼이나 스위치 사용)
- 한 영역에 주요 버튼이 여러 개 필요할 때(위계부터 정리하기)

**대안 패턴**
- 아이콘 버튼 (`icon-button` → button.md): 자리가 좁고 아이콘이 뜻을 전할 때
- 토글 버튼 (`toggle-button` → button.md): 눌린 상태가 유지돼야 할 때

**접근성 체크**
- 기본 button 요소에 type을 명시해 폼 안에서 의도치 않게 제출되지 않게 합니다.
- 키보드 포커스 링은 :focus-visible로만 보여 마우스 사용자에게 방해가 되지 않습니다.
- 누를 때 살짝 줄어드는 효과는 동작 줄이기 설정에서 꺼집니다.
- 글자 대비 4.5:1 이상, 높이 32~40px로 누르기 쉬운 크기를 유지합니다.

**핵심 코드**
- 구현 키워드: focus-visible, Reduced motion
- 컴포넌트: `templates/button/Button.tsx`
- 사용 예: `templates/button/ButtonDemo.tsx`
- 내보내는 것: Button

```tsx
export interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  readonly variant?: ButtonVariant;
  readonly size?: ButtonSize;
}
```

---

## icon-button — 아이콘 버튼 (Icon Button)

> 글자 없이 아이콘만 있는 버튼

글자 대신 아이콘만으로 행동을 나타내는 작은 버튼입니다. 이름을 보조 기술에 알리고, 마우스를 올리거나 키보드로 오면 같은 이름을 툴팁으로 보여 줍니다.

- 다른 이름: 아이콘만 있는 버튼, 툴바 버튼, icon-only button, ghost button
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/icon-button

**언제 쓰나**
- 공유, 저장, 삭제처럼 아이콘이 널리 알려진 행동
- 카드나 툴바처럼 자리가 좁을 때
- 같은 행동이 목록마다 반복될 때

**쓰면 안 될 때**
- 아이콘만으로 뜻이 분명하지 않을 때(글자 버튼 사용)
- 화면의 가장 중요한 행동(글자가 있는 주요 버튼 사용)
- 상태를 켜고 끌 때(토글 버튼 사용)

**대안 패턴**
- 버튼 (`button` → button.md): 뜻을 글로 분명히 전해야 할 때
- 툴팁 (`tooltip` → overlay.md): 버튼이 아닌 요소의 설명

**접근성 체크**
- aria-label로 이름을 주고, 같은 글을 role="tooltip"으로 aria-describedby에 연결합니다.
- 툴팁은 hover와 키보드 포커스 모두에서 나타납니다.
- 아이콘은 aria-hidden이고, 누르는 영역은 40×40px을 유지합니다.
- 결과는 별도의 status 문구로 알립니다.

**핵심 코드**
- 구현 키워드: aria-label, Tooltip
- 컴포넌트: `templates/icon-button/IconButton.tsx`
- 사용 예: `templates/icon-button/IconButtonDemo.tsx`
- 내보내는 것: IconButton

```tsx
export interface IconButtonProps extends Omit<
  ButtonHTMLAttributes<HTMLButtonElement>,
  "aria-label" | "children"
> {
  /** Accessible name and tooltip text, e.g. "공유". */
  readonly label: string;
  readonly icon: ReactNode;
}
```

---

## loading-button — 로딩 버튼 (Loading Button)

> 누른 뒤 처리 중을 알리고 결과에 따라 성공, 실패로 전환

버튼을 누르면 그 자리에서 처리 중임을 보여 주고, 끝나면 성공이나 실패로 바뀌는 패턴입니다. 결과를 버튼 안에서 바로 확인하고, 처리 중에는 두 번 눌리지 않습니다.

- 다른 이름: 진행 버튼, 제출 중 버튼, spinner button, async button
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/loading-button

**언제 쓰나**
- 저장, 결제처럼 응답을 기다려야 하는 행동
- 같은 요청이 두 번 가면 안 될 때
- 결과를 버튼 근처에서 바로 보여 주고 싶을 때

**쓰면 안 될 때**
- 몇 초 이상 걸리는 작업(진행 알림 사용)
- 결과가 화면 전체를 바꿀 때(이동한 화면에서 알리기)
- 응답을 기다릴 필요 없는 가벼운 작업(낙관적 업데이트 사용)

**대안 패턴**
- 진행 알림 (`progress-toast` → feedback.md): 오래 걸리는 작업
- 낙관적 업데이트 (`optimistic-ui` → loading.md): 결과를 먼저 보여 줘도 될 때

**접근성 체크**
- 처리 중에는 disabled 대신 aria-disabled와 aria-busy를 써서 포커스가 버튼에 남습니다.
- 상태 문구(저장하는 중, 저장했어요)를 role="status"로 알립니다.
- 아이콘과 함께 글로 상태를 바꿔 색에만 의존하지 않습니다.
- 최소 너비를 두어 상태가 바뀌어도 버튼 크기가 흔들리지 않습니다.

**핵심 코드**
- 구현 키워드: aria-busy, role=status
- 컴포넌트: `templates/loading-button/LoadingButton.tsx`
- 사용 예: `templates/loading-button/LoadingButtonDemo.tsx`
- 내보내는 것: LoadingButton

```tsx
export interface LoadingButtonProps {
  readonly state: LoadingButtonState;
  readonly onClick: () => void;
  readonly labels: Record<LoadingButtonState, string>;
}
```

---

## disabled-button — 비활성 버튼 (Disabled Button)

> 못 누르는 이유를 알려 주는 버튼

아직 누를 수 없는 버튼을 흐리게만 두지 않고, 왜 누를 수 없는지 바로 아래에 알려 주는 패턴입니다. 눌러 보면 이유를 강조해 무엇을 해야 하는지 알려 줍니다.

- 다른 이름: 사용 불가 버튼, 비활성화, 조건 미충족 버튼, 비활성 숨김, 안 쓰는 옵션 숨기기, aria-disabled, disabled state, inactive button
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/disabled-button

**언제 쓰나**
- 약관 동의, 필수 입력처럼 조건을 채워야 누를 수 있을 때
- 왜 막혔는지 짐작하기 어려울 때
- 키보드와 스크린 리더 사용자에게도 이유를 전해야 할 때

**쓰면 안 될 때**
- 누르면 오류를 보여 주는 편이 더 나을 때(오류 요약 사용)
- 권한이 없어 영영 못 누를 때(숨기거나 권한 안내 사용)
- 이유가 화면에 이미 분명할 때

**대안 패턴**
- 오류 요약 (`error-summary` → feedback.md): 눌러 본 뒤 고칠 항목을 모아 보여 줄 때
- 버튼 (`button` → button.md): 항상 누를 수 있는 기본 버튼

**접근성 체크**
- disabled 대신 aria-disabled를 써서 포커스를 받을 수 있고, 이유가 aria-describedby로 함께 읽힙니다.
- 눌러 보면 이유를 role="alert"로 다시 알리고 색과 굵기로 강조합니다.
- 조건을 채우면 이유 문구가 사라지고 버튼이 바로 동작합니다.
- 흐린 버튼도 글자 대비를 유지합니다.

**핵심 코드**
- 구현 키워드: aria-disabled, aria-describedby
- 컴포넌트: `templates/disabled-button/ReasonButton.tsx`
- 사용 예: `templates/disabled-button/DisabledButtonDemo.tsx`
- 내보내는 것: ReasonButton

```tsx
export interface ReasonButtonProps {
  readonly children: ReactNode;
  readonly onClick: () => void;
  /** Why the button cannot be used yet. Leave undefined when it can be used. */
  readonly disabledReason?: string;
}
```

---

## toggle-button — 토글 버튼 (Toggle Button)

> 선택 여부를 누른 뒤에도 유지

누르면 켜지고 다시 누르면 꺼지는 버튼입니다. 굵게, 기울임처럼 여러 개를 함께 켤 수 있는 서식 도구에서 쓰며, 켜진 상태가 계속 보입니다.

- 다른 이름: 눌림 버튼, 서식 버튼, pressed button, aria-pressed
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/toggle-button

**언제 쓰나**
- 글자 서식, 보기 옵션처럼 켜고 끄는 도구 버튼
- 여러 개를 동시에 켤 수 있을 때
- 툴바 안에서 아이콘으로 상태를 보여 줄 때

**쓰면 안 될 때**
- 설정을 저장하는 켜기/끄기(스위치 사용)
- 여러 개 중 하나만 고를 때(세그먼트 컨트롤 사용)
- 누르면 바로 실행되는 행동(버튼 사용)

**대안 패턴**
- 스위치 (`switch` → selection.md): 설정을 켜고 끌 때
- 세그먼트 컨트롤 (`segmented-control` → selection.md): 하나만 고를 때

**접근성 체크**
- aria-pressed로 눌림 상태를 알리고, 이름("굵게")은 상태에 따라 바꾸지 않습니다.
- 관련 버튼을 role="toolbar"와 이름으로 묶습니다.
- 눌린 상태는 배경색 대비로 분명히 보입니다.
- 글자 하나짜리 버튼도 aria-label로 뜻을 전합니다.

**핵심 코드**
- 구현 키워드: aria-pressed, toolbar
- 컴포넌트: `templates/toggle-button/ToggleButton.tsx`
- 사용 예: `templates/toggle-button/ToggleButtonDemo.tsx`
- 내보내는 것: ToggleButton

```tsx
export interface ToggleButtonProps {
  /** Accessible name; it stays the same whether pressed or not. */
  readonly label: string;
  readonly pressed: boolean;
  readonly onChange: (pressed: boolean) => void;
  /** Visible content, e.g. an icon or a letter. */
  readonly children: ReactNode;
}
```

---

## fab — 플로팅 액션 버튼 (FAB)

> 화면 위에 떠 있는 주요 동작

스크롤해도 화면 구석에 떠 있는 주요 행동 버튼입니다. 아래로 스크롤할 때는 아이콘만 남겨 내용을 덜 가리고, 위로 올리면 다시 이름을 보여 줍니다.

- 다른 이름: 떠 있는 버튼, 글쓰기 버튼, floating action button, FAB
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/fab
- 이름의 유래: Floating Action Button의 줄임말로, 2014년 구글이 머티리얼 디자인을 발표하며 붙인 이름이에요. 화면 위에 떠(floating) 있는 주요 동작 버튼이라는 뜻이에요.

**언제 쓰나**
- 메일 쓰기, 글쓰기처럼 화면의 대표 행동이 하나일 때
- 긴 목록을 보다가도 바로 눌러야 할 때
- 모바일 화면

**쓰면 안 될 때**
- 행동이 여러 개일 때(툴바나 메뉴 사용)
- 중요한 내용을 가릴 때
- 데스크톱의 넓은 화면(머리글 버튼으로 충분)

**대안 패턴**
- 버튼 (`button` → button.md): 화면 안에 고정된 주요 버튼

**접근성 체크**
- 아이콘만 남을 때도 aria-label로 같은 이름을 유지합니다.
- 목록의 마지막 항목이 버튼에 가리지 않도록 아래쪽 여백을 둡니다.
- 키보드 포커스 링이 그림자 위에서도 보입니다.
- 크기를 줄이는 전환은 스크롤 방향에만 반응해 깜빡이지 않습니다.

**핵심 코드**
- 구현 키워드: Mobile, Scroll
- 컴포넌트: `templates/fab/Fab.tsx`
- 사용 예: `templates/fab/FabDemo.tsx`
- 내보내는 것: Fab

```tsx
export interface FabProps {
  readonly label: string;
  readonly icon: ReactNode;
  /** Show the label next to the icon; collapse it (e.g. while scrolling down). */
  readonly extended?: boolean;
  readonly onClick: () => void;
  readonly className?: string;
}
```

---

## copy-button — 복사 버튼 (Copy Button)

> 눌러서 복사하고 결과 표시

누르면 링크나 코드를 클립보드에 복사하고, 버튼 자리에서 잠깐 "복사됨"으로 바뀌어 결과를 알려 주는 패턴입니다. 복사가 막히면 그 사실도 알려 줍니다.

- 다른 이름: 클립보드 복사, 링크 복사, copy to clipboard, clipboard, 누르면 클립보드에 복사, 버튼으로 텍스트 복사하기
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/copy-button

**언제 쓰나**
- 초대 링크, 쿠폰 코드, 설치 명령처럼 그대로 옮겨 쓸 글
- 선택하기 어려운 긴 글
- 휴대폰에서 길게 눌러 복사하기 번거로울 때

**쓰면 안 될 때**
- 사용자가 고쳐 쓸 글(입력 필드로 보여 주기)
- 공유가 목적일 때(공유 시트 사용)
- 민감한 값(복사 후 남는 위험 고려)

**대안 패턴**
- 아이콘 버튼 (`icon-button` → button.md): 자리가 좁을 때 복사 아이콘만

**접근성 체크**
- 결과를 role="status"로 알리고, 버튼 글자도 "복사됨"으로 바꿉니다.
- 복사가 막히면 "복사하지 못했어요"를 알려 직접 선택하게 합니다.
- 읽기 전용 입력은 포커스하면 전체 선택돼 손으로도 복사할 수 있습니다.
- 잠시 뒤 원래 상태로 돌아와 다시 누를 수 있습니다.

**핵심 코드**
- 구현 키워드: Clipboard API, role=status
- 컴포넌트: `templates/copy-button/CopyButton.tsx`
- 사용 예: `templates/copy-button/CopyButtonDemo.tsx`
- 내보내는 것: CopyButton

```tsx
export interface CopyButtonProps {
  readonly text: string;
  readonly label?: string;
  readonly copiedLabel?: string;
  readonly failedLabel?: string;
  /** How long the copied state stays. */
  readonly resetMs?: number;
}
```

---

## split-button — 분할 버튼 (Split Button)

> 기본 동작과 다른 선택지를 함께

자주 쓰는 행동은 바로 누르고, 옆의 화살표로 비슷한 다른 행동을 고르는 패턴입니다. 저장과 다른 이름으로 저장처럼 한 묶음의 행동에 씁니다.

- 다른 이름: 드롭다운 버튼, 옵션 버튼, split button, button with menu
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/split-button

**언제 쓰나**
- 기본 행동이 분명하고 변형이 몇 개 있을 때
- 툴바나 폼 끝처럼 자리가 좁을 때
- 대부분 기본 행동만 쓸 때

**쓰면 안 될 때**
- 행동끼리 성격이 다를 때(버튼을 따로 두기)
- 기본 행동이 없을 때(드롭다운 메뉴 사용)
- 선택지가 많을 때

**대안 패턴**
- 드롭다운 메뉴 (`dropdown-menu` → overlay.md): 기본 행동 없이 메뉴만
- 버튼 (`button` → button.md): 선택지 없이 한 가지 행동

**접근성 체크**
- 두 버튼은 각각 이름이 있고, 화살표 버튼은 aria-haspopup="menu"와 aria-expanded를 가집니다.
- 메뉴는 role="menu"이고 ↑/↓로 이동, Enter로 실행합니다.
- Esc나 Tab으로 닫으면 포커스가 화살표 버튼으로 돌아옵니다.
- 바깥을 누르면 메뉴가 닫힙니다.

**핵심 코드**
- 구현 키워드: WAI-ARIA APG, Keyboard
- 컴포넌트: `templates/split-button/SplitButton.tsx`
- 사용 예: `templates/split-button/SplitButtonDemo.tsx`
- 내보내는 것: SplitButton

```tsx
export interface SplitButtonProps {
  readonly primary: SplitAction;
  readonly actions: readonly SplitAction[];
  readonly onAction: (id: string) => void;
  /** Name of the arrow button, e.g. "저장 옵션". */
  readonly menuLabel: string;
}
```

---

## hold-to-confirm — 길게 눌러 확인 (Hold to Confirm)

> 실수 방지를 위해 꾹 누르기

삭제처럼 되돌릴 수 없는 행동을 버튼을 잠시 누르고 있어야 실행되게 하는 패턴입니다. 누르는 동안 버튼이 차오르고, 중간에 손을 떼면 취소됩니다.

- 다른 이름: 꾹 눌러 삭제, 길게 누르기, press and hold, long press confirm
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/hold-to-confirm

**언제 쓰나**
- 되돌릴 수 없는 삭제나 초기화
- 확인 창을 띄우기엔 흐름이 끊길 때
- 실수로 누르기 쉬운 모바일 화면

**쓰면 안 될 때**
- 되돌릴 수 있는 행동(되돌리기 사용)
- 누르고 있기 어려운 사용자가 많을 때(확인 대화상자 사용)
- 자주 하는 행동(매번 기다려야 함)

**대안 패턴**
- 확인 다이얼로그 (`confirmation-dialog` → overlay.md): 한 번 더 묻는 일반적인 방법
- 되돌리기 (`undo` → feedback.md): 먼저 실행하고 잠시 되돌릴 기회를 줄 때

**접근성 체크**
- 포인터뿐 아니라 Space나 Enter를 누르고 있어도 동작합니다.
- 누르는 방법("1.5초 동안 누르고 있으면 삭제돼요")을 aria-describedby로 알립니다.
- 손을 떼면 바로 취소되고, 차오르는 표시는 동작 줄이기 설정에서도 상태를 보여 줍니다.
- 결과는 role="status"로 알립니다.

**핵심 코드**
- 구현 키워드: Pointer, Keyboard
- 컴포넌트: `templates/hold-to-confirm/HoldToConfirm.tsx`
- 사용 예: `templates/hold-to-confirm/HoldToConfirmDemo.tsx`
- 내보내는 것: HoldToConfirm

```tsx
export interface HoldToConfirmProps {
  readonly label: string;
  readonly onConfirm: () => void;
  /** How long to hold, in ms. */
  readonly holdMs?: number;
  /** Explains the gesture; linked to the button. */
  readonly hint: string;
}
```
