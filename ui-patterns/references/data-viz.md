# 데이터 시각화 (data-viz)

숫자의 차이, 변화, 구성비를 보여 주는 UI. 구분: 컴포넌트. 항목 28개.

모든 항목은 같은 틀입니다: 요약, 언제 쓰나, 쓰면 안 될 때, 대안 패턴, 접근성 체크, 핵심 코드. 필요한 항목만 `## <slug>` 제목으로 찾아 읽으세요.

## 이 파일의 항목

- `chart-brushing` 차트 구간 선택: 차트를 드래그해 고른 구간으로 연결된 목록 좁히기
- `bar-chart` 막대 그래프: 범주별 크기를 길이로 비교
- `line-chart` 선 그래프: 순서 있는 축에서 값의 변화 추적
- `donut-chart` 도넛 차트: 전체를 이루는 항목의 비중
- `sparkline` 스파크라인: 카드나 표 안의 작은 추세선
- `gauge` 게이지: 범위 안의 현재 값과 목표 표시
- `heatmap` 히트맵: 격자의 색 농도로 값의 분포 표시
- `kpi-card` KPI 카드: 핵심 지표와 비교 기간의 증감
- `stacked-bar-chart` 누적 막대 그래프: 막대 안에서 전체와 구성을 함께 비교
- `column-chart` 세로 막대 그래프: 순서 있는 범주를 세로 막대 높이로 비교
- `pie-chart` 파이 차트: 전체를 이루는 몇 개 항목의 비중
- `venn-diagram` 벤 다이어그램: 두세 집합이 겹치는 부분과 각 영역의 수
- `bubble-chart` 버블 차트: 위치와 원 크기로 세 값을 비교
- `radar-chart` 방사형 차트: 여러 항목을 원 둘레에 놓아 강약 비교
- `scatter-plot` 산점도: 두 값의 관계와 동떨어진 점
- `area-chart` 영역 그래프: 시간에 따른 양을 선 아래 면적으로 표시
- `histogram` 히스토그램: 값을 같은 구간으로 나눠 분포의 모양 표시
- `treemap` 트리맵: 전체를 사각형 면적으로 나눠 크기 비교
- `waterfall-chart` 폭포 차트: 늘고 준 항목을 차례로 쌓아 결과까지 표시
- `box-plot` 상자 그림: 중앙값, 가운데 50%, 범위로 분포 요약
- `bullet-chart` 불릿 차트: 한 지표를 목표선과 평가 구간에 견줘 표시
- `waffle-chart` 와플 차트: 100칸 격자로 비율을 개수처럼 표시
- `calendar-heatmap` 달력 히트맵: 날짜별 값을 달력 칸의 농도로 표시
- `slope-chart` 기울기 차트: 두 시점 사이의 증감과 순위 변화
- `polar-area-chart` 극좌표 차트: 반복되는 값을 같은 각도의 조각 길이로 표시
- `gantt-chart` 간트 차트: 작업 기간을 막대로 그리고, 한 작업이 늘면 이어진 작업도 함께 밀기
- `candlestick-chart` 캔들스틱 차트: 하루의 시가·고가·저가·종가를 봉 하나로 그리기
- `choropleth-map` 단계 구분도: 지역마다 값을 몇 단계 색으로 칠해 비교하기

---
## chart-brushing — 차트 구간 선택 (Chart Brushing)

> 차트를 드래그해 고른 구간으로 연결된 목록 좁히기

차트 위를 드래그해 연속된 구간을 고르면 그 구간이 강조되고, 같은 데이터를 보여 주는 목록과 합계가 그 기간으로 좁혀지는 패턴입니다. 그래프 모양을 보며 살펴볼 기간을 바로 고릅니다.

- 다른 이름: 브러싱, 구간 드래그, 범위 선택 차트, 차트 필터, brushing, brush selection, linked brushing, chart range selection
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/chart-brushing
- 이름의 유래: 붓으로 칠하듯 데이터 위를 쓸어 선택한다는 뜻의 브러싱(brushing)은 1987년 베커(Becker)와 클리블랜드(Cleveland)가 산점도 사이에서 같은 점을 함께 강조하는 기법으로 소개한 이름입니다.

**언제 쓰나**
- 매출·트래픽처럼 시간에 따라 이어지는 값에서 눈에 띄는 기간을 골라 자세히 볼 때
- 차트와 목록·합계가 같은 데이터를 보여 줘 한쪽의 선택을 다른 쪽이 따라가야 할 때
- 정확한 날짜보다 그래프 모양을 보고 "이 부분"을 고르는 편이 빠를 때

**쓰면 안 될 때**
- 기간을 날짜로 정확히 정해 두고 들어오는 경우일 때(기간 선택 사용)
- 막대 몇 개뿐이라 하나씩 눌러 고르는 편이 쉬울 때
- 터치 화면에서 스크롤과 드래그가 자주 겹치는 좁은 차트일 때(키보드·선택 상자 대안 필수)

**대안 패턴**
- 기간 선택 (`date-range-picker` → special-input.md): 시작일과 종료일을 달력에서 정확히 고를 때
- 선 그래프 (`line-chart` → data-viz.md): 구간을 고르지 않고 값의 변화와 특정 시점만 읽을 때

**접근성 체크**
- 드래그는 마우스와 손가락만 쓸 수 있으므로 시작일·종료일 선택 상자처럼 같은 범위를 정하는 키보드 수단을 함께 둡니다.
- 선택한 기간과 결과(거래 14건 · 합계)를 role="status"로 알려 범위가 바뀔 때마다 낭독되게 합니다.
- 구간 밖을 흐리게만 하지 말고 테두리와 진한 선으로 함께 표시해 색 대비가 약해도 범위가 보이게 합니다.
- 선택을 풀어 전체 기간으로 돌아가는 버튼을 두고, 선택이 없을 때는 disabled로 둡니다.

**핵심 코드**
- 구현 키워드: Linked views, Range selection
- 컴포넌트: `templates/chart-brushing/ChartBrushing.tsx`
- 사용 예: `templates/chart-brushing/ChartBrushingDemo.tsx`
- 내보내는 것: ChartBrushing

```tsx
export interface ChartBrushingProps {
  readonly title: string;
  /** Axis labels, one per value, e.g. "1일" … "30일". */
  readonly labels: readonly string[];
  readonly values: readonly number[];
  readonly range: BrushRange | null;
  readonly onRangeChange: (range: BrushRange | null) => void;
  /** Labels of the keyboard controls under the chart, e.g. "시작일" and "종료일". */
  readonly startLabel: string;
  readonly endLabel: string;
  /** Text of the button that clears the selection, e.g. "전체 보기". */
  readonly clearLabel: string;
}
```

---

## bar-chart — 막대 그래프 (Bar Chart)

> 범주별 크기를 길이로 비교

요일, 지역처럼 나뉜 항목의 크기를 0에서 시작하는 막대 길이로 비교합니다. 항목 이름과 값을 글자로 함께 적어 막대 없이도 읽히고, 데이터가 바뀌면 막대가 새 길이로 부드럽게 바뀝니다.

- 다른 이름: 막대 차트, 가로 막대, 바 차트, bar graph, horizontal bar
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/bar-chart
- 이름의 유래: 1786년 스코틀랜드의 윌리엄 플레이페어(William Playfair)가 책 「상업과 정치 지도」에서 처음 쓴 것으로 알려져 있어요. 선 그래프도 같은 책에서 처음 선보였어요.

**언제 쓰나**
- 항목끼리 크기를 비교할 때
- 항목이 3~12개 정도일 때
- 기간을 바꿔도 같은 눈금으로 비교할 때

**쓰면 안 될 때**
- 시간에 따른 변화(선 그래프 사용)
- 전체에서 차지하는 비중(도넛 차트나 누적 막대 그래프 사용)
- 숫자 하나만 강조할 때(KPI 카드 사용)

**대안 패턴**
- 누적 막대 그래프 (`stacked-bar-chart` → data-viz.md): 막대 안의 구성까지 보여 줄 때
- 선 그래프 (`line-chart` → data-viz.md): 순서 있는 축에서 변화를 볼 때

**접근성 체크**
- 각 항목은 이름과 값이 있는 목록이라 숫자를 그대로 읽어 줍니다.
- 막대는 aria-hidden 장식이고 색에 의미를 두지 않습니다.
- 움직임 줄이기 설정에서는 길이 전환을 끕니다.

