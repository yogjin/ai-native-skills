# 글자 스타일 (typography-style)

같은 문구로 글자 형태와 질감의 차이를 비교. 구분: 개념. 항목 27개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `acid-graphic` 애시드 그래픽: 형광에 가까운 색과 거칠게 변형한 형태
- `glitch` 글리치: 채널 어긋남과 끊긴 획으로 디지털 오류를 표현
- `inflated-three-d` 인플레이트 3D: 공기를 넣은 듯 부풀고 둥근 입체 글자
- `bauhaus` 바우하우스: 원과 직선 등 기하학 형태를 활용한 글자
- `art-deco` 아르데코: 대칭과 장식적인 기하학 선을 강조
- `outline` 아웃라인: 내부보다 글자 외곽선으로 형태를 강조
- `monospace` 모노스페이스: 글자의 폭을 일정하게 배치
- `hand-lettering` 핸드레터링: 손으로 그린 획이나 글자 배치를 활용
- `minimal-typography` 미니멀 타이포그래피: 여백과 글자 대비로 핵심 문구를 드러냄
- `brutalist-typography` 브루털리즘 타이포그래피: 크고 거친 글자와 강한 절단·겹침
- `neo-brutalist-typography` 네오 브루털리즘 타이포그래피: 두꺼운 테두리와 강한 대비를 제목과 라벨에 적용
- `swiss-style` 스위스 스타일: 규칙적인 그리드와 정렬로 정보 위계를 구성
- `editorial-typography` 에디토리얼: 제목·본문 대비와 여백으로 지면의 읽는 순서 구성
- `chunky` 청키: 묵직하고 두꺼운 획으로 덩어리감 강조
- `retro-groovy` 레트로 그루비: 두껍고 물결치는 획과 부드러운 곡선
- `chrome-typography` Y2K 크롬: 금속 반사와 광택을 활용한 글자
- `pixel-typography` 픽셀: 픽셀 격자에 맞춘 계단 모양의 획
- `kinetic-typography` 키네틱: 움직임과 속도로 문장의 의미나 리듬 강조
- `neon-sign` 네온 사인: 발광하는 튜브와 같은 외곽과 번짐
- `graffiti` 그래피티: 손글씨와 스프레이 벽화의 자유로운 획
- `blackletter` 블랙레터: 각진 획과 장식이 들어간 서체
- `stencil` 스텐실: 판으로 찍어 낸 듯 획을 일부 끊어서 표현
- `comic-pop-art` 코믹 팝아트: 굵은 외곽선과 망점, 만화 효과선
- `cutout-collage` 콜라주: 다른 글자 조각과 종이 질감을 한 문구로 조합
- `three-d-extrude` 3D 돌출: 글자를 뒤로 연장해 깊이와 옆면 표시
- `gradient-typography` 그라데이션: 글자 안에서 색이나 밝기가 점진적으로 변화
- `emboss` 엠보싱: 빛과 그림자로 표면에 글자가 솟아오른 느낌

---
## acid-graphic — 애시드 그래픽 (Acid Graphic)

> 형광에 가까운 색과 거칠게 변형한 형태

형광에 가까운 라임, 마젠타 색과 늘이고 기울인 형태로 1990년대 레이브 포스터 같은 강렬함을 주는 스타일입니다. 이 예시는 세로로 늘이고 기울인 글자에 번지는 빛과 어긋난 색 그림자를 더했습니다.

- 다른 이름: 애시드, 애시드 타이포, acid design
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/acid-graphic

**언제 쓰나**
- 음악, 패션, 파티 행사 포스터
- 젊고 실험적인 브랜드의 큰 제목
- 짧은 단어 하나를 강하게 보여 줄 때

**쓰면 안 될 때**
- 긴 본문이나 안내 글
- 신뢰가 중요한 금융, 공공 화면
- 형광색 위에 작은 글을 둘 때

**대안 패턴**
- 글리치 (`glitch` → typography-style.md): 디지털 오류 느낌
- 네온 사인 (`neon-sign` → typography-style.md): 빛나는 외곽

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Acid Graphic
- 데모 구현: `templates/acid-graphic/AcidGraphicDemo.tsx`

---

## glitch — 글리치 (Glitch)

> 채널 어긋남과 끊긴 획으로 디지털 오류를 표현

