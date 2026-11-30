# 오버레이 (overlay)

지금 화면 위에 잠깐 띄우는 창과 말풍선. 구분: 컴포넌트. 항목 12개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `modal-dialog` 모달 다이얼로그: 화면을 잠시 멈추고 중요한 결정을 받는 창
- `drawer` 드로어: 화면 가장자리에서 밀려 나오는 작업 패널
- `popover` 팝오버: 버튼 옆에 떠서 부가 정보나 간단한 조작을 담는 패널
- `tooltip` 툴팁: 마우스를 올리거나 포커스하면 나타나는 짧은 설명
- `bottom-sheet` 바텀시트: 화면 아래에서 올라오는 작업 패널
- `dropdown-menu` 드롭다운 메뉴: 버튼을 누르면 펼쳐지는 동작 목록
- `alert-dialog` 얼럿 다이얼로그: 응답이 필요한 긴급한 알림 창
- `context-menu` 컨텍스트 메뉴: 항목을 우클릭하거나 길게 눌러 여는 메뉴
- `command-palette` 커맨드 팔레트: ⌘K로 열어 검색해서 실행하는 명령 창
- `hover-card` 호버 카드: 링크에 올리면 뜨는 미리보기 카드
- `confirmation-dialog` 확인 다이얼로그: 작업을 계속할지 한 번 더 묻는 창
- `keyboard-shortcuts-modal` 단축키 안내 모달: ? 키나 버튼으로 앱의 키보드 단축키 목록을 한눈에 보여 주는 안내 모달

---
## modal-dialog — 모달 다이얼로그 (Modal Dialog)

> 화면을 잠시 멈추고 중요한 결정을 받는 창

사용자의 주의를 집중시키고, 중요한 결정이나 추가 입력이 필요한 경우 사용하는 UI 패턴입니다. 열려 있는 동안 뒤의 화면은 조작할 수 없습니다.

- 다른 이름: 모달, 다이얼로그, 팝업, 확인 창, confirm, dialog, alert dialog
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/modal-dialog
- 이름의 유래: '모드(mode)'에서 온 말이에요. 창이 떠 있는 동안 화면이 이 창에만 응답하는 별도 모드로 바뀌어, 닫기 전에는 뒤의 화면을 쓸 수 없다는 뜻이에요.

**언제 쓰나**
- 되돌리기 어려운 작업(삭제, 결제)에 대한 확인이 필요할 때
- 다음 단계로 넘어가기 전에 사용자의 명시적인 결정이 필요할 때
- 짧은 입력(이름 변경 등)을 현재 맥락에서 바로 받아야 할 때

**쓰면 안 될 때**
- 단순한 상태 변경 결과를 안내할 때
- 작업 흐름을 불필요하게 중단시킬 때
- 긴 폼이나 여러 단계의 입력이 필요할 때

**대안 패턴**
- 토스트 (`toast` → feedback.md): 간단한 처리 결과 안내
- 팝오버 (`popover` → overlay.md): 현재 맥락을 유지하는 부가 정보
- 드로어 (`drawer` → overlay.md): 상대적으로 복잡한 입력 작업

**접근성 체크**
- 네이티브 <dialog>의 showModal()을 사용해 포커스가 창 안에 갇히고 배경은 inert 상태가 됩니다.
- aria-labelledby와 aria-describedby로 제목과 설명을 창에 연결합니다.
- Esc 키로 닫을 수 있고, 닫히면 창을 열었던 버튼으로 포커스가 돌아갑니다.
- 파괴적인 작업에서는 안전한 버튼(취소)에 초기 포커스를 둡니다.

**핵심 코드**
- 구현 키워드: dialog element, Focus management
- 컴포넌트: `templates/modal-dialog/ModalDialog.tsx`
- 사용 예: `templates/modal-dialog/ModalDialogDemo.tsx`
- 내보내는 것: ModalDialog

```tsx
export interface ModalDialogProps {
  /** Whether the dialog is shown. The parent owns this state. */
  readonly open: boolean;
  /** Called when the user asks to close the dialog (Escape, backdrop click, or an action). */
  readonly onClose: () => void;
  readonly title: string;
  readonly description?: string;
  /** Body content and actions. Put the safest action first and give it `autoFocus`. */
  readonly children?: ReactNode;
  /** Close when the backdrop is clicked. Disable for flows that must not be dismissed by accident. */
  readonly dismissOnBackdrop?: boolean;
}
```

