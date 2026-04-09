# Design Tokens Specification

Every block in this library references **abstract tokens** instead of hardcoded colors/fonts.
When assembling a new project, define these tokens at `:root` to control the entire visual identity.

## Token Interface

```css
:root {
  /* ── Primary Brand ── */
  --color-primary:          /* main brand color (e.g. #D42B2B) */;
  --color-primary-dark:     /* darker shade for hover/borders */;

  /* ── Accent / CTA ── */
  --color-accent:           /* call-to-action color (e.g. #E8500A) */;
  --color-accent-hover:     /* accent hover state */;

  /* ── Backgrounds ── */
  --color-dark:             /* dark backgrounds (e.g. #1A1A1A) */;
  --color-dark-lighter:     /* slightly lighter dark (e.g. #242424) */;
  --color-dark-card:        /* dark card surfaces */;
  --color-bg-neutral:       /* light neutral sections (e.g. #F5F5F5) */;
  --color-bg-white:         /* white backgrounds */;

  /* ── Text ── */
  --color-text-primary:     /* main body text (e.g. #222222) */;
  --color-text-secondary:   /* secondary/lighter text (e.g. #666666) */;
  --color-text-muted:       /* muted/helper text (e.g. #999999) */;

  /* ── Typography ── */
  --font-heading:           /* heading font stack (condensed/display) */;
  --font-body:              /* body text font stack */;

  /* ── Elevation ── */
  --shadow-sm:              /* subtle shadow for cards */;
  --shadow-md:              /* medium shadow for hovers */;
  --shadow-lg:              /* large shadow for focus states */;

  /* ── Motion ── */
  --transition-base:        /* default easing (e.g. 0.3s cubic-bezier(0.25,0.46,0.45,0.94)) */;

  /* ── RGB Components (for rgba() transparency patterns) ── */
  --color-primary-rgb:      /* e.g. 212, 43, 43 — use as rgba(var(--color-primary-rgb), 0.12) */;
  --color-accent-rgb:       /* e.g. 232, 80, 10 */;
}
```

## Example: Industrial Style (from v1)

```css
:root {
  --color-primary: #D42B2B;
  --color-primary-dark: #A81E1E;
  --color-accent: #E8500A;
  --color-accent-hover: #D04508;
  --color-dark: #1A1A1A;
  --color-dark-lighter: #242424;
  --color-dark-card: #1E1E1E;
  --color-bg-neutral: #F5F5F5;
  --color-bg-white: #FFFFFF;
  --color-text-primary: #222222;
  --color-text-secondary: #666666;
  --color-text-muted: #999999;
  --font-heading: 'Barlow Condensed', sans-serif;
  --font-body: 'DM Sans', sans-serif;
  --shadow-sm: 0 2px 8px rgba(0,0,0,0.08);
  --shadow-md: 0 8px 24px rgba(0,0,0,0.12);
  --shadow-lg: 0 16px 48px rgba(0,0,0,0.18);
  --transition-base: 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  --color-primary-rgb: 212, 43, 43;
  --color-accent-rgb: 232, 80, 10;
}
```

## Example: Elegant Style

```css
:root {
  --color-primary: #1B3A5C;
  --color-primary-dark: #0F2640;
  --color-accent: #C8956C;
  --color-accent-hover: #B07D55;
  --color-dark: #0D1117;
  --color-dark-lighter: #161B22;
  --color-dark-card: #121820;
  --color-bg-neutral: #F8F6F3;
  --color-bg-white: #FFFFFF;
  --color-text-primary: #1A1A1A;
  --color-text-secondary: #555555;
  --color-text-muted: #888888;
  --font-heading: 'Playfair Display', serif;
  --font-body: 'Inter', sans-serif;
  --shadow-sm: 0 2px 12px rgba(0,0,0,0.06);
  --shadow-md: 0 8px 30px rgba(0,0,0,0.10);
  --shadow-lg: 0 20px 60px rgba(0,0,0,0.14);
  --transition-base: 0.35s ease;
  --color-primary-rgb: 27, 58, 92;
  --color-accent-rgb: 200, 149, 108;
}
```

## Example: Modern Clean Style (from v3)

```css
:root {
  --color-primary: #4DB8A4;
  --color-primary-dark: #3DA393;
  --color-accent: #4DB8A4;
  --color-accent-hover: #3DA393;
  --color-dark: #1C2530;
  --color-dark-lighter: #263340;
  --color-dark-card: #1E2832;
  --color-bg-neutral: #F5F7F8;
  --color-bg-white: #FFFFFF;
  --color-text-primary: #1A2028;
  --color-text-secondary: #6B7580;
  --color-text-muted: #9AA0A8;
  --font-heading: 'Syne', sans-serif;
  --font-body: 'DM Sans', sans-serif;
  --shadow-sm: 0 2px 20px rgba(0,0,0,0.07);
  --shadow-md: 0 8px 32px rgba(0,0,0,0.10);
  --shadow-lg: 0 16px 40px rgba(0,0,0,0.14);
  --transition-base: 0.25s ease;
  --color-primary-rgb: 77, 184, 164;
  --color-accent-rgb: 77, 184, 164;
}
```

## Example: Minimal Style

```css
:root {
  --color-primary: #111111;
  --color-primary-dark: #000000;
  --color-accent: #0066FF;
  --color-accent-hover: #0052CC;
  --color-dark: #111111;
  --color-dark-lighter: #1A1A1A;
  --color-dark-card: #161616;
  --color-bg-neutral: #FAFAFA;
  --color-bg-white: #FFFFFF;
  --color-text-primary: #111111;
  --color-text-secondary: #555555;
  --color-text-muted: #AAAAAA;
  --font-heading: 'Space Grotesk', sans-serif;
  --font-body: 'Inter', sans-serif;
  --shadow-sm: 0 1px 3px rgba(0,0,0,0.06);
  --shadow-md: 0 4px 12px rgba(0,0,0,0.08);
  --shadow-lg: 0 12px 36px rgba(0,0,0,0.12);
  --transition-base: 0.2s ease;
  --color-primary-rgb: 17, 17, 17;
  --color-accent-rgb: 0, 102, 255;
}
```

## Usage Rules

1. **Blocks MUST only reference abstract tokens** — never hardcode `#D42B2B` etc.
2. **Derived colors** (semi-transparent overlays, rgba variants) should derive from tokens:
   - Use `color-mix()` or manual rgba based on token meaning
   - Example: `rgba(var(--color-primary-rgb), 0.12)` for translucent primary
   - Or use opacity patterns: `opacity: 0.5` on elements colored with tokens
3. **New projects** start by choosing/creating a token set, then assembling blocks.
4. Font imports (Google Fonts `<link>`) are defined at project level, not inside blocks.
