# Design system

Visual rules for the site in `site/`. The tokens below mirror
`site/src/styles/tokens.css`: a change in one is a change in the other.

## 1. Tokens

### Colors

| Token | Value | Role |
| --- | --- | --- |
| `--color-bg` | `#0F1012` | Page background |
| `--color-surface` | `#17191D` | Nav, sidebar, cards, terminal |
| `--color-border` | `#26282D` | Hairlines, card borders, loop terminal `↳` of stages not yet done |
| `--color-text` | `#ECEAE4` | Body and headings |
| `--color-text-muted` | `#A3A39C` | Secondary text |
| `--color-accent` | `#F0B44C` | Links, primary action, site title cursor, guide index numbers, eyebrow, hero status line, loop terminal cursor, markers and done stages, loop flow connector dots, branch arrows, open stage border and name, chevron, `›` separator and links, focus ring, sidebar badge |
| `--color-tip` | `var(--color-accent)` | Tip aside tone (warm) |
| `--color-tip-bg` | `color-mix(in srgb, var(--color-accent) 12%, var(--color-surface))` | Tip aside background |
| `--color-danger` | `#F2706A` | Caution aside tone (red) |
| `--color-danger-bg` | `color-mix(in srgb, var(--color-danger) 12%, var(--color-surface))` | Caution aside background |
| `--color-accent-bg` | `color-mix(in srgb, var(--color-accent) 15%, var(--color-bg))` | Accent-low surfaces, e.g. selected sidebar item |
| `--color-accent-shadow` | `color-mix(in srgb, var(--color-accent) 35%, transparent)` | Soft shadow of the primary hero action on hover and focus |
| `--color-accent-border` | `color-mix(in srgb, var(--sl-color-text-accent) 45%, var(--sl-color-hairline))` | Border of a loop flow stage on hover |
| `--gradient-star-trail` | `linear-gradient(to right, transparent, var(--color-accent))` | Starfield shooting-star trail, transparent to accent with the bright end leading |

### Typography

| Token | Value | Role |
| --- | --- | --- |
| `--font-heading` | `'Space Grotesk', sans-serif` | Page titles, markdown headings, hero title, eyebrow, guide index numbers and chapter titles |
| `--font-mono` | `'JetBrains Mono', monospace` | Code, terminal block, site title, hero status line, loop flow nodes, guide index link markers, loop flow arrows, loop terminal |
| `--font-body` | `'Inter', sans-serif` | Everything else |

Weights: 400 and 600 only.

Size scale: Starlight's `--sl-text-*` scale. No second size scale is
created.

| Token | Value |
| --- | --- |
| `--sl-text-2xs` | 0.75rem |
| `--sl-text-xs` | 0.8125rem |
| `--sl-text-sm` | 0.875rem |
| `--sl-text-base` | 1rem |
| `--sl-text-lg` | 1.125rem |
| `--sl-text-xl` | 1.25rem |
| `--sl-text-2xl` | 1.5rem |
| `--sl-text-3xl` | 1.8125rem |
| `--sl-text-4xl` | 2.1875rem |
| `--sl-text-5xl` | 2.625rem |
| `--sl-text-6xl` | 4rem |

### Spacing

| Token | Value |
| --- | --- |
| `--space-1` | 0.25rem |
| `--space-2` | 0.5rem |
| `--space-3` | 0.75rem |
| `--space-4` | 1rem |
| `--space-5` | 1.5rem |
| `--space-6` | 2rem |
| `--space-7` | 3rem |

### Radii and borders

| Token | Value |
| --- | --- |
| `--radius-sm` | 0.25rem |
| `--radius-md` | 0.5rem |
| `--radius-full` | 999rem |
| `--border-width` | 1px |
| `--border` | `var(--border-width) solid var(--color-border)` |

### Sizes

