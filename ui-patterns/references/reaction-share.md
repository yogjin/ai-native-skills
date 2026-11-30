# 반응과 공유 (reaction-share)

평가하고 퍼뜨리고 함께 쓰는 화면. 구분: 컴포넌트. 항목 21개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `star-rating` 별점: 정수·반 단위 별로 평가
- `like-button` 좋아요: 눌러서 반응 남기기
- `share-sheet` 공유 시트: 기기의 공유 창 열기
- `emoji-reaction` 이모지 반응: 여러 감정으로 반응
- `thumbs-feedback` 도움이 됐나요: 도움 여부를 네·아니요로 평가
- `rating-summary` 평점 요약: 평균과 점수별 분포 막대
- `copy-link` 링크 복사: 주소를 복사하고 알려 주기
- `nps-scale` NPS 점수: 0~10점 추천 의향 묻기
- `invite-dialog` 초대하기: 이메일로 함께 쓸 사람 초대
- `mention` 멘션: @로 사람 부르기
- `comment-thread` 댓글 스레드: 답글이 달리는 대화
- `emoji-rating` 이모지 평가: 만족도를 순서 있는 얼굴로 입력
- `written-review` 리뷰: 별점과 함께 경험을 글로 남기기
- `rating-slider` 평점 슬라이더: 범위 안에서 만족도 점수 입력
- `rating-tags` 평가 태그: 별점과 함께 평가 이유를 고르기
- `rating-badge` 평점 배지: 카드에서 평점과 평가 개수 요약
- `wishlist-bookmark` 찜과 북마크: 나중에 볼 항목을 내 목록에 저장
- `qr-sharing` QR 공유: 카메라로 읽는 코드로 링크 전달
- `send-forward` 보내기와 전달: 기존 항목을 다른 사람에게 전달
- `repost` 리포스트: 기존 게시물을 내 피드에 다시 공유
- `nearby-share` 근처 공유: 가까운 기기로 바로 보내기

---
## star-rating — 별점 (Star Rating)

> 정수·반 단위 별로 평가

별 다섯 개로 점수를 매기는 입력입니다. 속은 기본 라디오 버튼이라 방향키로 점수를 옮길 수 있고, 반 단위가 필요하면 별마다 왼쪽과 오른쪽 절반을 따로 누를 수 있습니다.

- 다른 이름: 별점 주기, 평점 입력, rating stars, 5 star rating
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/star-rating

**언제 쓰나**
- 상품, 장소, 콘텐츠의 전체 만족도
- 다섯 단계로 충분한 평가
- 다른 사람의 평점과 비교될 때

**쓰면 안 될 때**
- 항목별로 자세히 평가할 때(평가 태그나 리뷰 사용)
- 0~10처럼 더 촘촘한 척도(평점 슬라이더 사용)
- 평점만 보여 줄 때(평점 배지 사용)

**대안 패턴**
- 평점 슬라이더 (`rating-slider` → reaction-share.md): 0~10처럼 촘촘하게 고를 때
- 이모지 평가 (`emoji-rating` → reaction-share.md): 만족도를 표정으로 고를 때

**접근성 체크**
- fieldset과 라디오 버튼으로 만들어 방향키로 점수를 바꿉니다.
- 각 선택지는 4점, 4.5점처럼 이름이 있습니다.
- 별 그림은 aria-hidden이고 점수는 글자로도 보여 줍니다.
- 포커스가 간 별에는 테두리가 보입니다.

**핵심 코드**
- 구현 키워드: radio, fieldset, SVG clipPath
- 컴포넌트: `templates/star-rating/StarRating.tsx`
- 사용 예: `templates/star-rating/StarRatingDemo.tsx`
- 내보내는 것: StarRating

```tsx
export interface StarRatingProps {
  readonly label: string;
  readonly value: number;
  readonly onChange: (value: number) => void;
  /** 1 for whole stars, 0.5 for half stars. */
  readonly step?: 1 | 0.5;
  readonly max?: number;
  readonly format?: (value: number) => string;
}
```

---

## like-button — 좋아요 (Like Button)

> 눌러서 반응 남기기

하트를 눌러 공개적으로 반응을 남기고 개수가 바로 바뀌는 버튼입니다. 서버 응답을 기다리지 않고 먼저 반영한 뒤 실패하면 되돌리고, 켤 때만 하트가 한 번 튑니다.

- 다른 이름: 하트, 좋아요 버튼, heart button, favorite
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/like-button

**언제 쓰나**
- 게시물, 댓글에 가볍게 공감할 때
- 누른 사람 수가 의미 있을 때
- 한 번에 켜고 끌 수 있을 때

**쓰면 안 될 때**
- 나만 보는 저장(찜과 북마크 사용)
- 여러 감정을 구분해야 할 때(이모지 반응 사용)
- 평가 점수가 필요할 때(별점 사용)

**대안 패턴**
- 찜과 북마크 (`wishlist-bookmark` → reaction-share.md): 나중에 보려고 내 목록에 저장할 때
- 이모지 반응 (`emoji-reaction` → reaction-share.md): 여러 감정으로 반응할 때

**접근성 체크**
- aria-pressed로 눌린 상태를 알립니다.
- 버튼 이름에 좋아요와 개수가 함께 들어 있습니다.
- 하트 그림은 aria-hidden입니다.
- 튀는 효과는 동작 줄이기에서 생략합니다.

**핵심 코드**
- 구현 키워드: aria-pressed, Optimistic UI, Reduced motion
- 컴포넌트: `templates/like-button/LikeButton.tsx`
- 사용 예: `templates/like-button/LikeButtonDemo.tsx`
- 내보내는 것: LikeButton

