# 위험한 동작과 되돌리기 (risky-actions)

지우고, 나가고, 덮어쓰기 전에 지키고 되돌리게 하는 화면. 구분: 컴포넌트. 항목 7개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `type-to-confirm` 입력해서 확인: 지울 대상의 이름을 입력해야 켜지는 삭제 버튼
- `trash` 휴지통: 지운 항목을 정해진 기간 동안 되살릴 수 있는 곳
- `autosave-indicator` 자동 저장 표시: 저장 버튼 대신 저장 상태를 한 줄로 알려 주기
- `unsaved-changes` 저장하지 않은 변경 경고: 바꾼 내용이 있을 때만 나가기 전에 묻기
- `bulk-actions` 일괄 작업: 고른 개수를 보여 주며 여러 항목을 한 번에 처리
- `version-history` 버전 기록: 예전 버전을 미리 보고 새 버전으로 되돌리기
- `edit-conflict` 동시 편집 충돌 해결: 다른 사람이 먼저 저장했을 때 겹친 칸만 골라 합치기

---
## type-to-confirm — 입력해서 확인 (Type to Confirm)

> 지울 대상의 이름을 입력해야 켜지는 삭제 버튼

되돌릴 수 없는 삭제 앞에서 함께 사라지는 것을 보여 주고, 지울 대상의 이름을 그대로 입력해야 버튼이 켜지게 하는 확인입니다. 습관처럼 누르는 확인 버튼보다 한 번 더 읽고 생각하게 만듭니다.

- 다른 이름: 이름 입력 확인, 삭제 확인 입력, type to delete, confirm by typing
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/type-to-confirm

**언제 쓰나**
- 되돌릴 수 없는 삭제
- 다른 사람에게도 영향이 가는 삭제
- 비슷한 이름의 대상을 헷갈릴 수 있을 때

**쓰면 안 될 때**
- 휴지통으로 옮기는 정도의 되돌릴 수 있는 삭제(휴지통 사용)
- 자주 하는 가벼운 동작
- 입력할 이름이 너무 길거나 외우기 어려울 때

**대안 패턴**
- 확인 다이얼로그 (`confirmation-dialog` → overlay.md): 가벼운 확인 한 번으로 충분할 때
- 길게 눌러 확인 (`hold-to-confirm` → button.md): 길게 눌러 확인할 때
- 회원 탈퇴 (`account-deletion` → auth.md): 계정 전체를 지울 때

**접근성 체크**
- role="alertdialog"로 제목과 사라지는 항목 목록을 이름과 설명으로 이어 둡니다.
- 입력이 맞기 전에는 버튼이 disabled입니다.
- 자동 완성과 맞춤법 검사를 꺼 입력이 바뀌지 않게 합니다.

**핵심 코드**
- 구현 키워드: alertdialog, disabled, autocomplete=off
- 컴포넌트: `templates/type-to-confirm/TypeToConfirm.tsx`
- 사용 예: `templates/type-to-confirm/TypeToConfirmDemo.tsx`
- 내보내는 것: TypeToConfirm

```tsx
export interface TypeToConfirmProps {
  /** The exact text to type, usually the name of what is being deleted. */
  readonly target: string;
  /** What goes away with it, one line each. */
  readonly consequences: readonly string[];
  readonly onConfirm: () => void;
  readonly labels?: {
    readonly title: string;
    readonly prompt: (target: string) => string;
    readonly confirm: string;
  };
}
```

---

## trash — 휴지통 (Trash)

> 지운 항목을 정해진 기간 동안 되살릴 수 있는 곳

지운 항목을 바로 없애지 않고 정해진 기간 동안 모아 두는 목록입니다. 항목마다 영구 삭제까지 남은 날을 적고 곧 사라질 항목은 색으로 함께 알리며, 복원 한 번으로 원래 자리로 돌려놓습니다.

- 다른 이름: 휴지통 복원, 최근 삭제한 항목, recycle bin, recently deleted, soft delete
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/trash

**언제 쓰나**
- 삭제를 묻지 않고 바로 처리하고 싶을 때
- 실수로 지운 것을 나중에 찾을 수 있게 할 때
- 보관 기간이 정해진 데이터