---

## drawer — 드로어 (Drawer)

> 화면 가장자리에서 밀려 나오는 작업 패널

화면 가장자리에서 패널을 열어, 지금 보고 있는 화면을 유지한 채 필터나 상세 정보, 비교적 긴 입력을 처리하는 패턴입니다.

- 다른 이름: 사이드 패널, 슬라이드 패널, side sheet, off-canvas, 필터 패널, 오른쪽에서 열리는 패널, 옆에서 밀려 나오는 메뉴
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/drawer
- 이름의 유래: 책상 서랍(drawer)처럼 화면 옆에서 미끄러져 나왔다 들어간다는 뜻이에요. 구글 머티리얼 디자인이 '내비게이션 드로어'라는 이름으로 정리하면서 널리 쓰였어요.

**언제 쓰나**
- 필터, 설정처럼 여러 항목을 조정한 뒤 한 번에 적용할 때
- 목록을 유지한 채 선택한 항목의 상세 정보를 보여줄 때
- 모달에 담기에는 긴 입력 폼이 필요할 때

**쓰면 안 될 때**
- 예/아니오 같은 단순한 확인만 필요할 때
- 사용자가 패널과 본문을 동시에 계속 조작해야 할 때
- 주요 내비게이션을 모바일 외 환경에서도 숨겨 버릴 때

**대안 패턴**
- 모달 다이얼로그 (`modal-dialog` → overlay.md): 짧고 중요한 결정
- 아코디언 (`accordion` → disclosure.md): 페이지 안에서 펼쳐 보는 설정
- Bottom Sheet: 모바일에서 한 손으로 다루는 선택지

**접근성 체크**
- 모달 <dialog>로 열어 포커스를 패널 안에 가두고 배경을 inert 상태로 만듭니다.
- 명확한 닫기 버튼(aria-label)과 Esc 키, 배경 클릭으로 닫을 수 있습니다.
- 제목을 aria-labelledby로 연결해 스크린 리더가 패널의 목적을 읽습니다.
- 적용 전까지는 임시 값을 사용해, 닫으면 변경 사항이 취소된다는 점을 명확히 합니다.

**핵심 코드**
- 구현 키워드: dialog element
- 컴포넌트: `templates/drawer/Drawer.tsx`
- 사용 예: `templates/drawer/DrawerDemo.tsx`
- 내보내는 것: Drawer

```tsx
export interface DrawerProps {
  readonly open: boolean;
  readonly onClose: () => void;
  readonly title: string;
  readonly side?: keyof typeof sideClasses;
  readonly children: ReactNode;
  /** Sticky footer, usually the primary and secondary actions. */
  readonly footer?: ReactNode;
}
```

---

## popover — 팝오버 (Popover)

> 버튼 옆에 떠서 부가 정보나 간단한 조작을 담는 패널

트리거 요소 근처에 작은 패널을 띄워 현재 맥락을 유지한 채 부가 설명이나 링크, 간단한 조작을 제공하는 패턴입니다. 모달과 달리 뒤의 화면을 계속 사용할 수 있습니다.

- 다른 이름: 말풍선 패널, 플로팅 패널, 인포 박스, floating panel
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/popover

**언제 쓰나**
- 툴팁보다 긴 설명이나 링크, 버튼이 필요할 때
- 현재 화면을 떠나지 않고 간단한 설정을 바꿀 때
- 특정 요소에 대한 상세 정보를 필요할 때만 보여줄 때

**쓰면 안 될 때**
- 반드시 응답을 받아야 하는 결정일 때
- 패널 안에 긴 폼이나 스크롤이 필요한 콘텐츠를 넣을 때
- 호버만으로 열려야 하는 짧은 라벨일 때

**대안 패턴**
- 툴팁 (`tooltip` → overlay.md): 한 줄짜리 비대화형 설명
- 모달 다이얼로그 (`modal-dialog` → overlay.md): 반드시 결정이 필요한 경우
- 아코디언 (`accordion` → disclosure.md): 항상 페이지 흐름 안에 보여야 하는 설명