```tsx
export interface LikeButtonProps {
  readonly liked: boolean;
  readonly count: number;
  readonly onToggle: (liked: boolean) => void;
  readonly label?: string;
}
```

---

## share-sheet — 공유 시트 (Share Sheet)

> 기기의 공유 창 열기

공유 버튼을 누르면 기기의 공유 창(navigator.share)을 열고, 지원하지 않는 브라우저에서는 링크 복사, 메시지, 이메일로 된 작은 시트를 보여 주는 패턴입니다. 아이콘은 사용자의 플랫폼에 맞춰 iOS의 상자와 화살표, 안드로이드의 세 점 모양을 씁니다.

- 다른 이름: 공유하기, 공유 버튼, Web Share, navigator.share
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/share-sheet

**언제 쓰나**
- 글, 상품, 장소처럼 다른 사람에게 보낼 만한 콘텐츠
- 모바일 사용자가 많을 때
- 앱 공유 대상을 기기에 맡기고 싶을 때

**쓰면 안 될 때**
- 특정 사람에게 보내는 기능(보내기와 전달 사용)
- 주소만 복사하면 될 때(링크 복사 사용)
- 공유할 주소가 없는 화면

**대안 패턴**
- 링크 복사 (`copy-link` → reaction-share.md): 주소만 복사할 때
- QR 공유 (`qr-sharing` → reaction-share.md): 옆 사람에게 카메라로 넘길 때

**접근성 체크**
- 공유 버튼은 글자와 아이콘을 함께 씁니다.
- 대체 시트는 role=dialog이고 Esc로 닫힙니다.
- 열리면 첫 대상에 포커스가 갑니다.
- 기기 공유를 취소하면 대체 시트를 띄우지 않습니다.

**핵심 코드**
- 구현 키워드: Web Share API, role=dialog, Fallback
- 컴포넌트: `templates/share-sheet/ShareSheet.tsx`
- 사용 예: `templates/share-sheet/ShareSheetDemo.tsx`
- 내보내는 것: ShareIcon, ShareSheet

```tsx
export interface ShareSheetProps {
  readonly title: string;
  readonly url: string;
  /** Icon style people know from their platform: iOS box-and-arrow or Android three dots. */
  readonly platform: "ios" | "android";
  readonly open: boolean;
  readonly onOpenChange: (open: boolean) => void;
  /** Fallback targets when the device share sheet is not available. */
  readonly targets: readonly ShareTarget[];
  readonly onTarget: (id: string) => void;
  readonly shareLabel?: string;
  readonly closeLabel?: string;
}
```

---

## emoji-reaction — 이모지 반응 (Emoji Reaction)

> 여러 감정으로 반응

메시지 아래에 이모지와 개수가 담긴 칩을 두고, 눌러서 내 반응을 더하거나 뺄 수 있는 패턴입니다. 더하기 버튼으로 작은 고르기 창을 열어 새 반응을 남깁니다.

- 다른 이름: 리액션, 반응 달기, emoji reactions, reaction chips
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/emoji-reaction

**언제 쓰나**
- 채팅, 협업 도구의 메시지
- 답글 없이 가볍게 반응할 때
- 몇 가지 감정을 구분하고 싶을 때

**쓰면 안 될 때**
- 찬반처럼 둘 중 하나만 필요할 때(도움이 됐나요 사용)
- 점수가 필요한 평가
- 이모지가 많아 고르기 어려울 때

**대안 패턴**
- 좋아요 (`like-button` → reaction-share.md): 공감 하나로 충분할 때
- 길게 누르기 (`long-press` → gesture.md): 반응 메뉴를 숨겨 둘 때

**접근성 체크**
- 칩은 aria-pressed 토글이고 이름에 감정과 개수가 들어 있습니다.
- 이모지 자체는 aria-hidden이라 이름만 읽힙니다.
- 더하기 버튼은 aria-expanded로 고르기 창 상태를 알립니다.
- 고르기 창은 Esc로 닫힙니다.

**핵심 코드**
- 구현 키워드: aria-pressed, aria-expanded, Chips
- 컴포넌트: `templates/emoji-reaction/EmojiReaction.tsx`
- 사용 예: `templates/emoji-reaction/EmojiReactionDemo.tsx`
- 내보내는 것: EmojiReaction

```tsx
export interface EmojiReactionProps {
  readonly reactions: readonly Reaction[];
  readonly choices: readonly { readonly emoji: string; readonly name: string }[];
  readonly onToggle: (emoji: string) => void;
  readonly addLabel?: string;
}
```

---

## thumbs-feedback — 도움이 됐나요 (Thumbs Feedback)

> 도움 여부를 네·아니요로 평가

도움말 끝에서 도움이 됐는지 네, 아니요로 묻는 패턴입니다. 네는 바로 감사로 끝내고, 아니요일 때만 이유 칩을 보여 줘 대부분은 한 번에 답할 수 있습니다.

- 다른 이름: 도움 됐나요, 좋아요 싫어요, was this helpful, thumbs up down
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/thumbs-feedback

**언제 쓰나**
- 도움말, 자주 묻는 질문, AI 답변 아래
- 글이 문제를 풀었는지 알고 싶을 때
- 개선할 글을 찾을 때

**쓰면 안 될 때**
- 점수가 필요한 만족도 조사(별점, NPS 사용)
- 모든 화면 끝마다
- 이유를 반드시 받아야 할 때

