---
name: tob-website-standards
description: ToB (Business-to-Business) website block library. Use when building any B2B company homepage — manufacturing, industrial, SaaS, energy, logistics, services, or any corporate/enterprise site. Provides 28 reusable, tokenized HTML blocks that can be mixed-and-matched to assemble complete pages. Trigger this skill whenever the user wants to build a company website, corporate homepage, B2B landing page, or asks for industrial/professional website sections like hero banners, product grids, trust marquees, stats counters, CTA sections, contact forms, or dark-themed footers.
---

# ToB Website Block Library

A modular library of **35 page blocks** extracted from production B2B manufacturing websites.
Each block is self-contained (HTML + scoped CSS + optional JS), uses **abstract design tokens** for visual theming, and can be assembled into complete homepages.

## Quick Start

1. **Choose blocks** from the catalog below
2. **Define tokens** — pick a token preset from `design-tokens.md` or create your own
3. **Include base utilities** — CSS reset, container, buttons, reveal animations from `base-utilities.md`
4. **Read block files** — load each selected block's HTML file and customize content
5. **Assemble** — combine blocks top-to-bottom in page order

## Block Catalog

### Navigation & Chrome

| Block | File | Layout | Style Tags |
|-------|------|--------|-----------|
| **TopBar v1** | `blocks/topbar/topbar-v1.html` | Horizontal bar: contact info left, language switcher right | `industrial` `dark-chrome` |
| **TopBar v2** | `blocks/topbar/topbar-v2-rotating-announcements.html` | Thin dark bar, centered. Multiple text items cycle with fade-up transitions on a 3.5s timer | `dark-chrome` |
| **TopBar v3** | `blocks/topbar/topbar-v3-social-icons.html` | Horizontal bar: contact info left, social icon circles + language switcher right. Scrolled state inverts colors | `industrial` `dark-chrome` |
| **Nav v1** | `blocks/nav/nav-v1-sticky-dark.html` | Sticky nav: logo left, links center, CTA right. Dark → white on scroll | `industrial` `sticky` |
| **Nav v2** | `blocks/nav/nav-v2-mega-menu.html` | Sticky nav: logo left, links center with primary bg hover + dropdown mega menus (uppercase items, › arrows), search + lang right. Dark → white on scroll | `industrial` `sticky` |

### Hero & Impact

| Block | File | Layout | Style Tags |
|-------|------|--------|-----------|
| **Hero v1** | `blocks/hero/hero-v1-video-left.html` | Full-viewport, video bg, diagonal accent, left-aligned content with badge + H1 + subtitle + 2 CTAs | `industrial` `video-bg` `bold` |
| **Hero v2** | `blocks/hero/hero-v2-split-diagonal.html` | Split screen: dark left panel (45%) with diagonal clip-path + video/image right (55%). Eyebrow with line accent, interactive cursor glow | `elegant` `split-layout` `bold` |
| **Hero v3** | `blocks/hero/hero-v3-slideshow-overlay.html` | Multi-slide hero (video+image), Ken Burns zoom, left-aligned content with pulsing badge + H1 + subtitle + 2 CTAs, bottom dot/arrow controls, auto-advance 5s | `industrial` `video-bg` `bold` |
| **Hero v4** | `blocks/hero/hero-v4-video-particles-typewriter.html` | Full-viewport video bg + canvas particle layer + typewriter cycling H1 (type/delete/loop). Pulsing badge, tag pills, dual CTAs, bottom scroll-hint bar | `dark-section` `video-bg` `bold` |

### Social Proof & Data

