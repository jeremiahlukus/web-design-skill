# Code: how each rule is met in HTML and CSS, and the checks that prove it

Use what the project already uses (its framework, its build, its CSS approach). These
rules are about what reaches the browser, and hold whatever produced it.

## HTML first

- **The content is real HTML.** A page drawn on a canvas (Flutter web, a game engine, a
  WebGL scene standing in for a document) has no headings, links or text for a search
  engine, a screen reader, find-in-page or a translator, and nothing appears until its
  script has loaded. It cannot meet floor rules 2, 6, 7 or 11 whatever it looks like. For a
  page people read, say so and rebuild it as HTML; keep the canvas for the part that is
  truly a canvas.

- **The first rule of ARIA**: if a native element does the job, use it, and add no role.
  `<a href>` navigates, `<button>` acts, `<details>` discloses, `<dialog>` is a modal,
  `<label for>` names a field, `<table>` holds tabular data with `<th scope>`. Pages that
  use ARIA average more errors than pages that do not.
- **Landmarks**: `header`, `nav`, `main` (one), `footer`; `aside`, `search` where they
  apply. Label a `nav` when there is more than one (`aria-label="Footer"`).
- **Headings**: one `h1` that says what the page title leads with (the title may add a
  descriptor after it), then `h2`, `h3` in order, none skipped, none chosen for its size.
- `<html lang="en">`. `<title>` unique and descriptive, about 60 characters or it is cut
  off in search results, the site name after a delimiter.
- A skip link first: `<a class="skip" href="#main">Skip to main content</a>`, visible on
  focus.
- Images: `alt` says what the image is *for*; `alt=""` for decoration; an image inside a
  link describes the destination. Always `width` and `height`, and a container with a
  definite width: `width` and `height` only reserve space when the box they scale into has
  one. A grid or flex item that shrink-wraps its lazy images is zero-sized until they load.
- An accessible name contains the visible text: an `aria-label` on a link that reads
  "GitHub" starts with "GitHub".
- Icon-only controls have a name (`aria-label` or visually hidden text). Decorative SVG is
  `aria-hidden="true"`. Nothing focusable is ever `aria-hidden`.
- Status changes that do not move focus are announced: `role="status"` (polite) or
  `role="alert"` (errors).
- No `tabindex` above 0. No click handler on a `div` or `span`.
- The page works with JavaScript off, or at least shows its content.

## CSS from tokens

```css
:root {
  color-scheme: light dark;
  /* colour: semantic names, valued per theme */
  --surface: oklch(98.5% 0.004 250);   --surface-raised: oklch(100% 0 0);
  --text: oklch(22% 0.02 250);         --text-muted: oklch(45% 0.02 250);
  --border: oklch(88% 0.01 250);       --accent: oklch(52% 0.17 255);
  --focus: var(--accent);
  /* space, radius, type, motion */
  --space-1: 0.25rem; --space-2: 0.5rem; --space-3: 0.75rem; --space-4: 1rem;
  --space-6: 1.5rem;  --space-8: 2rem;   --space-12: 3rem;   --space-16: 4rem;  --space-24: 6rem;
  --radius-s: 6px; --radius-m: 10px; --radius-l: 16px;
  --text-body: 1.0625rem; --text-lead: 1.25rem;
  --text-h2: clamp(1.75rem, 1.2rem + 2vw, 2.5rem); --text-h1: clamp(2.25rem, 1.4rem + 4vw, 4rem);
  --ease-out: cubic-bezier(0.2, 0, 0, 1); --dur-fast: 150ms; --dur: 220ms;
}
@media (prefers-color-scheme: dark) {
  :root { --surface: oklch(17% 0.01 250); --surface-raised: oklch(22% 0.012 250);
          --text: oklch(94% 0.005 250); --text-muted: oklch(72% 0.01 250);
          --border: oklch(32% 0.012 250); --accent: oklch(72% 0.13 255); }
}
```

(Example values, not a palette to copy: mix the colours for the page.)

- Every colour, size, space, radius and duration in the rest of the CSS is a `var()`.
  No hex, no bare pixel spacing, outside the token block (floor 15).
- A small, honest base: `*, ::before, ::after { box-sizing: border-box }`;
  `html { -webkit-text-size-adjust: 100% }`; `body { margin: 0; line-height: 1.5;
  font-family: system-ui, ...}`; `img, svg, video { max-inline-size: 100%; block-size:
  auto; display: block }`; `input, button, select, textarea { font: inherit }`.
- **Overflow**: long words and URLs wrap (`overflow-wrap: break-word`); wide tables and
  code scroll inside their own box (`overflow-x: auto`), and that box is focusable.
- **Focus**: `:focus-visible { outline: 2px solid var(--focus); outline-offset: 2px }`.
  Never `outline: none` without a replacement. 3:1 against what is behind it.
- **Reduced motion**: put transitions and animations inside
  `@media (prefers-reduced-motion: no-preference) { ... }`.
- **Hover**: `@media (hover: hover) { a:hover { ... } }`.
- `transition: <property> var(--dur) var(--ease-out)` naming the property; never `all`.
- Layout with grid and flex and `gap`; `minmax(0, 1fr)`; logical properties.
- Print: a readable page comes out of `@media print`. Re-value the colour tokens there
  (black on white) so headings, links and anything set in a light text token do not print
  invisibly; hide navigation and buttons.
- Literals: breakpoints in media queries cannot read a token and stay literal. Everything
  else, including widths, measures, `z-index` steps you reuse and print colours, is a token.

