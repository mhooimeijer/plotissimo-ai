<!-- From https://www.plotissimo.com/docs/guide.html (User guide, chapter 6) -->

## 6. Legend

```js
legend: { position: "bottom", title: "Sites" }
```

| Option | Default | Meaning |
|---|---|---|
| `position` | `"right"` | `"right"`, `"left"`, `"top"`, `"bottom"`; at the top or bottom the items wrap over several rows |
| `title` | `""` | a heading above the items |
| `toggleSeries` | `true` | a click (or Enter / Space) on an item hides or shows its series |
| `symbolSize` | `12` | size of the symbol in pixels |
| `symbolGap` | `6` | between symbol and label |
| `itemGap` | `6` | between items (between columns: twice this) |
| `valign` | `"top"` | at the left or right: `"top"` or `"middle"` |
| `padding` | `8` | |

The legend shows one item for each series that has a `name`. A series with `legend: false` gets no item, and neither
does a series whose [pane](https://www.plotissimo.com/docs/guide.html#panes) is left out. A [calculated series](https://www.plotissimo.com/docs/guide.html#calculated-series) follows its source's item.
To hide the whole legend, set `legend: { visible: false }`. Hiding a series does not move the axes, because hidden
series still count for the [scales](https://www.plotissimo.com/docs/guide.html#8-scales).