| Block | File | Layout | Style Tags |
|-------|------|--------|-----------|
| **Stats** | `blocks/stats/stats-v1-counter-bar.html` | 4-column counter grid with animated numbers, vertical dividers | `industrial` `data-driven` |
| **Trust v1** | `blocks/trust/trust-v1-cert-marquee.html` | Infinite-scroll certification marquee with colored borders, section label | `industrial` `trust-signal` |
| **Trust v2** | `blocks/trust/trust-v2-grayscale-marquee.html` | Minimal marquee: grayscale logos, no label, accent color on hover, subtle borders | `elegant` `trust-signal` `minimal` |
| **Trust v3** | `blocks/trust/trust-v3-photo-marquee.html` | Dark bg, centered header, infinite horizontal photo card marquee (320x220px), edge fade gradients, pause on hover | `industrial` `trust-signal` `dark-section` |

### Products & Services

| Block | File | Layout | Style Tags |
|-------|------|--------|-----------|
| **Products v1** | `blocks/products/products-v1-4col-cards.html` | Section header + 4-col image cards with hover lift | `industrial` `grid` |
| **Products v2** | `blocks/products/products-v2-horizontal-carousel.html` | Section header + horizontal scroll carousel of product cards (1:1 image, HOT badge, name, actions). Auto-scroll JS, bg image support | `industrial` `content` |
| **Process** | `blocks/process/process-v1-numbered-steps.html` | Dark bg, 2-col: numbered steps (left) + image (right) | `industrial` `dark-section` `process` |

### Company & Capabilities

| Block | File | Layout | Style Tags |
|-------|------|--------|-----------|
| **About v1** | `blocks/about/about-v1-text-image-split.html` | 2-col: text with facts grid (left) + image mosaic (right) | `industrial` `split-layout` |
| **About v2** | `blocks/about/about-v2-mosaic-left.html` | 2-col reversed: overlapping image mosaic (left) + text content (right). Warm neutral bg | `elegant` `split-layout` |
| **About v3** | `blocks/about/about-v3-video-showcase.html` | Dark bg, flex top row (heading+text left, pill CTAs right), full-width 16:9 video player with poster overlay + play button + label | `industrial` `dark-section` `video-bg` |
| **About v4** | `blocks/about/about-v4-slider-stats-split.html` | 2-col: image slider with dots + decorative corner (left) + text with service items (right). Below: 3-col stats bar with outline stroke numbers + parallelogram accents, bg image | `industrial` `split-layout` `data-driven` |
| **Features v1** | `blocks/features/features-v1-3col-icon-cards.html` | 3-col icon cards with gradient icon boxes, hover border reveal | `industrial` `grid` |
| **Features v2** | `blocks/features/features-v2-accent-border-cards.html` | 3x2 alternating cards: odd have accent left border, even have neutral bg. Outline icons | `elegant` `grid` |
| **Features v3** | `blocks/features/features-v3-parallelogram-strip.html` | Dark bg compact strip, 4-col parallelogram clip-path icon containers, alternating primary/subtle bg, hover reveals large parallelogram accent | `industrial` `dark-section` `bold` |
| **Applications** | `blocks/apps/apps-v1-3col-icon-cards.html` | 3-col cards with top gradient bar on hover | `industrial` `grid` |
| **Quality** | `blocks/quality/quality-v1-image-cards-split.html` | Dark bg, 2-col: inspection image (left) + 2x2 numbered cards (right) | `industrial` `dark-section` `split-layout` |

### Conversion & Content

| Block | File | Layout | Style Tags |
|-------|------|--------|-----------|
| **Contact v1** | `blocks/contact/contact-v1-form-split.html` | Dark bg, 2-col: left info rows (icon+label+value) + right glass form card with shimmer accent, inputs/selects/textarea + submit. Full-width accent gradient CTA banner below | `dark-section` `conversion` |
| **CTA** | `blocks/cta/cta-v1-gradient-overlay.html` | Full-width gradient overlay (primary→accent) with centered text + 2 buttons | `industrial` `conversion` `bold` |
| **Blog v1** | `blocks/blog/blog-v1-3col-cards.html` | 3-col article cards with image, tag, meta, excerpt | `industrial` `grid` `content` |
| **Blog v2** | `blocks/blog/blog-v2-rounded-cards.html` | 3-col rounded cards: image 16:10, tag pill + date meta, title hover color change, 3-line excerpt clamp, "Read More →" link. Horizontal scroll on mobile | `industrial` `grid` `content` |

