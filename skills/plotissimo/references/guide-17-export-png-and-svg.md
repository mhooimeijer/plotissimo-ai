<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 17) -->

## 17. Export: PNG and SVG

```js
await chart.download();                          // chart-title.png (2 pixels per chart pixel)
await chart.download({ format: "svg" });         // chart-title.svg
await chart.download({ format: "png", filename: "emissions.png", dpi: 300, background: "white" });   // for print
const svgText = chart.toSVG();                   // a stand-alone SVG document (a string)
const blob = await chart.toPNG({ scale: 2 });    // a PNG Blob, e.g. to upload
button.addEventListener("click", () => chart.copy());   // on the clipboard, to paste into Word or PowerPoint
```

| Option | Default | Description |
|---|---|---|
| `format` | `"png"` | `download()` only: `"png"` or `"svg"` |
| `filename` | from the title | `download()` only; `download()` returns the name |
| `scale` | `2` | PNG only: pixels per chart pixel (2 is sharp on most screens and in documents) |
| `dpi` | none | PNG only, instead of `scale`: dots per inch, where a chart pixel is 1/96 inch; `300` for print (see below) |
| `background` | none; `copy()`: `"white"` | a colour behind the chart, such as `"white"`; `null` keeps it transparent (see below) |
| `styles` | `true` | `false`: the SVG keeps only the class names, for use with plotissimo.css |
| `svg` | `true` | `copy()` only: `false` puts only the PNG on the clipboard |

With `dpi: 300`, a chart 640 pixels wide becomes 2000 pixels, 6.7 inch (17 cm) wide in a document. Every PNG carries
its resolution (`dpi`, or 96 × `scale`), so Word, PowerPoint and print programs place it at the chart's own size. A
chart with its own background (`background: true`, the default) already has the theme's; `copy()` puts white behind
a chart without one, so its axes stay readable on a dark slide.

**Copy into Office.** To paste a chart into Word, PowerPoint, Excel, LibreOffice or Google Docs, call
`chart.copy(options)` and paste with Ctrl+V / ⌘V. It puts a PNG on the clipboard, and also the SVG in browsers that
allow it (Chrome, Edge). Office programs paste the PNG, because browsers cannot give them a vector image through the
clipboard. The PNG has the chart's own size, so give it a `dpi` or `scale` that is sharp enough. `copy()` resolves to
the formats copied (`["png"]` or `["png", "svg"]`). Browsers only allow the clipboard after a click or key press, and
only on https pages and `localhost`. Call it in a click handler, as in the example above. Otherwise it rejects.

For a vector image in Word or PowerPoint, use `download({format: "svg"})` and insert the file (Insert > Pictures).
Convert to Shape then makes it editable.

The export shows what you see: the current [theme](https://www.plotissimo.com/docs/guide.html#15-themes-and-styling), [palette](https://www.plotissimo.com/docs/guide.html#palette-from-javascript),
[gradients and effects](https://www.plotissimo.com/docs/guide.html#effects-and-gradients), hidden series and [zoom](https://www.plotissimo.com/docs/guide.html#zoom-and-pan), and the watermark when the
page has no valid [licence key](https://www.plotissimo.com/docs/guide.html#licence-key). [Popups](https://www.plotissimo.com/docs/guide.html#14-popups) are not part of the chart and are not exported. The SVG
carries the styles inline, as the browser computed them, so it looks the same without plotissimo.css, for example in
a document or a drawing program. It uses the theme's font names. A web font that is not installed on the computer
that opens the SVG falls back to another font. To keep the font, export a PNG, where the text is already drawn, or
install the font on that computer. `toPNG()`, `download()` and
`copy()` need a browser; `toSVG()` works in any DOM.

**Images** (plot area zones with an `image`). `download()` fetches them from their URL and embeds them in the PNG
and the SVG file. An image from another site needs CORS there. Otherwise it is not embedded: a PNG shows nothing
there, and an SVG file keeps its address. Serve such images from your own site, or use `data:` URLs. `toSVG()` returns its text at once, so it cannot fetch and keeps each
image's full address. Use `data:` URLs for a stand-alone `toSVG()` text.

### On a server (Node)

To put charts in reports made on a server (Word or PDF generators, e-mail, static sites), draw them without a browser
with `renderToSVG` from `plotissimo/server`. It draws the chart in a simulated DOM, [jsdom](https://github.com/jsdom/jsdom),
which your project installs, so Plotissimo itself keeps no dependencies:

```sh
npm install plotissimo jsdom
```

Save the code as `report.mjs` (or add `"type": "module"` to your `package.json`), so that Node runs it as an ES
module, and run it with `node report.mjs`.

```js
import { renderToSVG } from "plotissimo/server";
import * as Plotissimo from "plotissimo";
import { writeFileSync } from "node:fs";

Plotissimo.setLicenseKey(process.env.PLOTISSIMO_LICENSE_KEY);   // see below

const svg = await renderToSVG("bar", {               // a chart class (Plotissimo.BarChart) or its name, also a registered pack's ("macc")
	width: 640, height: 400,                          // the size in pixels (default 640 × 400)
	title: { text: "Energy use" },
	series: [{ name: "2026", data: [["Q1", 60], ["Q2", 72], ["Q3", 81]] }],
}, { background: "white" });
writeFileSync("energy.svg", svg);
```

It returns the stand-alone SVG text, as `chart.toSVG()` does in a browser. The styles of `plotissimo.css` (themes,
palettes) are inline, so it looks the same anywhere. Settings (the third argument):

| Setting | Default | Description |
|---|---|---|
| `background` | none | a colour behind the chart, e.g. `"white"` |
| `document` | a jsdom document | a DOM document of your own to draw in (jsdom or another DOM with `getComputedStyle`) |
| `css` | `plotissimo.css` | a stylesheet of your own instead |

**[Licence key](https://www.plotissimo.com/docs/guide.html#licence-key).** Set it on the server as on a page, before the charts: `Plotissimo.setLicenseKey(key)`. Import
`plotissimo` next to `plotissimo/server`; `renderToSVG` waits for the check. A server has no domain to check, so any
valid, unexpired key removes the watermark there. The [licence terms](https://www.plotissimo.com/legal/licence.html)
limit its use to the application of the licensed domain. Without a valid key, the charts show the watermark, because a
server is not a development host. `Plotissimo.license().server` is `true` once `plotissimo/server` is imported.

What differs from a browser:

- The chart is an image, with no animation, tooltips, popups or resizing. `responsive` is off, so it is exactly
  `width` × `height`.
- Text is measured with an estimate, from the font size, weight and family the stylesheet gives it and the width of
  each character. A label can sit a few pixels differently, wrap onto two lines, or be cut off a letter earlier or
  later. Check the result once, and leave a little room, such as a slightly wider chart, where it matters.
- Images in plot area zones keep their address. Use `data:` URLs for a file that stands alone.
- One jsdom document is made per process and reused. After the first chart, each takes a few milliseconds.

**PNG.** Convert the SVG with a converter of your choice, e.g. [resvg-js](https://github.com/thx/resvg-js):

```js
import { Resvg } from "@resvg/resvg-js";
const png = new Resvg(svg, { fitTo: { mode: "zoom", value: 2 }, font: { loadSystemFonts: true } }).render().asPng();
writeFileSync("energy.png", png);
```
