# Base Utilities — Shared CSS & JS Patterns

These patterns are **shared across all blocks**. Include them once at project level.
Block files assume these exist in the page.

---

## CSS Reset & Base

```css
*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  font-family: var(--font-body);
  color: var(--color-text-primary);
  background: var(--color-bg-white);
  line-height: 1.7;
  font-size: 16px;
  overflow-x: hidden;
}
img { max-width: 100%; height: auto; display: block; }
a { text-decoration: none; color: inherit; }
ul { list-style: none; }
```

## Container

```css
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
}
```

## Section Header (reusable pattern)

```css
.section-header {
  text-align: center;
  margin-bottom: 64px;
}
.section-tag {
  display: inline-block;
  font-family: var(--font-heading);
  font-size: 13px;
  font-weight: 700;
  color: var(--color-accent);
  text-transform: uppercase;
  letter-spacing: 3px;
  margin-bottom: 12px;
  position: relative;
}
.section-tag::before,
.section-tag::after {
  content: '';
  display: inline-block;
  width: 32px;
  height: 2px;
  background: var(--color-accent);
  vertical-align: middle;
  margin: 0 12px;
}
.section-title {
  font-family: var(--font-heading);
  font-size: clamp(32px, 3.5vw, 48px);
  font-weight: 800;
  color: var(--color-text-primary);
  text-transform: uppercase;
  letter-spacing: 1px;
  line-height: 1.1;
}
.section-subtitle {
  font-size: 17px;
  color: var(--color-text-secondary);
  margin-top: 12px;
  max-width: 560px;
  margin-left: auto;
  margin-right: auto;
}
```

## Noise Texture Overlay

Industrial-style subtle grain effect. Add class `noise-overlay` to any section.

```css
.noise-overlay::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
  background-size: 256px 256px;
  pointer-events: none;
  z-index: 1;
}
```

## Grid Texture Background

Subtle grid lines for dark sections. Apply via `::before` pseudo-element.

```css
.grid-texture::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(255,255,255,0.015) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,0.015) 1px, transparent 1px);
  background-size: 80px 80px;
}
```

## Reveal Animation

Scroll-triggered fade-up. Add class `reveal` to any element.

```css
.reveal {
  opacity: 0;
  transform: translateY(32px);
  transition: opacity 0.7s ease, transform 0.7s ease;
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}
```

## Button Primitives

```css
/* Primary CTA button */
.btn-primary {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background: var(--color-accent);
  color: var(--color-bg-white);
  font-family: var(--font-heading);
  font-size: 16px;
  font-weight: 700;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  padding: 16px 36px;
  border: 2px solid var(--color-accent);
  border-radius: 4px;
  cursor: pointer;
  transition: all var(--transition-base);
}
.btn-primary:hover {
  background: var(--color-accent-hover);
  border-color: var(--color-accent-hover);
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0,0,0,0.25);
}

/* Ghost/outline button */
.btn-outline {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background: transparent;
  color: var(--color-bg-white);
  font-family: var(--font-heading);
  font-size: 16px;
  font-weight: 700;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  padding: 16px 36px;
  border: 2px solid rgba(255,255,255,0.3);
  border-radius: 4px;
  cursor: pointer;
  transition: all var(--transition-base);
}
.btn-outline:hover {
  border-color: var(--color-bg-white);
  background: rgba(255,255,255,0.05);
  transform: translateY(-2px);
}

/* White solid button (for gradient/overlay sections) */
.btn-white {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background: var(--color-bg-white);
  color: var(--color-primary);
  font-family: var(--font-heading);
  font-size: 16px;
  font-weight: 700;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  padding: 16px 36px;
  border: 2px solid var(--color-bg-white);
  border-radius: 4px;
  cursor: pointer;
  transition: all var(--transition-base);
}
.btn-white:hover {
  background: transparent;
  color: var(--color-bg-white);
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0,0,0,0.2);
}

/* Ghost white button */
.btn-ghost-white {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background: transparent;
  color: var(--color-bg-white);
  font-family: var(--font-heading);
  font-size: 16px;
  font-weight: 700;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  padding: 16px 36px;
  border: 2px solid rgba(255,255,255,0.4);
  border-radius: 4px;
  cursor: pointer;
  transition: all var(--transition-base);
}
.btn-ghost-white:hover {
  border-color: var(--color-bg-white);
  background: rgba(255,255,255,0.1);
  transform: translateY(-2px);
}

/* Nav CTA (smaller) */
.btn-cta {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: var(--color-accent);
  color: var(--color-bg-white);
  font-family: var(--font-heading);
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 1px;
  text-transform: uppercase;
  padding: 12px 28px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: all var(--transition-base);
}
.btn-cta:hover {
  background: var(--color-accent-hover);
  transform: translateY(-1px);
  box-shadow: 0 4px 16px rgba(0,0,0,0.2);
}

/* Learn more link */
.learn-more {
  font-family: var(--font-heading);
  font-size: 14px;
  font-weight: 700;
  color: var(--color-accent);
  text-transform: uppercase;
  letter-spacing: 1.5px;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  transition: gap var(--transition-base);
}
.learn-more:hover { gap: 12px; }
.learn-more svg { width: 16px; height: 16px; }
```

## JavaScript Utilities

### Reveal Observer

```js
(function() {
  const observerOptions = {
    threshold: 0.15,
    rootMargin: '0px 0px -40px 0px'
  };
  const revealObserver = new IntersectionObserver(function(entries) {
    entries.forEach(function(entry) {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        revealObserver.unobserve(entry.target);
      }
    });
  }, observerOptions);
  document.querySelectorAll('.reveal').forEach(function(el) {
    revealObserver.observe(el);
  });
})();
```

### Counter Animation

```js
function animateCounter(el) {
  const target = parseInt(el.getAttribute('data-target'));
  const format = el.getAttribute('data-format');
  const duration = 2000;
  const start = performance.now();
  function update(now) {
    const elapsed = now - start;
    const progress = Math.min(elapsed / duration, 1);
    const eased = 1 - Math.pow(1 - progress, 3);
    let current = Math.floor(eased * target);
    if (format === 'comma') {
      el.textContent = current.toLocaleString('en-US');
    } else {
      el.textContent = current;
    }
    if (progress < 1) requestAnimationFrame(update);
  }
  requestAnimationFrame(update);
}
```

### Staggered Grid Reveal

```js
document.querySelectorAll('[data-stagger-reveal]').forEach(function(grid) {
  grid.querySelectorAll('.reveal').forEach(function(el, i) {
    el.style.transitionDelay = (i * 0.1) + 's';
  });
});
```

### Smooth Scroll for Anchor Links

```js
document.querySelectorAll('a[href^="#"]').forEach(function(anchor) {
  anchor.addEventListener('click', function(e) {
    const href = this.getAttribute('href');
    if (href === '#') return;
    e.preventDefault();
    const target = document.querySelector(href);
    if (target) {
      const navHeight = document.querySelector('.main-nav')?.offsetHeight || 0;
      const pos = target.getBoundingClientRect().top + window.scrollY - navHeight;
      window.scrollTo({ top: pos, behavior: 'smooth' });
    }
  });
});
```

## Responsive Breakpoints

| Breakpoint | Target |
|-----------|--------|
| `max-width: 1200px` | Tablet landscape / small desktop |
| `max-width: 768px` | Tablet portrait / mobile |

Standard responsive patterns:
- 4-col grid → 2-col at 1200px → 1-col at 768px
- 3-col grid → 2-col at 1200px → 1-col at 768px
- 2-col split layout → 1-col stack at 768px
- Hide secondary elements (language switcher, decorative slashes) on mobile