**쓰면 안 될 때**
- 개인정보처럼 바로 지워야 하는 데이터
- 임시 파일처럼 되살릴 일이 없는 항목
- 남은 기간을 알리지 않고 조용히 비울 때

**대안 패턴**
- 되돌리기 (`undo` → feedback.md): 지운 직전에만 되돌릴 때
- 입력해서 확인 (`type-to-confirm` → risky-actions.md): 되돌릴 수 없는 삭제를 확인할 때

**접근성 체크**
- 복원 버튼 이름에 항목 이름을 넣어 어느 줄인지 읽어 줍니다.
- 남은 날은 색과 함께 글자로 적습니다.
- 복원 결과는 role="status"로 읽어 줍니다.

**핵심 코드**
- 구현 키워드: soft delete, role=status
- 컴포넌트: `templates/trash/Trash.tsx`
- 사용 예: `templates/trash/TrashDemo.tsx`
- 내보내는 것: Trash

```tsx
export interface TrashProps {
  readonly items: readonly TrashItem[];
  readonly onRestore: (id: string) => void;
  readonly labels?: {
    readonly title: string;
    readonly note: string;
    readonly empty: string;
    readonly daysLeft: (days: number) => string;
    readonly restore: string;
    readonly restoreName: (name: string) => string;
  };
}
```

---

## autosave-indicator — 자동 저장 표시 (Autosave Indicator)

> 저장 버튼 대신 저장 상태를 한 줄로 알려 주기

편집기 옆에 지금 내용이 저장됐는지 한 줄로 보여 주는 표시입니다. 입력하면 저장 중, 끝나면 방금 저장됨으로 바뀌고, 연결이 끊기면 이 기기에만 저장했다고 알려 나가도 되는지 고민하지 않게 합니다.

- 다른 이름: 저장 상태 표시, 저장됨 표시, autosave status, saving indicator
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/autosave-indicator

**언제 쓰나**
- 입력하는 대로 저장하는 편집기
- 저장 버튼을 없애고 싶을 때
- 연결이 자주 끊길 수 있을 때

**쓰면 안 될 때**
- 제출해야 반영되는 폼
- 저장이 오래 걸려 진행률이 필요할 때(진행 바 사용)
- 저장 실패를 이 한 줄로만 알릴 때

**대안 패턴**
- 저장하지 않은 변경 경고 (`unsaved-changes` → risky-actions.md): 자동 저장이 없어 나가기 전에 물어야 할 때
- 토스트 (`toast` → feedback.md): 저장 결과를 잠깐 알릴 때

**접근성 체크**
- role="status"라 상태가 바뀔 때 조용히 읽어 줍니다.
- 점의 색과 함께 글자로 상태를 적습니다.
- 움직임 줄이기 설정에서는 깜빡임을 멈춥니다.

**핵심 코드**
- 구현 키워드: role=status, debounce, offline
- 컴포넌트: `templates/autosave-indicator/AutosaveIndicator.tsx`
- 사용 예: `templates/autosave-indicator/AutosaveIndicatorDemo.tsx`
- 내보내는 것: AutosaveIndicator

```tsx
export interface AutosaveIndicatorProps {
  readonly status: AutosaveStatus;
  readonly labels?: {
    readonly idle: string;
    readonly saving: string;
    readonly saved: string;
    readonly offline: string;
  };
}
```

---

## unsaved-changes — 저장하지 않은 변경 경고 (Unsaved Changes Warning)

> 바꾼 내용이 있을 때만 나가기 전에 묻기

바꾼 내용을 저장하지 않고 화면을 떠나려 할 때만 묻는 확인 창입니다. 저장하고 나가기, 저장하지 않고 나가기, 계속 편집 세 가지를 결과가 드러나는 이름으로 두고, 바꾼 것이 없으면 묻지 않고 바로 나갑니다.

- 다른 이름: 나가기 경고, 변경 사항 저장 확인, unsaved changes dialog, leave page warning, 저장 안 하고 나가면 경고, 작성 중에 페이지를 나갈 때 물어보기
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/unsaved-changes

**언제 쓰나**
- 자동 저장이 없는 편집 화면
- 입력한 내용이 많아 잃으면 아까울 때
- 뒤로 가기로 쉽게 떠날 수 있을 때

