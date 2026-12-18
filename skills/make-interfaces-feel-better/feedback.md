# Feedback

Follow one action from idle through pending to success or failure, then try it again. Look at the neighboring controls as closely as the one that changes.

## Save without moving Cancel

A spinner replacing “Save changes” can pull Cancel out from under the pointer. Stack the labels in one grid cell. The widest translation sets the width, even while hidden. Keep just the current label visible and exposed to assistive technology.

```html
<button class="save" type="submit">
  <span>Save changes</span>
  <span style="visibility: hidden">Saving…</span>
</button>
```

```css
.save { display: inline-grid; place-items: center; }
.save > span { grid-area: 1 / 1; }
```

Toggle visibility on both spans from the same pending flag. In Tailwind use `inline-grid place-items-center`, `[grid-area:1/1]` and `invisible`. Allow wrapping at narrow widths. Test the longest translation. For an unbounded error message, use adjacent space outside the button.

Guard duplicate submits immediately. If fast responses flash a spinner, delay only the decoration and cancel it on completion. Never hold a finished action open to complete an animation. On failure restore the action, keep the input and make retry possible.

## Copy twice

Keep the button and focus in place. Swap the glyph inside a fixed slot only after the clipboard write succeeds. Keep the control name “Copy” and announce “Copied” through the existing status region. Give the checkmark time to register without blocking another copy.

Try copying again just before the checkmark resets. Cancel the previous reset and ignore stale results from older attempts. Clear timers on unmount. Deny clipboard access and confirm the success icon never appears for that attempt. Keep the value selectable for manual copying.

## Replace a skeleton

Compare the placeholder with actual content at the narrowest supported width. Match the media aspect ratio, line height and padding. Reserve space for known dimensions. Avoid inventing a fixed height for variable content.

During a refresh, keep usable results visible when they still apply. Distinguish stale results from fresh ones. On a first load, try slow, empty and failed responses. Each should resolve to a distinct state. Keep decorative skeletons out of the accessibility tree and disable shimmer under reduced motion.