**대안 패턴**
- NPS 점수 (`nps-scale` → reaction-share.md): 추천 의향을 점수로 받을 때
- 평가 태그 (`rating-tags` → reaction-share.md): 이유를 칩으로 고르게 할 때

**접근성 체크**
- 질문은 제목으로 두고 영역 이름으로 연결합니다.
- 이유 칩은 aria-pressed 토글입니다.
- 감사 문구는 role=status로 알립니다.
- 아이콘 옆에 네, 아니요 글자를 둡니다.

**핵심 코드**
- 구현 키워드: aria-pressed, role=status, Feedback
- 컴포넌트: `templates/thumbs-feedback/ThumbsFeedback.tsx`
- 사용 예: `templates/thumbs-feedback/ThumbsFeedbackDemo.tsx`
- 내보내는 것: ThumbsFeedback

```tsx
export interface ThumbsFeedbackProps {
  readonly question: string;
  readonly yesLabel?: string;
  readonly noLabel?: string;
  readonly thanks?: string;
  readonly sendLabel?: string;
  /** Reasons offered after a "no". */
  readonly reasons: readonly string[];
  readonly onSubmit: (result: { helpful: boolean; reasons: readonly string[] }) => void;
}
```

---

## rating-summary — 평점 요약 (Rating Summary)

> 평균과 점수별 분포 막대

평균 점수와 전체 리뷰 수, 점수별 분포 막대를 함께 보여 주는 요약입니다. 막대를 누르면 그 점수의 리뷰만 걸러 보고, 막대마다 개수를 글자로 적어 그림 없이도 읽을 수 있습니다.

- 다른 이름: 리뷰 요약, 점수 분포, rating histogram, review breakdown
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/rating-summary

**언제 쓰나**
- 상품, 앱처럼 리뷰가 많은 상세 화면
- 평균만으로는 판단하기 어려울 때
- 낮은 점수 리뷰부터 보고 싶을 때

**쓰면 안 될 때**
- 리뷰가 몇 개 안 될 때(평점 배지로 충분)
- 카드처럼 좁은 곳(평점 배지 사용)
- 점수 대신 글이 중요한 곳

**대안 패턴**
- 평점 배지 (`rating-badge` → reaction-share.md): 카드에 짧게 보여 줄 때
- 필터 칩 (`filter-chip` → selection.md): 점수 외 조건으로 거를 때

**접근성 체크**
- 막대 버튼은 aria-pressed이고 이름에 점수와 개수가 들어 있습니다.
- 막대 그림은 aria-hidden입니다.
- 거른 상태는 role=status 글로 알립니다.
- 개수는 tabular-nums로 자릿수를 맞춥니다.

**핵심 코드**
- 구현 키워드: aria-pressed, Bar chart, Filter
- 컴포넌트: `templates/rating-summary/RatingSummary.tsx`
- 사용 예: `templates/rating-summary/RatingSummaryDemo.tsx`
- 내보내는 것: RatingSummary

```tsx
export interface RatingSummaryProps {
  readonly average: number;
  /** Review counts for 5, 4, 3, 2 and 1 stars, in that order. */
  readonly counts: readonly [number, number, number, number, number];
  readonly filter: number | null;
  readonly onFilter: (stars: number | null) => void;
  readonly totalLabel?: (total: number) => string;
  readonly rowLabel?: (stars: number, count: number) => string;
}
```

---

## copy-link — 링크 복사 (Copy Link)

> 주소를 복사하고 알려 주기

읽기 전용 주소 칸과 복사 버튼을 나란히 두는 패턴입니다. 복사할 때 주소도 함께 선택해 클립보드가 막혀도 직접 복사할 수 있고, 결과를 2초 동안 알립니다.

- 다른 이름: 주소 복사, 초대 링크, copy URL, share link
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/copy-link

**언제 쓰나**
- 초대 링크, 공유 주소처럼 보여 주고 복사하게 할 때
- 주소를 확인한 뒤 복사해야 할 때
- 공유 시트의 대체 방법

**쓰면 안 될 때**
- 코드, 번호처럼 주소가 아닌 값(복사 버튼 사용)
- 주소를 보여 줄 자리가 없을 때
- 복사할 필요 없이 바로 열면 될 때

**대안 패턴**
- 복사 버튼 (`copy-button` → button.md): 코드나 번호를 복사할 때
- 공유 시트 (`share-sheet` → reaction-share.md): 기기의 앱으로 보낼 때

**접근성 체크**
- 주소 칸은 label과 연결된 읽기 전용 입력입니다.
- 포커스가 가면 주소 전체가 선택됩니다.
- 결과는 role=status로 알리고 실패하면 직접 복사를 안내합니다.
- 버튼은 글자로 복사라고 씁니다.

**핵심 코드**
- 구현 키워드: Clipboard API, readonly, role=status
- 컴포넌트: `templates/copy-link/CopyLink.tsx`
- 사용 예: `templates/copy-link/CopyLinkDemo.tsx`
- 내보내는 것: CopyLink

```tsx
export interface CopyLinkProps {
  readonly label: string;
  readonly url: string;
  readonly copyLabel?: string;
  readonly copiedLabel?: string;
}
```

---

## nps-scale — NPS 점수 (NPS Scale)

> 0~10점 추천 의향 묻기

친구에게 추천할 의향을 0부터 10까지 고르게 하는 척도입니다. 고르기 전에는 모든 점수가 같은 모양이라 특정 숫자로 유도하지 않고, 점수에 맞는 후속 질문을 하나만 묻습니다.

- 다른 이름: 추천 의향, 순추천지수, net promoter score, 0-10 scale
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/nps-scale

