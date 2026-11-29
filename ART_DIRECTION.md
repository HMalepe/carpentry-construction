# Art direction: "Graphite Atelier"

> Current look (Nov 2026): "Signboard": white, black and logo red, Barlow Condensed headings, Barlow text. Where older notes below mention Archivo, graphite or soft panels, this replaces them.

> **Brand update:** the palette is built around the supplied logo (house, trowel and spanner in brick red `#9F2D32` and charcoal `#282828`). An earlier brass accent was replaced by the logo's own red. See section 4 and "The logo" below.

The visual identity of the Malepe R&R website, the reasoning behind it, and the rules for keeping it intact.

## 1. The brief and the constraint

The brief asked for an art-directed site that looks agency-made, not template-made. The constraint is the photography. Every company photograph is a WhatsApp export from a phone: 600–1600px, mixed white balance, occasional site clutter.

We did not hide this or replace it with stock. Instead the design:
- grades every photo into one colour language;
- crops for composition instead of filling space;
- never stretches a photo past its native sharpness (case-study covers sit in frames, not full-bleed);
- leads with drawings where we have no photographs (construction, maintenance).

## 2. Directions explored

Three hero prototypes were built and screenshotted at 1440px and 390px before any decision was made.

| Direction | Verdict |
|---|---|
| A · Editorial Ivory (warm paper, serif, offset photo) | Elegant, but the familiar "luxury serif on cream". On mobile the photo falls below the fold. |
| **B · Graphite Atelier** (graphite, timber slats, layered type) | **Chosen.** The company's own charcoal kitchens and slatted TV walls belong to this palette, so the photos look at home rather than imported. It matches the owner's reference image (concrete, walnut, black steel, slatted timber, low-key light). |
| C · Blueprint Evolved (the original navy concept + serif) | Weakest. Navy fights the warm timber and red cabinetry in the photographs. |

Kept from C: the technical-drawing voice (dimension lines, drawing numbers, title block), so the blueprint concept the client approved survives as a detail rather than a theme. Kept from A: ivory paper sections for documents (philosophy, process, tenders, privacy), which give the page a rhythm of tone changes.

## 3. The idea

**Built to the drawing. Finished by hand.** Two voices run through the whole site:

- **The drawing**, which is technical, exact and procurement-ready: JetBrains Mono annotations, dimension lines, sheet numbers, the plan detail of a cupboard-door shadow gap, schedules and registers.
- **The hand**, which is crafted and material: Newsreader italics, timber and gloss photography, finishes sampled from real jobs.



## 3b. The logo

The supplied logo is a house with a trowel and an adjustable spanner: building and maintenance in one mark, drawn in brick red and charcoal. It is used as supplied, never redrawn or recoloured arbitrarily:
- **Source:** `media/brand/logo-icon-source.png` (the icon only; the original card also carries personal contact details, which must never be published).
- **Vector:** `src/partials/logo-mark.html` is the icon traced to SVG. The organic shapes (trowel, spanner) come from tracing the supplied pixels; the house, base and windows are clean geometry measured from the same trace.
- **Two colourways:**
  - *Full colour on paper:* red `#9F2D32` and charcoal `#282828`, exactly as supplied.
  - *Reversed on graphite:* the charcoal parts become ivory and the red lifts to `#C93C41` so it stays visible. The charcoal would vanish on a graphite background, which is why the variants exist.
- **Placement:** header (46px), footer (60px). The header switches colourway automatically over paper-toned page heroes.
- **Derived assets** (`npm run brand`): favicon, 180px and 512px app icons, and the social-share image.
- **Wordmark:** "Malepe R&R" with "Pty Ltd", set in Archivo at 72% width, uppercase, wide tracking.

## 4. Colour

All text pairs pass WCAG AA. Ratios below are computed with the WCAG formula and checked by axe-core in the test suite.

