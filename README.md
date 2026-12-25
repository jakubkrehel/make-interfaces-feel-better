<a href="https://interfaces.dev/?utm_source=github&utm_campaign=make-interfaces-feel-better">
  <img width="320" height="168" alt="interfaces.dev" src="https://ho1jr3x2dcwdu3t5.public.blob.vercel-storage.com/og-readme.png" />
</a>

[![skills.sh](https://skills.sh/b/jakubkrehel/make-interfaces-feel-better)](https://skills.sh/jakubkrehel/make-interfaces-feel-better)

An agent skill focused on the small details that make interfaces feel better.

The [skill](skills/make-interfaces-feel-better/SKILL.md) covers animations, typography, icons, hover states, optical alignment, concentric border radius, shadows, hit areas and more.

Use it when an interface works but something feels off, like a menu that opens from nowhere, a button that changes width while saving or an icon that looks off-center. Your agent finds the cause, makes the smallest change that fixes it and checks the result, using the tokens, components and styling system you already have.

## Install

```bash
npx skills add jakubkrehel/make-interfaces-feel-better
```

## Usage

Ask for a fix:

> This dropdown feels disconnected from its button. Use make-interfaces-feel-better to fix it.

Or ask for a review, which leaves your code unchanged unless you ask for fixes:

> Use make-interfaces-feel-better to do a quick review of the save flow.

A quick review checks the primary path and reports up to 5 findings. A full review is the default and reports up to 15 across everything you asked it to look at.