빨강과 청록 채널이 어긋나고 일부 구간이 잘려 나간 듯 보이게 해 화면 오류를 연출하는 스타일입니다. 같은 글자를 두 번 더 겹치고 위치와 잘림 영역을 다르게 줍니다.

- 다른 이름: 글리치 효과, RGB 분리, glitch text
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/glitch

**언제 쓰나**
- 게임, 테크, 사이버 분위기의 제목
- 오류나 해킹을 주제로 한 연출
- 짧은 단어

**쓰면 안 될 때**
- 실제 오류 메시지(진짜 문제로 오해)
- 긴 문장
- 움직이는 글리치를 계속 반복할 때

**대안 패턴**
- 애시드 그래픽 (`acid-graphic` → typography-style.md): 강렬한 형광색
- 키네틱 (`kinetic-typography` → typography-style.md): 움직임으로 강조

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Glitch
- 데모 구현: `templates/glitch/GlitchDemo.tsx`

---

## inflated-three-d — 인플레이트 3D (Inflated 3D)

> 공기를 넣은 듯 부풀고 둥근 입체 글자

글자에 공기를 넣은 듯 둥글고 통통한 입체감을 주는 스타일입니다. 흰 외곽선과 아래로 쌓은 그림자로 부푼 두께를 표현합니다.

- 다른 이름: 풍선 글자, 부푼 3D, inflated type, puffy letters
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/inflated-three-d

**언제 쓰나**
- 귀엽고 친근한 브랜드 로고, 배너
- 어린이, 간식, 장난감 관련 화면
- 짧은 제목

**쓰면 안 될 때**
- 진지한 정보 화면
- 작은 크기(두께 표현이 뭉개짐)
- 글자가 많은 문단

**대안 패턴**
- 청키 (`chunky` → typography-style.md): 두꺼운 획으로 덩어리감
- 3D 돌출 (`three-d-extrude` → typography-style.md): 옆면을 그린 입체

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Inflated 3D
- 데모 구현: `templates/inflated-three-d/Inflated3DDemo.tsx`

---

## bauhaus — 바우하우스 (Bauhaus)

> 원과 직선 등 기하학 형태를 활용한 글자

원, 사각형, 삼각형 같은 기본 도형과 빨강, 파랑, 노랑 원색을 글자와 함께 배치하는 스타일입니다. 1920년대 독일 디자인 학교 바우하우스의 조형 원리에서 왔습니다.

- 다른 이름: 바우하우스 타이포, 기하학 타이포, Bauhaus type
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/bauhaus
- 이름의 유래: 1919년 독일 바이마르에 문을 연 미술·건축 학교 바우하우스에서 온 이름이에요. '집을 짓는다'는 뜻의 독일어로, 장식보다 기능과 기본 도형을 중시했어요.

**언제 쓰나**
- 전시, 문화 행사 포스터
- 기하학적이고 정돈된 브랜드
- 도형과 글자를 함께 쓰는 표지

**쓰면 안 될 때**
- 도형이 글자를 가려 읽기 어려울 때
- 본문 글
- 원색이 브랜드와 맞지 않을 때

**대안 패턴**
- 스위스 스타일 (`swiss-style` → typography-style.md): 그리드로 정돈한 정보
- 아르데코 (`art-deco` → typography-style.md): 장식적인 기하학 선

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Bauhaus
- 데모 구현: `templates/bauhaus/BauhausDemo.tsx`

---

## art-deco — 아르데코 (Art Deco)

> 대칭과 장식적인 기하학 선을 강조

가늘고 높은 글자, 넓은 자간, 금색과 겹선 장식으로 1920년대 아르데코의 화려함을 표현하는 스타일입니다. 대칭과 반복되는 선이 특징입니다.

- 다른 이름: 아르 데코, 데코 타이포, Art Deco type
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/art-deco
- 이름의 유래: 1925년 파리에서 열린 장식 미술 박람회(Exposition internationale des arts décoratifs)의 이름을 줄여 1960년대부터 부른 말이에요.

**언제 쓰나**
- 호텔, 바, 공연 같은 고급스러운 분위기
- 초대장, 기념 행사
- 짧은 제목

**쓰면 안 될 때**
- 작은 글자(가는 획이 사라짐)
- 빠르게 읽어야 하는 안내
- 가벼운 분위기의 서비스

