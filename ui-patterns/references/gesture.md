# 제스처 (gesture)

손가락으로 밀고 누르는 동작. 구분: 컴포넌트. 항목 13개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `swipe-to-delete` 스와이프 삭제: 행을 옆으로 밀어 지우기
- `drag-and-drop` 드래그 앤 드롭: 항목을 끌어 다른 곳에 놓기
- `pull-to-refresh` 당겨서 새로고침: 목록 상단을 아래로 당겨 최신 항목을 요청
- `long-press` 길게 누르기: 꾹 눌러 숨은 메뉴 열기
- `swipe-to-dismiss` 끌어서 닫기: 시트를 아래로 끌어 닫기
- `pinch-to-zoom` 핀치 줌: 두 손가락으로 확대하기
- `swipe-navigation` 스와이프 이동: 옆으로 밀어 다음 화면으로
- `double-tap` 두 번 눌러 좋아요: 사진을 두 번 눌러 좋아요
- `tap` 탭 제스처: 한 번 눌러 열거나 고르기
- `edge-swipe` 가장자리 스와이프: 가장자리에서 밀어 메뉴 열기
- `momentum-scrolling` 관성 스크롤: 손을 떼도 이어지다 멈추는 스크롤
- `slide-to-unlock` 밀어서 잠금 해제: 끝까지 밀어야 실행되는 확인
- `scroll-bounce` 스크롤 바운스백: 끝에서 늘어났다 돌아오는 스크롤

---
## swipe-to-delete — 스와이프 삭제 (Swipe to Delete)

> 행을 옆으로 밀어 지우기

목록의 행을 왼쪽으로 밀면 뒤에 있던 삭제 버튼이 드러나고, 끝까지 길게 밀면 바로 지워지는 패턴입니다. 지운 직후 되돌리기를 보여 실수로 민 경우를 바로잡을 수 있게 합니다.

- 다른 이름: 밀어서 삭제, 옆으로 밀기, swipe action, swipe to remove
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/swipe-to-delete

**언제 쓰나**
- 메일, 할 일처럼 항목을 자주 정리하는 모바일 목록
- 행마다 삭제 버튼을 늘 보여 주기엔 자리가 좁을 때
- 되돌리기를 함께 제공할 수 있을 때

**쓰면 안 될 때**
- 되돌릴 수 없는 삭제(확인 대화상자 사용)
- 마우스 중심의 데스크톱 표(행 끝의 버튼이나 선택 후 일괄 삭제)
- 행 안에 가로로 스크롤되는 내용이 있을 때

**대안 패턴**
- 되돌리기 (`undo` → feedback.md): 지운 뒤 바로 되돌릴 기회를 줄 때
- 확인 다이얼로그 (`confirmation-dialog` → overlay.md): 되돌릴 수 없는 삭제일 때

**접근성 체크**
- 삭제 버튼은 실제 button이라 Tab으로 가면 행이 밀리며 드러나 제스처 없이도 지울 수 있습니다.
- 버튼 이름에 항목 이름을 넣어(회의록 정리 삭제) 화면 읽기 프로그램에서 무엇을 지우는지 알 수 있습니다.
- 지운 결과와 되돌리기는 role=status로 알립니다.
- touch-action: pan-y로 세로 스크롤은 그대로 둡니다.

**핵심 코드**
- 구현 키워드: Pointer Events, Undo
- 컴포넌트: `templates/swipe-to-delete/SwipeToDelete.tsx`
- 사용 예: `templates/swipe-to-delete/SwipeToDeleteDemo.tsx`
- 내보내는 것: SwipeToDelete

```tsx
export interface SwipeToDeleteProps {
  readonly children: ReactNode;
  readonly onDelete: () => void;
  /** Name of the delete button, e.g. "회의록 삭제". */
  readonly deleteLabel: string;
  readonly actionText?: string;
}
```

---

## drag-and-drop — 드래그 앤 드롭 (Drag and Drop)

> 항목을 끌어 다른 곳에 놓기

카드를 끌어 다른 칸에 놓아 상태를 바꾸는 패턴입니다. 끄는 동안 놓을 수 있는 칸을 강조하고, 같은 일을 하는 옮기기 버튼을 카드마다 둬 끌기가 유일한 방법이 되지 않게 합니다.