| Token | Hex | Role | Contrast |
|---|---|---|---|
| `--g-950` | #111110 | Primary background (graphite) | — |
| `--g-900` / `--g-850` / `--g-800` | #181716 / #1F1D1B / #2A2825 | Raised surface / photo frames / concrete sections (`--g-800` is the logo charcoal's neighbour) | — |
| `--paper` / `--paper-2` | #EEE9E1 / #E5DFD5 | Document sections / drawing sheets | — |
| `--ivory` | #ECE7DF | Text on graphite; primary button | 15.4:1 on graphite |
| `--stone` | #A8A29A | Secondary text on graphite | 7.5:1 (5.8:1 on concrete) |
| `--ink` / `--ink-mute` | #1B1A18 / #5E584F | Text / secondary text on paper | 14.4:1 / 5.8:1 |
| `--red` | **#9F2D32** (exact logo red) | Brand fills: button hover, the mark on paper, selected-chip fill. **Text on paper** (`--acc` there) | 6.0:1 on paper · 5.9:1 under ivory text · only 2.6:1 on graphite |
| `--red-hi` | #E8736C (the logo red lifted) | **The accent on dark**: labels, numerals, italics, focus ring, indicators | 6.4:1 on graphite · 5.0:1 on concrete |
| `--logo-red` / `--logo-ink` | #C93C41 / #ECE7DF (reversed) · #9F2D32 / #282828 (paper) | The mark itself, swapped by tone | graphic, not text |
| `--warn` | #E0A050 | Preview placeholders only (removed in production), deliberately not red so a placeholder never looks like brand | — |

All text pairs pass WCAG AA. Ratios are computed with the WCAG formula and re-checked by axe-core on every page in the test suite. The brand red is too dark to read as text on graphite, so the contrast-safe `--acc` token resolves to `--red-hi` on dark sections and `--red` on paper. **Never use `--red` directly for text on a dark section.**

Rules:
- One accent family: the logo's red. No other hue appears as UI colour except functional green (the "accepting projects" dot) and the preview-only amber.
- No gradients except photo-legibility scrims.
- Section tone changes (graphite → paper → raised → concrete) are the main way the page breathes.

## 5. Typography

| Role | Face | Setting |
|---|---|---|
| Hero display | Newsreader Light (optical size 72) | clamp(58–188px), line-height .88, tracking −4% |
| Section headings | Newsreader Light | 36–128px, italics in the accent colour for the turn of the phrase |
| Body, UI | Archivo | 17px / 1.6 |
| Labels, nav, buttons | Archivo at 78–85% width | 11–13.5px, uppercase, +14–20% tracking |
| Large numerals (project indices, facts, process) | Archivo at 62% width, Light | 40–330px, tabular figures |
| Technical annotations | JetBrains Mono | 10–11px uppercase, drawing details only |

Heading treatments deliberately vary:
- layered over a photograph (home hero);
- stroked outline numerals (process);
- an expanding index (expertise);
- vertical labels (sample board);
- huge faint numerals (case studies).

All fonts are self-hosted and trimmed to the characters the site uses. Total 155KB.

## 6. Grid, spacing, breakpoints

- 12-column grid ≥900px, 4 columns below. Margin clamp(20–88px), gutter clamp(16–32px), max 1720px.
- Spacing scale: 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128 / 192.
- Breakpoints: 600 (large phone), 900 (tablet / grid switch), 1200 (laptop: desktop nav and expertise stage), 1600 (wide: extra section air).
- Asymmetry is structural: the hero is 8 + 5 columns overlapping, the showcase 6 + 5 offset, case studies alternate 7/4, and gallery spans follow each photo's orientation.

## 7. Components

Buttons (primary, ghost, text-with-rule) · header (transparent → solid on scroll; ink over paper heroes) · full-screen mobile menu · WhatsApp pill (appears after the hero) · service-picker sheet · lightbox (previous/next, arrow keys, swipe, counter) · dimension line · eyebrow with auto-numbering · editorial index rows (with optional thumbnails) · FAQ · fact row · register table · schedule table · sample board · diptych · CTA band · drawing title block (footer).

## 8. Image strategy