## Speed

Targets (75th percentile, phone): **LCP 2.5 s or less, INP 200 ms or less, CLS 0.1 or
less.** A second of delay costs visitors; faster pages measurably sell more.

- The first screen's content is in the HTML. Its main image is an `<img>` in the markup
  with `fetchpriority="high"`, never lazy, never injected by script, never CSS-only.
- Everything else below the fold: `loading="lazy"` with dimensions.
- AVIF or WebP, sized for the slot: `srcset="a.avif 600w, b.avif 1200w" sizes="(min-width:
  60em) 50vw, 100vw"`.
- CSS in one small file (or inlined if tiny). Scripts `defer` or `type="module"`, at the
  end; none needed to see the content.
- Fonts: see `foundations.md`. System fonts cost nothing. WOFF2 is preferred; a subset
  TTF of 20 to 40 KB is acceptable when no converter is at hand. Say which was shipped.
- Nothing is inserted above existing content after load (banners, consent, late embeds):
  reserve its space or put it below.
- Third-party scripts are the usual cause of a slow page. Each one needs a reason; most
  pages need none.
- A sensible budget for a landing page: under about 170 KB compressed to first render,
  under about 500 KB in all, a handful of requests. (The median page is 2.6 MB: do not aim
  at the median.)
- Cache static files with a long lifetime and a hashed name.

## Metadata

- `<meta name="viewport" content="width=device-width, initial-scale=1">` (never disable
  zoom).
- `<meta name="description">`, unique per page, one or two plain sentences.
- `<link rel="canonical">` when a page has more than one address.
- Open Graph: `og:title`, `og:description`, `og:url`, `og:image` at 1200 x 630, and
  `twitter:card` = `summary_large_image`.
- `robots.txt` naming a `sitemap.xml` that lists every page meant to be found.
- A favicon (SVG plus a PNG fallback), an `apple-touch-icon`, `theme-color` matching the
  surface in each scheme.
- `noindex` for anything not meant to be found (a prototype, a preview).
- Structured data only for what is visibly on the page: no price the page does not show,
  no profile it does not link.
- The words people would search for are in the visible text (the opening line, a
  heading), not only in the title.
- The share image says what the page says now. It is the first thing a client sees when
  the link is sent to them, and it goes stale without anyone noticing.

## Checks

**Without a browser** (always possible; run them and report the output):

- Structure: exactly one `h1`; heading levels never jump; one `main`; `html` has `lang`;
  `title` and meta description present; every `img` has `alt`, `width`, `height`; every
  input has a label; no `<div onclick>`, no `href="#"` used as a button; no `tabindex`
  above 0.
- CSS: no colour or pixel spacing literal outside the token block; no `transition: all`;
  no `outline: none` without a `:focus-visible` rule; no `100vh` / `100vw` on layout; a
  `prefers-reduced-motion` block exists if anything animates; hover rules sit inside
  `(hover: hover)`.
- Contrast: compute the ratio for every text and background pair in the tokens, both
  themes, and list them. (Relative luminance from sRGB; convert OKLCH first.)
- Weight: total bytes of HTML, CSS, JS, fonts and images; number of requests; any
  external host contacted.
- Words: count the words on the first screen; search for the banned words and for
  placeholder content.
- Links: every internal link resolves; every external link is `https` and answers (a 403
  to a script from a site that blocks robots is not a broken link).
- Print: the colour tokens are re-valued for paper and the text tokens meet contrast there.
- Search: structured data parses; titles are unique; the sitemap lists only real pages.
- Validate the HTML if a validator is available.

**With a browser** (do these whenever one is available):

- Screenshots at 320, 768, 1280 and 1920 wide, light and dark; the first screen at
  1280 x 800.
- Tab through the whole page: order, visible focus, nothing trapped, nothing unreachable;
  Escape closes what opened.
- 200% zoom and 400% zoom (reflow at 320 px equivalent); text spacing increased.
- Reduced motion on; forced colours on.
- No horizontal scrollbar at any width (`document.documentElement.scrollWidth` equals
  `clientWidth`).
- Measure the narrowest block of text at 320 px: a paragraph or heading under about
  12rem wide beside a fixed-width image is broken, even though nothing overflows. Stack it.
- Measure every link and button on every page, the 404 included: list any that stand
  alone and are under 44 px on a phone width. No static check finds these.
- A cold load with the cache off and the network slowed: does anything jump as images and
  fonts arrive? Scroll the whole page and compare its height before and after.
- Lighthouse or equivalent for LCP, CLS, accessibility; an automated accessibility scan
  (it catches about a third of problems: it does not replace the keyboard pass).
- A screen reader reads the page title, landmarks, headings and the form in a sensible
  order.

**Keep the checks with the site.** Put the no-browser checks in one small script in the
repository (standard library only) and run it in the deploy workflow before publishing, on
every push, so the floor is held after you leave. Publish only from the main branch.

**Narrow widths when the browser window will not go that small**: load the page in an
iframe of the width under test (320, 375) and compare its `scrollWidth` with that width;
list the elements whose right edge passes it. Long unbreakable strings shown large (an
email address, a URL, a file name) are the usual cause: give them a fluid size and
`overflow-wrap: anywhere`. A structure check will not find this.

**What a check does not prove.** A contrast script sees the colours you gave it, not text
over an image. A structure check does not know whether the headline is clear. A
screenshot does not show a keyboard trap. Say which checks were run and which were not.