**핵심 코드**
- 구현 키워드: figure, figcaption, transition
- 컴포넌트: `templates/bar-chart/BarChart.tsx`
- 사용 예: `templates/bar-chart/BarChartDemo.tsx`
- 내보내는 것: BarChart

```tsx
export interface BarChartProps {
  readonly title: string;
  readonly data: readonly BarDatum[];
  readonly format?: (value: number) => string;
  /** Upper end of the scale; defaults to the largest value. */
  readonly max?: number;
}
```

---

## line-chart — 선 그래프 (Line Chart)

> 순서 있는 축에서 값의 변화 추적

월, 주처럼 순서가 있는 축을 따라 값이 어떻게 바뀌는지 2px 선으로 보여 줍니다. 포인터나 좌우 화살표로 기준선을 옮기면 그 지점의 모든 계열 값을 한 줄로 읽어 주고, 선 끝과 범례에 계열 이름을 적습니다.

- 다른 이름: 꺾은선 그래프, 추이 그래프, 시계열 차트, line graph, time series
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/line-chart
- 이름의 유래: 1786년 윌리엄 플레이페어(William Playfair)가 책 「상업과 정치 지도」에서 수출입 금액의 변화를 그린 것이 처음으로 알려져 있어요.

**언제 쓰나**
- 시간에 따른 추세를 볼 때
- 올해와 작년처럼 두세 계열을 같은 축에서 비교할 때
- 점이 많아 막대로는 빽빽할 때

**쓰면 안 될 때**
- 순서 없는 항목 비교(막대 그래프 사용)
- 단위가 다른 두 값을 한 차트에 둘 때(차트를 나누기)
- 카드 안의 작은 추세(스파크라인 사용)

**대안 패턴**
- 스파크라인 (`sparkline` → data-viz.md): 축 없이 작은 추세만 보여 줄 때
- 막대 그래프 (`bar-chart` → data-viz.md): 항목끼리 크기를 비교할 때

**접근성 체크**
- 차트 영역에 포커스를 두고 ←/→로 지점을 옮기면 값을 aria-live로 읽어 줍니다.
- 범례와 선 끝 이름으로 계열을 구분해 색에만 기대지 않습니다.
- 표로 보기를 펼치면 모든 값을 표로 볼 수 있습니다.

**핵심 코드**
- 구현 키워드: SVG, aria-live, details
- 컴포넌트: `templates/line-chart/LineChart.tsx`
- 사용 예: `templates/line-chart/LineChartDemo.tsx`
- 내보내는 것: LineChart

```tsx
export interface LineChartProps {
  readonly title: string;
  /** X-axis labels, one per value, in order. */
  readonly labels: readonly string[];
  /** One to three series; the first is drawn in the strongest colour. */
  readonly series: readonly LineSeries[];
  readonly format?: (value: number) => string;
  readonly tableLabel?: string;
}
```

---

## donut-chart — 도넛 차트 (Donut Chart)

> 전체를 이루는 항목의 비중

전체를 이루는 몇 개 항목의 비중을 고리 조각으로 보여 줍니다. 가운데에는 합계가 있고, 조각이나 범례를 가리키면 그 항목의 비율로 바뀝니다. 범례에 값과 비율을 모두 적고 기타는 회색으로 둡니다.

- 다른 이름: 원형 차트, 파이 차트, 구성비 차트, donut, pie chart
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/donut-chart

**언제 쓰나**
- 항목이 2~4개이고 합이 100%일 때
- 한 항목이 전체의 어느 정도인지 강조할 때
- 합계와 구성비를 함께 보여 줄 때

**쓰면 안 될 때**
- 항목이 다섯 개를 넘을 때(막대 그래프 사용)
- 비슷한 크기의 조각을 비교할 때
- 시간에 따른 구성 변화(누적 막대 그래프 사용)

**대안 패턴**
- 누적 막대 그래프 (`stacked-bar-chart` → data-viz.md): 여러 기간의 구성을 나란히 볼 때
- 막대 그래프 (`bar-chart` → data-viz.md): 비슷한 크기를 정확히 비교할 때

**접근성 체크**
- 범례 항목은 버튼이라 Tab으로 옮기며 각 조각을 강조합니다.
- 범례에 값과 비율을 글자로 적어 고리를 보지 않아도 읽힙니다.
- 조각 사이에 2px 틈을 두어 색이 비슷해도 경계가 보입니다.

**핵심 코드**
- 구현 키워드: SVG, stroke-dasharray, button
- 컴포넌트: `templates/donut-chart/DonutChart.tsx`
- 사용 예: `templates/donut-chart/DonutChartDemo.tsx`
- 내보내는 것: DonutChart

```tsx
export interface DonutChartProps {
  readonly title: string;
  /** Up to three parts plus an optional "기타" part (see otherLabel). */
  readonly data: readonly DonutDatum[];
  readonly format?: (value: number) => string;
  readonly totalLabel?: string;
  /** Part drawn in grey, so it never takes a series colour. */
  readonly otherLabel?: string;
}
```

---

## sparkline — 스파크라인 (Sparkline)

> 카드나 표 안의 작은 추세선

축과 눈금 없이 글자 크기만 한 선으로 추세를 보여 줍니다. 표나 카드의 한 칸에 들어가 숫자 옆에서 흐름을 보여 주고, 마지막 값에 점을 찍습니다. 정확한 값은 옆에 글자로 둡니다.

- 다른 이름: 미니 차트, 작은 추세선, 인라인 차트, sparkline, micro chart
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/sparkline
- 이름의 유래: 통계 그래픽 연구자 에드워드 터프티(Edward Tufte)가 이름 붙인 말로, '단어만 한 크기의 그래픽'이라고 정의했어요.

**언제 쓰나**
- 표의 각 행에 추세를 덧붙일 때
- KPI 카드 숫자 옆
- 여러 항목의 흐름을 한눈에 훑을 때

**쓰면 안 될 때**
- 정확한 값을 읽어야 할 때(선 그래프 사용)
- 행마다 눈금이 달라 오해할 수 있을 때
- 점이 세 개 이하일 때

**대안 패턴**
- 선 그래프 (`line-chart` → data-viz.md): 축과 값을 함께 보여 줄 때
- KPI 카드 (`kpi-card` → data-viz.md): 추세보다 현재 값과 증감이 중요할 때

**접근성 체크**
- SVG는 role="img"이고 처음과 마지막 값을 담은 설명을 붙입니다.
- 정확한 최신 값은 옆 칸에 글자로 둡니다.
- 행마다 눈금이 달라 모양만 비교하라는 점을 화면 설계로 분명히 합니다.

**핵심 코드**
- 구현 키워드: SVG, role=img, polyline
- 컴포넌트: `templates/sparkline/Sparkline.tsx`
- 사용 예: `templates/sparkline/SparklineDemo.tsx`
- 내보내는 것: Sparkline

```tsx
export interface SparklineProps {
  readonly values: readonly number[];
  /** What the line shows, e.g. "최근 7일 방문 추이, 120에서 180으로 증가". */
  readonly label: string;
  readonly width?: number;
  readonly height?: number;
}
```

---

## gauge — 게이지 (Gauge)

> 범위 안의 현재 값과 목표 표시

정해진 범위 안에서 현재 값이 어디쯤인지 반원 막대로 보여 줍니다. 목표가 있으면 눈금 위에 표시하고, 값과 범위를 글자로 함께 적습니다. 값이 바뀌면 막대가 부드럽게 늘어납니다.

- 다른 이름: 반원 게이지, 미터, 달성률, gauge, meter
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/gauge

**언제 쓰나**
- 최솟값과 최댓값이 정해진 값 하나
- 목표나 기준과 비교할 때
- 대시보드에서 상태를 빠르게 훑을 때

**쓰면 안 될 때**
- 작업 진행률(프로그레스 바 사용)
- 여러 값을 비교할 때(막대 그래프 사용)
- 범위의 끝이 없을 때

**대안 패턴**
- 프로그레스 바 (`progress-bar` → loading.md): 작업이 얼마나 끝났는지 보여 줄 때
- 원형 진행률 (`progress-ring` → loading.md): 좁은 자리에 진행률을 둘 때

**접근성 체크**
- role="meter"와 aria-valuemin, max, now, valuetext로 값을 알립니다.
- 값과 범위, 목표를 글자로 함께 보여 줍니다.
- 움직임 줄이기 설정에서는 막대 전환을 끕니다.