**Pipeline (`npm run photos`):**
- Originals live untouched in `media/originals/` and are never published.
- Every output is auto-oriented and stripped of metadata (removes GPS), and has TV screens and bystanders blurred.
- Each photo gets the house grade: −22% saturation, gentle S-curve, warm shadows.
- Art crops and finish swatches are defined in `src/data/art.json`.

| Placement | Image | Why |
|---|---|---|
| Home hero | Charcoal gloss kitchen (separate desktop 4:5 and mobile crops) | Strongest photograph; belongs to the graphite palette; red glass gives one point of colour. |
| Home showcase | Charcoal kitchen · grey gloss wardrobe wall · slatted LED TV wall | Kitchens, wardrobes, feature walls: the three things people come for. |
| Expertise stage | Concrete-look wardrobes under exposed roof trusses (joinery) · elevation drawing (construction) · schedule drawing (maintenance) | Joinery meets structure in one frame; drawings stand in honestly where no photos exist. |
| Sample board | 7 finishes cropped from real jobs | Proof of range, without stock texture libraries. |
| Invitation, Studio | Two installers fitting a kitchen (dark grade) | The only photograph of the team at work: people, process, credibility. |
| Carpentry hero | Light oak wardrobes (1600px) | One of the few photographs sharp enough for full-bleed. |
| Case-study covers | Framed, not full-bleed | Covers are under 720px wide; framing keeps them sharp. |
| Gallery | All 38, orientation-aware spans | A record, lightly graded, never retouched. |

**Never:**
- Stock or generated images presented as company work.
- Upscaling past native resolution.
- Faces, broadcast TV content or number plates without blurring.
- Photographs of a client's home without the client's consent.

## 9. Shot list for a professional photo day (highest return first)

1. **Hero kitchen:** one horizontal 3:2 and one vertical 4:5. Overcast or late daylight plus room lights, no flash, tripod, verticals corrected, clutter removed, 24–35mm.
2. **Details (macro, raking light):** shadow gaps between doors, hinge and drawer runners, edge banding, handle alignment, timber grain, worktop edges.
3. **Workshop and installation:** panel saw, edge-bander, assembly, measuring and levelling on site. Hands and backs, or faces with signed consent.
4. **Before/after from the same tripod position:** this unlocks a true drag-to-compare slider (not built yet, because the current pairs are shot from different angles).
5. **Construction sequence:** setting out, foundations, brickwork to wall plate, truss lift, finished façade at dusk. These replace the drawings on the construction page.
6. **Maintenance:** a roof or gutter repair before and after, and a school or clinic facade (with permission).
7. **Team:** one environmental portrait per person for the Studio page.

Technical: RAW or highest-quality JPEG, ≥3000px long edge, fixed white balance (~5000K), consistent time of day per series.

## 10. Motion

Built from three motion playbooks (the Scroll Engine, Image Motion and Reveals, Transitions/Depth/3D), choosing a few techniques from each. Everything is plain JavaScript and CSS (no GSAP, no Lenis): **5.8 KB of JS and 15 KB of CSS compressed**.

**Principles**
- Motion serves reading order; nothing animates for its own sake.
- Native scrolling is never replaced. **No smooth-scroll library, no scroll hijacking.** Pinned scenes use CSS `position: sticky`, so the scrollbar, keyboard and touch all behave normally.
- Three relationships between scroll and animation:
  - *triggered*: fires once as an element arrives;
  - *scrubbed*: progress 0 to 1 is written to a CSS variable and tied to the scrollbar, so scrolling back rewinds it;
  - *pinned*: a tall wrapper holds a sticky scene, and progress is how far through it you are.
- Everything renders in its final state without JavaScript and under `prefers-reduced-motion` (the whole layer is inert without `html.motion`).

**From playbook 01, Scroll Engine**

| Concept | Where it is used |
|---|---|
| #01 Scrubbed vs triggered | Hero: the photograph drifts slower than the page, the headline rises and fades, and it all rewinds. Reveals elsewhere are triggered. |
| #02 Pinning + #04 Master timeline | **Process** on the home page: one pinned scene with four beats. Desktop shows all four steps lighting up in turn; phones show one step at a time with a giant numeral. |
| #07 Velocity | The three showcase photographs lean into fast scrolling (max ±2.5°) and settle when you stop. |