**대안 패턴**
- 바우하우스 (`bauhaus` → typography-style.md): 원색과 기본 도형
- 에디토리얼 (`editorial-typography` → typography-style.md): 지면 같은 정돈

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Art Deco
- 데모 구현: `templates/art-deco/ArtDecoDemo.tsx`

---

## outline — 아웃라인 (Outline)

> 내부보다 글자 외곽선으로 형태를 강조

글자 속은 비우고 외곽선만 그려 형태를 드러내는 스타일입니다. 굵은 글자에 -webkit-text-stroke를 주어 만들고, 채운 글자와 섞어 강약을 줍니다.

- 다른 이름: 윤곽선 글자, 외곽선 타이포, outline text, stroke text
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/outline

**언제 쓰나**
- 큰 제목에서 강약을 줄 때
- 사진 위에서 가볍게 얹을 때
- 채운 글자와 짝을 이룰 때

**쓰면 안 될 때**
- 작은 크기(선이 얇아 읽기 어려움)
- 본문
- 복잡한 배경 위

**대안 패턴**
- 그라데이션 (`gradient-typography` → typography-style.md): 속을 색으로 채울 때
- 네온 사인 (`neon-sign` → typography-style.md): 빛나는 외곽

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Outline
- 데모 구현: `templates/outline/OutlineTypeDemo.tsx`

---

## monospace — 모노스페이스 (Monospace)

> 글자의 폭을 일정하게 배치

모든 글자를 같은 폭의 칸에 맞춰 놓는 스타일입니다. 코드, 타자기, 표 같은 느낌을 주며, 이 예시는 칸을 선으로 드러내 고정폭을 보여 줍니다.

- 다른 이름: 고정폭 글꼴, 모노 타이포, monospace type, fixed-width
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/monospace
- 이름의 유래: 모든 글자가 같은(mono) 폭(space)을 차지한다는 뜻이에요. 타자기에서 시작돼 지금도 코드 편집기에서 쓰여요.

**언제 쓰나**
- 개발자 도구, 기술 블로그
- 숫자와 코드처럼 자리를 맞춰야 할 때
- 타자기 느낌의 연출

**쓰면 안 될 때**
- 긴 한글 본문(자간이 성기게 보임)
- 부드러운 분위기의 브랜드
- 칸이 내용보다 눈에 띌 때

**대안 패턴**
- 픽셀 (`pixel-typography` → typography-style.md): 격자에 맞춘 획
- 스위스 스타일 (`swiss-style` → typography-style.md): 그리드 정렬

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Monospace
- 데모 구현: `templates/monospace/MonospaceTypeDemo.tsx`

---

## hand-lettering — 핸드레터링 (Hand Lettering)

> 손으로 그린 획이나 글자 배치를 활용

손으로 쓴 듯한 획, 기울기, 밑줄 같은 손맛으로 따뜻하고 개인적인 느낌을 주는 스타일입니다. 이 예시는 필기체 계열 글꼴, 기울임, 손으로 그은 밑줄로 표현합니다.

- 다른 이름: 손글씨, 레터링, hand lettering, handwritten
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/hand-lettering

**언제 쓰나**
- 카페, 공방, 개인 브랜드
- 초대장, 감사 카드
- 짧은 문구

**쓰면 안 될 때**
- 긴 안내 글
- 정확한 정보가 중요한 화면
- 글꼴이 없는 기기에서 대체 글꼴로 어색해질 때

**대안 패턴**
- 그래피티 (`graffiti` → typography-style.md): 거리 벽화의 자유로운 획
- 레트로 그루비 (`retro-groovy` → typography-style.md): 물결치는 장식 글자

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Hand Lettering
- 데모 구현: `templates/hand-lettering/HandLetteringDemo.tsx`

---

## minimal-typography — 미니멀 타이포그래피 (Minimal Typography)

> 여백과 글자 대비로 핵심 문구를 드러냄

장식을 빼고 아주 가는 큰 글자와 넓은 여백만으로 문구를 드러내는 스타일입니다. 작은 보조 글을 넓은 자간으로 두어 크기 대비를 만듭니다.

- 다른 이름: 미니멀 타이포, 여백 타이포, minimal type
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/minimal-typography

**언제 쓰나**
- 고급 브랜드, 갤러리, 포트폴리오
- 한 문장에 집중시킬 때
- 사진과 함께 쓰는 표지

**쓰면 안 될 때**
- 가는 글자 대비가 부족할 때
- 정보가 많은 화면
- 작은 화면에서 여백만 남을 때