**접근성 체크**
- 트리거 버튼에 aria-expanded와 aria-controls를 설정해 열림 상태를 알립니다.
- 열리면 패널로 포커스를 옮기고, Esc로 닫으면 트리거로 포커스를 되돌립니다.
- 바깥 영역을 누르면 닫히지만 페이지의 나머지는 계속 조작할 수 있습니다.
- 패널에는 role="dialog"와 제목을 연결한 접근 가능한 이름을 부여합니다.

**핵심 코드**
- 구현 키워드: Non-modal
- 컴포넌트: `templates/popover/Popover.tsx`
- 사용 예: `templates/popover/PopoverDemo.tsx`
- 내보내는 것: Popover

```tsx
export interface PopoverProps {
  /** Content of the trigger button. */
  readonly trigger: ReactNode;
  /** Accessible name of the panel. */
  readonly title: string;
  readonly children: ReactNode;
  readonly align?: keyof typeof alignClasses;
}
```

---

## tooltip — 툴팁 (Tooltip)

> 마우스를 올리거나 포커스하면 나타나는 짧은 설명

아이콘이나 용어에 마우스를 올리거나 키보드로 포커스했을 때 짧은 보충 설명을 보여주는 패턴입니다. 툴팁 안의 내용은 클릭할 수 없는 텍스트여야 합니다.

- 다른 이름: 말풍선, 도움말, hint, info icon, 아이콘에 마우스를 올리면 설명, 버튼 위에 커서를 올려 도움말 보기
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/tooltip
- 이름의 유래: 도구 모음(toolbar)의 아이콘(tool)에 붙는 짧은 도움말(tip)이라는 뜻이에요. 그림만으로는 기능을 알기 어려운 툴바 버튼에 마우스를 올리면 이름을 알려 주던 데서 시작됐어요.

**언제 쓰나**
- 아이콘 버튼의 의미를 짧게 보충할 때
- 전문 용어나 계산 기준을 한 문장으로 설명할 때
- 알면 좋지만 몰라도 작업할 수 있는 정보일 때

**쓰면 안 될 때**
- 작업에 꼭 필요한 정보일 때(항상 보이게 표시)
- 링크나 버튼처럼 상호작용 요소를 넣어야 할 때
- 터치 환경이 주 사용 환경일 때

**대안 패턴**
- 팝오버 (`popover` → overlay.md): 링크나 버튼이 포함된 설명
- 인라인 오류 (`inline-validation` → feedback.md): 입력 필드 아래 항상 보이는 안내

**접근성 체크**
- 툴팁에 role="tooltip"을 주고 트리거에 aria-describedby로 연결합니다.
- 키보드 포커스 시 즉시, 호버 시 짧은 지연 후 나타납니다.
- Esc 키로 닫을 수 있고, 포인터를 툴팁 위로 옮겨도 사라지지 않습니다(WCAG 1.4.13).
- 아이콘 전용 트리거에는 별도의 aria-label을 제공합니다. 툴팁은 이름이 아니라 설명입니다.

**핵심 코드**
- 구현 키워드: WCAG 1.4.13
- 컴포넌트: `templates/tooltip/Tooltip.tsx`
- 사용 예: `templates/tooltip/TooltipDemo.tsx`
- 내보내는 것: Tooltip

```tsx
export interface TooltipTriggerProps {
  readonly "aria-describedby": string;
}

export interface TooltipProps {
  /** Short, non-interactive text. Never put links or buttons in a tooltip. */
  readonly content: string;
  /** Render the trigger and spread the props so it is described by the tooltip. */
  readonly children: (triggerProps: TooltipTriggerProps) => ReactElement;
}
```

---

## bottom-sheet — 바텀시트 (Bottom Sheet)

> 화면 아래에서 올라오는 작업 패널

화면 아래 가장자리에서 패널을 올려 짧은 선택지나 다음 행동을 보여 주는 패턴입니다. 엄지가 닿는 위치에 선택지가 모여 있어 모바일에서 빠르게 고를 수 있고, 고르거나 닫으면 원래 화면으로 돌아갑니다.