### Facility & Showcase

| Block | File | Layout | Style Tags |
|-------|------|--------|-----------|
| **Facility v1** | `blocks/facility/facility-v1-image-carousel.html` | Light bg, centered header, full-width image carousel with bottom gradient captions, dot + arrow navigation below | `industrial` `content` |

### Solutions

| Block | File | Layout | Style Tags |
|-------|------|--------|-----------|
| **Solutions v1** | `blocks/solutions/solutions-v1-expanding-panels.html` | Dark bg, 5-column full-width image panels (85vh), expand on hover (flex:2.5), reveal description + link, thin divider lines | `industrial` `dark-section` `bold` |

### Impact & Data

| Block | File | Layout | Style Tags |
|-------|------|--------|-----------|
| **Impact v1** | `blocks/impact/impact-v1-stats-split.html` | Video bg with dark overlay, 2-col: left story (label + heading + stat rows + CTA) + right 2x2 stat boxes with primary border | `industrial` `dark-section` `data-driven` |

### Advantages

| Block | File | Layout | Style Tags |
|-------|------|--------|-----------|
| **Advantage v1** | `blocks/advantage/advantage-v1-accordion-split.html` | 2-col: image slider (left) + numbered accordion cards with label/heading (right). Active card highlights primary, syncs image | `industrial` `split-layout` |

### FAQ

| Block | File | Layout | Style Tags |
|-------|------|--------|-----------|
| **FAQ v1** | `blocks/faq/faq-v1-accordion-form-split.html` | 2-col: FAQ accordion with ? icon items (left) + dark inquiry form card (right). Decorative parallelogram accents on bg | `industrial` `split-layout` `conversion` |

### Footer

| Block | File | Layout | Style Tags |
|-------|------|--------|-----------|
| **Footer** | `blocks/footer/footer-v1-4col-dark.html` | Dark 4-col: brand+social, quick links, products, contact. Bottom copyright bar | `industrial` `dark-chrome` |

## Selection Protocol

When building a new ToB homepage, Claude should:

1. **Ask about business type** — manufacturing, SaaS, services, etc.
2. **Determine required blocks** using this minimum set:
   - Nav (required)
   - Hero (required)
   - At least 1 product/service showcase
   - At least 1 trust/social proof element
   - CTA (required)
   - Footer (required)
3. **Match style tags** to user's aesthetic preference (industrial / elegant / minimal)
4. **Read selected block files** to get the actual code
5. **Customize content** — replace `{{placeholders}}` with real content
6. **Apply tokens** — define `:root` variables matching chosen style

## Assembly Rules

### Page Structure Order
```
TopBar (optional)
Nav
Hero
Stats (optional)
Products / Services
Solutions (optional)
About
Facility (optional)
Trust (optional)
Features
Advantage (optional)
Applications (optional)
Quality (optional)
FAQ (optional)
Impact (optional)
Contact (optional)
CTA
Blog (optional)
Footer
```

### Token Setup
```html
<head>
  <!-- 1. Font imports -->
  <link href="https://fonts.googleapis.com/css2?family=..." rel="stylesheet">

  <style>
    /* 2. Token definition */
    :root { /* paste from design-tokens.md preset */ }

    /* 3. Base utilities (from base-utilities.md) */
    *, *::before, *::after { ... }
    .container { ... }
    .reveal { ... }
    /* etc. */
  </style>
</head>
```

### Content Customization
Each block uses `{{placeholder}}` syntax for customizable content:
- `{{phone}}`, `{{email}}` — contact info
- `{{logo_src}}` — brand logo path
- `{{headline}}`, `{{subtitle}}` — section text
- `{{image}}`, `{{alt}}` — media assets
- `{{cta_text}}`, `{{cta_url}}` — button content