**쓰면 안 될 때**
- 자동 저장이 되는 화면(자동 저장 표시 사용)
- 바꾼 것이 없는데도 매번 물을 때
- 예, 아니요처럼 결과가 드러나지 않는 버튼

**대안 패턴**
- 자동 저장 표시 (`autosave-indicator` → risky-actions.md): 저장을 자동으로 처리할 때
- 확인 다이얼로그 (`confirmation-dialog` → overlay.md): 일반적인 확인 창

**접근성 체크**
- role="alertdialog"와 aria-modal로 열리고 제목과 본문을 이어 둡니다.
- 가장 안전한 계속 편집에 처음 포커스를 둡니다.
- Esc를 누르면 계속 편집으로 닫힙니다.

**핵심 코드**
- 구현 키워드: alertdialog, beforeunload, focus
- 컴포넌트: `templates/unsaved-changes/UnsavedChangesDialog.tsx`
- 사용 예: `templates/unsaved-changes/UnsavedChangesDialogDemo.tsx`
- 내보내는 것: UnsavedChangesDialog

```tsx
export interface UnsavedChangesDialogProps {
  readonly open: boolean;
  readonly onSave: () => void;
  readonly onDiscard: () => void;
  readonly onCancel: () => void;
  readonly labels?: {
    readonly title: string;
    readonly body: string;
    readonly save: string;
    readonly discard: string;
    readonly cancel: string;
  };
}
```

---

## bulk-actions — 일괄 작업 (Bulk Actions)

> 고른 개수를 보여 주며 여러 항목을 한 번에 처리

목록에서 항목을 고르면 몇 개를 골랐는지와 함께 작업 막대가 나타나는 패턴입니다. 삭제처럼 큰 작업도 처리한 개수를 알려 주고 되돌리기를 바로 옆에 둬, 묻지 않고 처리할 수 있습니다.

- 다른 이름: 여러 개 선택, 선택 항목 삭제, batch actions, multi-select toolbar
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/bulk-actions

**언제 쓰나**
- 메일, 파일처럼 같은 작업을 여러 항목에 할 때
- 고른 개수가 결과를 좌우할 때
- 처리 뒤 되돌릴 수 있을 때

**쓰면 안 될 때**
- 항목 하나씩만 다루는 목록
- 되돌릴 수 없는 대량 삭제를 확인 없이 할 때
- 고른 상태가 화면 밖으로 사라져 보이지 않을 때

**대안 패턴**
- 되돌리기 (`undo` → feedback.md): 처리 직후 되돌릴 때
- 스와이프 삭제 (`swipe-to-delete` → gesture.md): 항목 하나를 밀어서 지울 때
- 체크박스 (`checkbox` → selection.md): 고르는 칸의 기본 형태

**접근성 체크**
- 작업 막대는 role="toolbar"이고 고른 개수를 aria-live로 읽어 줍니다.
- 고른 항목이 없으면 막대를 숨겨 쓸 수 없는 버튼을 두지 않습니다.
- 처리 결과와 되돌리기 버튼은 role="status" 안에 둡니다.

**핵심 코드**
- 구현 키워드: toolbar, checkbox, aria-live
- 컴포넌트: `templates/bulk-actions/BulkActions.tsx`
- 사용 예: `templates/bulk-actions/BulkActionsDemo.tsx`
- 내보내는 것: BulkActions

```tsx
export interface BulkActionsProps {
  readonly items: readonly BulkItem[];
  readonly selected: ReadonlySet<string>;
  readonly onSelectedChange: (selected: ReadonlySet<string>) => void;
  /** Called with the chosen action and the selected ids. */
  readonly onAction: (action: "archive" | "delete", ids: readonly string[]) => void;
  readonly labels?: {
    readonly count: (count: number) => string;
    readonly archive: string;
    readonly delete: string;
    readonly clear: string;
    readonly toolbar: string;
  };
}
```

---

## version-history — 버전 기록 (Version History)

> 예전 버전을 미리 보고 새 버전으로 되돌리기

저장된 버전을 최신순으로 누가 무엇을 바꿨는지와 함께 보여 주는 목록입니다. 예전 버전을 고르면 내용을 미리 보고, 되돌리면 그 내용을 새 버전으로 맨 위에 쌓아 지금 내용도 기록에 남깁니다.

- 다른 이름: 이전 버전, 변경 기록, revision history, restore version
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/version-history