- 다른 이름: 하단 시트, 액션 시트, Action Sheet, 아래에서 올라오는 창, 모달 시트, 아래에서 올라오는 메뉴, 화면 밑에서 선택지 띄우기
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/bottom-sheet
- 이름의 유래: 화면 아래(bottom)에서 종이 한 장(sheet)이 올라오는 모습에서 온 이름이에요. 구글 머티리얼 디자인에서 정리한 용어예요.

**언제 쓰나**
- 정렬, 공유 대상처럼 몇 개의 선택지 중 하나를 고를 때
- 현재 화면을 유지한 채 항목에 대한 동작(편집, 삭제, 공유)을 모아 보여 줄 때
- 모바일에서 화면 위쪽보다 손이 닿기 쉬운 곳에 선택지를 두고 싶을 때

**쓰면 안 될 때**
- 여러 단계로 이어지는 긴 입력이나 긴 본문을 담아야 할 때
- 되돌릴 수 없는 작업을 반드시 확인받아야 할 때
- 넓은 화면에서 마우스로 쓰는 메뉴일 때(드롭다운 메뉴가 더 가깝게 뜹니다)

**대안 패턴**
- 모달 다이얼로그 (`modal-dialog` → overlay.md): 중요한 결정과 그 영향에 집중해야 할 때
- 드로어 (`drawer` → overlay.md): 화면 옆에서 긴 필터나 상세 정보를 다룰 때
- 드롭다운 메뉴 (`dropdown-menu` → overlay.md): 데스크톱에서 버튼 바로 아래에 동작 목록을 띄울 때

**접근성 체크**
- 네이티브 <dialog>의 showModal()로 열어 포커스를 패널 안에 가두고 배경을 inert 상태로 만듭니다.
- 제목을 aria-labelledby로 연결해 스크린 리더가 패널의 목적을 먼저 읽습니다.
- Esc 키, 배경 누르기, 보이는 닫기 버튼 중 무엇으로도 닫을 수 있어 스와이프에만 의존하지 않습니다.
- 올라오는 애니메이션은 prefers-reduced-motion에서 꺼집니다.

**핵심 코드**
- 구현 키워드: dialog element, Mobile
- 컴포넌트: `templates/bottom-sheet/BottomSheet.tsx`
- 사용 예: `templates/bottom-sheet/BottomSheetDemo.tsx`
- 내보내는 것: BottomSheet

---

## dropdown-menu — 드롭다운 메뉴 (Dropdown Menu)

> 버튼을 누르면 펼쳐지는 동작 목록

버튼 바로 아래에 관련 동작을 목록으로 펼쳐 보여 주는 패턴입니다. 자주 쓰지 않는 동작을 한곳에 모아 화면을 정리하고, 필요할 때만 꺼내 씁니다.

- 다른 이름: 드롭다운, 더보기 메뉴, 케밥 메뉴, 액션 메뉴, menu button, overflow menu
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/dropdown-menu

**언제 쓰나**
- 항목마다 이름 바꾸기, 복제, 삭제처럼 여러 동작을 붙여야 할 때
- 공간이 좁아 동작 버튼을 모두 펼쳐 둘 수 없을 때
- 자주 쓰지 않는 보조 동작을 숨겨 주요 동작을 돋보이게 할 때

**쓰면 안 될 때**
- 값 하나를 고르는 입력일 때(셀렉트나 라디오 그룹 사용)
- 가장 자주 쓰는 동작까지 메뉴 안에 숨기게 될 때
- 동작이 두 개뿐이라 버튼으로 바로 보여 줄 수 있을 때

**대안 패턴**
- 컨텍스트 메뉴 (`context-menu` → overlay.md): 항목을 우클릭하거나 길게 눌러 여는 같은 동작 목록
- 바텀시트 (`bottom-sheet` → overlay.md): 모바일에서 손이 닿기 쉬운 아래쪽에 동작을 모을 때
- 셀렉트: 동작이 아니라 값을 하나 고를 때

**접근성 체크**
- 트리거 버튼에 aria-haspopup="menu"와 aria-expanded를 주고, 메뉴는 role="menu", 항목은 role="menuitem"으로 둡니다.
- Enter·Space·↓로 열면 첫 항목, ↑로 열면 마지막 항목에 포커스가 가고 ↑↓·Home·End로 이동합니다.
- 글자를 입력하면 그 글자로 시작하는 다음 항목으로 이동하고, 비활성 항목은 건너뜁니다.
- Esc로 닫으면 트리거로 포커스가 돌아가며, 아이콘만 있는 트리거에는 aria-label을 줍니다.

