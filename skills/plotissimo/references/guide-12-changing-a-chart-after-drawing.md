<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 12) -->

## 12. Changing a chart after drawing

To change a chart after it is drawn, such as new data or another title, call one of these methods on the chart
object that `new Plotissimo.Chart(…)` returned. There is an example below the table.

| Method | Does |
|---|---|
| `chart.update(options)` | change chart, title, legend, axes, plot area or scale options and redraw |
| `chart.addSeries(config)` | add a series (returns it) and redraw |
| `chart.removeSeries(series)` | remove a series and redraw |
| `chart.series[i].set(options)` then `chart.draw()` | change a series, e.g. new `data` |
| `chart.append(points)` / `chart.append(series, points)` | live data: add a point (or a list of points) to the first series, or to a series by name or index, without passing its data again; see [Live data](https://www.plotissimo.com/docs/guide.html#live-data) |
| `chart.pause()` / `chart.resume()` / `chart.paused` | pause a live chart and resume it. Data that arrived during the pause is drawn when it resumes. |
| `chart.series[i].show()` / `.hide()` / `.toggle()` | show or hide a series |
| `chart.show(name)` / `hide(name)` / `toggle(name)` / `setVisible(name, visible)` | show or hide `"title"`, `"legend"`, `"axis.left"` (or `"left"`), `"axis.bottom"`, ... |
| `chart.element(name)` | the element object, e.g. `chart.element("legend").set({position: "bottom"})` then `chart.draw()` |
| `chart.setTheme(name)` | switch the [theme](https://www.plotissimo.com/docs/guide.html#15-themes-and-styling) |
| `chart.setPalette(colors)` | set the series colours (an array or a [named palette](https://www.plotissimo.com/docs/guide.html#palette-from-javascript): `"colorblind"`, `"blue"`, `"blue-dark"`), or `null` for the theme's palette again |
| `chart.setBrand(brand)` | [auto format](https://www.plotissimo.com/docs/guide.html#auto-format): `"auto"` (reads the page again), a brand, or `null` for the theme alone |
| `chart.brand()` | the brand the chart is drawn with (with `"auto"`: what was read from the page), or `null` |
| `chart.setSize(width, height)` | change the size / proportions |
| `chart.draw()` | lay out and draw again |
| `chart.destroy()` | remove the chart and its event listeners |
| `gantt.setToday(today)` | Gantt chart only: move or hide the today line |
| `gauge.setValue(value, index)` | gauge chart only: change a gauge's value |
| `chart.openPopup(content, {pageX, pageY})` / `chart.closePopup()` | open or close a [popup](https://www.plotissimo.com/docs/guide.html#14-popups) yourself |
| `chart.describe()` / `chart.dataTable()` | the description screen readers read / the data as tables, see [accessibility](https://www.plotissimo.com/docs/guide.html#16-accessibility) |
| `chart.download(options)` / `toPNG(options)` / `toSVG(options)` / `copy(options)` | save, export or copy the chart, see [export](https://www.plotissimo.com/docs/guide.html#17-export-png-and-svg) |

### Animations

Animations help readers follow what changes. On the first draw, bars grow, lines are drawn from start to end,
points and pies pop in, and areas and tiles fade in. Labels follow when the parts are nearly in place. After a change
(new data, a series hidden in the legend, `update()`), existing parts move from their old place to their new one,
and new parts fade in.

```js
new Plotissimo.BarChart("#c", { animation: false, ... });                       // none
new Plotissimo.BarChart("#c", { animation: { duration: 400, update: false }, ... });   // only the entrance, faster
chart.finishAnimations();                                                         // end a running animation at once
```

There are no animations when the operating system asks for less motion (`prefers-reduced-motion`), or when a chart
only changes size, as with a resized window or `setSize`. `toSVG()`, `toPNG()` and `download()` finish a running animation
first, so an export right after creating a chart shows the finished chart. For charts that are only exported, such
as images for a report, set `animation: false` to skip the animation altogether.

To give a chart new data and change its title and unit (see the table at the start of this section):

```js
chart.series[0].set({ data: newData });
chart.draw();
chart.update({ title: { text: "Energy use 2027" }, axes: { left: { unit: "GWh" } } });
```

### Live data

For sensor readings, prices or anything else that keeps arriving, call `chart.append()` with each new point. Set a
**window** (for example the last 5 minutes) and the chart scrolls: the axis keeps its length and old points drop off
the left edge. One point before the window stays, so a line enters at the left edge.

| `scales.x.window` | Keeps |
|---|---|
| `"5 minutes"`, `"30 s"`, `"2 hours"`, `"1 day"` | a time span (a time axis) |
| `100` | the last 100 points (also on a category axis, e.g. bars per minute) |
| `{span: 60}` | a span in x units (a number axis) |

- Many appends are drawn **once per animation frame**, without the update animation. The plot **glides** from its old
  place to its new one, or steps if the system is set to reduce motion.
- The chart **holds still** while the pointer is on it or a popup is open, so the value under the pointer stays put.
  Data that arrive meanwhile are drawn when the pointer leaves. `chart.pause()` / `chart.resume()` do the same from code.
- **Gaps.** When no data arrive for a while, the line joins the last point before the pause to the first after it. To
  break the line there instead, set the line option `maxGap`, such as `maxGap: "5 seconds"`.
- The **y axis** follows the visible values. It widens at once and narrows only when the values use less than 70%
  of its range, so it does not jump at every point. A fixed `min` / `max` keeps it fixed, and
  `scales.y.follow: false` turns the following off.
- Screen readers are not told every new point; the chart's description gives the last value and the window ("Live:
  last value 42 (Power); 5 minutes shown.").
- **[Calculated series](https://www.plotissimo.com/docs/guide.html#calculated-series)**, such as a moving average or an RSI, need more points than the window
  shows. A series that others are calculated from keeps the points that have left the window, out of sight and up to
  `live.keep` of them, and the calculation runs over those and the window. A 200-point average on a window of 150 points has a value on every
  point. The chart shows only the window.

**Zoomed in** ([zoom and pan](https://www.plotissimo.com/docs/guide.html#zoom-and-pan)). A view that reaches the newest point moves on with the new points and
keeps its width, so the last 50 candles stay the last 50. A view zoomed into the past stays where it is, until its
points leave the window. The move sends no `zoom` event, because the data moved, not the view. Zoom option
`followLatest: false` keeps every view where it is.

The chart option `live` controls the live behaviour. `{indicator: true}` shows a "● Live" or "Paused" badge at the
top right of the plot area. `pauseOnHover: false` keeps the chart moving under the pointer, and `glide: false` makes
it step instead of glide. Without a window, `maxPoints` (default 100,000) limits how many points are kept. `keep`
(default 1,000) limits the points kept out of sight for calculated series. With `keep: 0`, the calculation uses only
the points in the window.

```js
const chart = new Plotissimo.LineChart("#power", { live: { indicator: true },
	scales: { x: { type: "time", window: "5 minutes" } }, series: [{ name: "Power", data: [] }] });

setInterval(() => chart.append([new Date(), readSensor()]), 1000);                 // a timer
socket.addEventListener("message", (e) => chart.append(JSON.parse(e.data)));       // a WebSocket: [time, value]
new EventSource("/power").onmessage = (e) => chart.append("Power", JSON.parse(e.data)); // Server-Sent Events
```

Give a point as in the series' data (`[x, y]`, `{x, y}` or a number), or several points as an array. Line, area and
bar charts and sparklines can show live data. A live [sparkline](https://www.plotissimo.com/docs/guide.html#sparkline) suits a KPI tile.

### Large data sets

Charts stay quick with far more points than they have pixels. A line or area with 100,000 points is on screen in
about 40 ms, and a scatter plot with 100,000 points in about 55 ms. A million points on a line take about 0.4 s, most
of it reading the data (measured in Chromium on a recent Mac). Plotissimo stays SVG, so it draws less instead of
drawing faster:

- **A line or area** with more points than twice the plot width is thinned per pixel column: of each column it draws
  the first, last, lowest and highest point. The line looks the same, and no peak is lost, not even a spike of a single
  sample. The series option `thinning` controls this: `"auto"` (the default), `"minmax"` to always thin, or `false` to
  draw every point.
- **Markers**: above `maxMarkers` points (default 2,000), a series gets no marker per point, and a line shows only its
  line. To mark some points anyway, use `points: "last"` or one of the other choices of `points`; they still mark
  their points.
- **A scatter plot** (points without a line) above `maxMarkers` is one path of dots, one dot per occupied pixel. The
  [tooltip](https://www.plotissimo.com/docs/guide.html#tooltips) still finds the nearest point.
- **Zoom** ([zoom and pan](https://www.plotissimo.com/docs/guide.html#zoom-and-pan)): zoomed in, the visible part is thinned again, so the detail comes back.
- **Live data** (`chart.append`) is thinned the same way.
- **Screen readers**: the description says how many values there are and their range; the data table
  (`accessibility.table`) of more than 500 points summarises them in 50 groups (per group its range, how many points,
  the lowest, mean and highest value).

```js
new Plotissimo.LineChart("#power", {
	zoom: true,                                            // drag across the plot for the detail
	series: [{ name: "Sensor", points: false, data: readings }],   // 100,000 [time, kW] pairs
});
```

`examples/large-data.html` draws lines, areas and scatter plots with up to a million points and shows the time.

### Zoom and pan

To let readers look closely at part of the data, set the chart option `zoom`. It works on charts with axes: line,
area, bar, scatter, bubble, histogram, box plot, bullet, dumbbell, Gantt, heat map, limit diagram, Marimekko, Pareto,
pyramid and waterfall. Charts without axes (pie, gauge, radar, Sankey, sunburst, treemap, funnel, score card,
sparkline, slope) ignore it. `"x"` and `"y"` mean the chart's x and y [scales](https://www.plotissimo.com/docs/guide.html#8-scales). On horizontal bars the categories run
along y, so `zoom: "y"` zooms them.

| Do | To |
|---|---|
| drag across the plot area | zoom into the range you drag over (with `"xy"`: a rectangle) |
| Ctrl or ⌘ + mouse wheel, or pinch a trackpad | zoom in or out around the pointer (a plain wheel scrolls the page) |
| Shift + drag | move the view, when zoomed in |
| <kbd>+</kbd> / <kbd>-</kbd> on the focused chart | zoom in or out around the middle |
| Shift + arrow keys | move the view |
| <kbd>0</kbd>, or the "Reset zoom" button in the plot area's corner | the whole data again |
| touch: pinch with two fingers | zoom in or out; what lies under the fingers stays under them |
| touch: move two fingers, or one finger when zoomed in | move the view (one finger on a chart that is not zoomed selects, like the mouse) |

```js
const chart = new Plotissimo.LineChart("#energy", { zoom: true, series: [{ data: days }] });
chart.zoomTo({ x: [new Date("2026-03-01"), new Date("2026-03-31")] });   // also without the option
chart.zoomRange();                // {x: [Date, Date], y: null}; null for an axis that is not zoomed
chart.resetZoom();
chart.on("zoom", ({ x, y }) => console.log(x, y));                        // after every zoom and pan
```

| Setting | Default | Description |
|---|---|---|
| `axis` | `"x"` | `"x"`, `"y"` or `"xy"`; `zoom: "xy"` is short for `{axis: "xy"}`, `zoom: true` for `{axis: "x"}`. Along y the plot under the pointer zooms: the main plot or a [pane](https://www.plotissimo.com/docs/guide.html#panes) |
| `wheel` | `"ctrl"` | zoom with the wheel while Ctrl or ⌘ is held (and by pinching); `true`: the plain wheel too (the page then does not scroll over the chart); `false`: not at all |
| `drag` | `true` | `false`: no selecting and no panning with the pointer |
| `keyboard` | `true` | `false`: no zoom keys |
| `resetButton` | `true` | `false`: no button; reset from your own control with `chart.resetZoom()` |
| `buttons` | `false` | `true`: zoom in and zoom out buttons in the plot area's top right corner, and buttons to move the view while zoomed in, so zooming and panning work with a single click or tap, without dragging or pinching (WCAG 2.5.1 and 2.5.7). Off by default, because they change how the chart looks |
| `touch` | `true` | pinch and pan with the fingers; the page still scrolls across the zoom axis (see below). `false`: touch is left to the browser |
| `followY` | `true` | zoomed along x only: each value axis without a fixed `min` or `max` fits the values in view (see below); `false`: the whole range stays |
| `followLatest` | `true` | [live data](https://www.plotissimo.com/docs/guide.html#live-data): a view zoomed in up to the newest point slides along as points arrive (see below). `false`: every view stays |
| `slider` | `false` | `true` or `{height}` (default `40`): a range slider below the chart (x zoom only, see below) |
| `link` | none | a name: charts with the same `link` follow each other's x range, as on a dashboard of charts over the same period (see below) |

- **Touch.** When the chart zooms along x only, moving a finger up or down still scrolls the page. With `"xy"`, the chart takes every touch.
- **`followY`** fits the range, rounded to whole steps, so part of a long series fills the height. Bars keep 0;
  stacked series keep the whole range.
- **`followLatest`.** A view whose right edge is at the end of the data (or of the [future room](https://www.plotissimo.com/docs/guide.html#8-scales)) slides
  along and keeps its width, as on a trading platform. A view into the past stays put.
- **Slider.** As wide as the plot area, it shows every series as a thin line over the whole x range, with the visible
  part as a window. Drag a handle to move that end, drag the window to move the range, or click beside it to jump.
- **`link`.** Zoom, pan, the slider, the keys and the reset button move linked charts together. Each chart clips the
  range to its own data; on category axes the range goes by category name.

A zoomed axis shows exactly the range, with new ticks: a time axis goes from months to days, for example. What lies
outside is clipped, data labels too, and the tooltip stops only at what is in view. A category axis (bars) zooms by
whole categories: `zoomTo({x: ["Mar", "Jun"]})`. The range cannot go beyond the data, and a range that covers all of it
counts as not zoomed. New data (`update`, `append`) keep the zoom. An [export](https://www.plotissimo.com/docs/guide.html#17-export-png-and-svg) shows the zoomed view
without the button. Screen readers find the range in the chart's description ("Zoomed in: x from 1 Mar 2026 to
31 Mar 2026."). With zoom along x only, the y axis keeps the whole data's range, so the view does not jump.
