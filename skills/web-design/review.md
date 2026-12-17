# Review: score it, hunt the tells, then deliver

Run this before reporting any web design work, and whenever asked to audit a page or a
site. Review the rendered page first, the code second. Be hard on it: the visitor will be.

**If the page cannot be rendered** (no browser): say so at the top, score from source and
the no-browser checks in `code.md`, and mark each score and each floor rule with what it
rests on: *seen* (rendered and looked at), *tested* (a check you ran), *read* (source
only), or *could not tell*. A dimension resting only on *read* is provisional.

## 1. The ten-second test

Load the page cold and answer without reading the code:

1. What is this, who is it for, and what am I meant to do? If any of the three takes more
   than ten seconds, the page has failed whatever else is true.
2. Cover the logo: could this be any other company's page?
3. Squint: is there one thing that stands out, and is it the point of the page?
4. Did anything move, jump or pop up that I did not ask for?
5. Would I trust these people with my card?

## 2. Scored audit

Score each dimension 0 to 4 with one line of evidence. Report the table.

| Dimension | 0 | 2 | 4 |
|---|---|---|---|
| **Clarity and purpose** | cannot tell what it is | clear after reading | what, who for and the action in ten seconds |
| **Hierarchy and layout** | everything equal weight, misaligned | mostly ordered | one focus per screen, a consistent grid, deliberate spacing |
| **Typography** | default sizes, long lines, weak contrast | readable | a clear scale, right measure and leading, type carrying the character |
| **Colour, depth and imagery** | default palette, decoration | tidy | a reasoned system, one accent, real images, both themes designed |
| **Accessibility** | unusable by keyboard or screen reader | partial | keyboard, focus, labels, contrast, zoom, reduced motion all hold |
| **Responsive** | breaks off desktop | works at common widths | holds from 320 to 1920 and at 200% zoom |
| **Speed and weight** | megabytes, shifting layout | acceptable | first content fast, nothing shifts, little or no script |
| **States and interaction** | happy path only | most states | every state the page has is designed: on a static page that is hover, focus, pressed and visited for links and buttons; with forms or data, also disabled, loading, empty and error |
| **Words and honesty** | buzzwords, invented proof | plain | specific, true, the visitor's language, nothing manipulative |
| **Craft and character** | the template | tidy but generic | could belong to no other product; every detail meant |

When a page holds at every width tested but lays out poorly in between, that is a
Hierarchy finding, not a Responsive one. Scores 1 and 3 sit between the anchors: 1 is "mostly failing, with something right", 3 is
"right, with two or three things a careful visitor would notice". Give 4 only when you
looked for a problem and found none.

An item that cannot apply (dark mode on a page that deliberately has one theme, forms on a
page with none) is "not applicable"; score the dimension on the rest. A departure the
project made by decision, and content its owner has chosen not to publish, do not lower a
score: list them and move on. Content that is simply missing does, once, in the dimension it belongs to. One defect is
charged to one dimension: a layout that breaks at 400% zoom is a Responsive finding, not
also an Accessibility one.

**Total out of 40.** 35 and above: ship. 27 to 34: fix the weak dimensions. Below 27: not
ready; say so. Any floor rule broken (SKILL.md) is a failure whatever the score.

Tag each finding: **P0** stops the visitor, **P1** breaks the floor or a standard, **P2**
an annoyance with a way round, **P3** polish. Give the page, the file and line, why it
matters to the visitor, and the fix. Keep P3s few.

## 3. Search and sharing

Search the page as a stranger would. Would a search for its name find it: is the name in
the title and the `h1`? Would a search for what it offers find it: are those words in the
visible text? Does the structured data parse and say only what the page shows? Is there a
canonical address, a sitemap, a `robots.txt`? Paste the address into a message: does the
preview (title, description, image) say what the page says today?

## 4. Check what it claims

Every number, date, role and "I did this" on the page is checked against a public source
where one exists: the store listing, the repository's history, the package registry. A
claim that was true once and later undone (a feature added and then reverted) is the kind
a client finds. The page's own links count as sources: a figure on the page that the
linked store listing or product site contradicts or makes look inflated is a finding for
the owner to settle, even if it may be true. What cannot be checked is listed as such.

## 5. Nielsen's ten heuristics

One pass, one line each where there is a problem: visibility of system status; match with
the real world; user control and freedom; consistency and standards; error prevention;
recognition rather than recall; flexibility and efficiency; aesthetic and minimalist
design; help recognising and recovering from errors; help and documentation.

## 6. Visit it as five people

