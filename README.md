# web-design-skill

A design skill for [Claude Code](https://claude.com/claude-code) and other coding agents
that build websites: landing and product pages, documentation, small web apps and
dashboards, static prototypes.

An agent left alone builds the page every agent builds: a centred headline over three
identical cards, an indigo gradient, grey text nobody can read, every section fading in,
a headline that could describe any product. It loads, and nobody trusts it. This skill
gives the agent what a designer and a careful front-end engineer bring: a method, the
standards' real numbers, the patterns research says work, and a hard review at the end.

It is plain Markdown. No scripts, no engine, nothing to run or trust. It never asks the
user a question it could answer itself, so it works for agents running unattended.

## What is in it

| File | What it holds |
|---|---|
| [`SKILL.md`](skills/web-design/SKILL.md) | three kinds of page (persuade, read, operate); eleven principles as questions; a six-step method; **the floor**, fifteen rules that are never waived |
| [`foundations.md`](skills/web-design/foundations.md) | layout and responsive rules, type, colour in OKLCH, dark mode, depth, imagery, icons, motion |
| [`patterns.md`](skills/web-design/patterns.md) | landing pages, reading pages, web apps and tables, navigation, buttons, forms, dialogs, loading, empty and error states, replacing a live site, consent, words |
| [`code.md`](skills/web-design/code.md) | semantic HTML, CSS from tokens, speed (Core Web Vitals), metadata, and the checks that prove them, with and without a browser |
| [`review.md`](skills/web-design/review.md) | the ten-second test, a scored audit out of 40, five visitors, the tells of a generic or generated page, a delivery checklist, the report's shape |
| [`sources.md`](skills/web-design/sources.md) | where every rule comes from |

## The floor

A page that breaks one of these is not finished, whatever else is true of it:

1. Text contrast at least 4.5:1, in light and dark, placeholders included.
2. Everything works with the keyboard, with a visible focus ring nothing covers.
3. No horizontal scroll from 320 to 1920 pixels, or at 200% zoom.
4. Every image has dimensions and alt text.
5. Every form field has a visible label above it.
6. One `h1`, headings in order, landmarks, a language, a real title.
7. Links are links and buttons are buttons.
8. Touch targets at least 44 px.
9. Colour is never the only signal; hover is never the only way.
10. Reduced motion is honoured; scrolling is never taken over.
11. The first screen's content is in the HTML and does not shift.
12. No invented numbers, testimonials or logos; no fake success.
13. No dark patterns.
14. No tracking or third party without a reason and consent.
15. Everything from tokens; never `transition: all`.

The full wording is in `SKILL.md`.

## Install

As a plugin:

```sh
/plugin marketplace add jeremiahlukus/web-design-skill
/plugin install web-design@web-design-skill
```

Or copy the folder:

```sh
git clone https://github.com/jeremiahlukus/web-design-skill.git
cp -R web-design-skill/skills/web-design ~/.claude/skills/web-design
```

Then ask for design work ("design the pricing page", "audit this site") and the skill
loads; or name it: `/web-design`.

## How it was made

Researched in December 2026 from WCAG 2.2, web.dev, MDN, Nielsen Norman Group, Baymard,
the GOV.UK Design System, Vercel's Web Interface Guidelines, and the published accounts of
Stripe, Linear, Figma and others. Ideas were taken, with credit, from four published design
skills: Anthropic's frontend-design, Hallmark, Impeccable and UI UX Pro Max.

Its first use was on a real personal site that had been built as a canvas-rendered app:
no headings, links or text in the page, and a 2 MB script before anything appeared. Rebuilt
with the skill as plain HTML and CSS it is about 120 KB with real structure, and the
rebuild taught the skill three things it now says: content must be real HTML, a replaced
single-page app leaves a service worker and old addresses behind, and a structure check
does not catch an email address overflowing a phone.

## Limits

- It is about what reaches the browser, not about any framework.
- It has been used on one site so far. If it is wrong or unclear on yours, open an issue
  with the page and what it told you.
- A check cannot say whether a page is good. The skill tells the agent to look at the
  rendered page, and to say so when it could not.

## See also

[app-design-skill](https://github.com/jeremiahlukus/app-design-skill): the same idea for
mobile apps (Flutter, iPhone first).

## License

MIT. See [`sources.md`](skills/web-design/sources.md) for the work this draws on.