**언제 쓰나**
- 서비스 전반의 추천 의향을 주기적으로 볼 때
- 점수 뒤에 이유를 한 번 묻고 싶을 때
- 같은 질문으로 추이를 비교할 때

**쓰면 안 될 때**
- 한 기능의 만족도(도움이 됐나요나 별점 사용)
- 가입 직후처럼 써 보기 전
- 자주 반복해서 묻는 팝업

**대안 패턴**
- 평점 슬라이더 (`rating-slider` → reaction-share.md): 범위를 끌어서 고를 때
- 도움이 됐나요 (`thumbs-feedback` → reaction-share.md): 두 가지 답이면 될 때

**접근성 체크**
- fieldset과 라디오 버튼으로 만들어 방향키로 점수를 바꿉니다.
- 양 끝의 뜻(전혀 아니에요, 매우 그래요)을 글자로 둡니다.
- 선택한 점수는 색과 채움 둘 다로 보여 줍니다.
- 후속 질문은 label로 입력칸과 연결합니다.

**핵심 코드**
- 구현 키워드: radio, fieldset, Survey
- 컴포넌트: `templates/nps-scale/NpsScale.tsx`
- 사용 예: `templates/nps-scale/NpsScaleDemo.tsx`
- 내보내는 것: NpsScale

```tsx
export interface NpsScaleProps {
  readonly question: string;
  readonly value: number | null;
  readonly onChange: (value: number) => void;
  readonly lowLabel?: string;
  readonly highLabel?: string;
}
```

---

## invite-dialog — 초대하기 (Invite Dialog)

> 이메일로 함께 쓸 사람 초대

이메일 주소를 입력하고 Enter나 쉼표를 누르면 지울 수 있는 칩이 되는 초대 창입니다. 형식이 틀린 주소는 칩이 되지 않고 오류를 보여 주며, 보내기 버튼에 몇 명을 초대하는지 적습니다.

- 다른 이름: 팀원 초대, 멤버 초대, invite members, email invite
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/invite-dialog

**언제 쓰나**
- 팀, 프로젝트에 사람을 데려올 때
- 여러 명을 한 번에 초대할 때
- 초대 링크와 함께 이메일 초대도 둘 때

**쓰면 안 될 때**
- 링크만 주면 될 때(링크 복사 사용)
- 연락처 전체를 가져와 대량으로 보낼 때
- 초대받는 사람의 동의 없이 바로 추가할 때

**대안 패턴**
- 링크 복사 (`copy-link` → reaction-share.md): 초대 링크를 나눠 줄 때
- 태그 입력 (`tag-input` → text-input.md): 칩으로 값을 여러 개 넣는 입력

**접근성 체크**
- 입력칸은 label과 연결되고 오류를 aria-describedby로 묶습니다.
- 칩마다 이메일 이름이 들어간 빼기 버튼이 있습니다.
- Backspace로 마지막 칩을 지울 수 있습니다.
- 보낼 사람이 없으면 버튼을 비활성으로 둡니다.

**핵심 코드**
- 구현 키워드: Chips, aria-invalid, role=dialog
- 컴포넌트: `templates/invite-dialog/InviteDialog.tsx`
- 사용 예: `templates/invite-dialog/InviteDialogDemo.tsx`
- 내보내는 것: InviteDialog

```tsx
export interface InviteDialogProps {
  readonly title: string;
  readonly onInvite: (emails: readonly string[]) => void;
  readonly onClose: () => void;
  readonly placeholder?: string;
  readonly inviteLabel?: (count: number) => string;
  readonly closeLabel?: string;
  readonly emailLabel?: string;
  readonly invalidLabel?: string;
}
```

---

## mention — 멘션 (Mention)

> @로 사람 부르기

댓글에 @를 입력하면 이름이 맞는 사람 목록이 뜨고, 골라서 @이름을 넣는 입력입니다. 목록이 떠 있는 동안에도 포커스는 입력칸에 남아 계속 쓸 수 있습니다.

- 다른 이름: @ 언급, 사람 태그, at mention, user mention
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/mention

**언제 쓰나**
- 협업 도구의 댓글, 메시지
- 특정 사람에게 알림을 보내야 할 때
- 참여자가 정해진 공간

**쓰면 안 될 때**
- 받는 사람을 고르는 폼(보내기와 전달 사용)
- 공개 게시판처럼 누구나 부를 수 있으면 곤란한 곳
- 사람 수가 너무 많아 이름이 겹칠 때

**대안 패턴**
- 콤보박스 (`combobox` → selection.md): 입력하며 목록에서 값을 고를 때
- 태그 입력 (`tag-input` → text-input.md): 값을 칩으로 모을 때

**접근성 체크**
- 입력칸이 combobox이고 목록은 listbox입니다.
- 방향키로 이동하고 Enter나 Tab으로 넣으며 Esc로 닫습니다.
- 현재 항목은 aria-activedescendant로 알립니다.
- 찾는 사람이 없으면 글로 알려 줍니다.

**핵심 코드**
- 구현 키워드: combobox, listbox, aria-activedescendant
- 컴포넌트: `templates/mention/MentionInput.tsx`
- 사용 예: `templates/mention/MentionInputDemo.tsx`
- 내보내는 것: MentionInput

```tsx
export interface MentionInputProps {
  readonly label: string;
  readonly people: readonly MentionPerson[];
  readonly value: string;
  readonly onChange: (value: string) => void;
  readonly placeholder?: string;
  readonly emptyLabel?: string;
}
```

---

## comment-thread — 댓글 스레드 (Comment Thread)

> 답글이 달리는 대화