Replace all placeholders with real project content before final output.

### Responsive Handling
Each block includes its own responsive CSS. The standard breakpoints are:
- `≤1200px`: reduce columns (4→2, 3→2)
- `≤768px`: single column, hide secondary elements, stack layouts

### Dark Section Overrides
Blocks on dark backgrounds (Process, Quality, CTA) override section-header colors:
```css
.dark-section .section-tag { color: var(--color-primary); }
.dark-section .section-tag::before,
.dark-section .section-tag::after { background: var(--color-primary); }
.dark-section .section-title { color: var(--color-bg-white); }
.dark-section .section-subtitle { color: rgba(255,255,255,0.5); }
```

## Block Authoring Specification (MANDATORY)

**Every new or updated block MUST follow this spec exactly.** This ensures all blocks are interchangeable regardless of which project or session created them.

### 1. File Structure

```
blocks/{type}/{type}-v{N}-{layout-descriptor}.html
```

- `{type}` = block category (topbar, nav, hero, stats, products, process, about, trust, features, apps, quality, cta, blog, footer, testimonials, pricing, team, faq, contact-form, etc.)
- `{N}` = sequential version number within this type (v1, v2, v3...)
- `{layout-descriptor}` = 2-4 word slug describing the layout (e.g. `sticky-dark`, `3col-icon-cards`, `gradient-overlay`)
- New category? Create `blocks/{new-type}/` directory first

### 2. File Format & Header Comment Standard

Every `.html` file must follow this exact structure. **The header comment format is mandatory** — all blocks (including those created by parallel agents) must use this identical format to ensure cross-block consistency.

#### Header Comment (MANDATORY FORMAT)

```html
<!-- BLOCK: {type}-v{N}-{layout-descriptor}
     Section: {Human-readable section name}
     Layout: {1-2 line layout description}
     Tags: {style-tag-1} {style-tag-2} {style-tag-3}
     Tokens: {comma-separated list of all tokens used}
     Requires: {comma-separated list of shared utilities used}
     Responsive: {brief responsive behavior description} -->
```

**Example:**

```html
<!-- BLOCK: apps-v1-3col-icon-cards
     Section: Applications / Use Cases
     Layout: Neutral bg, section header, 3-column icon card grid.
             Gradient top-bar reveal on hover, card lift effect.
     Tags: industrial grid
     Tokens: --color-primary, --color-accent, --color-bg-neutral,
             --color-bg-white, --color-text-primary, --color-text-secondary,
             --font-heading, --shadow-sm, --shadow-md, --transition-base
     Requires: container, section-header, reveal
     Responsive: 1-col at ≤768px -->
```

**Field rules:**
- `BLOCK:` — must match the filename (without `.html`)
- `Section:` — human-readable name, can include `/` for subcategory (e.g. `Trust / Certifications`)
- `Layout:` — describe spatial arrangement, can span multiple lines (indent continuation with spaces)
- `Tags:` — 1-3 tags from the style tag vocabulary (Section 8)
- `Tokens:` — list every design token this block references, can span multiple lines
- `Requires:` — shared utilities this block depends on (from `base-utilities.md`)
- `Responsive:` — brief summary of breakpoint behavior

#### File Body Structure

```html
<!-- BLOCK: ... (header as above) -->

<style>
/* {type}-v{N}: {layout-descriptor} */
/* All CSS for this block, scoped to block-specific class names */
</style>

<!-- HTML content here -->

<script>
// Only if this block needs JS (counters, marquee, scroll effects, etc.)
// Wrap in IIFE to avoid global pollution:
(function() { 'use strict'; /* ... */ })();
</script>
```

#### Parallel Agent Dispatch Protocol (CRITICAL)

