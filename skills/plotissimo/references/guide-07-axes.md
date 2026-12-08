<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 7) -->

## 7. Axes

There are four axes: `bottom` and `top` (horizontal), and `left` and `right` (vertical). Each has a title, ticks and
a **range**. Set the range on the axis itself, with `min`, `max`, `step` and the settings below. The top and right
axes are off until you give them options. `visible: false` hides an axis, and `visible: true` shows one without other
options.

A series uses the bottom and left axes. To show a second measure with another unit, such as a price next to energy,
give its series `yAxis: "right"`. It then uses the right axis, with a range of its own. `xAxis: "top"` does the same
for the top axis. A right axis that no series uses repeats the left one.

```js
new Plotissimo.Chart("#chart", {
	axes: {
		bottom: { title: "Month", min: 0, max: 12, step: 1 },
		left: { title: "Energy", unit: "MWh", min: 0, max: 100 },
		right: { title: "Price", unit: "€", min: 0, max: 0.4 },
	},
	series: [
		{ type: "line", name: "Energy", data: [[1, 60], [2, 72], [3, 81]] },
		{ type: "line", name: "Price", yAxis: "right", data: [[1, 0.21], [2, 0.24], [3, 0.19]] },
	],
});
```

The range settings are below. Without them, the range follows the data.

| Option | Default | Meaning |
|---|---|---|
| `min`, `max` | from the data | the ends of the axis, kept exactly |
| `step` | a round step | the distance between ticks, e.g. `25` |
| `nice` | `true` | round the ends found from the data outward to the step (not fixed `min` / `max`) |
| `includeZero` | `false` | always include 0 (without a fixed `min`) |
| `integer` | `"auto"` | no ticks between whole numbers (no 2020.5 on an axis of years): `"auto"` when every value is a whole number, `true`, `false` |
| `reverse` | `false` | the other way round (e.g. rank 1 at the top) |
| `type` | the chart's | `"linear"` (numbers), `"log"` (numbers over several orders of magnitude), `"band"` (categories), `"time"` (dates), `"index"` (by position, see [scales](https://www.plotissimo.com/docs/guide.html#8-scales)); without a type (line and bubble charts) numbers, or categories when the values are text, e.g. `["Jan", 12]` |
| `categories` | from the data | a band axis: the categories in a fixed order |
| `paddingInner`, `paddingOuter` | `0.2`, `0.1` | a band axis: space between the bands and at the ends |
| `interval` | automatic | a time axis: the tick interval (`"month"`, `"year"`, …) |
| `locale` | `"en"` | a time axis: the language of month names; a number axis: how numbers are written (see below), also in labels and [tooltips](https://www.plotissimo.com/docs/guide.html#tooltips) |

**How numbers are written** on a number axis, in labels and in tooltips:

- Below 10,000, as they are, so years stay `2026`.
- From 10,000, grouped in thousands: `"250,000"` (`"nl"`: `"250.000"`).
- From a million, short: `"3.9T"`, `"420M"` (`"nl"`: `"3,9 bln."`). An axis writes all its ticks in one unit
  (`"0.5T"`, `"1T"`, never `"500B"` next to `"1T"`).
- Below 0.001, with a power of ten and 3 significant digits: `"1.23 × 10⁻⁹"`. An axis writes its power once, in its
  title (`"Concentration (× 10⁻⁹ mol/L)"`), and plain ticks (`"1.5"`, `"2"`).

[Screen readers](https://www.plotissimo.com/docs/guide.html#16-accessibility) get the full number ("1.23 times 10 to the power of minus 9"). Your own `format` (axis
`labels.format`, series `format`) replaces all of this.

The other axis options:

| Option | Default | Meaning |
|---|---|---|
| `visible` | bottom, left: `true`; top, right: `false` | |
| `scale` | see [scales](https://www.plotissimo.com/docs/guide.html#8-scales) | advanced: the key of a scale this axis shows (normally not needed) |
| `title` | `""` | the axis title |
| `unit` | `""` | unit of measure, shown as "Title (unit)" |
| `showUnit` | `true` | show the unit of measure |
| `line` | `true` | draw the axis line |
| `ticks.major` | `{show: true, size: 6, direction: "out", count: "auto", spacing: null}` | major ticks; `direction`: `"out"`, `"in"` or `"cross"`; `count`: a fixed number of intervals; `spacing`: see below the table |
| `ticks.minor` | `{show: false, size: 3, direction: "out", count: 4}` | minor ticks; `count` per major interval |
| `labels.show` | `true` | tick labels |
| `labels.format` | `null` | a function `(value, axis) => text`; default: the value with as many decimals as the step |
| `labels.rotate` | `"auto"` | angle in degrees, e.g. `-45`; `0`: always flat; `"auto"`: categories on a horizontal axis turn `-30` degrees only when they do not fit (see below) |
| `labels.gap` | `4` | between tick and label |
| `labels.overlap` | `"hide"` | `"hide"`: labels that would overlap are left out; `"show"`: always all |
| `labels.minGap` | `4` | minimum pixels between labels before they count as overlapping |
| `labels.wrap` | `true` | a category name wider than its band goes onto two lines, wrapped at a space (see below); `false`: always one line |
| `titleGap` | `6` | between labels and title |

- **Tick spacing.** With `count: "auto"`, `spacing` is the pixels per interval: 80 horizontal, 50 vertical, and on a
  horizontal date axis at least one and a half date labels (about 100).
- **Wrapping and rotating.** On a horizontal axis without `rotate`, a category name wider than its band wraps onto two
  lines. If two lines are not enough, it stays on one, and `overlap` decides. With `rotate: "auto"`, categories turn
  `-30` degrees only when they do not fit side by side, even on two lines.
- **Missing labels.** When labels would overlap, Plotissimo leaves some out so the rest stay readable. To always show
  every label, set `labels: { overlap: "show" }` on the axis. You can also make room with fewer ticks
  (`ticks: { major: { spacing: 120 } }`) or turned labels (`labels: { rotate: -45 }`).

The gridlines of the [plot area](https://www.plotissimo.com/docs/guide.html#9-plot-area-grid-zones-and-reference-lines) use the same ticks as the axes.
