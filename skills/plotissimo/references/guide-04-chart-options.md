<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 4) -->

## 4. Chart options

| Option | Default | Meaning |
|---|---|---|
| `width`, `height` | `640`, `400` | the size in pixels (the SVG's `viewBox`); with `responsive: true`, the proportions. For `height: "auto"`, see [chart sizes](https://www.plotissimo.com/docs/guide.html#chart-sizes) |
| `responsive` | `true` | `true`: fill the container's width and keep the proportions; `"fill"`: fill its width and height; `false`: a fixed size. See [chart sizes](https://www.plotissimo.com/docs/guide.html#chart-sizes) |
| `padding` | `8` | the space between the edge of the chart and its contents ([spacing value](https://www.plotissimo.com/docs/guide.html#18-spacing-values)) |
| `theme` | `"default"` | `"auto"` (the look of your page, see [auto format](https://www.plotissimo.com/docs/guide.html#auto-format)), `"default"`, `"dark"`, `"minimal"`, `"blue"`, `"blue-dark"`, `"terminal"`, `"terminal-amber"`, `"high-contrast"`, `"high-contrast-dark"` or your own ([themes](https://www.plotissimo.com/docs/guide.html#15-themes-and-styling)) |
| `effects` | `null` | `"elevated"` (soft shadows, a lift on hover), `"glow"` (a glow in each element's colour), or both as an array; see [effects](https://www.plotissimo.com/docs/guide.html#effects-and-gradients). With `theme: "auto"` the default is `"elevated"`; `[]` turns it off |
| `tooltip` | `true` | a small box beside the pointer with the values under it; `false` turns it off. See [tooltips](https://www.plotissimo.com/docs/guide.html#tooltips) |
| `live` | `null` | live data (`chart.append`): `{indicator, pauseOnHover, glide, maxPoints, keep}`, see [Live data](https://www.plotissimo.com/docs/guide.html#live-data) |
| `zoom` | `false` | zoom and pan with the pointer, wheel and keys: `true` (along x), `"x"`, `"y"`, `"xy"` or `{axis, wheel, drag, keyboard, touch, resetButton, buttons, followY, followLatest, slider, link}`, see [Zoom and pan](https://www.plotissimo.com/docs/guide.html#zoom-and-pan) |
| `labelAvoidance` | `true` | data labels that would cover each other: `true` moves them, `"hide"` hides them, `false` leaves them. See [label avoidance](https://www.plotissimo.com/docs/guide.html#label-avoidance) |
| `annotations` | `[]` | free notes on the chart, each optionally with a line and arrow to a data point, a bar or a place in data values, see [annotations](https://www.plotissimo.com/docs/guide.html#annotations) |
| `palette` | `null` | the series colours of this chart, e.g. `["#172554", "#f59e0b"]`, or a named palette (`"colorblind"`, `"blue"`, `"blue-dark"`), instead of the theme's ([palette](https://www.plotissimo.com/docs/guide.html#palette-from-javascript)) |
| `brand` | `null` | auto format: `"auto"` draws the chart in the look of the page around it; `{colors, font, background, text, …}` in a look you describe; `{auto: true, …}` both ([auto format](https://www.plotissimo.com/docs/guide.html#auto-format)) |
| `className` | `""` | extra class names on the `<svg>` |
| `background` | `true` | draw the chart background (`false`: transparent) |
| `seriesType` | `"line"` | the type of a series without `type` |
| `seriesDefaults` | `{}` | per series type, the options its series start from, e.g. `{line: {lineWidth: 1}, bar: {cornerRadius: 2}}`; a series' own options take precedence |
| `rowHeight` | `null` | pixels per row when the y axis has categories (Gantt, bullet charts): the chart's height follows the number of rows; `null` keeps `height` |
| `estimateFontSize` | `12` | only used to estimate text sizes when there is no browser (tests, [a server](https://www.plotissimo.com/docs/guide.html#on-a-server-node)); text on screen is styled in CSS ([fonts](https://www.plotissimo.com/docs/guide.html#15-themes-and-styling)). |
| `title` | `{}` | [title options](https://www.plotissimo.com/docs/guide.html#5-title) |
| `legend` | `{}` | [legend options](https://www.plotissimo.com/docs/guide.html#6-legend) |
| `axes` | bottom and left on | [axis options](https://www.plotissimo.com/docs/guide.html#7-axes) per position: `bottom`, `left`, `top`, `right` |
| `scales` | `x` and `y` linear | [scale options](https://www.plotissimo.com/docs/guide.html#8-scales) per scale key |
| `plotArea` | `{}` | [plot area options](https://www.plotissimo.com/docs/guide.html#9-plot-area-grid-zones-and-reference-lines) |
| `series` | `[]` | the [series](https://www.plotissimo.com/docs/guide.html#10-series) |
| `popup` | `null` | a function that gives the content of an HTML popup when someone clicks a bar, point or other part, see [popups](https://www.plotissimo.com/docs/guide.html#14-popups) |
| `animation` | `true` | bars, lines and other parts grow or fade in on the first draw and move to their new place after a change; `false`, or `{enter, update, duration}`, see [animations](https://www.plotissimo.com/docs/guide.html#animations) |
| `accessibility` | `{label: null, description: "auto", table: false, contrast: "auto", targets: false}` | the name and description screen readers read, the data as hidden tables, high contrast and target size, see [accessibility](https://www.plotissimo.com/docs/guide.html#16-accessibility) |
| `draw` | `true` | draw at once; `false`: call `chart.draw()` yourself |

### Tooltips

Plotissimo's tooltip appears beside the pointer at once. The browser's own tooltip, by contrast, takes a second and
never shows on touch screens. To turn the tooltip off, set `tooltip: false`.

In line and bar charts, the tooltip shows the values at the nearest x (each line's point and each bar), marked with a
dot or an outline. When the chart has the keyboard focus, the arrow keys move it. In other charts, such as pies and
Gantt charts, it shows the text of the slice, task or other part under the pointer or with the keyboard focus. Screen
readers use that text as the part's name if it has no other.

To change the tooltip, set `tooltip` to an object:

- `{format: ({x, items}) => text, className}`: your own text, and an extra class to style the tooltip. Each item is
  `{series, value, datum, text}`.
- `{mode: "point"}`: only the point under the pointer, not every value at its x (the default in a `ScatterChart`).
- `{crosshair: true}`: dashed lines through the pointer, each with its value on its axis, as in price charts. The
  vertical line is at the tooltip's x (in a scatter plot, at the pointer). `{crosshair: {x, y, labels}}` leaves out a
  line or the values.

A part that is not tied to one x, such as a row of a volume profile, can carry its own text in the attribute
`data-pl-tip`. Separate lines with `\n`. The first of several lines is bold. Over that part, or with the focus on it,
the tooltip shows this text instead of the values at the nearest x.

### Label avoidance

`labelAvoidance` handles data labels that would cover each other, whether they are shown all the time or opened by a
click.

- `true` moves a label to a free spot. A point's label (line and scatter series) first tries the places around its
  point: right, below, above, left, then the corners, sliding back in near the edge of the plot. Failing that, it
  moves a step further out, with a thin line back to its point that crosses no other point. Other labels move a row
  up or down. A label never covers another point's marker, so it cannot be mistaken for that point's value. Without a
  free spot, the label is hidden, and its value stays in the [tooltip](https://www.plotissimo.com/docs/guide.html#tooltips). To show every label, even where
  labels overlap, set `labelAvoidance: false`. A larger chart also gives labels more room. Stack totals
  (`stackTotals`) take part as well. A total that would cover another is hidden instead of moved, so the totals that
  remain stay right above their stacks.
- `"hide"` hides an overlapping label without moving it.
- `false` leaves the labels where the series puts them.

Labels inside bars and rotated labels are always placed by their series.

### Your own defaults

To use the same options on every chart, or on every chart of one type, set them once with `setDefaults` before the
charts are made. Options set on a chart itself always take precedence. Each call to `setDefaults` adds to the
previous ones. Pass `null` to clear them. To make a chart class with defaults of its own instead, such as a
`CompanyBarChart` in your house style, see [building blocks](https://www.plotissimo.com/docs/guide.html#20-building-blocks).

```js
Plotissimo.setDefaults({ theme: "blue", effects: ["elevated"] });          // every chart
Plotissimo.setDefaults("sparkline", { height: 24, tooltip: false });      // every sparkline
Plotissimo.SparklineChart.setDefaults({ height: 24 });                     // the same, by class
Plotissimo.setDefaults("sparkline", null);                                 // clear them
```

The types you can pass to `setDefaults`: `"line"`, `"bar"`, `"pie"` (or `"donut"`), `"sparkline"`, `"gauge"`, `"bullet"`, `"bubble"`, `"radar"`,
`"slope"`, `"heatmap"`, `"sunburst"`, `"treemap"`, `"waterfall"`, `"limit"`, `"sankey"`, `"histogram"`, `"pyramid"`, `"iceberg"`,
`"boxplot"`, `"funnel"`, `"scorecard"`, `"gantt"`, `"scatter"`, `"dumbbell"`, `"marimekko"`, `"pareto"`, `"contour"`,
`"surface"`, `"candlestick"`, `"ohlc"`.

### Chart sizes

| `responsive` | The chart is | Use it for |
|---|---|---|
| `true` (default) | as wide as its container, with the proportions of `width` / `height`; the whole drawing scales, text too | charts in a text column, reports |
| `"fill"` | exactly its container's width and height; text keeps its size, and the chart lays itself out again when the container changes size | dashboards and tiles: every chart in a grid row as high as the row |
| `false` | exactly `width` × `height` pixels | sparklines in table cells, images |

With `"fill"`, CSS decides the size. Give the container a height: `grid-auto-rows: 340px` on a grid, a `height`, an
`aspect-ratio` or flexbox. The chart is positioned absolutely, so it never makes its container larger. A container
without a height of its own gets the `height` option as its `min-height`. A `ResizeObserver` redraws the chart when
the container changes size. Charts whose rows decide their height (`rowHeight`, Gantt and bullet charts) only take
the container's width.

For example, a dashboard of three tiles per row, each chart as high as its row:

```css
.dashboard { display: grid; grid-template-columns: repeat(3, 1fr); grid-auto-rows: 340px; gap: 16px; }
```

```js
new Plotissimo.BarChart(".dashboard .tile-1", { responsive: "fill", series: [...] });
```

**Automatic height.** With `height: "auto"`, pie and donut charts take the height their shape needs at their width,
with room for a legend beside them. A half donut is about half as high.

The main elements (title, legend, axes) also take these general options:

| Option | Default | Meaning |
|---|---|---|
| `visible` | `true` | show the element |
| `padding`, `margin` | element-specific | space inside and outside the element ([spacing value](https://www.plotissimo.com/docs/guide.html#18-spacing-values)) |
| `width`, `height` | `"auto"` | a fixed size in pixels instead of the measured size |
| `background` | `false` | draw a background rectangle (class `pl-bg`, style it in CSS) |
| `className` | `""` | extra class names on the element's group |
