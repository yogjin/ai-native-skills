# 인디케이터 (indicator)

상태와 개수를 작게 알려 주는 표시. 구분: 컴포넌트. 항목 11개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `badge` 배지: 새 알림 개수
- `status-dot` 상태 점: 성공, 경고, 오류를 색 점으로
- `tag` 태그: 분류를 나타내는 작은 라벨
- `avatar` 아바타: 사람을 나타내는 사진이나 이니셜
- `avatar-group` 아바타 그룹: 겹쳐 보이는 여러 사람
- `page-indicator` 페이지 점: 캐러셀의 현재 위치 점
- `unread-indicator` 안 읽음 표시: 새로 온 항목 표시
- `presence` 접속 상태: 온라인, 자리 비움 표시
- `feature-dot` 새 기능 점: 새로 생긴 메뉴에 붙는 점
- `scroll-progress` 스크롤 진행 바: 문서에서 읽은 위치를 위쪽 막대로 표시
- `password-strength-meter` 비밀번호 강도 표시: 입력한 비밀번호의 강도를 단계와 문구로 안내

---
## badge — 배지 (Badge)

> 새 알림 개수

아이콘 위에 작은 숫자를 붙여 새 알림이나 담긴 상품 수를 알려 주는 패턴입니다. 큰 숫자는 "99+"로 줄이고, 없을 때는 아예 보이지 않습니다.

- 다른 이름: 숫자 배지, 카운트 배지, count badge, notification badge
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/badge

**언제 쓰나**
- 장바구니, 알림처럼 개수가 행동을 부르는 곳
- 아이콘 버튼 위에 짧게 알려 줄 때
- 개수가 자주 바뀔 때

**쓰면 안 될 때**
- 개수가 중요하지 않고 새로 생겼다는 것만 알리면 될 때(새 기능 점 사용)
- 상태를 알릴 때(상태 점 사용)
- 모든 메뉴에 붙여 눈에 띄지 않게 될 때

**대안 패턴**
- 새 기능 점 (`feature-dot` → indicator.md): 개수 없이 새로 생긴 것만 알릴 때
- 안 읽음 표시 (`unread-indicator` → indicator.md): 목록의 항목별 새 표시

**접근성 체크**
- 배지는 장식이라 aria-hidden이고, 개수는 버튼 이름("장바구니, 상품 3개")에 넣습니다.
- 0일 때는 렌더링하지 않습니다.
- 큰 숫자는 "99+"로 줄여 버튼을 가리지 않습니다.
- 흰 테두리로 아이콘과 겹쳐도 구분됩니다.

**핵심 코드**
- 구현 키워드: aria-label, Icon button
- 컴포넌트: `templates/badge/Badge.tsx`
- 사용 예: `templates/badge/BadgeDemo.tsx`
- 내보내는 것: Badge

```tsx
export interface BadgeProps {
  readonly count: number;
  /** Larger counts show as "99+". */
  readonly max?: number;
  readonly className?: string;
}
```

---

## status-dot — 상태 점 (Status Dot)

> 성공, 경고, 오류를 색 점으로

초록, 노랑, 빨강 점과 짧은 낱말로 서비스나 작업의 상태를 보여 주는 패턴입니다. 색만으로 알리지 않고 낱말을 늘 함께 씁니다.

- 다른 이름: 상태 표시, 신호등 점, status indicator, health dot
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/status-dot

**언제 쓰나**
- 서버, 연동, 배포처럼 상태가 몇 가지로 나뉠 때
- 목록에서 상태를 한눈에 훑어야 할 때
- 자리가 좁을 때

**쓰면 안 될 때**
- 자세한 설명이 필요한 문제(배너 알림 사용)
- 사람의 접속 상태(접속 상태 사용)
- 색으로만 구분해야 할 때

**대안 패턴**
- 태그 (`tag` → indicator.md): 분류를 나타낼 때
- 배너 알림 (`alert-banner` → feedback.md): 문제를 자세히 알릴 때

**접근성 체크**
- 점은 장식이라 aria-hidden이고, 상태는 낱말(정상, 지연, 장애)로 함께 보여 줍니다.
- 장애 상태는 바깥 고리를 더해 색이 아닌 모양으로도 구분합니다.
- 상태가 바뀌는 대시보드라면 바뀐 항목을 live region으로 알립니다.
- 점과 글자 대비를 지킵니다.

**핵심 코드**
- 구현 키워드: Color independence, Dashboard
- 컴포넌트: `templates/status-dot/StatusDot.tsx`
- 사용 예: `templates/status-dot/StatusDotDemo.tsx`
- 내보내는 것: StatusDot