- **Ten seconds, from a search result**: do I stay?
- **On a phone, one hand, slow connection**: does it load, can I tap everything, do I
  have to zoom or scroll sideways?
- **Keyboard only, with a screen reader**: can I reach, understand and operate everything?
- **Sceptical buyer**: where is the price, who are you, what happens to my data, how do I
  cancel?
- **Trying to break it**: a 200-character name, an empty form, the back button, a
  refresh mid-form, JavaScript off, a narrow window, 400% zoom.

## 7. Tells of a generic or generated page

Each one found is fixed or justified in the report. A look the owner chose on purpose is
still named here, marked "by decision", so the owner sees it reads as a familiar one.

**Structure**
- Centred hero, then three identical feature cards, then a call to action, then a
  four-column footer.
- Every section built and separated the same way, with the same gap.
- Everything in a rounded card; a card inside a card; an icon in a rounded tile above each
  heading.
- A hero as tall as the screen with everything on one centred axis.
- An email sign-up as the close, by habit.
- A bento grid because bento grids are current.

**Colour and surface**
- Purple-to-blue or indigo gradient; gradient text; glow blobs behind the headline.
- A framework's default palette (Tailwind indigo and slate) as the brand.
- Glass and blur as decoration.
- Cream paper, a high-contrast serif and a terracotta accent, chosen by nobody.
- Near-black with one acid-green accent, chosen by nobody.
- A coloured stripe down one side of every card.
- Dead-grey neutrals; pure black on pure white.

**Type**
- Inter (or the system face) as the only decision.
- One word of a headline in italic, bold or the accent colour.
- Tracked all-caps labels above every heading (the eyebrow).
- Monospace for labels to look technical.
- Meta strings joined with middle dots; an arrow glued to every link.

**Content**
- A headline that could describe any product ("Build the future of ...").
- Buzzwords; the "not just X, but Y" cadence.
- An invented logo wall, star rating, testimonial or user count.
- A hand-drawn browser or phone frame around a fake interface.
- Emoji as icons.
- Placeholder names and round numbers; "Lorem ipsum".
- The same fact repeated in every section.

**Behaviour**
- Every section fading and sliding in on scroll, with the same timing.
- Scrolljacking; a pop-up or chat bubble on arrival; an auto-rotating carousel.
- No hover, focus or active states, or hover only.
- Missing loading, empty and error states; a form that says "Thanks" and sends nothing.
- `outline: none`.

## 8. Delivery checklist

**Content**
- [ ] What it is, who for, and the action on the first screen
- [ ] Real words at real length; no placeholder or invented proof
- [ ] Price and recurring charges shown before the action (unless the owner has decided not to publish one: list it as by decision)
- [ ] Contact, privacy and terms reachable

**Structure**
- [ ] One `h1`; headings in order; landmarks; `lang`; a real `title`
- [ ] Links are links, buttons are buttons; a skip link
- [ ] Works with JavaScript off, or shows its content

**Look**
- [ ] Tokens for colour, type, space, radius, motion; no literals
- [ ] Five or six type sizes, two weights, body 16 px or more, measure 45 to 75 characters
- [ ] One accent; tinted neutrals; one elevation rule; one radius family
- [ ] Real images with dimensions and alt text
- [ ] Dark mode designed, or deliberately absent

**Use**
- [ ] 320 to 1920 with no horizontal scroll; 200% zoom
- [ ] Keyboard through everything; focus always visible and never covered
- [ ] Targets 44 px on touch; hover never the only way
- [ ] Every state of every control; loading, empty, error
- [ ] Forms: labels above, right input types and autocomplete, validation on leaving the
      field, an error summary, input kept
- [ ] Reduced motion honoured; nothing moves unasked

**Speed**
- [ ] First content in the HTML; main image prioritised; nothing shifts
- [ ] Images modern, sized, lazy below the fold
- [ ] Little or no script; no unexplained third party; total weight stated

**Honesty**
- [ ] No dark patterns; decline as clear as accept
- [ ] No tracking without consent; no banner needed if there is none

## 9. The report

In this order:

1. What the evidence is: seen, tested, read; which checks ran and which could not.
2. The score table, ten dimensions with one line of evidence each, and the total.
3. The fifteen floor rules, each: holds, broken (file and line), or could not tell.
4. Findings, most serious first, tagged P0 to P3, twelve at most.
5. What search, sharing, checking the claims, the heuristics and the five visitors turned up that the findings do not already say.
6. The generic-page tells found.
7. Defaults the project overrides by decision, with where it was decided.
8. What is missing because only the site's owner can supply it (a rate, an outcome, a source for a number).
9. What was not checked, and what still looks weak.
