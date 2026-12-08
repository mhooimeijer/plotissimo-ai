<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 9) -->

## 9. Plot area: grid, zones and reference lines

| Option | Default | Meaning |
|---|---|---|
| `background` | `true` | the plot area background |
| `border` | `true` | a border around the plot area |
| `clip` | `true` | cut off series outside the plot area |
| `clipMargin` | `"auto"` | room around the plot area that the cut-off leaves, so markers on its edge stay whole: `"auto"` (half the largest line marker plus its outline) or pixels; `0` cuts exactly at the edge |
| `padding` | `0` | room inside the plot area before the first and after the last value, e.g. `[0, 14]`: points stay 14 px from the left and right edge (the axis and gridlines still run to the edge) |
| `aspectRatio` | `null` | width / height, e.g. `1` for a square plot area |
| `margin` | `0` | space between the plot area (with its axes) and the title / legend |
| `grid.horizontal` | `{axis: "left", major: {show: true}, minor: {show: false}}` | horizontal gridlines, following the ticks of `axis` |
| `grid.vertical` | `{axis: "bottom", major: {show: true}, minor: {show: false}}` | vertical gridlines |
| `stripes` | `false` | alternating row (or column) backgrounds: `true` follows the left axis, or `{axis: "bottom", odd: false}` |
| `fills` | `[]` | coloured zones, see below |
| `lines` | `[]` | reference lines, see below |

**Zones (fills)** colour part of the plot area, behind the data. Positions are data values.

```js
plotArea: {
	fills: [
		{ y0: 0, y1: 50, color: "#dcfce7", label: "Target", labelPosition: "top-right" },
		{ x0: 3, color: "#fee2e2", opacity: 0.5 },                           // from x = 3 to the edge
		{ points: [[1, 10], [4, 80], [4, 10]], color: "#e0e7ff" },           // polygon
		{ shape: "ellipse", cx: 5, cy: 50, rx: 1, ry: 20, color: "#fef9c3" },
		{ d: (s) => `M${s.x(1)},${s.y(0)} L${s.x(6)},${s.y(90)}`, stroke: "#999" }, // free SVG path
		{ y0: 60, color: "#6366f1", shade: { direction: "up" } },            // gradient
	],
}
```

