# Ningaraja G M — Personal Portfolio

Premium single-page portfolio for **Ningaraja G M** (Python Developer | Backend Developer).
Design language adapted from the Dribbble reference *"Creative Portfolio — Personal Website"*
(Paul Laverick): monochrome palette, dark inset canvas panels on a light page, numbered
navigation, giant condensed uppercase display type (Anton + Montserrat), subtle motion.

## Files

| File | Purpose |
|---|---|
| `index.html` | The complete portfolio — self-contained (inline CSS/JS, no build step) |
| `resume.pdf` | Downloadable resume served by the "Download Resume" buttons |

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
npx serve .        # or: python3 -m http.server 8080
```

> Keep `resume.pdf` in the same folder as `index.html` — the download button links to it relatively.

## Deploy to Vercel (free, zero config)

1. Push `index.html` + `resume.pdf` to a GitHub repository.
2. In [vercel.com](https://vercel.com) → **Add New Project** → import the repo.
3. Framework preset: **Other** (static). Build command: none. Output directory: `./`
4. Deploy. Done — no API keys, no environment variables, no backend.

## Editing content

All skills and projects live in the single `PORTFOLIO` object inside `index.html`
(the equivalent of a centralized `data/portfolio.ts`). Edit it and the Skills grid
and Project cards update automatically. Personal details, experience and education
are plain semantic HTML in their sections.

## About the hero

The hero is deliberately **typography-only** — no profile photo, avatar, or image
container by design. The giant condensed name, headline, and the dark canvas with
its line-wave texture carry the visual interest, mirroring the reference design's
name-driven composition.

## Replacing the resume

`resume.pdf` shipped here was generated strictly from the brief (no resume file was
found in the upload folder). Replace the file with your real resume — keep the name
`resume.pdf`, or update both `resume.pdf` references in `index.html`.

## Features

- Fully responsive (mobile menu, fluid typography via `clamp()`)
- Numbered navigation with scroll-spy active states + sticky compact nav after the hero
- Smooth scrolling, scroll-reveal animations, `prefers-reduced-motion` respected
- Semantic HTML, aria labels, keyboard-accessible menu (Esc to close), focus-visible styles
- SEO metadata (title, description, Open Graph, theme color, SVG favicon)
- Zero dependencies, zero build step — single HTML file