댓글 아래에 한 단계까지 답글을 들여 써 보여 주는 패턴입니다. 답글은 답글 2개 보기 뒤에 접어 두고, 답글 버튼을 누르면 그 댓글 바로 아래에 입력칸이 열립니다.

- 다른 이름: 답글, 대댓글, replies, threaded comments
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/comment-thread

**언제 쓰나**
- 게시물, 문서의 댓글
- 누가 누구에게 답했는지 알아야 할 때
- 댓글이 많아 접어 둘 필요가 있을 때

**쓰면 안 될 때**
- 실시간 대화(채팅 사용)
- 답글의 답글이 깊어지는 토론(평평한 목록과 인용 사용)
- 댓글이 거의 없는 화면

**대안 패턴**
- 멘션 (`mention` → reaction-share.md): 답글 대신 사람을 부를 때
- 아코디언 (`accordion` → disclosure.md): 내용을 접고 펼칠 때

**접근성 체크**
- 댓글마다 article이고 작성자 이름으로 이름을 붙입니다.
- 답글 보기와 답글 버튼은 aria-expanded를 가집니다.
- 답글 입력칸이 열리면 포커스가 갑니다.
- 들여쓰기 외에 선으로도 답글을 구분합니다.

**핵심 코드**
- 구현 키워드: article, aria-expanded, Nested list
- 컴포넌트: `templates/comment-thread/CommentThread.tsx`
- 사용 예: `templates/comment-thread/CommentThreadDemo.tsx`
- 내보내는 것: CommentThread

```tsx
export interface CommentThreadProps {
  readonly comments: readonly ThreadComment[];
  readonly onReply: (parentId: string, body: string) => void;
  readonly replyLabel?: string;
  readonly showRepliesLabel?: (count: number) => string;
  readonly hideRepliesLabel?: string;
  readonly placeholder?: string;
  readonly sendLabel?: string;
}
```

---

## emoji-rating — 이모지 평가 (Emoji Rating)

> 만족도를 순서 있는 얼굴로 입력

찡그린 얼굴부터 웃는 얼굴까지 다섯 표정을 순서대로 놓은 만족도 입력입니다. 표정마다 매우 불만족부터 매우 만족까지 글자 이름이 있어 얼굴을 읽지 않아도 뜻이 분명합니다.

- 다른 이름: 표정 평가, 만족도 얼굴, smiley rating, CSAT faces
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/emoji-rating

**언제 쓰나**
- 배송, 상담처럼 한 번의 경험 만족도
- 가볍고 빠른 응답이 필요할 때
- 다섯 단계로 충분할 때

**쓰면 안 될 때**
- 정밀한 점수가 필요할 때(NPS, 평점 슬라이더 사용)
- 진지한 의료, 금융 상담
- 얼굴 표정이 문화마다 다르게 읽힐 수 있는 곳에서 글자 없이

**대안 패턴**
- 별점 (`star-rating` → reaction-share.md): 공개 평점으로 쓸 때
- 도움이 됐나요 (`thumbs-feedback` → reaction-share.md): 두 가지로 충분할 때

**접근성 체크**
- 라디오 버튼이라 방향키로 고르고 이름은 매우 불만족~매우 만족입니다.
- 얼굴 그림은 aria-hidden입니다.
- 고른 얼굴은 색과 크기 둘 다로 보여 줍니다.
- 고른 결과를 글자로 함께 보여 줍니다.

**핵심 코드**
- 구현 키워드: radio, SVG, CSAT
- 컴포넌트: `templates/emoji-rating/EmojiRating.tsx`
- 사용 예: `templates/emoji-rating/EmojiRatingDemo.tsx`
- 내보내는 것: EmojiRating

```tsx
export interface EmojiRatingProps {
  readonly question: string;
  readonly value: number | null;
  readonly onChange: (value: number) => void;
  /** Five labels from worst to best. */
  readonly labels: readonly [string, string, string, string, string];
}
```

---

## written-review — 리뷰 (Written Review)

> 별점과 함께 경험을 글로 남기기

별점과 후기 글을 함께 받는 작성 폼입니다. 글자 수 규칙과 현재 글자 수를 쓰는 동안 보여 주고, 제출할 때 확인해 첫 번째 문제로 포커스를 옮깁니다.

- 다른 이름: 후기 쓰기, 리뷰 작성, write a review, review form
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/written-review

**언제 쓰나**
- 구매나 이용을 마친 뒤의 후기
- 다른 사람에게 도움이 될 경험을 모을 때
- 별점만으로는 이유를 알 수 없을 때

**쓰면 안 될 때**
- 빠른 만족도 조사(이모지 평가 사용)
- 쓰기 전에 버튼을 막아 두는 설계
- 후기를 써야만 다음으로 넘어가게 할 때

**대안 패턴**
- 평가 태그 (`rating-tags` → reaction-share.md): 글 대신 칩으로 이유를 받을 때
- 별점 (`star-rating` → reaction-share.md): 점수만 받을 때

**접근성 체크**
- 별점은 라디오 버튼 묶음이고 빠뜨리면 오류를 fieldset에 연결합니다.
- 글 칸은 규칙과 글자 수를 aria-describedby로 묶습니다.
- 제출 때 첫 문제로 포커스를 옮깁니다.
- 버튼은 늘 누를 수 있어 무엇이 빠졌는지 알려 줍니다.

**핵심 코드**
- 구현 키워드: Form validation, aria-describedby, radio
- 컴포넌트: `templates/written-review/WrittenReview.tsx`
- 사용 예: `templates/written-review/WrittenReviewDemo.tsx`
- 내보내는 것: WrittenReview