**핵심 코드**
- 구현 키워드: role=meter, SVG, pathLength
- 컴포넌트: `templates/gauge/Gauge.tsx`
- 사용 예: `templates/gauge/GaugeDemo.tsx`
- 내보내는 것: Gauge

```tsx
export interface GaugeProps {
  readonly value: number;
  readonly min?: number;
  readonly max: number;
  /** Optional reference mark on the scale, e.g. a goal. */
  readonly target?: number;
  /** Accessible name, e.g. "오늘 걸음 수". */
  readonly label: string;
  readonly format?: (value: number) => string;
  readonly targetLabel?: (target: string) => string;
}
```

---

## heatmap — 히트맵 (Heatmap)

> 격자의 색 농도로 값의 분포 표시

요일과 시간처럼 두 기준이 만나는 칸을 한 가지 색의 진하기로 칠해 값이 몰린 곳을 보여 줍니다. 칸을 가리키거나 화살표로 옮기면 테두리와 함께 정확한 값을 읽어 주고, 아래에 색 단계 범례를 둡니다.

- 다른 이름: 열지도, 색 농도 표, 시간대별 분포, heatmap, calendar heatmap
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/heatmap

**언제 쓰나**
- 요일 × 시간처럼 두 기준의 분포
- 많고 적은 곳의 패턴을 찾을 때
- 칸이 많아 숫자로 다 적기 어려울 때

**쓰면 안 될 때**
- 정확한 값을 비교해야 할 때(표나 막대 그래프 사용)
- 칸이 몇 개뿐일 때
- 양수와 음수가 섞일 때(두 색 발산 척도 필요)

**대안 패턴**
- 데이터 테이블 (`data-table` → list-table.md): 정확한 숫자를 비교할 때
- 막대 그래프 (`bar-chart` → data-viz.md): 한 기준으로만 나눌 때

**접근성 체크**
- 격자에 포커스를 두고 화살표로 칸을 옮기면 값을 aria-live로 읽어 줍니다.
- 한 가지 색의 밝기 차이로만 크기를 나타내 색약에도 순서가 보입니다.
- 표로 보기를 펼치면 모든 값을 표로 볼 수 있습니다.

**핵심 코드**
- 구현 키워드: CSS grid, aria-live, details
- 컴포넌트: `templates/heatmap/Heatmap.tsx`
- 사용 예: `templates/heatmap/HeatmapDemo.tsx`
- 내보내는 것: Heatmap

```tsx
export interface HeatmapProps {
  readonly title: string;
  readonly rows: readonly string[];
  readonly columns: readonly string[];
  /** values[row][column] */
  readonly values: readonly (readonly number[])[];
  /** Readout for one cell, e.g. "화 18시 · 42건". */
  readonly describe: (row: string, column: string, value: number) => string;
  readonly lowLabel?: string;
  readonly highLabel?: string;
  readonly tableLabel?: string;
}
```

---

## kpi-card — KPI 카드 (KPI Card)

> 핵심 지표와 비교 기간의 증감

대시보드에서 핵심 숫자 하나를 크게 보여 주고, 무엇과 비교한 증감인지 함께 적는 카드입니다. 화살표, 부호, 증가·감소 글자로 방향을 알리고, 색은 그 변화가 이 지표에 좋은지 나쁜지에 따라 정합니다.

- 다른 이름: 지표 카드, 숫자 카드, 통계 카드, stat card, metric card
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/kpi-card

**언제 쓰나**
- 대시보드 맨 위의 핵심 지표
- 지난주, 지난달과 비교할 때
- 차트 없이 숫자 하나로 충분할 때

**쓰면 안 될 때**
- 추세의 모양이 중요할 때(선 그래프나 스파크라인 사용)
- 비교 기준을 밝힐 수 없을 때
- 지표가 열 개 이상이라 표가 나을 때

**대안 패턴**
- 스파크라인 (`sparkline` → data-viz.md): 숫자 옆에 흐름을 덧붙일 때
- 정의 목록 (`description-list` → list-table.md): 여러 값을 이름과 함께 나열할 때

**접근성 체크**
- 카드는 지표 이름으로 된 section입니다.
- 증감은 화살표 대신 "지난주 대비 12% 증가" 같은 글자로 읽어 줍니다.
- 좋고 나쁨을 색과 함께 글자로 알려 색에만 기대지 않습니다.

**핵심 코드**
- 구현 키워드: section, tabular-nums
- 컴포넌트: `templates/kpi-card/KpiCard.tsx`
- 사용 예: `templates/kpi-card/KpiCardDemo.tsx`
- 내보내는 것: KpiCard

```tsx
export interface KpiCardProps {
  readonly label: string;
  /** Formatted current value, e.g. "1,240만 원". */
  readonly value: string;
  /** Change against the comparison period as a ratio: 0.12 is +12%. */
  readonly change: number;
  /** What it is compared with, e.g. "지난주 대비". */
  readonly comparison: string;
  /** Which direction is good; a fall in 반품률 is good news. */
  readonly goodWhen?: "up" | "down";
  readonly changeLabels?: {
    readonly up: (percent: string) => string;
    readonly down: (percent: string) => string;
    readonly same: string;
  };
}
```

---

## stacked-bar-chart — 누적 막대 그래프 (Stacked Bar Chart)

> 막대 안에서 전체와 구성을 함께 비교

막대 하나를 같은 순서의 구성 항목으로 나눠 전체 크기와 구성을 함께 보여 줍니다. 개수로 보면 막대 길이로 전체를, 비율로 보면 같은 길이에서 구성비를 비교합니다. 조각 사이에 2px 틈을 두고 가리키면 값을 보여 줍니다.

- 다른 이름: 누적 막대, 100% 막대, 구성 막대, stacked bar, 100% stacked bar
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/stacked-bar-chart

**언제 쓰나**
- 기간마다 전체와 구성이 함께 바뀔 때
- 구성 항목이 2~3개일 때
- 구성비를 여러 막대에서 나란히 비교할 때

**쓰면 안 될 때**
- 구성 항목이 네 개를 넘을 때(기타로 묶기)
- 가운데 조각의 크기를 정확히 비교할 때(막대 그래프로 나누기)
- 전체 하나의 구성만 볼 때(도넛 차트 사용)

**대안 패턴**
- 막대 그래프 (`bar-chart` → data-viz.md): 항목 하나씩 크기를 비교할 때
- 도넛 차트 (`donut-chart` → data-viz.md): 전체 하나의 구성비를 볼 때

**접근성 체크**
- 범례에 모든 계열 이름을 적고 같은 순서로 쌓습니다.
- 표로 보기를 펼치면 모든 값을 표로 볼 수 있습니다.
- 조각 사이 2px 틈으로 비슷한 색도 경계가 보입니다.

**핵심 코드**
- 구현 키워드: flex-grow, details, table
- 컴포넌트: `templates/stacked-bar-chart/StackedBarChart.tsx`
- 사용 예: `templates/stacked-bar-chart/StackedBarChartDemo.tsx`
- 내보내는 것: StackedBarChart

```tsx
export interface StackedBarChartProps {
  readonly title: string;
  /** At most three series; fold the rest into one "기타" series. */
  readonly series: readonly StackSeries[];
  readonly rows: readonly StackRow[];
  /** "count" compares totals between rows; "percent" compares the make-up of each row. */
  readonly mode?: "count" | "percent";
  readonly format?: (value: number) => string;
  readonly tableLabel?: string;
}
```

---

## column-chart — 세로 막대 그래프 (Column Chart)

> 순서 있는 범주를 세로 막대 높이로 비교

월, 분기처럼 순서가 있는 범주의 크기를 0에서 시작하는 세로 막대 높이로 비교합니다. 기간을 바꿔도 같은 눈금을 유지해 높이를 그대로 비교할 수 있고, 막대를 가리키면 값이 나옵니다.

- 다른 이름: 세로 막대, 컬럼 차트, 월별 막대 그래프, column chart, vertical bar chart
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/column-chart

**언제 쓰나**
- 월별, 분기별처럼 순서가 있는 항목 비교
- 항목 이름이 짧을 때
- 기간을 바꿔 가며 같은 눈금으로 비교할 때

**쓰면 안 될 때**
- 항목 이름이 길 때(막대 그래프 사용)
- 점이 많은 추세(선 그래프 사용)
- 구성비를 보여 줄 때(누적 막대 그래프 사용)

