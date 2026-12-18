<a href="https://interfaces.dev/?utm_source=github&utm_campaign=make-interfaces-feel-better">
  <img width="320" height="168" alt="interfaces.dev" src="https://ho1jr3x2dcwdu3t5.public.blob.vercel-storage.com/og-readme.png" />
</a>

[![skills.sh](https://skills.sh/b/jakubkrehel/make-interfaces-feel-better)](https://skills.sh/jakubkrehel/make-interfaces-feel-better)

# Make Interfaces Feel Better

An opinionated [agent skill](skills/make-interfaces-feel-better/SKILL.md) for the small details that make an interface feel right.

## Install

```bash
npx skills add jakubkrehel/make-interfaces-feel-better
```

## What it looks for

![Before and after examples of a stable Save button, concentric corners and an optically centered play icon](docs/details.svg)

- **Save changes** becomes **Saving…**. [Keep the button wide enough for both labels](skills/make-interfaces-feel-better/feedback.md) so Cancel stays put.
- Two corners share a [10px inset](skills/make-interfaces-feel-better/surfaces.md). Give the outside a 26px radius and the inside 16px.
- A play triangle looks left of center. [Move the glyph toward its point](skills/make-interfaces-feel-better/surfaces.md) and leave the hit area alone.

The skill also covers [interactions](skills/make-interfaces-feel-better/interactions.md), [motion](skills/make-interfaces-feel-better/animations.md), [typography](skills/make-interfaces-feel-better/typography.md), [icons](skills/make-interfaces-feel-better/icons.md) and [performance](skills/make-interfaces-feel-better/performance.md). It uses the project's existing styling system.

## Try it

> Use make-interfaces-feel-better to fix this dropdown. It feels disconnected from its trigger when it opens above the button.

> Quick review of the save flow. Check what happens when I submit twice or the request fails.

> Give the file picker a full polish review. Try long filenames, keyboard navigation and reduced motion.

A [quick review](skills/make-interfaces-feel-better/review.md) follows the primary path and reports up to five high or medium severity findings. A full review is the default and reports up to 15 findings across the requested scope.

## Related

[Outtrue](https://github.com/jakubkrehel/outtrue) catches interface issues in your linter. My [other skills](https://github.com/jakubkrehel/skills) go deeper on individual design disciplines. This skill works on its own.