| Token | Value | Role |
| --- | --- | --- |
| `--size-touch` | 2.75rem (44 px) | Minimum touch target |
| `--focus-ring-width` | 2px | Focus outline width |
| `--size-dot` | 0.3125rem (5 px) | Loop flow connector dot and loop terminal title bar dot diameter |
| `--size-star-far` | 0.0625rem (1 px) | Diameter of a far starfield star |
| `--size-star-mid` | 0.125rem (2 px) | Diameter of a mid starfield star |
| `--size-star-near` | 0.1875rem (3 px) | Diameter of a near starfield star |
| `--size-trail-length-desktop` | 8.75rem (140 px) | Starfield shooting-star trail length, md and up |
| `--size-trail-width-desktop` | 0.0625rem (1 px) | Starfield shooting-star trail width, all sizes |
| `--size-trail-length-mobile` | 2.375rem (38 px) | Starfield shooting-star trail length below md |
| `--size-shoot-travel-desktop` | 30rem (480 px) | Distance a starfield shooting star travels, md and up |
| `--size-shoot-travel-mobile` | 8.125rem (130 px) | Distance a starfield shooting star travels below md |

### Motion

| Token | Value | Role |
| --- | --- | --- |
| `--duration-flow` | 1.2s | One cycle of the loop flow dot animation |
| `--duration-fade` | 0.2s | Show and hide fade of the back-to-top button |
| `--duration-blink` | 1s | One on/off cycle of the terminal cursors (site title, hero status line, loop terminal) |
| `--duration-enter` | 0.4s | Fade-and-rise of one hero element or one loop terminal line |
| `--duration-stagger` | 0.1s | Delay between consecutive hero elements |
| `--duration-type` | 0.06s | Time to type one character of the hero status line and the loop terminal command |
| `--duration-type-detail` | 0.015s | Time to type one character of a loop flow detail line |
| `--duration-type-start` | 0.15s | Pause before a loop flow stage starts typing its first line |
| `--duration-type-gap` | 0.09s | Pause between two typed loop flow detail lines |
| `--duration-expand` | 0.3s | Expand and collapse of a loop flow stage, its chevron turn and its link fade-in |
| `--duration-hover` | 0.15s | Hover and focus movement of the hero actions and the guide index links, loop flow stage border color and link arrow movement |
| `--duration-run-start` | 0.5s | Pause before the loop terminal starts typing |
| `--duration-run-appear` | 0.22s | Delay between consecutive loop terminal stages appearing |
| `--duration-run-frame` | 0.08s | One frame of the loop terminal spinner |
| `--duration-run-stage-min` | 0.7s | Shortest spinner time of one loop terminal stage |
| `--duration-run-stage-max` | 1.4s | Longest spinner time of one loop terminal stage |
| `--duration-run-pause` | 2.6s | Pause after the final line before the loop terminal repeats |
| `--duration-twinkle` | 5s | One twinkle cycle of a mid or near starfield star |
| `--duration-star-delay-max` | 5s | Longest twinkle delay of a starfield star |
| `--duration-drift-far` | 60s | One way of the far starfield layer drift |
| `--duration-drift-mid` | 40s | One way of the mid starfield layer drift |
| `--duration-drift-near` | 26s | One way of the near starfield layer drift |
| `--duration-shoot-desktop` | 35s | Cycle of one starfield shooting star, all sizes |
| `--duration-shoot-1-desktop` | 2s | Start delay of starfield shooting star 1, all sizes |
| `--duration-shoot-2-desktop` | 9s | Start delay of starfield shooting star 2, all sizes |
| `--duration-shoot-3-desktop` | 16s | Start delay of starfield shooting star 3, all sizes |
| `--duration-shoot-4-desktop` | 23s | Start delay of starfield shooting star 4, all sizes |
| `--duration-shoot-5-desktop` | 30s | Start delay of starfield shooting star 5, all sizes |
| `--rotate-open` | 0.5turn | Rotation of the open loop flow chevron |
| `--rotate-shoot-1-desktop` | 28deg | Angle of starfield shooting star 1, md and up |
| `--rotate-shoot-2-desktop` | 18deg | Angle of starfield shooting star 2, md and up |
| `--rotate-shoot-3-desktop` | -14deg | Angle of starfield shooting star 3, md and up |
| `--rotate-shoot-4-desktop` | 30deg | Angle of starfield shooting star 4, md and up |
| `--rotate-shoot-5-desktop` | 20deg | Angle of starfield shooting star 5, md and up |
| `--rotate-shoot-1-mobile` | 22deg | Angle of starfield shooting star 1, below md |
| `--rotate-shoot-2-mobile` | 14deg | Angle of starfield shooting star 2, below md |
| `--rotate-shoot-3-mobile` | 26deg | Angle of starfield shooting star 3, below md |
| `--rotate-shoot-4-mobile` | -10deg | Angle of starfield shooting star 4, below md |
| `--rotate-shoot-5-mobile` | 20deg | Angle of starfield shooting star 5, below md |

