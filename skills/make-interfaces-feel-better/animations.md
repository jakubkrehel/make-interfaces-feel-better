# Animations

Try the interaction three times in a row. If you have to wait for the interface to catch up, remove the delay or the animation. Keep a static cue for every change.

## Choose the motion

| Interaction | Starting point | Check |
| --- | --- | --- |
| Keystroke, row hover, repeated navigation | Instant or up to 150ms for color or opacity | Move through ten rows without leaving a trail |
| Button press | [Press feedback](interactions.md) | Release halfway through |
| Tooltip | 150ms ease-out | Move to an adjacent trigger |
| Anchored menu | 250ms in, 150ms out, ease-out | Reopen while closing |
| Centered dialog | Scale from 0.98 to 1 | Check the distance its edges travel |
| Drawer | Slide from the edge it belongs to | Dismiss back to that edge |

Match existing motion tokens. Use CSS transitions or retargetable springs for changes a user can reverse. Reserve keyframes for sequences that should run once. Keep the transition on the base selector so both directions work.

## Open from the trigger

Apply the positioning primitive's computed origin to the element that scales. Keep positioning transforms on the wrapper so the animation can't overwrite them.

```css
/* Base UI */
.popup { transform-origin: var(--transform-origin); }

/* Radix */
.popover-content { transform-origin: var(--radix-popover-content-transform-origin); }
.dropdown-content { transform-origin: var(--radix-dropdown-menu-content-transform-origin); }
.tooltip-content { transform-origin: var(--radix-tooltip-content-transform-origin); }
```

Open the popup near a viewport corner. If it flips above the trigger or shifts sideways, the point closest to the trigger should stay anchored as the popup scales.

Without a computed origin, use the final placement. A left-aligned menu below its trigger scales from `top left`. For a mounted panel centered on its trigger, set `data-side` after placement and `data-open` from the actual open state.

```css
.menu {
  opacity: 0;
  transform-origin: top center;
  pointer-events: none;
}
.menu[data-side="top"] { transform-origin: bottom center; }
.menu[data-open="true"] { opacity: 1; pointer-events: auto; }

@media (prefers-reduced-motion: no-preference) {
  .menu {
    scale: 0.97;
    transition: opacity 150ms ease-out, scale 150ms ease-out;
  }
  .menu[data-open="true"] {
    scale: 1;
    transition-duration: 250ms;
  }
}
```

A closed panel at zero opacity can still receive keyboard focus. Use the primitive's focus management or move focus out and set `inert` when closing. Clear it on reopen. If the panel unmounts immediately, use its existing presence API for exits. Never delay dismissal to finish a fade.

For a floating notice, try a short fixed exit such as `translateY(-12px)` with a fade. A percentage of the notice's height sends a long message much farther than a short one.

## Contextual icon swaps

A copy icon turning into a checkmark tells someone the write succeeded. A toolbar icon changing color on every hover usually needs no choreography. For a meaningful swap, stack both decorative glyphs in the same slot. Keep the name and focus on the button.

```css
.glyphs { display: inline-grid; place-items: center; }
.glyphs > svg { grid-area: 1 / 1; }
.glyphs > [data-current="false"] { opacity: 0; }

@media (prefers-reduced-motion: no-preference) {
  .glyphs > svg {
    transition-property: opacity, scale, filter;
    transition-duration: 300ms;
    transition-timing-function: cubic-bezier(0.2, 0, 0, 1);
  }
  .glyphs > [data-current="false"] {
    scale: 0.25;
    filter: blur(4px);
  }
}
```

Mark the slot `aria-hidden="true"`. Set exactly one SVG to `data-current="true"` and the other to `"false"`. Check that the slot holds its size on reversal. Skip blur if it muddies a small glyph or drops frames.

If the project already uses Motion, follow nearby imports from `motion/react` or `framer-motion`. Use a fixed-size relative slot and key the child by state. Keep the same spring in both directions. With reduced motion, render the current glyph directly.

```tsx
function StatusIcon({ copied }: { copied: boolean }) {
  const reduce = useReducedMotion();
  const Icon = copied ? CheckIcon : CopyIcon;
  const hidden = { opacity: 0, scale: 0.25, filter: "blur(4px)" };
  return (
    <span aria-hidden="true" style={{ position: "relative", display: "inline-grid", width: "1em", height: "1em" }}>
      {reduce ? <Icon /> : (
        <AnimatePresence initial={false}>
          <motion.span
            key={copied ? "done" : "idle"}
            style={{ position: "absolute", inset: 0 }}
            initial={hidden}
            animate={{ opacity: 1, scale: 1, filter: "blur(0px)" }}
            exit={hidden}
            transition={{ type: "spring", duration: 0.3, bounce: 0 }}
          >
            <Icon />
          </motion.span>
        </AnimatePresence>
      )}
    </span>
  );
}
```

`initial={false}` skips an entrance for children already present on first render. Refresh with an active state. A selected tab or saved bookmark should already look selected.

## Stagger only when order matters

For an occasional introduction, group the heading, description and illustration. Try a 100ms stagger between groups. Keep routine screens, long lists and frequently reopened menus immediate. Avoid delaying an action someone is ready to use.

```css
@media (prefers-reduced-motion: no-preference) {
  .intro > * { animation: enter 400ms ease-out backwards; }
  .intro > :nth-child(2) { animation-delay: 100ms; }
  .intro > :nth-child(3) { animation-delay: 200ms; }
}
@keyframes enter {
  from { opacity: 0; transform: translateY(12px); }
}
```

Use a visible resting state so the content survives disabled animations. Keep focusable actions outside delayed groups so keyboard focus is visible immediately.
