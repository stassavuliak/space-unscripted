# Space Unscripted — homepage (HTML + CSS)

Open `index.html` in a browser. No build step.

```
index.html            homepage
discover.html         ecosystem: topics, organisation directory, insights
community.html        audiences, member stories, groups, contribute
learn.html            topics, courses & universities, career pathways
events.html           formats, upcoming events, Space Gala
careers.html          opportunity types, listings, employer CTA
post-vacancy.html     employer flow (submit → review → publish → apply → expire) + form
about.html            mission, team, partners, contact form
css/style.css         all styles: tokens → base → layout → BEM blocks → responsive
components/*.html     each BEM block on its own page (preview / copy-paste source)
assets/img/           logo, orbit mark, hero photo
```

## BEM blocks

| Block           | Modifiers                                                        |
|-----------------|------------------------------------------------------------------|
| `site-header`   | `__link--active`                                                 |
| `hero`          | —                                                                |
| `section-head`  | `--light`                                                        |
| `card`          | `--filled` `--outline` `--accent` `--topic` `--tile` `--compact` |
| `button`        | `--primary` `--ghost` `--dark` `--small`                         |
| `chip`          | `chip-list--section`                                             |
| `feature-panel` | —                                                                |
| `journey`       | `__step--active`                                                 |
| `cta-panel`     | —                                                                |
| `newsletter`    | —                                                                |
| `site-footer`   | `--deep` (default in markup), `--light`                          |

Inner-page blocks: `page-hero`, `search`, `list` / `list-row`, `link-list`, `split`, `steps`, `form`, `person`, `statement`, `prose`.

Layout helpers: `page`, `container`, `section` (`--light`, `--bordered`, `--flush-top`), `grid` (`--tiles`, `--wide`), `eyebrow`.

## Notes

- Brand colours live as CSS variables in `:root` (`--c-navy`, `--c-accent`, …).
- Headings use Space Grotesk as a stand-in for Blanka: add the Blanka webfont with `@font-face` and change `--font-display`.
- Everything in `[brackets]` is a placeholder for real content.
- Forms (`action="#"`) are not connected yet — they need a backend or a form service.
- In Astro each file in `components/` maps 1:1 to a `.astro` component; `style.css` becomes the global stylesheet.