Subagents do NOT automatically read SKILL.md. They only follow what's in their prompt.
**Implicit references fail** — telling an agent "read file X and follow it" produces ~70% compliance.
**Explicit inline rules succeed** — spelling out the exact rule in the prompt produces ~99% compliance.

Therefore every agent prompt MUST include **all five sections below**, copied verbatim into the prompt body. Do NOT replace any section with "read the template" — agents skim reference files but obey inline instructions.

---

**Section A — Template file (still required for file structure):**

```
Before writing any block code, read the template file at:
<SKILL_DIR>/blocks/_template.html
(where <SKILL_DIR> is the directory containing this SKILL.md file)
Follow its format EXACTLY — header comment structure, token names, CSS scoping rules, placeholder syntax, and responsive breakpoints. No variations.
```

---

**Section B — Shared utility class mapping (MUST be inline):**

When converting source code to a block, source-specific utility classes must be mapped
to the skill's standard shared classes. Include this table in the prompt:

```
SHARED UTILITY CLASS MAPPING — use ONLY these class names for shared patterns:

Source pattern         → Standard class name
─────────────────────────────────────────────
.label / .eyebrow     → .section-tag
.h2 / .heading        → .section-title
.sub / .subtitle      → .section-subtitle
.label + .h2 + .sub   → .section-header (wrapper)
.btn-teal / .btn-solid → .btn-primary
.btn-outline           → .btn-outline
.btn-ghost             → .btn-ghost-white
.btn-white             → .btn-white
.btn + .btn-cta        → .btn-cta
.learn-more            → .learn-more
.container             → .container
.reveal                → .reveal

ANY class name NOT in this list must be PREFIXED with the block identity.
NEVER use bare .label, .btn, .light, .dark, .card, .grid, .title in HTML.
If unsure whether a class is shared, PREFIX it — false prefix is safe, bare name is not.
```

---

**Section C — Breakpoint rules (MUST be inline):**

```
BREAKPOINT RULES:
1. EXACTLY two @media blocks allowed: (max-width: 1200px) and (max-width: 768px)
2. NO other breakpoints (not 1024px, not 992px, not 480px, not 576px)
3. Header Responsive field MUST describe BOTH breakpoints if CSS has rules for both
   Bad:  "Responsive: 1-col, buttons stacked at ≤768px"
   Good: "Responsive: Text narrowed at ≤1200px; 1-col, buttons stacked at ≤768px"
```

---

**Section D — Header comment indentation rule (MUST be inline):**

```
HEADER COMMENT INDENTATION (count from column 1):
- "<!-- BLOCK:" starts at column 1
- Field names (Section/Layout/Tags/Tokens/Requires/Responsive) indented 5 SPACES
- Continuation lines indented exactly 13 SPACES (NOT aligned to value start)

Example (pipes show column 1):
|<!-- BLOCK: hero-v3-slideshow-overlay
|     Section: Hero
|     Layout: Full-viewport dark section. Video background with
|             low opacity, diagonal slash accent.
|     Responsive: Text narrowed at ≤1200px; controls hidden, buttons
|             stacked at ≤768px -->

Count: "     " = 5 spaces before field name
       "             " = 13 spaces before continuation
```

---

**Section E — Mandatory post-creation verification (MUST be inline):**

```
MANDATORY VERIFICATION — BLOCKING GATE:
After writing the block file, you MUST run these checks and print a results table.
Do NOT skip. Do NOT say "I was careful." Run the checks, report results.

1. Grep <style> for #[0-9A-Fa-f]{3,8} → must be 0 CSS hex colors
2. Grep for old vars (--brand-red, --cta-orange, --neutral-bg, --text-dark, --text-light, --text-muted, --transition[^-]) → must be 0
3. Grep for var(--color- or var(--font- → must be ≥1 (block uses tokens)
4. Grep for bare .container{, .reveal{, .btn-primary{, .section-tag{ → must be 0 or scoped
5. Count @media blocks → must be exactly 2 (1200px + 768px)
6. If <script> exists, grep for (function() → must be present (IIFE)
7. Grep for {{ → must be ≥1 (uses placeholders)
8. Grep for BLOCK:, Section:, Layout:, Tags:, Tokens:, Requires:, Responsive: → all 7 present
9. Verify all block-specific CSS classes use the same prefix matching the filename
10. Compare var(--*) in CSS against Tokens header field → must match exactly

Print results as:
| Check | Result | Detail |
|-------|--------|--------|
| 1     | PASS   | 0 hex  |
| ...   | ...    | ...    |

ALL must PASS before the block is accepted.
```