- 다른 이름: 끌어서 놓기, 칸반, 드래그, DnD
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/drag-and-drop

**언제 쓰나**
- 칸반 보드처럼 상태를 칸으로 나눠 보여 줄 때
- 파일을 폴더나 업로드 영역으로 옮길 때
- 공간적인 위치가 의미를 가질 때

**쓰면 안 될 때**
- 순서만 바꿀 때(순서 바꾸기 목록 사용)
- 옮길 곳이 많아 끄는 거리가 길 때(옮기기 메뉴 사용)
- 터치 화면에서 스크롤과 자주 겹칠 때

**대안 패턴**
- 순서 바꾸기 목록 (`sortable-list` → list-table.md): 같은 목록 안에서 순서만 바꿀 때
- 파일 업로드 (`file-upload` → special-input.md): 파일을 끌어다 놓을 때

**접근성 체크**
- 카드마다 옮기기 버튼이 있어 키보드와 스위치 사용자도 같은 일을 할 수 있습니다(WCAG 2.5.7).
- 옮긴 결과(디자인 검토 → 완료)는 role=status로 읽어 줍니다.
- 놓을 칸은 이름이 있는 section이라 위치를 구분할 수 있습니다.
- 강조는 색과 점선 테두리 두 가지로 보여 줍니다.

**핵심 코드**
- 구현 키워드: HTML Drag and Drop, WCAG 2.5.7
- 컴포넌트: `templates/drag-and-drop/DragAndDrop.tsx`
- 사용 예: `templates/drag-and-drop/DragAndDropDemo.tsx`
- 내보내는 것: DropZone, DraggableItem

```tsx
export interface DropZoneProps {
  readonly label: string;
  readonly onDropItem: (id: string) => void;
  readonly children?: ReactNode;
}

export interface DraggableItemProps {
  readonly id: string;
  readonly children: ReactNode;
  /** Button that does the same as dropping, for keyboard and switch users. */
  readonly moveLabel: string;
  readonly onMove: () => void;
}
```

---

## pull-to-refresh — 당겨서 새로고침 (Pull to Refresh)

> 목록 상단을 아래로 당겨 최신 항목을 요청

스크롤 영역이 맨 위에 있을 때 아래로 당겼다가 놓으면 데이터를 다시 불러옵니다. 새로고침 버튼도 같은 요청을 실행할 수 있습니다.

- 다른 이름: Pull-to-refresh, 새로 고침, 당기기, 목록을 아래로 당겨 새로고침, 화면을 끌어내려 다시 불러오기
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/pull-to-refresh
- 이름의 유래: 당겨서(pull) 새로고침(refresh)한다는 이름 그대로예요. 2009년 로렌 브릭터(Loren Brichter)가 트위터 앱 Tweetie 2에 처음 넣은 동작으로 알려져 있어요.

**언제 쓰나**
- 최신 항목이 위에 쌓이는 뉴스나 알림 목록에서 수동으로 갱신할 때

**쓰면 안 될 때**
- 이미 내려간 스크롤 위치를 유지해야 하거나 새로고침 동작이 다른 제스처와 충돌할 때

**대안 패턴**
- 스피너 (`spinner` → loading.md): 제스처 없이 요청의 대기 상태만 알릴 때

**접근성 체크**
- 새로고침 버튼으로 터치 제스처 없이 같은 작업을 실행합니다.
- 진행과 실패를 라이브 영역에서 알려 줍니다.

**핵심 코드**
- 컴포넌트: `templates/pull-to-refresh/PullToRefresh.tsx`
- 사용 예: `templates/pull-to-refresh/PullToRefreshDemo.tsx`
- 내보내는 것: PullToRefresh

---

## long-press — 길게 누르기 (Long Press)

> 꾹 눌러 숨은 메뉴 열기

항목을 0.5초쯤 누르고 있으면 답장, 복사 같은 숨은 동작이 열리는 패턴입니다. 누르는 동안 살짝 줄어들어 반응 중임을 보여 주고, 손가락이 움직이면 취소해 스크롤과 헷갈리지 않게 합니다.

- 다른 이름: 꾹 누르기, 롱 프레스, press and hold, context menu
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/long-press

