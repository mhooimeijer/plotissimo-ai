---
name: plotissimo
description: Make charts with the JavaScript charting library Plotissimo - line, bar, pie, Gantt, Sankey, waterfall and the other chart types - from the user's data or description, as a complete HTML page or as code for their project. Use whenever the user asks for a chart, graph or dashboard with Plotissimo, mentions Plotissimo, or asks which chart suits their data.
---

# Plotissimo 1.0.0

## In a chat

This skill is often used in a chat without a project. Then:

- **The documentation is in this skill,** in `references/`: the user guide one chapter per file, the FAQ, the page on
  AI-assisted development and the design principles. Read the file for the topic (search it for a heading such as
  `### Gantt` or `### Live data`) rather than all of them. Wherever the rules below mention
  `node_modules/plotissimo/dist/llms-full.txt` or `plotissimo.d.ts`, use these files:

  - `references/guide-01-installation.md`: User guide, 1. Installation
  - `references/guide-02-your-first-chart.md`: User guide, 2. Your first chart
  - `references/guide-03-chart-types.md`: User guide, 3. Chart types
  - `references/guide-04-chart-options.md`: User guide, 4. Chart options
  - `references/guide-05-title.md`: User guide, 5. Title
  - `references/guide-06-legend.md`: User guide, 6. Legend
  - `references/guide-07-axes.md`: User guide, 7. Axes
  - `references/guide-08-scales.md`: User guide, 8. Scales
  - `references/guide-09-plot-area-grid-zones-and-reference-lines.md`: User guide, 9. Plot area: grid, zones and reference lines
  - `references/guide-10-series.md`: User guide, 10. Series
  - `references/guide-11-gantt-chart.md`: User guide, 11. Gantt chart
  - `references/guide-12-changing-a-chart-after-drawing.md`: User guide, 12. Changing a chart after drawing
  - `references/guide-13-events.md`: User guide, 13. Events
  - `references/guide-14-popups.md`: User guide, 14. Popups
  - `references/guide-15-themes-and-styling.md`: User guide, 15. Themes and styling
  - `references/guide-16-accessibility.md`: User guide, 16. Accessibility
  - `references/guide-17-export-png-and-svg.md`: User guide, 17. Export: PNG and SVG
  - `references/guide-18-spacing-values.md`: User guide, 18. Spacing values
  - `references/guide-19-troubleshooting.md`: User guide, 19. Troubleshooting
  - `references/guide-20-building-blocks.md`: User guide, 20. Building blocks
  - `references/guide-21-frameworks.md`: User guide, 21. Frameworks
  - `references/faq.md`: FAQ
  - `references/ai.md`: AI-assisted development with Plotissimo
  - `references/design-principles.md`: Design principles
- **Give a complete page** the user can save and open: one HTML file that loads the library from the package on
  jsDelivr, with the chart code in a `<script>` at the end of the body:

  ```html
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/plotissimo@1.0.0/dist/plotissimo.css">
  <script src="https://cdn.jsdelivr.net/npm/plotissimo@1.0.0/dist/plotissimo.min.js"></script>
  ```

  For their own site or app, tell the user to install the package (`npm install plotissimo`) and load the files from
  their own server, as the guide's section on loading Plotissimo describes.
- **The watermark.** Without a licence key the charts work fully but show a watermark on a website and in a chat
  preview. A saved page opened from disk, or served from `localhost`, shows none. When the user wants a chart
  without the watermark, for example for a screenshot or a presentation, tell them to save the page and open the file
  from their computer. For their website they need a licence: https://www.plotissimo.com/buy.html. Never make up a
  key.
- **The packs** (ESG, finance, trading) are sold separately; their manuals are at
  https://www.plotissimo.com/docs/esg-pack.html, `finance-pack.html` and `trading-pack.html`. Use a pack chart only
  as its manual describes it.
- **Check the chart** as the rules below say when you can run code; otherwise check every option against the guide
  before you give the page.

## Writing Plotissimo code

Plotissimo is a commercial JavaScript library that draws charts as SVG in the browser, without dependencies or a
framework. Its option names are its own: do not use options of Chart.js, Highcharts, ECharts, D3 or other libraries.

**Check every option against the documentation.** Plotissimo ignores options it does not know: an invented or
misspelled option does nothing, and the console shows `Plotissimo: unknown option "…" is ignored`, often with the name
it probably meant. Before using an option, look it up in the user guide
(`llms-full.txt`) or the type definitions (`node_modules/plotissimo/dist/plotissimo.d.ts`). If the documentation
does not have what the user asks for, say so instead of guessing an option.

**Loading.** Every page needs the stylesheet `plotissimo.css` (without it the chart has no colours) and the script:

- a `<script>` tag: `node_modules/plotissimo/dist/plotissimo.min.js` makes the global `Plotissimo`
  (`new Plotissimo.Chart(…)`); a separate `.js` file can start with `/// <reference types="plotissimo/global" />`
  for the types;
- a module: `import { Chart, BarChart } from "plotissimo";`, with a bundler also `import "plotissimo/plotissimo.css";`.

**A chart.** `new Chart(target, options)`: the target is an element, an id (`"chart"`) or a CSS selector
(`"#chart"`), and must exist when the chart is made. The presets (`LineChart`, `BarChart`, `PieChart`,
`GanttChart`, …) are the same chart with suitable defaults; in a preset a series without `type` gets the preset's
type. Series data is usually `[[x, y], …]` or objects `{ x, y, label }`.