| Option | Meaning |
|---|---|
| `x0`, `x1`, `y0`, `y1` | a rectangle; a missing bound is the edge of the plot area; on a band scale a category |
| `points` | a polygon: `[[x, y], ...]` |
| `shape: "ellipse"`, `cx`, `cy`, `rx`, `ry` | an ellipse |
| `d` | an SVG path, or a function that receives `{x(value), y(value), width, height}` and returns one |
| `color`, `opacity`, `stroke` | colours (without `color` the theme's first [palette](https://www.plotissimo.com/docs/guide.html#palette-from-javascript) colour, faint); with an `image`, `opacity` is the image's (default 1) and `stroke` an outline around the zone |
| `shade` | a gradient: `true`, or `{type: "linear" \| "radial", direction: "up" \| "down" \| "left" \| "right", stops: [[offset, colour, opacity], ...]}`; see below |
| `cornerRadius` | rounded corners of a rectangle |
| `image` | a picture instead of a colour: the URL of a JPG, PNG or SVG (or a `data:` URL), or `{href, alt}`; see below |
| `fit` | with `image`: `"cover"` (default: fills the zone, the edges cut off), `"contain"` (the whole image, space left over) or `"stretch"` |
| `label` | text in the zone, drawn in front of the gridlines |
| `labelPosition` | for a rectangle: `"top-left"` (default), `"top-right"`, `"bottom-left"`, `"bottom-right"` |
| `labelAt` | `[x, y]` in data values: the label's centre (any shape) |
| `labelInset` | pixels from the corner, default 6 |
| `labelClassName`, `className` | extra classes |
| `x`, `y` | other scale keys |

- **Gradient direction.** A zone's `direction` is the way it **fades towards**: with `"up"`, it is full at the bottom
  and faint at the top. A series' `gradient` works the other way round: its direction is the side with the full colour.
- **Images.** The image covers the zone's box and is clipped to its shape; a zone without bounds gets it over the
  whole plot area. A path zone gets the image over the whole plot area, clipped to the path. `alt` is the text for
  [screen readers](https://www.plotissimo.com/docs/guide.html#16-accessibility); without it, the image counts as decoration.

**Reference lines** mark a value, such as a target or a threshold, with a dashed line:

```js
plotArea: { lines: [{ y: 75, label: "Target" }, { x: 6, className: "my-line" }] }
```

`x` gives a vertical line and `y` a horizontal one. `xScale` / `yScale` pick another scale. A line outside the range
of the plot area is left out. To show it anyway, widen the axis with `min` or `max` (see [axes](https://www.plotissimo.com/docs/guide.html#7-axes)).

| Option | Meaning |
|---|---|
| `label` | text shown with the line |
| `labelPosition` | `"inside"` (default: in the plot area, next to the line), or for vertical lines a badge outside the plot area: `"outside-top"` or `"outside-bottom"`. The layout keeps room for badges between the plot area and its axes, so they never cover the data |
| `labelAlign` | a horizontal line's label at the `"right"` end (default) or the `"left"` end |
| `title` | text shown when the pointer is on the line, such as the full date |
| `className` | extra classes; a badge gets `<className>-badge`, e.g. `.pl-today-badge` |

```js
plotArea: { lines: [{ x: "2030-01-01", label: "Target 2030", labelPosition: "outside-top", title: "−55 % CO₂" }] }
```

### Annotations

Use annotations to explain something on the chart, such as a dip or a change of supplier. Each note (chart option
`annotations`) can have a line with an arrowhead to what it is about. That can be a series' value (a line's point, a
bar, a segment of a stack), a place on a line between two points, or any position in data values, such as a reference
line or a zone.

```js
annotations: [
	{ text: "New supplier", target: { series: "Scope 2", x: "2024" } },                 // 40 px right and up from it
	{ text: "Covid dip\n−15 %", target: { series: "CO₂", x: 2020 }, dx: 30, dy: 50 },   // two lines, below right
	{ text: "Target", target: { x: 2023, y: 500 }, x: 2021, y: 450, color: "#e11d48" },   // note at its own place
	{ text: "Preliminary figures", x: "50%", y: "6%", box: false },                       // a free note, no line
]
```

| Option | Default | Meaning |
|---|---|---|
| `text` | | the note; `"\n"` starts a new line |
| `target` | `null` | what the line points at: `{series, x}` for a series' value, or `{x, y}` for a position in data values; see below |
| `x`, `y` | | the note's centre in data values, or a percentage of the plot area (`"50%"`) |
| `dx`, `dy` | automatic | without `x` / `y`: the note's centre in pixels from the target (from a bar's end, or the middle of a stack segment) |
| `placement` | `"auto"` | a note with a `target` and no `x`, `y`, `dx` or `dy` of its own finds its place (see below); `"fixed"`: 40 pixels right and up from the target |
| `line`, `arrow` | `true` | a line to the target, with an arrowhead |
| `box` | `true` | a box behind the text |
| `color` | | colour of the text, the box border, the line and the arrowhead |
| `title` | | text shown on hover |
| `className`, `visible` | | extra classes; `visible: false` hides the note |

**Targets.** In `{series, x}`, `series` is the series' `name` or its place in the list, and `x` an x value or
category. On a point or bar, the arrow ends on its edge. On a pie or donut, it points at the middle of the slice's
outside edge, or with `at: "label"` at the slice's label text (inside or outside), ending on its edge. An x between
two points of a line points at that place on the line. In `{x, y}`, use `xScale` / `yScale` for other scales.

**Automatic placement.** A note with a target and no place of your own finds one around its target. It takes the
place that covers the fewest other notes (with a line that crosses none), then the fewest points and bars, then the
fewest lines. It prefers to stay on the plot area and close to its target, and tries up and to the right first.
Notes with a place of your own stay where you put them, and the others keep clear of them. A note can have several
lines (`"\n"`).

A note stays within the chart. If its target is hidden, such as a series switched off in the legend, the note is
hidden too, unless it has an `x` and `y` of its own. A target outside the plot area gets no line. Classes: `pl-annotation`
(`pl-annotation-<n>`), `pl-annotation-box`, `pl-annotation-text`, `pl-annotation-line`, `pl-annotation-arrow`; the
CSS variable `--pl-annotation-color` sets the colour of all of them.

### Panes

Use panes to show measures with different units over the same x axis, one below the other: a price with its volume,
RSI and MACD below it, or revenue above and the margin in % below, on the same months. Each pane (chart option `panes`)
is a plot below the main plot, with its own value axis, bands and reference lines. A series names its pane with its
option `pane`; a series without one goes in the main plot at the top.

```js
new Plotissimo.CandlestickChart("#acme", {
	scales: { x: { skipGaps: true } },
	axes: { left: { title: "ACME", unit: "€" } },
	panes: [
		{ id: "rsi", size: 0.2, axis: { title: "RSI 14", min: 0, max: 100 },
			bands: [{ from: 30, to: 70 }], lines: [{ y: 30, label: "30" }, { y: 70, label: "70" }] },
		{ id: "macd", size: 0.2, axis: { title: "MACD", format: (v) => v.toFixed(1) } },
	],
	series: [
		{ name: "ACME", volume: true, data: prices },                                      // the volume pane right below
		{ type: "line", name: "20-day average", points: false, data: average },            // in the main plot
		{ type: "line", name: "RSI", pane: "rsi", points: false, data: rsi },
		{ type: "bar", name: "Histogram", pane: "macd", barWidth: "auto", data: histogram },
		{ type: "line", name: "MACD", pane: "macd", points: false, data: macd },
	],
});
```

| Option | Default | Meaning |
|---|---|---|
| `id` | | the name a series gives in its option `pane` (required; `"main"` is the main plot) |
| `size` | `0.2` | the pane's share of the plot height, `0.05` to `0.6`; the main plot keeps the rest. Shares that add up past `0.75` are scaled down together, so the main plot keeps at least a quarter |
| `axis` | | the pane's value axis, with the [axis options](https://www.plotissimo.com/docs/guide.html#7-axes) and `position` and `format`; see below |
| `bands` | `[]` | zones across the pane: `[{from, to, label, labelPosition, color, opacity, className}]` (a missing `from` or `to` is the pane's edge); class `pl-pane-band` |
| `lines` | `[]` | reference lines, as in the plot area (`{y: 70, label: "70"}`; a line at an `x` runs down the pane); their labels stay inside the pane |
| `grid` | `true` | `false`: no horizontal gridlines in the pane (the vertical ones follow the plot area's `grid`) |
| `padding` | `0` | room inside the pane's top and bottom, in pixels |
| `label` | the axis title, else the `id` | the pane's name for screen readers |
| `className` | | extra classes on the pane's group |
| `visible` | `true` | `false`: the pane and its series are left out |
| `compare` | `null` | `"percent"` or `"value"`: the pane's series as their change from their first point in view, see [compare mode](https://www.plotissimo.com/docs/guide.html#compare-mode) |

- **The pane's axis** takes the axis options `title`, `unit`, `min`, `max`, `step`, `includeZero`, `type`, `ticks`,
  `labels` and `visible`. `position` is `"left"` or `"right"`; the default is the side of the chart's value axis.
  `format` is short for `labels.format`. The axis looks like the chart's axis on that side, and its range follows the
  pane's data.
- **Layout.** The panes follow the main plot top to bottom in the order given, 8 pixels apart, as wide as the main
  plot. The x axis is drawn once, below the last pane; each pane has its own gridlines, background and border, as the
  plot area has. The value axes on one side are as wide as the widest of them, so the plots stay aligned.
- **Too short.** A pane needs at least 30 pixels and the main plot 60: on a chart too short for all of them, the last
  panes are left out (with their series and their legend items), and a console warning names them. Make the chart taller, or give fewer
  panes on small screens.
- **Zoom and pan.** Zooming, panning, the slider, pinching and [linked charts](https://www.plotissimo.com/docs/guide.html#zoom-and-pan) move the x axis of every
  pane; each pane's value axis follows the values in view, as the main plot's does, unless it has a fixed `min` or
  `max` (an RSI stays 0 to 100). A selection can start in any pane. The slider shows the series of the main plot.
- **Zoom along y** (`zoom: "y"` or `"xy"`) zooms the plot under the pointer. A drag, the wheel or a pinch in a pane
  zooms that pane's value axis (with `"xy"` also x), and in the main plot the price. Each keeps its own range, also
  when x is zoomed afterwards. `chart.zoomTo({panes: {rsi: [20, 80]}})` zooms a pane from code (`null` zooms it out);
  `chart.zoomRange()` and the `zoom` [event](https://www.plotissimo.com/docs/guide.html#13-events) give `panes: {rsi: [20, 80]}` while one is zoomed. The keys (+, -,
  Shift + arrows) zoom and pan the main plot; reset (<kbd>0</kbd>, the button, `resetZoom()`) resets every plot.
  The volume pane does not zoom along y (its bars always start at 0).
- **Tooltip.** The [crosshair](https://www.plotissimo.com/docs/guide.html#tooltips) (`tooltip.crosshair`) runs down every pane and shows the value of the pane under the
  pointer. The tooltip shows every series at that x, whatever its pane, with its marks in its own pane.
- **Labels, notes and live data.** Data labels in a pane keep clear of each other as in the main plot (chart option
  `labelAvoidance`), each pane on its own and inside it. A [note](https://www.plotissimo.com/docs/guide.html#annotations) pointing at a series in a pane stays
  in that pane, keeps clear of the other notes and of the pane's points and lines. With [live data](https://www.plotissimo.com/docs/guide.html#live-data) the
  series and labels of every pane, and the volume bars, glide with the main plot.
- **The volume pane** of a candlestick chart (series option `volume`) is a pane with the id `"volume"`, right below the
  prices. An entry `{id: "volume", size, axis: {title, position, visible, format}}` in `panes` puts it in that place, with that
  share and title (e.g. `"Volumen"`); it holds the volume bars only.
- **Accessibility.** The description names each pane with what it holds ("RSI 14 pane below: RSI: 120 values, from 21
  to 78"), the data tables name the pane in their caption and the pane's axis title for the values, and the keyboard
  reaches the parts of every pane in order.
- Classes: `pl-pane`, `pl-pane-<id>` (with `pl-plot-area`) on a pane's group, `pl-axis-pane`, `pl-axis-pane-<id>` on
  its axis.