**언제 쓰나**
- 메시지, 사진처럼 탭은 열기이고 부가 동작이 따로 있을 때
- 자주 쓰지 않는 동작을 화면에서 숨길 때
- 데스크톱의 오른쪽 클릭 메뉴에 해당하는 것이 필요할 때

**쓰면 안 될 때**
- 주요 동작(눈에 보이는 버튼으로 두기)
- 길게 누를 수 있다는 걸 알릴 방법이 없을 때
- 누르고 끄는 다른 제스처와 같은 곳에 둘 때

**대안 패턴**
- 드롭다운 메뉴 (`dropdown-menu` → overlay.md): 숨은 동작을 버튼으로 열 때
- 컨텍스트 메뉴 (`context-menu` → overlay.md): 오른쪽 클릭과 함께 쓸 때

**접근성 체크**
- 오른쪽 클릭, Shift+F10, 메뉴 키로도 같은 메뉴가 열립니다.
- 버튼 이름에 길게 눌러 더 보기를 넣어 숨은 동작이 있음을 알립니다.
- 메뉴가 열리면 첫 항목으로 포커스가 가고 Esc로 닫힙니다.
- 8px 넘게 움직이면 취소되어 스크롤 중에 잘못 열리지 않습니다.

**핵심 코드**
- 구현 키워드: Pointer Events, aria-haspopup
- 컴포넌트: `templates/long-press/LongPress.tsx`
- 사용 예: `templates/long-press/LongPressDemo.tsx`
- 내보내는 것: LongPress

```tsx
export interface LongPressProps {
  readonly children: ReactNode;
  /** Called after holding still for `delayMs`, on right-click, or on Shift+F10 / the Menu key. */
  readonly onLongPress: () => void;
  readonly onPress?: () => void;
  readonly delayMs?: number;
  /** Accessible name; mention the hidden actions, e.g. "메시지, 길게 눌러 반응 달기". */
  readonly label: string;
}
```

---

## swipe-to-dismiss — 끌어서 닫기 (Swipe to Dismiss)

> 시트를 아래로 끌어 닫기

바텀 시트의 손잡이를 아래로 끌면 시트가 손가락을 따라 내려가고, 일정 거리를 넘기면 닫히는 패턴입니다. 덜 끌고 놓으면 원래 자리로 돌아가 실수로 닫히지 않습니다.

- 다른 이름: 아래로 밀어 닫기, 시트 닫기, drag to dismiss, pull down to close
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/swipe-to-dismiss

**언제 쓰나**
- 공유, 옵션처럼 잠깐 띄우는 모바일 시트
- 한 손으로 닫기 쉬워야 할 때
- 닫아도 잃는 내용이 없을 때

**쓰면 안 될 때**
- 작성 중인 내용이 있는 시트(닫기 전에 확인)
- 시트 안에 세로 스크롤 목록이 길 때(손잡이에만 제스처)
- 데스크톱 대화상자

**대안 패턴**
- 바텀시트 (`bottom-sheet` → overlay.md): 시트 자체의 구조와 높이
- 모달 다이얼로그 (`modal-dialog` → overlay.md): 데스크톱이나 확인이 필요할 때

**접근성 체크**
- 닫기 버튼과 Esc로도 닫을 수 있어 끌기가 유일한 방법이 아닙니다.
- 닫히면 시트를 연 버튼으로 포커스를 돌려줍니다.
- 끄는 영역은 손잡이로 한정해 시트 안의 스크롤을 막지 않습니다.
- 동작 줄이기 설정에서는 되돌아가는 애니메이션을 끕니다.

**핵심 코드**
- 구현 키워드: Pointer Events, Reduced motion
- 컴포넌트: `templates/swipe-to-dismiss/SwipeToDismiss.tsx`
- 사용 예: `templates/swipe-to-dismiss/SwipeToDismissDemo.tsx`
- 내보내는 것: SwipeToDismiss

```tsx
export interface SwipeToDismissProps {
  readonly title: string;
  readonly children: ReactNode;
  readonly onDismiss: () => void;
  readonly closeLabel?: string;
  /** Drag distance (px) that closes the sheet. */
  readonly threshold?: number;
}
```

---

## pinch-to-zoom — 핀치 줌 (Pinch to Zoom)

