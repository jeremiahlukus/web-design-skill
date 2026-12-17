# Foundations: layout, type, colour, depth, imagery, icons, motion

Sources are in `sources.md`. Where a number is practice, not a standard, it says "common".

## Layout and responsive

- **Mobile-first.** The narrow layout is the base; `min-width` queries add to it.
  Breakpoints come from where the content breaks, not from device names. Use container
  queries for a component that lives in different widths, media queries for the page.
- **It must hold from 320 px to 1920 px** with no horizontal scroll (floor 3). At very wide
  screens the container is capped and centred (common: 1100 to 1280 px for a page, up to
  about 1440 for an app); the gutters grow, the columns do not multiply.
- **Running text is 45 to 75 characters wide**, 66 ideal. Do not trust `66ch` to give it:
  `ch` is the width of a zero, wider than an average letter, so `66ch` renders about 80 to
  90 characters. Use about `34rem` for 17 px body text (or roughly `52ch`), then count the
  characters on a rendered line. Never a paragraph across the full container.
- **Spacing scale**: 2, 4, 8, 12, 16, 24, 32, 48, 64, 96, 128. Nothing off it. Related
  things are closer than unrelated things, always. More space above a heading than below
  it (about twice). Sections are separated generously (common: 96 to 128 px on desktop, 48
  to 64 on a phone) and not all the same way: a change of background, a rule, or space.
- **Start with too much space and remove.** Separate with space first, then a background
  change, then a hairline. Borders around everything, and a card inside a card, are the
  commonest marks of an undesigned page.
- **Align to few lines.** One or two left edges on a page. Centre only short, standalone
  text; body text is left-aligned (start-aligned). At most two centred things in a hero.
- **Grids.** `minmax(0, 1fr)` for tracks that hold images or long words, so nothing
  overflows. A row of equal cards is a choice, not a default: vary widths when the content
  is not equal.
- **Viewport height.** Never `100vh` for a full-height section (it overflows under mobile
  browser bars): `min-height: 100svh`, or let content set the height. Never `100vw` for
  width (it ignores the scrollbar): `width: 100%`.
- **The first screen.** The headline, the one sentence, the primary action and the main
  visual's subject are all visible without scrolling at 1280 x 800 and on a phone.
- **Safe areas** on phones: pad fixed bars with `env(safe-area-inset-*)`.
- **Touch and hover.** Hover styles go inside `@media (hover: hover)`, always with a
  `:focus-visible` twin. Nothing essential is revealed only on hover. Targets grow under
  `(pointer: coarse)`.
- **Logical properties** (`margin-inline`, `padding-block`, `inset-inline-start`) so the
  layout mirrors for right-to-left text.
- **Sticky headers** only when needed constantly: short, opaque, and never covering the
  focused element or an anchored heading (`scroll-padding-top`, `scroll-margin-top`).

## Type

- **Body 16 to 19 px** (GOV.UK uses 19), never below 16 on a phone. Small print no smaller
  than 12 px. Line height 1.5 for body (1.3 to 1.45 for larger text, about 1.05 to 1.2 for
  big headings), set without units.
- **A scale of five or six sizes**, each with its line height, as tokens. A fluid size
  counts as one; a one-off size for a single element counts too, so fold it into the scale. Common ratios
  1.2 to 1.333. Fluid headings with `clamp(min, preferred, max)`, never `vw` alone (it
  defeats zoom). An example: body 1rem, lead 1.25rem, h3 1.5rem, h2 clamp(1.75rem, 3vw,
  2.5rem), h1 clamp(2.25rem, 5vw, 4rem).
- **Hierarchy from weight and colour before size.** Two weights (400 to 500 and 600 to
  700), never under 400. Two or three text colours: primary, secondary, tertiary.
- **One or two families.** If two, clearly different, each with a role. The system stack
  (`system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`) is a legitimate, fast,
  good-looking choice and the right one when nothing external may load. A typeface is
  chosen for the subject, not out of habit: Inter everywhere with nothing else is the
  default tell.
- **Web fonts**, when used: self-hosted, subset, WOFF2 (a subset TTF of 20 to 40 KB is
  acceptable when no converter is at hand; say which was shipped), only the files the first screen needs preloaded (three at most)
  (`<link rel="preload" as="font" type="font/woff2" crossorigin>`), `font-display: swap`
  or `optional`, and a fallback matched with `size-adjust` so text does not jump. Every
  weight and style used is loaded, or `font-synthesis: none`: no faux bold or italic.
- **Headings**: `text-wrap: balance`. Body: `text-wrap: pretty`. `hyphens: auto` needs
  `lang`.
- **Numbers** that are compared or that change: `font-variant-numeric: tabular-nums`.
- **Capitals**: sentence case for headings, labels and buttons. No tracked all-caps labels
  above headings. All caps only for a short label, lightly letterspaced, never for
  sentences.
- Real quotation marks and apostrophes, a real ellipsis, a non-breaking space between a
  number and its unit. Never one italic or coloured word inside a heading for effect.

## Colour

- **Build it in OKLCH.** Its lightness is perceptual, so a ramp of shades made by stepping
  `L` looks even and contrast is predictable. Stripe's rule for its own ramp: shades five
  steps apart pass for small text, four for large text and icons.