---

**Why inline over reference:** Empirically, agents given an explicit mapping table (like the token conversion table) produce zero errors on that dimension. Agents told to "read file X for the rules" produce errors ~30% of the time because they skim rather than memorize. The cost of prompt verbosity is far lower than the cost of fixing non-compliant output.

### 3. Design Token Rules (STRICT)

**MUST use these exact token variable names — no aliases, no hardcoded values:**

| Token | Purpose | Example value |
|-------|---------|---------------|
| `--color-primary` | Main brand color | `#D42B2B` |
| `--color-primary-dark` | Darker brand shade | `#A81E1E` |
| `--color-accent` | CTA / action color | `#E8500A` |
| `--color-accent-hover` | Accent hover state | `#D04508` |
| `--color-dark` | Dark backgrounds | `#1A1A1A` |
| `--color-dark-lighter` | Slightly lighter dark | `#242424` |
| `--color-dark-card` | Dark card surfaces | `#1E1E1E` |
| `--color-bg-neutral` | Light section bg | `#F5F5F5` |
| `--color-bg-white` | White bg | `#FFFFFF` |
| `--color-text-primary` | Main body text | `#222222` |
| `--color-text-secondary` | Secondary text | `#666666` |
| `--color-text-muted` | Muted/helper text | `#999999` |
| `--font-heading` | Heading font stack | `'Barlow Condensed', sans-serif` |
| `--font-body` | Body font stack | `'DM Sans', sans-serif` |
| `--shadow-sm` | Card shadow | `0 2px 8px rgba(0,0,0,0.08)` |
| `--shadow-md` | Hover shadow | `0 8px 24px rgba(0,0,0,0.12)` |
| `--shadow-lg` | Focus shadow | `0 16px 48px rgba(0,0,0,0.18)` |
| `--transition-base` | Default easing | `0.3s cubic-bezier(...)` |

**Allowed exceptions:**
- `rgba(255,255,255, 0.xx)` — structural white opacity on dark sections (NOT brand color)
- `rgba(0,0,0, 0.xx)` — structural black opacity for overlays/shadows
- Gradients combining tokens: `linear-gradient(135deg, var(--color-primary), var(--color-accent))`

**FORBIDDEN:**
- Any hex color (`#D42B2B`, `#E8500A`, etc.)
- Old variable names (`--brand-red`, `--cta-orange`, `--dark`, `--white`, `--neutral-bg`, `--text-dark`, `--text-light`, `--text-muted`, `--transition`)
- `color: red`, `background: white`, or any CSS named colors for themed elements

### 4. Shared Utilities (DO NOT redefine)

These classes are provided at project level via `base-utilities.md`. Blocks should **use them but never redefine them**:

- `.container` — max-width wrapper (1200px)
- `.reveal` / `.reveal.visible` — scroll-triggered fade-up animation
- `.section-header`, `.section-tag`, `.section-title`, `.section-subtitle` — section header pattern
- `.btn-primary`, `.btn-outline`, `.btn-white`, `.btn-ghost-white`, `.btn-cta` — button styles
- `.learn-more` — inline link with arrow
- `.noise-overlay` — industrial grain texture