**언제 쓰나**
- 여러 사람이 함께 고치는 문서
- 실수로 지운 내용을 되찾아야 할 때
- 누가 언제 바꿨는지 알아야 할 때

**쓰면 안 될 때**
- 직전 동작 하나만 되돌리면 될 때(되돌리기 사용)
- 되돌리면 이후 버전을 지워 버릴 때
- 버전마다 무엇이 바뀌었는지 적지 않을 때

**대안 패턴**
- 되돌리기 (`undo` → feedback.md): 직전 동작만 되돌릴 때
- 타임라인 (`timeline` → list-table.md): 시간 순서의 기록을 보여 줄 때

**접근성 체크**
- 버전 목록은 fieldset과 legend로 묶은 라디오 버튼입니다.
- 지금 버전은 배지 글자로 표시합니다.
- 되돌린 결과는 role="status"로 읽어 줍니다.

**핵심 코드**
- 구현 키워드: radio, fieldset, role=status
- 컴포넌트: `templates/version-history/VersionHistory.tsx`
- 사용 예: `templates/version-history/VersionHistoryDemo.tsx`
- 내보내는 것: VersionHistory

```tsx
export interface VersionHistoryProps {
  /** Newest first; the first one is the current version. */
  readonly versions: readonly Version[];
  readonly value: string;
  readonly onSelect: (id: string) => void;
  readonly onRestore: (id: string) => void;
  readonly labels?: {
    readonly title: string;
    readonly current: string;
    readonly restore: string;
    readonly note: string;
  };
}
```

---

## edit-conflict — 동시 편집 충돌 해결 (Edit Conflict Resolution)

> 다른 사람이 먼저 저장했을 때 겹친 칸만 골라 합치기

동시 편집 충돌 해결은 내가 수정하는 사이 다른 사람이 같은 항목을 저장했을 때 내 입력을 버리지 않고 합치는 화면입니다. 한쪽만 바꾼 칸은 자동으로 합치고, 둘 다 다르게 바꾼 칸만 두 값을 나란히 보여 주며 어느 쪽을 남길지 고르게 합니다.

- 다른 이름: 편집 충돌, 저장 충돌, 동시 수정, 버전 충돌, edit conflict, merge conflict, concurrent editing
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/edit-conflict

**언제 쓰나**
- 여러 사람이 같은 상품·문서·설정을 폼으로 수정할 때
- 실시간 동시 편집 없이 저장 시점에 변경을 합칠 때
- 덮어쓰면 다른 사람의 수정이 조용히 사라질 수 있을 때

**쓰면 안 될 때**
- 한 사람만 수정하는 항목일 때
- 글자 단위로 실시간 동시 편집을 지원할 때(커서 공유)
- 충돌이 드물고 마지막 저장이 이겨도 되는 값일 때

**대안 패턴**
- 버전 기록 (`version-history` → risky-actions.md): 저장 후 이전 버전으로 되돌리게 할 때
- 변경 비교 뷰 (`diff-viewer` → list-table.md): 바뀐 부분을 줄 단위로 비교할 때

**접근성 체크**
- 충돌 안내는 저장 버튼 근처에 두고 글자로 누가 먼저 저장했는지 알립니다.
- 겹친 칸마다 fieldset·legend로 묶은 라디오 두 개로 내 수정과 상대 수정을 고르게 합니다.
- 모든 칸을 고르기 전에는 저장 버튼을 비활성화합니다.
- 저장 결과는 role="status"로 알립니다.

**핵심 코드**
- 구현 키워드: Collaboration, Data safety
- 컴포넌트: `templates/edit-conflict/EditConflict.tsx`
- 사용 예: `templates/edit-conflict/EditConflictDemo.tsx`
- 내보내는 것: splitChanges, EditConflict

```tsx
export interface EditConflictProps {
  readonly fields: readonly ConflictField[];
  /** The version this person started editing from. */
  readonly base: Values;
  /** Values already typed when the form opens; defaults to `base`. */
  readonly initialDraft?: Values;
  /** What someone else saved in the meantime. */
  readonly theirs: Values;
  readonly theirAuthor: string;
  readonly theirVersion: number;
  readonly labels: EditConflictLabels;
  readonly onSave?: (values: Values) => void;
}
```