```tsx
export interface StatusDotProps {
  readonly status: Status;
  /** Always shown next to the dot, so the state never depends on colour alone. */
  readonly label: string;
}
```

---

## tag — 태그 (Tag)

> 분류를 나타내는 작은 라벨

글이나 항목의 분류, 주제를 작은 라벨로 붙이는 패턴입니다. 편집 화면에서는 태그마다 빼기 버튼을 둘 수 있습니다.

- 다른 이름: 라벨, 칩, label, pill
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/tag

**언제 쓰나**
- 글, 작업, 파일의 분류나 주제를 보여 줄 때
- 여러 분류를 함께 붙일 때
- 편집할 때 하나씩 뺄 수 있어야 할 때

**쓰면 안 될 때**
- 눌러서 걸러야 할 때(필터 칩 사용)
- 상태를 알릴 때(상태 점 사용)
- 직접 입력으로 태그를 만들 때(태그 입력 사용)

**대안 패턴**
- 필터 칩 (`filter-chip` → selection.md): 눌러서 켜고 끄는 조건
- 태그 입력 (`tag-input` → text-input.md): 입력하며 태그를 만들 때

**접근성 체크**
- 빼기 버튼 이름에 태그 이름을 넣어("접근성 태그 빼기") 여러 버튼을 구분합니다.
- 색은 분류를 돕는 보조 수단이고 글자로 뜻을 전합니다.
- 배경과 글자 대비를 4.5:1 이상으로 유지합니다.
- × 기호는 장식이라 aria-hidden입니다.

**핵심 코드**
- 구현 키워드: Label, Button
- 컴포넌트: `templates/tag/Tag.tsx`
- 사용 예: `templates/tag/TagDemo.tsx`
- 내보내는 것: Tag

```tsx
export interface TagProps {
  readonly children: string;
  readonly tone?: keyof typeof tones;
  /** Shows a remove button named "<tag> 태그 빼기". */
  readonly onRemove?: () => void;
  readonly removeLabel?: (tag: string) => string;
}
```

---

## avatar — 아바타 (Avatar)

> 사람을 나타내는 사진이나 이니셜

사람을 작은 원 안의 사진으로 나타내고, 사진이 없거나 불러오지 못하면 이름의 첫 글자로 대신하는 패턴입니다. 같은 사람은 늘 같은 색으로 보입니다.

- 다른 이름: 프로필 사진, 사용자 이미지, profile picture, initials
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/avatar
- 이름의 유래: 산스크리트어 아바타라(avatāra, 신이 지상에 내려온 모습)에서 온 말이에요. 1985년 게임 「울티마 IV」와 1992년 소설 「스노 크래시」를 거치며 온라인에서 나를 대신하는 그림이라는 뜻으로 자리 잡았어요.

**언제 쓰나**
- 댓글, 담당자, 대화 상대처럼 사람이 등장하는 곳
- 사진이 없는 사람도 구분해야 할 때
- 여러 크기로 쓰일 때

**쓰면 안 될 때**
- 사람이 아닌 대상(아이콘 사용)
- 이름이 꼭 보여야 할 때(이름 글자와 함께 쓰기)
- 사진이 신원 확인에 쓰일 때(더 크게 보여 주기)

**대안 패턴**
- 아바타 그룹 (`avatar-group` → indicator.md): 여러 사람을 함께 보여 줄 때
- 접속 상태 (`presence` → indicator.md): 온라인 여부까지 보여 줄 때

**접근성 체크**
- 사진의 alt와 이니셜의 aria-label 모두 이름을 씁니다.
- 사진을 불러오지 못하면 onError로 이니셜로 바꿔 깨진 이미지가 남지 않습니다.
- 이니셜 글자는 aria-hidden이라 이름이 두 번 읽히지 않습니다.
- 이름에서 색을 정해 같은 사람은 늘 같은 색입니다.

**핵심 코드**
- 구현 키워드: Images, Fallback
- 컴포넌트: `templates/avatar/Avatar.tsx`
- 사용 예: `templates/avatar/AvatarDemo.tsx`
- 내보내는 것: Avatar

```tsx
export interface AvatarProps {
  readonly name: string;
  readonly src?: string;
  readonly size?: number;
}
```

---

## avatar-group — 아바타 그룹 (Avatar Group)

> 겹쳐 보이는 여러 사람

여러 사람의 아바타를 겹쳐 놓고, 나머지는 "+3"처럼 숫자로 줄이는 패턴입니다. 좁은 자리에서도 누가 참여하는지 보여 줍니다.