**This is the EXHAUSTIVE list.** Any class name not listed above is NOT a shared utility. In particular:
- `.label`, `.btn`, `.light`, `.dark`, `.h2`, `.h3`, `.sub` — these are NOT shared utilities
- `.section-label`, `.section-eyebrow` — these do NOT exist; the correct name is `.section-tag`
- When converting source code that uses project-specific utility classes (e.g. `.label`, `.btn-teal`), you MUST map them to the standard names above or replace with block-prefixed classes

If a block needs to **override** a shared utility in a specific context (e.g., dark section header), scope it:
```css
.my-block .section-tag { color: var(--color-primary); }
```

### 5. CSS Scoping

- All block-specific classes must be **namespaced to the block's wrapper class**
- Example: `.oem-section`, `.oem-grid`, `.oem-step` — all prefixed with the block identity
- Never use generic class names like `.card`, `.grid`, `.title` without a block prefix
- If two blocks use similar structures, they must still have distinct class names

### 6. Content Placeholders

Use `{{double_brace}}` syntax for all customizable content:

```
{{phone}}          — contact number
{{email}}          — contact email
{{logo_src}}       — logo image path
{{tag}}            — section tag label
{{title}}          — section title
{{subtitle}}       — section subtitle
{{headline}}       — hero headline
{{image}}          — image src
{{alt}}            — image alt text
{{cta_text}}       — button label
{{cta_url}}        — button link
{{icon_svg}}       — inline SVG icon
{{description}}    — descriptive text
```

For repeating items (product cards, blog posts), use numbered placeholders:
```
{{product_1_image}}, {{product_1_title}}, {{product_1_description}}
{{product_2_image}}, {{product_2_title}}, {{product_2_description}}
```

### 7. Responsive Rules

Every block MUST include responsive CSS for **exactly** two breakpoints — no more, no fewer:

```css
@media (max-width: 1200px) {
  /* 4-col → 2-col, reduce image heights, adjust gaps */
}
@media (max-width: 768px) {
  /* Everything → 1-col, hide secondary elements, stack layouts */
}
```

**FORBIDDEN breakpoints:** 1024px, 992px, 576px, 480px, or any other value.
If mobile needs further adjustment, fold it into the 768px rule.

**Header Responsive field** must describe the behavior at **both** breakpoints if CSS rules exist for both. Omitting the 1200px description when a 1200px media query exists is a spec violation.

### 8. Style Tags

Every variant must be tagged with 1-3 style labels from this vocabulary:

| Tag | Meaning |
|-----|---------|
| `industrial` | Bold, condensed type, dark sections, grid textures |
| `elegant` | Serif headings, muted colors, generous whitespace |
| `minimal` | Clean lines, sans-serif, maximum whitespace |
| `dark-section` | Block has dark background |
| `dark-chrome` | Navigation/footer chrome in dark theme |
| `split-layout` | 2-column left/right layout |
| `grid` | Multi-column card grid |
| `process` | Step-by-step / timeline layout |
| `trust-signal` | Certifications, logos, testimonials |
| `conversion` | CTA / lead-gen focused |
| `content` | Blog, news, articles |
| `video-bg` | Has video background |
| `bold` | Extra-large typography, high impact |
| `data-driven` | Numbers, counters, stats |
| `sticky` | Sticks on scroll |

New tags may be added but must be documented here first.

### 9. SKILL.md Catalog Update

After creating a new block, **you MUST add it to the Block Catalog table** in this file:

```markdown
| **{BlockName}** | `blocks/{type}/{type}-v{N}-{descriptor}.html` | {layout description} | `{tag1}` `{tag2}` |
```

And if it has a visual reference, add a description to the "Visual Reference" section.

### 10. Mandatory Post-Creation Verification (BLOCKING)

**A block is NOT complete until every check below has been RUN and PASSED.**
Do NOT skip this section. Do NOT claim "I was careful while writing" as a substitute.
This is a blocking gate — no catalog update, no "done" status, no moving to the next block until all checks pass.

