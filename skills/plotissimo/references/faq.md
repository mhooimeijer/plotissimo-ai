<!-- From https://www.plotissimo.com/docs/faq.html (FAQ) -->

# Plotissimo FAQ

Short answers to "how do I …?" questions, with code you can paste. The [user guide](https://www.plotissimo.com/docs/guide.html) describes every
option in full.

## Points and labels

### How do I give each point its own label?

Give the points as objects with a `label`, and set `labels: "always"` on the series to show the labels. With the
default, `"click"`, a label only shows when its point is clicked. A point without a `label` shows none.

```js
series: [{ name: "Scope 1", labels: "always", data: [
	{ x: 2019, y: 820, label: "Base year" },
	{ x: 2020, y: 760, label: "Covid dip" },
	{ x: 2021, y: 700 },
] }]
```

### How do I give one point its own colour or marker?

Set `color`, `marker`, `markerSize`, `markerFill` or `markerFillColor` on that point. They change the marker only,
and the line keeps the colour of its series.

```js
{ x: 2023, y: 610, label: "Target met", color: "#e11d48", marker: "triangle", markerSize: 12, markerFill: true }
```

The available markers are `"circle"`, `"square"`, `"triangle"`, `"star"`, `"x"` and `"+"`. When points have markers
or colours of their own, the legend shows only the series' line. To show the series' marker in the legend anyway, set
`legendMarker: true` on the series.

### How do I change the colour of one point's label?

Set `labelColor` on the point, or `labelClassName` to style it with your own CSS. This works for the labels of line,
bubble, bar and bullet charts.

```js
{ x: 2023, y: 610, label: "Target met", labelColor: "#e11d48" }
{ x: 2023, y: 610, label: "Target met", labelClassName: "highlight" }
```

```css
.plotissimo .highlight { fill: #e11d48; font-weight: 600; }
```

### A label runs over the line. Can I move it?

Line labels go above or below their point, on the side away from the line. To choose the side yourself, set
`labelPosition` on the series or on one point to `"above"`, `"below"`, `"left"` or `"right"`. The default is
`"auto"`.

```js
{ x: 2021, y: 700, label: "Heat pump", labelPosition: "right" }
```

### The first and last points touch the edge of the chart. Can they move inward?

Give the plot area some padding. The points then stay that far from the edge, while the axis and the gridlines
still run all the way to it.

```js
plotArea: { padding: [0, 14] }   // 14 px left and right
```

## Lines

### Can a line change colour part of the way, such as from actual to forecast?

Not within one series, because a series' line has one colour and one dash style. Use two series that share the
point where they meet:

```js
series: [
	{ name: "Actual", data: [[2019, 820], [2020, 760], [2021, 700]] },
	{ name: "Forecast", lineStyle: "--", color: "#e11d48", data: [[2021, 700], [2022, 650], [2023, 610]] },
]
```

### How do I give a line chart a glow, a shadow or a gradient?

Use the chart option `effects`. `"elevated"` adds soft shadows and lifts the lines a little. `"glow"` gives each
line a glow in its own colour and is made for the dark theme. You can use either effect or both. A gradient under a
line also needs `area: true` on the series.

```js
const chart = new Plotissimo.LineChart("#chart", {
	theme: "dark",
	effects: ["elevated", "glow"],
	series: [{ name: "Scope 2", area: true, gradient: "strong", data: [[2019, 410], [2023, 210]] }],
});
chart.setEffects(["glow"]);   // or change them later
```

The `gradient` option takes `true`, `"subtle"`, `"strong"` or your own `{ direction, stops }`. Effects are CSS, so
you can also write your own, for example a thicker glow on one series:

```css
.plotissimo .scope-1 .pl-line { filter: drop-shadow(0 0 8px var(--pl-c)); }   /* --pl-c: the series colour */
```

## Animation

### How do I turn the animation off, or make it shorter?

```js
new Plotissimo.BarChart("#chart", { animation: false, series: [...] });                     // none
new Plotissimo.BarChart("#chart", { animation: { duration: 400, update: false }, ... });   // only the entrance, faster
chart.update({ animation: false });                                                         // later
```

`enter` is the entrance when the chart is first drawn. `update` is the movement after a change, such as new data or
a hidden series. Charts never animate when the visitor's system asks for less motion, and an export always shows the
finished chart.

## Themes and colours

### How do I use another theme, or make my own?

Plotissimo has these built-in themes:

| Theme | Look |
|---|---|
| `default` | the standard light theme |
| `dark` | the standard dark theme |
| `minimal` | no plot-area background or border, and a very light grid |
| `blue` | shades of one blue on a light background |
| `blue-dark` | light blues on deep navy |
| `terminal` | glowing green on black, like an old CRT screen |
| `terminal-amber` | the same in amber |
| `high-contrast` | black on white, for readers with low vision |
| `high-contrast-dark` | white on black, for readers with low vision |

```js
new Plotissimo.LineChart("#chart", { theme: "dark", series: [...] });
chart.setTheme("minimal");   // switch while the page is open
```

Your own theme is a set of CSS variables on `.plotissimo.pl-theme-<name>`. Define only the variables that differ
from the default theme.

```css
.plotissimo.pl-theme-corporate {
	--pl-font: "Inter", sans-serif;
	--pl-bg: #ffffff;
	--pl-plot-bg: #f5f7fb;
	--pl-color-0: #172554;   /* first series */
	--pl-color-1: #f59e0b;   /* second series */
}
```

```js
chart.setTheme("corporate");
```

The guide lists all the variables in [Themes and styling](https://www.plotissimo.com/docs/guide.html#15-themes-and-styling).

### How do I change only the series colours?

Use the `palette` option, or `color` on one series. The built-in palettes are `"colorblind"`, `"blue"` for light
backgrounds and `"blue-dark"` for dark backgrounds. A palette changes only the series colours. The theme still sets
the background, the text and the gridlines.

```js
palette: ["#172554", "#f59e0b", "#10b981"]
chart.setPalette("colorblind");
chart.setPalette(null);   // the theme's colours again
```

### Can the chart follow the visitor's light or dark mode?

Yes, with `theme: "auto"`: the chart takes the look of your page, and reads it again when the page switches between
light and dark (the visitor's system setting, or a class such as `dark` or an attribute such as `data-theme` on
`<html>` or `<body>`). See [Auto format](https://www.plotissimo.com/docs/guide.html#auto-format).

With one of Plotissimo's own themes, choose the theme from the visitor's colour scheme yourself:

```js
const dark = window.matchMedia("(prefers-color-scheme: dark)");
chart.setTheme(dark.matches ? "dark" : "default");
dark.addEventListener("change", (e) => chart.setTheme(e.matches ? "dark" : "default"));
```

## Bars

### Can bars have rounded corners?

Set `cornerRadius` to the radius in pixels. By default only the end that shows the value is rounded: the top of a
column or the outer end of a bar. In a stack, only the outermost segment is rounded. This keeps the bars standing
square on the baseline. To round all four corners, add `corners: "all"`.

```js
series: [{ name: "Recycled", cornerRadius: 6, data: [["Q1", 12], ["Q2", 15]] }]
seriesDefaults: { bar: { cornerRadius: 6 } }   // for every bar series of the chart
```

### How do I make horizontal bars, or bars that start at the top or the right?

```js
new Plotissimo.BarChart("#chart", { orientation: "horizontal", series: [{ data: [["Q1", 12], ["Q2", 15]] }] });
new Plotissimo.BarChart("#chart", { from: "top", ... });                               // columns hanging down
new Plotissimo.BarChart("#chart", { orientation: "horizontal", from: "right", ... });  // bars from the right
chart.update({ orientation: "horizontal" });                                            // turn it later
```

The data stays `[category, value]` in every direction.

### How do I give the data of a stacked bar chart?

Give one series for each part of the stack. Each series has the same `stack` name and its values as
`[category, value]`. The first series is the bottom of the stack. If a series has no value for a category, it adds
nothing to that stack.

```js
new Plotissimo.BarChart("#chart", {
	stackTotals: true,   // the total above each stack
	series: [
		{ name: "Scope 1", stack: "emissions", labels: true, data: [["2025", 540], ["2026", 510]] },
		{ name: "Scope 2", stack: "emissions", labels: true, data: [["2025", 160], ["2026", 120]] },
	],
});
```

Series with another `stack` name, such as `stack: "target"`, form a second stack next to the first. Series without
`stack` are ordinary bars beside the stacks. To make every stack add up to 100, set `stackMode: "percent"`.

### How do I change the label of one segment of a stack?

Give that value as an object with a `label`, and set `labels: true` on the series. `labelColor` and
`labelClassName` work here too. A segment that is too thin for its label shows none. The limit is 14 pixels, or 24
pixels for horizontal bars.

```js
{ name: "Scope 2", stack: "emissions", labels: true, data: [
	["2025", 160],
	{ x: "2026", y: 120, label: "120 (-25%)", labelColor: "#facc15" },
] }
```

To change all the labels of a series at once, use `format`, for example `format: (value) => value + " t"`.

### Can I add annotations to a chart?

Yes. The chart option `annotations` takes a list of notes that you can place anywhere on the chart. A note can have
a line with an arrowhead that points at what it is about. To point at a data point, a bar or a stack segment, give
`{series, x}` as its `target`. To point at any other position, such as a place on a reference line or in a zone, give
data values as `{x, y}`. A note can also point at a place on a line between two points. The guide describes every
option in [Annotations](https://www.plotissimo.com/docs/guide.html#annotations).

```js
annotations: [
	{ text: "New supplier", target: { series: "Scope 2", x: "2024" } },            // 40 px right and up from it
	{ text: "Covid dip", target: { series: "CO₂", x: 2020 }, dx: 30, dy: 50 },     // where the note goes, in pixels
	{ text: "Target", target: { x: 2023, y: 500 }, color: "#e11d48" },
	{ text: "Preliminary figures", x: "50%", y: "6%", box: false },                  // a note without a line
]
```

A note also takes these options:

- `line: false` leaves out the line.
- `arrow: false` draws the line without an arrowhead.
- `box: false` leaves out the box.
- `title` adds text that shows on hover.
- `className` adds your own class.

A note on a series hides with that series. For a note that belongs to one value only, the value's own `label` is
often enough:

```js
{ x: "2026", y: 120, label: "New supplier" }
```

Reference lines and zones (`plotArea.lines`, `plotArea.fills`) have a `label` of their own.

### How do I style the box of an annotation?

Two things are options: `box: false` shows the text without a box, and `color` sets the colour of the text, the
border, the line and the arrow. Everything else is CSS, on the classes `pl-annotation-box`, `pl-annotation-text`,
`pl-annotation-line` and `pl-annotation-arrow`. To style one note only, give it a `className`.

```css
.plotissimo .pl-annotation-box { fill: #fef9c3; stroke: #ca8a04; stroke-width: 1.5; stroke-opacity: 1; }
.plotissimo .pl-annotation-text { font-size: 13px; font-weight: 600; }
.plotissimo .warning .pl-annotation-box { fill: #fee2e2; stroke-dasharray: 4 2; }   /* className: "warning" */
```

The padding inside the box and its corner radius are fixed.

### How do I change the total above a stack?

Give `stackTotals` a function instead of `true`. The function gets the total and `{category, negative, stack}`, and
returns the text to show. If it returns `null`, that total is left out.

```js
stackTotals: (total, { category }) => category === "2024" ? `${total} t (restated)` : `${total} t`,
stackTotals: (total, { category }) => category === "2025" ? null : total,   // no total above 2025
```

### With `effects: ["elevated"]`, does every segment of a stacked bar get its own shadow?

No. The stack as a whole casts one shadow around its outside, so no shadow falls between the segments. All stacked
series are drawn in one group, `pl-stacks`. Style that group to change the shadow of the stacks only.

```css
.plotissimo.pl-effects-elevated .pl-stacks { filter: drop-shadow(3px 4px 4px rgba(0, 0, 0, 0.3)); }
```

## Axes

### How are very large numbers written, such as a market capitalisation in dollars?

Numbers of a million or more are shortened. The axis uses one unit for all its ticks ("1T", "1.5T", "2T"), and
labels and the tooltip show "3.9T" or "420M". Numbers from 10,000 up are grouped with commas ("250,000"). Smaller
numbers are left as they are, so years still read as 2026. The scale's `locale` sets the language:
`scales: { y: { locale: "nl" } }` gives "3,9 bln." and "250.000". Screen readers get the full number. To write your
own text, such as "$3.9 trillion", set `axes.left.labels.format` for the axis, and `format` on the series for the
labels and the tooltip.

### How are very small numbers written, such as 0.00000000123?

Numbers below 0.001 are written with a power of ten, so labels and the tooltip show "1.23 × 10⁻⁹". The axis writes
the power once, in its title, and plain numbers at its ticks: "Concentration (× 10⁻⁹ mol/L)" above 1, 1.5, 2 and so
on. Screen readers hear "1.23 times 10 to the power of minus 9". Numbers from 0.001 up are left as they are
("0.00123"). Your own `axes.left.labels.format` and the series' `format` replace this. To write nanograms, for
example, use `` labels: { format: (v) => `${v * 1e9}` } `` with `unit: "ng"`.

### My axis of years shows 2020.0, 2020.5, …. How do I get whole years?

If every value on an axis is a whole number, such as a year or a count, the axis uses whole steps automatically. If
you still see half years, the values are not whole numbers, or the axis has `integer: false`. To force whole steps,
set `integer: true` on the axis. For a fixed step, set `step: 1`.

```js
axes: { bottom: { title: "Year", integer: true } }
```

### How do I show gridlines between the labelled ticks?

Turn on the minor gridlines of the plot area. `ticks.minor.count` on the axis sets how many fall between two
labels.

```js
plotArea: { grid: { vertical: { minor: { show: true } } } },
axes: { bottom: { ticks: { minor: { count: 3 } } } }   // quarters between years
```

### I made my chart narrower and now the text is bigger. Why?

The chart is scaled to fit its container. With `responsive: true`, the default, it is drawn at your `width` and then
enlarged to the container's width, and the text, dots and lines grow with it. A `width: 360` chart in a 560-pixel box
grows about 1.5 times, while its parts are still placed for 360 pixels, so the labels end up closer together. A smaller
font size in your CSS is enlarged as well, so it does not stop the text from growing. Choose one of these options (see
[Chart sizes](https://www.plotissimo.com/docs/guide.html#chart-sizes)):

```js
new Plotissimo.SlopeChart(el, { width: 360, height: 400, responsive: false, ... });   // exactly 360 × 400 pixels
new Plotissimo.SlopeChart(el, { responsive: "fill", ... });   // the container's size (set it in CSS), text at its real size
```

You can also keep `responsive: true` and give the container `max-width: 360px`, so the chart is never enlarged.

A slope chart that is very narrow for its columns, such as five years in 300 pixels, also makes room automatically. Its
end labels wrap onto more lines, and when the column names still do not fit, it shows every second one. The first
and the last are always shown.

## Popups

### How do I turn the tooltip off, or change it?

The tooltip, the box beside the pointer, is on for every chart. `tooltip: false` turns it off, although the
browser's own tooltip still appears after a second. To change its look, style the class `plotissimo-tooltip` in CSS,
or add your own class with `tooltip: { className: "x" }`. On line and bar charts, you can write the text yourself with
`tooltip: { format: ({x, items}) => text }`. See [Tooltips](https://www.plotissimo.com/docs/guide.html#tooltips) in the guide.

### How do I style a popup and a form in it?

Use CSS. The popup is a `<div class="plotissimo-popup pl-theme-<theme>">` in `document.body`, so it has the chart's
theme variables: `--pl-bg`, `--pl-text`, `--pl-muted`, `--pl-color-0`, `--pl-plot-border` and `--pl-font`. Its parts
have the classes `.pl-popup-title`, `.pl-popup-body`, `.pl-popup-actions`, `.pl-popup-action` for the buttons of
`actions`, and `.pl-popup-close` for the ×. A form you return as `content` is your own HTML. Give it a class and style
it with the same variables, so it follows the theme, including the dark one:

```js
popup: { className: "edit-popup", content: (c) => ({ title: "Edit", content: myForm(c) }) },
```

```css
.plotissimo-popup.edit-popup { max-width: 260px; border-radius: 12px; }
.edit-popup input { font: inherit; color: var(--pl-text); background: var(--pl-bg); border: 1px solid var(--pl-plot-border); border-radius: 6px; padding: 3px 6px; }
.edit-popup button[type="submit"] { background: var(--pl-color-0); color: #fff; border: none; border-radius: 6px; padding: 4px 12px; }
```

`popup.className` adds your class to the popup of this chart only. Without it, `.plotissimo-popup` styles every
popup. The guide describes the popup's options in [Popups](https://www.plotissimo.com/docs/guide.html#14-popups).

### How do I save what someone changes in a popup form, for example in a database?

Save it in your form's `submit` handler. The form is your own HTML, so the chart has no "data changed" event, and
you decide when the data has changed. Send the data to your server, and redraw the chart with
`chart.update({ series })` once the server has accepted it:

```js
form.addEventListener("submit", async (event) => {
	event.preventDefault();
	const values = [Number(form.elements.a.value), Number(form.elements.b.value)];
	const response = await fetch(`/api/kpis/${item.id}`, {
		method: "PUT", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ values }),
	});
	if (!response.ok) {
		form.querySelector(".error").textContent = "Not saved, try again";   // the popup stays open
		return;
	}
	item.values = values;                 // your data, the same objects the series uses
	chart.popup.close();
	chart.update({ series });             // redraw with the saved values
});
```

It helps to keep the saving in one function that returns a promise of `{ ok, status, error }`. The form then stays
the same, whether that function calls your server or, in a test or a demo, only waits a moment and answers
itself:

```js
const server = {
	async put(id, values) {
		try {
			const response = await fetch(`/api/kpis/${id}`, {
				method: "PUT", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ values }),
			});
			if (response.ok) {
				return { ok: true, status: response.status };
			}
			const body = await response.json().catch(() => ({}));
			return { ok: false, status: response.status, error: body.error ?? response.statusText };
		} catch {
			return { ok: false, status: 0, error: "No connection" };   // offline, server not reachable
		}
	},
};
// in the submit handler: const result = await server.put(item.id, values); if (!result.ok) { show result.error }
```

Any other way of saving, such as axios, `XMLHttpRequest` or your framework's own function, works the same way, as
long as it returns that result. Check the values on the server too, because `min` and `max` on the inputs only help
the user. The [slope chart showcase](https://www.plotissimo.com/showcase/slope.html) has an example with a fake server
that is slow, refuses values outside 0–100 and can be switched off.

The chart's own events are useful here as well. `popupOpen` and `popupClose` give you `node` and `context`, and a
click on a part of the chart, such as `series:item:click`, gives you the data point in `c.datum`. Keep an id in your
data points, so the handler knows which record to save. Plotissimo keeps any extra field you add to a data point.

### Can the popup form also add a note that points at the data point?

Yes. A note is an annotation with a `target`: the series' name and the point's x value, category or slice label.
The form gets a text field next to the number, and saving updates both the data and the chart's `annotations`. The
chart keeps the notes in its options, in `chart.options.annotations`, so the form can show the note that is already
there. An empty note removes it.

```js
const noteOf = (series, x) => (chart.options.annotations ?? []).find((a) => a.target?.series === series && a.target?.x === x)?.text ?? "";
const withNote = (series, x, text) => [
	...(chart.options.annotations ?? []).filter((a) => !(a.target?.series === series && a.target?.x === x)),
	...(text ? [{ text, target: { series, x } }] : []),
];

// in the popup's content(c) for a bar: c.datum.series.options.name and c.datum.category
// (a line's point: c.datum.datum.x; a pie slice: c.datum.datum.label), the field filled with noteOf(...)
form.addEventListener("submit", (event) => {
	event.preventDefault();
	c.datum.datum.y = Number(form.elements.value.value);
	chart.popup.close();
	chart.update({ series, annotations: withNote(c.datum.series.options.name, c.datum.category, form.elements.note.value.trim()) });
});
```

A note can run over several lines. Use a `<textarea>` for it, and its line breaks become `"\n"`. A note without a
place of its own (`dx`, `dy`, `x` or `y`) looks for a place where it covers no other note, then no points or bars, and
then no lines, so notes added one by one do not pile up. Notes can point at a point on a line, a bar, a stack segment,
a side of a population pyramid and a pie slice. Save the notes with your data, as in the question above, and give them
back as `annotations` when you draw the chart again. The "Click opens a form" example does this on the showcase pages
for [line](https://www.plotissimo.com/showcase/line.html), [bar](https://www.plotissimo.com/showcase/bar.html),
[stacked bar](https://www.plotissimo.com/showcase/stacked.html), [pie](https://www.plotissimo.com/showcase/pie.html)
and [population pyramid](https://www.plotissimo.com/showcase/pyramid.html) charts.

### Why are some category names under my bars missing, or on two lines?

A name that is wider than its bar's band goes onto two lines, wrapped at a space ("Storage and / export"). If the
names still do not fit side by side, for example because of one long word or many bars in a narrow chart, all the
names are rotated by −30 degrees, so that every name still shows. This is the default, `labels.rotate: "auto"`. An
angle you set yourself, such as `axes.bottom.labels.rotate: -45`, overrides it. `rotate: 0` keeps the names flat, and
names that would overlap are then left out. `labels.wrap: false` keeps every name on one line.

## Text and fonts

### How do I change the font of the whole chart?

Set the theme variable `--pl-font`. All text in the chart uses it.

```css
.plotissimo { --pl-font: "Inter", sans-serif; }
#sales .plotissimo { --pl-font: Georgia, serif; }   /* one chart only */
```

A web font has to be loaded first. If it loads after the chart has been drawn, call `chart.draw()` once afterwards,
so the text is measured in the right font.

### How do I change the font of the data labels, or of one series' labels?

Data labels have the class `pl-data-label`. Give a series a `className` to style only its labels.

```css
.plotissimo .pl-data-label { font-size: 13px; font-weight: 600; }
.plotissimo .scope-1 .pl-data-label { font-style: italic; }   /* series with className: "scope-1" */
```

The other text in a chart has these classes: `pl-title-text`, `pl-subtitle-text`, `pl-legend-label`,
`pl-tick-label` and `pl-axis-title`.

### How do I change the font size or colour of the legend?

Use CSS. Like the other parts of a chart, the legend has no font options such as `fontSize` or `fontColor`.
Plotissimo ignores options it does not know, and the browser console shows a warning that says so. If you put
`// @ts-check` at the top of a separate `.js` file, your editor points such options out as you type (see
[debugging your code](https://www.plotissimo.com/docs/guide.html#debugging-your-code)).

```css
.plotissimo .pl-legend-label { font-size: 15px; fill: #000; }   /* SVG text: fill is the colour */
#sales .plotissimo .pl-legend-label { font-size: 15px; }         /* one chart only */
```

The legend option `symbolSize` sets the size of the dots or lines in front of the labels.

### How do I hide the title or the subtitle?

```js
title: { text: "CO₂ emissions", subtitle: "tonnes", visible: false }   // both hidden, no space taken
title: { text: "CO₂ emissions" }                                         // no subtitle
chart.update({ title: { visible: true } })                               // switch while the page is open
```

A hidden title still names the chart for screen readers. If you leave `text` empty, give the chart a name with
`accessibility: { label: "CO₂ emissions" }` instead.

## Pie and donut

### How does clicking a slice work?

A click on a slice moves it out and every other slice back in. A second click on it, or a click anywhere else on
the chart or the page, moves it back. Hovering only lightens a slice. With `selectable: "multiple"`, several slices
can be out at once, and each click moves one slice out or back. `selectable: false` turns this off, and `explode`
sets the distance in pixels.

```js
series: [{ explode: 10, data: [["Netherlands", 48], ["Germany", 31]] }]
chart.on("selectionChange", (c) => console.log(c.selected));   // the keys of the slices that are out
```

### Can the title be centred over the pie instead of over the whole chart?

That is already the default for pie and donut charts. The title is centred over the pie itself, without counting
the legend beside it. The title option `span` sets this for every chart type: `"plot"` centres the title over the plot
area, which is the pie here, and `"chart"` centres it over the full width.

```js
title: { text: "Suppliers per country", span: "chart" }   // over the pie and its legend
title: { text: "Energy use", span: "plot" }               // a line chart: over the plot area, not the axis labels
```

### Does every slice get its own shadow with `effects: ["elevated"]`?

No. The pie or donut as a whole casts one shadow. A slice that moves out after a click casts its own shadow into
the gap, and that shadow never falls on another slice.

### How do I set the width of the donut ring and of the lines between the slices?

The width of the ring is set by `innerRadius`, the size of the hole as a fraction of the radius. The higher the
value, the thinner the ring. The line between two slices is the outline of each slice, which you set in CSS. To put
real space between the slices instead, use `padAngle`.

```js
series: [{ innerRadius: 0.75, data: [...] }]   // a thin ring (0.5: thick; 0: a full pie)
series: [{ innerRadius: 0.6, padAngle: 2, data: [...] }]   // 2 degrees of space between the slices
```

```css
.plotissimo { --pl-slice-line: #0f172a; --pl-slice-line-width: 3px; }   /* colour and width (default: background, 1.5px) */
.plotissimo { --pl-slice-line-width: 0; }                                /* no line */
```

The legend's dots get the same line, so they match the slices. If you style `.pl-pie-arc` itself, only the slices
change.

### Can the slices have rounded corners?

Yes. Set `cornerRadius` on the series, in pixels. A pie slice is rounded on the outside, and a donut slice on the
outside and the inside. On a thin slice or a thin ring the corners get smaller, so they always fit. Together with
`padAngle`, the slices stand apart as rounded pieces, with gaps that are equally wide from the outside to the
hole.

```js
series: [{ innerRadius: 0.6, cornerRadius: 8, padAngle: 2, data: [...] }]
```

### Why is there so much space between the title and a half donut?

The pie is centred in its plot area. A half donut (`startAngle: -90, endAngle: 90`) is twice as wide as it is high.
When the width decides its size, the height that is left over is split equally above and below it. Give the chart
`height: "auto"`, and it takes the height that its shape needs at its width.

```js
new Plotissimo.PieChart("#chart", { width: 520, height: "auto", series: [{ startAngle: -90, endAngle: 90, ... }] });
```

This works in every `responsive` mode. In `"fill"` mode, the chart takes the width of its box and its own
height.

### How do I add an annotation to a pie chart?

Use the chart option `annotations`, as on other charts. You name a slice by its label, and the arrow points at the
middle of the slice's outside edge. Place the note with `dx` and `dy`, in pixels from that point, or anywhere on the
chart with percentages.

```js
annotations: [
	{ text: "New supplier\nin 2026", target: { series: 0, x: "Germany" }, dx: -60, dy: 30 },
	{ text: "Preliminary", x: "50%", y: "50%", box: false },   // in the middle of a donut
]
```

`series` is the pie series' `name`, or its place in the list, starting with `0`.

To point at the slice's label instead, inside or outside the pie, add `at: "label"`. The arrow then ends at the
edge of the text.

```js
{ text: "Up from 22%", target: { series: 0, x: "Germany", at: "label" }, dx: -150, dy: 60 }
```

## Sparkline

### What can I set on a sparkline?

A sparkline is a line chart without axes, a legend or a title. It is 120 × 32 pixels and keeps the same size
everywhere (`responsive: false`). Every chart option and line option works. These are the ones you will use most:

```js
new Plotissimo.SparklineChart(cell, {
	width: 200, height: 44,                       // size; responsive: true fills a tile's width
	plotArea: { fills: [{ y0: 60, y1: 70, color: "#94a3b8", opacity: 0.2 }],   // a normal range
		lines: [{ y: 65 }] },                       // a target line
	series: [{
		data: [[1, 61], [2, 63], [3, 64]],
		area: true, gradient: "subtle",              // filled below the line
		points: "extremes",                         // markers: "last" (default), "first-last", "min-max", "extremes", true, false
		color: "#0f766e", lineStyle: "--",           // colour, dashes; the width: lineWidth (default 1.5)
	}],
});
```

For bars instead of a line, use `series: [{ type: "bar", data }]` with `scales: { x: { type: "band" } }`. The
markers on the lowest and the highest point are red and green. Their classes are `pl-point-min` and
`pl-point-max`.

### What do the values of `points` mean, and what is the same for bars?

On a line, `points` decides which points get a dot. On bars, `highlight` decides which bars are shown in full
colour, and the others are lighter. Both take the same values:

| Value | Marked |
|---|---|
| `"last"` | the most recent value (the default for sparkline points) |
| `"first-last"` | the first and the last |
| `"min-max"` | the lowest (red) and the highest (green) |
| `"extremes"` | the lowest, the highest and the last |

`points` also takes `true` for every point and `false` for none. `"extremes"` is `"min-max"` plus the last value.
To give bars your own colours, use the classes `pl-bar-min`, `pl-bar-max`, `pl-bar-first` and `pl-bar-last`, and
`pl-bar-dim` for the other bars.

### Can a sparkline show its values on hover?

Yes, it does by default. When you move over it, a small box beside the pointer shows the value of the nearest point
or bar, and a dot on the line or an outline around the bar marks it. When the chart has the keyboard focus, the arrow
keys move along the values. Other charts get the same box with the chart option `tooltip: true`. With several lines,
the box lists each of them.

```js
tooltip: { format: ({ x, items }) => `${x}: ${items[0].value} t CO₂e` }   // your own text
tooltip: false                                                            // none
```

### How do I put sparklines in a table?

Put one small chart in each cell. Sparklines keep the same size (`responsive: false`), so the column stays even.
The [sparkline table showcase](https://www.plotissimo.com/showcase/sparkline-table.html) has a complete example.

```js
for (const site of sites) {
	const tr = document.createElement("tr");
	tr.innerHTML = `<td></td><td class="spark"></td><td class="num"></td>`;
	const [name, spark, latest] = tr.children;
	name.textContent = site.name;          // text, never markup
	latest.textContent = site.values.at(-1);
	rows.appendChild(tr);
	new Plotissimo.SparklineChart(spark, {
		width: 140, height: 30,
		series: [{ name: site.name, area: true, points: "extremes", data: site.values.map((v, i) => [months[i], v]) }],
	});
}
```

```css
td.spark { padding: 2px 14px; line-height: 0; }   /* no extra space under the chart */
```

In a larger table with text, make the sparkline about as high as a row of text (`height: 20` for 14px text), and
set `vertical-align: middle` on the cells. A row that grows, such as one with a note over two lines, then keeps the
sparkline in its middle. A fixed `width` keeps the column even. Every sparkline scales to its own lowest and highest
value, so the shapes show the trend in each row. They do not show how the rows compare. To use the same scale in every
row, set it on every sparkline:

```js
scales: { y: { min: 0, max: 100 } }   // e.g. scores out of 100: the heights compare across rows
```

### Which kinds of sparklines are there?

There are line, area, column (`type: "bar"`) and bar (`orientation: "horizontal"`) sparklines, each with the
options of its series. The [sparkline gallery showcase](https://www.plotissimo.com/showcase/sparkline-gallery.html)
shows them side by side. It includes markers on the extremes, gaps, dates, a gradient with a zero line, the same
scale in every row, highlighted and negative columns, and several bars. It also shows progress bars with the value
inside, with a colour that depends on the value, and with the value on the right or in the centre.

The data can be a plain list of numbers. A `null` leaves a gap in the line:

```js
series: [{ data: [61, 63, null, 66, 65] }]          // x: 0, 1, 2, ...; connectGaps: true draws across the gap
series: [{ type: "bar", labels: true, labelPosition: "center", data: [["Renewable", 72]] }]
```

### Can a sparkline be a single horizontal bar, for one value?

Yes. Set `orientation: "horizontal"` and give one bar. Set `scales.x.max` to the full length. Without it, the bar
always fills the width, because it is the largest value. A horizontal sparkline has no padding at either end, and a
light track behind the bar, which is the plot-area background. A bar of 100 out of 100 therefore reaches the end of
the track. In a table, `responsive: "fill"` makes the sparkline as wide as its cell. With a fixed `width`, the bar
looks shorter than the cell when the column is wider, for example because of its heading.

```js
new Plotissimo.SparklineChart(cell, {
	height: 14, orientation: "horizontal", responsive: "fill",   // as wide as the cell
	scales: { x: { max: 100 } },                                  // 72 of 100: 72 % of the width
	series: [{ type: "bar", data: [["Renewable energy", 72]] }],
});
```

With `labels: true`, the value is written inside the bar, at its end, or after the bar when the bar is too short
for the text. `labelPosition: "left"` puts the value at the bar's left end. `"right"` puts it at the right end of the
track, so the values line up in a column. A label never changes the bar, so a full bar stays full.

```js
series: [{ type: "bar", labels: true, format: (v) => `${v}%`, data: [["Renewable energy", 72]] }]
```

The track is a light shade of the first palette colour, set by the theme variable `--pl-track`.
`plotArea: { background: false }` leaves it out.

```css
.plotissimo { --pl-track: #e2e8f0; }   /* a grey track */
```

For a bar with a target and ranges behind it, such as poor, fair and good, use a bullet chart with one row
instead:

```js
new Plotissimo.BulletChart(cell, {
	width: 110, height: 20, padding: 0, responsive: false, legend: false,
	axes: { left: { visible: false }, bottom: { visible: false } },
	scales: { x: { max: 100 } },
	series: [{ ranges: [50, 75, 100], data: [{ label: "Renewable energy", value: 72, target: 80 }] }],
});
```

### Can I set the theme or other options for all sparklines on a site?

Yes. Set them once, before the charts are made. Options you give a chart itself override these defaults (see
[Your own defaults](https://www.plotissimo.com/docs/guide.html#your-own-defaults)):

```js
Plotissimo.setDefaults("sparkline", { theme: "blue", height: 24 });   // every sparkline
Plotissimo.setDefaults({ theme: "blue" });                             // every chart
```

Colours can also come from CSS, for every chart with a class of your own. Give the charts `className: "spark"`, and
write `.plotissimo.spark { --pl-color-0: #0f766e; --pl-track: #ccfbf1; }` in your stylesheet.

## Sunburst

### Why does a segment show a shortened name, or none?

A label is drawn only where it fits inside its segment. Plotissimo tries it horizontally, curved along the arc and
along the radius, and uses the first that fits. If the whole name fits in none of these, it is shortened with "…". A
sliver too small for even two letters gets no label. The tooltip always shows the whole path and the value ("Scope 3
› Transport › Road: 380"). To make room, give shorter names with `shortLabel`, make the chart bigger, or show fewer
levels by zooming in with a click.

### How do I show the names only on hover?

Set `labels: false`. Sunbursts show the tooltip at once, because `tooltip: true` is their default. With
`tooltip: false`, only the browser's own tooltip is left. It appears after a second, and not at all on touch
screens.

## Heat map

### Why are my columns (or rows) in the wrong order?

Columns and rows are in the order in which they first appear in the data. If the first row has no value for a
column, for example no April for Rotterdam, April first appears in a later row, so its column ends up further to the
right. To fix this, give the order yourself:

```js
scales: { x: { type: "band", paddingInner: 0, paddingOuter: 0, categories: ["Jan", "Feb", "Mar", "Apr", ...] } },
```

Do the same for the rows with `scales.y.categories`. A heat map has its first row at the top, so keep
`reverse: true` there.

### How do I show the cells that have no value?

Set `emptyColor`, for example `emptyColor: "#e5e7eb"`. Every place in the grid without a value then gets a cell in
that colour, whether the data has it with `value: null` or does not have it at all. Without `emptyColor`, such cells
are left out and the background shows through.

## Bullet

### Can a bullet chart compare two series, such as this year and the plan?

Yes. Give it two series with the same row labels. In each row, the two bars lie side by side, the first at the top,
with the ranges drawn once behind them. Each named series gets a legend item, and a click on that item hides the
series.

```js
legend: { visible: true, position: "bottom" },
series: [
	{ name: "2026", ranges: [50, 75, 100], data: [{ label: "Waste recycled", value: 47, target: 60 }] },
	{ name: "Plan 2027", data: [{ label: "Waste recycled", value: 65 }] },
],
```

For one earlier value in each row, `previous` takes less room. It draws a thin dark bar on the value bar.

### How do I show negative values, such as a reduction?

Give the scale its range, as in `scales: { x: { min: -60, max: 0 } }`, and give each range by its end, starting with
the lowest. The first range starts at the scale's minimum. When a more negative value is better, colour the ranges
yourself:

```js
ranges: [
	{ to: -40, color: "#bbf7d0", label: "On track" },
	{ to: -20, color: "#fde68a", label: "Behind" },
	{ to: 0, color: "#fecaca", label: "Far behind" },
],
```

Bars run from zero to the value, so a scale that crosses zero shows bars on both sides. Labels go to the bar's end,
which is the left end for a negative bar, or the bottom for a negative column.

### How do I change the colour of the previous value?

Set `previousColor` on the series for every row, or on a row's data for that row only. A row's own value overrides
the series value. Without `previousColor`, the bar has the theme's text colour at 85%.

```js
series: [{ ranges: [50, 75, 100], previousColor: "#6366f1", data: [
	{ label: "Waste recycled", value: 47, target: 60, previous: 51, previousColor: "#e11d48" },   // this row red
	{ label: "Employees trained", value: 93, target: 95, previous: 88 },
] }]
```

CSS works as well: `.plotissimo .pl-bullet-previous { fill: #6366f1; }`. The bar has a thin outline in the theme's
background colour, which is white in the light themes, so it stands out on the value bar. The variable
`--pl-bullet-previous-outline` gives the outline another colour, and `stroke-width: 0` on `.pl-bullet-previous` leaves
it out.

## Radar

### My small radar (in a tile) is tiny. How do I make it bigger?

The category names need space on every side, as wide as the widest name on both the left and the right. In a small
tile, leave them out with `radar.categoryLabels: false`. The radar then fills the chart, and hovering still shows the
name and value of each point. A number in the centre, set with `centerLabel`, gives the tile its key figure:

```js
const average = (series) => Math.round(series[0].data.reduce((sum, d) => sum + d.value, 0) / series[0].data.length);
new Plotissimo.RadarChart(tile, {
	width: 180, height: 180,                       // under 260 pixels: no legend
	radar: { max: 100, tickLabels: false, categoryLabels: false, centerLabel: average, centerSubLabel: "average" },
	series: [{ name: "Acme", data: [["Identity", 92], ["IT", 64], ["ESG", 71], ["Financial", 85], ["Delivery", 58]] }],
});
```

`centerLabel` is a string, or a function that gets the visible radar series. `centerSubLabel` adds a smaller line
under it. A radar less than 260 pixels wide or high leaves out its legend. `legend: { visible: true }` brings it
back.

## Slope

### Can a slope chart show two groups, such as two countries?

Yes, as two series. They share the columns, and their labels are pushed apart together. The colours still show
better and worse, so each series gets its own line style instead: the first solid, the second dashed and the third
dotted. The legend shows these styles in grey. To choose a style yourself, set `lineStyle` on a series. It also helps
to put the group in the item names:

```js
series: [
	{ name: "Netherlands", columns: ["2025", "2026"], unit: "%", data: [["Renewable NL", 48, 62], ["Women NL", 35, 38]] },
	{ name: "Belgium", columns: ["2025", "2026"], unit: "%", data: [["Renewable BE", 41, 45], ["Women BE", 30, 29]] },
],
```

### How does lowerIsBetter work?

You set it for each item, and it only changes what counts as better. The change is the last value minus the first,
and the values in between do not count. Normally a rise is better and shown in green, and a fall is worse and shown in
red. With `lowerIsBetter: true` it is the other way round, for things like emissions, waste or staff turnover. No
change is grey either way.

```js
data: [
	["Renewable energy", 48, 62],                                         // up: green
	{ label: "Staff turnover", values: [12, 15], lowerIsBetter: true },   // up: red
]
```

The line itself still goes up or down. Clicks and popups get `direction`, which is `"up"`, `"down"` or `"flat"`, and
`verdict`, which is `"better"`, `"worse"` or `"flat"`. With `colorBy: "palette"` the colours do not show the verdict,
so `lowerIsBetter` has no visible effect there.

### My item names are long. Do they push the lines aside?

No. An end label takes at most about a third of the chart's width, and a longer name wraps onto more lines, centred
on its point. Short names still read best, with the full name in a tooltip or a table.

## Limit diagram

### How do I show the direction of the flow between the links?

Set `flow: true`, which is off by default. Small ">" arrows just above the axis, between each pair of links, then
show the direction of the flow through the chain, from the first link to the last: for example from the inflow,
through the pumps and the separation, to the export. To change their colour, style the class `pl-limit-flow` in CSS, for example
`.plotissimo .pl-limit-flow { stroke: #94a3b8; }`.

## Gauge

### How do I give a gauge coloured ranges, such as low, medium and high?

Use `bands`. Each band is a range of the scale with a colour and an optional label, and the labels become the legend
items. The value arc takes the colour of the band that its value is in.

```js
new Plotissimo.GaugeChart("#chart", {
	series: [{ value: 72, unit: "%", label: "Score", bands: [
		{ to: 50, color: "#ef4444", label: "Low" },
		{ to: 75, color: "#f59e0b", label: "Medium" },
		{ to: 100, color: "#10b981", label: "High" },
	] }],
});
```

A band without `from` starts where the band before it ends, and the first band starts at `min`. The bands above are
therefore 0–50, 50–75 and 75–100. You can also give both ends, as in `{ from: 50, to: 75, ... }`. A value on a
boundary, such as 50, takes the colour of the later band.

### How does a gauge animate?

When it is first drawn, the value arc grows from the start of the scale to the value, a needle (`needle: true`)
turns from the start to the value, and the bands fade in. This entrance plays on the first draw only. After `update()`
with a new value, the arc is drawn at the new value at once. `animation: false` draws the gauge at once from the
start, and people who ask their system for less motion get no animation.

### How do I show several values in one gauge?

Give the chart several gauge series. Each one gets its own ring, with the first on the outside. Their values are
not shown in the middle, where they would overlap. Put your own text there with the chart options `centerLabel` and
`centerSubLabel`, and turn on the legend to show the names:

```js
new Plotissimo.GaugeChart("#chart", {
	centerLabel: "Scores", centerSubLabel: "2026", legend: { visible: true },
	series: [{ name: "Environment", value: 72 }, { name: "Social", value: 58 }, { name: "Governance", value: 81 }],
});
```

To place the rings yourself, give each series `innerRadius` and `outerRadius`. `showValue: true` shows a series'
value in the middle anyway. When the rings have the same `min`, `max` and angles, they share one scale outside the
outer ring. `ticks: false` on a series turns its ticks off.

### Can a gauge show its value on the ring itself?

Yes. With `valueLabel: true`, the value is written on the ring, along its curve, at the end of the value arc. When
the arc is too short for it, the value goes just after the end, on the track. With several gauges in one chart this
is on by default, because their values are not shown in the middle. `valueLabel: false` turns it off.

### Can I change the corners of a gauge's arcs?

Yes. `rounded: true`, the default, gives the track and the value arc fully round ends, and `rounded: false` gives
them square ends. For anything in between, set `cornerRadius` in pixels. `cornerRadius: 4`, for example, rounds the
corners at the ends a little. A corner never grows past half the ring's width, so a large value gives fully round
ends.

### How do I show the scale of a gauge, such as 0% to 100%?

Use `ticks`, which is on by default for a single gauge. The labels get the series' `unit`, so `unit: "%"` gives
"0%" to "100%":

```js
series: [{ value: 72, unit: "%", ticks: { step: 25 } }]   // 0% 25% 50% 75% 100%
```

`step: 100` labels only the ends, 0% and 100%. `minor: 4` adds small ticks between the labels. `labels: false` shows
the ticks without numbers, `unit: false` shows the numbers without the unit, and `ticks: false` shows no scale at
all. Several gauges on the same scale share one scale, outside the outermost ring. Gauges on different scales each
get their own, with room kept for it.

### Can the track show a light shade of the bands, instead of a separate ring?

Yes. With `bandPosition: "track"`, the bands are drawn on the track itself, in a light shade of their colours, and
the value arc lies on top in the colour of its band. `bandOpacity` sets how light the shade is. On the track, the
default is 0.25:

```js
series: [{ value: 72, unit: "%", bandPosition: "track", bands: [
	{ to: 50, color: "#ef4444", label: "Low" },
	{ to: 75, color: "#f59e0b", label: "Medium" },
	{ to: 100, color: "#10b981", label: "High" },
] }]
```

### Can the scale of a gauge be on the outside?

Yes. With `ticks: { position: "outside" }`, the ticks sit just outside the ring, and their labels further out. If
the bands have a ring of their own on the outside, the ticks go beyond it. The gauge gets a little smaller to make
room. With several gauges, room is kept between the rings for their ticks as well.

```js
series: [{ value: 72, unit: "%", ticks: { step: 25, position: "outside" } }]
```

### Does a gauge have a legend?

Yes, but it is off by default, because a single gauge seldom needs one. Turn it on with
`legend: { visible: true }`. The legend lists the bands that have a `label`. For gauges without labelled bands, it
lists the series names instead, each in the colour of its value arc, which is the colour of its band. When several
gauges have the same bands, with the same label and colour, each band is listed once. `legend: { position: "right" }`
and the other legend options work as they do for every chart.

### With several gauges, how do I tell the rings apart?

Every ring shows its series `name` at its start, in the open part of the circle just before it. This tells the
rings apart even when two rings have the same colour, which happens because a value arc takes the colour of its band.
The names are on by default with several gauges, unless the legend already shows the series names. That is the case
with `legend: { visible: true }` and bands without labels. `nameLabel: false` turns the name off for a series, and
`nameLabel: true` turns it on, also next to a legend or for a single gauge. Keep the names short, because they only
have the open part of the circle. The legend can then show just the bands, if you give them a `label`.

### Can I change the colour of a gauge's needle?

Yes. Use `needle: { color: "#0f766e" }` instead of `needle: true`. `color: "band"` gives the needle the colour of the
band its value is in, and `color: "series"` gives it the series colour, which also tells the needles of several
gauges apart. Without a colour, the needle has the theme's text colour. In CSS, style it with
`.plotissimo .pl-gauge-needle { fill: … }`.

With one needle, the hub in the middle takes the needle's colour. `hubColor` gives the hub a colour of its own and
takes the same values, as in `needle: { color: "band", hubColor: "#111827" }`. Several needles share one hub, which
takes the first `hubColor` given. In CSS, style the hub with `.plotissimo .pl-gauge-hub { fill: …; stroke: … }`. The
stroke is the thin ring around the hub, which has the background colour by default.

### Where does a full-circle gauge start?

It starts at `startAngle`, where 0 is 12 o'clock. A thin line across the ring marks the start, and the value arc
starts square exactly there. Only its end is round (`rounded`). The end of the scale lies on its start, so it gets no
tick label of its own, and 0% marks both. With `startAngle: -90, endAngle: 270`, the gauge starts at 9 o'clock.

### Can a gauge show the value of its target?

Yes. With `targetLabel: true`, the target's value ("85%") is shown at its marker, in line with the tick labels. A
tick whose label it would overlap is left out. Without tick labels, it sits just outside the ring. For your own text,
use `targetLabel: "Goal"` or `` targetLabel: (target) => `Goal ${target}%` ``. It is off by default. On hover, the
marker always shows "Target: …".

```js
series: [{ value: 72, unit: "%", target: 85, targetLabel: true }]
```

## Bubble

### How does selecting bubbles work?

A click on a bubble selects it and deselects any other. A selected bubble gets its outline and label, and comes to
the front. A second click on it, or a click anywhere else on the chart or the page, deselects it. Its label, which
shows on hover by default, then hides as well, until the pointer has left the bubble. Enter and Space do the same for
keyboard users. With `selectable: "multiple"`, a click selects or deselects one bubble, and several bubbles can be
selected at once. `selectable: false` turns selection off. `chart.on("selectionChange", (e) => e.selected)` gives you
the selected data points.

### How do I shade the plot area in diagonal zones (low / medium / high)?

Use polygon zones in `plotArea.fills`. Their points are data values (x, y), so the zones follow the scales. For two
scores from 0 to 100, with the boundaries where x + y is 50 and 100, it looks like this:

```js
plotArea: {
	fills: [
		{ points: [[0, 0], [0, 50], [50, 0]], color: "#fee2e2", opacity: 1, label: "Low", labelAt: [15, 15] },
		{ points: [[0, 50], [0, 100], [100, 0], [50, 0]], color: "#fef3c7", opacity: 1, label: "Medium", labelAt: [40, 35] },
		{ points: [[0, 100], [100, 100], [100, 0]], color: "#dcfce7", opacity: 1, label: "High", labelAt: [85, 85] },
	],
},
```

The zones lie behind the gridlines and the data. Without `opacity`, a zone is drawn at 0.12, which gives a faint
tint of a strong colour: `color: "#ef4444"` gives a light red. Pale colours like the ones above need `opacity: 1`, or
they look almost white. For rectangles, ellipses, gradients and free paths, see
[Plot area: grid, zones and reference lines](https://www.plotissimo.com/docs/guide.html#9-plot-area-grid-zones-and-reference-lines) in the guide.


### How do I make bubbles more or less transparent?

Use the option `opacity`, from `0`, which shows only the outline, to `1`, which is solid. The default is 0.55. Set
it on the series for all its bubbles, or on a data point for one bubble. A value on the data point overrides the
series value:

```js
series: [{ name: "Suppliers", opacity: 0.25, data: [
	{ label: "Acme", x: 80, y: 62, size: 120, opacity: 0.9 },   // this one stands out
	{ label: "Steel Works", x: 45, y: 70, size: 300 },
] }]
```

Hovering over a bubble or selecting it makes it stronger. With the default of 0.55, it becomes 0.8 on hover and 0.9
when selected. The outline keeps its full colour. For a lighter outline as well, use CSS:
`.plotissimo .pl-bubble { stroke-opacity: 0.5; }`.

### Can I put a picture (JPG, PNG) behind the plot area?

Yes, as a zone with an `image` in `plotArea.fills`. Without bounds, the image covers the whole plot area. With
bounds, points or an ellipse, it is clipped to that zone:

```js
plotArea: {
	fills: [
		{ image: { href: "img/map.jpg", alt: "the region" } },                        // the whole plot area
		{ points: [[0, 100], [100, 100], [100, 0]], image: "logo.png", fit: "contain", opacity: 0.25 },
	],
},
```

`fit` is `"cover"`, `"contain"` or `"stretch"`. The default, `"cover"`, fills the zone and cuts off the edges of the
image, and `"contain"` shows the whole image. Keep the picture calm and light, or the bubbles and gridlines get lost
on it. A lower `opacity` helps. A download as PNG or SVG embeds the images. An image from another site can only be
embedded if that site allows it with CORS. `toSVG()` keeps the images' full addresses. Patterns are not available as
a fill.

## Histogram

### How do I compare two histograms, such as this year and last year?

Give both series the same `binWidth` and `range`, so their bins line up. By default the two histograms overlap, and
their bars are see-through where they do. `layout: "side"` on both series puts them side by side in each bin, each in
a lane of its own. The tooltip names the series: "2026, 50 to 60: #32".

### Why do my histogram's labels not show?

With more than 20 bins, `labels: true` leaves the labels out, because they would form a row of tiny numbers.
`labels: "all"` shows a label on every bin where the label is no wider than its bar.

### Can a histogram lie on its side?

Yes. Set the chart option `orientation: "horizontal"`. The bins then run up the left side, lowest at the bottom, and
the counts run along the bottom. Put the axis title for the bins on `axes.left`.

## Box plot

### Can I give a box plot my own statistics, for example from a report, and what does the tooltip show then?

Give `min`, `q1`, `median`, `q3` and `max` instead of `values`, and optionally `outliers`, `mean` and `count`. The
box, the whiskers and the tooltip show your numbers as they are: "median 60, quartiles 52 to 68, range 31 to 84, 1
outlier", plus "212 values" if you give a `count`. Nothing is calculated or checked. `whisker` does not apply, because
your `min` and `max` are the ends of the whiskers. `outliers: false` still hides your outliers, and `mean: true` shows
a ◆ only where you give a `mean`. `points: true` draws nothing, because there are no values to draw.

```js
data: [{ label: "2023", min: 31, q1: 52, median: 60, q3: 68, max: 84, outliers: [12], mean: 59 }]
```

### Can a form warn before someone adds a value that is a massive outlier?

Yes, in your form, before it saves. The click on a box gives you its statistics, such as `c.datum.q1` and
`c.datum.q3`. A value that lies more than three times the box's height (the IQR) beyond the box is an extreme outlier,
which Tukey called "far out". To find out whether the axis would have to stretch to fit the value, compare it with
`chart.scales.y.min` and `chart.scales.y.max`. If it would, every box gets squeezed. Show a warning, and save only on a
second click:

```js
const iqr = c.datum.q3 - c.datum.q1;
const extreme = value < c.datum.q1 - 3 * iqr || value > c.datum.q3 + 3 * iqr;
const stretches = value < chart.scales.y.min || value > chart.scales.y.max;
if (extreme && !confirmed) {
	warning.textContent = `${value} is far outside the other scores: an extreme outlier.`
		+ (stretches ? " The axis will stretch to show it." : "") + " Save anyway?";
	confirmed = true;   // the next Save saves it; changing the value asks again
	return;
}
```

The "Click opens a form" example on the [box plot showcase](https://www.plotissimo.com/showcase/boxplot.html) does
this. Try a value of 400.

## Population pyramid

### Is a population pyramid a kind of histogram?

No. It is a chart type of its own, `PyramidChart`. A histogram counts raw values, such as one age per person. A
pyramid shows counts you already have for each group, for example from a census or an HR report, as bars placed back
to back around zero. The first series goes to the left and the others to the right, and `side` lets you choose. The
first group is at the bottom.


## Your licence

### How do I ask for a refund?

Refunds follow [Link's refund policy](https://support.link.com/topics/sold-through-link): Link, our reseller, handles
them. Open the receipt email from Link for your purchase and click **visit Link support**.