- 다른 이름: 참여자, 겹친 아바타, avatar stack, facepile
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/avatar-group

**언제 쓰나**
- 프로젝트 참여자, 공유한 사람, 좋아요 누른 사람
- 자리가 좁아 몇 명만 보여 줄 때
- 인원수가 중요한 정보일 때

**쓰면 안 될 때**
- 모든 사람을 확인해야 할 때(목록 사용)
- 한 사람만 보여 줄 때(아바타 사용)
- 각 사람을 눌러 들어가야 할 때(목록이 더 쉽습니다)

**대안 패턴**
- 아바타 (`avatar` → indicator.md): 한 사람을 보여 줄 때
- 리스트 (`list` → list-table.md): 모든 사람을 보여 줄 때

**접근성 체크**
- 그룹 전체가 하나의 이름("김하늘, 이도윤, 박서준 외 2명")을 가진 이미지라 하나씩 읽히지 않습니다.
- "+N" 숫자도 이름에 포함됩니다.
- 흰 테두리로 겹친 얼굴을 구분합니다.
- 추가 버튼은 "참여자 추가" 이름을 가집니다.

**핵심 코드**
- 구현 키워드: role=img, Summary
- 컴포넌트: `templates/avatar-group/AvatarGroup.tsx`
- 사용 예: `templates/avatar-group/AvatarGroupDemo.tsx`
- 내보내는 것: AvatarGroup

```tsx
export interface AvatarGroupProps {
  readonly people: readonly string[];
  /** How many faces to show before the "+N" bubble. */
  readonly max?: number;
  /** Accessible summary, e.g. (shown, rest) => `${shown.join(", ")} 외 ${rest}명`. */
  readonly summary?: (shown: readonly string[], rest: number) => string;
}
```

---

## page-indicator — 페이지 점 (Page Indicator)

> 캐러셀의 현재 위치 점

몇 장으로 된 화면에서 지금 몇 번째인지를 점으로 보여 주는 패턴입니다. 현재 점은 색뿐 아니라 길이로도 구분합니다.

- 다른 이름: 페이지 도트, 캐러셀 점, dots, pagination dots
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/page-indicator

**언제 쓰나**
- 온보딩, 캐러셀처럼 몇 장 안 되는 순서
- 전체 장수와 위치를 함께 보여 줄 때
- 점을 눌러 바로 넘어갈 수 있을 때

**쓰면 안 될 때**
- 장수가 많을 때("3 / 12" 같은 숫자 사용)
- 단계에 이름이 있을 때(스테퍼 사용)
- 목록의 페이지 이동(페이지네이션 사용)

**대안 패턴**
- 스테퍼 (`stepper` → navigation.md): 단계마다 이름이 있을 때
- 페이지네이션 (`pagination` → navigation.md): 목록의 쪽 이동

**접근성 체크**
- 누를 수 있으면 점은 "2 / 4" 이름의 버튼이고 현재 점은 aria-current입니다.
- 누를 수 없으면 위치를 화면에 보이지 않는 글로 알립니다.
- 현재 점은 길이로도 구분해 색에만 의존하지 않습니다.
- 누르는 영역은 점보다 크게 잡습니다.

**핵심 코드**
- 구현 키워드: aria-current, Carousel
- 컴포넌트: `templates/page-indicator/PageIndicator.tsx`
- 사용 예: `templates/page-indicator/PageIndicatorDemo.tsx`
- 내보내는 것: PageIndicator

```tsx
export interface PageIndicatorProps {
  readonly count: number;
  readonly current: number;
  /** Make the dots buttons that jump to a page. */
  readonly onSelect?: (index: number) => void;
  readonly pageLabel?: (index: number, count: number) => string;
}
```

---

## unread-indicator — 안 읽음 표시 (Unread Indicator)

> 새로 온 항목 표시

목록에서 아직 열어 보지 않은 항목 앞에 파란 점을 붙이고 제목을 굵게 하는 패턴입니다. 열면 점과 굵기가 사라집니다.

- 다른 이름: 새 글 표시, 읽지 않음 점, unread dot, new item marker
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/unread-indicator

**언제 쓰나**
- 메일, 메시지, 알림처럼 읽음 여부가 중요한 목록
- 새 항목을 빠르게 훑어야 할 때
- 읽음 처리가 자동으로 될 때

**쓰면 안 될 때**
- 개수만 알리면 될 때(배지 사용)
- 새로 생긴 메뉴(새 기능 점 사용)
- 읽음 여부가 의미 없는 목록