**From playbook 02, Image Motion and Reveals**

| Concept | Where it is used |
|---|---|
| #10 Parallax | Photographs drift 9% behind a slightly oversized image (case covers, showcase, About band). |
| #12/#13 Clip-path reveal + scale-within-mask | Every important photograph is unveiled and settles. |
| #14 Blur-to-focus | Hero photograph and case-study covers only (blur is expensive: never on the gallery). |
| #15 Scale to fullscreen | **Closing invitation:** a framed photograph opens to full-bleed as you arrive, then the headline appears. |
| #16 Staggered grid | Gallery, materials, facts, lists: items ripple outward from the middle of the screen (delays capped at 0.56 s). |
| #17 Entrance vocabulary | `data-reveal` = rise (default), `left`, `right`, `scale`. |
| #18 Sticky stacking cards | **Services:** each discipline is a card; the next slides over it and the buried one shrinks and darkens. |

**From playbook 05, Transitions, Depth and 3D**

| Concept | Where it is used |
|---|---|
| #36 Page transitions | Native cross-document View Transitions: the new page is drawn upward like a curtain, the old one recedes, the header stays put. |
| #37 Shared element | A project photograph morphs into its case-study cover (names generated per case study at build time; the build guards against duplicate names, which would cancel the transition). |
| #40 Scroll colour shift | The header takes the paper tone while it sits over a cream section, and the floating WhatsApp pill steps aside while a big call to action is on screen. |
| #41 SVG path drawing | The process route line draws itself as you scroll, with a diamond riding its tip. |

