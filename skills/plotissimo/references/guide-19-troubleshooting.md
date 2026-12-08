<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 19) -->

## 19. Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| The chart is black / has no colours | The stylesheet `plotissimo.css` isn't loaded. | Add `<link rel="stylesheet" href="…/plotissimo.css">` to the `<head>`. See [installation](https://www.plotissimo.com/docs/guide.html#1-installation). |
| `Plotissimo: target not found` | The chart is created before its element exists on the page. | Put your `<script>` at the end of `<body>`, after `<div id="chart">`. |
| `Plotissimo: target "…" matches 2 elements` (a warning) | The selector or id is on more than one element. The chart goes into the first one. | Give each chart's element a unique `id`, such as `<div id="sales-chart">`, and pass `"#sales-chart"`. See [your first chart](https://www.plotissimo.com/docs/guide.html#2-your-first-chart). |
| `Plotissimo: unknown series type` | A series' `type` is not one of the series types. | Use a type from [series](https://www.plotissimo.com/docs/guide.html#10-series), such as `type: "line"`, `"bar"`, `"pie"` or `"sankey"`. |
| `Plotissimo: unknown option "titel" is ignored. Did you mean "title"?` (a warning) | The option is misspelled, or comes from another chart library. Plotissimo draws the chart without it. | Use the name the warning suggests, or look the option up in this guide. Add `// @ts-check` as the first line of your `.js` file to see such mistakes in the editor. See [debugging your code](https://www.plotissimo.com/docs/guide.html#debugging-your-code). |
| Labels overlap after changing fonts | The text was measured before the font had loaded. | Draw again once the font has loaded: `document.fonts.ready.then(() => chart.draw());`. `chart.setTheme(…)` also measures again. |
| Some tick labels are missing | When labels would overlap, Plotissimo leaves some out so the rest stay readable. Category names on a horizontal axis are rotated before any are left out. | To always show every label: `axes: { bottom: { labels: { overlap: "show" } } }`. Or make room with fewer ticks (`ticks: { major: { spacing: 120 } }`) or turned labels (`labels: { rotate: -45 }`). See [axes](https://www.plotissimo.com/docs/guide.html#7-axes). |
| Axis bounds are not what you want | Without settings, the range follows the data, rounded outward to a whole step. | Set `min`, `max` or `step` on the axis: `axes: { left: { min: 0, max: 100 } }`. To keep the ends of the data, set `nice: false`. See [axes](https://www.plotissimo.com/docs/guide.html#7-axes). |
| A Gantt chart is taller than `height` | `rowHeight` sets the height from the number of rows. | To keep `height`, set `rowHeight: null`. See [Gantt chart](https://www.plotissimo.com/docs/guide.html#11-gantt-chart). |
| Dates are a day off | Plotissimo handles dates in UTC. A date with a time in another time zone can fall on another day in UTC. | Give dates as `"2026-03-31"` (date only) or as UTC timestamps, such as `Date.UTC(2026, 2, 31)`. See [time scale](https://www.plotissimo.com/docs/guide.html#8-scales). |
| No popup opens | `popup` is not set on the chart, or its function returns `null` for the part you clicked. | Set `popup` on the chart and check `c.part` in it: `popup: (c) => c.part === "bar" ? { title: "…" } : null`. See [popups](https://www.plotissimo.com/docs/guide.html#14-popups). |
| A watermark in the bottom right corner | The page has no valid licence key. The browser console says why. | Call `Plotissimo.setLicenseKey("…")` once per page. See [licence key](https://www.plotissimo.com/docs/guide.html#licence-key). |

For more examples, see the [example pages](https://www.plotissimo.com/examples/index.html) on the site.