**핵심 코드**
- 구현 키워드: WAI-ARIA APG, Keyboard
- 컴포넌트: `templates/dropdown-menu/DropdownMenu.tsx`
- 사용 예: `templates/dropdown-menu/DropdownMenuDemo.tsx`
- 내보내는 것: DropdownMenu

```tsx
export interface DropdownMenuProps {
  /** Accessible name of the trigger, e.g. "기획서 더보기". */
  readonly label: string;
  /** Visible content of the trigger button (text or icon). */
  readonly trigger: ReactNode;
  readonly items: readonly DropdownMenuItem[];
  readonly onSelect: (id: string) => void;
  readonly align?: keyof typeof alignClasses;
}
```

---

## alert-dialog — 얼럿 다이얼로그 (Alert Dialog)

> 응답이 필요한 긴급한 알림 창

세션 만료나 결제 실패처럼 사용자가 지금 알고 응답해야 하는 상황을 알리는 대화창입니다. 보통 사용자의 클릭이 아니라 시스템이 먼저 띄우며, 배경을 눌러서는 닫히지 않습니다.

- 다른 이름: 경고창, 얼럿, alert, 긴급 알림, 세션 만료 경고, alertdialog
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/alert-dialog

**언제 쓰나**
- 곧 로그아웃되거나 작업이 사라지는 등 시간이 걸린 긴급한 상황을 알릴 때
- 계속 진행하기 전에 반드시 응답을 받아야 할 때
- 사용자의 클릭 없이 시스템이 먼저 알려야 하는 경고일 때

**쓰면 안 될 때**
- 사용자가 방금 누른 버튼을 실행할지 물을 때(확인 다이얼로그 사용)
- 놓쳐도 되는 가벼운 안내일 때
- 응답 없이 계속 보여 주면 되는 상태 정보일 때(배너 알림 사용)

**대안 패턴**
- 확인 다이얼로그 (`confirmation-dialog` → overlay.md): 사용자가 시작한 작업을 계속할지 물을 때
- 배너 알림 (`alert-banner` → feedback.md): 응답 없이 계속 보여 줘야 하는 경고
- 토스트 (`toast` → feedback.md): 잠깐 알리고 사라져도 되는 결과

**접근성 체크**
- role="alertdialog"와 aria-labelledby·aria-describedby로 열리자마자 제목과 설명을 읽어 줍니다.
- showModal()로 배경을 막고, 배경 클릭으로는 닫히지 않습니다. Esc는 취소 응답(로그아웃)으로 처리합니다.
- 열리면 상황을 해결하는 버튼(로그인 유지)에 포커스를 둡니다.
- 카운트다운은 role="timer"로 두어 매초 읽지 않게 하고, 시간이 지나면 어떻게 되는지 설명에 미리 씁니다.

**핵심 코드**
- 구현 키워드: role=alertdialog, dialog element
- 컴포넌트: `templates/alert-dialog/AlertDialog.tsx`
- 사용 예: `templates/alert-dialog/AlertDialogDemo.tsx`
- 내보내는 것: AlertDialog

```tsx
export interface AlertDialogProps {
  readonly open: boolean;
  readonly title: string;
  readonly description: string;
  /** The response the situation asks for, e.g. "로그인 유지". Receives initial focus. */
  readonly actionLabel: string;
  readonly onAction: () => void;
  /** Optional second response, e.g. "로그아웃". Escape triggers it when provided. */
  readonly cancelLabel?: string;
  readonly onCancel?: () => void;
  /** Extra live content such as a countdown. */
  readonly children?: ReactNode;
}
```

---

## context-menu — 컨텍스트 메뉴 (Context Menu)

> 항목을 우클릭하거나 길게 눌러 여는 메뉴

파일이나 메시지 같은 대상 위에서 우클릭하거나 길게 누르면, 그 대상에 할 수 있는 동작을 누른 자리에 띄우는 패턴입니다. 익숙한 사용자에게 빠른 지름길이 됩니다.

