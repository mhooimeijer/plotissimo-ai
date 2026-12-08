<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 13) -->

## 13. Events

To respond when someone clicks or hovers over a part of the chart, register a handler with `chart.on(type, handler)`.
Remove it with `chart.off(type, handler)`. Handlers keep working after a redraw.

```js
chart.on("series:point:click", (c) => console.log(c.datum.series.options.name, c.datum.datum));
chart.on("legend:item:click", (c) => { c.preventDefault(); /* the series is not toggled */ });
chart.on("axis.bottom:tick-label:click", (c) => console.log(c.datum.label));
```

**Event names** are `<element>:<part>:<DOM event>`, or `<element>:<DOM event>` for anywhere in the element. The
element is the title, legend, an axis, the plot area or the series. The part is what was clicked or hovered inside it,
such as a `point` or a `bar`. For example, `series:bar:click` is a click on a bar.

| Element | Parts |
|---|---|
| `title` | `text`, `subtitle` |
| `legend` | `item` |
| `axis.bottom`, `axis.left`, `axis.top`, `axis.right` | `line`, `tick`, `tick-label`, `title` |
| `plotArea` | `background`, `fill`, `fill-label`, `line`, `badge`, `category` (radar) |
| `series` | `point`, `line`, `area` (line); `bar`; `bubble`, `circle` (bubble); `task` (gantt); `slice`, `center` (pie); `gauge` (gauge); `bullet` (bullet); `point`, `area` (radar); `item` (slope); `cell` (heat map); `segment`, `center` (sunburst) |

DOM events: `click`, `dblclick`, `contextmenu`, `mouseenter`, `mouseleave`, `mouseover`, `mouseout`, `mousemove`,
`mousedown`, `mouseup`, `pointerdown`, `pointerup`, `pointermove`, `keydown`, `keyup`, `focusin`, `focusout`,
`touchstart`, `touchend`, `wheel`.

**The handler's argument** (`c`):

| Field | Meaning |
|---|---|
| `chart`, `element`, `part`, `node`, `event`, `type` | where it happened |
| `datum` | the data of the part, e.g. `{datum, index, series}` for a point or bar (`datum` is the point as you gave it), `{item, name, visible}` for a legend item, `{value, label}` for a tick label |
| `preventDefault()` | skip the built-in behaviour (legend toggle, show label, select bubble, zoom into a branch) |
| `stopPropagation()` | stop handlers of enclosing parts |

Each chart type in [series](https://www.plotissimo.com/docs/guide.html#10-series) names its own parts and what `c.datum` holds for them, such as `c.part`
`"cell"` with `{value, color, …}` in a heat map.

**Chart events** (no DOM event): `beforeLayout`, `afterLayout`, `beforeDraw`, `afterDraw`, `visibilityChange`,
`seriesToggle`, `selectionChange` (bubbles), `zoom` (in a sunburst or treemap, and in charts with axes, where it gives
`{x, y}`; see [Zoom and pan](https://www.plotissimo.com/docs/guide.html#zoom-and-pan)), `statusToggle` (gantt), `sliceToggle` (pie), `filterChange`, `taskToggle`,
`branchToggle`, `view`, `popupOpen`, `popupClose`.