**대안 패턴**
- 에디토리얼 (`editorial-typography` → typography-style.md): 제목과 본문의 위계
- 스위스 스타일 (`swiss-style` → typography-style.md): 정돈된 그리드

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Minimal Typography
- 데모 구현: `templates/minimal-typography/MinimalTypographyDemo.tsx`

---

## brutalist-typography — 브루털리즘 타이포그래피 (Brutalist Typography)

> 크고 거친 글자와 강한 절단·겹침

글자를 지나치게 크게 키우고 행간을 줄여 겹치거나, 색 띠로 잘라 강한 인상을 주는 스타일입니다. 규칙을 일부러 깨 긴장감을 만듭니다.

- 다른 이름: 브루탈 타이포, 거친 타이포, brutalist type
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/brutalist-typography

**언제 쓰나**
- 전시, 음악, 실험적인 브랜드
- 강한 한마디가 필요한 표지
- 포스터

**쓰면 안 될 때**
- 읽는 순서가 중요한 안내
- 글자가 겹쳐 뜻이 바뀔 때
- 작은 화면

**대안 패턴**
- 네오 브루털리즘 타이포그래피 (`neo-brutalist-typography` → typography-style.md): 정돈된 두꺼운 테두리
- 청키 (`chunky` → typography-style.md): 묵직한 획

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Brutalist Typography
- 데모 구현: `templates/brutalist-typography/BrutalistTypographyDemo.tsx`

---

## neo-brutalist-typography — 네오 브루털리즘 타이포그래피 (Neo-brutalist Typography)

> 두꺼운 테두리와 강한 대비를 제목과 라벨에 적용

글자를 두꺼운 검은 테두리 상자에 넣고 흐림 없는 그림자를 더해 스티커 라벨처럼 보이게 하는 스타일입니다. 상자를 조금씩 기울여 손으로 붙인 느낌을 줍니다.

- 다른 이름: 네오브루탈 타이포, 라벨 타이포, neo-brutalist type
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/neo-brutalist-typography

**언제 쓰나**
- 스타트업 랜딩, 제품 라벨
- 태그나 짧은 제목
- 장난스러운 브랜드

**쓰면 안 될 때**
- 긴 문장
- 차분한 서비스
- 모든 글을 상자에 넣을 때

**대안 패턴**
- 브루털리즘 타이포그래피 (`brutalist-typography` → typography-style.md): 더 거친 원형
- 콜라주 (`cutout-collage` → typography-style.md): 조각을 붙인 글자

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Neo-brutalist Typography
- 데모 구현: `templates/neo-brutalist-typography/NeoBrutalistTypographyDemo.tsx`

---

## swiss-style — 스위스 스타일 (Swiss Style)

> 규칙적인 그리드와 정렬로 정보 위계를 구성

산세리프 글자를 왼쪽 정렬과 엄격한 그리드에 맞춰 놓고, 색 띠 같은 최소한의 요소로 위계를 만드는 스타일입니다. 1950년대 스위스에서 정리된 국제 타이포그래피 양식입니다.

- 다른 이름: 스위스 타이포, 국제 타이포그래피 양식, Swiss style, International Typographic Style
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/swiss-style
- 이름의 유래: 1950년대 스위스에서 발전한 국제 타이포그래픽 양식(International Typographic Style)을 가리켜요. 격자, 산세리프, 비대칭 배치가 특징이고, 헬베티카도 이 흐름에서 나왔어요.

**언제 쓰나**
- 정보가 많은 포스터, 리포트
- 깔끔하고 객관적인 브랜드
- 그리드 레이아웃

**쓰면 안 될 때**
- 감성적인 분위기가 필요할 때
- 그리드 없이 흉내만 낼 때
- 장식이 중요한 행사

**대안 패턴**
- 바우하우스 (`bauhaus` → typography-style.md): 기본 도형과 원색
- 에디토리얼 (`editorial-typography` → typography-style.md): 세리프 지면

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Swiss Style
- 데모 구현: `templates/swiss-style/SwissStyleDemo.tsx`

---

## editorial-typography — 에디토리얼 (Editorial Typography)

> 제목·본문 대비와 여백으로 지면의 읽는 순서 구성

잡지처럼 세리프 제목, 기울인 소제목, 선과 여백으로 읽는 순서를 이끄는 스타일입니다. 제목과 본문의 크기, 굵기 대비가 핵심입니다.