**대안 패턴**
- 막대 그래프 (`bar-chart` → data-viz.md): 항목 이름이 길거나 많을 때
- 히스토그램 (`histogram` → data-viz.md): 값의 분포를 구간으로 볼 때

**접근성 체크**
- 표로 보기를 펼치면 모든 값을 표로 볼 수 있습니다.
- 눈금 값을 글자로 적어 높이를 짐작하지 않아도 됩니다.
- 움직임 줄이기 설정에서는 높이 전환을 끕니다.

**핵심 코드**
- 구현 키워드: CSS flex, details, transition
- 컴포넌트: `templates/column-chart/ColumnChart.tsx`
- 사용 예: `templates/column-chart/ColumnChartDemo.tsx`
- 내보내는 것: ColumnChart

```tsx
export interface ColumnChartProps {
  readonly title: string;
  readonly data: readonly ColumnDatum[];
  readonly format?: (value: number) => string;
  /** Top of the scale; keep it fixed when the data can change so heights stay comparable. */
  readonly max?: number;
  readonly tableLabel?: string;
}
```

---

## pie-chart — 파이 차트 (Pie Chart)

> 전체를 이루는 몇 개 항목의 비중

원 하나를 항목의 비중만큼 조각으로 나눕니다. 큰 조각에는 비율을 직접 적고, 범례에는 값과 비율을 모두 적습니다. 조각이나 범례를 가리키면 그 항목만 진하게 남습니다.

- 다른 이름: 원 그래프, 원형 차트, 비율 차트, pie chart, pie graph
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/pie-chart
- 이름의 유래: 1801년 윌리엄 플레이페어(William Playfair)가 처음 그린 것으로 알려져 있어요. 원을 파이처럼 조각낸다는 뜻이에요.

**언제 쓰나**
- 항목이 2~4개이고 합이 100%일 때
- 한 항목이 절반을 넘는지처럼 큰 차이를 보여 줄 때
- 가운데에 숫자를 둘 필요가 없을 때

**쓰면 안 될 때**
- 항목이 다섯 개를 넘을 때(막대 그래프 사용)
- 비슷한 크기의 조각을 비교할 때
- 가운데에 합계를 보여 줄 때(도넛 차트 사용)

**대안 패턴**
- 도넛 차트 (`donut-chart` → data-viz.md): 가운데에 합계를 보여 줄 때
- 누적 막대 그래프 (`stacked-bar-chart` → data-viz.md): 여러 기간의 구성을 나란히 볼 때

**접근성 체크**
- 범례 항목은 버튼이라 Tab으로 옮기며 각 조각을 강조합니다.
- 범례에 값과 비율을 글자로 적어 조각을 보지 않아도 읽힙니다.
- 조각 사이에 2px 흰 선을 둬 색이 비슷해도 경계가 보입니다.

**핵심 코드**
- 구현 키워드: SVG, path, button
- 컴포넌트: `templates/pie-chart/PieChart.tsx`
- 사용 예: `templates/pie-chart/PieChartDemo.tsx`
- 내보내는 것: PieChart

```tsx
export interface PieChartProps {
  readonly title: string;
  /** Up to three parts plus an optional "기타" part (see otherLabel). */
  readonly data: readonly PieDatum[];
  readonly format?: (value: number) => string;
  /** Part drawn in grey, so it never takes a series colour. */
  readonly otherLabel?: string;
}
```

---

## venn-diagram — 벤 다이어그램 (Venn Diagram)

> 두세 집합이 겹치는 부분과 각 영역의 수

두세 개의 원을 겹쳐 그리고, 겹침에 따라 나뉜 영역마다 해당하는 수를 적습니다. 원 크기는 같게 두고 숫자가 크기를 말하게 하며, 범례에서 집합을 고르면 그 원을 강조하고 전체 수를 읽어 줍니다.

- 다른 이름: 겹친 원, 집합 다이어그램, 교집합 차트, venn diagram, set overlap
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/venn-diagram
- 이름의 유래: 1880년 영국 논리학자 존 벤(John Venn)이 소개해 그의 이름이 붙었어요.

**언제 쓰나**
- 두세 그룹이 얼마나 겹치는지 보여 줄 때
- 중복 동의, 중복 구매처럼 교집합이 중요할 때
- 영역별 정확한 수를 함께 보여 줄 때

**쓰면 안 될 때**
- 집합이 네 개 이상일 때
- 겹침 비율을 면적으로 정확히 비교해야 할 때
- 겹치지 않는 그룹을 비교할 때(막대 그래프 사용)

**대안 패턴**
- 누적 막대 그래프 (`stacked-bar-chart` → data-viz.md): 겹침 없이 구성을 비교할 때
- 버블 차트 (`bubble-chart` → data-viz.md): 원 크기로 양을 비교할 때

**접근성 체크**
- 범례 버튼은 aria-pressed로 선택 상태를 알립니다.
- 고른 집합의 합계를 aria-live로 읽어 줍니다.
- 모든 영역의 수를 화면 읽기용 목록으로도 둡니다.

**핵심 코드**
- 구현 키워드: SVG, aria-pressed, aria-live
- 컴포넌트: `templates/venn-diagram/VennDiagram.tsx`
- 사용 예: `templates/venn-diagram/VennDiagramDemo.tsx`
- 내보내는 것: VennDiagram

```tsx
export interface VennDiagramProps {
  readonly title: string;
  /** Two or three sets. Circles are the same size; the numbers carry the sizes. */
  readonly sets: readonly VennSet[];
  /** Every region with its exclusive count: only A, A and B only, all three… */
  readonly regions: readonly VennRegion[];
  readonly format?: (value: number) => string;
  readonly describe?: (set: string, total: string, shared: string) => string;
}
```

---

## bubble-chart — 버블 차트 (Bubble Chart)

> 위치와 원 크기로 세 값을 비교

두 값으로 원의 위치를, 세 번째 값으로 원의 면적을 정해 여러 항목을 한 번에 비교합니다. 원은 반투명하게 겹치고 흰 테두리로 경계를 지키며, 가리킨 원은 맨 앞으로 나와 값을 읽어 줍니다.

- 다른 이름: 거품 차트, 원 크기 차트, 3변수 산점도, bubble chart, bubble plot
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/bubble-chart

**언제 쓰나**
- 가격, 판매량, 리뷰 수처럼 세 값을 함께 볼 때
- 항목이 4~12개 정도일 때
- 어느 영역에 큰 항목이 몰렸는지 볼 때

**쓰면 안 될 때**
- 원 크기의 작은 차이를 비교해야 할 때
- 항목이 많아 원이 심하게 겹칠 때(산점도 사용)
- 값이 두 개뿐일 때(산점도 사용)

**대안 패턴**
- 산점도 (`scatter-plot` → data-viz.md): 두 값의 관계만 볼 때
- 막대 그래프 (`bar-chart` → data-viz.md): 한 값을 정확히 비교할 때

**접근성 체크**
- 원 크기는 반지름이 아닌 면적에 비례해 과장하지 않습니다.
- 원 안에 항목 이름을 적어 색에만 기대지 않습니다.
- 표로 보기를 펼치면 모든 값을 표로 볼 수 있습니다.

**핵심 코드**
- 구현 키워드: SVG, details
- 컴포넌트: `templates/bubble-chart/BubbleChart.tsx`
- 사용 예: `templates/bubble-chart/BubbleChartDemo.tsx`
- 내보내는 것: BubbleChart

```tsx
export interface BubbleChartProps {
  readonly title: string;
  readonly data: readonly BubbleDatum[];
  readonly xLabel: string;
  readonly yLabel: string;
  readonly sizeLabel: string;
  readonly describe: (datum: BubbleDatum) => string;
  readonly sizeNote?: (sizeLabel: string) => string;
  readonly xMax?: number;
  readonly yMax?: number;
  readonly tableLabel?: string;
}
```

---

## radar-chart — 방사형 차트 (Radar Chart)

> 여러 항목을 원 둘레에 놓아 강약 비교

같은 척도로 잰 여러 항목을 원 둘레에 축으로 놓고 값을 이어 모양을 만듭니다. 모양으로 강점과 약점을 한눈에 보고, 두 대상을 겹쳐 서로 어디가 다른지 비교합니다.

- 다른 이름: 레이더 차트, 거미줄 차트, 스파이더 차트, radar chart, spider chart
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/radar-chart

