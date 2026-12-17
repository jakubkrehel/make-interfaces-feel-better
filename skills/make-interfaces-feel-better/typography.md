# Typography

Keep the project's typeface and scale. Compare the same content in the loaded font and its fallback before adjusting spacing. A line break that changes after load can look like a layout bug.

## Wrap the text that needs it

| Symptom | Try | Check |
| --- | --- | --- |
| A short heading leaves one word on its own | `text-wrap: balance` or `text-balance` | Read the new line breaks at phone width |
| A short description has an awkward last line | `text-wrap: pretty` or `text-pretty` | Check the result in the target browsers |
| A long URL widens the card | `overflow-wrap: anywhere` | Keep the value selectable |
| A dense row pushes its action offscreen | Let the text column shrink | Keep the action in view |

Leave long articles to normal wrapping unless a specific break needs attention. Avoid manual line breaks that only work at one width.

## Truncate the right element

A flex item can refuse to shrink even when the label inside it has an ellipsis. Put `min-width: 0` on the flexible item and truncate the text itself.

```css
.row { display: flex; align-items: center; }
.details { flex: 1; min-width: 0; }
.filename {
  display: block;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
.row > button { flex-shrink: 0; }
```

In Tailwind use `min-w-0 flex-1` on the column, `block truncate` on the label and `shrink-0` on the action. Try two filenames that differ only at the end. If users need the suffix to choose, preserve it or allow wrapping. Make the full value available without relying on hover.

## Changing numbers

Use `font-variant-numeric: tabular-nums` or `tabular-nums` for timers, changing prices and aligned numeric columns. Verify the font supports the feature by comparing `11:11` with `00:00`.

Equal digit widths won't keep `9:59` and `10:00` the same width. For a timer that stops at 99 minutes, reserve the widest format with a hidden sample in the same grid cell. Keep a single readable value.

```html
<span class="timer"><span aria-hidden="true">00:00</span><span>9:59</span></span>
```

```css
.timer { display: inline-grid; font-variant-numeric: tabular-nums; }
.timer > span { grid-area: 1 / 1; justify-self: end; }
.timer > [aria-hidden] { visibility: hidden; }
```

Test the actual separators, currency symbols and longest expected localized value. Keep proportional figures in prose where alignment buys nothing.

## Weight and spacing

Inspect small labels in both themes. When bold text clips, check fixed heights and line height before reducing font size. Compare letter spacing to the nearest label at the same size. Avoid applying display tracking to body copy.

On macOS, compare the default rendering with `-webkit-font-smoothing: antialiased` (Tailwind `antialiased`) at the intended size. It can make thin strokes harder to read. Keep the project's rendering convention unless the comparison shows a clear improvement. A single heavy heading rarely warrants changing the root.