**대안 패턴**
- 배지 (`badge` → indicator.md): 개수를 알릴 때
- 알림 센터 (`notification-center` → feedback.md): 알림을 모아 볼 때

**접근성 체크**
- 점은 장식이고 화면에 보이지 않는 "안 읽음" 글을 제목과 함께 읽어 줍니다.
- 굵은 글씨와 점, 두 가지로 표시해 색에만 의존하지 않습니다.
- 행 전체가 버튼이라 누르면 열리고 읽음으로 바뀝니다.
- 목록에 이름을 붙여 항목 수가 함께 읽힙니다.

**핵심 코드**
- 구현 키워드: Visually hidden text, List
- 컴포넌트: `templates/unread-indicator/UnreadIndicator.tsx`
- 사용 예: `templates/unread-indicator/UnreadIndicatorDemo.tsx`
- 내보내는 것: UnreadIndicator

```tsx
export interface UnreadIndicatorProps {
  readonly unread: boolean;
  /** Read only by screen readers, e.g. "안 읽음". */
  readonly label?: string;
}
```

---

## presence — 접속 상태 (Presence)

> 온라인, 자리 비움 표시

아바타 모서리에 작은 점을 붙여 그 사람이 지금 온라인인지, 자리를 비웠는지 보여 주는 패턴입니다. 내 상태는 직접 바꿀 수 있습니다.

- 다른 이름: 온라인 표시, 자리 비움, online status, availability
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/presence

**언제 쓰나**
- 메신저, 협업 도구의 팀원 목록
- 바로 답을 받을 수 있는지 알려 줄 때
- 내 상태를 다른 사람에게 알릴 때

**쓰면 안 될 때**
- 사생활이 중요한 서비스(상태 공개를 선택하게 하기)
- 서비스나 장비의 상태(상태 점 사용)
- 실시간으로 갱신할 수 없을 때

**대안 패턴**
- 상태 점 (`status-dot` → indicator.md): 사람이 아닌 대상의 상태
- 아바타 (`avatar` → indicator.md): 상태 없이 사람만 보여 줄 때

**접근성 체크**
- 상태가 아바타 이름에 함께 들어가 "김하늘, 자리 비움"처럼 읽힙니다.
- 자리 비움은 반원, 오프라인은 빈 원으로 모양을 달리해 색에만 의존하지 않습니다.
- 목록에는 상태 글도 함께 보여 줍니다.
- 내 상태는 기본 select로 바꿉니다.

**핵심 코드**
- 구현 키워드: role=img, Color independence
- 컴포넌트: `templates/presence/Presence.tsx`
- 사용 예: `templates/presence/PresenceDemo.tsx`
- 내보내는 것: Presence

```tsx
export interface PresenceProps {
  readonly name: string;
  readonly state: PresenceState;
  readonly labels?: Partial<Record<PresenceState, string>>;
}
```

---

## feature-dot — 새 기능 점 (Feature Dot)

> 새로 생긴 메뉴에 붙는 점

새로 생긴 메뉴 옆에 작은 점을 붙여 눈길을 끌고, 한 번 열어 보면 사라지게 하는 패턴입니다. 본 뒤에도 남아 있으면 의미가 없어지므로 열었는지를 기억합니다.

- 다른 이름: 새 기능 표시, NEW 점, new badge, discovery dot
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/feature-dot

**언제 쓰나**
- 새로 추가된 메뉴나 기능을 알릴 때
- 설명 없이 가볍게 눈길만 끌 때
- 한 번 보면 충분할 때

**쓰면 안 될 때**
- 여러 메뉴에 동시에 붙일 때(어디부터 봐야 할지 모름)
- 개수를 알려야 할 때(배지 사용)
- 자세한 안내가 필요할 때(기능 소개나 코치마크 사용)

**대안 패턴**
- 배지 (`badge` → indicator.md): 개수를 알릴 때
- 안 읽음 표시 (`unread-indicator` → indicator.md): 목록의 새 항목

**접근성 체크**
- 점은 장식이고 화면에 보이지 않는 "새 기능" 글을 메뉴 이름 뒤에 읽어 줍니다.
- 메뉴를 열면 사라지고, 그 사실을 저장해 다시 나타나지 않게 합니다.
- 점 크기가 작아도 메뉴 전체가 누르는 영역입니다.
- 현재 메뉴는 aria-current로 따로 표시합니다.

**핵심 코드**
- 구현 키워드: Visually hidden text, Onboarding
- 컴포넌트: `templates/feature-dot/FeatureDot.tsx`
- 사용 예: `templates/feature-dot/FeatureDotDemo.tsx`
- 내보내는 것: FeatureDot

