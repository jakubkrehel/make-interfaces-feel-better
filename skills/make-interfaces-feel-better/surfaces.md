# Surfaces

Border radius, optical alignment, shadows, and image outlines.

## Concentric Border Radius

When two rounded surfaces share an even inset, measure between their outside edges. A 1px outer border, 8px padding and 12px inner radius give a 21px outer radius.

```
outerRadius = innerRadius + padding + outerBorderWidth
```

This rule is most useful when nested surfaces are close together. If padding is deliberately asymmetric or larger than about `24px`, treat the layers as separate surfaces and choose each radius independently instead of forcing strict concentric math.

### Example

```css
/* Good — concentric radii */
.card {
  border-radius: 20px; /* 12 + 8 */
  padding: 8px;
}
.card-inner {
  border-radius: 12px;
}

/* Bad — same radius on both */
.card {
  border-radius: 12px;
  padding: 8px;
}
.card-inner {
  border-radius: 12px;
}
```

### Tailwind Example

```tsx
// Good — outer radius accounts for padding
<div className="rounded-2xl p-2">       {/* 16px radius, 8px padding */}
  <div className="rounded-lg">          {/* 8px radius = 16 - 8 ✓ */}
    ...
  </div>
</div>

// Bad — same radius on both
<div className="rounded-xl p-2">
  <div className="rounded-xl">          {/* same radius, looks off */}
    ...
  </div>
</div>
```

Check the resolved token values. A button floating inside a large card rarely shares its corners.

## Optical Alignment

Center the box first. If the glyph still looks uneven, compare the empty space on either side at its rendered size.

- For a trailing icon with extra whitespace, try 2px less padding on that side. Use logical padding so it follows the label direction.
- Shift a play triangle 1–2px toward its point. Leave the circular button and hit area centered.
- If the same glyph looks wrong everywhere, inspect its SVG viewBox before adding offsets to every instance.

```css
.button-with-icon {
  padding-inline-start: 16px;
  padding-inline-end: 14px;
}
```

## Shadows for Elevation

Keep structural borders on dividers and inputs, and preserve focus and selection indicators. For an elevated card, compare the project's shadow token with the following recipe. Check the box dimensions if removing a border.

### Shadow as Border (Light Mode)

The shadow is comprised of three layers. The first acts as a 1px border ring, the second adds subtle lift, and the third provides ambient depth:

```css
:root {
  --shadow-border:
    0px 0px 0px 1px oklch(0 0 0 / 0.06),
    0px 1px 2px -1px oklch(0 0 0 / 0.06),
    0px 2px 4px 0px oklch(0 0 0 / 0.04);
  --shadow-border-hover:
    0px 0px 0px 1px oklch(0 0 0 / 0.08),
    0px 1px 2px -1px oklch(0 0 0 / 0.08),
    0px 2px 4px 0px oklch(0 0 0 / 0.06);
}
```

### Shadow as Border (Dark Mode)

If the shadow disappears against a dark surface, try a single white ring using the existing theme selector.

```css
.dark {
  --shadow-border: 0 0 0 1px oklch(1 0 0 / 0.08);
  --shadow-border-hover: 0 0 0 1px oklch(1 0 0 / 0.13);
}
```

### Usage with Hover Transition

Apply the variable and add `transition-[box-shadow]` for a smooth hover:

```css
.card {
  box-shadow: var(--shadow-border);
  transition-property: box-shadow;
  transition-duration: 150ms;
  transition-timing-function: ease-out;
}

@media (hover: hover) {
  .card:hover { box-shadow: var(--shadow-border-hover); }
}
```

Forced colors can remove shadows. If a control relies on a ring for its boundary, preserve a real border or provide a forced-colors outline. Keep the focus indicator distinct. Where two bordered rows meet, let one edge draw the divider.

## Image Outlines

Skip transparent logos, cutout illustrations and intentionally borderless media. When a photo blends into its background, add a subtle `1px` outline with low opacity to images. This creates consistent depth, especially in design systems where other elements use borders or shadows.

Use pure black in light mode and pure white in dark mode. A tinted token can leave a colored fringe. Offset the outline inward so it sits on the photo without affecting layout.

```css
.photo {
  outline: 1px solid oklch(0 0 0 / 0.1);
  outline-offset: -1px;
}
.dark .photo { outline-color: oklch(1 0 0 / 0.1); }
```

In Tailwind use `outline outline-1 -outline-offset-1 outline-black/10 dark:outline-white/10`.
