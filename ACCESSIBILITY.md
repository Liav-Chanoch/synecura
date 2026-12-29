# Accessibility baseline

This file is the standing reference for accessibility on synecura.com. Every
change to the site should be checked against it before it is committed.

Standard targeted: the Equal Rights for Persons with Disabilities (Service
Accessibility Adjustments) Regulations, 5773-2013, and Israeli Standard
5568, which follows WCAG 2.0 at level AA.

The public statement lives at `/accessibility/` and is linked from the
footer of every page. If anything in this file changes, that page changes
with it, and its "last updated" date moves.

## What is built

Everything is in the pages themselves. No third party widget, no account,
no API key, nothing fetched from anyone else at runtime. A compliance
feature that depends on someone else's uptime is not one.

Three pages carry the whole implementation:

| Page | File |
| --- | --- |
| Home | `index.html` |
| Confirmation after the contact form | `thank-you/index.html` |
| Accessibility statement | `accessibility/index.html` |

Each page has its own copy. There is no shared include and no build step, so
**a change to the toolbar has to be applied to all three files separately.**
Do not generate one from another with `sed`: the three palettes differ and a
mirror would silently overwrite them.

### The toolbar

A round button fixed bottom left, clear of the booking pill at both ends of
the viewport. It opens a panel of seventeen controls in three groups.

Navigation:

| Control | Class on `<html>` | What it does |
| --- | --- | --- |
| Reading guide | `a11y-guide` | A rule that follows the pointer |
| Reading mask | `a11y-mask-on` | Shades all but a band around the pointer |
| Hide images | `a11y-noimg` | Hides `img` and `canvas` |
| Stop animations | `a11y-no-motion` | Freezes transitions, animations and both canvas loops |
| Mute media | none, acts on elements | Mutes and pauses every `video` and `audio` |
| Read page aloud | none, transient | `window.speechSynthesis` on the main content |
| Page structure | none, transient | Lists the headings, jumps and focuses |
| Big light cursor | `a11y-cur-light` | Large pointer, white fill |
| Big dark cursor | `a11y-cur-dark` | Large pointer, black fill |

Colors:

| Control | Class on `<html>` | What it does |
| --- | --- | --- |
| High contrast | `a11y-contrast` | Black ground, white text, yellow links and controls, white borders |
| Invert colors | `a11y-invert` | `filter: invert(1) hue-rotate(180deg)`, reversed again on pictures |
| Grayscale | `a11y-grayscale` | `filter: grayscale(1)` |
| Underline links | `a11y-underline` | Underlines every link |

Text:

| Control | Class on `<html>` | What it does |
| --- | --- | --- |
| Increase text size | `a11y-text-1/2/3` | `--ts` 1.12, 1.25, 1.4 |
| Decrease text size | `a11y-text-down` | `--ts` 0.88 |
| Letter spacing | `a11y-tracking` | `--tr` 0.06em |
| Line height | `a11y-lineheight` | 1.9 on body copy |
| Readable font | `a11y-font` | Arial everywhere |

Three pairs are mutually exclusive: the two cursors, invert against
grayscale, and increase against decrease. Turning one on turns its partner
off.

Also: a skip link, a focusable `<main>` landmark, and a reset that clears
every class and every stored key.

### How the mechanisms work

Read these before changing anything in a stylesheet.

- **Every switch is a class on `<html>`** and a key in `localStorage` under
  the `a11y:` prefix. An inline script in `<head>` puts the saved classes on
  before the first paint, so a returning visitor never sees the page
  unadjusted and then corrected. **If you add a switch, add it to that head
  script too**, or it will not survive a reload.
- **Text size works through `--ts`.** The type scale is in pixels, so a root
  `font-size` would move nothing. Every `font-size` in every stylesheet is
  written `calc(<value> * var(--ts))`. **A new `font-size` must be written
  that way** or it will not scale.
- **Letter spacing works through `--tr`.** Every `letter-spacing` is written
  `calc(<value> + var(--tr))`, which adds space to the labels that are
  already tracked instead of flattening them. Body copy declares no tracking
  of its own, so the switch also sets a baseline on `body`.
- **Stop animations reaches the canvases through the script, not the
  stylesheet.** The two network drawings run on `requestAnimationFrame`. The
  `reduce` object in each page's script is a getter over both the reduced
  motion media query and the `a11y-no-motion` class. **A new animation that
  does not go through CSS must read that same object.**
- **Filters go on `<html>`, not on `body`.** On the root element a filter
  does not become a containing block for fixed descendants, so the fixed
  header and the toolbar keep their place. Verified at scroll.
- **The toolbar is skinned from `--a11y-*` tokens** so the same structure
  sits on paper and on the dark shell. A new page declares its own token
  block and reuses the rest unchanged.

## Color tokens

Ratios are measured against the worst surface each token actually sits on.
The three papers are `--paper #F6F2EB`, `--paper-raised #FBF8F3` and
`--paper-deep #EFE9DF`; paper-deep is the darkest and so the worst case.

### Safe for text on the light pages

| Token | Value | Worst ratio | Use |
| --- | --- | --- | --- |
| `--ink` | `#221C17` | 13.95 | Headings, body emphasis, form values |
| `--ink-soft` | `#4A4038` | 9.04 | Client names |
| `--body` | `#6E6359` | 4.84 | Body copy |
| `--muted` | `#6F655C` | 4.71 | Labels, eyebrows, footer, placeholders |
| `--faint` | `#776B60` | 4.64 | Indexes and minor labels. **Paper and raised paper only**, it does not clear the floor on paper-deep |
| `--accent` | `#9B4A32` | 5.09 | Accent text and links |