```tsx
export interface FeatureDotProps {
  readonly show: boolean;
  /** Read by screen readers next to the menu item, e.g. "새 기능". */
  readonly label?: string;
}
```

---

## scroll-progress — 스크롤 진행 바 (Scroll Progress)

> 문서에서 읽은 위치를 위쪽 막대로 표시

긴 글을 읽는 동안 맨 위의 가는 막대가 읽은 만큼 차오르는 패턴입니다. 남은 분량을 한눈에 알려 줍니다.

- 다른 이름: 읽기 진행 표시, 읽은 위치 막대, reading progress, scroll indicator
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/scroll-progress

**언제 쓰나**
- 기사, 가이드처럼 끝까지 읽는 긴 글
- 스크롤바가 잘 보이지 않는 모바일
- 남은 분량이 읽기를 돕는 경우

**쓰면 안 될 때**
- 짧은 글
- 목록, 피드처럼 끝이 정해지지 않은 화면
- 페이지 로딩 표시와 헷갈릴 수 있는 자리(상단 로딩 바와 따로 두기)

**대안 패턴**
- 목차 (`table-of-contents` → navigation.md): 어느 섹션인지까지 보여 줄 때
- 상단 로딩 바 (`top-loading-bar` → loading.md): 불러오는 중임을 알릴 때

**접근성 체크**
- 막대는 시각 보조라 aria-hidden입니다. 스크롤바와 문서 구조가 이미 위치를 알려 줍니다.
- transform만 바꿔 스크롤 중에도 가볍게 움직입니다.
- 스크롤 이벤트는 passive로 등록합니다.
- 글 영역은 포커스를 받아 키보드로 스크롤할 수 있습니다.

**핵심 코드**
- 구현 키워드: Scroll, Decorative
- 컴포넌트: `templates/scroll-progress/ScrollProgress.tsx`
- 사용 예: `templates/scroll-progress/ScrollProgressDemo.tsx`
- 내보내는 것: ScrollProgress

```tsx
export interface ScrollProgressProps {
  /** Element that scrolls; omit to follow the page. */
  readonly scrollRef?: RefObject<HTMLElement | null>;
  readonly className?: string;
}
```

---

## password-strength-meter — 비밀번호 강도 표시 (Password Strength Meter)

> 입력한 비밀번호의 강도를 단계와 문구로 안내

비밀번호를 입력하는 동안 네 칸 막대와 "약함, 보통, 강함" 같은 낱말로 강도를 보여 주고, 더 강하게 만드는 방법을 한 줄로 알려 주는 패턴입니다.

- 다른 이름: 비밀번호 강도, 강도 막대, password meter, strength indicator, 내 비밀번호가 안전한지 표시, 비번 강도를 막대로 보여주기
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/password-strength-meter

**언제 쓰나**
- 회원가입, 비밀번호 변경
- 규칙 대신 실제 강도로 안내하고 싶을 때
- 입력하며 바로 피드백을 줄 때

**쓰면 안 될 때**
- 로그인 화면
- 규칙 충족 여부가 더 중요할 때(비밀번호 입력의 규칙 목록 사용)
- 강도 계산이 단순 규칙뿐일 때(쉽게 속일 수 있음)

**대안 패턴**
- 비밀번호 입력 (`password-field` → text-input.md): 규칙 목록과 보기 버튼

**접근성 체크**
- 강도는 색이 아니라 낱말로 전하고 aria-live로 바뀔 때 알려 줍니다.
- 막대는 장식이라 aria-hidden입니다.
- 개선 방법을 글로 함께 보여 줍니다.
- 실제 서비스에서는 zxcvbn 같은 추정기로 점수를 계산합니다.

**핵심 코드**
- 구현 키워드: aria-live, Forms
- 컴포넌트: `templates/password-strength-meter/PasswordStrengthMeter.tsx`
- 사용 예: `templates/password-strength-meter/PasswordStrengthMeterDemo.tsx`
- 내보내는 것: PasswordStrengthMeter

```tsx
export interface PasswordStrengthMeterProps {
  /** 0 (empty) to 4 (very strong). */
  readonly score: 0 | 1 | 2 | 3 | 4;
  /** Words for scores 1–4, e.g. ["약함", "보통", "강함", "아주 강함"]. */
  readonly labels: readonly [string, string, string, string];
  /** Short tip for improving it, shown under the bars. */
  readonly hint?: string;
  readonly title?: string;
}
```
