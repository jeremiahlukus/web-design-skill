---
name: web-design
description: Design method and rules for every website and web page we build - landing and marketing pages, product home pages and prototypes, documentation and support pages, small web apps and dashboards. Use when designing or building a new page or site, restyling one, choosing colour, type, spacing, layout or motion for the web, designing a hero, pricing, forms, navigation, tables, empty, loading or error states, reviewing or auditing a site's design, accessibility or speed, or when a page is called generic, templated, cluttered, slow or "looks AI-made".
---

# Web design

A visitor gives a page about ten seconds. In that time they decide what it is, whether it is
for them, and whether the people behind it are careful. All three are decided by design:
what is said first, how fast it appears, whether it can be read, and whether it looks like
somebody chose it or like the template every other page came from. This skill is how we
get that right on every page. It is built from WCAG 2.2, web.dev, Nielsen Norman Group,
Baymard, the GOV.UK Design System, the published guidelines of Vercel, Stripe, Linear and
others, and four published design skills (`sources.md`).

**Files in this folder. Read the ones the work needs, in full, before designing:**

| File | Read it when |
|---|---|
| `foundations.md` | always, for a new page or a restyle: layout and responsive rules, type, colour, dark mode, depth, imagery, icons, motion, with the numbers |
| `patterns.md` | the page has a hero, navigation, pricing, a form, a table, a dialog, a footer, states, or is one of the page kinds below |
| `code.md` | before writing HTML and CSS: semantics, tokens, accessibility, speed, metadata, and the checks that prove them |
| `review.md` | before you report: the scored audit, the heuristics, the generic-page tells, the delivery checklist |
| `sources.md` | only if you need to know where a rule comes from |

## What kind of page is it?

The kind sets how bold it may be. Decide before anything else.