```js
new Plotissimo.Chart("#chart", {
	title: { text: "Energy use" },
	axes: { bottom: { title: "Month" }, left: { title: "Energy", unit: "MWh" } },
	series: [{ type: "line", name: "Rotterdam", data: [[1, 60], [2, 72], [3, 81]] }],
});
```

**Choosing a chart.** Do not guess the chart type: `Plotissimo.suggest(data, { goal })` gives the charts that suit
the data, best first, as `{type, options, score, reason}` with the data already in that chart's format; draw one with
`new Plotissimo[s.type](target, s.options)` (or `renderToSVG(s.type, s.options)` from `plotissimo/server`). The data
can be rows (objects, or arrays with a first row of names), numbers, spreadsheet text, one value, links
(`source`/`target`/value) or a tree. `goal` is what the chart should show: `trend`, `comparison`, `share`,
`distribution`, `relationship`, `ranking`, `change`, `flow`, `hierarchy`, `progress`. For a dashboard, call it per
dataset and use each first suggestion; add or change options afterwards only as the documentation describes them.
When the developer asked for a kind of chart ("stacked by source", "a donut"), use that kind: take the suggestion of
that kind, or build it as the documentation describes. Otherwise check that the first suggestion fits the data and
the question before you use it, and pick another suggestion when it does not.

**Styling.** Do not write CSS or pick colours one by one to match a site or brand; describe the brand and let
Plotissimo derive the rest (greys, the plot's ground, further series colours, all readable):

- a web page or app: `Plotissimo.setDefaults({ theme: "auto" })` once; every chart takes the look of the page around
  it (background, text, fonts, brand colours). Write no chart styling besides it.
- a known brand (the user names colours or fonts, or you read them from a style guide, PDF or logo): give only those
  facts, the main colour first, and invent none. Two to four colours are enough; the rest are derived.
- a chart made on a server (`plotissimo/server`): there is no page to read, so give the facts, or pass the object
  that `Plotissimo.readBrand(element)` gave in the browser.
- a chart for a Word, PowerPoint or Excel document: `brandFromOffice(file)` from `plotissimo/server` reads the
  document's (or its template's) theme: accent colours, text, background and fonts. Use it as the brand, so the chart
  matches the document; do not choose colours of your own.
- the same look again later: `Plotissimo.brandCSS(brand, "acme")` writes it as a theme for the stylesheet; then use
  `theme: "acme"`.

The fields, all optional: `colors` (a list), `background`, `text`, `plotBackground`, `font`, `titleFont`, `dark`,
`adjust` (make your colours readable on the ground too), `extend` (`false`: repeat the colours instead of deriving
more), `auto` (read the page as well; your facts win). No other names (`primaryColor`, `fontFamily`, `palette`, …):
Plotissimo warns about them in the console and ignores them.

For example, a style guide that says *"Primary: Acme Blue #0B5FFF. Secondary: Signal Orange #FF7A00. Headings in
Georgia, body text in Inter. Dark text (#0F172A) on white."* becomes:

```js
Plotissimo.setDefaults({
	brand: {
		colors: ["#0B5FFF", "#FF7A00"],     // primary first; leave out greys and the text colour
		font: "Inter, sans-serif",
		titleFont: "Georgia, serif",
		background: "#ffffff",
		text: "#0F172A",
	},
});
```

After drawing, `chart.brand()` gives the brand the chart was drawn with (with `"auto"`: what was read from the page),
to check the colours and fonts it found before you report the result.

**After drawing.** `chart.update({ series })` replaces the series with new data; `chart.destroy()` when the element
leaves the page (in React, Vue, Angular or Svelte: create the chart after the element is mounted, destroy it on
unmount).

**Dates** are UTC: give them as `"2026-03-31"` or as UTC timestamps.

**Licence key.** `Plotissimo.setLicenseKey("…")` once per page or once when the application starts, not per chart.
Never make up a key. Without a valid key the charts work fully but show a watermark; on development hosts
(`localhost`, `127.0.0.1`, `*.localhost`, `*.local`, `*.test`) there is no watermark.

**Errors.** Plotissimo's messages in the browser console start with `Plotissimo:`. `// @ts-check` as the first line
of a `.js` file makes the editor report misspelled options.

**Check your work.** After writing or changing chart code, run it and read Plotissimo's messages before you report the
chart as done:

- in a browser (or a browser tool you can drive): open the page and read the console for messages starting with
  `Plotissimo:`;
- without a browser: draw the same chart in Node with `renderToSVG(type, options)` from `plotissimo/server` and read
  the warnings it prints; the SVG it returns shows what was drawn. For a pack chart, register the pack first:
  `import * as Plotissimo from "plotissimo"; import esg from "plotissimo/esg"; Plotissimo.register(esg);`, then
  `renderToSVG("macc", options)`.

Fix every `unknown option` warning (use the name it suggests, or look the option up) and every other warning, then run
it again. A chart without warnings is not yet proof that it is right: check that the title, series and values are the
ones the user asked for.

**Documentation.**

- `node_modules/plotissimo/dist/llms-full.txt`, or https://www.plotissimo.com/llms-full.txt: the user guide, the FAQ
  and the design principles in one file; its headings (`## 7. Axes`, `### Bar`, …) lead to each topic;
- `node_modules/plotissimo/dist/plotissimo.d.ts`: every chart, option, event and method, with descriptions;
- https://www.plotissimo.com/examples/: working examples of every chart type.
