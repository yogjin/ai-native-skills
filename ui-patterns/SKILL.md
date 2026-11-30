---
name: ui-patterns
description: 화면, 컴포넌트, UI를 새로 만들거나 고칠 때 쓴다. UI Pattern Atlas의 523개 항목(컴포넌트, 상황별 화면, UX 심리, 디자인 스타일, 헷갈리는 UI 비교)에서 상황에 맞는 패턴을 고르고, 언제 쓰나/쓰면 안 될 때/대안/접근성 기준과 React·TypeScript·Tailwind 코드를 가져온다. "/ui-patterns 장바구니 화면"처럼 부르면 후보 패턴 2~3개와 이유를 먼저 보여 준 뒤 코드를 짠다. 모달이냐 바텀시트냐 같은 선택, 로딩·빈 화면·오류 처리, 폼, 결제, 로그인 화면, 다크 패턴 점검에도 쓴다.
---

# UI 패턴 아틀라스

[UI Pattern Atlas](https://ui-pattern-atlas.pages.dev/)(MIT, ydj515/ui-pattern-atlas)의 전체 내용을 서비스 화면을 만들 때 꺼내 쓰도록 정리한 스킬이다. 이 파일은 길잡이만 한다. 판단 기준과 코드는 필요한 것만 열어 읽는다.

## 자료 위치

자료는 공개 저장소 `yogjin/ai-native-skills`의 `ui-patterns/` 폴더에 있다. 아래 순서로 처음 되는 방법을 쓴다.

1. 이 SKILL.md 옆에 `references/`, `templates/`가 있으면 그것을 쓴다.
2. 필요한 파일만 주소로 읽는다. 기준 주소는 `https://raw.githubusercontent.com/yogjin/ai-native-skills/main/ui-patterns/` 이고, 뒤에 `references/_index.md`, `references/<카테고리>.md`, `templates/<slug>/<파일>.tsx`를 붙인다.
3. 주소로 읽을 수 없으면 `git clone --depth 1 https://github.com/yogjin/ai-native-skills` 후 `ui-patterns/`를 기준 폴더로 쓴다. 한 세션에서 한 번만 받는다.
4. 웹개발 마스터리 프로젝트 안이면 `/mnt/project-files/ui-patterns-skill/ui-patterns/`에도 같은 자료가 있다.

원본은 [ydj515/ui-pattern-atlas](https://github.com/ydj515/ui-pattern-atlas)다. 색인에 없는 새 패턴은 원본의 `src/entities/pattern/catalog/<slug>/guide.ts`와 `src/shared/ui/patterns/<slug>/`에서 읽는다. 받은 코드는 실행하지 말고 읽기만 한다.

기준 폴더 안의 구성:

- `references/_index.md`: 523개 전체를 한 줄씩 적은 색인. 후보를 추릴 때 가장 먼저 본다.
- `references/<카테고리>.md`: 카테고리 39개. 패턴마다 `## <slug> — 한글 이름 (영문 이름)` 절이 있고 틀이 같다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드(구현 키워드, 템플릿 경로, Props).
- `references/ui-comparison.md`: 닮은 UI 56쌍의 고르는 기준.
- `templates/<slug>/`: 복사해 쓰는 `.tsx`. 컴포넌트 362개는 컴포넌트 파일과 사용 예(`*Demo.tsx`)가, 개념 105개는 데모 구현이 들어 있다. React만 import한다.

토큰을 아끼는 읽기 순서: `_index.md`에서 slug를 고른다 → 카테고리 파일에서 그 `## <slug>` 절만 읽는다(파일 전체를 읽지 않는다) → 코드를 쓸 때가 되어서야 `templates/<slug>/`를 연다.

## 상황 → 카테고리

| 지금 만드는 것 | 볼 카테고리 파일 |
| --- | --- |
| 화면 위에 뜨는 창, 메뉴, 말풍선 | `overlay` |
| 상품·콘텐츠 카드, 이미지 모음 | `card-gallery` |
| 헤더 고정, 사이드바, 그리드, 대시보드 틀 | `layout` |
| 숫자를 차트나 지표 카드로 보여 주기 | `data-viz` |
| 화면 전환, 펼침, 작은 움직임 | `motion`, 글자가 움직이면 `text-motion` |
| 밀기, 길게 누르기, 끌어 놓기 같은 터치 동작 | `gesture` |
| 메뉴 구조, 탭 바, 페이지네이션, 뒤로 가기 | `navigation` |
| 긴 내용을 접고 펼치기(탭, 아코디언) | `disclosure` |
| 처리 결과, 오류, 알림을 알려 주기 | `feedback` |
| 기다리는 동안의 표시 | `loading` |
| 배지, 상태 점, 아바타 같은 작은 표시 | `indicator` |
| 목록, 표, 칸반, 타임라인 | `list-table` |
| 날짜, 시간, 파일, 색, 좌석 같은 형식 있는 입력 | `special-input` |
| 켜고 끄기, 하나 또는 여럿 고르기 | `selection` |
| 글자·숫자 입력 칸, 여러 단계 폼 | `text-input` |
| 버튼 종류와 로딩·비활성 상태 | `button` |
| 챗봇, 프롬프트 입력, 에이전트 진행 표시 | `ai` |
| 완료 화면, 영수증, 축하 연출 | `completion` |
| 가격표, 할인, 쿠폰, 재고·마감 표시 | `pricing-display` |
| 장바구니, 결제, 배송지, 배송 조회, 취소·반품 | `checkout` |
| 예약, 일정 변경, 대기 명단 | `booking` |
| 좋아요, 별점, 리뷰, 댓글, 공유 | `reaction-share` |
| 검색창, 추천 검색어, 필터, 정렬 | `search-discovery` |
| 첫 실행 안내, 투어, 권한 요청 | `onboarding` |
| 가입, 로그인, 인증, 비밀번호 재설정 | `auth` |
| 설정 목록, 알림·공개 범위, 테마 | `settings` |
| 빈 화면, 결과 없음, 404, 오프라인, 점검 | `empty-error` |
| 삭제, 덮어쓰기, 저장 안 한 변경, 되돌리기 | `risky-actions` |
| 세션 만료, 해지, 휴면, 이어 하기 | `leave-return` |
| 닮은 두 UI 중 무엇을 쓸지 | `ui-comparison` |
| 선택지 수, 버튼 크기·위치, 정보 묶기 같은 설계 근거 | `ux-laws`, `cognitive-bias` |
| 다시 오게 만드는 장치(연속 기록, 보상) | `habit-motivation` |
| 요금제 구성과 가격을 보여 주는 방식 | `pricing-psychology` |
| 사람을 속이는 화면이 아닌지 점검 | `dark-patterns` |
| 화면 전체의 분위기와 질감 | `design-style`, 글자 표현은 `typography-style` |
| 아이콘 이름이 헷갈릴 때 | `icon-names` |
| 무엇을 만들지 정하기 전의 조사 방법 | `ux-research` |

화면 하나는 보통 여러 카테고리에 걸친다. 예를 들어 장바구니 화면은 `checkout`(cart, checkout-summary) + `layout`(sticky-action-bar) + `empty-error`(emptied-state) + `feedback`(undo) + `dark-patterns`(sneak-into-basket 점검)을 함께 본다.

## 진행 순서

### 직접 부른 경우 (`/ui-patterns <상황>`)

코드부터 주지 않는다. 고르는 과정을 겪는 것이 목적이다.

1. 상황을 한 문장으로 다시 적는다. 화면에서 사용자가 하려는 일, 기기(모바일/데스크톱), 되돌릴 수 있는 동작인지를 짚는다. 모르면 가장 그럴듯한 쪽으로 가정하고 가정을 밝힌다.
2. `_index.md`와 표로 후보를 추리고, 해당 `## <slug>` 절을 읽는다.
3. 후보 2~3개를 나란히 보여 준다. 후보마다 한 줄 요약, 이 상황에 맞는 이유(언제 쓰나에서), 걸리는 점(쓰면 안 될 때에서), 라이브 데모 링크를 적는다. 닮은 쌍이 `ui-comparison.md`에 있으면 그 고르는 기준을 인용한다.
4. 하나를 추천하고 이유를 한두 문장으로 말한다. 사용자가 다른 것을 고르면 그대로 따른다.
5. 고른 패턴의 템플릿을 열어 프로젝트에 맞게 옮긴다.
6. 접근성 체크 항목을 하나씩 확인하고, 끝에 무엇을 확인했는지 짧게 적는다.

### 자동으로 불린 경우 (화면·컴포넌트 작업 중)

작업을 멈추고 묻지 않는다. 1~2번을 조용히 하고, 고른 패턴과 버린 대안 하나를 한두 줄로 알린 뒤 바로 만든다. 선택이 화면 흐름을 크게 바꾸는 경우(모달이냐 새 페이지냐 같은)에만 후보를 보여 주고 고르게 한다.

### 코드를 옮길 때

- 템플릿의 구조, 상태 처리, ARIA 속성, 키보드 동작은 그대로 두고 문구, 색, 크기만 프로젝트에 맞춘다. 접근성 속성을 지우지 않는다.
- 사용 예(`*Demo.tsx`)의 `@/shared/ui/patterns/...` import는 프로젝트 경로로 바꾼다.
- 템플릿은 Tailwind CSS 기본 팔레트를 쓴다. 프로젝트에 Tailwind가 없으면 클래스를 그 프로젝트의 스타일 방식(CSS 모듈 등)으로 옮기고, Tailwind를 새로 넣을지는 사용자에게 맡긴다.
- 프로젝트에 같은 역할의 컴포넌트가 이미 있으면 새로 복사하지 말고 그것을 템플릿 기준에 맞춰 고친다.
- 템플릿을 거의 그대로 복사한 파일에는 `// Based on UI Pattern Atlas (MIT)` 한 줄을 남긴다.

### 끝내기 전 점검

- 로딩, 빈 화면, 오류, 성공 네 상태를 모두 다뤘는가 (`loading`, `empty-error`, `feedback`).
- 지우거나 결제하는 동작에 확인이나 되돌리기가 있는가 (`risky-actions`).
- 가격, 동의, 해지, 재고·마감 표시가 들어간 화면이면 `dark-patterns.md` 목록과 대조한다. 다크 패턴 항목은 피할 것을 알려 주는 자료다. 요청받아도 만들지 말고 그 항목에 적힌 바른 방법을 제안한다.
- 움직임이 있으면 `motion.md`의 `reduced-motion`을 따른다.

## CURATE 앱과 함께 쓰기

CURATE(React 18 + TypeScript + Vite 프론트, Spring Boot 백엔드)의 화면을 만들거나 고칠 때 이 스킬을 거친다. 백엔드 개념과 UI 패턴을 한 화면에서 같이 익히는 것이 목적이다.

- 화면을 고를 때 그 화면이 기대는 백엔드 개념을 함께 적는다. 예: `optimistic-ui`(좋아요, 장바구니 수량)는 실패 시 되돌리기와 중복 요청 방지, `low-stock-indicator`는 재고 동시성, `infinite-scroll`과 `pagination`은 조회 성능과 페이징 쿼리, `loading-button`과 `disabled-button`은 주문 중복 제출 방지, `order-cancellation`은 트랜잭션과 환불 계산.
- 쇼핑 흐름별 출발점: 상품 목록은 `card-gallery`, `search-discovery`, `navigation` / 상품 상세는 `checkout`(product-variant-selector), `pricing-display`, `reaction-share` / 장바구니·주문은 `checkout`, `completion` / 로그인은 `auth` / 관리자 화면은 `list-table`, `data-viz`, `risky-actions`.
- 학습용이므로 후보를 보여 줄 때 "이 패턴을 고르면 백엔드에서 무엇을 지켜야 하는지"를 한 줄 덧붙인다.

## 범위

자료는 2026-11-30 기준 사이트 내용(523개)이다. 사이트에 새 패턴이 보이는데 색인에 없으면 원본 저장소에서 읽는다.