Every animation is declared inside
`@media (prefers-reduced-motion: no-preference)`; under `reduce` the
element shows its static state. The only exception is the home
starfield: by owner decision it keeps animating under `reduce`. Every
other component follows the rule.

### Opacity

| Token | Value | Role |
| --- | --- | --- |
| `--opacity-star-far-min` | 0.15 | Lowest opacity of a far starfield star |
| `--opacity-star-far-max` | 0.35 | Highest opacity of a far starfield star |
| `--opacity-star-mid-min` | 0.3 | Lowest opacity of a mid starfield star |
| `--opacity-star-mid-max` | 0.6 | Highest opacity of a mid starfield star |
| `--opacity-star-near-min` | 0.6 | Lowest opacity of a near starfield star |
| `--opacity-star-near-max` | 0.9 | Highest opacity of a near starfield star |
| `--opacity-twinkle-max` | 0.9 | Bright end of the starfield twinkle |
| `--opacity-twinkle-min` | 0.3 | Dim end of the starfield twinkle |

### Positions

| Token | Value | Role |
| --- | --- | --- |
| `--position-shoot-1-x-desktop` | 66.7% | Start x (% of width) of starfield shooting star 1, desktop |
| `--position-shoot-1-y-desktop` | 3.75rem | Start y (from the top) of starfield shooting star 1, desktop |
| `--position-shoot-2-x-desktop` | 10% | Start x (% of width) of starfield shooting star 2, desktop |
| `--position-shoot-2-y-desktop` | 2.5rem | Start y (from the top) of starfield shooting star 2, desktop |
| `--position-shoot-3-x-desktop` | 46.7% | Start x (% of width) of starfield shooting star 3, desktop |
| `--position-shoot-3-y-desktop` | 35rem | Start y (from the top) of starfield shooting star 3, desktop |
| `--position-shoot-4-x-desktop` | 78.7% | Start x (% of width) of starfield shooting star 4, desktop |
| `--position-shoot-4-y-desktop` | 56.25rem | Start y (from the top) of starfield shooting star 4, desktop |
| `--position-shoot-5-x-desktop` | 17.3% | Start x (% of width) of starfield shooting star 5, desktop |
| `--position-shoot-5-y-desktop` | 78.125rem | Start y (from the top) of starfield shooting star 5, desktop |
| `--position-shoot-1-x-mobile` | 14.3% | Start x (% of width) of starfield shooting star 1, mobile |
| `--position-shoot-1-y-mobile` | 1.875rem | Start y (from the top) of starfield shooting star 1, mobile |
| `--position-shoot-2-x-mobile` | 42.9% | Start x (% of width) of starfield shooting star 2, mobile |
| `--position-shoot-2-y-mobile` | 20.625rem | Start y (from the top) of starfield shooting star 2, mobile |
| `--position-shoot-3-x-mobile` | 9.5% | Start x (% of width) of starfield shooting star 3, mobile |
| `--position-shoot-3-y-mobile` | 32.5rem | Start y (from the top) of starfield shooting star 3, mobile |
| `--position-shoot-4-x-mobile` | 47.6% | Start x (% of width) of starfield shooting star 4, mobile |
| `--position-shoot-4-y-mobile` | 56.25rem | Start y (from the top) of starfield shooting star 4, mobile |
| `--position-shoot-5-x-mobile` | 11.9% | Start x (% of width) of starfield shooting star 5, mobile |
| `--position-shoot-5-y-mobile` | 78.125rem | Start y (from the top) of starfield shooting star 5, mobile |

### Dark only

