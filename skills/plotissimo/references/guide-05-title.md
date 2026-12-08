<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 5) -->

## 5. Title

```js
title: { text: "Energy use", subtitle: "2026", align: "left", span: "plot" }
```

| Option | Default | Meaning |
|---|---|---|
| `text` | `""` | the title; also the name screen readers give the chart ([accessibility](https://www.plotissimo.com/docs/guide.html#16-accessibility)) |
| `subtitle` | `""` | a second, smaller line |
| `position` | `"top"` | `"top"` or `"bottom"` |
| `align` | `"center"` | `"left"`, `"center"`, `"right"` |
| `span` | `"chart"` (pie and donut: `"plot"`) | `"chart"`: aligned with the full width; `"plot"`: aligned with the plot area (a pie: centred over the pie, not over the pie and its legend) |
| `gap` | `2` | pixels between title and subtitle |
| `padding` | `[4, 0, 8, 0]` | |

A title without text and subtitle takes no space.
