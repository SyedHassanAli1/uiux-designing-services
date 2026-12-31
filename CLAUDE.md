# CLAUDE.md

Marketing website for a UI/UX design agency (UIUX Designing Services). Static site, no backend. The goal of every page is to get visitors to book a free 30-minute call, currently through a `mailto:` link.

## Tech stack

- HTML, CSS and vanilla JavaScript. No framework, package manager, build step or tests.
- Tailwind CSS from the Play CDN, configured inline in each page's `<head>`. The homepage loads the unpinned URL; the service page pins 3.4.17.
- Fonts: Clash Display for headings (embedded as base64 in `style.css`), Inter for body text (Google Fonts).

## Structure

- `index.html`: homepage
- `services/ui_ux_design_service.html`: UI/UX service page, and the starting point for other service pages
- `style.css`: custom styles, animations and embedded fonts, shared by all pages
- `script.js`: all interactions, shared by all pages

## Commands

- Run: `python3 -m http.server 8000` from the repo root, then open http://localhost:8000
- Check JavaScript syntax: `node --check script.js`
- There are no install, build, lint or test commands.
- Netlify posts a deploy preview link on each pull request. Use it to check changes before merging.

Use the server rather than opening files directly: the service page's logo links to `/`.

The four `@font-face` `src` lines near the top of `style.css` are about 20 KB each. Search or read by line range instead of printing the whole file.

## Code style

**HTML**
- 2-space indentation. Each section starts with a numbered banner comment, such as `4 · SERVICES (light)`.
- Sections mostly alternate dark (`bg-canvas text-paper`, the body default) and light (`bg-surface text-ink`).
- Use Tailwind utilities for layout and spacing, and `style.css` classes for reusable components: `shell`, `section-pad`, `eyebrow`, `h-display` with `h-hero`/`h-major`/`h-section`, `btn btn-primary`, `card-light`, `card-dark`, `link-arrow`.
- Icons are inline SVGs. Mark decorative elements `aria-hidden="true"` and give icon-only links and buttons an `aria-label`.

**CSS**
- Kebab-case class names, 2-space indentation, `/* --- Name --- */` section comments.
- Short prefixes group a component's classes: `m-` mobile menu, `why-`, `work-`, `fit-`, `testi-`, `cap-`, `prob-`.

**JavaScript**
- ES5 style inside strict-mode IIFEs: `var`, `function`, semicolons, and single quotes except for copy text.
- Look up elements by ID and return early if missing, because both pages load the same script.
- Use `{passive: true}` for scroll listeners and `IntersectionObserver` for reveals.

**Design tokens**

| Token | Value |
|---|---|
| `canvas` | `#0B0B0C` |
| `surface`, `paper` | `#F5F5F3` |
| `ink` | `#111112` |
| `muted` | `#9A9A97` |
| `accent` | `#7FE85A` |

Accent green is the only brand colour. On light backgrounds, use the darker `#3f9e2e` for green icons.

## Project rules

- Keep the site static. Ask before adding a framework, dependency or build step.
- The Tailwind config is duplicated in each page, and `style.css` hardcodes the same colours. Change a token everywhere.
- The nav, mobile menu, footer and call-to-action are copied between pages. Apply shared changes to every page.
- Never invent clients, testimonials, statistics or project results. Leave a `[placeholder]` until real content is supplied.
- Animations must respect `prefers-reduced-motion`, in both CSS and JavaScript.
- Keep everything keyboard accessible, with visible focus styles.
- Check changes on both pages at desktop and phone widths. The mobile menu switches at 768px.

## Gotchas

- Elements with `.reveal`, `.testi-card`, `.cap-card`, `.prob-card` or `.related-card` start invisible until `script.js` adds `is-visible`.
- `.reveal.is-visible` and `.prob-card.is-visible` set `transform: none`, which cancels the `.card-hover` lift on the same element.
- Tailwind 3 opacity modifiers go in steps of 5. Existing classes such as `border-ink/12` and `border-ink/8` generate no CSS; use `/10` or `/[0.12]`.
- The testimonial spotlight code in `script.js` (`tSpot`) and its `testi-spot`, `testi-chip`, `testi-av` and `testi-progress` styles are unused.

## Known gaps

Remove items from this list as they are fixed.

- Nothing on the homepage links to the service page.
- Many links on the service page, and the social links on both pages, are `#`.
- Testimonials, project images and client logos are placeholders.
- Case studies, Insights and the other four service pages don't exist.
- The homepage says "Let's Connect"; the service page still says "Book a Free Call".
- The Tailwind Play CDN is not meant for production.
