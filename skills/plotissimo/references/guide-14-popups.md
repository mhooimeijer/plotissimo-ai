<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 14) -->

## 14. Popups

To show details, a form or buttons when someone clicks a part of the chart, use a popup: an HTML box next to the
clicked part. Give the chart a `popup` function. It receives the same context as an event handler
([events](https://www.plotissimo.com/docs/guide.html#13-events)) and returns the content, or `null` for no popup.

```js
const chart = new Plotissimo.GanttChart("#certificates", {
	series: [...],
	popup: (c) => {
		if (c.part !== "task") return null;                 // only for tasks, not for the legend or the axes
		const task = c.datum.datum;
		return {
			title: task.row,                                 // text, safe for any value
			content: `<div>Valid until ${Plotissimo.escapeHtml(task.end)}</div>`,
			actions: [
				{ label: "Go to certificate", href: `/certificates/${encodeURIComponent(task.id)}` },
				{ label: "Renew", onClick: (context, popup) => { renew(task); popup.close(); } },
			],
		};
	},
});
```

**Content** can be:

| Content | Shown as |
|---|---|
| `{title, content, actions}` | a title (text), a body (HTML string or DOM node) and buttons: `{label, href, target}` gives a link, `{label, onClick(context, popup)}` a button |
| a string | HTML |
| a DOM node | the node itself, e.g. a `<form>` you built, with its own event listeners |
| `null` | no popup (and an open one closes) |

**Security**: HTML strings are inserted as they are, so a name with `<script>` in it would run. Put user data (names,
labels) in through `Plotissimo.escapeHtml(value)`, as `title` (which is always text), or by building DOM nodes with
`textContent`. When you build a link's `href` from data, encode each value with `encodeURIComponent`, as in the
example above.

An action's `href` must be a web, mail or phone link (`https:`, `http:`, `mailto:` or `tel:`), or a link relative to
the page. Any other link, such as `javascript:…`, is not used: the action is shown as a button and the console shows a
warning. To run code from an action, give it an `onClick` instead. A link with a `target` (such as `"_blank"`) gets
`rel="noopener noreferrer"`, so the page it opens cannot reach yours.

**Behaviour.** The popup opens on a click, or on Enter / Space on a focused part. It closes with its × button,
Escape, a click outside it, or a click on an empty part of the chart. It appears next to the click and stays inside
the window. It is a `<div class="plotissimo-popup">` in `document.body`, so the chart's container does not clip it,
and it has the chart's [theme](https://www.plotissimo.com/docs/guide.html#15-themes-and-styling). The chart emits `popupOpen` and `popupClose` (with `node` and `context`).

The option can also be an object: `popup: { content: fn, className: "my-popup" }` adds your own class to the popup.