- 다른 이름: 에디토리얼 디자인, 매거진 타이포, editorial type
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/editorial-typography

**언제 쓰나**
- 기사, 블로그, 뉴스레터
- 읽을거리가 중심인 화면
- 제목과 소제목 위계

**쓰면 안 될 때**
- 버튼과 조작이 많은 앱 화면
- 세리프가 작은 화면에서 흐릿할 때
- 짧은 라벨

**대안 패턴**
- 미니멀 타이포그래피 (`minimal-typography` → typography-style.md): 여백만으로 강조
- 스위스 스타일 (`swiss-style` → typography-style.md): 산세리프 그리드

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Editorial Typography
- 데모 구현: `templates/editorial-typography/EditorialTypographyDemo.tsx`

---

## chunky — 청키 (Chunky)

> 묵직하고 두꺼운 획으로 덩어리감 강조

가장 두꺼운 굵기, 좁은 자간, 옆으로 살짝 넓힌 형태로 글자를 한 덩어리처럼 보이게 하는 스타일입니다. 멀리서도 눈에 띕니다.

- 다른 이름: 두꺼운 글자, 블록 타이포, chunky type
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/chunky

**언제 쓰나**
- 음식, 스포츠, 할인 배너
- 짧고 강한 문구
- 로고

**쓰면 안 될 때**
- 긴 문장
- 획이 붙어 읽기 어려울 만큼 좁힐 때
- 섬세한 분위기

**대안 패턴**
- 인플레이트 3D (`inflated-three-d` → typography-style.md): 부푼 입체
- 브루털리즘 타이포그래피 (`brutalist-typography` → typography-style.md): 겹침과 절단

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Chunky
- 데모 구현: `templates/chunky/ChunkyDemo.tsx`

---

## retro-groovy — 레트로 그루비 (Retro Groovy)

> 두껍고 물결치는 획과 부드러운 곡선

1970년대 포스터처럼 글자마다 높이와 각도를 물결치듯 달리하고, 주황, 노랑 그림자를 겹치는 스타일입니다.

- 다른 이름: 그루비 타이포, 70년대 글자, retro groovy, 70s type
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/retro-groovy

**언제 쓰나**
- 빈티지, 음악 페스티벌
- 따뜻하고 경쾌한 브랜드
- 짧은 제목

**쓰면 안 될 때**
- 읽기 중심 화면
- 글자를 하나씩 나눠 화면 읽기가 끊길 때(전체 문구를 함께 제공)
- 진지한 정보

**대안 패턴**
- 핸드레터링 (`hand-lettering` → typography-style.md): 손글씨 느낌
- 키네틱 (`kinetic-typography` → typography-style.md): 움직이는 글자

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Retro Groovy
- 데모 구현: `templates/retro-groovy/RetroGroovyDemo.tsx`

---

## chrome-typography — Y2K 크롬 (Y2K Chrome)

> 금속 반사와 광택을 활용한 글자

은빛 그라데이션과 빛 번짐으로 금속 표면처럼 반짝이는 글자를 만드는 스타일입니다. 2000년 전후의 디지털 낙관을 담은 Y2K 미감에서 인기를 얻었습니다.

- 다른 이름: Y2K, 크롬 글자, metallic type, Y2K chrome
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/chrome-typography

**언제 쓰나**
- 패션, 음악, 이벤트 로고
- 레트로 디지털 분위기
- 어두운 배경의 큰 제목

**쓰면 안 될 때**
- 밝은 배경(금속 반사가 드러나지 않음)
- 작은 글자
- 긴 문장

**대안 패턴**
- 그라데이션 (`gradient-typography` → typography-style.md): 색이 변하는 글자
- 네온 사인 (`neon-sign` → typography-style.md): 빛나는 글자

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Y2K Chrome
- 데모 구현: `templates/chrome-typography/Y2KChromeDemo.tsx`

---

## pixel-typography — 픽셀 (Pixel Typography)

> 픽셀 격자에 맞춘 계단 모양의 획

작은 격자의 점을 하나하나 켜서 글자를 만드는 스타일로, 오래된 게임과 전광판 느낌을 줍니다. 이 예시는 문구를 비트맵으로 그려 SVG 사각형으로 키웠습니다.

- 다른 이름: 도트 글자, 비트맵 글자, pixel font, 8-bit type
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/pixel-typography

