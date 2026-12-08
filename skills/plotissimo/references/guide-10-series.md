<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 10) -->

## 10. Series

Options for every series type:

| Option | Default | Meaning |
|---|---|---|
| `type` | the chart's `seriesType` | `"line"`, `"bar"`, `"bubble"`, … (each chart type's series, e.g. `"variwide"`, `"dumbbell"`) |
| `name` | `""` | the name in the legend |
| `id` | | a name for your code and for `linkedTo`, not shown |
| `data` | `[]` | the data, see below |
| `linkedTo` | | calculate this series from another series, by its `id` or `name`, see [calculated series](https://www.plotissimo.com/docs/guide.html#calculated-series) |
| `calculate` | | with `linkedTo`: `(points, {chart, source}) => data` |
| `compare` | `null` | `"percent"` or `"value"`: as its change from its first point in view; `false`: never; see [compare mode](https://www.plotissimo.com/docs/guide.html#compare-mode) |
| `yAxis` | `"left"` | `"right"`: the series uses the right axis, with a range of its own |
| `xAxis` | `"bottom"` | `"top"`: the series uses the top axis |
| `x`, `y` | `"x"`, `"y"` | advanced: scale keys (see [scales](https://www.plotissimo.com/docs/guide.html#8-scales)); `xAxis` / `yAxis` set them |
| `color` | palette | a fixed colour for this series (does not change with the [theme](https://www.plotissimo.com/docs/guide.html#15-themes-and-styling) or the `palette`) |
| `visible` | `true` | |
| `legend` | `true` | `false`: no legend item |
| `className` | `""` | extra classes on the series group and on the group of its data labels (`.my-class .pl-data-label`) |

**Data** is a list of points, as arrays or as objects:

```js
data: [[1, 60], [2, 72]]                                    // [x, y] (bubble: [x, y, size])
data: [{ x: 1, y: 60, label: "Start", color: "#e11d48" }]   // objects: extra fields per point
data: [60, 72, null, 81]                                    // numbers: y, with x 0, 1, 2, ... (null: no value)
```

A point with `x` or `y` `null` is skipped, and a line or area has a gap there. To join the line across the gap, set
`connectGaps: true`.

Fields per point: `label` (data label) and `color` (this point only). `labelColor` and `labelClassName` set the colour
and extra classes of this point's data label, for line, bubble, bar and bullet labels. Bubbles also take `size`,
`shortLabel`, `selected` and `opacity`. Line points also take `marker`, `markerSize`, `markerFill`, `markerFillColor`,
`markerLineWidth` and `showLabel`.

### Calculated series

To show a moving average over a price, a running total or an indicator such as an RSI in a [pane](https://www.plotissimo.com/docs/guide.html#panes) below
it, calculate a series from another series in the chart. Give it `linkedTo` (the source's `id` or `name`) and
`calculate`, a function that gets the source's points and returns the series' data:

```js
new Plotissimo.CandlestickChart("#acme", {
	panes: [{ id: "change", axis: { title: "Change", unit: "%" } }],
	series: [
		{ name: "ACME", id: "acme", data: prices },
		{ type: "line", name: "20-day average", linkedTo: "acme", calculate: Plotissimo.movingAverage(20) },
		{ type: "bar", name: "Daily change", pane: "change", linkedTo: "acme",
			calculate: (points) => points.map((p, i) => [p.x, i === 0 ? null : (p.close / points[i - 1].close - 1) * 100]) },
	],
});
```

- **`calculate(points, {chart, source})`** gets the source's points as objects `{x, y, ...}` (from a candlestick or
  OHLC series `{x, y, open, high, low, close, volume}`, `y` the close) and returns data in any form `data` takes
  (`[x, y]`, `{x, y}`, numbers). Without `calculate` the series copies the source's x and y. The series' own `data` is
  not used.
- **Always up to date.** The series is calculated again whenever its source's data change: `set({data})` and
  `draw()`, `update()`, `addSeries()`, and [live data](https://www.plotissimo.com/docs/guide.html#live-data) (`append()`; with a window, also from the points
  that left it, up to `live.keep`). A redraw with the same data (hover, resize) does not calculate again. Give new
  data as a new or longer list. A change to a value inside the same list is not noticed, so after such a change pass
  a copy: `chart.series[0].set({ data: [...data] })`, then `chart.draw()`.
- **Chains.** A series can be calculated from a calculated series (a MACD signal from the MACD line); they are
  calculated in the right order, whatever the order of the series.
- **Hidden sources.** The source does not have to be visible: `visible: false` on the price shows only its indicator.
  Hiding the source (a click on its legend item, `series.hide()`) hides the series calculated from it too, and
  showing it shows them again; each can still be shown or hidden on its own.
- **Legend.** A calculated series' item comes right after its source's item, with the class `pl-legend-linked`;
  [screen readers](https://www.plotissimo.com/docs/guide.html#16-accessibility) hear where it comes from ("20-day average, calculated from ACME"), and the description says it too.
- **Mistakes.** An unknown source, links in a circle (A from B from A), or a `calculate` that throws or returns no list
  give a console warning and leave the series empty. The rest of the chart is drawn. The warning names the series, so
  check its `linkedTo` and its `calculate` function.
- `Plotissimo.movingAverage(n)` is the one calculation built in: the mean of the last `n` values (`null` until there
  are `n`). More indicators, such as RSI, MACD and Bollinger bands, come with the
  [Trading pack](https://www.plotissimo.com/docs/trading-pack.html).
- `chart.series[i].source` is the series it is calculated from. `chart.append()` to a calculated series warns and does
  nothing. Append to its source instead.

### Compare mode

To compare several prices or other series from one starting point, whatever their level, use `compare`. Each
series is then shown as its change from its **first point in view**, so they all start at 0 at the left edge.

```js
new Plotissimo.LineChart("#shares", {
	compare: "percent",                          // every series of the main plot: its change in %
	zoom: { slider: true },
	series: [
		{ name: "ACME", data: acme },              // [date, price]
		{ name: "Globex", data: globex },
		{ name: "Index", data: index, compare: false },   // this one as it is
	],
});
```

| Option | Where | Meaning |
|---|---|---|
| `compare` | chart | `"percent"`: every series of the main plot as its change in % from its base, (value ÷ base − 1) × 100; `"value"`: as the difference, value − base; `null` (default): off |
| `compare` | pane (`panes`) | the same for the series of that pane (each pane its own) |
| `compare` | series | `"percent"`, `"value"`, or `false` (never); takes precedence over the chart's and the pane's |

- **The base** is each series' own value at the first point in view (for a candle, its close). Without zoom, that
  is its first point. When zoomed or panned (also with the slider and on linked charts), it is the first point of the
  range. With [live data](https://www.plotissimo.com/docs/guide.html#live-data) and a window, it is the first point in the window. The base moves with the view.
- **The value axis** shows the change: `"+4 %"`, `"0 %"`, `"−2 %"` (`"+3.5"` with `"value"`), when every series on it
  is compared; your own axis `labels.format` takes precedence. The crosshair label on it is a change too.
- **The tooltip** gives the change and the real value: `ACME: +4.2 % (104.2)`. For a candle, it gives
  `Change +4.2 %` with its real open, high, low and close.
- **Events.** A click or hover on a compared point ([events](https://www.plotissimo.com/docs/guide.html#13-events)) gives the change as the datum's `y` (and
  `low`, `high`), and the point as you gave it, with its real values, as `datum.original`:
  `chart.on("series:point:click", (c) => console.log(c.datum.datum.y, c.datum.datum.original.y))` logs `4.2 104.2`. A
  candle's event gives `open`, `high`, `low` and `close` as changes and the period as given in `original`. Not compared,
  a datum has no `original`.
- **Calculated series** ([calculated series](https://www.plotissimo.com/docs/guide.html#calculated-series)) are calculated from the real values. One in the same
  pane as its compared source (a moving average over the price) is rebased on the source's base, so the two stay
  together; an indicator in a pane of its own (an RSI, a MACD) keeps its values. A calculated series with its own
  `compare` takes its own base.
- Line, area, bar, candlestick and OHLC series can be compared. Stacked series, horizontal bars and series on a log
  axis cannot. They give a console warning when they ask for it themselves. A base of 0 cannot be divided by, so in
  `"percent"` mode such a series stays as it is, with a warning. Use `compare: "value"` for it. The data you give are
  not changed.
- **Accessibility.** The description says what each series is compared to ("change in % from 102.5 at 2026-09-01, the
  first point in view"); the data tables give the real values with a column "Change (%)", and the base in the caption.

### Data from a spreadsheet

To chart data that someone pastes from a spreadsheet or uploads as CSV, use `Plotissimo.fromTable(text, options)`.
It turns cells copied from Excel, LibreOffice Calc, Google Sheets or Numbers, or the text of a CSV file, into series
for any chart. The first row holds the names, the first column the x values (numbers, dates or category names), and
every other column is a series:

```js
// the text a paste gives (a textarea, or the paste event's clipboardData.getData("text/plain"))
const table = Plotissimo.fromTable("Month\tRotterdam\tDelft\nJan\t1,234.5\t60\nFeb\t1,310\t72\n");
new Plotissimo.LineChart("#chart", { series: table.series });
// table.series: [{name: "Rotterdam", data: [["Jan", 1234.5], ["Feb", 1310]]}, {name: "Delft", data: [["Jan", 60], ["Feb", 72]]}]
```

| Option | Default | Description |
|---|---|---|
| `delimiter` | `"auto"` | a tab when the first line has one (a copy from a spreadsheet), else the more frequent of `";"` and `","` (CSV) |
| `decimal` | `"auto"` | the decimal sign `"."` or `","`; `"auto"` decides per column (see below) |
| `dates` | `"auto"` | how dates such as `3/4/2026` are written: `"dmy"` or `"mdy"`; `"auto"` reads day-month unless a value only fits month-day, and adds a warning when it cannot tell. ISO dates (`2026-04-03`, with a time) always work |
| `seriesIn` | `"columns"` | `"rows"`: a series per row, the first row the x values |
| `header` | `"auto"` | whether the first row holds the names; for `"auto"`, see below |
| `skipErrors` | `false` | a cell that is not a number becomes a gap (listed in `errors`) instead of an error |

- **Decimal sign.** With `"auto"`, `1,5` and `1.234,5` mean a comma, `1.5` and `1,234.5` a point. A column that
  cannot tell (`1,234` or `1.234` alone) is read with thousands separators (one thousand two hundred and thirty-four),
  except in a semicolon file, where it is a decimal comma. Set `decimal` if your table means otherwise.
- **Header.** With `"auto"`, the first row holds the names when a cell in it after the first is not a number, when
  its first cell is empty (a pivot table), or when it holds years (`Month, 2024, 2025`) above values that are not years.
- **Numbers** are read as people type them: thousands separators (`,` `.`, spaces, `'`), a currency (`€ 1.200`),
  `37%` (37), `(12)` and `−12` for negative numbers. An empty cell is a gap.
- **Dates** become `Date` objects in UTC. A first column that reads as dates is dates, also `01.02.2026` in a file
  with a decimal comma.
- **Errors.** A cell that is not a number stops with an error that names it, counted as in the spreadsheet:
  `row 3, column B: "n/a" is not a number`. To draw the chart anyway, with a gap for each such cell, set
  `skipErrors: true`. The cells are then listed in `errors`.

- **Size.** A table may have at most 1,000 columns and 1,000,000 cells (rows times the widest row). A larger table
  stops with an error that says so, before any work is done. If people upload larger files, read them with your own
  CSV parser and pass the series to the chart, or show the error to the user.

It returns `{series, columns, rows, x, errors, warnings}`: `columns` per column `{name, type, unit}` (`type` `"number"`,
`"date"` or `"category"`; `unit` `"%"` or the currency when every cell carries it, e.g. for an axis `unit`), `rows` the
cells as text without the header, `x` the type of the x values (for a [time scale](https://www.plotissimo.com/docs/guide.html#8-scales) when `"date"`).

### Choosing a chart

Not sure which chart suits your data? `Plotissimo.suggest(data, options)` lists the charts that fit, best first,
each with the options to draw it. It decides from the data alone, the same way every time, and needs no browser.
Use it for a dashboard built from data, or to let an AI tool pick a fitting chart instead of guessing (see
[AI-assisted development with Plotissimo](https://www.plotissimo.com/docs/ai.html)).

```js
const rows = [
	{ month: "2026-01", Rotterdam: 1234.5, Delft: 60 },
	{ month: "2026-02", Rotterdam: 1310, Delft: 72 },
	{ month: "2026-03", Rotterdam: 1280, Delft: 75 },
];
const [best, ...others] = Plotissimo.suggest(rows);
// best: { type: "LineChart", score: 90, reason: "2 measures over 3 dates: a line shows the trend.", options: {...} }
new Plotissimo[best.type]("#chart", best.options);
```

The data can be rows as objects (above), rows as arrays with a first row of names, a list of numbers, the text of
cells copied from a spreadsheet (as for [fromTable](https://www.plotissimo.com/docs/guide.html#data-from-a-spreadsheet)), one value or record
(`{ score: 72, target: 85 }`), links (rows with `source`, `target` and a number) or a tree (`{ label, children }`).
Numbers written as text are read as in a spreadsheet, per column (`"1.234,5"`).

| Option | Default | Meaning |
|---|---|---|
| `goal` | none | what the chart should show, so the charts that show it best go first; see below |
| `limit` | `3` | how many suggestions at most |
| `title` | none | a title for every suggested chart |

Goals: `"trend"`, `"comparison"`, `"share"`, `"distribution"`, `"relationship"`, `"ranking"`, `"change"`, `"flow"`,
`"hierarchy"` and `"progress"`. `Plotissimo.GOALS` lists the charts for each goal.

Each suggestion is `{type, options, score, reason}`: `type` the chart class's name, `options` with the data in that
chart's format (a time axis for dates, bars sorted largest first and horizontal for many or long names, axis titles
from the column names), `score` from 0 to 100, and `reason` one sentence to show or check. On a server:
`renderToSVG(s.type, s.options)` (see [on a server](https://www.plotissimo.com/docs/guide.html#on-a-server-node)).

What it looks at: per column its role (dates, numbers, categories, or labels when every value is its own name; years
such as 2025, month names such as `Jan` or `February` and quarters such as `Q1` or `2026 Q1` count as periods), and the
shape of the data. Some of the choices:

| The data | First suggestion | Also |
|---|---|---|
| dates or other periods with one or more measures | line | bars (24 periods or fewer), stacked bars and stacked areas (2 to 6 measures); with `goal: "share"`, stacked bars first |
| a category with one measure | bars | a donut (6 parts or fewer), a treemap, a Pareto chart |
| a category with two measures | grouped bars | a dumbbell, a slope chart, stacked bars |
| 2 to 6 scores or KPIs out of 100 (a target column, or names such as score, KPI, %, rate) | a score card | a bullet chart (with targets), bars |
| a category with a measure and a target column (`target`, `goal`, `plan`, `budget`) | a bullet chart | bars with the target as a line |
| two or three numeric columns | a scatter plot | bubbles (the third column as size) |
| many values of one number | a histogram | a box plot |
| several values per group | a box plot | bars of the totals |
| two categories and a number | a heat map | stacked bars |
| `source`, `target`, value | a Sankey diagram | |
| a tree, or rows with a `parent` column | a treemap | a sunburst |
| one value (with a target) | a gauge | a bullet chart, a score card |
| `men` and `women` per age group | a population pyramid | bars |

`Plotissimo.describeData(data)` gives what `suggest` saw: `{shape, rows, columns}`, per column `{name, role, count,
missing, unique, min, max, …}`; `shape` is `"table"`, `"values"`, `"value"`, `"links"` or `"tree"`.

### Line

Use a line to show how a value changes over time or along any ordered x.

**The x axis** follows the data: numbers give a number axis, text (`["Jan", 12]`) gives categories in the order of
the data. Dates need `axes: { bottom: { type: "time" } }` (see [time scale](https://www.plotissimo.com/docs/guide.html#8-scales)).

| Option | Default | Meaning |
|---|---|---|
| `line` | `true` | `false`: no line, markers only |
| `lineWidth` | `2` (stylesheet) | the line width in pixels |
| `lineStyle` | `"solid"` | a dash pattern, see below |
| `points` | `true` | which points get a marker: `true` (all), `false`, or only `"last"`, `"first-last"`, `"min-max"`, `"extremes"` (min, max and last); the classes `pl-point-first` / `-last` / `-min` / `-max` colour them (min red, max green) |
| `marker` | `"circle"` | `"circle"`, `"square"`, `"triangle"`, `"star"`, `"x"`, `"+"` (also `"plus"`) |
| `markerSize` | `8` | the width and height of a marker in pixels |
| `markerFill` | `false` | `false`: hollow (the line shows through); `true`: filled with `markerFillColor`. `"x"` and `"+"` are lines only and never filled |
| `markerFillColor` | the line colour | the fill colour of filled markers, any CSS colour; `"var(--pl-bg)"` gives the background colour of the theme |
| `markerLineWidth` | `lineWidth` | the line width of the markers |
| `area` | `false` | fill between the line and the zero line (stacked: the series below it) |
| `connectGaps` | `false` | a missing value (`null`) is a gap in the line and the area; `true`: the line goes straight across (stacked lines are always joined) |
| `maxGap` | `null` | break the line where two neighbouring points are further apart on x than this, such as `"5 minutes"` (see below) |
| `thinning` | `"auto"` | for many more points than pixels: `"auto"` thins the line above twice the plot width in points, `"minmax"` always, `false` never; see [large data sets](https://www.plotissimo.com/docs/guide.html#large-data-sets) |
| `maxMarkers` | `2000` | above this many points no marker per point: a line shows only its line, points without a line (a scatter plot) are drawn as one path of dots; the tooltip still finds every point |
| `gradient` | `null` | the area fading out towards the bottom, see [gradients](https://www.plotissimo.com/docs/guide.html#effects-and-gradients) |
| `stack` | `null` | a name: line series with the same name pile up, usually with `area: true`, see [stacks](https://www.plotissimo.com/docs/guide.html#stacked-bars-and-areas) |
| `labels` | `"click"` | the points' `label`: `"click"` (a click on the point shows / hides it), `"always"` (or `true`), `false` |
| `labelPosition` | `"auto"` | where the points' labels go: `"auto"` above or below the point, on the side away from the line, so the line does not cross the label (near the left or right edge the label starts or ends at the point); `"above"`, `"below"`, `"left"`, `"right"`; also per point |
| `legendMarker` | `"auto"` | the marker in the legend symbol: `"auto"` shows it unless points have a `marker` or colour of their own (then the legend shows only the line), `true`, `false`; a series without a line always shows it |

**`maxGap`** shows a gap in the data, such as a sensor that sent nothing for a while. The line, the area and a range
band break there, and the line starts again at the next point. On a time axis, give a time span (`"10 seconds"`,
`"5 minutes"`); on a number axis, a distance in x units.

```js
series: [
	{ name: "Measured", marker: "square", markerSize: 10, markerFill: true, data: [[2019, 820], [2020, 760]] },
	{ name: "Forecast", lineStyle: "-", lineWidth: 1, marker: "+", data: [[2020, 760], [2021, 700]] },
	{ name: "Samples", line: false, marker: "triangle", markerFill: true, markerFillColor: "#fde68a",
	  data: [[2019, 790], { x: 2020, y: 735, marker: "star", markerSize: 12 }] },
]
```

**Markers.** Every shape fits a box of `markerSize` × `markerSize` centred on the point. A point can override
`marker`, `markerSize`, `markerFill`, `markerFillColor` and `markerLineWidth` of its series. Setting
`markerFillColor` alone does not fill a marker. Set `markerFill: true` as well.

**Line styles.** `lineStyle` takes a short code. Spaces are ignored, so `" . - "` is the same as `".-"`. The dashes
and gaps grow with `lineWidth`, so a pattern keeps its look on thin and thick lines.

| `lineStyle` | Line |
|---|---|
| `"solid"` | solid (the default) |
| `"-"` | dashes |
| `"--"` | long dashes |
| `"..."` | dots |
| `".-"` | dot-dash |
| `"-.."` | dash-dot-dot |
| `"--."` | long dash-dot |
| `[8, 3]` or `"8 3"` | your own pattern: dash and gap lengths in pixels, as SVG `stroke-dasharray` |

An unknown code gives the error `Plotissimo: unknown line style`. Use one of the codes in the table, or a pattern
of your own.

**Legend.** A line series' legend symbol is the series' own line (width and style) with its marker (shape, fill and
line width) in the middle, so it looks like the plot. The symbols of a legend with line series are wider (2.5 ×
`symbolSize`), so that the line style is visible.

**CSS.** Markers have the classes `pl-point pl-marker pl-marker-<shape>` (`pl-marker-plus` for `+`), and
`pl-marker-filled` when filled; the fill colour is the variable `--pl-marker-fill`.

**Ranges (bands).** A line series with `[x, low, high]` or `{x, low, high}` draws a band from low to high (a corridor,
a min–max per period). With `y` as well (`{x, y, low, high}`), the line runs through the band, as for a forecast with
its uncertainty. A missing range is a gap in the band (unless `connectGaps`), and a range on its own is a short
line. The tooltip shows "830–910", or "118 (108–128)" with a value, and the legend shows the band's colour. Ranges
are drawn only in vertical charts without stacks.

```js
new Plotissimo.LineChart("#corridor", { series: [
	{ name: "1.5 °C corridor", data: [[2020, 950, 1000], [2025, 660, 780], [2030, 400, 550]] },
	{ name: "Actual", data: [[2020, 1000], [2022, 940], [2024, 860]] },
] });
```

**Error bars.** With `errorBars: true`, a line series draws its ranges as error bars instead of a band: a line from
low to high at each point, with a cap at each end. `errorBars: {cap: 12, color: "#555"}` sets the caps' width in
pixels and their colour. `error` is short for low and high around the value: `error: 5` is ±5, `error: [2, 4]` is −2 / +4. The
tooltip shows "100 (88–112)". In a horizontal bar chart a line series' error bars run across, along the values.

```js
new Plotissimo.LineChart("#estimate", { series: [
	{ name: "Scope 3 estimate", errorBars: true, line: false, data: [{ x: 2024, y: 1250, error: 180 }, { x: 2025, y: 1190, error: [120, 210] }] },
] });
```

### Bar

Use bars to compare values across categories, such as sales per quarter.

**Direction.** A `BarChart` draws columns. Two chart options turn it; the data stay `[category, value]`:

| Chart option | Default | Meaning |
|---|---|---|
| `orientation` | `"vertical"` | `"horizontal"`: bars, the categories down the left side (the first at the top), gridlines along the values |
| `from` | `null` | `"top"` (vertical): the columns hang from the top; `"right"` (horizontal): the bars start at the right (see below) |

With `from`, the categories move to the top or right side. They stay at the bottom (or left) if you gave that axis
options yourself, such as a title. Every axis you give options is shown, so a title on both the top and the bottom
axis shows both.

```js
new Plotissimo.BarChart("#c", { orientation: "horizontal", series: [{ data: [["Q1", 12], ["Q2", 15]] }] });
new Plotissimo.BarChart("#c", { from: "top", series: [...] });
chart.update({ orientation: "horizontal", from: "right" });   // turn it later
```

Labels, stack totals, rounded corners, gradients and the entrance follow the direction on the screen. Horizontal bars
with labels keep room beside the plot area for the label of the longest bar.

| Option | Default | Meaning |
|---|---|---|
| `groupPadding` | `0.05` | space between the bars of one category |
| `barWidth` | `12` | bar width in pixels when neither scale is a band scale; `"auto"`: as wide as the space between neighbouring bars allows, at most 12 (a histogram of daily values below a price chart) |
| `cornerRadius` | `0` | rounded corners in pixels (at most half the bar's thickness) |
| `corners` | `"end"` | which corners `cornerRadius` rounds: `"end"` only the value's end (the top of a column, the outer end of a bar; the side on the baseline stays square; in a stack only the outer segment), `"all"` all four |
| `labelPosition` | `"end"` | with `labels`: `"end"` after the bar's end, `"inside"` inside it at its end, `"center"` in its middle; more below |
| `highlight` | `null` | marked bars, the others lighter: `"last"`, `"first-last"`, `"min-max"` (lowest red, highest green), `"extremes"` (lowest, highest and last); classes `pl-bar-last`, `pl-bar-first`, `pl-bar-min`, `pl-bar-max`, `pl-bar-dim` |
| `labels` | `false` | `true`: the value at the end of each bar (or the point's `label`); stacked: in the middle of its segment, when the segment is big enough |
| `format` | `null` | `(value, point) => text` for the labels and the stack totals (a total's point is `{total: true, category, negative, stack}`) |
| `gradient` | `null` | a gradient fill, full at the bar's end, see [gradients](https://www.plotissimo.com/docs/guide.html#effects-and-gradients) |
| `stack` | `null` | a name: bar series with the same name pile up, see [stacks](https://www.plotissimo.com/docs/guide.html#stacked-bars-and-areas) |

- **Label positions.** A label `"inside"` gets a contrasting colour. Horizontal bars also take `"left"` (inside, at
  the bar's left end) and `"right"` (at the right end of the plot area, so the values form a column).
- Labels never change the bars. A label that does not fit after its bar goes inside it. An unknown `labelPosition`
  gives a console warning.

Several bar series on one category axis are drawn side by side. Bars start at zero; negative values point the other way
(class `pl-bar-negative`).

**Range bars.** A bar from a low to a high value instead of from zero: `[category, low, high]` or `{x, low, high}` (in a
horizontal bar chart too). The value axis need not reach zero (it does when the series also has ordinary bars).
`labels: true` writes the range ("12–18"; with negative values "−12 – −2"), `labels: "ends"` the low and the high
value each at its own end. `cornerRadius` rounds both ends of a range. The tooltip and the data table give low and
high; clicks and events get `{datum, category, value, low, high}`. Ranges are not stacked.

```js
new Plotissimo.BarChart("#salaries", { orientation: "horizontal", series: [
	{ name: "Sector band", labels: "ends", data: [{ x: "Junior", low: 32, high: 45 }, { x: "Senior", low: 55, high: 78 }] },
	{ name: "Company", type: "line", line: false, marker: "square", data: [["Junior", 40], ["Senior", 66]] },
] });
```

**Error bars.** A bar with a value and a low and high (`{x, y, low, high}`), or a value with an `error` (`error: 5`
is ±5, `error: [2, 4]` is −2 / +4), gets an error bar: a line from low to high through the middle of the bar, with a
cap at each end, in the text colour. A bar without `y` stays a range bar. The value axis starts at zero and reaches the
error bars' ends; `labels: true` writes the value past the error bar, `labels: "ends"` the low and the high at its
ends. The tooltip shows "40 (32–50)"; the data table gives low and high. `errorBars: false` leaves them out;
`errorBars: {cap: 10, color: "#555"}` sets the caps' width and the colour. Stacked bars get no error bars.

```js
new Plotissimo.BarChart("#scope3", { series: [
	{ name: "Scope 3", labels: true, data: [{ x: "2024", y: 1250, error: 180 }, { x: "2025", y: 1190, low: 1070, high: 1400 }] },
] });
```

### Stacked bars and areas

Stack series to show a total and the parts it is made of. Series with the same `stack` name pile up per category:
bars on bars, or areas on areas (line series with `area: true`). Positive values stack upwards from zero, negative
values downwards. Different stack names stand side by side, so a chart can show grouped stacks, such as a stack for
2025 and one for 2026 in each quarter.

```js
new Plotissimo.BarChart("#scopes", {
	stackTotals: true,
	series: [
		{ name: "Scope 1", stack: "emissions", labels: true, data: [["2025", 540], ["2026", 510]] },
		{ name: "Scope 2", stack: "emissions", labels: true, data: [["2025", 160], ["2026", 120]] },
		{ name: "Scope 3", stack: "emissions", labels: true, data: [["2025", 1250], ["2026", 1190]] },
	],
});

new Plotissimo.LineChart("#energy", {
	scales: { x: { type: "time" } },
	series: [
		{ name: "Gas", stack: "energy", area: true, points: false, data: [...] },
		{ name: "Solar", stack: "energy", area: true, points: false, data: [...] },
	],
});
```

| Chart option | Default | Meaning |
|---|---|---|
| `stackMode` | `"normal"` | `"percent"`: every category adds up to 100 (each value as a share of the category's total); segment labels show the share ("58%", your `format` gets the share). See below for the axis labels |
| `stackTotals` | `false` | stacked bars: the total above each stack (and below it, for negative values); not in percent mode. A function sets the text of each total: `(total, {category, negative, stack}) => text`; `null` or `""` leaves that total out |

With `stackMode: "percent"`, write the axis labels as percentages with
`axes: { left: { labels: { format: (v) => v + "%" } } }`.

The order of the series is the order of the stack, from the bottom up. A series hidden with a click on its legend item
leaves its stack, and the others close up. A category missing in one series simply adds nothing there. Labels inside the segments are dark
or white by the segment's colour.

### Combinations

Every chart can mix series, such as bars with a line, or stacked bars with a line on a second axis. Give each
series its own `type`: `type: "line"` for a line in a `BarChart`, `type: "bar"` for a bar in a `Chart` or
`LineChart`. With `yAxis: "right"`, a series gets its own value axis on the right; set its title and unit in
`axes.right` and its range in `scales.y2`. The tooltip shows every series of the category under the pointer.

```js
new Plotissimo.BarChart("#intensity", {
	stackTotals: true,
	axes: { left: { title: "Emissions", unit: "t CO₂e" }, right: { visible: true, title: "Intensity", unit: "t per M€" } },
	series: [
		{ name: "Scope 1", stack: "emissions", data: [["2025", 540], ["2026", 510]] },
		{ name: "Scope 2", stack: "emissions", data: [["2025", 160], ["2026", 120]] },
		{ name: "Intensity", type: "line", yAxis: "right", data: [["2025", 33.5], ["2026", 29.4]] },
	],
});
```

- A target or plan: a line with `lineStyle: "--"` and `points: false`, or markers only (`line: false`).
- In a horizontal bar chart (`orientation: "horizontal"`) a line's data stay `[category, value]` as for the bars: the
  line runs down through the categories, its values along the bottom.
- A line shows its points' `label` (with `labels: "always"`), not the value by itself: give the points a `label`.
- Line labels keep clear of their own line, but not of other series' labels. When they meet the stack totals, give
  the right axis another range, such as `scales: { y2: { min: 0 } }`.

### Trend lines

To show the direction of noisy data, set `trend` on a line series (also in a `ScatterChart`) or a bubble series. It
draws a dashed line through the points in the series' colour. The trend has its own legend item, which shows R²
(for an exponential trend, also its change per year) and a click on it turns the trend on and off
without hiding the series. The tooltip gives the
trend's value next to the series' value ("Emissions trend: 845"). Screen readers and the data table get the equation
and R².

| `type` | Fit | Use |
|---|---|---|
| `"linear"` (default, or `trend: true`) | y = a·x + b, least squares | a trend over the years; energy against production or degree days (a baseline) |
| `"polynomial"` | y = a + b·x + c·x² (… up to `degree` 6; default 2) | curved relations, e.g. energy against outside temperature |
| `"exponential"` | y = a · e^(b·x) | a fixed % change per year, as reduction targets are set; the legend shows "−4.2 % per year" |
| `"logarithmic"` | y = a + b · ln x | fast growth that levels off |
| `"power"` | y = a · x^b | economies of scale, e.g. intensity against size (a straight line on log–log axes) |
| `"movingAverage"` | the average of the last `period` points (default 3) | smoothing monthly values |

| Option | Default | Meaning |
|---|---|---|
| `from`, `to` | `null` | extrapolate back / forward to this x (a year, a date), drawn lighter (class `pl-trend-extrapolated`); the axis reaches it. Not on a category axis |
| `band` | `false` | a confidence band of the fitted line: `true` (95%), `0.9` or `0.99` (class `pl-trend-band`) |
| `name` | `"<series> trend"` | the legend name (moving average: "3-point moving average") |
| `label` | `"auto"` | the summary after the name: `"auto"` R² (and an exponential's rate), `"equation"` with the equation, `false` none |
| `lineStyle`, `lineWidth`, `color` | `"--"`, 2, the series' | the trend line's look |

Dates are fitted in years (the equation's x is the year, e.g. 2026.5), and categories by their place (0, 1, 2, …).
Points a fit cannot use are left out with a warning: exponential and power need y above zero, and logarithmic and
power need x above zero. For data with such points, a `"linear"` or `"polynomial"` trend uses every point. The
left-out points' markers get a colour of their own (class `pl-point-excluded`, the theme's axis grey unless you set
`--pl-trend-excluded`) and "left out of the trend" in their tooltip. `series.trend` gives the result: `{type, name, equation, r2, rate, coefficients, predict(x), band(x, level), text}`.

```js
new Plotissimo.LineChart("#emissions", { series: [
	{ name: "Emissions", trend: { type: "exponential", to: 2030, band: true },
		data: [[2019, 1000], [2020, 955], [2021, 920], [2022, 878], [2023, 845], [2024, 806]] },
] });
chart.series[0].trend.predict(2030); // the emissions the trend reaches in 2030
```

### Scatter plot

Use a scatter plot to see whether two measures are related. A `ScatterChart` draws a point per item at its x and y.
Its series are line series without a line (`line: false`), with filled markers (`markerSize` 9) that are a little
see-through where they overlap. Both axes are numbers, and every line option still works (`marker`, `labels`,
`errorBars`, …). Give each group its own series: each gets its own colour and, in order, its own marker shape, also in
the legend. The [tooltip](https://www.plotissimo.com/docs/guide.html#tooltips) shows the point under the pointer: its series, name (`label`), x and y.

| Option | Default | Meaning |
|---|---|---|
| `shapes` | `["circle", "square", "triangle", "star"]` | the marker shape of each series in order, so groups differ by more than colour; a series' own `marker` takes precedence; `false`: all the series' own (circles) |
| `quadrantLines` | `null` | dashed lines across the plot area (class `pl-quadrant-line`): `"mean"` or `"median"` of all visible points, or `{x, y}` (only `x` or `y`: one line). Hover a line for its value |

```js
new Plotissimo.ScatterChart("#suppliers", {
	quadrantLines: "mean",
	axes: { bottom: { title: "Revenue", unit: "M€" }, left: { title: "Emissions", unit: "t CO₂e" } },
	series: [
		{ name: "Manufacturing", data: [{ x: 42, y: 3900, label: "Steelworks Delta" }, { x: 18, y: 2100, label: "Plastics BV" }] },
		{ name: "Services", data: [{ x: 28, y: 120, label: "IT Partners" }, { x: 6, y: 90, label: "Cleaning Co" }] },
	],
});
```

For values over several orders of magnitude, give an axis a [log scale](https://www.plotissimo.com/docs/guide.html#8-scales) (`scales: {x: {type: "log"}}`).

### Bubble

A bubble chart is a scatter plot with a third measure as the size of each bubble.

| Option | Default | Meaning |
|---|---|---|
| `trend` | `null` | a trend line through the bubbles' centres, as on a line series ([Trend lines](https://www.plotissimo.com/docs/guide.html#trend-lines)) |
| `minRadius`, `maxRadius` | `4`, `28` | the radius of the smallest and largest `size`; the area grows with the size |
| `sizeDomain` | from the data | `[min, max]` of the sizes, e.g. to compare several charts |
| `radius` | `10` | the radius of points without `size` |
| `labels` | `"hover"` | `"hover"`, `"always"` (or `true`), `false` |
| `opacity` | `0.55` | the fill's opacity, `0` (only the outline) to `1` (solid); `opacity` on a data point sets one bubble (see below) |
| `selectable` | `true` | a click (or Enter) selects a bubble and brings it to the front; `"multiple"` allows several (see below) |

Hover and selection make a bubble less see-through, closing about half and three quarters of the gap to 1 (0.55
becomes 0.8 and 0.9). Selecting a bubble deselects the others. A second click on it, or a click anywhere else,
deselects it. With `"multiple"`, a click selects or deselects one bubble. `selected: true` on a data point selects it
at the start. To respond to a selection, listen to the [event](https://www.plotissimo.com/docs/guide.html#13-events) `selectionChange`.

`shortLabel` is drawn inside the bubble. Large bubbles are drawn first, so small ones stay visible. Bubbles are
always circles. The marker options (`marker`, `markerFill`, ...) are for line series only, so for other shapes use a
[scatter plot](https://www.plotissimo.com/docs/guide.html#scatter-plot) instead.

### Pie, donut and rings

Use a pie or donut to show how a whole divides into a few parts.

```js
new Plotissimo.PieChart("#suppliers", {
	title: { text: "Suppliers per country" },
	series: [{
		innerRadius: 0.62,                          // a donut; 0 (the default) is a pie
		centerLabel: (total) => total,              // a text in the middle
		centerSubLabel: "suppliers",
		data: [["Netherlands", 48], ["Germany", 31], { label: "Other", value: 9, color: "#94a3b8" }],
	}],
});
```

**Data**: `[label, value]` or `{label, value, color, textColor, className, id, ...}`. Values of zero or less are
left out. Each slice gets the next palette colour, and `color` gives a slice a colour of its own.

| Option | Default | Meaning |
|---|---|---|
| `innerRadius` | `0` | the hole, as a fraction of the radius: `0` pie, e.g. `0.6` donut |
| `outerRadius` | `1` | the outside, as a fraction of the radius; with `innerRadius` several pie series nest as rings |
| `startAngle`, `endAngle` | `0`, `360` | degrees, 0 at 12 o'clock, clockwise; `-90` and `90` give the upper half circle. The shape is fitted to the plot area, so a half circle uses the full width |
| `padAngle` | `0` | space between the slices, in degrees at the outside edge; the gap is equally wide all the way in (its sides run parallel) |
| `cornerRadius` | `0` | pixels: rounded corners of each slice, on the outside and (donut) the inside; smaller on a thin slice or ring, so they always fit |
| `sort` | `false` | `true`: largest slice first |
| `labels` | `"auto"` | `"inside"`, `"outside"` (with a leader line; labels on one side are pushed apart so they do not overlap; the pie and its labels are fitted in the chart together, with room only on the side where labels are), `"auto"` (inside when it fits, otherwise outside), `false` |
| `labelFormat` | percentage | `(datum, {value, percent, total}) => text`; default "41%" inside and "Netherlands 41%" outside |
| `minLabelAngle` | `4` | degrees: a thinner slice gets no label inside (with `"auto"` it goes outside) |
| `centerLabel`, `centerSubLabel` | `null` | donut: text in the middle (a string, or `(total, series) => text`) |
| `explode` | `6` | pixels a selected slice moves out; `0` never |
| `selectable` | `true` | a click on a slice moves it out and the others back in; a second click on it, or a click anywhere else on the chart, moves it back. `"multiple"`: a click moves a slice out or back, several can be out. Event `selectionChange`; hover only lightens a slice |
| `gradient` | `null` | a radial gradient: full at the edge, lighter towards the middle, see [gradients](https://www.plotissimo.com/docs/guide.html#effects-and-gradients) |

The legend shows one item per slice. A click on an item hides or shows that slice, and the others share the whole
again ([event](https://www.plotissimo.com/docs/guide.html#13-events) `sliceToggle`).

On a narrow chart (under 480 px wide, such as on a phone), outside labels that would shrink the pie to less than half
its size are left out, so the pie stays large: the legend names the slices, and a label that fits inside its slice
is still shown. This happens only when the legend shows those slices; without a legend the outside labels stay.

Rings: give each pie series its own `innerRadius` / `outerRadius`, e.g. `0.32`–`0.62` and
`0.65`–`1`, and `legend: false` on the series whose slices should not be in the legend.

### Gauge

A gauge shows one value, such as a score, a percentage or a KPI, on a scale along an arc.

```js
const score = new Plotissimo.GaugeChart("#score", {
	series: [{
		value: 72, unit: "%", label: "Supplier score",
		bands: [
			{ from: 0, to: 50, color: "#ef4444", label: "Low" },
			{ from: 50, to: 75, color: "#f59e0b", label: "Medium" },
			{ from: 75, to: 100, color: "#10b981", label: "High" },
		],
		target: 85,
	}],
});
score.setValue(80);
```

| Option | Default | Meaning |
|---|---|---|
| `value` | `null` | the value shown (`null`: "–") |
| `min`, `max` | `0`, `100` | the scale; a value outside it is drawn at the nearest end |
| `startAngle`, `endAngle` | `-120`, `120` | degrees, 0 at 12 o'clock; `-90` / `90` a half circle, `0` / `360` a full ring. The shape is fitted to the chart |
| `innerRadius`, `outerRadius` | `0.72`, `1` | the track, as fractions of the radius. With several gauge series, each one without radii gets its own ring (the first outside, a gap between them). Rings on the same scale share one scale, outside the outermost ring; rings on different scales each have their own; `ticks: false` turns a ring's off |
| `rounded` | `true` | round ends of the track and the value arc |
| `cornerRadius` | `null` | pixels: the ends of the track and the value arc get rounded corners of this size instead (`rounded` then does nothing) |
| `bands` | `[]` | `[{from, to, color, label}]`: coloured ranges (without `from`, a band starts where the one before ends, so `[{to: 50}, {to: 75}, {to: 100}]` is 0–50, 50–75, 75–100); the value arc takes the colour of the band its value is in; labelled bands are the legend items |
| `bandPosition` | auto | `"outside"` (a thin ring around the track; the default with a value arc, so the arc does not cover the bands) or `"track"` (on the track; the default with only a needle) |
| `bandWidth` | `0.07` | the outside ring's width, as a fraction of the radius |
| `bandOpacity` | auto | the bands' opacity: `1` for the ring outside; `0.25` on the track, a pale tint of each band under the value arc. Bands on the track follow the track's ends (`rounded`, `cornerRadius`) |
| `valueArc` | `true` | the value as an arc from `min` |
| `needle` | `false` | a needle pointing at the value; `{color, hubColor}` sets its colours (see below) |
| `target` | `null` | a marker across the track at this value, with "Target: …" on hover |
| `targetLabel` | `false` | the target's value next to its marker (`true`), or your own text, or `(target, series) => text`; in line with the tick labels (a tick whose label it would overlap is left out; without tick labels: just outside the ring) |
| `ticks` | `{count: 5, minor: 0, labels: true}` | major ticks at a nice step near (max − min) / count (or `step`), `minor` ticks between them, labels (with the `unit`; `unit: false`: without); `position: "outside"`: outside the ring (and an outside band ring), labels further out; `false`: none. A ring with ticks among several gauges keeps room inside it for them |
| `format` | automatic | `(value) => text` for the value and the tick labels |
| `unit` | `""` | after the value, e.g. `"%"` |
| `label` | `""` | under the value |
| `valueLabel` | auto | the value on the ring, turned along it, at the end of the value arc (just after it when the arc is too short); by default with several gauges, not with one |
| `nameLabel` | auto | the series `name` at the start of the ring, in the open part of the circle just before it (inside the track at the start on a full circle); by default with several gauges, so the rings can be told apart whatever their colour, unless a visible legend shows the series names |
| `showValue` | auto | the value in the middle; by default with one gauge, not with several (use the chart's `centerLabel`) |
| `gradient` | `null` | the value arc lighter at its start, see [gradients](https://www.plotissimo.com/docs/guide.html#effects-and-gradients) |
| `color` | palette | the value arc's colour when there are no bands |

**Needle.** With a needle on a half circle, the value text moves under the needle's hub. `color` is a CSS colour,
`"band"` (the colour of the value's band) or `"series"`; the default is the text colour. `hubColor` takes the same
values. By default the hub has the needle's colour with one needle, and the text colour with several. Several needles
share one hub, which takes the first `hubColor` given. With several gauges, all needles lie on top of the rings.

`chart.setValue(value, index)` changes the value of a gauge (the first by default) and redraws. In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a
click on a gauge gives `c.part` `"gauge"` and `c.datum` `{value, band}`. Several gauges side by side, like KPI
tiles, are separate charts in a CSS grid (see `examples/gauge.html`).

Several gauge series in one chart are rings around one centre, each with its own value arc. Their values are not
shown in the middle, where they would overlap; the chart options `centerLabel` and `centerSubLabel` (a string, or
`(gauges) => text`) put your own text there:

```js
new Plotissimo.GaugeChart("#chart", {
	centerLabel: "Scores", centerSubLabel: "2026", legend: { visible: true },
	series: [{ name: "Environment", value: 72 }, { name: "Social", value: 58 }, { name: "Governance", value: 81 }],
});
```

### Bullet chart

A bullet chart compares KPIs with their targets in little space, one row each, after Stephen Few's design. The
value is a bar and the target a line. Ranges in the background, such as poor / fair / good, show how good the value
is. An earlier value, such as last year's, can be a thin dark bar on top.

```js
new Plotissimo.BulletChart("#kpis", {
	scales: { x: { max: 100 } },
	series: [{
		ranges: [50, 75, 100],                    // or [{to: 50, color: "#fecaca", label: "Poor"}, ...]
		labels: true, unit: "%",
		data: [
			{ label: "Renewable energy", value: 62, target: 75, previous: 48 },
			["Women in management", 38, 40],          // [label, value, target]
		],
	}],
});
```

**Data**: `{label, value, target, previous, previousColor, ranges, color, className, ...}` or `[label, value, target]`. `ranges` on a
row replaces the series' ranges for that row.

| Option | Default | Meaning |
|---|---|---|
| `ranges` | `[]` | the ends of the ranges from the lowest: numbers (greys from the theme, the lowest darkest) or `{to, color, label}`; labelled ranges are the legend items |
| `orientation` | `"horizontal"` | `"vertical"`: columns; then use `scales: {x: {type: "band"}, y: {type: "linear", includeZero: true, reverse: false}}` |
| `barSize` | `0.36` | the value bar's thickness, as a fraction of the row |
| `targetSize` | `0.72` | the target line's length, as a fraction of the row |
| `labels` | `false` | `true`: the value after the bar |
| `format`, `unit` | | `(value, datum) => text`; `unit` after the value (labels and tooltips) |
| `color` | palette | the value bar's colour |
| `previousColor` | text colour | the colour of the previous value's bar (solid); `previousColor` on a row sets one row |

**Ranges** are ends, from the lowest: the first starts at the scale's start (0, or its minimum when the scale goes below
zero), so `[-20, -10, 10]` on a scale from −40 gives −40…−20, −20…−10 and −10…10.

**Several series** (e.g. this year and the plan) lie side by side in each row, the first at the top (columns: on the
left), with the row's ranges behind them once (from the first series that has ranges). Each series with a `name` has
a legend item in its bar colour (after the labelled ranges); a click on it hides the series and the others take its
room.

Each row shows "label: value, target …" in its tooltip. In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click on a row gives
`c.part` `"bullet"` and `c.datum` `{datum, value, target}`.
To put bullet charts in a table, make one small `BulletChart` per row, with `rowHeight: null`, a small `height` and
the axes hidden (see `examples/bullet.html`).

### Sparkline

A sparkline shows a trend in a small space, such as a table cell or a KPI tile: a small line without axes.

```js
new Plotissimo.SparklineChart(cell, {
	series: [{ data: [[1, 82], [2, 79], [3, 85], [4, 77], [5, 74]] }],
});
new Plotissimo.SparklineChart(tile, {
	width: 200, height: 44, responsive: true,                    // fill a tile's width
	plotArea: { fills: [{ y0: 2.5, y1: 4, color: "#94a3b8", opacity: 0.2 }] },   // a normal range
	series: [{ area: true, points: "extremes", data: [...] }],
});
```

The preset is 120 × 32 pixels with `responsive: false`, so it has the same size in every table cell. It has no axes,
legend, title or backgrounds, and its scales are not rounded. Through `seriesDefaults` it draws a 1.5 px line with
only the last point marked (filled), and shows the [tooltip](https://www.plotissimo.com/docs/guide.html#tooltips) on hover. Every line option works
(`area`, `points`, `lineStyle`, `color`, ...).

- **Bars.** Use a series with `type: "bar"` and `scales: { x: { type: "band" } }`. `highlight: "last"` (or
  `"min-max"`, `"extremes"`, `"first-last"`) marks bars the way `points` marks a line's points.
- **A single bar** per table cell, for one value: `orientation: "horizontal"` draws bars to the right, without room
  left and right, with the plot area background as a track. A single bar is as high as the track, with
  `labels: true` inside it (`labelPosition: "inside"`). Set `scales: { x: { max: 100 } }` for its full length, and
  `responsive: "fill"` to make it as wide as its cell.

### Radar chart

A radar chart compares scores across several categories at a glance, such as a company against its sector. Each
category is a spoke around a centre.

```js
new Plotissimo.RadarChart("#scores", {
	radar: { max: 100, ticks: 4 },
	series: [
		{ name: "Your company", data: [["Identity", 92], ["IT", 64], ["ESG", 71], ["Financial", 85]] },
		{ name: "Sector average", area: false, points: false, lineStyle: "-", color: "#64748b",
		  data: [["Identity", 80], ["IT", 70], ["ESG", 60], ["Financial", 75]] },
	],
});
```

**Data**: `[category, value]` or `{category (or label), value, color, ...}`. All radar series of a chart share the
categories (in the order they appear, or `radar.categories`), the scale and the grid; a series without a value for
a category has its point at the centre there.

**Chart option `radar`**

| Option | Default | Meaning |
|---|---|---|
| `min`, `max` | `0`, from the data | the scale from the centre to the outer ring |
| `ticks` | `4` | about this many rings (a nice step) |
| `shape` | `"polygon"` | the grid: `"polygon"` or `"circle"` |
| `tickLabels` | `true` | the ring values, between the first two spokes |
| `format` | automatic | `(value) => text` for the tick labels, value labels and tooltips |
| `categories` | from the data | a fixed list and order of the spokes |
| `startAngle` | `0` | degrees: where the first spoke points (0 = 12 o'clock) |
| `categoryLabels` | `true` | `false`: no category names and no room kept for them, so the radar fills the chart (e.g. a small tile); hover still shows "Series · Category: value" |
| `centerLabel` | `null` | text in the centre, above the areas, or a function of the visible radar series, e.g. the average: `(series) => Math.round(avg(series[0].data.map((d) => d.value)))` |
| `centerSubLabel` | `null` | a smaller line under it (text or function), e.g. `"average"` |

**Legend**: the legend is at the bottom when the chart is at least 260 pixels wide and high. A smaller radar, such
as a tile, has none (`legend.visible: "auto"`). To decide yourself, set `legend.visible` to `true` or `false`.

**Series options**: `area` (fill, default `true`), `points` (markers, `true`), `marker`, `markerSize` (`6`),
`lineWidth`, `lineStyle` (e.g. `"-"` for a benchmark), `labels` (the value next to each point), `color`. Each
point shows "Series · Category: value" in its tooltip. In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click on a point gives
`c.part` `"point"` and `c.datum` `{datum, category, value, index, series}`, and a click on an area gives `"area"` and
`{series}`. A click on a category name gives the plot area's part `"category"`.

### Slope chart

A slope chart shows what got better and what got worse between two (or more) moments. Each item is a line between
its values.

```js
new Plotissimo.SlopeChart("#kpis", {
	series: [{
		columns: ["2025", "2026"], unit: "%",
		data: [
			["Renewable energy", 48, 62],                                     // [label, value, value, ...]
			{ label: "Staff turnover", values: [12, 15], lowerIsBetter: true },
		],
	}],
});
```

**Data**: `[label, value, value, …]` or `{label, values, lowerIsBetter, color, className, ...}`.

| Option | Default | Meaning |
|---|---|---|
| `columns` | `"1"`, `"2"`, … | the names of the moments, shown above the columns |
| `colorBy` | `"direction"` | `"direction"`: better green, worse red, unchanged grey (up is better, down for items with `lowerIsBetter`); `"palette"`: a colour per item, with legend items |
| `labels` | `true` | name and value at the first and last column (pushed apart so they do not overlap), the value at the columns between |
| `format`, `unit` | | `(value, datum) => text`; `unit` after the value |
| `markerSize` | `7` | the dots at the values |
| `lineStyle` | solid | a dash pattern (see the line chart's `lineStyle`); with several series each gets its own (solid, dashed, dotted, dot-dash) |

Several slope series share the columns, which the first series' `columns` name. Their labels are spread together,
so they do not overlap. The colours keep telling better from worse, so each series has its own line style (solid,
dashed, dotted, …), and its legend item shows that style in grey. An end label wider than about a third of the chart
wraps onto more lines. In a narrow chart with many columns, the labels wrap further (down to 60 pixels) so the
columns keep their room. When the column names still do not fit, only every second (third, …) name is shown, always
with the first and the last. To show every name, make the chart wider or give fewer columns.

The chart keeps room left and right for the end labels and on top for the column names. Hovering (or focusing) a
line fades the others, and each line shows its values in its tooltip. In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click on a
line gives `c.part` `"item"` and `c.datum` `{datum, index, change, direction, verdict, series}`.

### Dumbbell

A dumbbell chart shows the gap between two values per category, such as the base year and this year per site, or
a company and the sector average. A `DumbbellChart` joins the two values with a line. The start marker is grey
(`--pl-dumbbell-start`) and the end marker is in the series' colour; each end has its own legend item. The value axis
need not reach zero. `orientation: "vertical"` puts the categories along the bottom.

The tooltip shows both values and the change: "540 → 410 (−130, −24.1 %)". In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a
click gives `c.part` `"dumbbell"` and `c.datum` `{datum, category, from, to, change}`. The data table has a column for each end and for the change.

Data: `[category, from, to]` or `{category, from, to}` (also `x` for the category; `lowerIsBetter` and `color` per item).
A missing value (`null`) shows the other end alone.

| Option | Default | Meaning |
|---|---|---|
| `startName`, `endName` | `"Start"`, `"End"` | the ends' names in the legend (after the series' name) and the data table, e.g. `"2019"` and `"2025"` |
| `startMarker`, `endMarker` | `"circle"` | the ends' marker shapes |
| `startColor` | the theme's muted grey | the start marker's colour (the end takes the series' `color`) |
| `markerSize`, `lineWidth` | `12`, `3` | the markers' size and the line's width in pixels |
| `colorBy` | `null` | `"direction"`: the line green when the value went the better way, red when worse (grey when the same) |
| `lowerIsBetter` | `false` | with `colorBy: "direction"`: down is better (emissions, waste); also per item |
| `sort` | `null` | the categories' order: `"change"` (the biggest decrease first), `"difference"` (the biggest change either way first), `"start"`, `"end"` (the highest first), `"category"` (A to Z); `null`: as in the data |
| `sortOrder` | `"descending"` | `"ascending"` turns the order round |
| `labels` | `false` | `true`: the values outside both ends, the lower before it, the higher after it |
| `format`, `unit` | `null`, `""` | the values' text in the labels and the tooltip |

Several dumbbell series stand side by side in each category.

```js
new Plotissimo.DumbbellChart("#scopes", { series: [
	{ name: "Emissions", startName: "2019", endName: "2025", colorBy: "direction", lowerIsBetter: true, sort: "change", labels: true,
		data: [["Scope 1", 540, 410], ["Scope 2", 320, 120], ["Scope 3", 1250, 1310]] },
] });
```

### Heat map

A heat map shows patterns in a grid of two categories, such as a risk matrix or energy per site and month. Each
cell is coloured by its value.

```js
new Plotissimo.HeatmapChart("#risks", {
	scales: { y: { type: "band", paddingInner: 0, paddingOuter: 0, reverse: true, categories: ["5 Severe", "4 Major", "3 Moderate", "2 Minor", "1 Negligible"] } },
	series: [{
		labels: true,
		bins: [
			{ to: 4, color: "#22c55e", label: "Low" }, { to: 9, color: "#facc15", label: "Medium" },
			{ to: 15, color: "#f97316", label: "High" }, { to: 25, color: "#dc2626", label: "Critical" },
		],
		data: [["3 Possible", "4 Major", 12], ["1 Rare", "5 Severe", 5]],          // [column, row, value]
	}],
});
```

**Data**: `[column, row, value]` or `{x, y, value, label, color, className, ...}`. Columns and rows are in the order
they appear (or `scales.x.categories` / `scales.y.categories`); the first row is at the top.

| Option | Default | Meaning |
|---|---|---|
| `colors` | `"blues"` | the colour scale: `"blues"`, `"greens"`, `"reds"`, `"risk"` (green – yellow – red), `"diverging"` (blue – white – red), or an array of `"#rrggbb"` colours from low to high (names such as `"red"` cannot be mixed) |
| `min`, `max` | from the data | the ends of the colour scale |
| `mid` | halfway | a diverging scale's middle value (gets the middle colour), e.g. `0` for a change |
| `bins` | `null` | classes instead of a continuous scale: `[{to, color, label}]` from the lowest; a value gets the first class whose `to` it does not exceed. The classes are the legend items |
| `labels` | `false` | `true`: the value (or the cell's `label`) in each cell that is wide enough, dark or white by the cell's colour |
| `format`, `unit` | | `(value, datum) => text`; `unit` after the value |
| `gap` | `2` | pixels between the cells |
| `cornerRadius` | `2` | rounded corners in pixels |
| `emptyColor` | `null` | a colour for cells without a value: a `null` value, and places of the grid without a data point (default: no cell) |

The legend shows the colour scale as a bar from its low to its high end, or the classes. Each cell shows
"column · row: value (class)" in its tooltip. In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click on a cell gives `c.part`
`"cell"` and `c.datum` `{datum, index, value, color, bin, series}`. Use it, for example, for a popup with the risks of
that cell (see `examples/heatmap.html`).

### Contour plot

A contour plot shows where a value that depends on two inputs crosses a threshold. Use it for scenario and
sensitivity analysis (carbon price × reduction rate → emissions in the target year) or values on a map grid. It shows
the grid from above, with filled bands between levels and lines at the levels (isolines), each labelled with its
value.

```js
new Plotissimo.ContourChart("#emissions", {
	axes: { bottom: { title: "Carbon price", unit: "€/t" }, left: { title: "Reduction", unit: "% per year" } },
	series: [{
		name: "Emissions 2035", unit: " kt", colors: "reds",
		highlight: { value: 400, label: "Target" },             // a thicker line with its label
		data: {
			x: [0, 50, 100, 150, 200],                          // the first input
			y: [0, 2.5, 5, 7.5, 10],                            // the second input
			z: [[1000, 825, 680, 560, 463], /* … a row per y, a value per x */],
		},
	}],
});
```

**Data**: `{x, y, z}`: `z[j][i]` is the value at `x[i]`, `y[j]`. `x` and `y` are numbers or dates (a time axis), in
any order. A `null` value leaves the cells around it out. The bands and lines are made cell by cell, with straight
lines between the grid points (the "marching squares" method). For smoother lines, give a finer grid.

| Option | Default | Meaning |
|---|---|---|
| `levels` | `8` | about this many levels at round values, or the levels themselves: `[-1, 0, 1]` |
| `highlight` | `null` | a level drawn as a thicker line with its label: a value, or `{value, label}`, e.g. a target; added to the levels when it is not one of them |
| `fill` | `true` | `false`: the isolines only |
| `lines` | `true` | `false`: the bands only (a highlighted level keeps its line) |
| `labels` | `true` | the level's value on its isolines (on the longest lines, upright, where they do not cover another label) |
| `colors`, `min`, `max`, `mid`, `bins` | as the heat map | the colour scale of the bands, see [Heat map](https://www.plotissimo.com/docs/guide.html#heat-map); a band takes the colour of the value halfway between its levels |
| `format`, `unit` | | `(value) => text`; `unit` after the value |

Hover the plot for the value under the pointer (interpolated between the grid points). The description names the
grid, the range of the values and where the highest value is; the data table lists the grid, a row per `y`. Zoom
works as on a scatter plot (`zoom: "xy"`). See `examples/contour.html`.

### Surface plot

A surface plot shows the shape of a two-input model at a glance, for a website, a presentation or an analyst
exploring the model. It draws the contour plot's grid as a 3D surface in SVG. Drag to turn it, or focus the chart and
use the arrow keys: left and right turn, up and down tilt, <kbd>0</kbd> goes back. A "Reset view" button appears once
it is turned. To read values, and in print, the [contour plot](https://www.plotissimo.com/docs/guide.html#contour-plot) is the better choice. The same data
works in both.

```js
const chart = new Plotissimo.SurfaceChart("#emissions", {
	view: { azimuth: -40, elevation: 28 },                     // degrees around and above; rotate: false fixes it
	axes: { bottom: { title: "Carbon price", unit: "€/t" }, left: { title: "Reduction", unit: "%" } },
	series: [{ name: "Emissions 2035", unit: " kt", colors: "reds", data: { x: prices, y: rates, z: emissions } }],
});
chart.setView({ azimuth: 30 });                                 // turn by code
chart.on("view", ({ azimuth, elevation }) => console.log(azimuth, elevation));
```

**Data**: as the [contour plot](https://www.plotissimo.com/docs/guide.html#contour-plot), `{x, y, z}`. A grid of more than `maxPoints` points per side (default
60) is thinned: SVG draws one element per face, and 60 × 60 turns smoothly.

| Option | Default | Meaning |
|---|---|---|
| `mode` | `"filled"` | `"wireframe"`: the grid's lines only, coloured by value |
| `mesh` | `true` | the grid's lines on the filled faces |
| `shading` | `true` | faces turned away from the light a little darker, so the shape reads in 3D |
| `height` | `0.65` | the box's height against its width and depth |
| `maxPoints` | `60` | points per side at most |
| `colors`, `min`, `max`, `mid`, `bins`, `format`, `unit` | as the heat map | the colour scale, see [Heat map](https://www.plotissimo.com/docs/guide.html#heat-map) |

The chart option `view` sets the starting angle: `azimuth` (around), `elevation` (0 from the side, 90 from above) and
`rotate` (`false`: no turning). The surface draws its own three axes: the titles of `axes.bottom` (x) and `axes.left`
(y), and the series' name and unit for the value. Each face shows its place and value on hover. The faces are hidden
from screen readers: the description says what the grid holds and from which angle it is seen, and the data table lists
the grid. See `examples/surface.html`.

### Sunburst

A sunburst shows a hierarchy as rings around a centre, such as a company with its suppliers and their suppliers.

```js
new Plotissimo.SunburstChart("#chain", {
	series: [{
		data: { label: "Acme B.V.", color: "#16a34a", children: [
			{ label: "Steel Works", color: "#f59e0b", children: [{ label: "Ore Mining", color: "#dc2626" }] },
			{ label: "PlastiCo", color: "#16a34a" },
		] },
	}],
	popup: (c) => ({ title: c.datum.datum.label, content: "…" }),
});
```

**Data**: a tree of nodes `{label, value, color, shortLabel, textColor, id, className, children: [...]}`: one object
(its root is the centre) or an array of main branches (with `root` as the centre, or a hole without one). A leaf's
size is its `value` (1 without one), a branch's the sum of its children.

| Option | Default | Meaning |
|---|---|---|
| `layout` | `"nested"` | `"nested"`: each node within its parent's angle, sized by value; `"even"`: every ring divided evenly over its nodes |
| `levels` | `null` | data per level without parents, `[[level 1 nodes], [level 2 nodes], …]` with `root` as the centre (the even layout) |
| `root` | `null` | the centre for `levels` or an array as data, e.g. `{label: "Acme", color: "#1e3a8a"}` |
| `startAngle`, `endAngle` | `0`, `360` | degrees; e.g. `-90` / `90` and `90` / `270` for two halves around one centre; when the sunbursts of a chart do not go round, the centre is a sector of their angles |
| `centerSize` | `1` | the centre's radius in ring widths |
| `showRoot` | `true` | draw the centre; `false` keeps its room (for the second of two halves around one centre) |
| `innerRadius` | `0.15` | without a root: the hole, as a fraction of the radius |
| `ringGap`, `padAngle` | `1.5`, `0` | pixels between rings, degrees between segments |
| `labels` | `"auto"` | `"auto"`: horizontal when it fits, else curved along the arc, else along the radius ("fits": the whole text inside its segment), else shortened with "…" (at least two characters; the tooltip has the whole name); `"horizontal"`, `"radial"`, `false` (names only in the tooltip) |
| `labelFormat` | | `(node) => text`; default the node's `shortLabel` or `label` |
| `lighten` | `22` | % each level lightens its branch's colour (towards the background); a node's own `color` is kept |
| `area` | `null` | the series' part of the chart area shaded, with a label in its corner: `{label: "Customer Chain"}`, `{color, label, labelPosition: "top-left" \| "top-right" \| "bottom-left" \| "bottom-right"}` or `true` (only the shade); the label goes top or bottom by where the part lies; `color: "transparent"` for a label without a shade |
| `zoom` | `"auto"` | a click on a segment with children zooms into it (it becomes the centre), the centre zooms out; `"auto"`: only without a `popup` option; never with data per level (`levels` has no parents) |

The legend, with one item per main branch, shows when the chart is at least 260 pixels wide and high. A smaller
sunburst, such as a tile, has none (`legend.visible: "auto"`). To decide yourself, set `legend.visible` to `true` or
`false`.

Colours: each main branch gets the next palette colour, deeper levels a lighter shade of it; text is dark or white
by its segment's colour. Each segment shows its path ("Steel Works › Ore Mining") and value in its tooltip. In
[events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click on a segment gives `c.part` `"segment"` and `c.datum`
`{datum, key, depth, value, path, series}`. A click on the centre gives `"center"` and `{datum, path, series}`. The
chart also emits `branchToggle` (legend) and `zoom`.
`chart.resetZoom()` zooms out. To show customers and suppliers around one company, use two series with
`layout: "even"`, the same `root`, `startAngle: -90, endAngle: 90` and `startAngle: 90, endAngle: 270` (`showRoot: false` on the second),
with `area: {label: "Customer Chain"}` and `area: {label: "Supply Chain", color: "transparent"}`;
see `examples/sunburst.html`.

### Variable-width bars and Marimekko

Use variable-width bars when each bar needs two measures, such as a measure's tonnes saved (width) and its cost
per tonne (height). The bars stand side by side on a continuous x axis, where x is the widths added up.

**The `variwide` series** draws a bar per item, as wide as its `width` and as high as its `value`. Below zero the
bar hangs down. Data: `[label, width, value]` or `{label, width, value}`.
The item's name goes at the bar's end, upright when it is wider than the bar. The tooltip gives "120 t CO₂e at −20
€/t, total −2400 €" (the width, the height and their product). In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click gives `c.part` `"bar"` and
`c.datum` `{datum, label, width, value, total, start}`. The data table has a column for each.

| Option | Default | Meaning |
|---|---|---|
| `sort` | `null` | `"value"` the lowest first, `"descending"` the highest first, `null` as in the data |
| `colorBy` | `null` | `"sign"`: the bars below zero and above zero each in their own colour (`pl-variwide-saving`, `pl-variwide-cost`) |
| `labels` | `true` | the bars' names at their ends |
| `barGap` | `1` | pixels between two bars |
| `widthUnit`, `unit`, `totalUnit` | `""` | after the width, the height and the total in the tooltip and the data table, e.g. `" t CO₂e"`, `" €/t"`, `" €"` |
| `format` | `null` | `(value, datum) => text` for the height in the tooltip |

```js
new Plotissimo.Chart("#measures", {
	scales: { x: { type: "linear", min: 0, nice: false }, y: { type: "linear", includeZero: true } },
	axes: { bottom: { title: "Emissions saved", unit: "t CO₂e" }, left: { title: "Cost", unit: "€ per t CO₂e" } },
	series: [{ type: "variwide", sort: "value", colorBy: "sign", widthUnit: " t CO₂e", unit: " €/t", totalUnit: " €",
		data: [["LED lighting", 42, -95], ["Insulation", 120, -20], ["Solar panels", 180, 15], ["Heat recovery", 140, 140]] }] });
```

**`MarimekkoChart`**: 100% stacked columns as wide as their share of the whole, e.g. spend per supplier country and
category. One series per segment, as stacked bars: `[[column, value], ...]`; the columns in the order they first
appear. Each column's name and share of the whole stand above it; a segment's share of its column inside it when it
fits (series option `labels`, default `true`). The tooltip lists a column's segments: "210 k€ (38.2 % of Belgium, 3.6 %
of all)". Hiding a segment in the legend recomputes the shares and widths. Values below zero are left out, with a
console warning, because a share cannot be negative.

| Chart option | Default | Meaning |
|---|---|---|
| `widths` | `"share"` | `"share"`: x from 0 to 100%; `"value"`: x in the values, to the grand total |
| `columnGap` | `2` | pixels between two columns |

```js
new Plotissimo.MarimekkoChart("#spend", { series: [
	{ name: "Raw materials", unit: " k€", data: [["Netherlands", 820], ["Germany", 640]] },
	{ name: "Services", unit: " k€", data: [["Netherlands", 640], ["Germany", 120]] },
] });
```

### Waterfall

A waterfall shows how a starting value becomes an end value, such as revenue, then costs, then the result. Each step
floats from the running total before it to the running total after it. Totals stand on zero.

```js
new Plotissimo.WaterfallChart("#bridge", {
	axes: { left: { title: "Emissions", unit: "t CO₂e" } },
	series: [{
		colors: { increase: "var(--pl-waterfall-decrease)", decrease: "var(--pl-waterfall-increase)" }, // more is worse
		data: [
			{ label: "2025", value: 1820, total: true },   // a starting point: a total with a value
			["Green power", -140], ["Growth", 120], ["New site", 45],
			{ label: "2026", total: true },                // the running total so far
		],
	}],
});
```

**Data**: `[label, value]` or `{label, value, total, color}`. An item with `total: true` is a bar from zero: without a
value it shows the running total so far (a subtotal or the end), with a value it sets the running total (a start).

| Option | Default | Description |
|---|---|---|
| `colors` | `{increase, decrease, total}` all `null` | colours per kind; `null` takes the theme's `--pl-waterfall-increase` (green), `-decrease` (red), `-total` (slate) |
| `legendNames` | `{increase: "Increase", decrease: "Decrease", total: "Total"}` | the legend's names; the legend only explains the colours, and a click on it hides nothing |
| `connectors` | `true` | a dashed line from the end of each bar to the start of the next |
| `labels` | `true` | the change above a rising bar and below a falling one (`+120`, `−80`), a total inside its bar (above it when the bar is too narrow); a value wider than its category is left out (a wider chart or a shorter `format` gives it room) |
| `format` | `null` | `(value, datum, kind) => text` |
| `barPadding` | `0.25` | space between the bars, as a fraction of a category |
| `cornerRadius` | `0` | rounded corners in pixels |
| `gradient` | `null` | as bars: `true`, `"subtle"`, `"strong"` |

In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click on a bar gives `c.part` `"bar"` and `c.datum`
`{datum, index, category, value, from, to, kind, series}`, where `value` is the change.

### Limit diagram

A chain can handle no more than its weakest link. The limit diagram shows the capacity of each step in a process,
in order, and draws a line at the lowest one. That line is the capacity of the whole system, the **IPSC** (Integrated
Production System Capacity), and the step that sets it (the bottleneck) is outlined. Use it for a production station
(inflow, pumps, separation, export), a Power-to-X chain or a supply chain. Level lines can show, for example, the
potential and the actual production, and arrows on the right measure the gaps between neighbouring lines.

```js
new Plotissimo.LimitDiagram("#chain", {
	axes: { left: { title: "Capacity", unit: "t/d" } },
	series: [{
		unit: "t/d",
		sources: ["Line A", "Line B"],                       // the stacked parts of each link
		levels: [
			{ label: "Demand", value: 520, lineStyle: "..." },
			{ label: "Produced", value: 300, lineStyle: "--", color: "#0f766e" },
		],
		data: [
			{ label: "Power supply", values: [420, 260] },
			{ label: "Electrolysers", values: [240, 240], planned: 600, actual: 330, note: "A third stack planned" },
			{ label: "Compression", values: [220, 180], actual: 320 },        // the bottleneck: IPSC 400
			{ label: "Synthesis", values: [450], other: [{ label: "Test runs", value: 60 }] },
			["Storage and export", 580],
		],
	}],
});
```

**Data**: `[label, value]` or `{label, value, values, other, actual, planned, note, colors}`:

- `value` the capacity for one source, or `values` the capacity per source (stacked in the order of `sources`);
- `other` `[{label, value, color}]`: other uses of the same equipment (e.g. water re-injection on export pumps), stacked
  on top; they are **not** part of the capacity;
- `actual` the throughput now, a narrow bar inside the link;
- `planned` the capacity after planned changes, a dashed outline; when it moves the limit, a dashed line shows the
  IPSC after the changes;
- `note` what limits the link (tooltip and data table); `colors` colours per source for this link.

| Option | Default | Description |
|---|---|---|
| `sources` | `[]` | names of the stacked parts of each link, e.g. two fields or two trains (the legend); their colours come from the palette |
| `unit` | `""` | after the values in the line labels, the description and the data table, e.g. `"m³/d"` |
| `limit` | `true` | the IPSC line at the lowest capacity: `true`, `false`, or `{label: "IPSC", plannedLabel: "IPSC planned"}` for other names |
| `levels` | `[]` | lines across the chart: `[{label, value, lineStyle, color, className}]`, e.g. the potential and the actual production |
| `gaps` | `true` | an arrow on the right between each pair of neighbouring lines (levels and IPSC) with the difference and its share of the upper line, e.g. `−1,400 (10.4 %)` |
| `flow` | `false` | `true`: small arrows between the links, just above the axis: the direction of the flow |
| `labels` | `true` | the capacity above each link (the bottleneck's in the IPSC colour), the value inside segments that are high and wide enough |
| `format` | `null` | `(value, datum, kind) => text`, kind `"capacity"`, `"segment"`, `"actual"`, `"planned"`, `"line"` or `"gap"`; default: grouped thousands (`13,400`) |
| `legendNames` | `{actual: "Actual", planned: "Planned capacity"}` | the legend's names for the actual bars and the planned outlines; the legend only explains (it does not hide anything) |
| `barPadding` | `0.4` | space between the links, as a fraction of a category |
| `cornerRadius` | `0` | rounded corners in pixels |

The line labels sit on the left and the gap arrows on the right, in room the plot area keeps free for them. The
description and the data table name the IPSC, the bottleneck and the headroom of every other link. Colours of the
theme: `--pl-limit-ipsc` (the IPSC line and bottleneck), `--pl-limit-level` (level lines), `--pl-limit-other`,
`--pl-limit-actual`.

In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click gives `c.part` and `c.datum` as follows, each `c.datum` with `series`
as well:

- `"segment"`: `{datum, category, value, kind, source, capacity}`, with `kind` `"source"` or `"other"`;
- `"actual"` and `"planned"`: `{datum, category, value}`;
- `"line"`: `{kind, label, value}`, with `kind` `"level"`, `"limit"` or `"limit-planned"`.

### Sankey diagram

A Sankey diagram shows where a quantity flows, such as energy from sources to uses. Each flow is a band as wide as
its amount. Nodes stand in columns from left to right, and each node is as tall as the larger of what flows in and
what flows out.

```js
new Plotissimo.SankeyChart("#energy", {
	series: [{
		unit: "MWh",
		nodes: [{ id: "grid", label: "Grid electricity" }, { id: "loss", label: "Losses", color: "#94a3b8" }],
		links: [
			{ source: "grid", target: "Electricity", value: 820 },   // ids or labels; unknown names become nodes
			{ source: "Electricity", target: "Production", value: 690 },
			{ source: "Electricity", target: "loss", value: 30 },
		],
	}],
	popup: (c) => (c.part === "link" ? { title: `${c.datum.source.label} → ${c.datum.target.label}`, content: `${c.datum.value} MWh` } : null),
});
```

**Data**: `links: [{source, target, value, color}]` and optionally `nodes: [{id, label, color, column, className}]`. A
link's `source` and `target` are a node's `id` or `label`; names that are no node yet become one. A link that would
make a cycle (a flow back to a node it came from) is left out, with a warning in the console. To show a flow back,
add a separate node for it, such as "Electricity (returned)".

| Option | Default | Description |
|---|---|---|
| `nodeWidth` | `14` | the width of a node in pixels |
| `nodeGap` | `12` | pixels between the nodes of a column |
| `align` | `"justify"` | `"justify"`: nodes without outgoing flows in the last column; `"left"`: every node as far left as its longest path from a source. A node's `column` (0, 1, …) takes precedence |
| `iterations` | `8` | passes that move nodes towards the nodes they connect with, so fewer flows cross |
| `linkColor` | `"source"` | `"source"`, `"target"`, `"gradient"` (from the source's to the target's colour), `"neutral"` (`--pl-sankey-link`), or a CSS colour; a link's own `color` takes precedence |
| `labels` | `true` | the node names beside the nodes: right of them in the left half, left of them in the right half; too wide for the room: the name and the value on two lines, otherwise cut with "…" (the tooltip has it) |
| `showValues` | `true` | the node's value after its name |
| `format` | `null` | `(value) => text` |
| `unit` | `""` | after the values, e.g. `"MWh"` |

Nodes take the palette's colours in order (their own `color` takes precedence). Hovering or focusing a node highlights its flows
(class `pl-sankey-active`, the others fade). In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click on a node gives `c.part` `"node"` and `c.datum`
`{datum, value, in, out, series}`. A click on a flow gives `"link"` and `{datum, source, target, value, series}`.

### Histogram

A histogram shows how values are spread, such as company scores: how many fall in each range. You give it the raw
values.

```js
new Plotissimo.HistogramChart("#scores", {
	axes: { bottom: { title: "Score" }, left: { title: "Suppliers" } },
	series: [{ data: [72, 64, 58, 91, 45 /* … */], binWidth: 10, range: [0, 100], labels: true }],
});
```

| Option | Default | Description |
|---|---|---|
| `bins` | `"auto"` | the number of bins (exactly that many, from the smallest to the largest value), or `"auto"` (Sturges' rule, rounded to a nice bin width on whole multiples). Values that are all the same make one bin around them |
| `binWidth` | `null` | a fixed bin width; takes precedence over `bins` |
| `range` | `null` | `[min, max]` of the bins; default the data's, widened to whole bin widths. The last bin includes its upper edge |
| `mode` | `"count"` | `"count"`, `"percent"` (of all values; labels with at most one decimal, the tooltip also gives the count) or `"density"` (the count / (all values × bin width): the bars' area adds up to 1, the scale of a distribution curve) |
| `cumulative` | `false` | `true`: each bar the values up to its bin's upper edge (a count, a percentage, or in density mode the share 0–1) |
| `curve` | `null` | distribution curves over the bars, see [Distributions](https://www.plotissimo.com/docs/guide.html#distributions) |
| `stats`, `shade`, `marker` | `null` | statistic lines, a shaded band and a marker with its percentile rank, see [Distributions](https://www.plotissimo.com/docs/guide.html#distributions) |
| `labels` | `false` | the count above each bar, where it is no wider than its bar: `true` up to 20 bins (with more bins none), `"all"` on every bin |
| `gap`, `cornerRadius` | `1`, `0` | pixels between the bars, rounded corners |
| `gradient` | `null` | as bars: `true`, `"subtle"` or `"strong"`, full at the top and lighter towards the base |
| `layout` | `"overlap"` | several histograms on one chart: `"overlap"` (see-through bars where they overlap) or `"side"` (side by side in each bin, a lane per series with `layout: "side"`) |

Chart option `orientation: "horizontal"` turns the histogram: the bins go up the left side (the lowest at the bottom,
e.g. age groups) and the counts along the bottom. `chart.update({ orientation })` turns it back. Axis titles go where
you put them (`axes.left` for the bins).

Several histogram series share the axes; give them the same `binWidth` and `range` to compare them bin by bin. The
tooltip is the bin and its count, e.g. `50 to 60: #32` (`50 to 60: 27% (#32)` in percent mode), with the series'
name in front when there are several.

**Data**: numbers, or objects with a `value`. In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click on a bar gives `c.part` `"bin"`
and `c.datum` `{x0, x1, count, value, values}`.

#### Distributions

You can add statistics to a vertical histogram, for example to show the Monte Carlo results of a footprint, pay per
group, or a company's score against its sector.

**Curves** (`curve`: one, or a list) are drawn in the bars' scale (count, percent or density), over the bins'
range. The legend shows each curve with its parameters. A curve has the text colour, or with several histograms its
series' colour.

| `curve` | What | Parameters (fitted, or given as `params`) |
|---|---|---|
| `"normal"` | the normal distribution | `{mu, sigma}`: mean and standard deviation |
| `"lognormal"` | values whose logarithm is normally distributed, such as the uncertainty of an emission factor (GHG Protocol) | `{mu, sigma}` of ln x; the legend gives the median and the geometric σ |
| `"exponential"` | waiting times, e.g. between incidents | `{rate}`; the legend gives the mean |
| `"gamma"` | skewed positive values (method of moments) | `{shape, scale}` |
| `"weibull"` | lifetimes, wind speeds (maximum likelihood) | `{shape, scale}` |
| `"kde"` | a kernel density estimate: a smooth curve of the data's own shape | `bandwidth` (default Silverman's rule) |
| `"ecdf"` | with `cumulative: true`: the empirical cumulative share as a step line | — |

A curve as an object takes `{type, params, bandwidth, name, color, lineStyle}`: with `params` the distribution is
**given**, not fitted, e.g. `{type: "normal", params: {mu: 50, sigma: 10}}`. With `cumulative: true` a distribution
curve shows its cumulative share. Values a distribution cannot use (zero or below for lognormal, gamma and Weibull,
below zero for the exponential) are left out of the fit, and the chart shows which. In their bars, the part the fit used is filled from the base,
and the left-out part on top is an empty box with a dashed outline in the series' colour (class
`pl-histogram-excluded`); a bin of left-out values only is a dashed box. The legend has a "Left out of the fit" symbol, the curve's name gives the count ("…; 31
values left out"), and the bin's tooltip says "3 left out of the lognormal fit". How well a fit matches is in the description and the data table: the
Kolmogorov–Smirnov statistic D (the largest gap between the data's cumulative share and the distribution's; 0 is a
perfect fit).

**Statistic lines** (`stats`): `"mean"`, `"median"`, any percentile `"p5"`, `"p95"`, `"p2.5"`, `"sd"` / `"2sd"` (the
mean ± 1 or 2 standard deviations: two lines), a number, or `{value, label}`. Dashed lines across the plot area, their
labels at the top ("P95 5670"); a label a row lower where it would cover another. With several histograms the labels
name their series ("Women median 23.4"). **`shade`**: a band between two of them, e.g. `["p5", "p95"]`.
**`marker`**: one value with its percentile rank: `{value: 68, label: "You"}` shows "You 68 · P79": the share of the
values below it, with values equal to it counted as half.

The description and the data table's caption give the mean, median and standard deviation, each curve's parameters
and D, and the marker's percentile.

```js
new Plotissimo.HistogramChart("#footprint", { series: [{ data: monteCarloResults, binWidth: 200, mode: "density",
	curve: "lognormal", stats: ["p5", "median", "p95"], shade: ["p5", "p95"] }] });
```

### Pareto chart

A Pareto chart finds the "vital few" categories that make up most of the total, such as the suppliers behind most
of your spend. A `ParetoChart` sorts the categories as bars from the largest value down, draws the cumulative share as
a line on a percent axis at the right (0–100%), and adds a threshold line at 80%. The bars after the threshold are
lighter (`pl-pareto-rest`). Give one series with `[category, value]` data; the chart sorts it and adds the line. The
tooltip gives a category's value and the cumulative share ("Cumulative share: 85 %").

| Option | Default | Meaning |
|---|---|---|
| `threshold` | `80` | the threshold line on the percent axis (a percentage); `null`: none and no lighter bars |
| `cumulativeName` | `"Cumulative share"` | the line's name in the legend and the tooltip |
| `orientation` | `"vertical"` | `"horizontal"`: the bars run to the right with the largest at the top, the cumulative share is on the top axis and the threshold line stands upright |

```js
new Plotissimo.ParetoChart("#suppliers", { series: [{ name: "Emissions", data: [["Steel Delta", 4200], ["TransEuropa", 2600], ["Plastics BV", 2100]] }] });
```

A bar series also takes `className` per data point, which adds extra classes to that bar.

### Population pyramid

A population pyramid compares two groups across categories, such as employees per age group: men to the left of
zero, women to the right. The data are the counts per category, as for bars.

```js
new Plotissimo.PyramidChart("#ages", {
	axes: { left: { title: "Age" }, bottom: { title: "Employees" } },
	series: [
		{ name: "Men", data: [["20-29", 120], ["30-39", 180], ["40-49", 150], ["50-59", 90]] },
		{ name: "Women", data: [["20-29", 110], ["30-39", 170], ["40-49", 160], ["50-59", 70]] },
	],
});
```

The first series goes to the left, the others to the right (series option `side: "left"` or `"right"` chooses). The
first category is at the bottom (the youngest group, as you list them), the value axis reaches as far to the left as to
the right (chart option `symmetric: false`: each side its own extent) and shows no minus signs. Labels, the tooltip
and the description give the values as you gave them, and clicks and popups get your own data objects.

A pyramid series is a bar series: every bar option works (`labels`, `cornerRadius`, `gradient`, `color`, ...), and
`seriesDefaults.bar` and `setDefaults("bar", ...)` apply to it. Several series on one side pile up (e.g. full-time and
part-time, with `side` set on each). In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a
click on a bar gives `c.part` `"bar"` and `c.datum` `{datum, category, value}`. A value on the left side is a negative
number there.

### Iceberg

An iceberg shows what is visible above what is hidden, such as the visible costs of a risk above the hidden ones,
or events above patterns, structures and beliefs. A waterline splits the layers. The tip is narrow, the iceberg is
widest at the waterline and narrows towards its base. The sky and the water take the theme's colours.

```js
new Plotissimo.IcebergChart("#iceberg", {
	series: [{ waterline: 1, zones: { above: "What shows", below: "What is hidden" }, data: [
		{ label: "Incidents", description: "What happened and was reported", question: "What happened?" },
		{ label: "Patterns", description: "The same incidents, again and again", question: "What keeps happening?" },
		{ label: "Structures", description: "Processes and incentives behind them", question: "What drives it?" },
		{ label: "Beliefs", description: "The assumptions under the structures", question: "What do we take for granted?" },
	] }],
});
```

| Option | Default | Description |
|---|---|---|
| `waterline` | `1` | the number of layers above the water |
| `outline` | `"jagged"` | `"jagged"`: like ice (a fixed pattern, the same on every draw); `"smooth"`: straight sides |
| `sizeBy` | `null` | `null`: layers of equal height; `"value"`, `"width"` or `"area"` size the layers by their `value` (see below) |
| `sizeScale` | `"auto"` | `sizeBy: "width"`: `"linear"`, `"log"`, or `"auto"`: log when the values span more than 20 times (1 to 4,000: the tip stays visible) |
| `colorBy` | `"layer"` | a palette colour per layer; `"series"`: the series colour, darker with depth; `"ice"`: one ice colour (almost white above the water, light blue below), shaded on one side, dashed lines between the layers; a layer's `color` takes precedence |
| `valueColumn` | `null` | `true` or `{ title }`: each layer's value, or its `valueLabel` (e.g. `"30 – 100"`), in a column on the left at its height, the title in the sky (the `zones` are then left out) |
| `zones` | `null` | `{ above, below }`: a label in the sky and one in the water |
| `descriptions` | `true` | each layer's description under its title (left out where there is no room; the tooltip has it) |
| `questions` | `true` | the layers' `question`s in a column beside the iceberg, joined by a line |
| `format` | `null` | `(value, layer) => text`, for a layer's value in the tooltip |

**`sizeBy`** sizes the layers by their `value`:

- `"value"`: a layer is as high as its `value`, at least 28 pixels.
- `"width"`: a layer is as wide as its `value`. Values that only rise or only fall taper smoothly from layer to layer,
  and the layers stay in order. Values that go up and down get straight-sided steps, each layer exactly its width.
- `"area"`: the iceberg keeps its outline, and the layers divide its area in proportion to their values, in order, as
  a treemap divides a rectangle. The waterline is at the widest point, and the tooltip gives each layer's share.

**Data**: `[{ label, description, question, value, valueLabel, color }]`, from the tip down; `valueLabel` is the text
for the value (in the value column and the tooltip), e.g. a range, while `value` sizes the layer. A title or description that does not
fit its layer is cut with "…" or left out; the tooltip shows them whole. Notes (annotations) with
`target: { series, x: label }` point at a layer. In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click on a layer
gives `c.part` `"layer"` and `c.datum` `{label, description, question, value, above}`.

### Box plot

A box plot compares the spread of values across groups. The box runs from the first to the third quartile, with a
line at the median. Whiskers reach the furthest values within 1.5 × the box's height (the IQR), and the values beyond
are drawn as outliers.

```js
new Plotissimo.BoxPlotChart("#sectors", {
	series: [{ mean: true, data: [
		{ label: "Construction", values: [58, 61, 44, 72 /* … */] },
		{ label: "Food", min: 52, q1: 66, median: 71, q3: 75, max: 86, outliers: [32] },   // statistics of your own
	] }],
});
```

| Option | Default | Description |
|---|---|---|
| `whisker` | `1.5` | whiskers reach the furthest value within this many IQRs from the box; `null`: the minimum and maximum |
| `outliers` | `true` | draw the values beyond the whiskers |
| `mean` | `false` | a ◆ at the mean |
| `points` | `false` | every value as a dot beside the box (in a fixed pattern, the same on every draw) |
| `boxPadding` | `0.4` | the space around a box, as a fraction of a group |

Quartiles are interpolated linearly, as in spreadsheets (`Plotissimo.quantile(sorted, q)` calculates them). Several box plot series
stand side by side in each group, with a legend (`legend.visible: "auto"`: a legend only with several series). A group
without values keeps its place on the axis. The plot area keeps 6 pixels free at both ends of the values
(`plotArea.padding`), so an outlier on the axis's first or last value shows whole. Chart option `orientation:
"horizontal"` lays the boxes down: the groups down the left side (the first at the top), the values along the bottom;
`chart.update({ orientation })` turns it back. Notes (annotations) with `target: { series, x: label }` point at a box's
median. In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click on a box gives `c.part` `"box"` and `c.datum`
`{label, min, q1, median, q3, max, mean, outliers, count}`.

### Funnel

A funnel shows how many remain at each stage of a process, such as suppliers invited → responded → verified →
compliant.

```js
new Plotissimo.FunnelChart("#assessment", {
	series: [{ data: [["Invited", 240], ["Responded", 168], ["Verified", 86], ["Compliant", 64]] }],
});
```

| Option | Default | Description |
|---|---|---|
| `shape` | `"funnel"` | `"funnel"`: each stage narrows to the next one's width; `"bars"`: straight centred bars |
| `percent` | `"first"` | the share after the value: of the `"first"` stage, of the `"previous"` stage, or `false` |
| `colorBy` | `"stage"` | a palette colour per stage, or `"series"`: the series colour, lighter towards the end; a stage's `color` takes precedence |
| `labels` | `"inside"` | `"inside"` (beside the stage when it does not fit), `"right"`, or `false` |
| `gap`, `minWidth`, `neck` | `4`, `24`, `0` | pixels between stages; about the narrowest a stage is drawn, in pixels (below it a stage still follows its value, between 35% and 100% of `minWidth`, so a smaller stage always looks smaller); the last stage's narrowing |
| `format` | `null` | `(value) => text` |

Chart option `orientation: "horizontal"` runs the stages from left to right, as upright bands narrowing to the right.
When every label fits, each label goes inside its stage on two or three lines: the name wrapped, then the value and
share. Otherwise all labels go in a row under the funnel, cut with "…" to their stage's width. `labels: "right"` puts
them there always.

Chart option `from: "bottom"` puts the first stage at the bottom, narrowing upwards, like an iceberg (with a small
`neck`, a pyramid). `from: "right"` with `orientation: "horizontal"` puts the first stage on the right.
`chart.update({ orientation, from })` turns the funnel later.

Shares under 1% get a decimal ("0.3%"). Values are written in one form per funnel: grouped once the largest stage
reaches 10,000 ("4,100", "12,800"), and short from a million on ("1.2M"). A label beside the funnel that does not fit
the chart is cut with "…". The value and share stay, and the tooltip has the whole name. In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a
click on a stage gives `c.part` `"stage"` and `c.datum` `{label, value, share}`.

### Candlestick and OHLC

Candlestick and OHLC charts show how a price moved in each period: its open, high, low and close. A candle's body
runs from the open to the close and its wick from the low to the high. An up period (close at or above the open) is
hollow and a down period filled, so the two differ without colour as well. `OhlcChart` draws a line from low to high with the open as a tick to the left and the close as a
tick to the right.

```js
new Plotissimo.CandlestickChart("#acme", {
	scales: { x: { skipGaps: true } },                        // weekends and holidays take no room
	axes: { left: { title: "ACME", unit: "€" } },
	series: [
		{ name: "ACME", volume: true, data: [
			["2026-09-01", 100, 103.2, 99.1, 102.5, 1200000],     // [date, open, high, low, close, volume]
			["2026-09-02", 102.5, 104, 101.8, 101.9, 950000],
			// …
		] },
		{ type: "line", name: "20-day average", points: false, data: average },   // an overlay: an ordinary line
	],
});
```

**Data**: `[date, open, high, low, close]`, with a sixth value for the volume, or objects `{x (or date), open, high, low,
close, volume}`. When two periods have the same date, the later one counts. So [live data](https://www.plotissimo.com/docs/guide.html#live-data)
(`chart.append([date, open, high, low, close])`) update the last candle and add the next.

| Option | Default | Meaning |
|---|---|---|
| `style` | `"candle"` | `"candle"` or `"ohlc"` (as `OhlcChart`) |
| `volume` | `false` | `true`: the volume as bars in a [pane](https://www.plotissimo.com/docs/guide.html#panes) of its own below the prices; `{height}`: the pane's share of the plot height (see below) |
| `width` | `0.7` | a candle's width as a share of the space per period |
| `thinning` | `"auto"` | more periods than fit (about 3 pixels each): neighbouring periods are combined into longer ones (the first open, the last close, the highest high, the lowest low, the total volume), so years of daily prices stay readable; zoomed in, the single days come back; `false`: never |
| `colors` | `"green-red"` | `"blue-orange"`: a pair that people with red-green colour blindness tell apart; or the CSS variables `--pl-candle-up` and `--pl-candle-down`; the CSS variable `--pl-candle-stroke` (default `1px`) sets the width of the outlines and wicks |

**Volume.** The volume bars take the light colour of their period and get their own axis from 0 ("Volume", with
short numbers such as 1M). The date axis goes below the pane. Zooming along x moves both, zooming in on the price
leaves the volume as it is, and the crosshair runs through both (in the pane it shows the volume). The pane's share
of the plot height defaults to `0.25`, between `0.1` and `0.5`. `panes: [{id: "volume", size, axis: {title}}]` sets
its place among other panes, its share and its title.

The tooltip shows the period's open, high, low, close and volume, with the values of other series at the same date,
such as a moving average. `scales.x.skipGaps` is described with the time scale in [scales](https://www.plotissimo.com/docs/guide.html#8-scales).
[Zoom and pan](https://www.plotissimo.com/docs/guide.html#zoom-and-pan) work as on a line chart. In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click on a candle gives `c.part` `"candle"` and `c.datum`
`{datum, index, x, open, high, low, close, volume, up}`.

### Treemap

A treemap shows a hierarchy as nested rectangles sized by value, such as emissions by scope and category. The data are as for the
[sunburst](https://www.plotissimo.com/docs/guide.html#sunburst): one tree or an array of main branches.

```js
const treemap = new Plotissimo.TreemapChart("#emissions", {
	series: [{ unit: "t", data: [
		{ label: "Scope 1", children: [{ label: "Gas", value: 310 }, { label: "Vehicles", value: 160 }] },
		{ label: "Scope 3", children: [{ label: "Purchased goods", children: [{ label: "Steel", value: 420 }] }] },
	] }],
});
treemap.resetZoom();
```

| Option | Default | Description |
|---|---|---|
| `depth` | `2` | levels shown below the root (or the branch zoomed into); deeper levels count in their parent |
| `header` | `20` | the height of a branch's header with its name and value (0: none) |
| `padding`, `gap` | `2`, `1` | pixels around a branch's children; between tiles |
| `lighten` | `18` | per level, how much lighter a branch's colour gets (percent towards the background) |
| `labels`, `showValues` | `true`, `true` | name and value in tiles that are big enough (cut with "…") |
| `format`, `unit` | `null`, `""` | how values are written |
| `zoom` | `"auto"` | a click on a branch zooms into it, the header above zooms out; `"auto"`: only without a `popup` option |

Tiles are "squarified": as close to squares as the space allows, largest first (`Plotissimo.squarify(items, rect)`).
Main branches take the palette's colours in the order of the data, so a branch keeps its colour when zoomed into.
In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click on a tile gives `c.part` `"branch"` or `"leaf"` and `c.datum`
`{datum, key, value, path, level, series}`. A click on the header that zooms out gives `"back"` and `{path, series}`.
The chart emits the event `zoom` with `{focus}`. The [tooltip](https://www.plotissimo.com/docs/guide.html#tooltips) (on by default) shows a tile's path and value.

### Score card

A score card shows a few scores at a glance. Each score is a half ring, nested inside the others, and a panel
beside them names each score and shows its value in the colour of its band (low red, medium orange, high green). The first score is the outer ring; a score
with `main: true` gets a thicker ring and larger type, e.g. an overall score around its parts.

```js
new Plotissimo.ScoreCardChart("#score", {
	series: [{
		data: [
			{ label: "Overall score", value: 68, main: true },
			{ label: "Company Score", value: 82, flag: "2 red flags" },   // a flag beside the name, the text on hover
			{ label: "Supply Chain Score", value: null },                  // no value: no ring, "N/A" in the panel
		],
		footer: "Acme Logistics B.V.",
		image: "/images/logo.png",                                       // in the middle of the rings
	}],
});
```

**Data**: `{label, value, main, flag, color, className}` or `[label, value]`. `flag` is `true` or the text shown
on hover. A `color` gives that score its own colour instead of its band's. A long name is cut with "…" before its value, and the tooltip
has it whole. Many scores make the rings thinner. A note (annotation) points at the end of a score's arc:
`target: { series: "<series name>", x: "<score label>" }`.

| Option | Default | Meaning |
|---|---|---|
| `min`, `max` | `0`, `100` | the scale of the scores; values outside it stop at its ends |
| `unit` | `"%"` | after each value |
| `format` | a whole number | `(value) => text` |
| `missingText` | `"N/A"` | shown for a score without a value |
| `bands` | low < 50, medium < 75, high | `[{from, to, label, color, className}]`; a value takes the last band it falls in. The default bands use the classes `pl-score-low`, `pl-score-medium`, `pl-score-high` and the theme's `--pl-score-low`, `--pl-score-medium`, `--pl-score-high` |
| `startAngle`, `endAngle` | `-90`, `90` | degrees, 0 at 12 o'clock: a half circle |
| `ringWidth` | `0.13` | a ring's thickness, as a fraction of the radius |
| `mainRingWidth` | `0.26` | the thickness of a score with `main: true` |
| `ringGap` | `0.07` | the space between two rings, as a fraction of the radius |
| `rounded` | `true` | round ends of the rings |
| `panel` | `true` | the names and values beside the rings |
| `panelWidth` | `0.55` | the panel's share of the width |
| `stackBelow` | `300` | narrower than this many pixels, the panel goes under the rings, so the names keep their room on a phone; `0`: always beside them. With a fixed height it stacks only when that makes the rings bigger |
| `footer` | `""` | a line at the bottom of the panel, e.g. the company name |
| `image` | `null` | an image in the middle: a URL, or `{href, size, alt}` (`size` a fraction of the inner ring's radius, default `0.85`) |
| `icon` | `null` | an icon in the middle from SVG path data: `{paths, viewBox, size, label, className}`; `paths` is one `d` string or a list of them (or of `{d, fillRule}`), `viewBox` default `"0 0 16 16"`, `size` as for `image`; it takes the theme's muted colour (CSS `--pl-scorecard-icon`) |
| `rangeLabels` | `true` | `min` and `max` (e.g. 0% and 100%) under the ends of the outer ring |

To set other boundaries, such as low below 51, use `bands: [{ to: 51, label: "Low", className: "pl-score-low" }, { from: 51, to:
75, label: "Medium", className: "pl-score-medium" }, { from: 75, label: "High", className: "pl-score-high" }]`.

**On a phone.** With the default `responsive: true`, a card scales down as a whole, text included. To keep the
text at its size on a narrow screen, use `responsive: "fill", height: "auto"`: the card is as wide as its container,
and below 300 pixels (`stackBelow`) the names and values move under the rings, and the card grows to fit them
(WCAG 1.4.10, reflow). In a CSS grid, let the columns shrink on a small screen:
`grid-template-columns: repeat(auto-fit, minmax(min(340px, 100%), 1fr))`.

```js
new Plotissimo.ScoreCardChart("#score", { responsive: "fill", height: "auto", series: [{ data: scores }] });
```

**Several score cards**, e.g. one per category with its own icon, are separate charts side by side in a CSS grid,
like the detail cards in `examples/scorecard.html`. A card with only its main score shows a single ring (e.g. a
sector average without company and supply chain scores).

In [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups), a click on a ring or a row of the panel gives `c.part` `"score"` and `c.datum`
`{datum, index, value, band}`. The rings draw themselves in on the first draw ([animations](https://www.plotissimo.com/docs/guide.html#animations)).
