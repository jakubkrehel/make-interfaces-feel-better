# Performance

## Match the transition to the change

Inspect the computed property at rest and during interaction. A button can shrink correctly and still snap because the transition targets a different property.

| What changes | Transition |
| --- | --- |
| `scale: 0.96` | `scale` |
| `transform: scale(0.96)` | `transform` |
| Background and shadow | `background-color, box-shadow` |

Tailwind 4 scale utilities use the individual `scale` property. Its `transition-transform` covers the individual transforms too. Check the compiled rule in older projects. For a custom list, use `transition-[scale,background-color]` without spaces and confirm both declarations survive compilation.

Avoid `transition: all` and `transition-all`. A later change to padding can make a button resize slowly. Tailwind's bare `transition` uses a predefined list. Narrow it when unrelated properties animate.

Switch themes with a menu open. If every surface fades at a different speed, use the theme provider's transition suppression during the switch. Check ordinary hover transitions still work afterwards.

## Diagnose the first frame

1. Record a cold interaction and a repeat at normal speed. Look for script, layout, paint or image decoding before the first frame.
2. Isolate the expensive work. Compare the same interaction without a large blur or shadow. For purely visual movement, try a transform instead of changing layout on every frame.
3. If the trace points to layer setup, test a targeted hint such as `will-change: transform` shortly before the interaction. Remove it when idle, including on cancellation.
4. Repeat the recording. Keep the hint only for a measurable gain. Check stacking order and memory when several instances are visible.

A hint doesn't guarantee GPU compositing. Avoid permanent hints on every row. Slow playback helps find visual discontinuities. Judge frame delivery at normal speed.