**언제 쓰나**
- 게임, 레트로 이벤트
- 전광판, 시계 같은 연출
- 짧은 제목

**쓰면 안 될 때**
- 긴 한글 문장(획이 뭉개짐)
- 작은 크기
- 읽기가 중요한 안내

**대안 패턴**
- 모노스페이스 (`monospace` → typography-style.md): 같은 폭의 칸
- 글리치 (`glitch` → typography-style.md): 디지털 오류 느낌

**접근성 체크**
- SVG로 그린 글자는 role=img와 aria-label(주말 마켓)로 읽힙니다.
- 픽셀 글자는 작게 쓰면 읽기 어려우니 크게 씁니다.
- 같은 문구를 글로도 둘 수 있게 합니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Pixel Typography
- 데모 구현: `templates/pixel-typography/PixelTypographyDemo.tsx`

---

## kinetic-typography — 키네틱 (Kinetic Typography)

> 움직임과 속도로 문장의 의미나 리듬 강조

글자가 차례로 튀어 오르거나 움직이며 문장의 리듬과 뜻을 강조하는 스타일입니다. 움직임은 동작 줄이기 설정에서 멈추고, 화면 읽기에는 문구 전체를 한 번에 줍니다.

- 다른 이름: 키네틱 타이포, 모션 타이포, kinetic type, animated type
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/kinetic-typography

**언제 쓰나**
- 영상, 광고, 첫 화면의 짧은 연출
- 리듬이 중요한 문구
- 주의를 한 번 끌 때

**쓰면 안 될 때**
- 계속 반복되어 다른 내용을 방해할 때
- 긴 문장
- 멈출 방법이 없을 때

**대안 패턴**
- 단어 바꾸기 (`rotating-words` → text-motion.md): 한 단어를 바꿔 보여 줄 때
- 글자·줄 순차 등장 (`staggered-text-reveal` → text-motion.md): 한 번만 나타날 때

**접근성 체크**
- 움직임은 motion-safe로만 재생해 동작 줄이기 설정에서 멈춥니다.
- 글자를 하나씩 나눠도 화면 읽기에는 aria-label로 문구 전체를 줍니다.
- 계속 반복되는 움직임은 짧은 연출에만 씁니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Kinetic Typography
- 데모 구현: `templates/kinetic-typography/KineticTypographyDemo.tsx`

---

## neon-sign — 네온 사인 (Neon Sign)

> 발광하는 튜브와 같은 외곽과 번짐

어두운 바탕에서 글자 주변으로 빛이 여러 겹 번져 네온관처럼 보이게 하는 스타일입니다. 흰 중심과 분홍 빛 번짐을 겹칩니다.

- 다른 이름: 네온, 네온 글자, neon text, glow text
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/neon-sign

**언제 쓰나**
- 바, 공연, 밤 분위기의 배너
- 어두운 테마의 큰 제목
- 짧은 문구

**쓰면 안 될 때**
- 밝은 배경
- 본문
- 빛 번짐으로 대비가 낮아질 때

**대안 패턴**
- Y2K 크롬 (`chrome-typography` → typography-style.md): 금속 광택
- 아웃라인 (`outline` → typography-style.md): 외곽선 강조

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Neon Sign
- 데모 구현: `templates/neon-sign/NeonSignDemo.tsx`

---

## graffiti — 그래피티 (Graffiti)

> 손글씨와 스프레이 벽화의 자유로운 획

기울이고 비튼 글자에 두꺼운 외곽선과 형광 그라데이션을 넣어 거리 벽화처럼 보이게 하는 스타일입니다. 벽돌 무늬 배경으로 맥락을 더했습니다.

- 다른 이름: 낙서 글자, 스트리트 타이포, graffiti type
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/graffiti

**언제 쓰나**
- 스트리트 패션, 힙합, 청소년 행사
- 자유롭고 반항적인 분위기
- 짧은 제목

**쓰면 안 될 때**
- 공식 문서, 공공 안내
- 읽기 어려울 만큼 비틀 때
- 복잡한 배경 위 작은 글

**대안 패턴**
- 핸드레터링 (`hand-lettering` → typography-style.md): 차분한 손글씨
- 코믹 팝아트 (`comic-pop-art` → typography-style.md): 만화 같은 굵은 외곽

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Graffiti
- 데모 구현: `templates/graffiti/GraffitiDemo.tsx`

