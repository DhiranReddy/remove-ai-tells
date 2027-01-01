<h1 align="center">Remove AI Tells</h1>

<p align="center">
  <b>Finds the design habits that make a page look generated, and replaces them with real choices.</b>
</p>

<p align="center">
  <a href="SKILL.md"><b>Read the skill</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#use-it">Use it</a> ·
  <a href="https://dhiranreddy.cyou">Portfolio</a>
</p>

<p align="center">
  <img alt="Claude skill" src="https://img.shields.io/badge/Claude-Skill-D97757">
  <img alt="Tells: 42" src="https://img.shields.io/badge/Tells-42-0a5c36">
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-000">
</p>

---

## What it does

Sparkle icons, cream backgrounds and rows of three cards are fine when they have a reason. They look generated when they all arrive by default. This skill has Claude audit a page for these habits, decide which ones earn their place, find one idea that belongs only to this product, and rebuild around it.

> By **Dhiran Reddy**.

## Before and after

![Atlas landing page. Before: cream background, a sparkle pill and a large italic serif headline. After: a plain headline above an answer shown next to the file it came from.](examples/before-after.png)

The landing page of [Atlas](https://atlas.dhiranreddy.cyou), my app for asking questions about your own documents.

- **Taken out:** the cream background, sparkle pill, italic headline line, arrows on buttons, tiny capital labels, and the word "quiet" used all over the page.
- **The idea put in:** Atlas names the files behind every answer, so the page shows an answer beside its source. Highlighter yellow is the only accent.
- **Kept on purpose:** the numbers in "How it works", because those steps happen in order.

<details>
<summary>The same page on a phone</summary>

![Atlas on a phone. Before: the menu and the demo are cut off at the edge. After: everything fits.](examples/before-after-phone.png)

</details>

## What it covers

| Area | Included |
|---|---|
| **Words** | Made-up numbers, tiny paired sentences, empty mood words, a label above every heading |
| **Decoration** | Sparkles, pulsing dots, pills, arrows, glows, side bars |
| **Layout** | Three icon cards, everything in a card, numbered sections |
| **Type, colour, motion** | Default cream, one italic word, the fashionable serif, fade on scroll |
| **Dashboards and app screens** | Uneven gaps, floating cards, boxed icons, repeated numbers, default charts, and the order to fix them in |
| **Phone apps** | Placeholder people, long titles, overlapping names, status bar, keyboard, settings, dates, app icon |
| **Rebuild** | Finding the idea, and a product hero that fits phones and wide screens |

## Install

**Claude Code, for all your projects**

```bash
git clone https://github.com/DhiranReddy/remove-ai-tells ~/.claude/skills/remove-ai-tells
```

**With the skills CLI**

```bash
npx skills add DhiranReddy/remove-ai-tells
```

**Claude app:** download this repo as a ZIP and upload it where you manage your skills.

## Use it

Ask in plain words:

- "This looks like ChatGPT made it, fix it"
- "Audit my landing page for AI slop, but do not change anything"
- "My dashboard looks vibe-coded, clean it up"
- "Make this phone app stop looking AI-made"
- "Give this product page a premium hero"

## Limits

It cannot invent what makes a product special. Without a real photo, fact or story, the page will be cleaner but still plain.

## More skills

[Design Polish](https://github.com/DhiranReddy/design-polish) ·
[Production Ready](https://github.com/DhiranReddy/production-ready) ·
[Site Legal Check](https://github.com/DhiranReddy/site-legal-check) ·
[Premium Interactions](https://github.com/DhiranReddy/premium-interactions) ·
[Immersive Storefront](https://github.com/DhiranReddy/immersive-storefront) ·
[Design Translator](https://github.com/DhiranReddy/design-translator) ·
[SEO Launch](https://github.com/DhiranReddy/seo-launch) ·
[Site Motion](https://github.com/DhiranReddy/site-motion) ·
[UI Library Picker](https://github.com/DhiranReddy/ui-library-picker) ·
[Archive Film](https://github.com/DhiranReddy/archive-film) ·
[Animation Toolkit](https://github.com/DhiranReddy/animation-toolkit)

## License

[MIT](LICENSE) © 2026 Dhiran Reddy