- **Neutrals carry the page** and are tinted slightly toward the anchor hue (chroma about
  0.005 to 0.02), never dead grey. No pure `#000` on pure `#fff` for long reading.
- **One accent**, for action: links, the primary button, the selected state. If it covers
  more than a few percent of the screen it has stopped meaning "you can act here".
- **Meaning colours**, used the same way everywhere: success, warning, danger, information,
  always with a word or icon (floor 9).
- **Never grey text on a coloured surface**: use the surface's own hue, lighter or darker.
- **Contrast** (floor 1): body and placeholder text 4.5:1; text of 24 px or more, or
  18.66 px bold, 3:1; meaningful icons, control outlines and focus rings 3:1. Hover, active
  and focus states have more contrast than rest, never less. Check every pair, both
  themes. Low-contrast text is the commonest accessibility failure on the web (84% of home
  pages).
- **Gradients** only when they mean something. Never the purple-to-blue wash, never
  gradient text, never glow blobs behind text.
- **Do not ship a framework's default palette** (Tailwind's indigo and slate) as the
  brand. Mix the colours for the page.

## Dark mode

- Offer it when the page will be used at night or the audience expects it; follow the
  system (`prefers-color-scheme`) and declare `color-scheme: light dark` so form controls
  and scrollbars match and there is no flash.
- Designed, not inverted: semantic tokens (`--surface`, `--text`, `--border`) re-valued
  per theme. Elevation is shown by a lighter surface, not a heavier shadow. Accents are
  re-picked, slightly desaturated. The visitor's own content and photographs are not
  recoloured.
- Hairlines and focus rings must be visible in both. No transition on the theme switch.
- `forced-colors`: shadows and background images vanish, so anything separated only by a
  shadow gets a real border under `@media (forced-colors: active)`.

## Depth

- **One light source, from above**, for the whole page. Shadows fall downward: the
  vertical offset about twice the horizontal. Higher things have a larger offset and blur
  and a lower opacity.
- **Layer shadows** (two to five, offsets doubling: `0 1px 1px, 0 2px 2px, 0 4px 4px, 0
  8px 8px`, each at a few percent) for a soft, real edge, tinted with the background's hue,
  never plain black. Do not animate a layered shadow.
- **One elevation rule**: a hairline or a shadow on a given element, not both at full
  strength.
- **Radius family**: one set of values. A nested corner is the outer radius minus the gap
  between them; a child is never rounder than its parent.

## Imagery

- **Show the real thing.** The product itself, a real screenshot, a real photograph. A
  drawn mock of a product that exists, a hand-made browser frame with traffic lights, or
  styled boxes standing in for an interface are all worse than the real capture.
- No stock photographs of people shaking hands; no invented illustration to fill a gap. If
  there is no picture, the page is carried by type and facts, and says less.
- Every image: `width` and `height`, `alt`, `loading="lazy"` below the fold and never on
  the first screen's main image, `decoding="async"`, AVIF or WebP, sized for its slot with
  `srcset` and `sizes`.
- Consistent aspect ratios in a set. Text over a picture needs a scrim that is measured,
  not assumed.

## Icons

- One set, one stroke weight, drawn for the size it is shown at. SVG, inline or sprite,
  never an icon font, never emoji.
- An icon alone is a guess: pair it with a label unless it is universal (close, search,
  menu, external link). Icon-only buttons have an accessible name.
- Do not scale a small icon up; put it in a tinted shape if it needs presence. An icon in
  a rounded tile above every heading in a row of cards is a template, not a design.

## Motion

- **Most things should not move.** Animate to explain a change the visitor caused, or once
  to orient. Frequent actions (menus, command palettes, keyboard-driven changes) get no
  animation.
- **Durations**: under 300 ms for interface changes (about 150 to 250 typical; tooltips
  about 125); up to about 500 for a large, rare transition. Leaving is faster than
  arriving. Hover can be asymmetric (quick in, slower out).
- **Easing**: ease-out to enter (`cubic-bezier(0.2, 0, 0, 1)` or the emphasised
  `cubic-bezier(0.05, 0.7, 0.1, 1)`), a shorter ease-in to leave; linear only for colour
  and opacity. Never animate from `scale(0)`: start at 0.9 or higher, from the trigger's
  position (`transform-origin`). A press scales to about 0.97.
- **Only `transform` and `opacity`.** Never `width`, `height`, `top`, `left`, or
  `transition: all`.
- **Interruptible**: a new input reverses or replaces a running animation; nothing blocks
  the visitor while it finishes.
- **One authored moment** per page at most, not the same fade on every section as it
  scrolls in.
- **No scrolljacking**: the scroll rate, direction and snapping are the visitor's.
  `scroll-behavior: smooth` only for in-page anchors.
- **Reduced motion** (floor 10): wrap motion in `@media (prefers-reduced-motion:
  no-preference)`, or under `reduce` replace movement with a fade or nothing, stop loops
  and autoplay. Anything that moves for more than five seconds has a pause control.
- **Response**: a press shows within 100 ms. Do not show a spinner for a wait under about
  a second; when one is shown, delay it 150 to 300 ms and keep it visible at least 300 to
  500 ms so it does not flicker. Over ten seconds: progress and a way to cancel.