- 다른 이름: 우클릭 메뉴, 오른쪽 클릭 메뉴, 길게 누르기 메뉴, right-click menu, popup menu
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/context-menu

**언제 쓰나**
- 파일, 메시지, 표의 행처럼 대상마다 같은 동작을 반복해서 쓸 때
- 숙련된 사용자를 위한 빠른 지름길을 더할 때
- 캔버스나 편집기처럼 버튼을 늘어놓기 어려운 화면일 때

**쓰면 안 될 때**
- 그 동작을 할 수 있는 유일한 방법일 때(우클릭은 잘 발견되지 않습니다)
- 브라우저 기본 우클릭 메뉴가 더 쓸모 있는 링크나 본문 텍스트 위일 때
- 처음 쓰는 사용자가 꼭 알아야 하는 주요 동작일 때

**대안 패턴**
- 드롭다운 메뉴 (`dropdown-menu` → overlay.md): 눈에 보이는 버튼으로 같은 동작을 제공할 때
- 바텀시트 (`bottom-sheet` → overlay.md): 모바일에서 길게 누른 뒤 큰 선택지를 보여 줄 때

**접근성 체크**
- 대상에 포커스가 있을 때 Shift+F10이나 메뉴 키로도 열려 마우스 없이 쓸 수 있습니다.
- 터치에서는 0.5초 길게 누르면 열리고, 열리면 첫 항목에 포커스가 갑니다.
- role="menu"와 role="menuitem"을 쓰고 ↑↓·Home·End로 이동하며, Esc나 Tab으로 닫으면 대상으로 포커스가 돌아갑니다.
- 같은 동작을 화면의 다른 버튼이나 메뉴로도 제공해 우클릭을 모르는 사용자도 쓸 수 있게 합니다.

**핵심 코드**
- 구현 키워드: Keyboard, Touch
- 컴포넌트: `templates/context-menu/ContextMenu.tsx`
- 사용 예: `templates/context-menu/ContextMenuDemo.tsx`
- 내보내는 것: ContextMenu

```tsx
export interface ContextMenuProps {
  /** Accessible name of the menu, e.g. "사진.png 메뉴". */
  readonly label: string;
  readonly items: readonly ContextMenuItem[];
  readonly onSelect: (id: string) => void;
  /**
   * The element the menu belongs to. It must be focusable so keyboard users can open
   * the menu with Shift+F10 or the context menu key.
   */
  readonly children: ReactNode;
}
```

---

## command-palette — 커맨드 팔레트 (Command Palette)

> ⌘K로 열어 검색해서 실행하는 명령 창

키보드 단축키로 창을 열고 하고 싶은 일을 입력하면, 맞는 명령을 찾아 바로 실행하는 패턴입니다. 메뉴 깊숙이 있는 기능도 몇 글자로 찾을 수 있어 숙련된 사용자의 작업 속도를 높입니다.

- 다른 이름: 명령 팔레트, 커맨드 메뉴, ⌘K, Cmd K, 빠른 실행, command menu
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/command-palette

**언제 쓰나**
- 기능과 화면이 많아 메뉴만으로는 찾기 어려울 때
- 키보드를 주로 쓰는 숙련된 사용자를 위한 지름길이 필요할 때
- 문서, 설정, 팀 관리처럼 여러 영역의 동작을 한곳에서 찾게 할 때

**쓰면 안 될 때**
- 기능이 몇 개뿐이라 화면에 바로 보여 줄 수 있을 때
- 주요 동작을 팔레트 안에만 숨겨 처음 쓰는 사용자가 못 찾게 될 때
- 모바일이 주 사용 환경일 때

**대안 패턴**
- 드롭다운 메뉴 (`dropdown-menu` → overlay.md): 한 대상에 대한 몇 개의 동작
- 검색창: 명령이 아니라 콘텐츠를 찾을 때

**접근성 체크**
- 입력창은 role="combobox", 목록은 role="listbox"와 그룹(role="group")으로 두고 aria-activedescendant로 선택 항목을 알립니다.
- 포커스는 입력창에 둔 채 ↑↓로 이동하고 Enter로 실행하며, Esc나 배경 클릭으로 닫습니다.
- 한글 입력 중의 Enter는 조합 확정으로만 쓰고 명령을 실행하지 않습니다.
- 단축키와 함께 화면에 여는 버튼도 두어, 단축키를 모르는 사용자도 열 수 있게 합니다.

