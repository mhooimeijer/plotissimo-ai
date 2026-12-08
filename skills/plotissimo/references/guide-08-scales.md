<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 8) -->

## 8. Scales

A **scale** turns data values into positions on the chart. This section shows the kinds of scale (linear, log,
band, time, index) and when to use each. Each axis shows a scale: `x` (bottom), `y` (left), `x2` (top) and `y2`
(right, when a series uses it or it has settings of its own). You usually set the range on the axis, with `min`,
`max` and the other settings in [axes](https://www.plotissimo.com/docs/guide.html#7-axes).

You need the `scales` option itself only in two cases: for a scale that no axis shows, and for an extra scale that
several series share (they name it with the series option `x` or `y`). Older code also uses it. When an axis and its
scale both have a setting, the axis's setting takes precedence.

For example:

```js
scales: {
	x: { type: "linear" },
	y: { min: 0, includeZero: true },
	y2: { min: 0, max: 100 },
}
```

**Linear scale** (`type: "linear"`, the default)

| Option | Default | Meaning |
|---|---|---|
| `min`, `max` | from the data | fixed bounds |
| `step` | automatic | a fixed distance between major ticks; otherwise 1, 2, 2.5 or 5 × a power of ten |
| `nice` | `true` | round bounds from the data outward to a whole step |
| `includeZero` | `false` | always include 0 |
| `integer` | `"auto"` | a step of at least 1 when every data value is a whole number (years, counts); `true` always, `false` never |
| `reverse` | `false` | high values at the left / bottom |
| `window` | — | live data: the axis keeps this length and moves with the newest value: `"5 minutes"`, a number of points, or `{span}`; see [Live data](https://www.plotissimo.com/docs/guide.html#live-data) |
| `follow` | `true` | live data with a window: y follows the visible values, without jumping at every point (see [Live data](https://www.plotissimo.com/docs/guide.html#live-data)); `false`: as the data |

**Log scale** (`type: "log"`), for values over several orders of magnitude, such as 0.01 to a million: equal ratios
get equal distances. Major ticks fall on the powers of ten (every second or third when there are many; with fewer
than three in view, also at 2 and 5 times a power). Minor ticks fall at 2–9 times each power. Tick labels: "0.01",
"1", "10,000", "1M", "1 × 10⁻⁵".

Only values above zero can be shown. Zero and negative values are left out with a console warning. A point is
skipped, a line has a gap and a bar is not drawn. For data with zero or negative values, use a linear scale instead.
Bars grow from the start of the axis.

| Option | Default | Meaning |
|---|---|---|
| `base` | `10` | the base of the logarithm (ticks at its powers) |
| `min`, `max` | from the data | fixed bounds, above zero (zero or below is ignored with a warning) |
| `nice` | `true` | bounds from the data out to whole powers of the base |
| `reverse` | `false` | high values at the left / bottom |

```js
new Plotissimo.ScatterChart("#sites", { scales: { x: { type: "log" }, y: { type: "log" } }, series: [{ data: [[20, 0.02], [42000, 0.08], [500000, 48]] }] });
```

**Band scale** (`type: "band"`), for categories, such as bars per city. A line chart whose x values are text
(`["Jan", 12]`) gets one automatically. Dates as text (`"2026-03-31"`) are categories too. For a date axis, set
`type: "time"`.

| Option | Default | Meaning |
|---|---|---|
| `categories` | in order of appearance in the data | a fixed list and order of categories |
| `paddingInner` | `0.2` | space between bands, as a fraction of a band |
| `paddingOuter` | `0.1` | space before the first and after the last band |
| `reverse` | `false` | reverse the order |

A bar chart is vertical when x is the band scale, and horizontal when y is. The chart option `orientation:
"horizontal"` does this for you and keeps the data as `[category, value]` (see [Bar](https://www.plotissimo.com/docs/guide.html#bar)). To do it by hand:

```js
new Plotissimo.BarChart("#c", {
	scales: { x: { type: "linear" }, y: { type: "band" } },
	series: [{ data: [[12, "Rotterdam"], [8, "Utrecht"]] }],
});
```

**Time scale** (`type: "time"`), for dates: `Date` objects, timestamps (milliseconds) or strings such as
`"2026-03-31"`. Ticks fall on calendar dates (days, weeks from Monday, months, quarters, half years, years, …), chosen
to fit. Dates are handled in UTC, so a date without a time never shifts a day.

An axis shorter than two days, as with [live data](https://www.plotissimo.com/docs/guide.html#live-data), ticks at seconds, minutes or hours ("10:00:30",
"14:00", the date at midnight), in the browser's time zone, as people read such times. The [tooltip](https://www.plotissimo.com/docs/guide.html#tooltips) then gives each
value's date and time ("2026-11-21 10:01:30").

| Option | Default | Meaning |
|---|---|---|
| `min`, `max` | from the data | fixed bounds (a date) |
| `nice` | `true` | round bounds from the data outward to the tick interval |
| `interval` | automatic | a fixed tick interval: `"second"`, `"5 seconds"`, `"30 seconds"`, `"minute"`, `"5 minutes"`, `"15 minutes"`, `"hour"`, `"6 hours"`, `"day"`, `"2 days"`, `"week"`, `"2 weeks"`, `"month"`, `"2 months"`, `"quarter"`, `"half year"`, `"year"`, `"2 years"`, `"5 years"`, `"10 years"`, ... |
| `locale` | `"en"` | the language of the month names, e.g. `"nl"` |
| `format` | automatic | `(date, scale) => text`; default "Jan 2026" at the first tick and in January, otherwise "Apr" (days: "12 Jan") |
| `reverse` | `false` | |
| `skipGaps` | `false` | give every date in the data one equal step, so days without data (weekends, holidays) take no room, as in price charts (see below) |

With `skipGaps`, ticks move to the first date with data on or after them, and values between two dates (a moving
average) fall in proportion between them.

Minor ticks (`axes.bottom.ticks.minor.show`) fall on the next smaller unit, such as months between quarters.

```js
new Plotissimo.LineChart("#c", {
	scales: { x: { type: "time", interval: "quarter" } },
	series: [{ data: [["2026-01-15", 12], ["2026-04-15", 18], ["2026-08-01", 15]] }],
});
```

**Index scale** (`type: "index"`), for charts whose bars are not one per period (point & figure, Renko, Kagi, line
break), or a price chart without a single gap. The x axis goes by position, not time: every point is one equal step,
in data order, whatever its date. Two bricks on one date each get a place; a week without a brick takes no room.

```js
new Plotissimo.CandlestickChart("#renko", {
	scales: { x: { type: "index" } },
	series: [{ name: "ACME Renko", data: [
		["2026-09-01", 100, 102, 100, 102],      // positions 0, 1, 2, …; the dates are the labels
		["2026-09-01", 102, 104, 102, 104],      // a second brick on the same date
		["2026-09-08", 104, 104, 102, 102],
	] }],
});
```

| Option | Default | Meaning |
|---|---|---|
| `labelField` | the x in the data | the data field whose value labels a position, e.g. `"date"` for objects `{date, open, high, low, close}` |
| `format` | automatic | `(label, position) => text`: the text of a tick; default a date as "12 Sep" (the first tick "12 Sep 2026"), a string as it is, nothing for a position without a label |
| `min`, `max`, `step` | from the data | positions; the axis runs from half a step before the first point to half a step after the last (room for a whole candle or bar) |

- **A point's position** is its x when that is a number (a position), otherwise its place in its series' data; the x
  (a date or a string) is kept as its label. A series [calculated](https://www.plotissimo.com/docs/guide.html#calculated-series) from another gets the source's
  positions as x, so a moving average stays under its bricks.
- Candlesticks, bars (each position a band, the bars of several series side by side) and lines work on it. The
  tooltip, the crosshair, the description and the data tables name a position by its label.
- [Zoom and pan](https://www.plotissimo.com/docs/guide.html#zoom-and-pan), the slider and [live data](https://www.plotissimo.com/docs/guide.html#live-data) (a window of a number of points) work by
  position: `chart.zoomTo({x: [40, 80]})`. Points that leave a live window are dropped, and the others keep their
  position. The first point stays 0, and the 500th point appended is 500. So a [note](https://www.plotissimo.com/docs/guide.html#annotations) (`target: {series, x: 480}`), a
  zoom range and a position you stored from a click stay on their points while the window moves on. New data with
  `set({data})` start at 0 again.

**Future room** (`futureRoom`) leaves space after the last point for a forecast or a projection, such as an
Ichimoku cloud drawn 26 periods ahead. It works on a time, index or number x axis.

```js
new Plotissimo.CandlestickChart("#acme", {
	scales: { x: { skipGaps: true, futureRoom: 26 } },          // 26 trading days after the last price
	series: [
		{ name: "ACME", id: "acme", data: prices },
		{ type: "line", name: "Projection", linkedTo: "acme",      // drawn into the room
			calculate: (points) => project(points, 26) },
	],
});
```

| `futureRoom` | Room after the last point |
|---|---|
| `26` | 26 periods: positions on an index axis, dates of the data with `skipGaps` (trading days), otherwise the most common step between the points (a day, a month, an hour) |
| `"4 weeks"`, `"30 days"`, `"6 hours"` | a duration (a time axis) |

- The room is measured from the last point of the **first series** on the axis (normally the price): a projection that
  already reaches into it does not push the end further; one that reaches beyond it does.
- Series draw into the room as anywhere else (data with x after the last price).
- **Labels in the room on an index axis.** The ticks in the room get the date they would have: the last date plus the
  data's typical step per position (the middle step between labelled neighbours), skipping Saturdays and Sundays when
  daily data have none. They are projected, not real, so they are set in italics (class `pl-tick-label-future`).
  They are not drawn lighter, because the muted tick colour is already close to the 4.5:1 contrast that text needs.
  To make them lighter anyway, add `.pl-tick-label-future { fill-opacity: 0.7 }`; they then fall below that
  contrast. A `format` of your own gets the projected date as its label. Labels that are not dates (strings) project
  nothing, so the room stays unlabelled. Holidays are not known, so a projected date can fall on one.
- [Zoom and pan](https://www.plotissimo.com/docs/guide.html#zoom-and-pan) reach into the room, and the slider shows it. With [live data](https://www.plotissimo.com/docs/guide.html#live-data) and a
  window, the room stays after the newest point. A fixed `max` takes precedence. A category axis gets no room and a
  console warning instead; use a time, index or number axis for a forecast.
