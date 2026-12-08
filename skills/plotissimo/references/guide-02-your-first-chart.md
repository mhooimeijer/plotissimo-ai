<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 2) -->

## 2. Your first chart

This example uses the global `Plotissimo` from method A in [installation](https://www.plotissimo.com/docs/guide.html#1-installation). To try it, put the code
between the `<script>` tags into `charts.js`. A's page already has the `<div id="chart">`. With `import` (methods B
and C), write `new Chart(…)` instead of `new Plotissimo.Chart(…)`.

```html
<div id="chart"></div>
<script>
	const chart = new Plotissimo.Chart("#chart", {
		title: { text: "Energy use", subtitle: "2026" },
		axes: {
			bottom: { title: "Month" },
			left: { title: "Energy", unit: "MWh" },
		},
		series: [
			{ type: "line", name: "Rotterdam", data: [[1, 60], [2, 72], [3, 81], [4, 77]] },
			{ type: "line", name: "Utrecht", data: [[1, 40], [2, 45], [3, 52], [4, 61]] },
		],
	});
</script>
```

- The first parameter is the **target**: the element the chart goes into, usually found by its `id` (here
  `<div id="chart">`). Write it as `"chart"` or `"#chart"`, as any other CSS selector (such as `".dashboard .chart"`),
  or pass the element itself (`document.getElementById("chart")`). If a selector matches several elements, the chart
  goes into the first one, and the browser console shows a warning. Give each chart's element a unique `id` to avoid
  this. Plotissimo adds an `<svg>` to the element. If the
  target is an `<svg>` itself, the chart is drawn in it.
- If the code and options contain no errors, the chart is drawn straight away. If nothing appears, see
  [debugging your code](https://www.plotissimo.com/docs/guide.html#debugging-your-code) below.
- The chart fills the width of its container and keeps its proportions. `width` and `height` set those proportions
  and the coordinate system (see [chart options](https://www.plotissimo.com/docs/guide.html#4-chart-options)). For a fixed size, or a chart that fills a
  dashboard tile, see [chart sizes](https://www.plotissimo.com/docs/guide.html#chart-sizes).
- Each series gets the next colour from the [theme's](https://www.plotissimo.com/docs/guide.html#15-themes-and-styling) palette, and an entry in the
  [legend](https://www.plotissimo.com/docs/guide.html#6-legend). To choose the colours yourself, see [palette](https://www.plotissimo.com/docs/guide.html#palette-from-javascript).

### Debugging your code

Look in two places:

1. **The editor, while you type.** Make `// @ts-check` the first line of your `.js` file, above the
   `/// <reference …>` or `import` line from [installation](https://www.plotissimo.com/docs/guide.html#1-installation). Your editor (PhpStorm, VS Code, …) then
   underlines mistakes, shows the reason when you hover over them, and lists them in its problems view (in PhpStorm:
   View > Tool Windows > Problems). It catches:
   - a misspelled option, such as `titel` ("did you mean to write 'title'?"), or a misspelled chart class (`BarChar`);
   - the wrong kind of value, such as a number where text is expected (`unit: 5`).

   Without `// @ts-check`, the editor still completes the options, but it may not report these mistakes. The check
   only works in a separate `.js` file. Editors do not check code inside a `<script>` on an HTML page, so move the
   chart code into a `.js` file, as in [installation](https://www.plotissimo.com/docs/guide.html#1-installation). Within one object, the editor may show one
   problem at a time. When you fix it, the next one appears.
2. **The browser, when the page runs.** Open the developer tools and look at the Console. In Chrome, Edge and
   Firefox, press F12 (Cmd+Option+I on a Mac). In Safari, press Cmd+Option+C after turning on Settings > Advanced >
   "Show features for web developers". Plotissimo's messages start with `Plotissimo:`.
   - An **error** stops the chart, for example `Plotissimo: target not found: #chart` (see
     [troubleshooting](https://www.plotissimo.com/docs/guide.html#19-troubleshooting)).
   - A **warning** does not stop it. An example is a target that matches several elements. The warning says what to
     change.

   A misspelled or unknown option also gives a warning, with the name Plotissimo thinks you meant:
   `Plotissimo: unknown option "titel" is ignored. Did you mean "title"?` The chart is drawn without that option. The
   editor check in step 1 finds these mistakes while you type.

### Licence key

Plotissimo is commercial software. When you buy a licence, N2 Management B.V. sends you a **licence key**. Set it
once per page, before or after the charts are made, for example at the top of `charts.js`:

```js
Plotissimo.setLicenseKey("eyJ2IjoxLCJwcm9kdWN0Ijoi…");
```

With `import`, write `import { setLicenseKey } from "plotissimo";` and call `setLicenseKey("…")`. In a framework,
call it once when the application starts (see [frameworks](https://www.plotissimo.com/docs/guide.html#21-frameworks)). You can also set the key before the
library's script loads, in a `<script>` tag above the one that loads `plotissimo.min.js`:
`<script>window.PLOTISSIMO_LICENSE_KEY = "…";</script>`.

Without a valid licence key, charts work fully but show a small watermark in the bottom right corner. The browser
console says once why the key was not accepted (no key, expired, another domain, …). `Plotissimo.license()` (see
below) gives the same reason in your code. The watermark is the
Plotissimo emblem (the "P" with the robot), with "Plotissimo · unlicensed" and "www.plotissimo.com" on two lines
beside it.

There is no watermark on development hosts: `localhost`, `127.0.0.1`, `*.localhost`, `*.local`, `*.test` and pages
opened from disk. A frame without a host name of its own, such as `<iframe srcdoc>`, does show it.

| Chart height | Emblem |
|---|---|
| 300 px and higher | 44 px |
| 200 px and higher | 32 px |
| 120 px and higher | 22 px |
| below 120 px (such as sparklines) | smaller |

Charts of 120 px and higher keep a strip at the bottom for the watermark, so it covers nothing. On smaller charts, it
lies on top, with its text outlined in the background colour.

To see the watermark on a development host as a customer's site would show it, call
`Plotissimo.previewWatermark(true)`, or set `window.PLOTISSIMO_PREVIEW_WATERMARK = true` before the script loads. This
can only turn the watermark on. A valid key still removes it. `examples/licence.html` has a switch for it and a field
to try a key.

**How the key is checked.** The check runs in the browser and never contacts a server. N2 Management B.V. signs the
key, and the library checks:

- the signature;
- the domain: the key names the page's host, such as `www.example.com`, or `*.example.com` for every subdomain;
- the version: a licence covers every minor version released up to its "updates until" date, with all their patch
  versions, so security fixes need no renewal;
- for a subscription, the end date.

The check uses the browser's cryptography, which works only on `https` pages and on development hosts. On a plain
`http` page, the key cannot be checked and the watermark shows, so serve your site over `https`.

**Packs.** A pack is an extra set of chart types, licensed separately. Its charts also need the pack in your key. Each
pack in the key has its own "updates until" date. If you stop renewing a pack, your next key still names it, with the
date you paid up to. The versions of the pack released up to then keep working; a later version shows the watermark.

`Plotissimo.license()` returns the page's licence status: `{status: "none" | "pending" | "valid" | "invalid", reason,
licensee, plan, domains, updatesUntil, packs, packsUntil, expires, development}`. `packsUntil` gives, per pack, the
date its versions are covered up to.