```tsx
export interface WrittenReviewProps {
  readonly onSubmit: (review: { stars: number; body: string }) => void;
  readonly minLength?: number;
  readonly maxLength?: number;
  readonly placeholder?: string;
  readonly labels?: {
    readonly stars: string;
    readonly body: string;
    readonly submit: string;
    readonly needStars: string;
    readonly hint: (min: number) => string;
  };
}
```

---

## rating-slider — 평점 슬라이더 (Rating Slider)

> 범위 안에서 만족도 점수 입력

0부터 10까지의 범위를 끌어 점수를 고르는 입력입니다. 손잡이 위에 지금 점수를 띄우고, 양 끝 아래에 뜻을 적어 숫자의 방향을 알려 줍니다.

- 다른 이름: 만족도 슬라이더, 점수 슬라이더, rating range, score slider
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/rating-slider

**언제 쓰나**
- 수업, 상담처럼 촘촘한 만족도
- 대략적인 위치를 빠르게 고를 때
- 양 끝의 뜻이 분명할 때

**쓰면 안 될 때**
- 정확한 숫자를 골라야 할 때(NPS 점수처럼 버튼 사용)
- 다섯 단계로 충분할 때(별점 사용)
- 작은 터치 화면에서 정밀하게

**대안 패턴**
- NPS 점수 (`nps-scale` → reaction-share.md): 숫자 버튼으로 고를 때
- 범위 슬라이더 (`range-slider` → selection.md): 최소와 최대 두 값을 고를 때

**접근성 체크**
- 기본 range 입력이라 방향키로 1점씩 움직입니다.
- aria-valuetext로 8점처럼 읽힙니다.
- 점수 말풍선은 aria-hidden이고 같은 값을 읽어 줍니다.
- 양 끝 뜻을 글자로 둡니다.

**핵심 코드**
- 구현 키워드: input range, aria-valuetext, Survey
- 컴포넌트: `templates/rating-slider/RatingSlider.tsx`
- 사용 예: `templates/rating-slider/RatingSliderDemo.tsx`
- 내보내는 것: RatingSlider

```tsx
export interface RatingSliderProps {
  readonly label: string;
  readonly value: number;
  readonly onChange: (value: number) => void;
  readonly min?: number;
  readonly max?: number;
  readonly lowLabel: string;
  readonly highLabel: string;
  readonly format?: (value: number) => string;
}
```

---

## rating-tags — 평가 태그 (Rating Tags)

> 별점과 함께 평가 이유를 고르기

별점을 고른 뒤 친절해요, 빨라요처럼 이유 칩을 눌러 고르게 하는 패턴입니다. 높은 점수에는 좋았던 점, 낮은 점수에는 아쉬운 점을 보여 주고, 글쓰기는 선택으로 둡니다.

- 다른 이름: 평가 이유, 칭찬 태그, feedback chips, review tags
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/rating-tags

**언제 쓰나**
- 택시, 배달처럼 평가 이유가 몇 가지로 모이는 서비스
- 한 번에 빠르게 이유를 받고 싶을 때
- 이유를 모아 통계를 낼 때

**쓰면 안 될 때**
- 이유가 다양해 칩으로 담기 어려울 때(리뷰 사용)
- 점수와 상관없이 같은 칩을 보여 줄 때
- 칩을 꼭 골라야 넘어가게 할 때

**대안 패턴**
- 리뷰 (`written-review` → reaction-share.md): 글로 자세히 받을 때
- 필터 칩 (`filter-chip` → selection.md): 목록을 거르는 칩

**접근성 체크**
- 칩은 aria-pressed 토글이고 고르면 체크 표시도 붙습니다.
- 칩 묶음에 좋았던 점처럼 이름을 붙입니다.
- 별점은 라디오 버튼이라 키보드로 고릅니다.
- 점수가 좋음과 나쁨을 넘나들면 고른 칩을 비웁니다.

**핵심 코드**
- 구현 키워드: aria-pressed, Chips, radio
- 컴포넌트: `templates/rating-tags/RatingTags.tsx`
- 사용 예: `templates/rating-tags/RatingTagsDemo.tsx`
- 내보내는 것: RatingTags

```tsx
export interface RatingTagsProps {
  readonly label: string;
  /** Tags that fit the chosen score (praise for high, problems for low). */
  readonly tags: readonly string[];
  readonly selected: readonly string[];
  readonly onChange: (selected: readonly string[]) => void;
}
```

---

## rating-badge — 평점 배지 (Rating Badge)

> 카드에서 평점과 평가 개수 요약

카드나 목록에 별 하나와 평점, 리뷰 수를 짧게 붙이는 표시입니다. 리뷰 수를 함께 보여 줘 7개 리뷰의 4.9와 1,284개 리뷰의 4.6을 구분할 수 있게 합니다.

- 다른 이름: 평점 표시, 별점 요약, rating label, review count
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/rating-badge

**언제 쓰나**
- 상품, 가게 카드와 검색 결과
- 정렬이나 비교의 근거로 평점을 보여 줄 때
- 좁은 자리에 평점을 넣어야 할 때

**쓰면 안 될 때**
- 점수 분포가 중요할 때(평점 요약 사용)
- 리뷰 수 없이 평점만 보여 줄 때
- 평점을 입력받을 때(별점 사용)

**대안 패턴**
- 평점 요약 (`rating-summary` → reaction-share.md): 분포까지 보여 줄 때
- 배지 (`badge` → indicator.md): 상태나 개수 표시