**언제 쓰나**
- 제품, 선수처럼 한 대상의 여러 능력치를 볼 때
- 같은 척도(5점 만점 등)로 잰 3~8개 항목
- 두 대상의 강약 모양을 비교할 때

**쓰면 안 될 때**
- 항목마다 단위가 다를 때
- 세 대상 이상을 겹칠 때(막대 그래프 사용)
- 정확한 값 비교가 중요할 때(표 사용)

**대안 패턴**
- 막대 그래프 (`bar-chart` → data-viz.md): 항목별 값을 정확히 비교할 때
- 데이터 테이블 (`data-table` → list-table.md): 여러 대상을 숫자로 비교할 때

**접근성 체크**
- 두 계열은 범례와 다른 색으로 구분하고, 겹친 면은 반투명으로 둡니다.
- 축 이름을 글자로 적습니다.
- 표로 보기에 모든 점수를 만점과 함께 적습니다.

**핵심 코드**
- 구현 키워드: SVG, polygon, details
- 컴포넌트: `templates/radar-chart/RadarChart.tsx`
- 사용 예: `templates/radar-chart/RadarChartDemo.tsx`
- 내보내는 것: RadarChart

```tsx
export interface RadarChartProps {
  readonly title: string;
  /** Three to eight measures on the same scale, e.g. scores out of 5. */
  readonly axes: readonly string[];
  readonly max: number;
  /** One or two series; more overlap too much to read. */
  readonly series: readonly RadarSeries[];
  readonly tableLabel?: string;
}
```

---

## scatter-plot — 산점도 (Scatter Plot)

> 두 값의 관계와 동떨어진 점

두 값을 가로와 세로 위치로 삼아 점을 찍어, 함께 늘어나는지와 무리에서 동떨어진 점이 있는지 봅니다. 아무 곳이나 가리키면 가장 가까운 점을 읽어 주고, 평균선을 켜면 네 구역으로 나눠 볼 수 있습니다.

- 다른 이름: 분산형 차트, 점 그래프, 상관 차트, scatter plot, scatter chart
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/scatter-plot

**언제 쓰나**
- 두 값의 관계(거리와 시간, 가격과 판매량)를 볼 때
- 이상한 점을 찾을 때
- 점이 수십 개 이상일 때

**쓰면 안 될 때**
- 순서 있는 축의 변화(선 그래프 사용)
- 세 번째 값까지 보여 줄 때(버블 차트 사용)
- 점이 몇 개뿐일 때(표 사용)

**대안 패턴**
- 버블 차트 (`bubble-chart` → data-viz.md): 세 번째 값을 원 크기로 더할 때
- 선 그래프 (`line-chart` → data-viz.md): 시간 순서의 변화를 볼 때

**접근성 체크**
- 가장 가까운 점을 찾아 주므로 작은 점을 정확히 가리키지 않아도 됩니다.
- 점에 흰 테두리를 둬 겹쳐도 하나씩 보입니다.
- 표로 보기를 펼치면 모든 점을 표로 볼 수 있습니다.

**핵심 코드**
- 구현 키워드: SVG, details
- 컴포넌트: `templates/scatter-plot/ScatterPlot.tsx`
- 사용 예: `templates/scatter-plot/ScatterPlotDemo.tsx`
- 내보내는 것: ScatterPlot

```tsx
export interface ScatterPlotProps {
  readonly title: string;
  readonly points: readonly ScatterPoint[];
  readonly xLabel: string;
  readonly yLabel: string;
  readonly xMax: number;
  readonly yMax: number;
  readonly describe: (point: ScatterPoint) => string;
  /** Dashed lines at the mean of each axis. */
  readonly showMean?: boolean;
  readonly meanLabel?: (x: number, y: number) => string;
  readonly tableLabel?: string;
}
```

---

## area-chart — 영역 그래프 (Area Chart)

> 시간에 따른 양을 선 아래 면적으로 표시

선 그래프 아래를 옅게 채워 시간에 따른 양의 크기를 강조합니다. 0에서 시작하는 축 위에 그리고, 포인터나 좌우 화살표로 기준선을 옮기면 그날의 값을 읽어 줍니다.

- 다른 이름: 면적 그래프, 영역 차트, 누적 영역, area chart, area graph
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/area-chart

**언제 쓰나**
- 방문자, 매출처럼 양의 흐름을 강조할 때
- 계열이 하나일 때
- 0부터의 크기가 의미 있을 때

**쓰면 안 될 때**
- 여러 계열을 비교할 때(선 그래프 사용)
- 0과 먼 범위의 작은 변화를 볼 때(선 그래프 사용)
- 카드 안의 작은 추세(스파크라인 사용)

**대안 패턴**
- 선 그래프 (`line-chart` → data-viz.md): 여러 계열을 비교할 때
- 스파크라인 (`sparkline` → data-viz.md): 작은 자리에 추세만 보여 줄 때

**접근성 체크**
- 차트 영역에 포커스를 두고 ←/→로 날짜를 옮기면 값을 aria-live로 읽어 줍니다.
- 면은 옅게 칠하고 선을 함께 그려 경계를 분명히 합니다.
- 표로 보기를 펼치면 모든 값을 표로 볼 수 있습니다.

**핵심 코드**
- 구현 키워드: SVG, aria-live, details
- 컴포넌트: `templates/area-chart/AreaChart.tsx`
- 사용 예: `templates/area-chart/AreaChartDemo.tsx`
- 내보내는 것: AreaChart

```tsx
export interface AreaChartProps {
  readonly title: string;
  readonly labels: readonly string[];
  readonly values: readonly number[];
  readonly format?: (value: number) => string;
  readonly tableLabel?: string;
}
```

---

## histogram — 히스토그램 (Histogram)

> 값을 같은 구간으로 나눠 분포의 모양 표시

많은 값을 같은 너비의 구간으로 나누고, 구간마다 몇 개가 들어가는지 막대로 보여 줍니다. 구간이 이어지므로 막대를 붙여 그리고, 구간 너비를 바꾸면 같은 데이터가 다른 모양으로 보인다는 점도 확인할 수 있습니다.

- 다른 이름: 도수 분포, 분포 그래프, 구간 막대, histogram, frequency distribution
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/histogram
- 이름의 유래: 1890년대 통계학자 칼 피어슨(Karl Pearson)이 처음 쓴 말로 알려져 있어요.

**언제 쓰나**
- 주문 금액, 응답 시간처럼 값이 어떻게 퍼져 있는지 볼 때
- 값이 수십 개 이상일 때
- 한쪽으로 치우쳤는지, 봉우리가 몇 개인지 볼 때

**쓰면 안 될 때**
- 범주별 비교(세로 막대 그래프 사용)
- 값이 몇 개뿐일 때
- 두 값의 관계(산점도 사용)

**대안 패턴**
- 세로 막대 그래프 (`column-chart` → data-viz.md): 정해진 범주를 비교할 때
- 산점도 (`scatter-plot` → data-viz.md): 두 값의 관계를 볼 때

**접근성 체크**
- 막대를 가리키면 구간과 개수를 글자로 보여 줍니다.
- 표로 보기에 모든 구간과 개수를 적습니다.
- 축 양 끝 값을 글자로 적습니다.

**핵심 코드**
- 구현 키워드: CSS flex, details
- 컴포넌트: `templates/histogram/Histogram.tsx`
- 사용 예: `templates/histogram/HistogramDemo.tsx`
- 내보내는 것: Histogram

```tsx
export interface HistogramProps {
  readonly title: string;
  /** Raw values; the chart counts them into bins. */
  readonly values: readonly number[];
  readonly min: number;
  readonly max: number;
  readonly binSize: number;
  /** Name of one bin, e.g. "2만~3만 원". */
  readonly formatBin: (start: number, end: number) => string;
  readonly formatCount?: (count: number) => string;
  /** Labels the two ends of the axis. */
  readonly formatEdge?: (value: number) => string;
  readonly tableLabel?: string;
}
```

---

## treemap — 트리맵 (Treemap)

> 전체를 사각형 면적으로 나눠 크기 비교

전체 사각형을 항목의 값만큼 작은 사각형으로 나눕니다. 큰 항목부터 정사각형에 가깝게 배치해 면적을 비교하기 쉽게 하고, 자리가 넉넉한 칸에는 이름과 값을 직접 적습니다.

