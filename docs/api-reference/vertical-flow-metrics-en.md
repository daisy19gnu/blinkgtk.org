# Vertical layout metrics — `verticalFlowMetrics`

Reads out **the values the engine actually used** for a vertical
(`writing-mode: vertical-rl`) multi-column block, from page JavaScript.
You get column boundaries, stride, line count, and how much each line really
occupied — without inferring anything from coordinates.

Ebook viewers use this to answer "which line are we on" and "where does the
next column start". Previously the only option was to line up
`getBoundingClientRect()` results and guess, which stopped matching as soon as
hanging punctuation or a column break was involved.

---

## Using it

```js
const m = window.__blinkgtk?.verticalFlowMetrics(document.getElementById('book'));
if (m) {
  console.log(m.columnCount, m.stride, m.originX);
}
```

The argument is the **vertical multi-column container** element. When it does
not apply (not a vertical multi-column block, layout not yet resolved, and so
on) it returns **`null` rather than throwing**, so you do not need `try`/`catch`.

## Enabling it

**This API is not present by default.** It requires a startup flag:

```
--enable-blink-features=CJKVerticalColumnFragmentation
```

Without the flag, `window.__blinkgtk` itself does not exist. **Feature-detect**
with `?.` or `typeof`, as above; calling it blindly where it is absent raises a
`TypeError`.

**`--enable-experimental-web-platform-features` enables it as well.** That switch turns
on every feature with `status: "experimental"`, and `CJKVerticalColumnFragmentation`
is one of them (checked on 2026-09-27 with the Linux build on Chromium 154:
`window.__blinkgtk` is present).

The same feature also switches the **page layout** of vertical multi-column content
(four places in the layout code branch on it). An application that passes
`--enable-experimental-web-platform-features` for another reason will see vertical
multi-column text laid out differently. Measured with 1.2.8 on a vertical multi-column
page whose text is longer than one screen (the same page as in "Real values" below):
without the flag the lines run 3,444px to the left; with the flag, 18 columns are stacked
from top to bottom within 601px. With `--enable-experimental-web-platform-features`
the layout is identical to `--enable-blink-features=CJKVerticalColumnFragmentation`,
down to the position of every character. On pages short enough for the columns to fit on
one screen, all three layouts were the same.

## What you get

All values are in **content px** — layout coordinates, before page zoom.

| Name | Type | Meaning |
|---|---|---|
| `stride` | number | Advance per column: used column width + used column gap. Columns run in the line direction (top to bottom in vertical writing), so this is a vertical distance |
| `originX` | number | Right edge X of the first line. Columns are stacked vertically, so the first line of every column has the same X |
| `columnCount` | number | Number of columns |
| `lineCount` | number | Total number of body lines |
| `contentWidth` | number | Total size in the direction the columns run (vertical in vertical writing): `stride × columnCount` |
| `hasBoundaries` | boolean | Whether boundaries can be derived (`stride > 0` and `columnCount > 0`) |
| `boundaries` | null | See below. Currently always `null` |
| `generation` | number | Layout generation. Unchanged means no recomputation is needed |
| `lines` | Array | Per-line measurements (below) |

### Column boundaries

**`boundaries` is currently always `null`.** CSS multi-column layout is
structurally evenly spaced (same used column width, same used gap), so an array
would carry no extra information. Derive boundaries by arithmetic:

```js
// Top of column n (0-based, from the top), measured from the top of the multi-column element
const columnTop = n => m.stride * n;
```

Earlier versions of this page treated the columns as running right to left and gave
`originX - stride * n` as the right edge of a column. Measured with 1.2.8, the columns are
stacked vertically: the first line of columns 0, 1 and 2 all have `blockOffset` 573, and the
first character of each column starts 0, 211 and 422 px below the top of the element
(`stride` is 211).

If a form with uneven spacing (for example `column-span`) ever needs to be
supported, a measured array will be placed here then. **Check `hasBoundaries`
before relying on it.**

### Each entry of `lines`

| Name | Type | Meaning |
|---|---|---|
| `inlineSize` | number | **What the line actually occupied** — not the space available to it |
| `blockOffset` | number | Block-direction position of the line (X in vertical writing) |
| `columnIndex` | number | Which column the line belongs to. **The engine's own value**, not a coordinate comparison |
| `hasHanging` | boolean | Whether the line ends with hanging punctuation. **The amount is not retained**, only the flag |

The point is that `inlineSize` is what was *occupied*. Comparing it against
`contentWidth` tells you whether a line filled its column.

## Real values

Measured against the shipped build (captured 2026-12-22, BlinkGTK 1.2.8, Chromium 159.0.8154.58): a 900x640
window, an element inside `<html style="writing-mode: vertical-rl">` with `column-width: 11em`,
`column-gap: 2em` and `font: 16px/1.75 serif`, and 4,140 characters of text. The values change with the
text, the font and the window size, so read them at run time through the API below.

```json
{
  "stride": 211,
  "originX": 601,
  "columnCount": 18,
  "lineCount": 378,
  "contentWidth": 3798,
  "hasBoundaries": true,
  "boundaries": null,
  "generation": 2,
  "lines": [
    { "inlineSize": 176, "blockOffset": 573, "columnIndex": 0, "hasHanging": false },
    { "inlineSize": 176, "blockOffset": 545, "columnIndex": 0, "hasHanging": false }
  ]
}
```

Reading it: 18 columns with a stride of 211px, stacked from top to bottom. There are
378 lines; the first two are both in column 0, at X 573 and 545 (a line pitch of 28px).
Each occupies 176px (11em).

## Things to watch

- **It does not trigger layout.** It reads a resolved result. Nothing is
  recomputed for you — which also means **an element that has not been laid out
  yet returns `null`**. Wait a frame after load before calling it
- **Use `generation` to skip needless work.** If it has not changed, the layout
  has not changed either
- Coordinates are before page zoom. When comparing against on-screen positions,
  account for page zoom rather than `window.devicePixelRatio`

## See also

- [C API reference](./c-api-reference-en.md) — `blink_web_view_execute_javascript()`
- [Environment variables](./environment-variables-en.md)