> 두 손가락으로 확대하기

지도나 사진을 두 손가락으로 벌려 확대하고 오므려 축소하는 패턴입니다. 확대 배율을 글자로 보여 주고, 같은 일을 하는 확대, 축소, 원래 크기 버튼을 함께 둡니다.

- 다른 이름: 두 손가락 확대, 확대 축소, zoom, pinch
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/pinch-to-zoom

**언제 쓰나**
- 지도, 사진, 도면처럼 세부를 봐야 하는 이미지
- 작은 화면에서 전체와 부분을 오가야 할 때
- 트랙패드나 Ctrl+휠 확대도 함께 지원할 때

**쓰면 안 될 때**
- 페이지 전체 확대(브라우저 확대를 막지 않기)
- 글 본문(글자 크기 설정 사용)
- 확대해도 더 볼 것이 없는 작은 이미지

**대안 패턴**
- 라이트박스 (`lightbox` → card-gallery.md): 사진을 크게 띄워 볼 때
- 이미지 갤러리 (`image-gallery` → card-gallery.md): 여러 장을 넘겨 볼 때

**접근성 체크**
- 확대, 축소, 원래 크기 버튼이 있어 두 손가락 없이도 쓸 수 있습니다(WCAG 2.5.1).
- 배율은 aria-live로 알리고 그림 이름에도 넣습니다.
- user-scalable=no 같은 페이지 확대 차단은 하지 않습니다.
- touch-action: none은 그림 영역에만 둡니다.

**핵심 코드**
- 구현 키워드: Pointer Events, WCAG 2.5.1
- 컴포넌트: `templates/pinch-to-zoom/PinchToZoom.tsx`
- 사용 예: `templates/pinch-to-zoom/PinchToZoomDemo.tsx`
- 내보내는 것: PinchToZoom

```tsx
export interface PinchToZoomProps {
  readonly children: ReactNode;
  readonly label: string;
  readonly min?: number;
  readonly max?: number;
  readonly zoomInLabel?: string;
  readonly zoomOutLabel?: string;
  readonly resetLabel?: string;
}
```

---

## swipe-navigation — 스와이프 이동 (Swipe Navigation)

> 옆으로 밀어 다음 화면으로

같은 종류의 화면을 옆으로 밀어 넘기는 패턴입니다. CSS scroll snap으로 한 화면씩 딱 맞춰 멈추고, 지금 화면의 제목과 이전, 다음 버튼을 위에 둡니다.

- 다른 이름: 옆으로 넘기기, 페이지 넘기기, swipe pages, paging
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/swipe-navigation

**언제 쓰나**
- 날짜별 날씨, 사진처럼 같은 형식의 화면을 차례로 볼 때
- 화면 수가 적고 순서가 있을 때
- 모바일에서 한 손으로 넘길 때

**쓰면 안 될 때**
- 성격이 다른 화면 사이 이동(탭이나 하단 탭 바 사용)
- 가로로 밀리는 다른 요소가 화면 안에 있을 때
- 화면이 많아 원하는 곳까지 오래 넘겨야 할 때

**대안 패턴**
- 탭 (`tabs` → disclosure.md): 성격이 다른 화면을 오갈 때
- 캐러셀 (`carousel` → card-gallery.md): 여러 카드를 한 줄로 넘길 때

**접근성 체크**
- 이전, 다음 버튼으로 같은 이동을 할 수 있습니다.
- 지금 화면의 제목이 aria-live로 바뀌어 위치를 알립니다.
- 보이지 않는 화면은 inert라 Tab이 넘어가지 않습니다.
- scroll-snap은 브라우저 기능이라 키보드 스크롤도 화면 단위로 멈춥니다.

**핵심 코드**
- 구현 키워드: Scroll snap, inert
- 컴포넌트: `templates/swipe-navigation/SwipeNavigation.tsx`
- 사용 예: `templates/swipe-navigation/SwipeNavigationDemo.tsx`
- 내보내는 것: SwipeNavigation

```tsx
export interface SwipeNavigationProps {
  readonly label: string;
  readonly pages: readonly SwipePage[];
  readonly prevLabel?: string;
  readonly nextLabel?: string;
}
```

---

