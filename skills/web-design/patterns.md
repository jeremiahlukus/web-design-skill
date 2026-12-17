# Patterns: page kinds, structure, components, words

Research figures are from the sources in `sources.md` (NN/g, Baymard, GOV.UK, web.dev,
Vercel, the FTC and the UK ICO).

## A landing or product page (Persuade)

- **The first screen answers three questions in ten seconds**: what is it, who is it for,
  what do I do next. Visitors are most likely to leave in the first ten seconds and read
  about a quarter of the words.
- **The headline says what it is**, in the visitor's words, specific enough that it could
  not sit on a competitor's page. Not "Build the future of X", not a pun. Then one
  sentence. Then the action. About eighty words on a screen is a lot.
- **The action names what happens**: "Start a 14-day trial", "Download for Mac", "See
  pricing". Not "Get started", "Learn more", "Submit". One primary action per screen,
  repeated at natural points down the page, the same words each time.
- **Show the product**, working or as it really looks, on the first screen. A demo the
  visitor can try beats a description.
- **Proof is real or absent** (floor 12): a named quote, a real number with what it
  measures, a logo you may use. No logo wall, star rating, user count or "trusted by"
  that was not given to you. Fake reviews are also against FTC rules.
- **Build the page from the visitor's questions in order**: what is it, does it do what I
  need, what does it look like in use, what does it cost, can I trust it, what happens
  when I click. Not from the template of hero, three features, call to action.
- **Price is shown**, with what is included, what recurs and when it is charged. Hiding it
  is a classic mistake. If there are plans, few (two or three), the difference between
  them obvious, and none pre-selected by trickery.
- **Trust comes from care**: no typos, no broken links, a way to contact a person, who is
  behind it, current content, the privacy policy and terms.
- **How it ends**: the action again, then a footer. Not an email sign-up by reflex.
- No pop-up on arrival, no auto-rotating carousel (each message is seen a fifth of the
  time and reads as an advert), no chat bubble over the content.

## A portfolio or a page selling someone's services (Persuade)

The offer is a person. The same questions apply, translated:

- **What it is**: the name may be the headline, if the line beside it says what the person
  does and that they can be hired. A name alone answers nothing.
- **Show the product**: the work itself, on the first screen. Real screenshots, real
  links, what the person did on each (author, contributor, what changed because of them).
  Lead with two or three pieces; group the rest; cut what a client would not care about.
- **The price**: how to engage. A rate or an engagement model, how much time is available
  and when, where the person is and in what time zone. A sceptical client leaves without
  them. If these have not been supplied, say they are missing; do not invent them.
- **Proof**: outcomes for clients, numbers with what they count and as of when, a face.
  Figures that go stale (star counts, user counts) are dated or left out.
- **The action**: an email link alone does nothing on a machine with no mail program. Show
  the address as text as well, on the first screen and at the end.
- Say each fact once. A portfolio repeats the employer, the title and the count of things
  shipped in every section if nobody stops it.
- **Order**: the work, then what the person takes on, then the rest. A client who has seen
  the work asks "does this person do what I need" next; do not make them scroll past the
  biography to find out.
- **A full-time job** is said once, in the About text, not on the first screen, where it
  raises "when would they do my work" before the work has been seen.
- **What the person chooses not to publish** (a rate, hours, a location) is their
  decision: list it as "by decision", do not hint at it, and do not count it against the
  page.
- **On a phone** the first screen holds the name, what the person does and the action; the
  work may begin just below it. Keep the header to one row there.
- Dates make new work honest: "new this month" beside an app with no ratings yet reads
  better than "shipped" beside one with a thousand users.
- When open source is the proof, say what the person did on each project. A rank among
  contributors is true and still reads as inflation when the commit counts are small.

## A reading page (Read)

- A clear title, a one-paragraph summary, then headings that work as a table of contents.
- 66 characters wide, 16 to 19 px, 1.5 line height. One column. Generous margins.
- Front-load: the point in the first two paragraphs; headings and list items start with
  the words that carry the meaning (people scan in an F).