| Kind | The visitor | What leads |
|---|---|---|
| **Persuade** (landing, product home, pricing, a portfolio or a page selling someone's services) | decides and acts | one clear offer, real proof, a point of view. The most room for character. |
| **Read** (docs, support, articles, policies) | wants to understand | structure and typography. Quiet. |
| **Operate** (web app, dashboard, settings, tools) | gets a task done | consistency, density, speed, every state. Familiar patterns earn their place. |

## Eleven principles as questions

Ask them of every page. A "no" is a defect, not taste.

1. **Need.** What did the visitor come to do or learn, in their words? Is that the first thing on the page?
2. **Less.** What can be removed? (GOV.UK: "Do less." 37signals: a feature with no place in the design is not added.)
3. **Hard work.** Did we do the work to make it simple, or leave it to the visitor?
4. **Everyone.** Does it work with a keyboard, a screen reader, 200% zoom, a 320-pixel screen, a slow phone, in sunlight?
5. **Honest.** Is every number, quote and logo real? Is the price shown? Is declining as easy as accepting?
6. **Familiar.** Do links look like links, buttons like buttons, and does Back work?
7. **Fast.** Does the main content appear within 2.5 seconds on a phone, and stay put?
8. **Typography first.** Would it still be a good page as black text on white? (Most of the web is written language.)
9. **Specific.** Could this page belong to any other product? If so it is not designed yet.
10. **Consistent, not uniform.** The same thing looks and works the same; different things look different.
11. **Craft.** Is every alignment, state, word and edge deliberate?

## The method

### 1. Understand before drawing

Write down, in plain sentences:

- **Who arrives, from where, wanting what.** One visitor, one job, one action the page
  should lead to.
- **The material you really have**: the product itself, real screenshots, real numbers,
  real quotes with names, real photographs. And what you do not have. The page is designed
  from what is real; what is missing is left out, never invented.
- **The one sentence**: what this is and who it is for. If you cannot write it, no design
  will fix the page.
- **What it is not.** What is left out on purpose.

### 2. Decide the character

Three words it is and three it is not. One thing the visitor should remember. Then the
tokens, before any layout (`foundations.md`):

- a neutral scale tinted toward one anchor hue, one accent for action, meaning colours;
- one or two typefaces with their roles, a type scale of five or six sizes;
- a spacing scale, a radius family, one elevation rule, one light source;
- motion: what moves, how long, and what does not.

**Design it in greyscale first.** Then **check the plan against the default**: a centred
headline over three identical feature cards, an indigo-to-purple gradient, Inter with
nothing else, every section fading in. If the plan is what would be made for any product in
any category, change the generic part and say what you changed and why. Banning one look
only produces the next most likely one, so decide what it *is*: take the choice from the
subject (its materials, its trade, its vocabulary), not from a list of what to avoid.

### 3. Structure and words before style

- Write the real words first: headline, the one sentence, the action's label. Design
  around real copy at real length.
- Outline the page as headings only. It should read as a sensible summary.
- Decide what is on the first screen: what it is, who for, the action, and the one piece
  of proof. 57% of viewing time is spent there.
- Lay out every state before polishing one: loading, empty, error, long content, narrow
  screen (`patterns.md`).

### 4. Build

Semantic HTML first, then CSS from tokens, then the least JavaScript that does the job
(`code.md`). Mobile-first: the narrow layout is the base, wider ones add to it. No
framework, font, script or image is added without a reason you could say aloud.

### 5. Look at it

Design is not done until it has been seen rendered. With a browser: at 320, 768, 1280 and
1920 pixels wide, in each theme the page has, with the keyboard only, at 200% zoom, and with motion
reduced. Look as a designer: what does the eye land on first, and is that the point of the
page? Squint: does the hierarchy survive? Remove one thing. Then run `review.md`.

**With no browser** (an unattended build): say so in the report, run every check in
`code.md` that needs none, and reason through each width from the CSS. A page nobody has
seen is reported as not seen.

### 6. Have someone else review it

You cannot review your own page: you know what it was meant to say. When you can, hand the
live page and `review.md` to a reviewer who did not build it (another agent with no
history of the work is enough), ask it to be hard on the page, fix what it finds, and send
it back until it clears the bar. Report its scores, not your own.

### 7. Report

The screenshots or the statement that there are none, the audit score from `review.md`,
what was tried and rejected, what was assumed, and **what still looks weak**.

## The floor: never waived

Everything else is judgement. A page that breaks one of these is not finished.

1. Text contrast is at least 4.5:1 (3:1 for text of 24 px or more, or 18.66 px bold, and for icons and control outlines that carry meaning), in light and in dark. Placeholders count as text.
2. Everything works with the keyboard alone, in a sensible order, with a visible focus ring that nothing covers, and focus can always leave.
3. No horizontal scrolling, nothing cut off, and no text squeezed into a column too narrow to read (a word broken mid-way, a line of a dozen characters) from 320 pixels wide to 1920, and at 200% zoom.
4. Every image has `width` and `height` (or an aspect ratio) and a container that holds its space before it loads, and `alt` text that says what it is for; decoration has `alt=""`.
5. Every form field has a visible label above it. A placeholder is never the label.
6. One `h1`, headings in order with none skipped, landmarks (`header`, `nav`, `main`, `footer`), a `lang` on `html`, and a page title that names the page.
7. Links are `<a href>` and look like links; actions are `<button>`; nothing clickable is a `div`.
8. Touch targets are at least 44 x 44 px on a phone (24 x 24 for a dense desktop control), with space between. A link inside a line of running text (a sentence, or a "label: link" line in a list) is exempt; a link standing alone is not.
9. Colour is never the only signal; hover is never the only way to something.
10. Reduced motion is honoured: under `prefers-reduced-motion` nothing slides, zooms, parallaxes or loops. Nothing flashes more than three times a second. Scrolling is never taken over.
11. The main content of the first screen is in the HTML and does not shift as the page loads: no layout shift from late images, fonts or banners.
12. No invented numbers, testimonials, reviews, logos or customer counts, and no form or button that pretends to have done something it has not.
13. No dark patterns: the price and any recurring charge are shown before the action, nothing is pre-selected in the seller's favour, no fake urgency or scarcity, declining is as easy and as neutrally worded as accepting, no pop-up on arrival.
14. No tracking, analytics or third-party resource without a stated reason, and nothing non-essential stored before the visitor agrees.
15. Colour, type, spacing, radius, widths and measures, and motion come from tokens declared once, including the colours used in print; no literal values scattered through the CSS. The only literals outside the token blocks are breakpoints in media queries (which cannot read a token), unitless numbers, `0`, percentages and `fr`. Never `transition: all`.

## When rules conflict

The brief and the project's own rules win over this skill's defaults, except the floor. A
review still lists each default the project overrides, marked "by decision". Where a
project forbids something this skill suggests (web fonts, any external request, any
script), the project wins and the design works within it: the system font stack and no
JavaScript can carry an excellent page. When two readings of a rule are possible, choose
the one the visitor would not notice.
