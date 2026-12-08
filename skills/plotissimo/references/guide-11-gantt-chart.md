<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 11) -->

## 11. Gantt chart

A Gantt chart shows when things happen and how long they last, such as a project plan, a schedule or the validity
of certificates and contracts. Each task is a bar on its own row along a time axis.

```js
const plan = new Plotissimo.GanttChart("#plan", {
	title: { text: "VSME report 2026" },
	today: true,
	series: [{
		data: [
			{ row: "Kick-off", start: "2026-09-01", milestone: true, label: "Kick-off" },
			{ row: "Collect data", start: "2026-09-02", end: "2026-10-15", label: "Collect data", progress: 1 },
			{ row: "Energy (B3)", start: "2026-10-01", end: "2026-11-20", label: "Energy", progress: 0.7 },
			["Review", "2026-12-07", "2027-01-08", "Review"],          // [row, start, end, label]
		],
	}],
});
```

**Tasks** (the data):

| Field | Meaning |
|---|---|
| `row` | the row; rows appear in the order of the data (or set `scales.y.categories`); several tasks can share a row |
| `start`, `end` | dates (a `Date`, a timestamp or a string such as `"2026-03-31"`); see below for missing or reversed dates |
| `label` | the text on (or next to) the bar |
| `status` | a key of the series' `statuses`: its colour, dashed border and legend item |
| `group` | a key of the series' `groups` (or any name): the rows of a group stay together under a header row with the group's icon and name, with a divider line between groups |
| `progress` | 0–1: the done part of the bar is darker (CSS `--pl-gantt-progress-shade`, default `0.38`: how much), and the [tooltip](https://www.plotissimo.com/docs/guide.html#tooltips) says "70% complete" |
| `id` | the task's id, for `links` and `parent` (and for your own use, e.g. a database id) |
| `parent` | the `id` of its summary task: a task that other tasks name as `parent` is a summary, see below |
| `collapsed` | `true`: a summary task that starts collapsed |
| `milestone` | `true`: a diamond at `start` instead of a bar |
| `color`, `textColor`, `className` | this task only |
| any other field | kept, for your [events](https://www.plotissimo.com/docs/guide.html#13-events) and [popups](https://www.plotissimo.com/docs/guide.html#14-popups) (e.g. an `id`) |

A missing `start` or `end` runs the bar to the edge of the plot area (a missing certificate over the whole row). An
`end` before the `start` draws the bar between the two dates, and its tooltip adds "(end before start)".

**Series options**

| Option | Default | Meaning |
|---|---|---|
| `statuses` | `null` | `{key: {label, color, textColor, dashed, className}}`: the look per status; the legend then shows one item per status in the data, and a click on one hides / shows those tasks |
| `groups` | `null` | `{key: {label, icon, color, className}}`: the name, icon and colour per group (see below) |
| `groupHeaders` | `true` | a header row with the group's icon and name above the rows of each group (not with fixed `scales.y.categories`) |
| `rowIcons` | `true` | the group's icon at the start of each row, in a column the plot area keeps free (bars never cover it) |
| `iconSize` | `16` | the icons' size in pixels |
| `links` | `null` | dependencies: `[{from, to, type, lag, color, className}]` or `[from, to, type]` with task ids; see below |
| `labels` | `"auto"` | `"inside"` (cut off with "…"), `"outside"`, `"auto"` (inside when it fits, otherwise beside the bar) or `false`; see below |
| `labelPadding` | `8` | pixels between the bar's edge and its label |
| `cornerRadius` | `4` | rounded corners in pixels; `"full"` for round ends |
| `milestoneSize` | 80% of the row | the diamond's size in pixels |
| `minWidth` | `2` | the smallest bar in pixels, so very short tasks stay visible |
| `tooltip` | `true` | the task's name, dates, progress and status (see below) |
| `dateFormat` | `null` | `(date) => text` for the tooltip; default "1 Mar 2026" in the x scale's `locale` |
| `behind` | `false` | `true` or `{tolerance, date}`: mark tasks that are behind schedule or overdue (see below) |
| `critical` | `false` | `true`: show the critical path from the `links` (see below) |

- **Group icons.** `icon` is `{paths, viewBox}` with SVG path data (one `d` string, or a list of them or of
  `{d, fillRule}`; `viewBox` default `"0 0 16 16"`), drawn in the group's `color` or the theme's muted colour.
- **Links.** `type` is `"FS"` (finish to start, the default), `"SS"` (start to start), `"FF"` (finish to finish) or
  `"SF"` (start to finish). `lag` is in days; negative is a lead. The arrow runs under the bars. A link whose
  condition the dates do not meet is red and dashed (class `pl-gantt-link-conflict`).
- **Labels.** An `"outside"` label goes after the bar, or before it when there is room only there. A label that fits nowhere
  whole is cut with "…" where there is most room. A milestone's label goes before the diamond when there is no room
  after it. Where bars overlap in a row (an old and a renewed certificate), a label stops where a later bar covers
  its bar. An outside label never lies over another bar; without room for a few letters it is left out, and the
  tooltip has the name.
- **Tooltip**, for example "ISO 9001 · 1 Mar 2026 – 28 Feb 2027 · Valid", or "Energy · 1 Oct 2026 – 20 Nov 2026"
  with "70% complete" on a second line. [Screen readers](https://www.plotissimo.com/docs/guide.html#16-accessibility) get it on one line.
- **Behind schedule.** A task with `progress` is **behind** when its done part lags the share of its time passed by
  more than `tolerance` (default `0.1`, 10 percentage points): the part from its done edge to today is hatched amber
  and the bar outlined. A task past its end and not done is **overdue**: the rest of its bar is hatched red. The
  tooltip says "40% complete, 55% expected · behind schedule" or "60% complete · overdue". It is measured at `date`,
  else the chart's `today`, else now; tasks without `progress` are never flagged. The legend explains the marks
  ("Behind schedule", "Overdue") when a task has them. Classes `pl-gantt-behind`, `pl-gantt-overdue`; colours
  `--pl-gantt-behind`, `--pl-gantt-overdue`.
- **Critical path.** Each task with an `id` gets its slack: how much later it can end without moving a successor past
  its own slack or the project's last date. The dates are used as given; nothing moves. Tasks without slack get a
  thick outline and the links that drive them a thicker line (classes `pl-gantt-critical`, `pl-gantt-link-critical`;
  colour `--pl-gantt-critical`, default red). The tooltip says "critical" or "3 days slack"; the legend has
  "Critical path". A task without links is critical only when it ends on the last date. Summary tasks are left out.

The text on a bar is dark on light colours and white on dark ones (in the browser). To set it yourself, use
`textColor` on a status or task.

**Chart options** (`GanttChart`)

| Option | Default | Meaning |
|---|---|---|
| `rowHeight` | `36` | pixels per row: the chart's height follows the number of rows; `null` keeps `height` |
| `filter` | `false` | `true`: a filter bar above the chart (see Filtering below); `{search, statuses, groups, placeholder}` turns parts off or changes the placeholder |
| `today` | `true` | a line at today's date with a "Today" badge above the plot area: `true`, a date, `{date, label, labelPosition, shadePast}` or `false` (see below) |

- **Today.** The badge shows the date on hover. `shadePast: true` greys the past; `labelPosition: "inside"` puts the
  label in the plot area, beside the line where no task label or bar is.

The legend shows only when it says something: the statuses in the data, the marks of `behind` and `critical`, or
several series. To show it always, set `legend: { visible: true }`. A [note](https://www.plotissimo.com/docs/guide.html#annotations) points at a task's bar: `target: { series: "<series name>", x: "<task id, label or row>" }`.

The preset puts the first row at the top, stripes the rows, shows the rows' names on the left axis (hide them with
`axes: { left: { visible: false } }` when the labels are on the bars) and months or quarters on the bottom axis. A
time axis on top as well: `axes: { top: { visible: true, scale: "x" } }`.

**Certificate validity**, for example a supplier's certificates:

```js
new Plotissimo.GanttChart("#certificates", {
	today: { shadePast: true },
	axes: { left: { visible: false } },
	series: [{
		cornerRadius: "full",
		statuses: {
			valid: { label: "Valid", color: "mediumaquamarine" },
			progress: { label: "In progress", color: "mediumaquamarine", dashed: true },
			expired: { label: "Expired", color: "lightcoral" },
			missing: { label: "Missing", color: "#dc2626" },
		},
		data: [
			{ row: "ISO 9001", start: "2025-03-01", end: "2028-03-01", status: "valid", label: "ISO 9001", id: 12 },
			{ row: "ISO 27001", status: "missing", label: "ISO 27001 (missing)", certificateTypeId: 7 },
		],
	}],
	popup: (c) => (c.part === "task" ? { title: c.datum.datum.row, content: "…", actions: [...] } : null),
});
```

**Filtering.** The filter bar has a search field, a chip per status and group (pressed chips: only those; none:
all), the number of tasks shown, and Clear. `chart.filter({text, statuses, groups})` shows only the tasks with one of the `statuses`, one of the
`groups` and every word of `text` in their label, row, group or status; `chart.filter((task) => …)` uses your own
test; `chart.filter(null)` shows all again. Rows without a matching task close up (the chart gets lower), the time
axis stays the same. The filter bar does the same, and shows a filter set from code. The chart emits `filterChange`
with `{filter}`. A click on a group's header row gives `c.part` `"group"` and `c.datum` `{group, label}`.

**Summary tasks.** A task that other tasks name as `parent` is a summary task, at any depth. Its bar runs from the
first to the last date of its tasks, and its progress is theirs, weighted by duration; its own `start`, `end` and
`progress` are not used. It is drawn as a thin bar with points down at both ends, with its label after it, and its
tooltip adds the number of tasks. A toggle (▾ / ▸, indented per level) before each summary row collapses or expands
its tasks' rows, with a click or with Tab and Enter or Space. In code:
`chart.collapse(id)`, `chart.expand(id)` (an id or a list), `chart.collapseAll()`, `chart.expandAll()`; the chart
emits `taskToggle` with `{id, collapsed}`; a click on a toggle gives `c.part` `"toggle"`. With a filter, a summary stays
when one of its tasks matches. Put the tasks after their summary in the data: the rows follow the data's order. The
colour comes from `--pl-gantt-summary` (default the text colour) or the summary's status or `color`.

**Dependencies** (`links`): the arrow leaves the predecessor at its end (FS, FF) or start (SS, SF) and enters the
successor at its start (FS, SS) or end (FF, SF), in elbows like a project plan; when the successor's edge lies behind
the way out, the arrow runs along the row boundary around it. Milestones and open-ended bars link at their edges. A
link to a task that is filtered out or hidden is left out. The tooltip says, for example, "Collect data → Energy (start to
start, +14 days)"; a click on a link gives `c.part` `"link"` and `c.datum` `{link, from, to, type, lag, met}`. The colour comes from
`--pl-gantt-link` (default the muted text colour) and `--pl-gantt-conflict` (default red), or a link's own `color`.
Plotissimo draws the plan as given: it does not move tasks to meet their links (no auto-scheduling). A link whose
condition the dates do not meet is drawn red and dashed, so you can see which dates to change.

`chart.setToday(date)` moves the today line. Click a task for its popup (see [popups](https://www.plotissimo.com/docs/guide.html#14-popups)); with a popup,
tasks can also be reached with Tab and opened with Enter.