**After writing a block file, you MUST execute these grep/search commands against the file and report each result:**

```
CHECK 1 — No hardcoded hex in CSS:
  Grep the <style> section for: #[0-9A-Fa-f]{3,8}
  PASS: zero matches (ignoring HTML entity refs like &#x and SVG data URI encoded colors)
  FAIL: any CSS hex color found → fix before proceeding

CHECK 2 — No old/forbidden variable names:
  Grep for: --brand-red|--cta-orange|--neutral-bg|--text-dark|--text-light|--text-muted[^,]|--transition[^-]
  PASS: zero matches
  FAIL: old variable found → replace with standard token

CHECK 3 — Uses abstract tokens:
  Grep for: var(--color-|var(--font-|var(--shadow-|var(--transition-
  PASS: at least 1 match (block uses design tokens)
  FAIL: zero matches → block is not tokenized

CHECK 4 — No shared utility redefinition:
  Grep for class definitions: \.container\s*\{|\.reveal\s*\{|\.btn-primary\s*\{|\.btn-outline\s*\{|\.section-tag\s*\{|\.section-title\s*\{|\.section-subtitle\s*\{|\.section-header\s*\{
  PASS: zero matches OR all matches are scoped (e.g. .my-block .section-tag {})
  FAIL: bare redefinition found → remove or scope it

CHECK 5 — Exactly 2 breakpoints:
  Grep for: @media
  PASS: exactly 2 matches, one 1200px and one 768px
  FAIL: wrong count or wrong values → fix

CHECK 6 — JS in IIFE (if JS present):
  Grep for: (function()
  PASS: present if <script> tag exists, or no <script> tag
  FAIL: JS exists but no IIFE wrapper → wrap it

CHECK 7 — Placeholders used:
  Grep for: {{
  PASS: at least 1 match
  FAIL: zero matches → content is hardcoded

CHECK 8 — Header comment complete:
  Grep for: BLOCK:|Section:|Layout:|Tags:|Tokens:|Requires:|Responsive:
  PASS: all 7 fields present
  FAIL: missing field → add it

CHECK 9 — Class prefix consistency:
  Extract the block prefix from filename (e.g. hero-v4, contact-v1, topbar-v2)
  Grep all CSS class definitions and HTML class attributes
  PASS: all block-specific classes use the correct prefix
  FAIL: inconsistent prefix → rename

CHECK 10 — Tokens field accuracy:
  List all var(--*) references in <style> section
  Compare against Tokens field in header comment
  PASS: header lists exactly the tokens used (no extras, no missing)
  FAIL: mismatch → update header
```

**Output format — you MUST print a verification table after each block:**

```
| Check | Result | Detail |
|-------|--------|--------|
| 1. No hardcoded hex | PASS | 0 matches |
| 2. No old variables | PASS | 0 matches |
| ... | ... | ... |
```

Any FAIL → fix the issue → re-run that check → update table. Only when all 10 show PASS may you proceed to catalog update.

## Visual References

Detailed layout descriptions for each design style are in the `references/` directory. Read the relevant file when you need to match a specific aesthetic:

- `references/visual-ref-v1-industrial.md` — Bold industrial style (condensed type, dark sections, red/orange accents)
- `references/visual-ref-v2-elegant.md` — Elegant style (serif headings, warm neutrals, generous whitespace)
- `references/visual-ref-v3-modern-clean.md` — Modern clean style (teal accents, geometric sans-serif, smooth micro-interactions)

## Reference Files

- `design-tokens.md` — Token interface spec + 4 preset examples (Industrial, Elegant, Modern Clean, Minimal)
- `base-utilities.md` — Shared CSS/JS patterns (container, reveal, buttons, etc.)
- `blocks/_template.html` — Mandatory template for creating new blocks
- `blocks/` — All block HTML files organized by type
- `references/` — Visual reference descriptions per style variant
