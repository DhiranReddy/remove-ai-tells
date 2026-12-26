---
name: remove-ai-tells
description: Find and replace the design habits that make a page look AI-generated, then rebuild its hero with a clear idea. Use for "looks like ChatGPT made it", AI slop, generic landing pages or a premium hero.
---

# Remove AI tells

A tell is a design choice nobody made. Cream backgrounds, sparkle icons and rows of three cards are all fine when they have a reason. They look generated when they arrive together by default. So the job has two halves: take out the defaults, then make real choices in their place. Stopping after the first half leaves a page that is clean and forgettable.

For small faults in a design that should stay as it is, use a polish pass instead.

## Workflow

1. **Look at the rendered page** at phone and desktop width, and read the code. Note the brand, the audience, and what the page must get people to do.
2. **Audit** against the list below. For each tell found, decide: keep, change or remove. Keep it if you can say what it does for this page. "It looks nice" is not a reason.
3. **Judge the cluster, not single items.** One or two tells mean nothing. Six or more in one screen is why the page feels generated.
4. **Find the idea** (see below) before changing anything visual.
5. **Change** the page through its own design tokens and components. Keep facts, prices, links and working features the same.
6. **Look again.** Compare before and after at both widths, and check that the replacement is not simply a different default.

If the user asked only for an audit, report and change nothing. If the brand really uses one of these, such as a cream background, leave it alone.

## The tells

### Words
| Tell | Instead |
|---|---|
| Made-up numbers, such as 99.9% or 12M+ | Use a figure the owner can prove, or cut it. This one is also a legal risk, so fix it first |
| Pairs of tiny sentences: "Pure sound. Every moment." | One full sentence that says what the thing does and for whom |
| Mood words doing no work: quiet, real, seamless, effortless, elevate | The specific fact behind the word |
| A small capital label above every heading | Remove most. Keep one only where it tells people something the heading does not |

### Decoration
| Tell | Instead |
|---|---|
| Sparkle icons | A plain label. If a feature uses AI, say what it does |
| Pulsing green dots | Only for something that is live right now, driven by real status |
| "New" or version pills above the headline | Remove, or link to a real and recent announcement |
| Arrows on every button | Keep for links that go somewhere else. Remove from actions |
| Dots between words, as in "Fast · Simple · Secure" | A sentence, or a proper list |
| Blurry coloured glows behind the hero | Plain background, or light that has a source and falls on something |
| Dithered or grainy photos | A better photo, used clean |
| Thick coloured bar on the left of quotes and notes | Space, type size or indentation |

### Layout
| Tell | Instead |
|---|---|
| Three icon cards in a row | Decide which point matters most and give it the room. Show it, rather than describe it with an icon |
| Everything inside a card | Use space and alignment. Keep cards for things people can open, compare or move |
| Numbered sections: 01, 02, 03 | Numbers only for steps that happen in order |

### Type, colour and motion
| Tell | Instead |
|---|---|
| Cream or beige background by default | A colour that comes from the product, place or brand |
| One italic word in the headline | Weight, size or line breaks. Or better words |
| The same fashionable display serif, such as Instrument Serif | A typeface chosen for this subject and tested with its real words |
| Every section fading up on scroll | Content simply there. Save motion for one moment that means something |

These habits change as tools change. If something appears on every generated page you have seen lately, treat it as a tell even if it is not listed. The replacements can become tells too: black background, giant type, glass panels and tiny technical captions are well on their way.

A quick search finds the obvious ones, and the eye must find the rest:

```bash
grep -rnE "Sparkles|✨|animate-(pulse|ping)|Instrument_?\+?Serif|blur-(2xl|3xl)|border-l-(2|4|8)|whileInView|data-aos|#F4F1EA" --include=*.{tsx,jsx,ts,js,vue,svelte,html,css} . --exclude-dir={node_modules,dist,.next}
```

## Find the idea

Answer these from the product itself, not from other websites:

- What is the one thing a visitor should remember tomorrow?
- What does this product have that could not appear on a competitor's page? A material, a place, a number, a process, a real photo.
- What would someone who loves this subject notice first?

Write the idea in one sentence, and let it decide the type, colour, image and layout. If the page would still make sense with a different company's name on it, the idea is not there yet. If the owner has nothing specific to show, say so and ask for it. A real photo or a real figure does more than any styling.

## A strong product hero

One route, for a page that sells a single physical product with an excellent cut-out photo. It is the wrong choice for software, services, or a weak photo.

1. **Name at full width**, in one bold typeface.
2. **Product in front of the name**, with enough letters showing that it still reads.
3. **One light.** The shadow, highlights and photo all agree on where it comes from.
4. **Plenty of empty space**, around half the screen or more, with two to four true facts placed on a clear grid.
5. **One action**, with the price beside it if there is one.
6. **One movement**, slow and small, or none.

```css
.hero { position: relative; isolation: isolate; display: grid; place-items: center; min-height: 100vh; min-height: 100svh; overflow: clip; container-type: inline-size; }
.hero > * { grid-area: 1 / 1; }
.hero__title { z-index: 1; margin: 0; white-space: nowrap; line-height: .85; font-size: calc(var(--fit) * 1cqi); }
.hero__product { z-index: 2; width: min(60cqi, 60vh); height: auto; }

@media (prefers-reduced-motion: no-preference) {
  .hero__product { animation: float 7s ease-in-out infinite; }
  @keyframes float { 50% { transform: translateY(-10px); } }
}
```

Set `--fit` so the name nearly fills the width: start at 130 divided by the number of characters, then adjust by eye for the typeface. Because it follows the container's width, the name fits a phone and a wide screen alike. A fixed minimum such as `6rem` makes long names run off a phone. Names over about 12 characters need two lines or another layout.

Make the title a real `<h1>` and give the image useful alt text. Check that the button and facts keep enough contrast over the photo. Load the product image first, because it is the largest thing on the page.

## Report

- **Before:** tells found, grouped, and which mattered most
- **The idea** in one sentence
- **Changed**, and what replaced each tell
- **Kept on purpose**, and why
- **Needs you:** figures to prove, photos to supply, claims removed
- **Not verified:** anything that could not be seen running

Do not promise that nobody will think AI was used. Say what changed and why it suits this product better.