The site is dark only: every page renders Starlight's dark theme with
the tokens above, whatever the device preference or a stored
`starlight-theme` value. There is no light palette and no theme select.

## 2. Usage rules

- No color, font, size or spacing literal outside
  `site/src/styles/tokens.css`. Components use tokens, or Starlight
  variables that the tokens map onto.
- Allowed literals: `0`, `100%`, `fr`, `ch`, viewport units inside
  `clamp()`, the two breakpoints inside `@media`, percentage offsets as
  keyframe selectors inside `@keyframes`, and unitless `opacity`
  values.
- Only exceptions: static files that cannot read CSS custom properties.
  `site/public/favicon.svg` repeats `--color-accent` and `--color-bg` as
  literals, mirrored from the tokens. The PNGs in `site/public/og/` carry the
  design's values as pixels (see Share image).
- Reuse before creating: check Starlight's built-in components first, then
  `site/src/components/`. A new component or token needs a role no existing
  one covers.
- Every change to `site/src/styles/tokens.css` is mirrored here, and vice
  versa.
- Inline scripts run only because `site/vercel.json` allows each one by
  its sha256 hash in the `Content-Security-Policy` header. Adding or
  editing an `is:inline` script (Head, Footer, loop flow, loop terminal),
  or upgrading Astro or Starlight, means recomputing the hashes from
  `site/dist` and updating that header. Editing `site/src/locales.mjs`
  (adding a locale or changing a lang) changes the language-detection
  script in `Head.astro` through `define:vars`, so its hash in
  `site/vercel.json` must be recomputed too. Everything loads from the
  site's own origin: no external scripts, styles or fonts.
- Astro's built-in CSP is not used: it leaves `is:inline` scripts
  unhashed, blocks the style attributes the pages use, and as a meta tag
  it cannot carry `frame-ancestors`. The header in `site/vercel.json`
  is written by hand instead.
- The policy needs three loosenings, and no more:
  - `'wasm-unsafe-eval'` in `script-src`, for Pagefind search.
  - `'unsafe-inline'` in `style-src`, for the style attributes of the
    Starlight icons and the starfield.
  - `data:` in `font-src` and `img-src`, for the inlined font subsets
    and SVG icons.

## 3. Components

### Terminal block

A fenced code block with `frame="terminal"` and a `title` (Expressive Code,
built into Starlight). Use it for commands and session transcripts. Do not
use it for source code: use a normal fenced block with a language.

````md
```text frame="terminal" title="sesión en la nube"
claude --cloud "..."
```
````

### Guide index