- 다른 이름: 트리 맵, 면적 차트, 사각형 비율 차트, treemap, squarified treemap
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/treemap
- 이름의 유래: 1990년대 초 벤 슈나이더만(Ben Shneiderman)이 하드디스크에서 어떤 폴더가 공간을 차지하는지 보려고 고안했어요. 나무(tree) 구조를 지도(map)처럼 펼친다는 뜻이에요.

**언제 쓰나**
- 저장 공간, 예산처럼 전체를 이루는 항목이 많을 때
- 어느 항목이 대부분을 차지하는지 보여 줄 때
- 원형 차트에 넣기엔 항목이 다섯 개를 넘을 때

**쓰면 안 될 때**
- 비슷한 크기를 정확히 비교할 때(막대 그래프 사용)
- 시간에 따른 변화(영역 그래프 사용)
- 항목이 두세 개뿐일 때(파이 차트 사용)

**대안 패턴**
- 파이 차트 (`pie-chart` → data-viz.md): 항목이 몇 개뿐일 때
- 막대 그래프 (`bar-chart` → data-viz.md): 정확한 크기 비교가 중요할 때

**접근성 체크**
- 색 대신 칸 안의 이름과 값으로 항목을 구분합니다.
- 작은 칸은 가리키면 이름과 비율을 읽어 줍니다.
- 표로 보기에 모든 항목과 비율을 적습니다.

**핵심 코드**
- 구현 키워드: SVG, squarify, details
- 컴포넌트: `templates/treemap/Treemap.tsx`
- 사용 예: `templates/treemap/TreemapDemo.tsx`
- 내보내는 것: Treemap

```tsx
export interface TreemapProps {
  readonly title: string;
  readonly data: readonly TreemapDatum[];
  readonly format?: (value: number) => string;
  readonly tableLabel?: string;
}
```

---

## waterfall-chart — 폭포 차트 (Waterfall Chart)

> 늘고 준 항목을 차례로 쌓아 결과까지 표시

시작 값에서 출발해 늘어나는 항목과 줄어드는 항목을 차례로 떠 있는 막대로 쌓고, 마지막에 결과를 보여 줍니다. 매출에서 순이익까지처럼 어떤 항목이 결과를 얼마나 바꿨는지 한눈에 봅니다.

- 다른 이름: 워터폴 차트, 증감 차트, 브리지 차트, waterfall chart, bridge chart
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/waterfall-chart

**언제 쓰나**
- 매출에서 순이익까지처럼 단계별 증감을 설명할 때
- 재고, 인원처럼 들어오고 나간 양을 볼 때
- 무엇이 결과를 가장 많이 바꿨는지 찾을 때

**쓰면 안 될 때**
- 항목 사이에 순서나 누적 관계가 없을 때(막대 그래프 사용)
- 시간에 따른 값 자체의 변화(선 그래프 사용)
- 단계가 열 개를 넘을 때

**대안 패턴**
- 막대 그래프 (`bar-chart` → data-viz.md): 항목별 크기만 비교할 때
- 퍼널 분석 (`funnel-analysis` → ux-research.md): 단계마다 줄어드는 사람 수를 볼 때

**접근성 체크**
- 늘어남과 줄어듦을 색과 함께 +, − 부호로 적습니다.
- 막대마다 값을 글자로 적고, 가리키면 누적 합계를 읽어 줍니다.
- 표로 보기에 변화량과 누적 값을 함께 적습니다.

**핵심 코드**
- 구현 키워드: CSS, details
- 컴포넌트: `templates/waterfall-chart/WaterfallChart.tsx`
- 사용 예: `templates/waterfall-chart/WaterfallChartDemo.tsx`
- 내보내는 것: WaterfallChart

```tsx
export interface WaterfallChartProps {
  readonly title: string;
  readonly start: WaterfallStep;
  readonly steps: readonly WaterfallStep[];
  /** Name of the final total bar, e.g. "순이익". */
  readonly endLabel: string;
  readonly format?: (value: number) => string;
  readonly legend?: { readonly up: string; readonly down: string; readonly total: string };
  readonly tableLabel?: string;
}
```

---

## box-plot — 상자 그림 (Box Plot)

> 중앙값, 가운데 50%, 범위로 분포 요약

그룹마다 값의 가운데 절반을 상자로, 중앙값을 선으로, 보통의 범위를 수염으로, 그 밖에 동떨어진 값을 점으로 그립니다. 평균 하나로는 보이지 않는 퍼짐과 치우침을 여러 그룹에서 나란히 비교합니다.

- 다른 이름: 박스 플롯, 상자 수염 그림, 사분위 차트, box plot, box and whisker
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/box-plot
- 이름의 유래: 1970년대 통계학자 존 튜키(John Tukey)가 탐색적 데이터 분석을 위해 소개했어요. 상자(box)와 수염(whisker) 모양이라 상자 수염 그림이라고도 해요.

**언제 쓰나**
- 지역, 요일 같은 그룹의 퍼짐을 비교할 때
- 동떨어진 값이 있는지 확인할 때
- 평균만으로 오해할 수 있는 데이터

**쓰면 안 될 때**
- 상자 그림을 읽기 낯선 사람에게 보여 줄 때(히스토그램 사용)
- 값이 몇 개뿐일 때(점으로 모두 보여 주기)
- 분포 봉우리가 두 개 이상일 때(히스토그램 사용)

**대안 패턴**
- 히스토그램 (`histogram` → data-viz.md): 한 그룹의 분포 모양을 자세히 볼 때
- 산점도 (`scatter-plot` → data-viz.md): 값 하나하나를 모두 보여 줄 때

**접근성 체크**
- 가리키면 중앙값과 가운데 50% 범위를 글자로 보여 줍니다.
- 표로 보기에 그룹별 다섯 숫자와 동떨어진 값을 적습니다.
- 상자와 동떨어진 값은 모양과 색을 모두 다르게 그립니다.

**핵심 코드**
- 구현 키워드: quantile, details
- 컴포넌트: `templates/box-plot/BoxPlot.tsx`
- 사용 예: `templates/box-plot/BoxPlotDemo.tsx`
- 내보내는 것: boxStats, BoxPlot

```tsx
export interface BoxPlotProps {
  readonly title: string;
  readonly groups: readonly BoxGroup[];
  readonly min: number;
  readonly max: number;
  readonly format?: (value: number) => string;
  readonly labels?: {
    readonly median: string;
    readonly middle: string;
    readonly range: string;
    readonly outliers: string;
  };
  readonly tableLabel?: string;
}
```

---

## bullet-chart — 불릿 차트 (Bullet Chart)

> 한 지표를 목표선과 평가 구간에 견줘 표시

막대 하나에 현재 값, 목표선, 나쁨·보통·좋음 구간을 겹쳐 그리는 작은 차트입니다. 게이지보다 자리를 덜 차지해 여러 지표를 쌓아 두기 좋고, 값과 목표를 글자로 함께 적습니다.

- 다른 이름: 불렛 차트, 목표 대비 막대, KPI 막대, bullet chart, bullet graph
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/bullet-chart
- 이름의 유래: 2005년 데이터 시각화 전문가 스티븐 퓨(Stephen Few)가 대시보드의 게이지를 대신하려고 고안했어요. 총알(bullet)처럼 가늘고 긴 막대 모양이에요.

**언제 쓰나**
- 대시보드에 목표가 있는 지표를 여러 개 둘 때
- 게이지를 놓을 자리가 부족할 때
- 값이 어느 평가 구간에 있는지 보여 줄 때

**쓰면 안 될 때**
- 목표나 기준이 없을 때(막대 그래프 사용)
- 지표가 하나뿐이라 크게 보여 줄 때(게이지 사용)
- 시간에 따른 변화(선 그래프 사용)

**대안 패턴**
- 게이지 (`gauge` → data-viz.md): 지표 하나를 크게 보여 줄 때
- KPI 카드 (`kpi-card` → data-viz.md): 숫자와 증감만 보여 줄 때

**접근성 체크**
- role="meter"와 aria-valuetext로 값과 목표를 함께 알립니다.
- 평가 구간은 회색 농도로만 나눠 색에 의미를 겹치지 않습니다.
- 구간 기준을 글자로 따로 적습니다.

**핵심 코드**
- 구현 키워드: role=meter, CSS
- 컴포넌트: `templates/bullet-chart/BulletChart.tsx`
- 사용 예: `templates/bullet-chart/BulletChartDemo.tsx`
- 내보내는 것: BulletChart