## double-tap — 두 번 눌러 좋아요 (Double Tap)

> 사진을 두 번 눌러 좋아요

사진을 빠르게 두 번 누르면 하트가 잠깐 커졌다 사라지며 좋아요가 되는 패턴입니다. 두 번 눌러서는 좋아요만 되고 취소는 되지 않으며, 옆의 좋아요 버튼으로 켜고 끌 수 있습니다.

- 다른 이름: 더블 탭, 두 번 탭, double tap to like, 하트
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/double-tap

**언제 쓰나**
- 사진 중심 피드에서 반응을 빠르게 남길 때
- 같은 동작을 하는 버튼이 화면에 보일 때
- 실수로 눌러도 문제가 없는 가벼운 반응

**쓰면 안 될 때**
- 두 번 눌러 확대하는 화면(제스처가 겹침)
- 구매나 삭제처럼 결과가 큰 동작
- 버튼 없이 제스처만 있을 때

**대안 패턴**
- 좋아요 버튼: 눈에 보이는 버튼으로 반응할 때
- 반응 고르기: 여러 감정 중에서 고를 때

**접근성 체크**
- 좋아요 버튼은 aria-pressed로 상태를 알리고 키보드로 켜고 끌 수 있습니다.
- 하트 효과는 장식이라 aria-hidden입니다.
- touch-manipulation으로 브라우저의 두 번 눌러 확대를 막고 지연을 없앱니다.
- 동작 줄이기 설정에서는 하트가 커지는 효과를 끕니다.

**핵심 코드**
- 구현 키워드: aria-pressed, Reduced motion
- 컴포넌트: `templates/double-tap/DoubleTap.tsx`
- 사용 예: `templates/double-tap/DoubleTapDemo.tsx`
- 내보내는 것: DoubleTap

```tsx
export interface DoubleTapProps {
  readonly children: ReactNode;
  readonly liked: boolean;
  readonly onLike: () => void;
  /** Image description. */
  readonly label: string;
}
```

---

## tap — 탭 제스처 (Tap)

> 한 번 눌러 열거나 고르기

가장 기본적인 제스처인 한 번 누르기입니다. 보이는 아이콘은 작아도 누르는 영역은 44×44px 이상으로 잡고, 누르는 순간 바로 배경이 바뀌어 눌렸다는 것을 알 수 있게 합니다.

- 다른 이름: 터치, 누르기, 터치 영역, tap target, hit area
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/tap

**언제 쓰나**
- 닫기, 더 보기처럼 아이콘만 있는 작은 버튼
- 목록의 행 전체를 눌러 열 때
- 손가락으로 쓰는 모든 화면

**쓰면 안 될 때**
- 누르는 영역끼리 겹칠 만큼 촘촘할 때(간격부터 확보)
- 누르기만으로 되돌릴 수 없는 결과가 날 때(확인 단계 두기)
- 마우스 오버로만 보이는 동작

**대안 패턴**
- 아이콘 버튼 (`icon-button` → button.md): 아이콘만 있는 버튼의 이름과 모양
- 길게 누르기 (`long-press` → gesture.md): 부가 동작을 따로 둘 때

**접근성 체크**
- 누르는 영역은 최소 44×44px로 WCAG 2.5.8(24px)과 플랫폼 기준을 넘깁니다.
- 아이콘만 있는 버튼에는 aria-label로 이름을 붙입니다.
- touch-manipulation으로 누른 뒤의 지연을 없앱니다.
- 누른 상태는 색으로 바로 보여 줍니다.

**핵심 코드**
- 구현 키워드: WCAG 2.5.8, touch-action
- 컴포넌트: `templates/tap/TapTarget.tsx`
- 사용 예: `templates/tap/TapTargetDemo.tsx`
- 내보내는 것: TapTarget

```tsx
export interface TapTargetProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  readonly children: ReactNode;
  /** Show the real hit area (for design reviews). */
  readonly showArea?: boolean;
}
```

---

## edge-swipe — 가장자리 스와이프 (Edge Swipe)

> 가장자리에서 밀어 메뉴 열기

화면 왼쪽 가장자리에서 시작해 오른쪽으로 밀면 메뉴가 손가락을 따라 나오는 패턴입니다. 가장자리 24px 안에서 시작한 끌기만 받아 화면 안의 다른 가로 스크롤과 겹치지 않게 합니다.

