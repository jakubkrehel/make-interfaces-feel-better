# Interactions

Try the same control with a pointer, a keyboard and a tap. Watch what happens when you release outside it, disable it mid-action or move to the next control.

## Hover without getting stuck

Keep the resting state usable on touch. Limit hover styling to devices with a hovering primary input. Tailwind 4 already guards `hover:`. Check the generated CSS in older or customized setups.

For a row with secondary actions, show them by default. On a fine pointer, reveal them when the row is hovered or anything inside it gets focus. Keep the space reserved so the title never jumps.

```css
@media (hover: hover) and (pointer: fine) {
  .row:not(:hover):not(:focus-within) .actions {
    opacity: 0;
    pointer-events: none;
  }
}
```

Here the actions stay in the tab order deliberately. Focus must reveal them immediately, with a visible focus ring. Keep essential actions visible on hybrid devices where someone may tap without hovering. For a closed menu, remove its controls from interaction entirely.

## Press feedback

For an occasional button press, scale to `0.96` over `150ms`. Put the transition on the resting state so releasing early reverses it. Skip the effect on repeated toolbar actions, large rows and controls with their own press treatment. Use the existing variant API for exceptions.

```css
@media (prefers-reduced-motion: no-preference) {
  .button { transition: scale 150ms ease-out; }
  .button:not(:disabled):not([aria-disabled="true"]):active {
    scale: 0.96;
  }
}
```

Keep a static pressed cue such as a background change. For a native button controlled by `disabled`, the Tailwind equivalent is `motion-safe:transition-transform duration-150 ease-out motion-safe:enabled:active:scale-[0.96]`. A link never matches `:enabled`. For an ARIA-disabled control also guard activation in code.

## Avoid a second tap highlight

If the browser flashes a highlight over a custom pressed background, suppress it on that control only. Keep the native highlight when scale is the only feedback, since reduced motion can remove it.

```css
.save-button { -webkit-tap-highlight-color: transparent; }
.save-button:enabled:active { background-color: var(--button-pressed); }
```

Use the project's pressed color. Tap and hold with reduced motion enabled to confirm the state is still visible. Leave keyboard focus styles intact.

## Hit areas

Aim for 44×44px on touch and 40×40px in dense desktop UI where space allows. Keep the glyph small. Prefer padding or a wrapping label. For an isolated 20px icon button with 12px clear on each side, extend its target without moving its neighbors.

```css
.icon-button { position: relative; }
.icon-button::after {
  content: "";
  position: absolute;
  inset: -12px;
}
```

Check clipping and click the gap between adjacent controls. If targets overlap, adjust spacing or shrink the extension. Keep focus rings visible. On double-click, limit any `user-select: none` to the repeated control, leaving nearby values selectable.

## Click through decorative layers

If the edge of a button stops responding under a fade, glow or gradient, let pointer events pass through the decoration. In Tailwind use `pointer-events-none`.

```css
.toolbar-fade { pointer-events: none; }
```

Give a purely decorative DOM layer `aria-hidden="true"`. Keep controls outside that layer. Leave dismissible backdrops and hit-area extensions interactive. Tap the covered edge and confirm the intended control fires once.

## Tooltips in a group

Hover the first tool, then sweep across the toolbar. Use the tooltip provider's opening delay to avoid flashes on the way through. Once one opens, let adjacent tips appear immediately during the provider's grace period. Check keyboard focus, Escape and moving onto the tip. Keep the control named even when no tip appears.
