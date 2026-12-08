<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 1) -->

# Plotissimo user guide

Plotissimo dynamically draws charts using SVG (Scalable Vector Graphics). This guide shows how to create a chart, put
it on a page and edit it, and describes every option you can use to configure each chart. The
[chart types](https://www.plotissimo.com/docs/guide.html#3-chart-types) table lists every chart you can make. For short answers to "how do I …?" questions,
see the [FAQ](https://www.plotissimo.com/docs/faq.html). The principles behind the library are in [design principles](https://www.plotissimo.com/docs/design_principles.html). If you work
with an AI assistant, [AI-assisted development with Plotissimo](https://www.plotissimo.com/docs/ai.html) explains how to give it Plotissimo's documentation.

> This guide describes Plotissimo 1.0.0 (see CHANGELOG.md for the changes).

Contents

1. [Installation](https://www.plotissimo.com/docs/guide.html#1-installation)
2. [Your first chart](https://www.plotissimo.com/docs/guide.html#2-your-first-chart)
3. [Chart types](https://www.plotissimo.com/docs/guide.html#3-chart-types)
4. [Chart options](https://www.plotissimo.com/docs/guide.html#4-chart-options)
5. [Title](https://www.plotissimo.com/docs/guide.html#5-title)
6. [Legend](https://www.plotissimo.com/docs/guide.html#6-legend)
7. [Axes](https://www.plotissimo.com/docs/guide.html#7-axes)
8. [Scales](https://www.plotissimo.com/docs/guide.html#8-scales)
9. [Plot area: grid, zones and reference lines](https://www.plotissimo.com/docs/guide.html#9-plot-area-grid-zones-and-reference-lines)
10. [Series](https://www.plotissimo.com/docs/guide.html#10-series)
11. [Gantt chart](https://www.plotissimo.com/docs/guide.html#11-gantt-chart)
12. [Changing a chart after drawing](https://www.plotissimo.com/docs/guide.html#12-changing-a-chart-after-drawing)
13. [Events](https://www.plotissimo.com/docs/guide.html#13-events)
14. [Popups](https://www.plotissimo.com/docs/guide.html#14-popups)
15. [Themes and styling](https://www.plotissimo.com/docs/guide.html#15-themes-and-styling)
16. [Accessibility](https://www.plotissimo.com/docs/guide.html#16-accessibility)
17. [Export: PNG and SVG](https://www.plotissimo.com/docs/guide.html#17-export-png-and-svg)
18. [Spacing values](https://www.plotissimo.com/docs/guide.html#18-spacing-values)
19. [Troubleshooting](https://www.plotissimo.com/docs/guide.html#19-troubleshooting)
20. [Building blocks](https://www.plotissimo.com/docs/guide.html#20-building-blocks)
21. [Frameworks](https://www.plotissimo.com/docs/guide.html#21-frameworks)


## 1. Installation

Run this in your project folder. If the folder is new and empty, `npm init -y` first creates the `package.json` that
npm needs.

```sh
npm init -y              # only if the folder has no package.json yet
npm install plotissimo
```

The files are then in `node_modules/plotissimo/dist/`:

| File | Use |
|---|---|
| `plotissimo.min.js` | for a `<script>` tag; it creates the global `Plotissimo` |
| `plotissimo.esm.js` | an ES module, for `import` |
| `plotissimo.css` | the stylesheet with the [themes](https://www.plotissimo.com/docs/guide.html#15-themes-and-styling); every chart needs it, or it has no colours |
| `plotissimo.d.ts` | the type definitions, for [code completion](https://www.plotissimo.com/docs/guide.html#code-completion) in editors and for TypeScript |
| `plotissimo.global.d.ts` | the same type definitions, for the global `Plotissimo` that a `<script>` tag creates (method A below) |

Plotissimo has no runtime dependencies and needs no framework. You can load it in three ways. There is code for a
complete HTML page below that you can copy to test each method. Use A to try Plotissimo quickly, B to use `import`
without a build step, and C if your project already uses a bundler such as Vite or webpack.

**A. A `<script>` tag** (the simplest). The page loads the stylesheet and the script, and the script creates the
global `Plotissimo`.

The examples for A and B have two files: an HTML page, and a JavaScript file with your chart code. The HTML page loads
the JavaScript file with a `<script>` tag, here `<script src="charts.js"></script>`. Save both files in the same
folder:

```
my-project/
├── index.html      the page
├── charts.js       your chart code, loaded by index.html
└── node_modules/plotissimo/   (from npm install)
```

```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="utf-8">
	<title>My first chart</title>
	<link rel="stylesheet" href="node_modules/plotissimo/dist/plotissimo.css">
</head>
<body>
	<div id="chart"></div>
	<script src="node_modules/plotissimo/dist/plotissimo.min.js"></script>
	<script src="charts.js"></script>
</body>
</html>
```

```js
// charts.js — the first line gives your editor the types of the global Plotissimo (code completion)
/// <reference types="plotissimo/global" />
new Plotissimo.Chart("#chart", {
	series: [{ type: "line", name: "Rotterdam", data: [[1, 60], [2, 72], [3, 81]] }],
});
```

You can also write the chart code in a `<script>` on the page itself. Editors have no type information there, so you
get no [code completion](https://www.plotissimo.com/docs/guide.html#code-completion) for the options. Keep the code in a separate `.js` file, as above, to get
it. In production, copy `plotissimo.min.js` and `plotissimo.css` from `node_modules/plotissimo/dist/` to your web
server, and change the paths in the `<link>` and `<script>` tags to match.

**B. `import` in your own module, without a bundler.** The page loads your chart code with
`<script type="module" src="src/main.js"></script>`, and an import map tells the browser where to find
`"plotissimo"`. Save the files like this:

```
my-project/
├── index.html      the page
├── src/
│   └── main.js     your chart code, loaded by index.html
└── node_modules/plotissimo/   (from npm install)
```

```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="utf-8">
	<title>My first chart</title>
	<link rel="stylesheet" href="node_modules/plotissimo/dist/plotissimo.css">
	<script type="importmap">
		{ "imports": { "plotissimo": "./node_modules/plotissimo/dist/plotissimo.esm.js" } }
	</script>
	<script type="module" src="src/main.js"></script>
</head>
<body>
	<div id="chart"></div>
</body>
</html>
```

```js
// src/main.js
import { Chart } from "plotissimo";

new Chart("#chart", {
	series: [{ type: "line", name: "Rotterdam", data: [[1, 60], [2, 72], [3, 81]] }],
});
```

- `import` works only in a script with `type="module"`. A module runs after the page has loaded, so its `<script>`
  tag can go in the `<head>`, above the chart's `<div>`.
- Browsers load modules only from a web server (`http://…`), not from a page opened from disk (`file://`). To test
  the page, open it from PhpStorm with *Open In > Browser*, or run `npx serve` in the project folder and open the
  address it prints.
- Load the stylesheet with a `<link>` tag, as above. The line `import "plotissimo/plotissimo.css"` works only with a
  bundler (method C).

**C. With a bundler** (Vite, webpack, Rollup, esbuild). Import Plotissimo in your application's main file, for
example `src/main.js`:

```js
import { BarChart } from "plotissimo";
import "plotissimo/plotissimo.css";   // a bundler includes the stylesheet

new BarChart("#chart", { series: [{ data: [["Q1", 12], ["Q2", 18]] }] });
```

The bundler finds the package in `node_modules` and builds one script and one stylesheet from your code. Your page
needs an element for the chart, such as `<div id="chart"></div>`. The bundler adds the script and the stylesheet.
For Laravel, React, Next.js, Vue, Angular and Svelte, see [frameworks](https://www.plotissimo.com/docs/guide.html#21-frameworks).

### Packs

A pack adds the specialist chart types for one line of work: [ESG](https://www.plotissimo.com/docs/esg-pack.html), [finance](https://www.plotissimo.com/docs/finance-pack.html) and
[trading](https://www.plotissimo.com/docs/trading-pack.html). The packs are in the same npm package, each in a file of its own, so a page loads only
the packs it uses. A pack's charts need a licence key that names the pack (see [licence key](https://www.plotissimo.com/docs/guide.html#licence-key)); without
one they show a watermark, as the core does.

| Pack | `<script>` tag (A) | `import` (B, C) |
|---|---|---|
| ESG | `dist/packs/plotissimo-esg.min.js` | `import esg from "plotissimo/esg"` |
| SDG icons for the ESG wheel (optional) | `dist/packs/plotissimo-esg-sdg-icons.min.js` | `import "plotissimo/esg/sdg-icons"` |
| Finance | `dist/packs/plotissimo-finance.min.js` | `import finance from "plotissimo/finance"` |
| Trading | `dist/packs/plotissimo-trading.min.js` | `import trading from "plotissimo/trading"` |

With a `<script>` tag, load the pack after the core. It registers itself, and its charts are on `Plotissimo`:

```html
<script src="node_modules/plotissimo/dist/plotissimo.min.js"></script>
<script src="node_modules/plotissimo/dist/packs/plotissimo-esg.min.js"></script>
<script>
	new Plotissimo.MaterialityMatrix("#matrix", { series: [{ data: [{ label: "Climate change", x: 7, y: 8 }] }] });
</script>
```

With `import`, register the pack once. Its chart classes come from what `register` returns:

```js
import * as Plotissimo from "plotissimo";
import esg from "plotissimo/esg";

const { MaterialityMatrix } = Plotissimo.register(esg).charts;
new MaterialityMatrix("#matrix", { series: [{ data: [{ label: "Climate change", x: 7, y: 8 }] }] });
```

### Code completion

Your editor can complete chart classes and option names as you type, and show what each option does. With `import`
(B and C), the editor reads the types from the package automatically. With the global `Plotissimo` (A), start your `.js`
file with `/// <reference types="plotissimo/global" />`, as in `charts.js` above. The types describe every chart,
option, event and method. They also know each chart class's default series type. In a `BarChart`, for example, a
series without `type` is a bar series, and a series of another type names it, as in `{type: "line", …}`. To have the
editor also underline mistakes, see [debugging your code](https://www.plotissimo.com/docs/guide.html#debugging-your-code).

If your editor only completes words it has seen in your own files, it is not reading `node_modules`. In PhpStorm,
close the project and open the folder again.

### Security and Content Security Policy

Plotissimo puts every label, name, tooltip and description into the page as text, so data with HTML in it is shown,
not run. A few options do load or insert something, and you should know about them when your charts show data from
your users.

- **Image URLs are loaded as given.** An `image` in a zone or a score card is loaded by the browser
  from the address you pass. If users can set that address, they can make the page send a request to any server.
  Allow only addresses you trust, for instance your own domain or `data:image/` URLs. When a chart is exported as PNG
  or SVG ([export](https://www.plotissimo.com/docs/guide.html#17-export-png-and-svg)), its images are fetched and embedded. Only `http:`, `https:` and `blob:`
  addresses are fetched, without cookies for other sites, and only a response that is an image is embedded.
- **Very deep or cyclic data throws an error.** A tree that contains itself, or is nested thousands of levels deep,
  stops with a `RangeError` instead of hanging. On a server, wrap `renderToSVG` in `try … catch` when the data comes
  from users, so one bad request does not end in an unhandled error:

  ```js
  try {
  	svg = await renderToSVG("sunburst", options);
  } catch (error) {
  	svg = null; // answer with an error message instead
  }
  ```

- **Popup content given as a string is HTML.** Escape untrusted text with `Plotissimo.escapeHtml(value)`, or pass a
  DOM node or `{title, content, actions}` instead. See [popups](https://www.plotissimo.com/docs/guide.html#14-popups).
- **Input sizes are limited.** `fromTable` accepts at most 1,000 columns and 1,000,000 cells
  ([data from a spreadsheet](https://www.plotissimo.com/docs/guide.html#data-from-a-spreadsheet)). `brandFromOffice` refuses a file with more than 10,000 parts or
  a theme over 4 MB, and `brandFromOfficeTheme` ignores text over 512 kB ([auto format](https://www.plotissimo.com/docs/guide.html#auto-format)). Limit the size
  of uploads in your own application as well.

**Content Security Policy.** If your site sends a `Content-Security-Policy` header, it needs these sources for the
charts to work:

| Directive | What to allow | Why |
|---|---|---|
| `style-src` | `'unsafe-inline'`, or `style-src-attr 'unsafe-inline'` and `style-src-elem 'unsafe-inline'` | the charts set colours and sizes in `style` attributes, and the packs and the server output add a `<style>` element |
| `style-src` | the origin of your stylesheet | only when you load one with `Plotissimo.useStyleSheet(href)` from another origin |
| `img-src` | `blob:`, `data:` and the hosts of your image URLs | exported images and images in charts |
| `connect-src` | the hosts of your image URLs | export fetches the images to embed them |
| `script-src` | nothing extra | Plotissimo uses no `eval` |

With Trusted Types switched on, only popup content given as a string inserts HTML. Pass a DOM node, or create the
string with a Trusted Types policy.
