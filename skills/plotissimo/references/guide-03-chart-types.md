<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 3) -->

## 3. Chart types

`Chart` draws any combination of series: lines, bars and the other types in one chart. The other classes are
presets: a `Chart` with default settings that suit one kind of chart. A `BarChart`, for example, is a `Chart` whose
series are bars unless you say otherwise, and whose x axis has categories. You can make a preset of your own, such as
a `CompanyBarChart` in your house style (see [building blocks](https://www.plotissimo.com/docs/guide.html#20-building-blocks)).

| Class | Default series type | What the preset changes |
|---|---|---|
| `Chart` / `LineChart` | `line` | nothing |
| `BarChart` | `bar` | the x scale is a category (band) scale; no vertical gridlines and no ticks on the bottom axis |
| `ScatterChart` | `line` | markers only (filled), linear x and y, a marker shape per series, a [tooltip](https://www.plotissimo.com/docs/guide.html#tooltips) per point, see [Scatter plot](https://www.plotissimo.com/docs/guide.html#scatter-plot) |
| `BubbleChart` | `bubble` | 600 × 600, square plot area, series not clipped, no legend |
| `PieChart` | `pie` | no axes, no plot area background, legend at the right, see [Pie, donut and rings](https://www.plotissimo.com/docs/guide.html#pie-donut-and-rings) |
| `GaugeChart` | `gauge` | 320 × 240, no axes, no legend, see [Gauge](https://www.plotissimo.com/docs/guide.html#gauge) |
| `BulletChart` | `bullet` | rows from the top, value scale from 0, no plot area background, the height follows the rows (`rowHeight` 34), see [Bullet chart](https://www.plotissimo.com/docs/guide.html#bullet-chart) |
| `SparklineChart` | `line` | 120 × 32, fixed size, no axes, legend, title or backgrounds; thin line with only the last point marked, see [Sparkline](https://www.plotissimo.com/docs/guide.html#sparkline) |
| `RadarChart` | `radar` | no axes, legend at the bottom, see [Radar chart](https://www.plotissimo.com/docs/guide.html#radar-chart) |
| `ParetoChart` | `bar` | bars sorted largest first, the cumulative share as a line on a percent axis at the right, a threshold line; see [Pareto chart](https://www.plotissimo.com/docs/guide.html#pareto-chart) |
| `MarimekkoChart` | `mekko` | 100% stacked columns as wide as their share; x and y from 0 to 100; legend at the bottom, see [Variable-width bars and Marimekko](https://www.plotissimo.com/docs/guide.html#variable-width-bars-and-marimekko) |
| `DumbbellChart` | `dumbbell` | horizontal: the categories down the left side (the first at the top), the values along the bottom; legend at the bottom, see [Dumbbell](https://www.plotissimo.com/docs/guide.html#dumbbell) |
| `SlopeChart` | `slope` | no axes or legend, room for the end labels, see [Slope chart](https://www.plotissimo.com/docs/guide.html#slope-chart) |
| `HeatmapChart` | `heatmap` | band × band without gaps, the first row at the top, no ticks or grid, legend at the bottom, see [Heat map](https://www.plotissimo.com/docs/guide.html#heat-map) |
| `ContourChart` | `contour` | linear x and y scales exactly the grid's range, no gridlines, the colour scale in the legend at the bottom, a tooltip with the value under the pointer, see [Contour plot](https://www.plotissimo.com/docs/guide.html#contour-plot) |
| `SurfaceChart` | `surface` | a 3D surface with its own axes (the chart's axes give only their titles), turned by dragging or with the arrow keys, the colour scale in the legend at the bottom, see [Surface plot](https://www.plotissimo.com/docs/guide.html#surface-plot) |
| `SunburstChart` | `sunburst` | no axes, the main branches in the legend at the bottom, see [Sunburst](https://www.plotissimo.com/docs/guide.html#sunburst) |
| `WaterfallChart` | `waterfall` | the x scale is a category (band) scale, the kinds (increase, decrease, total) in the legend at the bottom, see [Waterfall](https://www.plotissimo.com/docs/guide.html#waterfall) |
| `LimitDiagram` | `limit` | the x scale is a category (band) scale, the sources in the legend at the bottom, room at the left and right for the line labels and gap arrows, see [Limit diagram](https://www.plotissimo.com/docs/guide.html#limit-diagram) |
| `SankeyChart` | `sankey` | 760 × 420, no axes, no legend, no plot area background, see [Sankey diagram](https://www.plotissimo.com/docs/guide.html#sankey-diagram) |
| `HistogramChart` | `histogram` | linear x and y scales, no vertical gridlines, a legend only with several series, see [Histogram](https://www.plotissimo.com/docs/guide.html#histogram) |
| `IcebergChart` | `iceberg` | layers above and below a waterline, no axes or legend, see [Iceberg](https://www.plotissimo.com/docs/guide.html#iceberg) |
| `PyramidChart` | `pyramid` | horizontal bars back to back around zero, the first category at the bottom, see [Population pyramid](https://www.plotissimo.com/docs/guide.html#population-pyramid) |
| `CandlestickChart` / `OhlcChart` | `candlestick` / `ohlc` | a time axis without rounding at the ends, no vertical gridlines, a legend only with several series, see [Candlestick and OHLC](https://www.plotissimo.com/docs/guide.html#candlestick-and-ohlc) |
| `BoxPlotChart` | `boxplot` | the x scale is a category (band) scale, a legend only with several series, see [Box plot](https://www.plotissimo.com/docs/guide.html#box-plot) |
| `FunnelChart` | `funnel` | 560 × 360, no axes, no legend, see [Funnel](https://www.plotissimo.com/docs/guide.html#funnel) |
| `TreemapChart` | `treemap` | 720 × 440, no axes, no legend, see [Treemap](https://www.plotissimo.com/docs/guide.html#treemap) |
| `ScoreCardChart` | `scorecard` | 360 × 135, no axes, no legend, see [Score card](https://www.plotissimo.com/docs/guide.html#score-card) |
| `GanttChart` | `gantt` | time scale on x, rows (band scale) on y from the top, stripes, today's line, the height follows the rows, see [section 11](https://www.plotissimo.com/docs/guide.html#11-gantt-chart) |

Options you pass always take precedence over the preset. A series without `type` gets the chart's default type
(`seriesType`). To mix types, such as a line in a bar chart, give a series its own `type` (see
[combinations](https://www.plotissimo.com/docs/guide.html#combinations)).

```js
new Plotissimo.BarChart("#sales", {
	series: [
		{ name: "2025", data: [["Q1", 12], ["Q2", 18], ["Q3", 15], ["Q4", 21]] },
		{ name: "2026", data: [["Q1", 14], ["Q2", 20], ["Q3", 19], ["Q4", 25]] },
	],
});
```