---

## blackletter — 블랙레터 (Blackletter)

> 각진 획과 장식이 들어간 서체

중세 유럽 필사본에서 온 각지고 장식적인 서체입니다. 한글에는 해당 형태가 없어 라틴 문구와 함께 쓰며, 이 예시는 유니코드 수학 프락투어 문자로 표현하고 화면 읽기용 이름을 따로 붙였습니다.

- 다른 이름: 고딕체, 프락투어, blackletter, Fraktur
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/blackletter
- 이름의 유래: 중세 유럽 필사본의 굵고 각진 글자로, 지면이 검게 보일 만큼 획이 빽빽해 블랙레터라고 불러요. 1450년대 구텐베르크 성경도 이 글자로 인쇄됐어요.

**언제 쓰나**
- 전통, 맥주, 신문 제호 같은 고전적인 로고
- 음악(메탈) 앨범 표지
- 라틴 문구 한두 단어

**쓰면 안 될 때**
- 본문이나 한글 문장
- 유니코드 장식 문자를 실제 글처럼 쓸 때(검색, 화면 읽기 문제)
- 작은 크기

**대안 패턴**
- 아르데코 (`art-deco` → typography-style.md): 장식적인 고전 분위기
- 에디토리얼 (`editorial-typography` → typography-style.md): 세리프 제목

**접근성 체크**
- 유니코드 장식 문자는 화면 읽기가 낱자로 읽으므로 role=img와 aria-label(Weekend Market)을 붙입니다.
- 한글 문구를 함께 적어 뜻을 전합니다.
- 장식 문자를 검색이나 복사가 필요한 글에 쓰지 않습니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Blackletter
- 데모 구현: `templates/blackletter/BlackletterDemo.tsx`

---

## stencil — 스텐실 (Stencil)

> 판으로 찍어 낸 듯 획을 일부 끊어서 표현

판을 대고 페인트를 뿌린 것처럼 획 중간이 일정하게 끊겨 있는 스타일입니다. 이 예시는 가로줄 마스크로 획을 끊어 연결부를 만들었습니다.

- 다른 이름: 스텐실 글자, 군용 글자, stencil type
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/stencil

**언제 쓰나**
- 군용, 산업, 아웃도어 브랜드
- 상자, 표지판 느낌의 연출
- 짧은 제목

**쓰면 안 될 때**
- 작은 크기(끊긴 부분 때문에 읽기 어려움)
- 본문
- 끊김이 글자 뜻을 바꿀 때

**대안 패턴**
- 그래피티 (`graffiti` → typography-style.md): 스프레이 거리 느낌
- 청키 (`chunky` → typography-style.md): 두꺼운 획

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Stencil
- 데모 구현: `templates/stencil/StencilDemo.tsx`

---

## comic-pop-art — 코믹 팝아트 (Comic Pop Art)

> 굵은 외곽선과 망점, 만화 효과선

굵은 검은 외곽선, 어긋난 색 그림자, 망점(점무늬) 배경으로 만화책의 효과음 같은 느낌을 주는 스타일입니다.

- 다른 이름: 팝아트 글자, 만화 글자, comic type, pop art
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/comic-pop-art

**언제 쓰나**
- 할인, 이벤트 배너
- 장난스럽고 강렬한 브랜드
- 짧은 감탄 문구

**쓰면 안 될 때**
- 진지한 정보
- 긴 문장
- 망점 배경 위 작은 글

**대안 패턴**
- 네오 브루털리즘 타이포그래피 (`neo-brutalist-typography` → typography-style.md): 두꺼운 테두리 라벨
- 그래피티 (`graffiti` → typography-style.md): 거리 벽화

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Comic Pop Art
- 데모 구현: `templates/comic-pop-art/ComicPopArtDemo.tsx`

---

## cutout-collage — 콜라주 (Cutout Collage)

> 다른 글자 조각과 종이 질감을 한 문구로 조합

글자마다 다른 서체, 색 종이, 기울기를 섞어 잡지에서 오려 붙인 것처럼 보이게 하는 스타일입니다. 글자를 하나씩 나누므로 화면 읽기에는 문구 전체를 따로 줍니다.

- 다른 이름: 콜라주 글자, 오려 붙인 글자, ransom note, cutout type
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/cutout-collage

**언제 쓰나**
- 진, 포스터, 실험적인 브랜드
- 수작업 느낌의 연출
- 짧은 단어