- Short paragraphs, lists for parallel items, tables for comparisons, code in a monospace
  block that scrolls inside itself, never the page.
- Links are underlined in body text and say where they go ("the pricing page", not "click
  here"). A visited colour. No new tabs; if one is truly needed, say "(opens in new tab)".
- Anchored headings (`id`, `scroll-margin-top`), a "last updated" date, next and previous.

## A web app or dashboard (Operate)

- **Navigation is visible** on desktop, never hidden behind a menu button (hidden
  navigation makes tasks about 39% slower and halves its use). State lives in the URL:
  filters, tabs, pages, so Back and a shared link work.
- **Density with order**: align everything on shared edges; fewer, quieter containers;
  less brand colour in the chrome so the content leads (Linear's redesign).
- **Tables**: a human-readable first column, not an ID. Numbers right-aligned with tabular
  figures; text left-aligned. A sticky header row. Light row lines or zebra, and a hover
  highlight. One or two inline actions per row; more go behind checkboxes and a batch bar.
  Active filters and hidden columns are shown. On a phone a table scrolls inside its own
  box or becomes a list.
- **Every state**: loading (a skeleton shaped like the result), empty (what belongs here
  and the button that creates it), error (what happened, what to do), partial, too much
  (pagination or search past a screenful), no permission.
- **Optimistic updates**: show the result at once, roll back with a message if it fails.
  A change should complete within half a second.
- **Undo over confirm.** Confirm only what is costly or cannot be undone, and then name
  the thing and the consequence on the buttons ("Delete project" / "Keep project"), with
  no default on the destructive one. Keep destructive buttons away from Save.
- **Feedback appears where the action was** (a tick beside the copy button), not in a
  corner. Toasts are a poor fit for anything important: brief, easy to miss, hard for
  screen readers. Never a toast for an error.
- **Keyboard**: lists move with arrow keys, dialogs close with Escape, shortcuts are shown
  with the platform's symbols. Frequent actions have no animation.
- Sensible defaults pre-selected. Settings apply immediately (a toggle is not a form).

## Navigation, header, footer

- The header: a wordmark that links home, the few top-level places, the one action. On a
  phone it is one row: show as many links as fit beside the wordmark (often just the
  action) and put the full set in the footer, on every page; a menu button only when the
  site has more places than a footer can hold. It is a `nav` with a
  label when there is more than one.
- The current place is marked (`aria-current="page"`), by more than colour.
- Breadcrumbs for three or more levels: hierarchy, starting at Home, the current page last
  and unlinked.
- The footer is never collapsed: contact, privacy, terms, the main places again.
- A "skip to main content" link is the first focusable thing on the page.

## Buttons and links

- A link goes somewhere (`<a href>`); a button does something (`<button>`). Never the
  other way round, never a `div`.
- One solid primary button per view; secondary outlined or tinted; tertiary as a link.
  Distinguished by style, not size. Red only when destroying is the main action.
- Labels are verbs naming the result, in sentence case. The same action keeps one name.
- Every button has hover, focus-visible, active, disabled and busy states. A busy button
  shows it and keeps its width. Prefer an enabled button that explains what is missing to
  a disabled one (disabled buttons are low-contrast and silent about why).
- No arrow glued to the label by habit ("Learn more →").

## Forms

- **One column.** Only parts of one thing share a line (day, month, year; city and ZIP).
- **A visible label above every field** (floor 5); help text between label and field; the
  placeholder, if any, is an example value. Field width hints at the expected length.
- **Ask for less.** The average checkout has 11 fields and needs 8. One "Full name" field.
  Hide rare fields behind a link. Mark the few optional fields "(optional)"; no asterisks.
  Never ask twice for something already given.
- **The right input**: `type="email"`, `type="tel"`, `inputmode="numeric"` for digits
  (not `type="number"`), `inputmode="decimal"` for money; `autocomplete` on everything a
  browser can fill (`name`, `email`, `tel`, `street-address`, `postal-code`, `country`,
  `current-password`, `new-password`, `one-time-code`, `cc-number`). No `maxlength` that
  silently cuts. Paste is never blocked.
- **Inputs are at least 16 px** (iOS zooms the page on smaller ones) and 44 px tall.
- **Passwords**: a show/hide button, no "confirm password", no composition rules,
  password managers welcome.
- **Validate when the visitor leaves the field**, never while typing; remove the error on
  the keystroke that fixes it. The message is beside the field, in words with an icon,
  says what is wrong and how to fix it, and what was typed is kept.
- **On submit with errors**: a summary at the top ("There is a problem") linking to each
  field, focus moved to it, the same wording as beside the fields, and the page title
  prefixed "Error:".
- **The submit button** names the action ("Create account"), sits at the left edge of the
  form, stays enabled until submission starts, then shows it is working.
- A form that does not send anywhere yet does not print "Thanks" (floor 12).
- Warn before leaving with unsaved changes.

## Dialogs, menus, tooltips

- A modal only for something that must be decided now. Use `<dialog>` with `showModal()`:
  focus moves in, the page behind is inert, Escape closes, focus returns to the trigger.
  A visible close button, a title, `overscroll-behavior: contain`.
- Nothing pops up on arrival, before the visitor has done anything, or over a task. Never
  two at once.
- Tooltips add detail, never the only label; the first one waits, the next are instant;
  none on a disabled control. Menus open on press, close on Escape, and are reachable by
  keyboard.

## Loading, empty, error

- Under a second: nothing. Longer: a skeleton shaped like the real layout for a region, a
  small spinner for one control. Over ten seconds: progress, an estimate, cancel.
- Space is reserved for anything that arrives late, so nothing jumps (floor 11).
- **Empty**: what belongs here, in one sentence, and the button that makes the first one.
  "No results": what was searched and how to widen it.
- **Error**: beside the cause, plain words, no codes, the next step as a button. Never
  "Something went wrong". A 404 says the page is not there and offers the places people
  usually want.

## Replacing a site that is already live

- **Every address that exists keeps working.** List the old site's URLs first (pages,
  anchors, hash routes like `/#/privacy`, files others link to) and redirect each. An
  address registered somewhere else (a privacy policy on an app store, a support link in
  an app) is the one that must not break.
- **An old single-page app leaves things behind in visitors' browsers**: a service worker
  that goes on serving the old shell, and cached files. Ship a file at the old worker's
  address that deletes its caches, unregisters itself and reloads; check for a registered
  worker and leftover cache storage in a browser that visited the old site.
- After publishing, load the live site in a browser that had the old one, without clearing
  anything, and say what you saw. A fresh `curl` proves the server, not the visitor.
- Keep the existing look unless asked to change it: carry the palette, typefaces
  and character across, and list what you changed and why.

## Consent, tracking, honesty

- Prefer no trackers at all: then no banner is needed. If non-essential cookies are used:
  nothing is stored before the visitor agrees, "Reject" is as prominent and as easy as
  "Accept", toggles start off, scrolling is not consent, and changing your mind is as easy
  as agreeing.
- No confirmshaming ("No thanks, I hate saving money"), no countdown that is not real, no
  "only 3 left" that is not true, no pre-ticked boxes, no charge revealed at the last
  step, cancelling as easy as signing up (floor 13).

## Words

- Plain, specific, and the visitor's own. Active voice, second person, short sentences
  (about 25 words at most). Say what a thing is or does; do not sell it with adjectives.
- Cut: seamless, robust, powerful, effortless, unlock, supercharge, elevate, empower,
  next-generation, world-class, cutting-edge, revolutionary, "the future of". Cut the "not
  just X, but Y" cadence.
- Sentence case. Numerals for numbers. One idea per element.
- Every fact once, where it does its work; a section's last line does not restate its
  heading.
- Real content at real length in every design: long names, long words, a title that
  wraps. No "Lorem ipsum", "John Doe", "Acme".
- Text grows 30 to 40 percent in translation; nothing depends on a word fitting exactly.
