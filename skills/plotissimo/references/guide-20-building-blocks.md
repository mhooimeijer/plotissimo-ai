<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 20) -->

## 20. Building blocks

**For advanced use.** The classes and functions Plotissimo builds its charts from are available to you too. Use them to:

- create your own chart type (a new series type),
- make a preset: a chart class with your own default settings, such as a `CompanyBarChart` with your house style,
- use a part on its own, such as a scale or a colour function, without drawing a chart.

Import them like the charts: `import { Series, LinearScale } from "plotissimo"`, or use `Plotissimo.Series` with the `<script>` tag.

```js
import { BarChart } from "plotissimo";

// your own preset: a bar chart in your house style
class CompanyBarChart extends BarChart {
	static presets() {
		return { ...BarChart.presets(), palette: ["#0E2A47", "#5BB8E8"], legend: { position: "top" } };
	}
}

new CompanyBarChart("#chart", { series: [{ data: [["Q1", 12], ["Q2", 18]] }] });
```

`CompanyBarChart` takes every `BarChart` option. Options you pass to a chart still take precedence over its preset.

**What is stable.** From 1.0 on, these do not change within a major version (1.x): the chart classes and their
options, the series options, the [events](https://www.plotissimo.com/docs/guide.html#13-events) and [methods](https://www.plotissimo.com/docs/guide.html#12-changing-a-chart-after-drawing) in this guide, the [class names](https://www.plotissimo.com/docs/guide.html#class-names), and the exports
in the table below with the methods and arguments described there. Anything else is internal and may change in any
version, such as methods of the classes that this guide does not name. An option name from before 1.0 that has since been
renamed gives the warning `unknown option "…" is ignored. Did you mean "…"?`. Change it to the name the warning suggests.

| Export | What it is |
|---|---|
| `Chart`, `LineChart`, `BarChart`, `BubbleChart`, `PieChart`, `GaugeChart`, `BulletChart`, `SparklineChart`, `RadarChart`, `SlopeChart`, `HeatmapChart`, `SunburstChart`, `WaterfallChart`, `LimitDiagram`, `SankeyChart`, `HistogramChart`, `PyramidChart`, `IcebergChart`, `BoxPlotChart`, `FunnelChart`, `TreemapChart`, `GanttChart`, `ScatterChart`, `DumbbellChart`, `MarimekkoChart`, `ParetoChart`, `ContourChart`, `SurfaceChart`, `ScoreCardChart`, `CandlestickChart`, `OhlcChart` | the chart and its presets ([chart types](https://www.plotissimo.com/docs/guide.html#3-chart-types)); a preset is a subclass with `static presets()`, as `CompanyBarChart` above |
| `SERIES_TYPES` | the series types by name (`line`, `bar`, …); add a class here to make `type: "<name>"` work |
| `Series`, `LineSeries`, `BarSeries`, `BubbleSeries`, `PieSeries`, `GaugeSeries`, `BulletSeries`, `RadarSeries`, `SlopeSeries`, `HeatmapSeries`, `SunburstSeries`, `WaterfallSeries`, `LimitSeries`, `SankeySeries`, `HistogramSeries`, `PyramidSeries`, `IcebergSeries`, `BoxPlotSeries`, `FunnelSeries`, `TreemapSeries`, `GanttSeries`, `ContourSeries`, `SurfaceSeries`, `ScoreCardSeries`, `CandlestickSeries`, `OhlcSeries` | the series classes; a new series extends `Series` and implements `static defaults()`, `includeDomain()` and `drawData(group, labels)`, and registers its drawn parts with `this.bind(node, part, datum)` for events |
| `ChartElement`, `Title`, `Legend`, `Axis`, `PlotArea` | the key elements; `ChartElement` holds the box model (padding, margin, visibility) |
| `LinearScale`, `BandScale`, `TimeScale`, `createScale`, `niceStep`, `TIME_INTERVALS`, `toTime` | the scales ([scales](https://www.plotissimo.com/docs/guide.html#8-scales)): `map(value)` to a position, `ticks()`, `format(value)`; `niceStep` (1, 2, 2.5 or 5 × a power of ten), the time intervals, a date as milliseconds |
| `arcPath`, `arcExtent`, `polar` | arcs: the path of a pie slice or ring segment, the part of a circle some angles cover, a point at an angle (0 at 12 o'clock, clockwise) |
| `quantile(sorted, q)`, `squarify(items, rect)` | the box plot's quartiles (linear interpolation) and the treemap's layout (`items` with a `value`, `rect` `{x, y, width, height}`; returns `[{item, x, y, width, height}]`) |
| `colorAt`, `parseColor`, `COLOR_SCALES` | colours: the colour at 0–1 along colour stops, a colour as [r, g, b], the heat map's colour scales |
| `drawMarker`, `MARKERS`, `dashArray`, `LINE_STYLES` | markers (circle, square, triangle, star, x, +) and line styles (dash codes) |
| `Popup`, `escapeHtml` | the popup ([popups](https://www.plotissimo.com/docs/guide.html#14-popups)) and text made safe for HTML |
| `createSVGElement`, `SVG_NS`, `spacing` | an SVG element with attributes, the SVG namespace, a spacing value as `{top, right, bottom, left}` |
| `useStyleSheet(href)`, `version` | load or replace the stylesheet; the library's version |
| `setLicenseKey(key)`, `license()`, `previewWatermark(on)` | the page's licence key, its status, and the watermark shown on a development host too ([licence key](https://www.plotissimo.com/docs/guide.html#licence-key)) |
