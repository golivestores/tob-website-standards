# Visual Reference — v2 Elegant Style

These blocks come from the "Architectural Precision" design variant. They use warm neutral tones, serif/geometric headings, and generous whitespace.

## Hero v2 (split-diagonal)
- Full viewport height. Screen split diagonally: left 45% is dark panel with diagonal clip-path (polygon cuts bottom-right at 85%). Right 55% shows full-bleed video/image. Left panel content: small eyebrow text with horizontal accent line before it (e.g. "ESTABLISHED 2001 — WENLING, CHINA" in accent color, uppercase, 12px, 3px letter-spacing) → large headline (~48px, bold 800, white) → subtitle paragraph (15px, 50% white opacity) → two buttons: solid accent "REQUEST A QUOTE →" + ghost white-bordered "VIEW OUR PRODUCTS". Subtle radial glow follows cursor on left panel. Entry animations stagger each element upward. The right panel has a left-edge gradient that blends into the dark panel.

## Trust v2 (grayscale-marquee)
- Clean full-width bar, no section title/label. Subtle gray top and bottom borders (1px, rgba). Infinite horizontal marquee of certification items. Each item: logo image (70px, fully grayscale, 40% opacity) + label text (14px semibold, 50% opacity) with sublabel below (11px, secondary color). On hover: logo goes full color + opacity 1, label text turns accent color. Fade gradients (120px) at both edges. Marquee pauses on hover.

## About v2 (mosaic-left)
- Warm neutral background. 2-column grid (1.1:1 ratio). LEFT column: main tall image (460px height, full-width, overflow hidden, scale on hover) with accent-colored badge in top-left corner (e.g. "Est. 2001"). Two small thumbnails (160x120px each, with box-shadow) positioned overlapping bottom-right of main image. RIGHT column: padded 80px from left edge — small uppercase label in accent color (11px, 4px letter-spacing) → large bold title (28-42px clamp) → two description paragraphs (15px, secondary color, 1.8 line-height, bold keywords in primary color) → accent CTA button with arrow icon.

## Features v2 (accent-border-cards)
- White background. Centered section header (section-tag + title + subtitle from shared utilities). Below: 3x2 card grid (3 columns, 24px gap). Alternating card styles: odd-numbered cards have white bg with 4px accent left border; even-numbered cards have warm neutral bg with no visible border. Each card: 32px 28px padding, outline SVG icon (32px, accent stroke color, 1.5 stroke-width) → bold title (17px, 700 weight, primary text) → description (14px, secondary text, 1.6 line-height). Cards lift 4px on hover with soft box-shadow. Left border stays accent color on hover for odd cards.