**Considered and deliberately not used**
- **Lenis smooth scrolling (#03):** it replaces native scrolling, which hurts phones, keyboard users and accessibility.
- **Image or video sequences (#08/#09):** we have no frame assets.
- **Scatter drift (#11):** the wrong tone for a trade company.
- **Preloader (#43):** the playbook itself says to use one only when assets need loading time; ours do not, and it would hurt the mobile-data goal.
- **CSS 3D camera / WebGL (#38/#39):** no 3D asset, and a high cost.
- **Horizontal pin (#05):** the photographs are too small to read well in a moving strip.

**Safety rails (tested)**
- Pinned scenes only engage on viewports at least 560px tall; the card deck only at 900x700 and above, so a card never exceeds the screen.
- Reduced motion: nothing is pinned, hidden or animated, and page transitions are off.
- Keyboard focus inside the closing scene makes its text visible even before the scene has opened.
- Inactive process steps are dimmed by colour, not opacity, so they stay at AA contrast mid-animation.
- On a 4x-throttled phone-class CPU, scrolling the whole home page ran at a locked 60 fps with zero long tasks.

## 11. Signature details (deliberately few)

1. Dimension lines and drawing numbers (the blueprint concept, kept as a detail).
2. The shadow-gap plan detail: joinery is judged in millimetres.
3. The material sample board, cut from the company's own installations.
4. Oversized condensed numerals for projects, stages and facts.
5. The footer as a drawing title block.

## 12. Creative QC: strict external review

| # | Question | Verdict |
|---|---|---|
| 1 | Recognisably different from generic AI sites? | Yes: drawing-plus-hand concept, real finishes board, title-block footer, orientation-aware gallery. No gradient blobs, no stock heroes, no three-card rows. |
| 2 | Visual identity deliberate? | Yes: one accent, three type voices with fixed jobs, tone rhythm by section. |
| 3 | Typography exceptional? | Strong: optical-size display serif, width-variable grotesk for numerals and labels. Will improve further with sharper photography beside it. |
| 4 | Photography professionally art-directed? | **Partly.** Selection, grading, cropping and framing are art-directed; the source files are phone photographs. **This is the main remaining gap.** See the shot list. |
| 5 | Homepage compelling? | Yes: eight scenes, each with its own composition. |
| 6 | Each section its own character? | Yes: overlapping hero, paper manifesto, offset showcase, expanding index, sample board, dimension-line timeline, fact row, full-bleed invitation. |
| 7 | Too many repetitive cards? | No card rows remain. The gallery is the one repeating unit, and it varies by span and offset. |
| 8 | Spacing intentional? | Yes: a single scale, generous section padding that grows at ≥1600px. |
| 9 | Premium without pretension? | Copy stays plain and factual ("Proof, not promises"). No invented numbers. |
| 10 | Animations tasteful? | One-shot, sub-2-second, reduced-motion aware. |
| 11 | Mobile treated equally? | Separate hero crop and composition, numerals inside images, stacked showcase with alternating insets, WhatsApp pill after the hero. Tested at 320–1440px with no overflow. |
| 12 | Commercial trust? | Compliance register, verification links, process, a real-team photograph, quote flow on every page. |
| 13 | Would an established firm be proud of it? | The design, yes. The site becomes fully credible once real testimonials, compliance numbers and professional photographs replace the placeholders. |
| 14 | Agency-quality result? | In structure, type and system, yes. In photography, not until the shoot. |

**Remaining weaknesses, stated plainly:**
- Phone photography.
- No testimonials yet.
- No construction or maintenance photographs.
- A 155KB font cost on first visit (cached afterwards).

## 11. Catalogue redesign (v3): chosen from three templates

Direction chosen: **A (Job Catalogue) + C's composer + two doors**, from three presented concepts
(A Job Catalogue, B Site Office drawing set, C Conversation First). Reasoning: the first ten seconds
should end in a WhatsApp quote, and the buyers are two different people.

- **Two doors on the first screen**: "Home, lodge or business" (→ catalogue) and "Government, municipality or
  school" (→ tender desk). One page no longer tries to serve both with the same sentence.
- **Catalogue**: one horizontal rail per trade, generated from `src/data/projects.json`. Each tile keeps the
  photo's own proportions (portraits are only cropped to a 0.74 minimum ratio), shows the scope as a spec line and has
  two actions: **Shortlist** (script) and **Quote this** (plain `wa.me` link, works without JavaScript).
- **Composer**: shortlisted jobs live in `localStorage` (`mrr-shortlist`), follow the visitor across pages, and become
  one pre-written WhatsApp message with a live preview. The opening line matches `waMessage()`.
- **Typography**: condensed catalogue lettering (Archivo, 68% width, caps) for headings; serif kept for running text.
- **Removed**: hero billboard, manifesto statement, showcase, expertise index, principles row. The finishes board,
  the pinned process (drawn glyphs) and the invitation scene stay.
- **Skill check** (`.claude/skills/anti-template-web-design`): no numbered sections, no stat band, no italic accent
  word, no identical card trio. Swap test: the catalogue only works with this company's own jobs.
- **Fixed on the way**: tall portrait photos overflowed the lightbox footer (stage grid now has a definite row).
- **Known leftover**: CSS for the removed home sections is still in `main.css` and can be pruned.

## 12. Soft panels theme (light), preview branch `claude/soft-panels-preview`

Applied with the "soft panels" recipe (white page, cool-grey rounded panels, dark rounded blocks):

- **Page:** white. **Panels:** every content section is a rounded `#EDEFF3` panel (`--c-fog`, radius `clamp(22px,2.6vw,40px)`, gap `max(14px,3vw)`).
- **How:** the formerly dark sections were switched to the existing `tone-paper` tone (its text, line and accent tokens already existed), and
  `--ivory`, `--stone`, `--stone-2` are re-pointed inside the panels; nested dark blocks reverse them. No component rules were rewritten.
- **Stays dark (contrast anchors):** the photo hero, the service strip, the "site visit to handover" scene, the call-to-action bands, the
  Services photo hero, the Services stacking cards that are dark, and the footer.
- **Accent:** brick red `#9F2D32` on light (passes AA); the lifted red `#E8736C` only on dark.
- **Checked:** axe colour-contrast on every page at 390 and 1440 wide (0 violations), 58 e2e tests, screenshots of every page.
- **To merge:** nothing is on `main` yet; merge `claude/soft-panels-preview` when approved.