**핵심 코드**
- 구현 키워드: Combobox, Keyboard
- 컴포넌트: `templates/command-palette/CommandPalette.tsx`
- 사용 예: `templates/command-palette/CommandPaletteDemo.tsx`
- 내보내는 것: useCommandShortcut, CommandPalette

```tsx
export interface CommandPaletteProps {
  readonly open: boolean;
  readonly onOpenChange: (open: boolean) => void;
  readonly commands: readonly Command[];
  readonly onRun: (id: string) => void;
  readonly label?: string;
  readonly placeholder?: string;
  readonly emptyText?: (query: string) => string;
}
```

---

## hover-card — 호버 카드 (Hover Card)

> 링크에 올리면 뜨는 미리보기 카드

사람 이름이나 링크 위에 포인터를 잠시 올리면 그 대상의 요약을 카드로 보여 주는 패턴입니다. 페이지를 옮기지 않고도 누구인지, 무엇인지 미리 확인할 수 있습니다.

- 다른 이름: 미리보기 카드, 프로필 카드, 링크 미리보기, hover preview, preview card
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/hover-card

**언제 쓰나**
- 댓글의 멘션처럼 사람 이름에 짧은 프로필을 보여 줄 때
- 링크를 열기 전에 내용을 미리 보여 주면 도움이 될 때
- 알면 좋지만 몰라도 되는 부가 정보일 때

**쓰면 안 될 때**
- 카드 안에 버튼이나 입력 같은 조작 요소를 넣어야 할 때(팝오버 사용)
- 터치가 주 사용 환경일 때(호버가 없습니다)
- 작업에 꼭 필요한 정보일 때

**대안 패턴**
- 툴팁 (`tooltip` → overlay.md): 한 줄짜리 짧은 설명
- 팝오버 (`popover` → overlay.md): 클릭으로 열고 안에서 조작해야 할 때

**접근성 체크**
- 키보드 포커스로도 바로 열리고, Esc로 닫을 수 있습니다.
- 여는 지연(0.5초)으로 링크 위를 지나가기만 할 때 카드가 깜빡이지 않게 하고, 닫는 지연으로 카드 위까지 포인터를 옮길 수 있게 합니다.
- 카드는 링크가 가리키는 정보를 반복할 뿐이라 aria-hidden으로 두고, 포커스할 요소를 넣지 않습니다.
- 링크 자체가 전체 정보로 가는 길이므로, 카드를 보지 못해도 같은 정보에 도달할 수 있습니다.

**핵심 코드**
- 구현 키워드: Pointer, Keyboard
- 컴포넌트: `templates/hover-card/HoverCard.tsx`
- 사용 예: `templates/hover-card/HoverCardDemo.tsx`
- 내보내는 것: HoverCard

```tsx
export interface HoverCardProps {
  /** A focusable trigger, usually a link to the full page (e.g. a profile). */
  readonly children: ReactNode;
  /** Preview shown while hovering or focusing the trigger. Keep it non-interactive. */
  readonly content: ReactNode;
  /** Wait before opening, so passing the pointer over a link does not flash the card. */
  readonly openDelay?: number;
  /** Grace period that lets the pointer travel from the trigger into the card. */
  readonly closeDelay?: number;
}
```

---

## confirmation-dialog — 확인 다이얼로그 (Confirmation Dialog)

> 작업을 계속할지 한 번 더 묻는 창

되돌리기 어려운 작업을 실행하기 직전에 계속할지 취소할지 묻는 패턴입니다. await confirm() 한 줄로 쓸 수 있게 Promise로 감싸, 화면마다 모달 상태를 따로 관리하지 않아도 됩니다.

- 다른 이름: 확인창, 컨펌, confirm, 나가기 확인, 저장 안 하고 나가기, 삭제 확인
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/confirmation-dialog

**언제 쓰나**
- 저장하지 않은 내용을 버리고 나갈 때
- 삭제, 초기화처럼 되돌릴 수 없는 작업을 실행하기 직전에
- 결제나 발송처럼 실수하면 비용이 큰 작업일 때