**접근성 체크**
- 화면 읽기에는 평점 5점 만점에 4.6점, 리뷰 1,284개처럼 한 문장으로 읽힙니다.
- 별 기호와 숫자는 aria-hidden입니다.
- 숫자는 tabular-nums로 맞춥니다.
- 정렬 버튼은 aria-pressed로 현재 기준을 알립니다.

**핵심 코드**
- 구현 키워드: sr-only, tabular-nums, Cards
- 컴포넌트: `templates/rating-badge/RatingBadge.tsx`
- 사용 예: `templates/rating-badge/RatingBadgeDemo.tsx`
- 내보내는 것: RatingBadge

```tsx
export interface RatingBadgeProps {
  readonly score: number;
  readonly count: number;
  readonly max?: number;
  /** Spoken summary, e.g. "평점 5점 만점에 4.6점, 리뷰 1,284개". */
  readonly label?: (score: number, max: number, count: number) => string;
}
```

---

## wishlist-bookmark — 찜과 북마크 (Wishlist / Bookmark)

> 나중에 볼 항목을 내 목록에 저장

상품이나 글을 나만 보는 목록에 저장하는 토글입니다. 공개 반응인 좋아요와 달리 내 목록에 담기므로, 목록 개수와 담았다는 짧은 안내를 함께 보여 줍니다.

- 다른 이름: 찜하기, 북마크, 저장, save for later, wishlist
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/wishlist-bookmark

**언제 쓰나**
- 쇼핑, 숙소처럼 비교하고 나중에 고르는 서비스
- 다시 찾기 어려운 콘텐츠
- 목록을 따로 볼 수 있을 때

**쓰면 안 될 때**
- 다른 사람에게 보이는 공감(좋아요 사용)
- 저장한 것을 볼 곳이 없을 때
- 장바구니처럼 구매 단계가 다를 때

**대안 패턴**
- 좋아요 (`like-button` → reaction-share.md): 공개적으로 공감할 때
- 마이크로 인터랙션 (`micro-interaction` → motion.md): 저장 버튼의 작은 반응

**접근성 체크**
- aria-pressed와 함께 이름에 상품 이름과 찜하기, 찜 해제를 넣습니다.
- 결과는 role=status로 알립니다.
- 하트는 aria-hidden입니다.
- 버튼은 사진 위에서도 보이도록 흰 바탕을 둡니다.

**핵심 코드**
- 구현 키워드: aria-pressed, role=status, Saved list
- 컴포넌트: `templates/wishlist-bookmark/WishlistButton.tsx`
- 사용 예: `templates/wishlist-bookmark/WishlistButtonDemo.tsx`
- 내보내는 것: WishlistButton

```tsx
export interface WishlistButtonProps {
  readonly saved: boolean;
  readonly onToggle: (saved: boolean) => void;
  /** Item name, so the button reads "린넨 셔츠 찜하기". */
  readonly itemName: string;
  readonly addLabel?: string;
  readonly removeLabel?: string;
}
```

---

## qr-sharing — QR 공유 (QR Sharing)

> 카메라로 읽는 코드로 링크 전달

옆에 있는 사람이 카메라로 찍으면 링크가 열리는 QR 코드를 보여 주는 패턴입니다. 짧은 링크용 인코더를 컴포넌트 안에 넣어 라이브러리 없이 만들고, 읽지 못하는 사람을 위해 주소도 글자로 함께 둡니다.

- 다른 이름: QR 코드, 큐알 초대, QR code share, scan to join
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/qr-sharing

**언제 쓰나**
- 모임, 행사처럼 같은 자리에 있는 사람에게 링크를 넘길 때
- 화면을 보여 주는 쪽이 데스크톱일 때
- 입력하기 긴 주소

**쓰면 안 될 때**
- 멀리 있는 사람에게 보낼 때(공유 시트 사용)
- 42바이트를 넘는 긴 주소(라이브러리 사용 또는 주소 줄이기)
- 코드만 있고 주소를 숨길 때

**대안 패턴**
- 공유 시트 (`share-sheet` → reaction-share.md): 기기 앱으로 보낼 때
- 근처 공유 (`nearby-share` → reaction-share.md): 가까운 기기로 바로 보낼 때

**접근성 체크**
- QR 코드는 role=img와 이름(모임 초대 QR 코드)을 가집니다.
- 같은 주소를 글자로 함께 보여 줍니다.
- 읽기 쉽도록 흰 바탕과 여백 4칸을 둡니다.
- 코드 크기는 144px 이상으로 둡니다.

**핵심 코드**
- 구현 키워드: QR code, SVG, role=img
- 컴포넌트: `templates/qr-sharing/QrShare.tsx`
- 사용 예: `templates/qr-sharing/QrShareDemo.tsx`
- 내보내는 것: encodeQr, QrShare

```tsx
export interface QrShareProps {
  readonly url: string;
  /** Spoken name, e.g. "초대 링크 QR 코드". */
  readonly label: string;
  readonly size?: number;
}
```

---

## send-forward — 보내기와 전달 (Send / Forward)

> 기존 항목을 다른 사람에게 전달

사진이나 메시지를 앱 안의 다른 사람에게 보내는 고르기 창입니다. 이름으로 찾아 여러 명을 체크하고, 덧붙일 말을 쓴 뒤 몇 명에게 보내는지 적힌 버튼으로 보냅니다.

- 다른 이름: 전달하기, 다른 사람에게 보내기, forward message, send to
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/send-forward

**언제 쓰나**
- 메신저, 협업 도구 안에서 항목을 옮겨 보낼 때
- 여러 명에게 한 번에 보낼 때
- 받는 사람이 앱 안에 있을 때