`site/src/components/GuideIndex.astro`, imported in `index.mdx` and
placed with a `chapters` prop (folder, title, description per chapter).
One column per chapter, without boxes: the number (`01`, `02`, `03`, from the
chapter's position) at `--sl-text-4xl` in the accent heading font, the title,
the description in the muted color, and the chapter's pages as links
preceded by a `›` marker. The page list is generated at build time from
the docs collection: every non-draft page under the folder except
`introduccion`, ordered by `sidebar.order` like the sidebar, with the page
`title` as text; adding, renaming or reordering a page updates it with no
edit to the home. The home passes three chapters, in this order: `loop`
(El loop), `local` (Local) and `cloud` (Cloud). The pages are those of the current page's locale, linked
to their own paths. Each link is at least `--size-touch` tall. On hover and
focus a link turns to the accent color and its marker moves `--space-1` to
the right over `--duration-hover`; under reduced motion only the color
changes. Use it for the home's chapter entry points; do not use it for
sequential steps (use Starlight `Steps`).

### Callout

Starlight asides. `:::tip` (warm accent tone) for advice that saves time;
`:::caution` (red tone) for things that break or lose work; `:::note` for
neutral context. `:::danger` keeps Starlight's default.

### Last updated date

Starlight's built-in date at the foot of every guide page, above the
previous and next page links: "Última actualización: 30 nov 2026" in
Spanish and "Last updated: Nov 30, 2026" in English, with Starlight's
strings and styles.

- The date is manual, per page: the `lastUpdated` frontmatter field, an
  unquoted `YYYY-MM-DD` date. The global `lastUpdated` option in
  `site/astro.config.mjs` stays off and the git date is not used: the
  deploy clones the repository with partial history, so the git date
  would be wrong.
- The home pages (`index.mdx` in each locale) have no date.
- A change that modifies the content of a page sets that page's date, in
  Spanish and English, to the day of the change. A change that only fixes
  formatting or typos does not change it.
- A new page is created with its date.

### Sidebar

Starlight's sidebar, built in `site/astro.config.mjs` from one
content folder per group under `site/src/content/docs/` (and its
mirror under `en/`), each folder autogenerated and ordered by
`sidebar.order`:

- "El loop" ("The loop"): `loop/`.
- "Formas de trabajo" ("Ways of working"): first `local/`, then the
  subgroup "Cloud" with `cloud/`, expanded.

The "Cloud" subgroup carries an "Experimental" badge: Starlight's
badge with the `default` variant, which takes the site accent through
`--sl-color-accent`, mapped to `--color-accent` in `tokens.css`. Do
not use the `tip` variant for it. Group labels and the badge text
are interface strings in the i18n JSON files (`sidebar.*` keys).

### Loop flow

`site/src/components/LoopFlow.astro`, imported in an `.mdx` page and
placed as `<LoopFlow />`. An ordered list of the loop's stages, with the
two branches (`loop-path.sh` short path, `review-changes` without
findings) written as text and their arrows hidden from screen readers. Every
stage except the first is preceded by a connector of three
`--size-dot` dots in the accent color, stacked in a column and
`aria-hidden`. The dots fade in one after the other from top to bottom
over `--duration-flow`, in a loop. Under
`prefers-reduced-motion: reduce` they do not animate and stay visible in
the accent color at reduced opacity.

Each stage is a native `<details>` box whose header is its `<summary>`:
the name in mono, an optional note in the muted body font, and at top
right a mono chip with the type (`skill`, `agente`/`agent`, `script`) and a
chevron. `ship` shows its `prepare › publish` chips inside the summary,
always visible. Chips have `--radius-full` corners. Every stage starts
closed in the HTML, with or without JavaScript. On hover a stage's
border turns `--color-accent-border`. The open stage gets the accent
border and accent name, and its chevron turns accent and rotates
`--rotate-open`.

With JavaScript, the script takes over the summary click (and Enter):
only one stage is open at a time, opening one collapses the other, and a
stage expands and collapses over `--duration-expand`. The detail lines,
each after a muted `$`, are in `--font-mono` at `--sl-text-xs` in the
muted color; inline code in them keeps the text color at weight 400.
Each line keeps at least one line of height while it waits. After
`--duration-type-start`, the lines are typed one after the other as
plain text at `--duration-type-detail` per character, with
`--duration-type-gap` between lines and no cursor; each line gets its
formatted markup back as soon as it is typed. Then the link to the
stage's page fades in over `--duration-expand`, in `--font-mono` at
`--sl-text-xs` in the accent color, aligned right; its arrow moves
`--space-1` right on hover and focus over `--duration-hover`. Closing a
stage stops its typing and restores its text. While a stage types, its
link is invisible but stays in the tab order, so Tab from the open
stage's summary reaches it and a screen reader can reach and announce
it; focusing inside a stage that is still typing completes it at once,
with every line and the link shown. A stage opened natively, as find in
page does, shows expanded at once with its full text and no typing, and
closes the other open stage. The script only toggles attributes and text
on elements the component renders, so the scoped styles apply to every
state.

Under reduced motion there is no dot animation, no typing and no
transitions: a stage opens and closes at once, with its full text.
Without JavaScript the stages are plain `<details>`: closed at first,
full text when opened, and several can be open at once.

Use it where a page needs to show the loop's flow with its branches. Do
not use it for linear steps: use Starlight `Steps`. Do not use it for
commands: use the terminal block.

### Loop terminal

`site/src/components/LoopTerminal.astro`, imported in `index.mdx` and
placed as `<LoopTerminal />`. A terminal frame like the terminal block
(surface body, border, title bar with three muted `--size-dot` dots and
the centered title `sesión en la nube` / `cloud session`) that shows one
loop run for issue #24. The run has three phases. Typing: after
`--duration-run-start` the command is typed at `--duration-type` per
character, with the `_` cursor blinking over `--duration-blink`. Stages: they
appear `--duration-run-appear` apart, fading in and rising `--space-2` over
`--duration-enter`, muted with a `·`. Running: each stage shows a braille
spinner at `--duration-run-frame` per frame for a random time between
`--duration-run-stage-min` and `--duration-run-stage-max`, then a `✓`,
the name in the text color and the description in the accent. Then the
final line, a `--duration-run-pause` pause and the repeat. Layout: at md
and up each stage is one line: the marker, the name padded to a column,
and the description. Below md each stage takes two lines: the marker and
the name, then the description aligned with the name and preceded by an
`aria-hidden` `↳` in the border color, which turns muted once the stage
is done. The name is not padded. Below md the text is `--sl-text-code-sm`
and the body padding `--space-2` `--space-3`. At md and up they are
`--sl-text-code` and `--space-3` `--space-4`. It runs only while visible
on screen and the tab is visible. Accessibility: the text is static in
the DOM, the prompt, cursor, markers, `↳` and name padding are
`aria-hidden`, and nothing is announced per cycle. Under reduced motion
or without JavaScript it shows the final state at once and nothing
moves. It follows the setting while the page is open: turning reduced
motion on stops the run at once in the final state, and turning it off
starts the run again from the beginning. Use it only for the home's run;
for other commands and transcripts use the terminal block.

### Starfield

`site/src/components/Starfield.astro`, imported in both `index.mdx` files
and placed as `<Starfield />` after `<LoopTerminal />`. It must stay last
so it adds no margin to its siblings. It shows behind the whole main pane
from below the header to the bottom, and scrolls with the content. The
header and the loop terminal stay opaque over it. It is CSS only, so it
works without JavaScript. The stars come from an LCG with seed 42, reset
on every render, that emits position, opacity and delay fractions; every
design value lives in CSS tokens.
Three layers, with counts desktop/mobile: far 200/90 stars of
`--size-star-far`, opacity `--opacity-star-far-min` to
`--opacity-star-far-max`; mid 80/36 of `--size-star-mid`, opacity
`--opacity-star-mid-*`; near 20/10 of `--size-star-near`, opacity
`--opacity-star-near-*`. Stars are in the text color; every 4th near star
(every 3rd below md) is in the accent. Mid and near stars twinkle over
`--duration-twinkle` between `--opacity-twinkle-max` and
`--opacity-twinkle-min`, with a delay up to `--duration-star-delay-max`;
the twinkle multiplies with the star's own opacity. Each layer is wider
than the page by the drift and drifts sideways: `--space-7` at md and up,
`--space-5` below, over `--duration-drift-far` (alternate),
`--duration-drift-mid` (alternate-reverse) and `--duration-drift-near`
(alternate). Five shooting stars per breakpoint, each a 1 px trail of
`--gradient-star-trail` (`--size-trail-width-desktop`, no rounding and
no glow at all sizes), `--size-trail-length-desktop` long at md and up
and `--size-trail-length-mobile` below, travelling
`--size-shoot-travel-desktop` or `--size-shoot-travel-mobile` (the
desktop length and travel scaled by 390 / 1440) along their
`--rotate-shoot-*` angle from the `--position-shoot-*` start. All sizes
share one cycle, `--duration-shoot-desktop`, with the same keyframe
timing and the staggered delays `--duration-shoot-1-desktop` to
`--duration-shoot-5-desktop`, so one shows at a time, one every 7 s. The desktop
`@media (min-width: 50rem)` block in `Starfield.astro` intentionally
repeats values the mobile rule now shares (trail height, no rounding, no
shadow, cycle and delays); by owner decision it must stay as it is, so do
not remove it as dead code.
Accessibility: `aria-hidden`, `pointer-events: none`, no focusable element
and no text. Reduced motion: it keeps animating (owner exception). Use it
only on the home; do not add it to other pages.

Starlight coupling: the component sets `position: relative` on Starlight's
own `.main-pane` (through `:global(.main-pane:has(.starfield))`), and its
`z-index: -1` relies on `.main-pane` having `isolation: isolate` (from
Starlight's `TwoColumnContent.astro`). If a Starlight upgrade drops that
isolation, the starfield would hide behind the page background; check it
after upgrading Starlight.

### Share image

`site/public/og/es.png` and `site/public/og/en.png`: two static PNGs of
1200x630, one per locale, used by every page of that locale, including the
404 for Spanish. There is no image per page. Each shows the static starfield,
a frozen shooting star, the site handle, the home eyebrow, the home hero title,
the site URL and the home status of its locale.

`site/src/components/Head.astro` adds the tags once for every page:
`og:image` and `twitter:image` with the absolute URL of the image of the page's
locale, `og:image:width` and `og:image:height`, and `og:image:alt` with the
hero title read from the home page of that locale. The 1200 and 630 are
literals because they describe the file, not the layout.

Nothing generates the images: no script and no build step. Render both PNGs
again when the home eyebrow, hero title or status changes, in either locale,
or when the design changes. The alt follows the hero title on its own; the
PNGs do not.

### Locales and translations

- The locales are declared once in `site/src/locales.mjs`: Spanish `root`
  (`lang: es`, the default, at the root paths) and English `en` at `/en/`
  with the same slugs.
- Interface strings live in `site/src/content/i18n/es.json` and `en.json`.
  They are read with `Astro.locals.t()` in components and from the same
  files in `astro.config.mjs` (title, sidebar labels and the
  sidebar badge).
- No interface string is a literal in `site/src/components/` or
  `astro.config.mjs`. Code (stage names, commands) stays the same in both
  languages.
- English pages live under `site/src/content/docs/en/`, at the same
  relative path and extension as their Spanish page. A Spanish page
  without an English copy shows Starlight's fallback on `/en/`.
- With nothing stored, the browser language decides on every page load: a
  Spanish-preferring browser that opens a shared `/en/` link is sent to the
  Spanish page until a language is chosen in the select.

### Overrides

- Hero with eyebrow: `site/src/components/Hero.astro`. The eyebrow, title,
  tagline, status line and actions fade in and rise `--space-2`, one after
  the other `--duration-stagger` apart, each over `--duration-enter`, once
  on load (0.8 s in total). The status line comes from the `status`
  frontmatter field: `$ ` in the muted color, the text in the accent color
  typed one character per `--duration-type` after the entrance, then a `_`
  that blinks like the site title cursor. On hover and focus the primary
  action rises `--space-1` with a `--color-accent-shadow` shadow, and the
  secondary action turns accent with its arrow moving `--space-1` to the
  right, over `--duration-hover`. Under reduced motion the hero shows at
  once with the status complete and still, the primary keeps only the
  shadow and the secondary only the color.
- Site title (`~/name_` form): `site/src/components/SiteTitle.astro`. The
  `_` cursor blinks once per `--duration-blink` (shared `cursor-blink`
  keyframe in `tokens.css`); still under reduced motion.
- Footer with back-to-top button: `site/src/components/Footer.astro`. The
  button is hidden at the top of the page and appears once the page has
  been scrolled down by more than half the viewport height; scrolling back
  above that point hides it again. While hidden it uses
  `visibility: hidden`, so it is not clickable, not reachable with Tab and
  not exposed to screen readers. It fades in and out over
  `--duration-fade`; under `prefers-reduced-motion: reduce` it shows and
  hides without a transition. Without JavaScript it stays visible.
  Clicking it (or pressing Enter on it) scrolls smoothly to the page title
  (`#_top`); under `prefers-reduced-motion: reduce` it jumps there at once.
  Only this button scrolls smoothly: there is no site-wide
  `scroll-behavior`, so other in-page links still jump. Without JavaScript
  the link jumps to `#_top`.
- Head with language detection: `site/src/components/Head.astro`.
  - A choice stored in `localStorage` (`site-locale`) wins.
  - Otherwise the first entry of `navigator.languages` picks the locale
    with the same primary language. Anything else stays Spanish.
  - A mismatch redirects with `location.replace` to the same slug. Without
    JavaScript there is no redirect.
  - It also adds the share image tags (see Share image).
- Language select: `site/src/components/LanguageSelect.astro`. Starlight's
  select, with the choice stored on change. Without JavaScript it is
  replaced by a `<noscript>` link to the other locale with the `translate`
  icon.
- Header: `site/src/components/Header.astro`. Starlight's header row
  rebuilt with Starlight's `Search` and `SocialIcons` and the repo's
  `SiteTitle` and `LanguageSelect` (no copies). The site title is on the
  left. The right group holds Starlight's social-icons divider (a
  `--space-6` tall `--border` line, drawn even with no social links), the
  search box and the language select, `--space-4` apart. The search sits
  immediately left of the language select. Below md only the search icon
  shows in the header, as in Starlight.
- Theme provider: `site/src/components/ThemeProvider.astro`. Starlight's
  theme script is removed, so `<html>` keeps the `data-theme="dark"`
  Starlight writes in the HTML, from first paint and without
  JavaScript. It adds `<meta name="color-scheme" content="dark">`.
- Theme select: `site/src/components/ThemeSelect.astro`. Renders
  nothing: there is no theme select in the header or the mobile menu.

## 4. Responsive rules

- Breakpoints: `50rem` (md) and `72rem` (lg), the same as Starlight. No
  others.
- Mobile first, minimum width 360 px with no horizontal scroll.
- Hero: stacks centered below md, aligns start at md and up.
- Guide index: one column below md, one column per chapter at md and up.
- Terminal block: scrolls horizontally inside its own frame, never the
  page. Keep lines under 60 characters.
- Loop terminal: fits its width with no horizontal scroll down to 360 px.
  Below md the description drops to its own line under the name; at md
  and up each stage is one line with the name padded to a column. Keep
  lines under 40 characters below md.
- Loop flow: one vertical column at all sizes. Below md the note wraps
  under the stage name; at md and up it sits on the name's line. The
  type tag and the chevron always stay at the top right.
  Node text wraps inside its box and never scrolls the page.
- Site title: truncates with `overflow: hidden` instead of wrapping.
- Back-to-top button: bottom right with `--space-4` inset at all sizes.
- Starfield: below md the mobile counts, every 3rd near star in accent,
  `--space-5` drift and the mobile shooting stars; at md and up the desktop
  counts, every 4th, `--space-7` and the desktop shooting stars. It clips to the
  page and never scrolls it horizontally.
- Header: one line at all sizes. Below md, the site title on the left
  and the search icon on the right, as in Starlight. At md and up, the
  right group fills the space after the title and packs to the end: the
  search box is Starlight's own width (up to 22rem) and shrinks only
  when the row is too narrow, e.g. at 800 px.
- Language select: below md it sits in Starlight's mobile menu footer at
  the start (left) edge, at Starlight's own width; at md and up it sits in
  the header at the end (right) edge.
- Relative units only (`rem`, `%`, `ch`, `clamp()`).

## 5. Accessibility minimums

- Text contrast 4.5:1 (3:1 at 24 px and up). Computed ratios:

  | Pair | Ratio |
  | --- | --- |
  | text on bg | 15.82 |
  | text on surface | 14.63 |
  | muted on bg | 7.50 |
  | muted on surface | 6.94 |
  | accent on bg | 10.28 |
  | bg on accent (primary button label) | 10.28 |
  | accent on tip bg | 7.48 |
  | text on tip bg | 11.52 |
  | danger on danger bg | 5.22 |
  | text on danger bg | 12.48 |

- Touch targets at least `--size-touch` (44 px): hero actions, guide
  index links, loop flow stage summaries and their links, and the
  back-to-top button.
- Visible focus: every focusable element shows a `--focus-ring-width` solid
  `--color-accent` outline on `:focus-visible`.
- Icon-only controls carry an accessible label (back-to-top:
  `footer.backToTop`, "Volver arriba" / "Back to top").
- Decorative text (the site title's `~/` form and the loop terminal `↳`)
  is `aria-hidden`, with the real title exposed to assistive tech. The
  `↳` is in the border color (about 1.2:1 on the surface), below the
  4.5:1 text minimum; it is exempt because it is decorative and
  `aria-hidden`.