```tsx
export interface BulletChartProps {
  readonly label: string;
  readonly value: number;
  readonly target: number;
  readonly max: number;
  /** Upper ends of the qualitative bands, low to high, e.g. [50, 75] for poor / fair / good. */
  readonly bands: readonly number[];
  readonly format?: (value: number) => string;
  readonly targetLabel?: (target: string) => string;
}
```

---

## waffle-chart — 와플 차트 (Waffle Chart)

> 100칸 격자로 비율을 개수처럼 표시

10×10 격자의 한 칸을 1%로 삼아 비율을 칠합니다. "100명 중 68명"처럼 개수로 읽혀 퍼센트가 낯선 사람에게도 쉽게 전달되고, 범례에 모든 비율을 글자로 적습니다.

- 다른 이름: 격자 비율 차트, 100칸 차트, 아이콘 배열 차트, waffle chart, square pie
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/waffle-chart

**언제 쓰나**
- 설문 결과처럼 하나의 비율을 쉽게 전할 때
- 비율을 사람 수처럼 느끼게 하고 싶을 때
- 항목이 1~3개일 때

**쓰면 안 될 때**
- 소수점까지 정확한 비율(숫자로 표시)
- 항목이 네 개 이상일 때(막대 그래프 사용)
- 여러 그룹의 비율을 비교할 때(누적 막대 그래프 사용)

**대안 패턴**
- 파이 차트 (`pie-chart` → data-viz.md): 비율을 조각으로 보여 줄 때
- 누적 막대 그래프 (`stacked-bar-chart` → data-viz.md): 여러 그룹을 나란히 비교할 때

**접근성 체크**
- 격자는 aria-hidden이고 범례에 모든 비율을 글자로 적습니다.
- 칸을 범례와 같은 순서로 채웁니다.
- 한 칸이 얼마인지 글자로 알려 줍니다.

**핵심 코드**
- 구현 키워드: CSS grid
- 컴포넌트: `templates/waffle-chart/WaffleChart.tsx`
- 사용 예: `templates/waffle-chart/WaffleChartDemo.tsx`
- 내보내는 것: WaffleChart

```tsx
export interface WaffleChartProps {
  readonly title: string;
  /** Up to three parts; whatever is left is drawn as empty grey squares. */
  readonly parts: readonly WafflePart[];
  readonly restLabel?: string;
}
```

---

## calendar-heatmap — 달력 히트맵 (Calendar Heatmap)

> 날짜별 값을 달력 칸의 농도로 표시

한 달이나 한 해를 요일과 주로 나눈 달력 칸에 놓고, 날짜별 값을 한 가지 색의 진하기로 칠합니다. 운동, 기록처럼 꾸준함과 요일 리듬이 보이고, 칸을 가리키거나 화살표로 옮기면 그날의 값을 읽어 줍니다.

- 다른 이름: 잔디 그래프, 활동 달력, 기여 그래프, calendar heatmap, contribution graph
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/calendar-heatmap

**언제 쓰나**
- 습관, 활동 기록의 꾸준함을 보여 줄 때
- 요일별 리듬을 찾을 때
- 하루 단위 값이 한 달 이상 있을 때

**쓰면 안 될 때**
- 정확한 값을 비교할 때(막대 그래프 사용)
- 날짜가 아닌 두 기준의 분포(히트맵 사용)
- 값이 며칠뿐일 때

**대안 패턴**
- 히트맵 (`heatmap` → data-viz.md): 요일과 시간처럼 두 기준의 분포를 볼 때
- 세로 막대 그래프 (`column-chart` → data-viz.md): 날짜별 값을 정확히 비교할 때

**접근성 체크**
- 달력에 포커스를 두고 화살표로 날짜를 옮기면 값을 aria-live로 읽어 줍니다.
- 값이 없는 날도 쉰 날처럼 글자로 알려 줍니다.
- 한 가지 색의 밝기로만 크기를 나타내 색약에도 순서가 보입니다.

**핵심 코드**
- 구현 키워드: CSS grid, aria-live
- 컴포넌트: `templates/calendar-heatmap/CalendarHeatmap.tsx`
- 사용 예: `templates/calendar-heatmap/CalendarHeatmapDemo.tsx`
- 내보내는 것: CalendarHeatmap

```tsx
export interface CalendarHeatmapProps {
  readonly title: string;
  /** Values for day 1, 2, 3… of the month. */
  readonly values: readonly number[];
  /** Day of the week the 1st falls on, 0 = Monday … 6 = Sunday. */
  readonly firstWeekday: number;
  readonly weekdays?: readonly string[];
  readonly describe: (day: number, value: number) => string;
  readonly lowLabel?: string;
  readonly highLabel?: string;
}
```

---

## slope-chart — 기울기 차트 (Slope Chart)

> 두 시점 사이의 증감과 순위 변화

항목마다 두 시점의 값을 양쪽 세로선에 찍고 선으로 잇습니다. 오르는 선과 내리는 선, 서로 엇갈리는 선으로 증감과 순위 변화를 한 번에 보여 주고, 가리킨 항목만 남기고 나머지는 흐리게 합니다.

- 다른 이름: 슬로프 차트, 전후 비교 차트, 두 시점 비교, slope chart, slopegraph
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/slope-chart
- 이름의 유래: 에드워드 터프티(Edward Tufte)가 1983년 책 「정량 정보의 시각적 표현」에서 소개한 형식이에요.

**언제 쓰나**
- 작년과 올해처럼 두 시점만 비교할 때
- 순위가 바뀐 항목을 강조할 때
- 항목이 3~8개일 때

**쓰면 안 될 때**
- 시점이 세 개 이상일 때(선 그래프 사용)
- 항목이 많아 선이 엉킬 때
- 한 시점의 크기만 비교할 때(막대 그래프 사용)

**대안 패턴**
- 선 그래프 (`line-chart` → data-viz.md): 시점이 많을 때
- 막대 그래프 (`bar-chart` → data-viz.md): 한 시점의 크기를 비교할 때

**접근성 체크**
- 양 끝에 값을 글자로 적어 선 기울기를 읽지 않아도 됩니다.
- 오름과 내림을 색과 함께 선 방향으로 보여 줍니다.
- 모든 항목의 두 값을 화면 읽기용 목록으로 둡니다.

**핵심 코드**
- 구현 키워드: SVG, sr-only
- 컴포넌트: `templates/slope-chart/SlopeChart.tsx`
- 사용 예: `templates/slope-chart/SlopeChartDemo.tsx`
- 내보내는 것: SlopeChart

```tsx
export interface SlopeChartProps {
  readonly title: string;
  readonly items: readonly SlopeItem[];
  readonly beforeLabel: string;
  readonly afterLabel: string;
  readonly format?: (value: number) => string;
  readonly min?: number;
  readonly max?: number;
}
```

---

## polar-area-chart — 극좌표 차트 (Polar Area Chart)

> 반복되는 값을 같은 각도의 조각 길이로 표시

원을 같은 각도로 나누고 조각마다 값만큼 바깥으로 뻗게 그립니다. 월, 시간처럼 한 바퀴 도는 데이터에서 어느 때 값이 몰리는지 보이고, 반지름은 제곱근으로 키워 조각 면적이 값과 맞게 합니다.

- 다른 이름: 나이팅게일 차트, 장미 차트, 방사형 막대, polar area chart, rose chart
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/polar-area-chart
- 이름의 유래: 1858년 플로렌스 나이팅게일(Florence Nightingale)이 크림 전쟁 병사들의 사망 원인을 보여 주려고 그린 그래프로 유명해, 나이팅게일 로즈라고도 불러요.

**언제 쓰나**
- 월별, 시간대별처럼 순환하는 데이터
- 계절성이나 하루 리듬을 보여 줄 때
- 항목이 6~24개일 때

**쓰면 안 될 때**
- 정확한 값 비교(세로 막대 그래프 사용)
- 순환하지 않는 항목
- 비율을 보여 줄 때(파이 차트 사용)

**대안 패턴**
- 세로 막대 그래프 (`column-chart` → data-viz.md): 같은 값을 정확히 비교할 때
- 방사형 차트 (`radar-chart` → data-viz.md): 여러 항목 점수를 모양으로 비교할 때

**접근성 체크**
- 조각을 가리키면 이름과 값을 글자로 보여 줍니다.
- 조각 사이 흰 테두리로 경계를 구분합니다.
- 표로 보기에 모든 값을 적습니다.

