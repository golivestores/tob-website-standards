# Changelog

## v1.1.0 (2026-03-06)

### Fixed
- **CSS prefix compliance**: 6 early blocks (hero-v1, hero-v2, footer-v1, blog-v1, products-v1, quality-v1) now use versioned class prefixes (e.g. `.hero-v1`, `.footer-v1`, `.prod-v1`) to prevent cross-block collisions
- **Hardcoded brand rgba in base-utilities.md**: `.btn-primary:hover` and `.btn-cta:hover` box-shadows replaced `rgba(232,80,10,...)` with neutral `rgba(0,0,0,...)` so shadows follow any token scheme
- **Footer cross-block dependency**: `.nav-logo` reference in footer-v1 replaced with self-contained `.footer-v1-logo`
- **Blog-v1 HTML**: Fixed `.section-label` → `.section-tag` and bare `.btn.btn-outline` → `.btn-outline`

### Added
- **RGB component tokens**: `--color-primary-rgb` and `--color-accent-rgb` added to token interface and all 4 presets, enabling `rgba(var(--color-primary-rgb), 0.12)` transparency patterns
- **Visual reference files**: Split into `references/visual-ref-v1-industrial.md`, `references/visual-ref-v2-elegant.md`, `references/visual-ref-v3-modern-clean.md`

### Improved
- **SKILL.md description**: Broadened trigger scope beyond manufacturing to cover SaaS, energy, logistics, services, and other B2B verticals
- **SKILL.md size**: Reduced from 581 to ~510 lines by extracting visual references to `references/` directory
- **Dispatch protocol**: Replaced hardcoded absolute path with `<SKILL_DIR>` placeholder for portability
