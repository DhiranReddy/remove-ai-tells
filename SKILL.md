---
name: remove-ai-tells
description: Find and replace the design habits that make a page, dashboard or phone app look AI-generated. Use for "looks like ChatGPT made it", AI slop, a vibe-coded app or dashboard, generic landing pages or a premium hero.
---

# Remove AI tells

A tell is a design choice nobody made. Cream backgrounds, sparkle icons and rows of three cards are all fine when they have a reason. They look generated when they arrive together by default. So the job has two halves: take out the defaults, then make real choices in their place. Stopping after the first half leaves a page that is clean and forgettable.

For small faults in a design that should stay as it is, use a polish pass instead.

## Workflow

1. **Look at the rendered page** at phone and desktop width, and read the code. Note the brand, the audience, and what the page must get people to do.
2. **Audit** against the list below. For a dashboard or a phone app, use its own section further down as well. For each tell found, decide: keep, change or remove. Keep it if you can say what it does for this page. "It looks nice" is not a reason.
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

## Dashboards and app screens

People come back to these every day to get something done, so the aim is calm and quick to read, not memorable. Skip the big idea and the hero. Ask instead: **what question does someone open this screen to answer?** That answer gets the most room.

| Tell | Instead |
|---|---|
| Gaps that nearly match: 26, 31, 34, 41 px | A few steps from one scale, such as 8, 16, 24 and 32. The same kind of gap gets the same step everywhere |
| White cards with shadows floating on grey | One surface with thin lines. Keep shadows for things that really float, such as menus |
| A row of small separate stat cards | One strip with dividers, if the numbers belong together |
| A grey box behind every icon, and a pill around every count | The bare icon, and a plain number aligned to the right |
| The same thin outline icons everywhere, picked by habit | One family, each icon chosen for its meaning. Fill the active one |
| Sidebar items that start at slightly different places | One left edge per level. Child items sit under the parent's label, joined by a thin line if the tree is deep |
| Everything in the same grey | Dark for names and numbers, lighter for details. Colour only where it carries a meaning |
| The same number shown twice, such as "2", a bar and a ring | One of them. Use the space for what people act on: who has it, when it is due |
| A bar chart and a donut because dashboards have them | A chart that answers the question, with the main figure written large above it. If four numbers say it, write four numbers |

**Work in this order**, because each step shows up faults in the next: remove what nobody uses, then gaps, surfaces and corners, left edges, icons, text, and charts last. Look at the screen after each one.

To list the gaps instead of guessing, run this in the page. Many values within a few pixels of each other are the fault:

```js
const n = {};
document.querySelectorAll('body *').forEach(e => {
  const s = getComputedStyle(e);
  ['rowGap', 'columnGap', 'paddingTop', 'paddingLeft', 'marginTop', 'marginBottom'].forEach(k => {
    const v = parseFloat(s[k]); if (v > 0) n[v] = (n[v] || 0) + 1;
  });
});
console.table(Object.entries(n).map(([px, uses]) => ({ px: +px, uses })).sort((a, b) => a.px - b.px));
```

A strip that wraps on a phone without leaving holes:

```css
.stats { display: flex; flex-wrap: wrap; gap: 1px; overflow: clip; border: 1px solid var(--line); border-radius: 12px; background: var(--line); }
.stats > * { flex: 1 1 180px; padding: 16px; background: var(--surface); }
```

Use a solid colour for `--line` here, since a see-through one looks darker where it overlaps.

**Where a tidy-up goes wrong**
- **Hiding labels to look clean.** A column of bare icons makes people guess. Keep the words, or let people collapse the column themselves. Bare icons still need an accessible name and a tooltip.
- **Decorating again.** A different bright colour on every menu icon, dot patterns and coloured corner icons are new tells replacing old ones.
- **Trend arrows on things that are not trends.** "2 due today" with a green upward arrow says something false. Green should mean good, not just up.
- **Swapping in a nicer chart with new data.** Only show figures the app really has. If a better chart needs data that is not collected, say so and keep the old one.
- **Losing the main action.** If "New item" is what people do most, it stays the strongest button on the screen.
- **Stopping at the look.** Even gaps do not fix a screen that is hard to use. Do the main task yourself before and after, and check empty, loading, error and very long content.
- **New typing mistakes.** Compare every label with the original.

## Phone apps

For native apps and for websites used like apps. Take the last section's order of work too: structure first, looks after.

