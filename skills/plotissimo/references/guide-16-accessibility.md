<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 16) -->

## 16. Accessibility

Every chart works with screen readers and the keyboard, without anything to switch on.

### What Plotissimo does and what you do

Plotissimo gives you the means to make accessible charts. Some of it is built in and always on. Other parts change
how a chart looks, so they are options that you switch on when your page needs them. Whether your page meets WCAG
depends on the options you choose and on the rest of your page.

| WCAG criterion | Built in | Your choice |
|---|---|---|
| 1.1.1 Non-text content | Every chart has a name (its title) and a description made from its data. | Your own `accessibility.description` (see *Name and description* below) when the message matters more than the numbers. |
| 1.3.1 Info and relationships | Roles on the chart and its parts. | `accessibility: { table: true }` adds the data as tables for screen readers (see below). |
| 1.4.1 Use of colour | The values are in the labels, the legend and the hover box, not in colour alone. | [`palette: "colorblind"`](https://www.plotissimo.com/docs/guide.html#palette-from-javascript) for colours that people with colour blindness can tell apart. |
| 1.4.3 Contrast (minimum) | Text reaches 4.5:1 in every theme: on bars, slices and tiles, on see-through shapes and gradients, and in a colour of your own on the ground. The chart follows the visitor's *Increase contrast* setting. | A [high-contrast theme](https://www.plotissimo.com/docs/guide.html#15-themes-and-styling), in which every text reaches 7:1. A `textColor` you give a label is used as you give it. |
| 1.4.11 Non-text contrast | Axis lines reach 3:1 in every theme; gridlines stay light, because the tick labels carry the values. | A [high-contrast theme](https://www.plotissimo.com/docs/guide.html#15-themes-and-styling), in which gridlines and the outlines of shapes reach 3:1 too. |
| 1.4.13 Content on hover or focus | The hover box can be hovered and closes with Escape. | |
| 2.1.1 Keyboard | Every part you can click is reachable with Tab and works with Enter or Space. | A [`popup`](https://www.plotissimo.com/docs/guide.html#14-popups) makes bars, points and bubbles reachable too. |
| 2.4.7 Focus visible | The focused part gets a ring in the text colour, and keeps the focus after a redraw. | |
| 2.3.3 Animation from interactions (AAA) | No transitions when *reduce motion* is switched on. | |
| 2.5.1 Pointer gestures, 2.5.7 Dragging movements | Zoom is off unless you switch it on. With zoom on, the keyboard can zoom and pan, and a reset button shows the whole chart again. | [`zoom: { buttons: true }`](https://www.plotissimo.com/docs/guide.html#zoom-and-pan): buttons to zoom and move the view with a single click or tap. |
| 2.5.8 Target size (minimum) | | `accessibility: { targets: true }` (see *Targets* below): legend items and score card rows of 24 × 24 pixels or more. |
| 3.1.2 Language of parts | The generated description is marked as English (`lang="en"`). | Write your own `accessibility.description` in your page's language. |

**Name and description.** The `<svg>` has `role="img"`, an `aria-label` (the chart's title) and a `<desc>` that
describes it, made from the data: the kind of chart, the title, the axes and a summary per series, e.g. *"Bar chart:
Energy use. Horizontal axis Month, vertical axis Energy (MWh). Rotterdam: 3 values, from 60 to 81."* A pie chart's
description gives the shares, and a Gantt chart's the number of tasks, the period and the statuses. A gauge's gives the
value and its band. A sunburst's names the centre, the number of rings and the segments of the first ring. There is no `<title>` on the chart itself, because browsers would show it as a tooltip
over the whole chart.

```js
const chart = new Plotissimo.BarChart("#c", {
	accessibility: {
		label: "Energy use per month",            // the name (default: the title, else the kind of chart)
		description: "Energy use rose by a third from January to March.",   // or (chart) => text, or null for none
		table: true,                              // the data as tables after the <svg>, for screen readers only
		targets: true,                            // legend items and score card rows 24 × 24 pixels or more
	},
	...
});
chart.describe();     // the automatic description, e.g. to show it as text on the page
chart.dataTable();    // [{caption, columns, rows}]: the data of the visible series, as texts
```

Write your own `description` when the message matters more than the numbers ("Emissions fell 15% since 2023").
`table: true` adds a `<div class="pl-sr-only pl-data-tables">` with one `<table>` per series right after the
`<svg>`. It is hidden on screen (the class `pl-sr-only` in plotissimo.css) and rebuilt on every draw. It needs the
chart to be drawn into a container, such as a `<div>`, not into your own `<svg>`.

**Keyboard.** Parts you can click are reachable with Tab. Bars, points and bubbles are reachable when the chart has
a [`popup`](https://www.plotissimo.com/docs/guide.html#14-popups). Bubbles with `selectable`, points with `labels: "click"`, pie slices, Gantt tasks, sunburst
segments and legend items always are. Each has `role="button"` and an `aria-label` ("Rotterdam · Feb: 72"). In a chart:

| Key | Does |
|---|---|
| Tab / Shift+Tab | to the next / previous chart part (and on to the rest of the page) |
| Arrow keys | to the next / previous part of the same group: the legend, or the rest of the chart (wraps around) |
| Home / End | the first / last part of the group |
| Enter / Space | what a click does: open the popup, select a bubble or slice, zoom into a sunburst or treemap branch |
| Escape | close the popup |

The focused part gets a ring in the text colour (`:focus-visible`); after a redraw (e.g. a toggle with Enter) the
focus stays on the same part.

**Colour and motion.** Use `palette: "colorblind"` ([palette](https://www.plotissimo.com/docs/guide.html#palette-from-javascript)) for colours that people with colour blindness can tell apart, and
do not rely on colour alone: labels, the legend and the popups carry the values. With *reduce motion* switched on in
the operating system (`prefers-reduced-motion`), Plotissimo uses no transitions.

**Text on shapes.** A label on a bar, slice, tile or task is dark or white, whichever has the higher contrast with
the shape's colour, also on a gradient. On a medium colour where neither reaches 4.5:1, the label is black. A Gantt
label over a bar's done part takes the colour that reads there. Values drawn in a colour of their own (a score card's
band colour) are made darker or lighter until they read on the chart's ground (4.5:1).

**Targets.** With `accessibility: { targets: true }`, every legend item and score card row is at least 24 × 24
pixels to click or tap, and they stand at least 24 pixels apart (WCAG 2.5.8, *target size*, level AA in WCAG 2.2).
It is off by default, because it spaces the legend and the score card out a little. It does not make points or
thin bars bigger: they keep the size the data gives them, and with a [`popup`](https://www.plotissimo.com/docs/guide.html#14-popups) the keyboard reaches each one.

**Hover box.** The box with the values stays where it is while it shows the same values, so the pointer can move onto
it, and it stays open while the pointer is on it (WCAG 1.4.13). Escape closes it, also when the mouse opened it; it
stays closed until the pointer moves to other values.

**High contrast.** The [themes](https://www.plotissimo.com/docs/guide.html#15-themes-and-styling) `high-contrast` (black on white) and `high-contrast-dark` (white on black) are made for
low vision. Text has a contrast of 7:1 or more. Series colours stand out from the plot (4.5:1 on white, more on
black) and come in an order that is safe for colour blindness. Every filled shape is outlined in the text colour, and
lines and focus rings are thicker. Labels on shapes get an outline of the opposite kind (light around dark text, dark
around light), so they read on any colour, your own included. A high-contrast theme keeps its own colours, so a
chart's `palette` does not apply.

The chart follows the visitor's system:

| Setting | Does |
|---|---|
| *Increase contrast* (macOS, iOS; `prefers-contrast: more`) | the chart is drawn in `high-contrast`, or `high-contrast-dark` when its theme is dark, and follows the setting when it changes (see below) |
| *Contrast themes* / forced colours (Windows; `forced-colors: active`) | the text, axes, grid and ground take the system's colours, the shapes keep their series colours with an outline in the system's text colour |

To keep the chart's own theme, set `accessibility: { contrast: false }`; `contrast: true` always uses the
high-contrast themes. `chart.themeName()` says which theme is drawn.

**Roles.** A chart with parts you can click, such as a legend, a popup or selectable bubbles, is a group of controls
(`role="group"`, described as a chart). A chart without them is one image (`role="img"`). Every named part has a role.
The visible text inside a part you can click is part of its name, as WCAG 2.5.3 asks, so a screen reader does not read
it twice.

**How we test.** Before each release, every chart on the example pages is checked in Chromium: the contrast of every
text as drawn in every theme, the series colours against the plot, and the two system settings above.
