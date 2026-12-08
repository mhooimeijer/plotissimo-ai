<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 21) -->

## 21. Frameworks

Plotissimo needs no special plugin or wrapper for your framework. A chart works the same way everywhere, in four steps:

1. Create the chart (`new BarChart(element, options)`) **after** its element is on the page.
2. When the data changes, call `chart.update({ series })`. The new series replace the old ones (see [changing a chart](https://www.plotissimo.com/docs/guide.html#12-changing-a-chart-after-drawing)).
3. When the element leaves the page, call `chart.destroy()`. This removes the chart and everything that belongs to it.
4. Call `setLicenseKey(…)` **once**, when your application starts, not for every chart (see [licence key](https://www.plotissimo.com/docs/guide.html#licence-key)).

Below you'll find a working example for Laravel, React, Next.js, Vue, Angular and Svelte. We tested each one in a new project of that framework.

Plotissimo can be imported on a server (server-side rendering), because the import does not need a `document`.
Creating a chart does, so create charts in the browser only. For chart images made on a server, see
[on a server](https://www.plotissimo.com/docs/guide.html#on-a-server-node).

### Laravel

Laravel builds its scripts with Vite (`resources/js/app.js`). Install the package in the Laravel project:

```sh
npm install plotissimo
```

In `resources/js/app.js`, set the licence key and add one rule: every element with `data-plotissimo` becomes a chart,
with its options from the controller as JSON.

```js
import * as Plotissimo from "plotissimo";
import "plotissimo/plotissimo.css";

// the key in .env: VITE_PLOTISSIMO_KEY=… (Vite passes variables that start with VITE_ to the browser)
if (import.meta.env.VITE_PLOTISSIMO_KEY) {
	Plotissimo.setLicenseKey(import.meta.env.VITE_PLOTISSIMO_KEY);
}

// <div data-plotissimo="BarChart" data-options='{…}'> becomes a chart
document.querySelectorAll("[data-plotissimo]").forEach((element) => {
	const ChartClass = Plotissimo[element.dataset.plotissimo];
	new ChartClass(element, JSON.parse(element.dataset.options));
});
```

The controller builds the options as a PHP array, for example from the database:

```php
public function show()
{
	$quarters = ['Q1' => 60, 'Q2' => 72, 'Q3' => 81, 'Q4' => 68];

	return view('energy', [
		'energy' => [
			'title' => ['text' => 'Energy use'],
			'axes' => ['left' => ['title' => 'Energy', 'unit' => 'MWh']],
			'series' => [[
				'name' => '2026',
				'data' => collect($quarters)->map(fn ($value, $quarter) => [$quarter, $value])->values(),
			]],
		],
	]);
}
```

The Blade view puts them on the element with `@json`:

```blade
<head>
	@vite(['resources/js/app.js'])
</head>
<body>
	<div data-plotissimo="BarChart" data-options='@json($energy)'></div>
</body>
```

- Use single quotes around `@json(…)`. `@json` escapes quotes, `<`, `>` and `&` in the data, so names with
  apostrophes or HTML stay plain text.
- JSON has no functions. Give a chart with a [`popup`](https://www.plotissimo.com/docs/guide.html#14-popups), a `format` function or an [event handler](https://www.plotissimo.com/docs/guide.html#13-events) a script of its own,
  and take only the data from the controller:

```js
// resources/js/energy.js (also in the input list of vite.config.js)
import { LineChart } from "plotissimo";

const element = document.getElementById("energy-trend");
new LineChart(element, {
	axes: { left: { title: "Energy", unit: "MWh" } },
	series: JSON.parse(element.dataset.series),
	popup: (c) => (c.part === "point" ? { title: c.datum.series.options.name, content: `${c.datum.datum.y} MWh` } : null),
});
```

```blade
@vite(['resources/js/app.js', 'resources/js/energy.js'])
…
<div id="energy-trend" data-series='@json($series)'></div>
```

Without Vite, use a `<script>` tag as in [installation](https://www.plotissimo.com/docs/guide.html#1-installation) A. Copy `plotissimo.min.js` and
`plotissimo.css` to `public/`, and load them with a `<link>` and a `<script>` tag in the Blade view. Write the options
into the page the same way, and create the charts with the loop from `app.js` above, using the global `Plotissimo`.

### React

One component works for every chart type. It creates the chart when the component appears, updates it when the
`series` prop changes, and removes it when the component disappears.

```jsx
// src/PlotissimoChart.jsx
import { useEffect, useRef } from "react";
import * as Plotissimo from "plotissimo";
import "plotissimo/plotissimo.css";

export function PlotissimoChart({ type, options, series, className }) {
	const element = useRef(null);
	const chart = useRef(null);

	useEffect(() => {
		chart.current = new Plotissimo[type](element.current, { ...options, series });
		return () => {
			chart.current.destroy();
			chart.current = null;
		};
	}, [type]); // made once per chart type; the series follow below

	useEffect(() => {
		chart.current?.update({ series });
	}, [series]);

	return <div ref={element} className={className} />;
}
```

```jsx
// src/main.jsx: the licence key once, before the first chart
import { setLicenseKey } from "plotissimo";
setLicenseKey(import.meta.env.VITE_PLOTISSIMO_KEY);
```

```jsx
// in a component
const series = useMemo(() => [{ name: "2026", data: quarters }], [quarters]);

<PlotissimoChart
	type="BarChart"
	options={{ title: { text: "Energy use" }, axes: { left: { title: "Energy", unit: "MWh" } } }}
	series={series}
/>
```

- The cleanup function (`destroy()`) is needed: React's `StrictMode` creates every component twice during
  development, and without it there would be two charts in the element.
- Create `series` with `useMemo`, or keep it in state. A new array on every render redraws the chart on every
  render.
- The chart does not change the data it gets, so frozen state (Redux Toolkit, Immer) works.
- To change options other than the series, call `chart.current.update({ title: … })` in an effect of its own. Or
  give the component a `key` that changes, and React makes a new chart.
- The licence key comes from `.env` (`VITE_PLOTISSIMO_KEY=…`), as in [Laravel](https://www.plotissimo.com/docs/guide.html#laravel). This works with Vite. With
  another bundler, pass the key to the browser the way that bundler does.

### Next.js

The [React](https://www.plotissimo.com/docs/guide.html#react) component works in Next.js (App Router) with `"use client"` as its first line. Save it as
`app/PlotissimoChart.js`. A page (a server component) fetches the data and gives it to the component:

```jsx
// app/PlotissimoChart.js: the React component above, with this first line
"use client";
```

```jsx
// app/page.js
import { PlotissimoChart } from "./PlotissimoChart";

export default async function Page() {
	const series = await getEnergy();   // on the server: a database, an API
	return (
		<PlotissimoChart
			type="BarChart"
			options={{ title: { text: "Energy use" }, axes: { left: { title: "Energy", unit: "MWh" } } }}
			series={series}
		/>
	);
}
```

The stylesheet and the licence key go in the root layout. The key is set through a small client component, so it is
set in the browser:

```jsx
// app/layout.js
import "plotissimo/plotissimo.css";
import PlotissimoLicence from "./PlotissimoLicence";

export default function RootLayout({ children }) {
	return (
		<html lang="en">
			<body>
				<PlotissimoLicence />
				{children}
			</body>
		</html>
	);
}
```

```jsx
// app/PlotissimoLicence.js
"use client";
import { setLicenseKey } from "plotissimo";

if (typeof window !== "undefined") {
	setLicenseKey(process.env.NEXT_PUBLIC_PLOTISSIMO_KEY);   // NEXT_PUBLIC_ variables reach the browser
}

export default function PlotissimoLicence() {
	return null;
}
```

- The page is rendered on the server with an empty `<div>`, and the chart is drawn in the browser.
- What a server component passes to a client component must be plain data. Write options with functions (`popup`,
  `format`) in the client component itself.

### Vue

The same component for Vue 3. It creates the chart when it is mounted, follows the
`series` prop and removes the chart before it is unmounted:

```vue
<!-- src/components/PlotissimoChart.vue -->
<script setup>
import { onBeforeUnmount, onMounted, ref, toRaw, watch } from "vue";
import * as Plotissimo from "plotissimo";
import "plotissimo/plotissimo.css";

const props = defineProps({
	type: { type: String, default: "Chart" },
	options: { type: Object, default: () => ({}) },
	series: { type: Array, default: () => [] },
});

const element = ref(null);
let chart = null; // a plain variable, not ref(): Vue must not make the chart reactive

onMounted(() => {
	chart = new Plotissimo[props.type](element.value, { ...props.options, series: toRaw(props.series) });
});

// deep: also when a value changes or a point is added inside the array
watch(() => props.series, (series) => chart?.update({ series: toRaw(series) }), { deep: true });

onBeforeUnmount(() => {
	chart?.destroy();
	chart = null;
});
</script>

<template>
	<div ref="element" />
</template>
```

```vue
<!-- in a component -->
<script setup>
import { ref } from "vue";
import PlotissimoChart from "./components/PlotissimoChart.vue";

const series = ref([{ name: "2026", data: [["Q1", 60], ["Q2", 72], ["Q3", 81]] }]);
const options = { title: { text: "Energy use" }, axes: { left: { title: "Energy", unit: "MWh" } } };
</script>

<template>
	<PlotissimoChart type="BarChart" :options="options" :series="series" />
</template>
```

```js
// src/main.js: the licence key once, before the first chart
import { setLicenseKey } from "plotissimo";
setLicenseKey(import.meta.env.VITE_PLOTISSIMO_KEY);
```

- Keep the chart in a plain variable. In `ref()` or `reactive()`, Vue would wrap the whole chart object (its SVG
  elements, scales and series) in proxies.
- The licence key comes from `.env` (`VITE_PLOTISSIMO_KEY=…`), as in [Laravel](https://www.plotissimo.com/docs/guide.html#laravel).
- `toRaw` gives the chart the data itself instead of Vue's proxy of it.
- Both a new array (`series.value = […]`) and a change inside it (`series.value[0].data.push(…)`) redraw the
  chart.

### Angular

A standalone component. You pass the chart class itself as `type`, such as `BarChart`:

```ts
// src/app/plotissimo-chart.ts
import { AfterViewInit, Component, ElementRef, Input, NgZone, OnChanges, OnDestroy, SimpleChanges, ViewChild, inject } from "@angular/core";
import { Chart, ChartOptions } from "plotissimo";

@Component({
	selector: "plotissimo-chart",
	template: "<div #element></div>",
})
export class PlotissimoChart implements AfterViewInit, OnChanges, OnDestroy {
	@Input() type: typeof Chart = Chart;
	@Input() options: ChartOptions = {};
	@Input() series: ChartOptions["series"] = [];
	@ViewChild("element") element!: ElementRef<HTMLDivElement>;

	private chart: Chart | null = null;
	private zone = inject(NgZone);

	ngAfterViewInit(): void {
		// outside Angular: the chart's own mouse and resize handlers need no change detection
		this.zone.runOutsideAngular(() => {
			this.chart = new this.type(this.element.nativeElement, { ...this.options, series: this.series });
		});
	}

	ngOnChanges(changes: SimpleChanges): void {
		if (changes["series"] && this.chart) {
			this.zone.runOutsideAngular(() => this.chart?.update({ series: this.series }));
		}
	}

	ngOnDestroy(): void {
		this.chart?.destroy();
		this.chart = null;
	}
}
```

```ts
// in a component
import { BarChart, ChartOptions } from "plotissimo";
import { PlotissimoChart } from "./plotissimo-chart";

@Component({
	selector: "app-energy",
	imports: [PlotissimoChart],
	template: `<plotissimo-chart [type]="BarChart" [options]="options" [series]="series" />`,
})
export class Energy {
	BarChart = BarChart;
	options: ChartOptions = { title: { text: "Energy use" }, axes: { left: { title: "Energy", unit: "MWh" } } };
	series: ChartOptions["series"] = [{ name: "2026", data: [["Q1", 60], ["Q2", 72], ["Q3", 81]] }];
}
```

- The stylesheet: add `"node_modules/plotissimo/dist/plotissimo.css"` to `styles` in `angular.json`.
- The licence key: `setLicenseKey(…)` in `src/main.ts`, before `bootstrapApplication`.
- Angular only notices a **new** array in `ngOnChanges`. To redraw the chart, assign a new array:
  `this.series = […]`. A `push` into the same array is not seen.

### Svelte

A Svelte action creates the chart when the element appears, updates it when the series change, and removes it with
the element.

```ts
// src/lib/plotissimo.ts
import type { Action } from "svelte/action";
import { Chart, type ChartOptions } from "plotissimo";
import "plotissimo/plotissimo.css";

export const plotissimo: Action<HTMLElement, { type?: typeof Chart; options: ChartOptions }> = (node, { type = Chart, options }) => {
	const chart = new type(node, options);
	return {
		update({ options }) {
			chart.update({ series: options.series });
		},
		destroy() {
			chart.destroy();
		},
	};
};
```

```svelte
<!-- in a component (Svelte 5) -->
<script lang="ts">
	import { BarChart } from "plotissimo";
	import { plotissimo } from "$lib/plotissimo";

	let series = $state([{ name: "2026", data: [["Q1", 60], ["Q2", 72], ["Q3", 81]] as [string, number][] }]);
	const options = { title: { text: "Energy use" }, axes: { left: { title: "Energy", unit: "MWh" } } };
</script>

<div use:plotissimo={{ type: BarChart, options: { ...options, series: $state.snapshot(series) } }}></div>
```

- `$state.snapshot` gives the chart plain data, and makes both a new array and a change inside it
  (`series[0].data.push(…)`) redraw the chart.
- The licence key, in SvelteKit in `src/routes/+layout.svelte`:
  `import { browser } from "$app/environment"; if (browser) setLicenseKey(import.meta.env.VITE_PLOTISSIMO_KEY);`
- SvelteKit renders the page on the server; actions run in the browser only.