**쓰면 안 될 때**
- 앱 밖으로 보낼 때(공유 시트 사용)
- 내 피드에 다시 올릴 때(리포스트 사용)
- 받는 사람이 수백 명일 때

**대안 패턴**
- 공유 시트 (`share-sheet` → reaction-share.md): 기기 앱으로 보낼 때
- 리포스트 (`repost` → reaction-share.md): 내 피드에 다시 올릴 때

**접근성 체크**
- 받는 사람 목록은 fieldset과 체크박스로 만듭니다.
- 검색과 메시지 칸에 이름을 붙입니다.
- 보낼 사람이 없으면 버튼을 비활성으로 둡니다.
- 결과는 role=status로 알립니다.

**핵심 코드**
- 구현 키워드: Checkbox list, Search, role=dialog
- 컴포넌트: `templates/send-forward/ForwardDialog.tsx`
- 사용 예: `templates/send-forward/ForwardDialogDemo.tsx`
- 내보내는 것: ForwardDialog

```tsx
export interface ForwardDialogProps {
  readonly title: string;
  readonly contacts: readonly ForwardContact[];
  readonly onSend: (ids: readonly string[], note: string) => void;
  readonly onClose: () => void;
  readonly searchLabel?: string;
  readonly noteLabel?: string;
  readonly sendLabel?: (count: number) => string;
  readonly closeLabel?: string;
}
```

---

## repost — 리포스트 (Repost)

> 기존 게시물을 내 피드에 다시 공유

리포스트 버튼을 누르면 그대로 다시 올리기와 내 말을 덧붙여 인용하기 두 가지를 고르는 메뉴가 열리는 패턴입니다. 이미 리포스트했다면 같은 메뉴에서 취소할 수 있습니다.

- 다른 이름: 리트윗, 재공유, retweet, quote post
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/repost

**언제 쓰나**
- 팔로워가 있는 피드형 서비스
- 다른 사람의 글을 내 구독자에게 보여 줄 때
- 의견을 덧붙여 다시 올릴 때

**쓰면 안 될 때**
- 특정 사람에게만 보낼 때(보내기와 전달 사용)
- 피드가 없는 서비스
- 한 번에 바로 올려 실수하기 쉬운 설계

**대안 패턴**
- 보내기와 전달 (`send-forward` → reaction-share.md): 특정 사람에게 보낼 때
- 공유 시트 (`share-sheet` → reaction-share.md): 앱 밖으로 보낼 때

**접근성 체크**
- 버튼은 aria-haspopup=menu와 aria-expanded를 가집니다.
- 메뉴가 열리면 첫 항목에 포커스가 가고 Esc로 닫힙니다.
- 버튼 이름에 리포스트와 개수가 들어 있습니다.
- 결과는 role=status로 알립니다.

**핵심 코드**
- 구현 키워드: menu, aria-haspopup, role=status
- 컴포넌트: `templates/repost/RepostMenu.tsx`
- 사용 예: `templates/repost/RepostMenuDemo.tsx`
- 내보내는 것: RepostMenu

```tsx
export interface RepostMenuProps {
  readonly reposted: boolean;
  readonly count: number;
  readonly onRepost: (reposted: boolean) => void;
  readonly onQuote: () => void;
  readonly labels?: {
    readonly button: string;
    readonly repost: string;
    readonly undo: string;
    readonly quote: string;
  };
}
```

---

## nearby-share — 근처 공유 (Nearby Share)

> 가까운 기기로 바로 보내기

주변에서 찾은 기기가 하나씩 나타나고, 고르면 상대가 수락하기를 기다렸다가 보냈어요나 거절됨을 알리는 흐름입니다. 기기 찾기는 운영체제가 하고 이 컴포넌트는 그 결과를 보여 주는 화면입니다.

- 다른 이름: 주변 기기 공유, 에어드롭, nearby devices, local share
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/nearby-share

**언제 쓰나**
- 사진, 파일을 옆 사람의 기기로 보낼 때
- 인터넷 없이 가까이서 보낼 때
- 받는 사람이 수락해야 할 때

**쓰면 안 될 때**
- 멀리 있는 사람(보내기와 전달 사용)
- 기기 목록을 앱이 알 수 없는 웹 환경에서 흉내만 낼 때
- 수락 없이 바로 보내는 설계

**대안 패턴**
- QR 공유 (`qr-sharing` → reaction-share.md): 카메라로 링크를 넘길 때
- 공유 시트 (`share-sheet` → reaction-share.md): 기기 공유 기능을 그대로 쓸 때

**접근성 체크**
- 찾는 중이라는 안내는 aria-live로 알립니다.
- 기기 버튼마다 이름이 있고 상태를 aria-describedby로 연결합니다.
- 기다리는 동안 다른 기기 버튼을 비활성으로 둡니다.
- 나타나는 효과는 동작 줄이기에서 생략합니다.

**핵심 코드**
- 구현 키워드: aria-live, aria-describedby, Reduced motion
- 컴포넌트: `templates/nearby-share/NearbyShare.tsx`
- 사용 예: `templates/nearby-share/NearbyShareDemo.tsx`
- 내보내는 것: NearbyShare

```tsx
export interface NearbyShareProps {
  readonly title: string;
  readonly devices: readonly NearbyDevice[];
  readonly searching: boolean;
  readonly target: string | null;
  readonly status: NearbyStatus;
  readonly onPick: (id: string) => void;
  readonly labels?: {
    readonly searching: string;
    readonly waiting: string;
    readonly sent: string;
    readonly declined: string;
  };
}
```