- 다른 이름: 가장자리에서 밀기, 뒤로 스와이프, edge gesture, drawer swipe
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/edge-swipe

**언제 쓰나**
- 메일, 메신저처럼 서랍 메뉴가 있는 모바일 앱
- 메뉴 버튼과 함께 빠른 길로 제공할 때
- 화면 가운데에 가로 제스처가 없을 때

**쓰면 안 될 때**
- 운영체제의 뒤로 가기 제스처와 겹치는 곳(iOS 왼쪽 가장자리)
- 메뉴 버튼 없이 제스처만 있을 때
- 데스크톱

**대안 패턴**
- 드로어 (`drawer` → overlay.md): 메뉴 버튼으로 여는 서랍
- 스와이프 이동 (`swipe-navigation` → gesture.md): 같은 종류의 화면을 넘길 때

**접근성 체크**
- 메뉴 버튼은 aria-expanded로 열림 상태를 알립니다.
- 열린 메뉴는 Esc나 바깥을 눌러 닫을 수 있습니다.
- 닫혀 있을 때 메뉴는 hidden이라 Tab이 들어가지 않습니다.
- 지금 편지함은 aria-current로 표시합니다.

**핵심 코드**
- 구현 키워드: Pointer Events, aria-expanded
- 컴포넌트: `templates/edge-swipe/EdgeSwipe.tsx`
- 사용 예: `templates/edge-swipe/EdgeSwipeDemo.tsx`
- 내보내는 것: EdgeSwipe

```tsx
export interface EdgeSwipeProps {
  readonly children: ReactNode;
  /** Panel revealed by swiping in from the left edge. */
  readonly panel: ReactNode;
  readonly open: boolean;
  readonly onOpenChange: (open: boolean) => void;
  readonly panelLabel: string;
  readonly width?: number;
}
```

---

## momentum-scrolling — 관성 스크롤 (Momentum Scrolling)

> 손을 떼도 이어지다 멈추는 스크롤

빠르게 밀고 손을 떼면 그 속도로 계속 미끄러지다가 점점 느려져 멈추는 스크롤입니다. 터치와 휠은 브라우저가 이미 해 주므로, 마우스로 끌어 넘기는 경우에만 같은 느낌을 더합니다.

- 다른 이름: 관성, 플링, inertia scrolling, fling
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/momentum-scrolling

**언제 쓰나**
- 재생 목록처럼 긴 목록을 빠르게 훑을 때
- 마우스로 끌어 넘기는 키오스크나 미리 보기 화면
- 브라우저 기본 스크롤과 같은 감각을 맞춰야 할 때

**쓰면 안 될 때**
- 브라우저 기본 스크롤로 충분할 때(직접 만들지 않기)
- 정확한 위치에 멈춰야 하는 목록(scroll snap 사용)
- 동작 줄이기를 켠 사용자

**대안 패턴**
- 무한 스크롤 (`infinite-scroll` → navigation.md): 끝에 닿으면 더 불러올 때
- 스크롤 바운스백 (`scroll-bounce` → gesture.md): 끝에 닿았음을 알릴 때

**접근성 체크**
- 스크롤 영역은 tabIndex와 이름이 있어 키보드로 스크롤할 수 있습니다.
- 동작 줄이기 설정이면 손을 뗀 뒤 미끄러지지 않습니다.
- 터치와 휠은 브라우저 기본 동작을 그대로 씁니다.
- overscroll-behavior: contain으로 끝에서 페이지가 함께 밀리지 않습니다.

**핵심 코드**
- 구현 키워드: requestAnimationFrame, Reduced motion
- 컴포넌트: `templates/momentum-scrolling/MomentumScroll.tsx`
- 사용 예: `templates/momentum-scrolling/MomentumScrollDemo.tsx`
- 내보내는 것: MomentumScroll

```tsx
export interface MomentumScrollProps {
  readonly children: ReactNode;
  readonly label: string;
  readonly height?: number;
  /** How quickly the glide slows down per frame (0–1, lower stops sooner). */
  readonly friction?: number;
}
```

---

## slide-to-unlock — 밀어서 잠금 해제 (Slide to Unlock)