**쓰면 안 될 때**
- 긴 문장
- 협박 편지처럼 불쾌하게 읽힐 수 있는 맥락
- 정보 전달이 중요한 화면

**대안 패턴**
- 네오 브루털리즘 타이포그래피 (`neo-brutalist-typography` → typography-style.md): 상자 라벨
- 핸드레터링 (`hand-lettering` → typography-style.md): 손으로 쓴 느낌

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Cutout Collage
- 데모 구현: `templates/cutout-collage/CutoutCollageDemo.tsx`

---

## three-d-extrude — 3D 돌출 (3D Extrude)

> 글자를 뒤로 연장해 깊이와 옆면 표시

글자를 비스듬히 뒤로 밀어낸 것처럼 옆면을 여러 겹 쌓아 깊이를 표현하는 스타일입니다. 같은 방향으로 조금씩 어두워지는 그림자를 겹칩니다.

- 다른 이름: 입체 글자, 돌출 글자, 3D extrude, extruded text
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/three-d-extrude

**언제 쓰나**
- 게임, 레트로, 영화 포스터
- 큰 제목에 무게를 줄 때
- 로고

**쓰면 안 될 때**
- 작은 글자
- 그림자가 다음 줄과 겹칠 만큼 행간이 좁을 때
- 본문

**대안 패턴**
- 인플레이트 3D (`inflated-three-d` → typography-style.md): 둥글게 부푼 입체
- 엠보싱 (`emboss` → typography-style.md): 표면에서 솟은 느낌

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: 3D Extrude
- 데모 구현: `templates/three-d-extrude/ThreeDExtrudeDemo.tsx`

---

## gradient-typography — 그라데이션 (Gradient Typography)

> 글자 안에서 색이나 밝기가 점진적으로 변화

글자 속을 여러 색이 이어지는 그라데이션으로 채우는 스타일입니다. 배경을 글자 모양으로 잘라 내는 background-clip: text로 만듭니다.

- 다른 이름: 그라데이션 글자, 그라디언트 텍스트, gradient text
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/gradient-typography

**언제 쓰나**
- 랜딩 페이지의 큰 제목
- 밝고 현대적인 브랜드
- 한두 단어 강조

**쓰면 안 될 때**
- 그라데이션의 옅은 부분이 배경과 대비가 낮을 때
- 본문
- 모든 제목에 반복할 때

**대안 패턴**
- Y2K 크롬 (`chrome-typography` → typography-style.md): 금속 그라데이션
- 아웃라인 (`outline` → typography-style.md): 속을 비울 때

**접근성 체크**
- 효과가 들어간 큰 글자도 배경과 대비를 확인합니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Gradient Typography
- 데모 구현: `templates/gradient-typography/GradientTypographyDemo.tsx`

---

## emboss — 엠보싱 (Emboss)

> 빛과 그림자로 표면에 글자가 솟아오른 느낌

배경과 같은 색의 글자에 한쪽은 밝은 빛, 반대쪽은 어두운 그림자를 주어 표면에서 솟아오른 것처럼 보이게 하는 스타일입니다.

- 다른 이름: 양각 글자, 엠보스, emboss, embossed text
- 라이브 데모: https://ui-pattern-atlas.pages.dev/concepts/emboss

**언제 쓰나**
- 고급 패키지, 명함 같은 질감 연출
- 배경과 어우러진 은은한 제목
- 큰 글자

**쓰면 안 될 때**
- 읽어야 하는 글(대비가 매우 낮음)
- 작은 크기
- 어두운 테마에서 그대로 쓸 때

**대안 패턴**
- 3D 돌출 (`three-d-extrude` → typography-style.md): 옆면을 그린 입체
- 뉴모피즘 (`neumorphism` → design-style.md): 같은 원리의 화면 스타일

**접근성 체크**
- 엠보싱은 대비가 매우 낮아 장식 제목에만 쓰고 정보 글에는 쓰지 않습니다.
- 화면 읽기에는 꾸민 글자 대신 같은 문구가 그대로 읽히게 합니다.
- 장식 효과를 빼도 문구 뜻이 그대로 전해지게 둡니다.
- 기본 글자와 비교 전환으로 효과의 차이를 확인할 수 있습니다.

**핵심 코드**
- 구현 키워드: Emboss
- 데모 구현: `templates/emboss/EmbossDemo.tsx`
