<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 15) -->

## 15. Themes and styling

Plotissimo's look is fully customisable, but we provide prebuilt themes you can choose from. To match your site's
look, pick a theme or change the CSS. All colours, fonts and line styles are in
`plotissimo.css`. The script only sets positions and class names.

**Built-in themes:**

| Theme | Looks like |
|---|---|
| `auto` | your own page: its background, text colour, fonts and brand colours (see [auto format](https://www.plotissimo.com/docs/guide.html#auto-format)) |
| `default`, `dark` | light or dark |
| `minimal` | no plot area background or border, a very light grid |
| `blue` | the palette `"blue"` on a blue-tinted light ground, with matching text and gridlines |
| `blue-dark` | the light blues of the palette `"blue-dark"` on a deep navy ground |
| `terminal`, `terminal-amber` | glowing phosphor green (or amber) on black in a monospace font, with scanlines, like an old CRT terminal |
| `high-contrast`, `high-contrast-dark` | for low vision, see [accessibility](https://www.plotissimo.com/docs/guide.html#16-accessibility) |

For the look of an old screen, add `className: "pl-flicker"` to a chart with a terminal theme. It gives short,
irregular dips in brightness and a lighter band rolling down the chart. The dips come at most twice a second, so there is no flash hazard, and never when the visitor has
turned down motion. The CSS variable `--pl-flicker-strength` (0 … 1, default 0.6) sets how strong it is. The
scanlines are a CSS background of the chart, so an [exported](https://www.plotissimo.com/docs/guide.html#17-export-png-and-svg) PNG or SVG does not include them.

```js
new Plotissimo.Chart("#c", { theme: "dark", series: [...] });
chart.setTheme("minimal");
```

**Your own theme**: a theme is a set of CSS variables on `.plotissimo.pl-theme-<name>`. Put them in your own
stylesheet, loaded after `plotissimo.css`, and define only what differs from the default:

```css
.plotissimo.pl-theme-corporate {
	--pl-font: "Inter", sans-serif;
	--pl-plot-bg: #f5f7fb;
	--pl-color-0: #172554;
	--pl-color-1: #f59e0b;
}
```

Then use it with `theme: "corporate"` when you create the chart, or switch to it later:

```js
chart.setTheme("corporate");
```

| Variable | Used for |
|---|---|
| `--pl-font` | all text |
| `--pl-bg` | chart background (also the inside of line markers and the outline of data labels) |
| `--pl-text` | titles, legend, data labels |
| `--pl-muted` | subtitle, tick labels, zone labels |
| `--pl-plot-bg`, `--pl-plot-border` | plot area |
| `--pl-axis` | axis lines, ticks, reference lines |
| `--pl-grid-major`, `--pl-grid-minor` | gridlines |
| `--pl-trend-excluded` | the points a trend leaves out (default the axis colour) |
| `--pl-color-0` … `--pl-color-9` | the series palette (series 11 uses colour 0 again) |
| `--pl-track` | the track behind a single bar (horizontal sparkline): a light shade of `--pl-color-0` |
| `--pl-bullet-previous-outline` | the thin outline of a bullet chart's previous value bar, for contrast with the value bar: `--pl-bg` (white in the light themes) |
| `--pl-slice-line`, `--pl-slice-line-width` | the line around pie and donut slices (default: the chart background, 1.5px); the pie's legend dots get the same line |
| `--pl-quadrant-label`, `--pl-threshold` | the quadrant names and the threshold lines |

### Auto format

Plotissimo can style a chart for you, so it fits the page or brand it is on without writing a theme. The
[auto format example](https://www.plotissimo.com/examples/brand.html) shows the same chart taking the look of four
different pages.

**From the page.** `theme: "auto"` reads the look of the page around the chart and draws the chart in it:

```js
new Plotissimo.Chart("#c", { theme: "auto", series: [...] });
Plotissimo.setDefaults({ theme: "auto" });   // every chart on the page
```

`brand: "auto"` does the same. With `theme: "auto"` and a brand object together, the page is read and the brand's
fields win, as with `brand: { auto: true, ... }` below.

`theme: "auto"` also turns on the `elevated` [effect](https://www.plotissimo.com/docs/guide.html#effects-and-gradients), so the chart has soft shadows and
lifts what's under the pointer. Set `effects` to choose others, or `effects: []` for none:

```js
new Plotissimo.Chart("#c", { theme: "auto", effects: [], series: [...] });   // the page's look, no shadows
```

It reads:

- **background**: the first background colour of the chart's container or one of its parents;
- **text and font**: the container's text colour and font family; the title takes the font of the page's headings
  when that differs;
- **series colours**: brand colours from the CSS variables of common frameworks and design systems (`--brand`,
  `--primary`, `--accent`, `--secondary`, Bootstrap's `--bs-primary`, Material's `--md-sys-color-primary`, …, also in
  Tailwind's `13 110 253` and shadcn's `221 83% 53%` notation), then the colours of links, buttons and headings.
  When none of these has a colour, the background of the page's header or navigation bar, then the page's
  `<meta name="theme-color">`. Greys are left out. A page without brand colours keeps the theme's palette.

**From a few facts.** Give a brand, for instance from a style guide, or from an AI assistant that knows the brand:

```js
new Plotissimo.Chart("#c", {
	brand: {
		colors: ["#0b5fff", "#ff7a00"],    // the main brand colour first
		font: "Inter, sans-serif",
		titleFont: "Georgia, serif",       // optional: the title's font
		background: "#ffffff",
		text: "#111827",
	},
	series: [...],
});
```

Every field is optional; only what you give changes. From the facts the rest is derived: muted text, axis and gridline
greys and the plot's ground from the background and text, and up to ten series colours that go with yours, other hues
at the saturation of your main colour. Muted and normal text get at least 4.5:1 contrast and derived series colours at
least 3:1, as in the built-in themes. Your own colours are used as given; `adjust: true` makes them readable on the
ground too, and `extend: false` repeats them instead of deriving more. On a dark background the chart takes the
`dark` theme for what the brand does not set (status colours, waterfall, score bands); a theme you set yourself stays.

| Field | Meaning |
|---|---|
| `colors` | series colours, the main brand colour first; the rest up to ten are derived. None: the theme's palette |
| `background`, `text` | the chart's ground and text; with either, the greys are derived as well |
| `plotBackground` | the plot area's ground (default the background with a hint of the text colour) |
| `font`, `titleFont` | CSS font families of all text and of the title |
| `dark` | a dark ground (default: worked out from the background) |
| `adjust` | make your colours readable on the ground (default only for a brand read from the page) |
| `extend` | `false`: repeat your colours instead of deriving more |
| `auto` | read the page as well; your facts take precedence, and your colours come first |

A field Plotissimo does not know (such as `primaryColor` or `fontFamily`) and a colour it cannot read give a
warning in the console that names the right field. `{auto: true, colors: ["#22c55e"]}` reads the page and puts your colour first. The `palette` option still takes precedence for
the series colours, and the high-contrast themes keep their own colours (only the fonts are applied).

**Reading and keeping a brand.** `Plotissimo.readBrand(element)` gives what `"auto"` reads, as a brand object, so you
can check or change it before you use it, or pass it to a chart made [on a server](https://www.plotissimo.com/docs/guide.html#on-a-server-node), where no page
can be read. `Plotissimo.brandCSS(brand, "acme")` writes a brand as a theme of your own for your stylesheet, used with
`theme: "acme"`; `Plotissimo.brandVariables(brand)` gives the CSS variables as an object.

```js
const brand = Plotissimo.readBrand(document.querySelector("main"));
console.log(brand);   // {background: "#fdf6e3", text: "#333333", font: "Lato, sans-serif", colors: ["#e11d48", …], dark: false}
chart.setBrand({ ...brand, colors: brand.colors.slice(0, 3) });
```

**From a Word, PowerPoint or Excel document.** Charts for a document can take the document's own look: its theme's
six accent colours (in the order Office's own charts use them), its text and background colours, and its body and
heading fonts. On a server, `brandFromOffice` from `plotissimo/server` reads them from the file (`.docx`, `.pptx`,
`.xlsx`, or a template), a path or its bytes:

```js
import { renderToSVG, brandFromOffice } from "plotissimo/server";

const brand = brandFromOffice("report-template.docx");
// {source: "office", colors: ["#156082", "#e97132", …], text: "#000000", background: "#ffffff",
//  font: '"Aptos", sans-serif', titleFont: '"Aptos Display", sans-serif'}
const svg = await renderToSVG("bar", { brand, width: 600, height: 360, series: [...] }, { background: "white" });
```

Change the template's theme and the charts follow. Where the theme's XML is at hand already (in a browser, or read
by your own zip library), `Plotissimo.brandFromOfficeTheme(xml)` gives the same from `theme1.xml`. The accents are used
as Office uses them; add `adjust: true` to the brand to make light ones readable on the background. The chart's text
uses the document's fonts, so the computer that opens the document (or converts the SVG to PNG) needs them; Office's
own fonts are on every computer with Office. Word keeps a PNG beside an SVG picture for older versions: most document
libraries ask for both.

`brandFromOffice` reads only the file's first theme, and refuses a file with more than 10,000 parts or a theme that
unpacks to more than 4 MB; `brandFromOfficeTheme` ignores text over 512 kB with a console warning. A real Office file
is far below these limits. If your application accepts Office files from its users, also limit the upload size, and
catch the error to tell the user that the file could not be read.

The brand is set as CSS variables on the chart (and its hover box and popup), so it takes precedence over the theme. `"auto"`
reads the page when the chart is first drawn, and again when the page switches between light and dark: when the
visitor's system changes its colour scheme (`prefers-color-scheme`), or when your page changes a class, style or theme
attribute on `<html>` or `<body>` (such as `class="dark"`, `data-theme` or Bootstrap's `data-bs-theme`). The chart is
drawn again only when what it read has changed. A page that fades between its colours is read again when the fade is
over. For any other change of the page's look, call `chart.setBrand("auto")` to read it again.

### Palette from JavaScript

The `palette` option sets the series colours of one chart without CSS. Series without their own `color` take the
colours in order; a list shorter than ten colours repeats.

```js
const chart = new Plotissimo.Chart("#c", {
	palette: ["#172554", "#f59e0b", "#10b981"],
	series: [{ name: "A", data: [...] }, { name: "B", data: [...] }],
});
chart.setPalette(["#0f766e", "#b45309"]);   // other colours
chart.setPalette(null);                     // the theme's palette again
```

The palette is set on the chart's `<svg>` as the variables `--pl-color-0` … `--pl-color-9`, so it takes precedence
over the theme. The series keep these colours in every theme, while backgrounds, text and gridlines still follow the
theme. Choose colours that read well on the backgrounds of the themes you use.

`palette: "colorblind"` (or `chart.setPalette("colorblind")`) takes the Okabe-Ito colours, which people with the
common kinds of colour blindness (red-green, blue-yellow) can tell apart: `#0072B2`, `#E69F00`, `#009E73`,
`#D55E00`, `#CC79A7`, `#56B4E9`, `#F0E442`, `#8C8C8C`.

`palette: "blue"` and `palette: "blue-dark"` are shades of one blue, a calm look for data and technology pages:
`"blue"` for light backgrounds (`#055494`, `#6291C3`, `#003365`, `#347DBD`, `#001638`, `#305B88`), `"blue-dark"`
for dark backgrounds such as the `dark` theme (`#A1C2F1`, `#267ABE`, `#E3EFFD`, `#347DBD`, `#B7D5FA`, `#72A2D8`).
Every colour has at least 3:1 contrast with its background, and light and dark shades alternate so neighbouring
series differ. One hue tells only a few series apart: use them for up to five or six series, or for ordered
categories such as years. For more series, or when colour blindness matters most, use `"colorblind"`.

Which colour applies, from strongest to weakest: a point's `color`, the series' `color`, the `palette` option, the
theme's palette.

### Effects and gradients

**Effects** (chart option `effects`, or `chart.setEffects(...)`) are CSS on top of any theme:

| Effect | Looks like |
|---|---|
| `"elevated"` | shadows under bars, slices, bubbles, Gantt tasks and filled markers, and lifted lines; on hover, a bigger shadow (see below) |
| `"glow"` | a glow in each element's own colour, stronger on hover; made for the dark theme (see below) |

```js
new Plotissimo.BarChart("#c", { theme: "dark", effects: ["elevated", "glow"], series: [...] });
```

- **Elevated.** Each shape casts two shadows down and to the right: a tight one and a soft, wide one. On hover, the
  shadow grows and the fill gets slightly lighter; parts never move, so they keep showing their exact value.
  Treemaps, heat maps and sunbursts get one shadow under the whole map, because their tiles touch, and a lighter tile
  on hover.
- **Glow.** Lines, bars, slices, gauge arcs and markers glow. In treemaps, heat maps and sunbursts, the tile under the
  pointer glows, with a light edge in its colour.
- **Shadow colour.** The theme variable `--pl-shadow` sets it (darker in the dark theme). For a stronger or lighter
  shadow, change its opacity, for example `.plotissimo { --pl-shadow: rgba(15, 23, 42, 0.5); }`.
- **Speed and browsers.** Effects are SVG filters, which each chart makes from the CSS filters in `plotissimo.css` and
  the packs' styles, so they work in every browser, Safari included. They are fine for dozens of shapes but slower
  for many hundreds, so they are off by default. For a chart with hundreds of bars or points, leave them off.
- **Your own filter.** A CSS filter in your own stylesheet, such as
  `.plotissimo .pl-bar { filter: drop-shadow(0 2px 3px rgba(0, 0, 0, .25)); }`, works in Chrome, Edge and Firefox.
  Safari applies no CSS filter function to a shape inside an SVG. For Safari, point it at an SVG `<filter>` of your
  own on the page: `filter: url(#my-shadow)`.

**Gradients** (series option `gradient` on bar, line (area), pie and gauge series) are SVG gradients, because CSS
cannot fill SVG shapes with a gradient. They use the series' colour, which follows the theme and the `palette`
option.

| `gradient` | Meaning |
|---|---|
| `true` | full colour fading to about half |
| `"subtle"`, `"strong"` | a little / a lot of fading |
| `{direction, stops}` | your own: `direction` (`"down"`, `"up"`, `"left"` or `"right"`) is the side with the **full colour**; `stops` is `[[offset, colour, opacity], ...]`, with colour `null` for the series' colour |

Bars are full at their end (also for negative and horizontal bars), areas fade out towards the bottom, pie slices are
full at the edge and lighter towards the middle, a gauge arc is lighter at its start. See `examples/effects.html`.

**[Popups](https://www.plotissimo.com/docs/guide.html#14-popups)** are styled with `.plotissimo-popup` and its parts `.pl-popup-title`, `.pl-popup-body`,
`.pl-popup-actions`, `.pl-popup-action` and `.pl-popup-close`; they use the theme's variables.

**Other styling**: every part has a fixed class name (`pl-title-text`, `pl-tick-label`, `pl-bar`, `pl-line`, ...; see
[class names](https://www.plotissimo.com/docs/guide.html#class-names) below), so you can change anything with CSS:

```css
.plotissimo .pl-line { stroke-width: 3; }
.plotissimo .pl-tick-label { font-size: 12px; }
#sales .pl-bar { fill-opacity: 0.85; }
```

You can also replace the whole stylesheet. `Plotissimo.useStyleSheet("my-charts.css")` loads it, or replaces the one
loaded before. Call `chart.draw()` afterwards, so the text is measured with the new fonts.

### Class names

All classes start with `pl-` and are part of the stable API.

| Element | Classes |
|---|---|
| root `<svg>` | `plotissimo`, `pl-theme-<name>`, extra `className` |
| chart background | `pl-chart-bg` |
| every element group | `pl-element`, `pl-<kind>` (`pl-title`, `pl-legend`, `pl-axis`, `pl-plot-area`), plus `pl-hidden` when hidden; its background rectangle `pl-bg` |
| title | `pl-title-text`, `pl-subtitle-text` |
| legend | `pl-legend-title`, `pl-legend-item`, `pl-legend-symbol`, `pl-legend-label`; an item of a hidden series or category `pl-off` |
| axis | `pl-axis-bottom` / `-left` / `-top` / `-right`, `pl-axis-line`, `pl-tick pl-tick-major`, `pl-tick pl-tick-minor`, `pl-tick-label`, `pl-axis-title` |
| plot area | a stripe `pl-stripe` (in `pl-stripes`); a fill `pl-fill` plus its own `className`, its label `pl-fill-label`; a reference line `pl-ref-line`, its label `pl-ref-line-label`, or its badge outside the plot area `pl-ref-badge` (`pl-ref-badge-bg`, `pl-ref-badge-text`, `<className>-badge`); an annotation `pl-annotation` (`pl-annotation-box`, `pl-annotation-text`, `pl-annotation-line`, `pl-annotation-arrow`) |
| gantt | `pl-gantt-task` (`pl-gantt-status-<status>`, `pl-gantt-dashed`, `pl-gantt-milestone`, `pl-gantt-open-start`, `pl-gantt-open-end`), `pl-gantt-bar`, `pl-gantt-progress`, `pl-gantt-diamond`, `pl-gantt-label` (`pl-gantt-label-inside` / `-outside`), `pl-gantt-group-divider`, `pl-gantt-group-header` (`pl-gantt-group-<group>`), `pl-gantt-group-icon`, `pl-gantt-group-label`, `pl-gantt-row-icon`, `pl-gantt-link` (`pl-gantt-link-fs` / `-ss` / `-ff` / `-sf`, `pl-gantt-link-conflict`), `pl-gantt-link-line`, `pl-gantt-link-arrow`, `pl-legend-gantt`; today `pl-today`, the past `pl-past` |
| pie | `pl-pie-slice` (`pl-selected`), `pl-pie-arc`, `pl-pie-label` (`pl-pie-label-inside` / `-outside`), `pl-pie-leader`, `pl-pie-center`, `pl-pie-center-label`, `pl-pie-center-sublabel`, `pl-pie-empty`, `pl-legend-pie` |
| gauge | `pl-gauge` (`pl-gauge-rounded`), `pl-gauge-track`, `pl-gauge-band` (`pl-gauge-band-outside`), `pl-gauge-value`, `pl-gauge-target`, `pl-gauge-tick` (`-major`, `-minor`), `pl-gauge-tick-label`, `pl-gauge-needle`, `pl-gauge-hub`, `pl-gauge-value-text`, `pl-gauge-label`, `pl-legend-gauge` |
| bullet | `pl-bullet`, `pl-bullet-range` (`pl-bullet-range-0` darkest … `-4` lightest), `pl-bullet-bar` (`pl-bullet-negative`), `pl-bullet-previous`, `pl-bullet-target`, `pl-bullet-label`; legend `pl-bullet-legend-<n>`, `pl-legend-bullet-range` |
| radar | `pl-radar-grid`, `pl-radar-ring`, `pl-radar-spoke`, `pl-radar-category`, `pl-radar-tick-label`, `pl-radar-area` (`pl-radar-no-fill`), `pl-radar-point`, `pl-radar-label`, `pl-legend-radar` |
| slope | `pl-slope-chart`, `pl-slope-column`, `pl-slope-column-name`, `pl-slope-item` (`pl-slope-up` / `-down` / `-flat`, `pl-slope-better` / `-worse`), `pl-slope-line`, `pl-slope-point`, `pl-slope-label` (`pl-slope-label-middle`) |
| effects | on the root `<svg>`: `pl-effects-elevated`, `pl-effects-glow` (chart option `effects`); shadow colour `--pl-shadow` |
| heat map | `pl-heatmap-cell` (`pl-heatmap-empty`), `pl-heatmap-rect`, `pl-heatmap-label`, `pl-legend-heatmap`, `pl-legend-heatmap-scale` |
| sunburst | `pl-sunburst`, `pl-sunburst-segment` (`pl-sunburst-depth-<n>`, `pl-sunburst-branch`), `pl-sunburst-arc`, `pl-sunburst-label`, `pl-sunburst-center` (`pl-sunburst-zoomed`), `pl-sunburst-center-disc`, `pl-sunburst-center-label`, `pl-sunburst-area`, `pl-sunburst-area-label`, `pl-legend-sunburst` |
| popup (HTML) | `plotissimo-popup`, `pl-theme-<name>`, `pl-popup-close`, `pl-popup-content`, `pl-popup-title`, `pl-popup-body`, `pl-popup-actions`, `pl-popup-action` |
| waterfall | `pl-waterfall-bar` (`pl-waterfall-increase` / `-decrease` / `-total`), `pl-waterfall-connector`, `pl-waterfall-label` (`pl-waterfall-label-inside`) |
| limit diagram | `pl-limit-link` (`pl-limit-bottleneck`, `pl-limit-next-bottleneck`), `pl-limit-segment` (`pl-limit-source-<n>`, `pl-limit-other`), `pl-limit-capacity`, `pl-limit-actual`, `pl-limit-planned`, `pl-limit-flow`, `pl-limit-line` (`pl-limit-line-level` / `-limit` / `-limit-planned`), `pl-limit-line-label`, `pl-limit-gap`, `pl-limit-gap-label`, `pl-limit-label` (`pl-limit-label-inside`, `pl-limit-capacity-label`, `pl-limit-bottleneck-label`) |
| Sankey | `pl-sankey-node`, `pl-sankey-rect`, `pl-sankey-label`, `pl-sankey-link`; while one is in focus `pl-sankey-focus` and `pl-sankey-active` |
| histogram | `pl-histogram-bar`, `pl-histogram-label` |
| box plot | `pl-boxplot`, `pl-boxplot-box`, `pl-boxplot-median`, `pl-boxplot-mean`, `pl-boxplot-whisker`, `pl-boxplot-cap`, `pl-boxplot-outlier`, `pl-boxplot-point` |
| funnel | `pl-funnel-stage`, `pl-funnel-shape`, `pl-funnel-label` (`pl-funnel-label-inside`) |
| treemap | `pl-treemap-tile` (`pl-treemap-leaf` / `pl-treemap-branch`, `pl-treemap-open`), `pl-treemap-rect`, `pl-treemap-header`, `pl-treemap-label`, `pl-treemap-value`, `pl-treemap-back` |
| score card | `pl-scorecard`, `pl-scorecard-ring` (`pl-scorecard-main`, `pl-scorecard-rounded`), `pl-scorecard-track`, `pl-scorecard-value`, `pl-scorecard-row`, `pl-scorecard-label` (`-main`), `pl-scorecard-value-text` (`pl-scorecard-value-main`), `pl-scorecard-flag`, `pl-scorecard-footer`, `pl-scorecard-range`, `pl-scorecard-image`, `pl-scorecard-icon`; bands `pl-score-low` / `-medium` / `-high`, a missing score `pl-score-missing` |
| filter bar (HTML) | `plotissimo-filter`, `pl-theme-<name>`, `pl-filter-search`, `pl-filter-chips`, `pl-filter-title`, `pl-filter-chip` (`aria-pressed`), `pl-filter-swatch`, `pl-filter-icon`, `pl-filter-count`, `pl-filter-clear` |
| series | `pl-series`, `pl-series-<type>`, `pl-series-<index>`, `pl-color-<n>` (palette colour), `pl-off` when hidden; parts: `pl-line`, `pl-area`, `pl-point` (with `pl-marker pl-marker-<shape>`, `pl-marker-filled`), `pl-bar`, `pl-bubble`, `pl-data-label`; a selected part `pl-selected` |

Series colours come from CSS variables: the theme defines `--pl-color-0` … `--pl-color-9`; `pl-color-<n>` sets
`--pl-c` for a series, and its parts use `var(--pl-c)`. A series option `color` sets `--pl-c` itself.

**Colours in options take precedence over the theme.** A series `color`, a point `color` and a zone `color` are
fixed and do not change with the theme. Leave them out to use the theme's colours.
