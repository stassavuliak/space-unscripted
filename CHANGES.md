# Changes — 23 Nov 2026

Replace these files in your project (same paths).

## 1. "How it works" section (`.journey`)
The plain "Visit → Discover → Connect → Take part → Return" line is now a full section:
heading + lead, 5 numbered steps on an orbit line, each with a short description;
"Return" is highlighted with a "↺ Back to discover" loop. On mobile the line turns vertical.

- New elements: `journey__head`, `journey__intro`, `journey__title`, `journey__lead`,
  `journey__track`, `journey__dot`, `journey__num`, `journey__name`, `journey__text`, `journey__loop`
- Removed: `journey__arrow`
- Pages: `index.html`, `community.html`, `about.html`, `components/journey.html`

## 2. Footer (`.site-footer--deep`)
Footer stays dark but no longer blends into the navy section above:
Deep Blue gradient background, glowing Orbit Blue → Cyan top edge,
a large "Connect and be connected." line with a Join us button, orbit lines in the corner.

- New: modifier `site-footer--deep`, elements `site-footer__top`, `site-footer__statement`,
  `site-footer__statement-accent`, `site-footer__bg`, `site-footer__orbit`, `site-footer__planet`
- Also available (not used): `site-footer--light` (white footer)
- Pages: all 8 pages + `components/site-footer.html`

## Files in this update
css/style.css
index.html, discover.html, community.html, learn.html, events.html, careers.html, post-vacancy.html, about.html
components/journey.html, components/site-footer.html
README.md