> 끝까지 밀어야 실행되는 확인

손잡이를 트랙 끝까지 밀어야 실행되는 패턴으로, 초기 휴대폰 잠금 화면에서 주머니 속 오작동을 막으려고 쓰였습니다. 끝까지 가지 않고 놓으면 손잡이가 처음으로 돌아갑니다.

- 다른 이름: 밀어서 해제, 슬라이드 확인, swipe to confirm, slide to pay
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/slide-to-unlock

**언제 쓰나**
- 잘못 누르면 곤란한 결제, 출발 같은 확인
- 주머니 속처럼 의도치 않은 터치가 잦은 상황
- 한 번의 탭보다 분명한 의사 표시가 필요할 때

**쓰면 안 될 때**
- 자주 하는 일반 동작(번거로움만 늘어남)
- 정밀한 끌기가 어려운 사용자를 고려해야 할 때 대안 없이
- 데스크톱 폼 제출

**대안 패턴**
- 확인 다이얼로그 (`confirmation-dialog` → overlay.md): 실행 전에 한 번 더 물을 때
- 길게 눌러 확인 (`hold-to-confirm` → button.md): 누르고 있어야 실행될 때

**접근성 체크**
- 밑에 기본 range 입력이 있어 방향키와 End 키로도 해제할 수 있습니다.
- label로 무엇을 해제하는지 이름을 붙입니다.
- 포커스가 오면 트랙에 테두리를 보여 줍니다.
- 되돌아가는 애니메이션은 동작 줄이기 설정에서 꺼집니다.

**핵심 코드**
- 구현 키워드: input range, Reduced motion
- 컴포넌트: `templates/slide-to-unlock/SlideToUnlock.tsx`
- 사용 예: `templates/slide-to-unlock/SlideToUnlockDemo.tsx`
- 내보내는 것: SlideToUnlock

```tsx
export interface SlideToUnlockProps {
  readonly label: string;
  readonly onUnlock: () => void;
  /** Text inside the track, e.g. "밀어서 잠금 해제". */
  readonly hint?: string;
}
```

---

## scroll-bounce — 스크롤 바운스백 (Scroll Bounce)

> 끝에서 늘어났다 돌아오는 스크롤

목록의 처음이나 끝에서 더 당기면 손가락 거리의 3분의 1만큼 늘어나다가 놓으면 튕기듯 돌아오는 패턴입니다. 더 내용이 없다는 것을 손으로 느끼게 하고, 뒤의 페이지까지 스크롤되지 않게 막습니다.

- 다른 이름: 오버스크롤, 고무줄 스크롤, overscroll, rubber band
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/scroll-bounce

**언제 쓰나**
- 모바일 앱처럼 보이는 스크롤 영역의 끝을 알릴 때
- 모달이나 패널 안의 스크롤이 페이지로 새지 않게 할 때
- 당겨서 새로고침과 함께 쓸 때

**쓰면 안 될 때**
- 브라우저가 이미 바운스를 주는 iOS 기본 스크롤
- 긴 문서 페이지 전체
- 동작 줄이기를 켠 사용자

**대안 패턴**
- 당겨서 새로고침 (`pull-to-refresh` → gesture.md): 끝에서 당겨 새 내용을 불러올 때
- 관성 스크롤 (`momentum-scrolling` → gesture.md): 손을 뗀 뒤에도 이어지는 스크롤

**접근성 체크**
- overscroll-behavior: contain으로 스크롤 체이닝을 막습니다.
- 스크롤 영역은 tabIndex와 이름이 있어 키보드로 스크롤할 수 있습니다.
- 늘어나는 효과는 장식이라 정보 전달에 쓰지 않습니다.
- 동작 줄이기 설정에서는 튕기는 애니메이션을 끕니다.

**핵심 코드**
- 구현 키워드: overscroll-behavior, Reduced motion
- 컴포넌트: `templates/scroll-bounce/ScrollBounce.tsx`
- 사용 예: `templates/scroll-bounce/ScrollBounceDemo.tsx`
- 내보내는 것: ScrollBounce

```tsx
export interface ScrollBounceProps {
  readonly children: ReactNode;
  readonly label: string;
  readonly height?: number;
}
```