### Safe for text on the dark confirmation page

Measured against `#201A16`, the lightest point of that page's gradient.

| Token | Value | Ratio |
| --- | --- | --- |
| `--ink` | `#EFE7DA` | 14.02 |
| `--body` | `#CBBFB0` | 9.52 |
| `--dim` | `#948779` | 4.92 |
| `--accent-text` | `#C87056` | 4.84 |

### Decorative only, never for text

| Token | Value | Why |
| --- | --- | --- |
| `--amber` | `#CE8A52` | 2.32 on raised paper. Canvas energy only |
| `--sys1/2/3` | `#B4562F`, `#D0A05C`, `#C2703A` | Tuned for a 1px canvas stroke. For text use `SYS_TEXT`: `#A9502B`, `#8E6326`, `#A05C2F` |
| `--hair`, `--hair-2`, `--hair-3`, `--card-line` | ink at 0.09 to 0.22 | Dividers between sections. Never a control's edge |
| `--accent`, as a button ground | `#9B4A32` | Only with `--paper` on top, 5.50. Never with the dark shell, 3.08 |

### Borders

A border a visitor must see in order to work the control it belongs to uses
`--edge`: `rgba(34,28,23,0.52)` on the light pages, 3.32 to 3.37 against all
three papers, and `rgba(239,231,218,0.42)` on the dark page, 3.52. Hairlines
that only divide sections stay faint, which is the design language.

### One trap

The fixed header's background gradient once faded to full transparency. Any
dark element scrolling under it took the nav text to about 1.1:1. Its floor
is now 0.97 opacity, which holds the nav at 4.97 against solid ink. **Do not
lower that floor.**

## Escalation contacts

Read off the commission's own gov.il service page on 29 December 2026, not
from a blog or from memory. Re-check before each republish of the statement.

Source: `https://www.gov.il/he/service/application_for_information_people_with_disabilities`

Commission for Equal Rights of Persons with Disabilities, Ministry of
Justice. In Hebrew: נציבות שוויון זכויות לאנשים עם מוגבלות, משרד המשפטים.

| Channel | Value |
| --- | --- |
| Telephone | `*6763`, Sunday to Thursday 08:00 to 16:00 |
| From abroad | `972-8-6831675` |
| Email | `pniotnez@justice.gov.il` |
| Online form | `https://govforms.gov.il/mw/forms/PublicQueries@justice.gov.il` |
| Fax | `02-6462881` |
| Post | ת"ד 34255, סניף שטנר, ירושלים 9134100 |

Accessibility coordinator: Liav Chanoch, `info@synecura.com`.

## Checklist before every commit

Run this against anything that touches markup, styles or copy.

1. **Scan.** Serve the site and run axe-core against each changed page:

   ```js
   const s = document.createElement('script');
   s.src = 'https://cdnjs.cloudflare.com/ajax/libs/axe-core/4.9.1/axe.min.js';
   document.head.appendChild(s);
   await new Promise((res, rej) => { s.onload = res; s.onerror = rej; });
   const results = await axe.run(document, { runOnly: ['wcag2a', 'wcag2aa'] });
   console.log(results.violations);
   ```

   `violations` must be empty. Check the default state, the toolbar open, the
   service overlay open, and high contrast. **Change the class and run the
   scan in a separate step**: a transition that has not painted yet reports
   its starting colour, which looks like a failure that is not there.
2. **Read the incomplete list too.** Anything axe cannot resolve, because a
   gradient or an overlapping panel hides the background, gets measured by
   hand against the token table above. Do not let it pass unexamined.
3. **New color pair?** Compute the real ratio, including any rgba
   compositing onto the surface actually behind it. 4.5:1 for normal text,
   3:1 for text at or above 24px or bold at or above 18.66px, 3:1 for the
   border of a control.
4. **New image?** Real descriptive alt text, or `alt=""` plus
   `aria-hidden="true"` if it is decoration. Never a filename.
5. **New interactive element?** It needs an accessible name, a visible focus
   ring, a target of at least 44px on a phone, and it must not sit inside
   anything `aria-hidden`.
6. **New font size or letter spacing?** Write it as `calc(X * var(--ts))` or
   `calc(X + var(--tr))`.
7. **Keyboard.** Tab the page at desktop width. Focus order follows the
   page, nothing is unreachable, nothing is focusable while hidden.
8. **No em dash.** `grep -c $'\u2014' <file>` must be 0.

## Known open gaps

Stated here and in the public statement. Do not let the two drift apart.

- The coordinator takes enquiries by email only. A telephone route is
  required by the regulations and is not yet published.
- No audit by a certified accessibility auditor, in Hebrew
  בודק נגישות מוסמך. This is good-faith work measured against the standard,
  not a certified compliance guarantee.
- No testing against real screen readers. An automated scan checks a known
  list of faults and nothing else.
- The statement is published in English only. No Hebrew version yet.
- There is no video or audio on the site. If any is added it needs captions
  and a transcript, and that requirement in particular should be confirmed
  by a certified auditor.
- Three earlier design copies remain on the server at `/green/`, `/blue/`
  and `/v5/`. They are linked from nowhere, excluded from search, and have
  not been brought to this standard.
- The booking button is not wired to a booking system.