**핵심 코드**
- 구현 키워드: SVG, details
- 컴포넌트: `templates/polar-area-chart/PolarAreaChart.tsx`
- 사용 예: `templates/polar-area-chart/PolarAreaChartDemo.tsx`
- 내보내는 것: PolarAreaChart

```tsx
export interface PolarAreaChartProps {
  readonly title: string;
  /** Usually a cycle: months, hours, days of the week. */
  readonly data: readonly PolarDatum[];
  readonly format?: (value: number) => string;
  readonly tableLabel?: string;
}
```

---

## gantt-chart — 간트 차트 (Gantt Chart)

> 작업 기간을 막대로 그리고, 한 작업이 늘면 이어진 작업도 함께 밀기

간트 차트는 작업을 날짜 축 위의 막대로 그려 언제 시작해 언제 끝나는지 한눈에 보여 줍니다. 앞 작업이 끝나야 시작하는 작업은 연결해 두어, 한 막대의 기간을 늘리면 뒤 작업이 함께 밀리고 전체가 언제 끝나는지 바로 알 수 있습니다.

- 다른 이름: 간트, 일정표, 프로젝트 일정, gantt chart, gantt, project timeline
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/gantt-chart
- 이름의 유래: 헨리 간트(Henry Gantt)가 1910년대 공장 작업 일정을 관리하려고 만든 막대 일정표에서 이름을 따왔습니다.

**언제 쓰나**
- 작업마다 기간이 있고 순서가 서로 묶여 있는 일정을 계획할 때
- 한 작업이 늦어지면 전체 일정이 어떻게 바뀌는지 바로 봐야 할 때
- 여러 사람이 같은 일정표를 보고 마감을 맞출 때

**쓰면 안 될 때**
- 순서 없이 상태만 관리하면 될 때(칸반 보드)
- 일어난 일을 시간순으로 기록만 할 때(타임라인)
- 작업이 수백 개라 막대가 한 화면에 들어오지 않을 때

**대안 패턴**
- 칸반 보드 (`kanban-board` → list-table.md): 날짜보다 작업 상태가 중요할 때
- 타임라인 (`timeline` → list-table.md): 지난 일을 시간순으로 보여 줄 때

**접근성 체크**
- 막대 끝 조절 핸들을 버튼으로 만들고 ←/→로 하루씩 늘리고 줄일 수 있게 합니다.
- 핸들 이름에 작업 이름과 지금 기간을 함께 넣습니다.
- 밀린 작업과 끝나는 날은 role="status"로 알립니다.
- 밀린 막대는 색만이 아니라 상태 문장으로도 알리고, 모든 기간을 표로 제공합니다.

**핵심 코드**
- 구현 키워드: Scheduling, Dependencies
- 컴포넌트: `templates/gantt-chart/GanttChart.tsx`
- 사용 예: `templates/gantt-chart/GanttChartDemo.tsx`
- 내보내는 것: schedule, lastDayOf, GanttChart

```tsx
export interface GanttChartProps {
  readonly tasks: readonly GanttTask[];
  /** Number of day columns on the timeline. */
  readonly span: number;
  readonly labels: GanttChartLabels;
}
```

---

## candlestick-chart — 캔들스틱 차트 (Candlestick Chart)

> 하루의 시가·고가·저가·종가를 봉 하나로 그리기

캔들스틱 차트는 기간마다 시가와 종가를 몸통으로, 고가와 저가를 꼬리로 그려 가격이 얼마나 움직였는지 보여 줍니다. 한국은 상승을 빨강, 하락을 파랑으로 쓰고 해외는 상승을 초록으로 쓰므로, 색만이 아니라 속이 빈 봉과 찬 봉, 문장으로도 방향을 알려야 합니다.

- 다른 이름: 봉차트, 캔들 차트, 일봉, 주가 차트, candlestick chart, ohlc chart
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/candlestick-chart
- 이름의 유래: 18세기 일본 쌀 상인 혼마 무네히사가 쌀 가격을 기록하던 방식에서 시작됐다고 알려져 있습니다.

**언제 쓰나**
- 주가·환율·코인처럼 기간 안의 가격 범위가 중요한 값을 보여 줄 때
- 그날 올랐는지 내렸는지와 변동 폭을 함께 비교할 때
- 숫자에 익숙한 사용자가 여러 날의 흐름을 빠르게 훑을 때

**쓰면 안 될 때**
- 종가 흐름만 보여 주면 될 때(라인 차트)
- 가격에 익숙하지 않은 일반 사용자에게 처음 보여 줄 때
- 값이 시간 순서가 아닌 분포일 때(박스 플롯)

**대안 패턴**
- 선 그래프 (`line-chart` → data-viz.md): 종가 흐름만 보여 줄 때
- 상자 그림 (`box-plot` → data-viz.md): 시간 순서 없이 값의 분포를 비교할 때

**접근성 체크**
- 차트를 포커스할 수 있는 그룹으로 만들고 ←/→로 날짜를 옮깁니다.
- 읽기 문장에 상승·하락과 등락률, 시가·고가·저가·종가를 모두 씁니다.
- 상승은 속이 빈 봉, 하락은 찬 봉으로 그려 색을 구분하지 못해도 방향을 읽을 수 있게 합니다.
- 모든 가격을 표로 제공합니다.

**핵심 코드**
- 구현 키워드: Finance, Price ranges
- 컴포넌트: `templates/candlestick-chart/CandlestickChart.tsx`
- 사용 예: `templates/candlestick-chart/CandlestickChartDemo.tsx`
- 내보내는 것: CandlestickChart

```tsx
export interface CandlestickChartProps {
  readonly candles: readonly Candle[];
  /** "kr": rising red, falling blue (Korean markets). "global": rising green, falling red. */
  readonly colors?: "kr" | "global";
  readonly format?: (value: number) => string;
  readonly labels: CandlestickChartLabels;
}
```

---

## choropleth-map — 단계 구분도 (Choropleth Map)

> 지역마다 값을 몇 단계 색으로 칠해 비교하기

단계 구분도는 지역을 값에 따라 몇 단계의 색으로 칠해 어디가 높고 낮은지 보여 줍니다. 면적이 큰 지역이 더 중요해 보이지 않도록 같은 크기의 타일로 그리고, 범례 단계를 누르면 그 구간의 지역만 남겨 비교할 수 있게 합니다.

- 다른 이름: 지역별 색칠 지도, 단계구분도, 타일 지도, 지도 히트맵, choropleth map, tile map
- 라이브 데모: https://ui-pattern-atlas.pages.dev/patterns/choropleth-map
- 이름의 유래: 1826년 프랑스의 샤를 뒤팽(Charles Dupin)이 지역별 교육 수준을 명암으로 칠한 지도가 처음으로 꼽힙니다.

**언제 쓰나**
- 구·시도처럼 정해진 지역별 값을 비교할 때
- 값이 지역 위치와 함께 읽혀야 의미가 있을 때
- 높은 곳과 낮은 곳의 분포를 한눈에 보여 줄 때

**쓰면 안 될 때**
- 정확한 순위를 비교해야 할 때(막대 차트)
- 값이 인구 수처럼 지역 크기에 비례할 때(비율로 바꾸기)
- 지역이 너무 많아 타일이 읽히지 않을 때

**대안 패턴**
- 막대 그래프 (`bar-chart` → data-viz.md): 지역 순위를 정확히 비교할 때
- 히트맵 (`heatmap` → data-viz.md): 지도 없이 두 축의 값을 색으로 비교할 때

**접근성 체크**
- 타일을 로빙 포커스 버튼으로 만들고 화살표 키로 위치상 가까운 지역으로 이동합니다.
- 각 타일 이름에 지역, 값, 구간을 함께 넣습니다.
- 범례 단계 버튼은 aria-pressed로 켜짐을 알립니다.
- 자료 없는 지역은 가장 옅은 색이 아니라 빗금으로 구분합니다.

**핵심 코드**
- 구현 키워드: Maps, Regional data
- 컴포넌트: `templates/choropleth-map/ChoroplethMap.tsx`
- 사용 예: `templates/choropleth-map/ChoroplethMapDemo.tsx`
- 내보내는 것: stepOf, ChoroplethMap

```tsx
export interface ChoroplethMapProps {
  readonly regions: readonly MapRegion[];
  /** Upper bounds of each colour step except the last, e.g. [1000, 2000, 3000, 4000]. */
  readonly breaks: readonly number[];
  readonly labels: ChoroplethMapLabels;
}
```