| Tell | Instead |
|---|---|
| "User Name 3", lorem ipsum, grey circles for faces | Believable content while designing: long and short names, real places, a missing photo. Use only photos you may use. Mark samples as samples, and never pass them off as real users or reviews |
| Purple first, layout later | Get every screen right in black, white and grey. Then add one accent, for the main action and for what is selected |
| "Unlock Your Ultimate Tennis Journey Today" | A title short enough for one line that says what is on the screen, such as "Who's playing?" |
| "Discover Nearby Players" under an icon | One or two words: "Players", "Courts" |
| A line under every row, heading and column | Space. Keep a line only where rows are hard to tell apart |
| Long names running under a button | The name wraps and the button keeps its size. Test with the longest name you can find |
| Text on a colourful gradient | A plain surface, or a photo with a soft dark fade behind the words |
| A different card on every screen | One card: same corners, padding and background, built once and reused |
| Photos in circles, squares and wide boxes in one list | One shape for each kind of picture, cropped around the subject |
| A status bar in a different colour from the screen | The screen's own background runs up behind it, and the clock stays readable |
| The keyboard covers the button | The button moves up with the keyboard, or sits right after the last field |
| Settings as one long list | Groups of 3 to 6 with a short heading. Delete account sits alone at the end |
| 2026-12-19T15:04:11Z | "Just now", "Yesterday", "Tuesday", then a date. Bookings, payments and deadlines always show the exact date and time |
| A letter on a gradient square as the app icon | One simple picture from what the app is about, still clear at the smallest size |

Check these as well: text starts at the left, all icons come from one set, every section heading has the same space above it, and every button visibly reacts to a press.

**Short titles and labels must still survive large text.** Turn the phone's text size up. Titles then wrap to two lines, and nothing gets cut off.

**In a native app,** use the platform's own parts for the status bar, keyboard, grouped settings and press feedback: safe areas and `Form` in SwiftUI, insets and `ListItem` in Compose, safe-area and keyboard-avoiding views in React Native. They follow the phone's settings for free.

**On the web, two of these have changed:**

- **Status bar.** Safari on iOS 26 and later ignores `theme-color` and takes the colour from the page: the `body` background, or a fixed bar at the edge. So give both a solid background. Keep `theme-color` for Android and for sites installed on the home screen.
- **Keyboard.** `interactive-widget=resizes-content` in the viewport tag moves a fixed button above the keyboard in Chrome on Android. Safari does not support it, so measure the space there. Better still, avoid a fixed button on forms: placed after the last field, it scrolls and needs no code.

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, interactive-widget=resizes-content">
```

```css
html, body { background: var(--surface); }
.actions { position: fixed; inset-inline: 0; bottom: 0; translate: 0 calc(var(--keyboard, 0px) * -1); padding: 12px 16px max(12px, env(safe-area-inset-bottom)); background: var(--surface); }

.person { display: flex; align-items: center; gap: 12px; }
.person__name { flex: 1; min-width: 0; overflow-wrap: break-word; }
.person > img, .person > button { flex: none; }

.thumb { width: 100%; aspect-ratio: 1; object-fit: cover; border-radius: 12px; } /* add object-position when the subject is off-centre */
```

```js
const view = window.visualViewport;
function liftAboveKeyboard() {
  if (view.scale > 1.01) return; // pinch zoom, not a keyboard
  const hidden = Math.max(0, innerHeight - view.height - view.offsetTop);
  document.documentElement.style.setProperty('--keyboard', `${hidden}px`);
}
view?.addEventListener('resize', liftAboveKeyboard);
view?.addEventListener('scroll', liftAboveKeyboard);

// Put the exact time in <time datetime="…" title="…"> around the result
function when(date, now = new Date(), locale) {
  const midnight = d => new Date(d.getFullYear(), d.getMonth(), d.getDate());
  const days = Math.round((midnight(now) - midnight(date)) / 864e5), minutes = Math.floor((now - date) / 6e4);
  const relative = new Intl.RelativeTimeFormat(locale, { numeric: 'auto' });
  const show = options => new Intl.DateTimeFormat(locale, options).format(date);
  if (minutes >= 0 && minutes < 60) return minutes ? relative.format(-minutes, 'minute') : relative.format(0, 'second');
  if (days === 0) return show({ hour: 'numeric', minute: '2-digit' });
  if (Math.abs(days) === 1) return relative.format(-days, 'day');
  if (days > 1 && days < 7) return show({ weekday: 'long' });
  return show({ day: 'numeric', month: 'short', year: date.getFullYear() === now.getFullYear() ? undefined : 'numeric' });
}
```

Test the keyboard on a real iPhone and a real Android phone. A desktop browser's phone view has no keyboard, so it proves nothing here.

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