**쓰면 안 될 때**
- 되돌릴 수 있는 작업일 때(되돌리기가 있는 토스트가 덜 방해됩니다)
- 자주 묻게 되어 사용자가 습관적으로 확인을 누르게 될 때
- 시스템이 먼저 알리는 긴급한 상황일 때(얼럿 다이얼로그 사용)

**대안 패턴**
- 모달 다이얼로그 (`modal-dialog` → overlay.md): 확인 외에 입력이나 설명이 더 필요한 창
- 얼럿 다이얼로그 (`alert-dialog` → overlay.md): 사용자가 아니라 시스템이 먼저 띄우는 경고
- 토스트 (`toast` → feedback.md): 먼저 실행하고 되돌리기를 제공할 때

**접근성 체크**
- 네이티브 <dialog>의 showModal()로 열어 포커스를 가두고 배경을 inert 상태로 만듭니다.
- 취소 버튼을 먼저 두고 초기 포커스를 주어, 습관적으로 Enter를 눌러도 작업이 실행되지 않습니다.
- Esc와 배경 클릭은 취소(false)로 처리합니다.
- 버튼 이름은 '확인' 대신 '나가기'처럼 실제로 일어날 동작을 씁니다.

**핵심 코드**
- 구현 키워드: Promise, dialog element
- 컴포넌트: `templates/confirmation-dialog/ConfirmationDialog.tsx`
- 사용 예: `templates/confirmation-dialog/ConfirmationDialogDemo.tsx`
- 내보내는 것: useConfirm, ConfirmationDialogProvider

---

## keyboard-shortcuts-modal — 단축키 안내 모달 (Keyboard Shortcuts Modal)

> ? 키나 버튼으로 앱의 키보드 단축키 목록을 한눈에 보여 주는 안내 모달

생산성 도구에서 지원하는 키보드 단축키를 기능별로 정리해 띄워 주는 참조 모달입니다. `<kbd>` 태그로 키 조합을 또렷하게 보여 주고 Escape로 바로 닫아 작업 흐름으로 돌아갑니다.

- 다른 이름: 단축키 치트시트, 키보드 단축키 목록, 핫키 안내, shortcuts cheat sheet, hotkey modal, 물음표 눌러서 단축키 보기
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/keyboard-shortcuts-modal

**언제 쓰나**
- 생산성 도구, 메일, 이슈 트래커처럼 키보드 단축키가 많은 웹 앱에서 전체 목록을 한눈에 안내할 때
- 물음표(?) 키나 도움말 버튼으로 현재 작업을 벗어나지 않고 단축키를 빠르게 조회하게 할 때
- macOS(⌘)와 Windows(Ctrl) 키 표기를 OS에 맞춰 정리해 보여 줄 때

**쓰면 안 될 때**
- 단축키가 1~2개뿐이라 버튼 툴팁에 바로 적어 두는 편이 간결할 때
- 외부 키보드를 거의 쓰지 않는 모바일 전용 서비스

**대안 패턴**
- 커맨드 팔레트 (`command-palette` → overlay.md): 단축키 조회뿐 아니라 명령을 바로 검색·실행할 때
- 모달 다이얼로그 (`modal-dialog` → overlay.md): 일반 안내·입력 모달이 필요할 때

**접근성 체크**
- 모달에 role="dialog", aria-modal="true", aria-label을 지정하고 Escape 키로 닫히게 합니다.
- 키 조합은 의미 있는 <kbd> 태그와 정의 목록(<dl>)으로 마크업해 스크린 리더가 기능과 키를 짝지어 읽게 합니다.
- 단축키 `?`는 입력 필드(input, textarea)에 포커스가 있을 때 가로채지 않도록 예외 처리합니다.

**핵심 코드**
- 구현 키워드: kbd, Shortcuts, Dialog
- 컴포넌트: `templates/keyboard-shortcuts-modal/KeyboardShortcutsModal.tsx`
- 사용 예: `templates/keyboard-shortcuts-modal/KeyboardShortcutsModalDemo.tsx`
- 내보내는 것: KeyboardShortcutsModal

```tsx
export interface KeyboardShortcutsModalProps {
  readonly open: boolean;
  readonly shortcuts: readonly ShortcutEntry[];
  readonly onClose: () => void;
}
```
