<div align="center">

# Mir Zaheen Waseet — Portfolio

_Building tools that automate the boring stuff._

Static-first personal portfolio built with Astro 7 — zero client-side framework hydration, with lightweight scripts reserved strictly for progressive enhancements.

[![Live Site](https://img.shields.io/badge/Live-zaheen4.github.io%2Fportfolio-6366f1?style=flat-square)](https://zaheen4.github.io/portfolio/)
[![Deploy](https://img.shields.io/github/actions/workflow/status/zaheen4/portfolio/deploy.yml?branch=main&style=flat-square&label=Deploy)](https://github.com/zaheen4/portfolio/actions/workflows/deploy.yml)
[![Astro](https://img.shields.io/badge/Astro-7-BC52EE?style=flat-square&logo=astro&logoColor=white)](https://astro.build)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/hero-dark.webp" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/hero-light.webp" />
  <img
    src="./.github/assets/hero-light.webp"
    alt="Portfolio hero showing the glassmorphic navbar with CV button and theme picker, greeting, gradient name header, scramble tagline, and three call-to-action buttons"
  />
</picture>

</div>

---

## Highlights

- **Zero-hydration static output** — Every section compiles to plain HTML at build time with inlined SVGs (`astro-icon`) and no client UI framework. Targeted scripts handle only theme switching, gliding scroll-spy navigation, motion, and clipboard copy.
- **11 editor themes + System** — Instant pre-paint theme bootstrap (zero flash on load), `150ms` crossfade transitions, `localStorage` persistence, and live `<meta name="theme-color">` sync.
- **Build-time GitHub projects** — Fetches curated non-forked repositories from the GitHub REST API during build and falls back to a committed JSON snapshot if offline or rate-limited.
- **Automated CV pipeline** — Static PDF served at `/portfolio/Mir_Zaheen_Waseet_CV.pdf`, linked from both the hero and navbar, and synced automatically from [`zaheen4/resume`](https://github.com/zaheen4/resume).
- **Resilient motion & accessibility** — `anime.js` v4 text scramble, stagger reveals, and smooth anchor scrolling automatically disable under `prefers-reduced-motion: reduce`; `<noscript>` rules keep all content visible without JavaScript; the theme picker implements a full ARIA `listbox` (`↑`/`↓`, `Home`/`End`, `Esc`).
- **Performance & SEO** — Async Google Fonts (`Inter`), dual-format WebM/MP4 looping profile avatar with poster frame, `rAF`-throttled parallax, Open Graph / Twitter cards, JSON-LD `Person` schema, `robots.txt`, and build-time XML sitemap.

## Themes

The theme switcher supports **System Default** (tracks `prefers-color-scheme` between Warm Dark and Warm Light) alongside 11 code-editor palettes:

| Mode          | Palettes                                                                         |
| ------------- | -------------------------------------------------------------------------------- |
| **Dark (7)**  | Warm Dark · Dracula · Nord · Monokai · Tokyo Night · Catppuccin Mocha · One Dark |
| **Light (4)** | Warm Light · GitHub Light · Solarized Light · Catppuccin Latte                   |

## Tech Stack

| Layer        | Technology                                                                                                  |
| ------------ | ----------------------------------------------------------------------------------------------------------- |
| Framework    | [Astro](https://astro.build) 7 (`output: 'static'`, Vite 8)                                                 |
| Styling      | [Tailwind CSS](https://tailwindcss.com) v4 (`@tailwindcss/vite`) + CSS custom properties                    |
| Animation    | [anime.js](https://animejs.com) v4 (`animate`, `stagger`, `scrambleText`)                                   |
| Icons        | [astro-icon](https://github.com/natemoo-re/astro-icon) (Lucide & Simple Icons, build-time inlined)          |
| SEO          | [`@astrojs/sitemap`](https://docs.astro.build/en/guides/integrations-guide/sitemap/) + JSON-LD + Open Graph |
| Quality & CI | ESLint 10, Prettier 3, Dependabot, GitHub Actions → GitHub Pages                                            |

## Project Structure

```text
.
├── .github/
│   ├── assets/          # Dark/light hero screenshots for this README
│   ├── workflows/       # PR CI (lint, format, build) & GitHub Pages deploy
│   └── dependabot.yml   # Biweekly grouped npm & Actions dependency updates
├── public/
│   ├── media/           # Looping profile avatar (WebM, MP4, poster JPG)
│   ├── Mir_Zaheen_Waseet_CV.pdf
│   ├── og-image.{png,svg}
│   └── robots.txt
└── src/
    ├── components/      # Hero, Navbar, About, Skills, Projects, Contact, ThemePicker, etc.
    ├── data/            # projects-fallback.json (offline/rate-limit snapshot)
    ├── layouts/         # Layout.astro (SEO, JSON-LD, pre-paint theme script, reveal observer)
    ├── pages/           # index.astro & 404.astro
    └── styles/          # index.css (Tailwind v4 theme tokens, 11 palettes, animations)
```

## Getting Started

Requires **Node.js `>=22.22.0`** and **npm `>=9.6.5`** (Astro 7 minimums; CI runs Node 24).

```bash
git clone https://github.com/zaheen4/portfolio.git
cd portfolio
npm install
npm run dev
```

Open [`http://localhost:4321/portfolio/`](http://localhost:4321/portfolio/) in your browser.

| Command                | Description                                                   |
| ---------------------- | ------------------------------------------------------------- |
| `npm run dev`          | Start local Astro dev server with hot reload                  |
| `npm run build`        | Build static output into `dist/`                              |
| `npm run preview`      | Preview the production `dist/` bundle locally                 |
| `npm run lint`         | Run ESLint across `.js` and `.astro` files                    |
| `npm run format`       | Format codebase with Prettier                                 |
| `npm run format:check` | Check Prettier formatting without modifying files (run in CI) |

## Architecture Notes

### Projects Data

`src/components/Projects.astro` queries the GitHub API at build time and selects non-forked repositories matching the `FEATURED` array in order (`academic-routine`, `mediflow-platform`, `vocab-vault`, `routine-to-gsheet`). To avoid anonymous API rate limits locally, pass a token:

```bash
GITHUB_TOKEN=ghp_your_token npm run build
```

If `GITHUB_TOKEN` is omitted, rate-limited, or offline, the build falls back cleanly to `src/data/projects-fallback.json` so builds never fail. Both GitHub Actions workflows inject `secrets.GITHUB_TOKEN` automatically.

### Adding a Theme

Every theme lives in two places—the picker UI, pre-paint bootstrap, and `<meta name="theme-color">` sync all derive from them:

1. Define a `[data-theme='<id>']` custom-property block in `src/styles/index.css`.
2. Add the matching `{ id, name, dot, isDark }` entry to the `themes` array in `src/components/ThemePicker.astro`.

### Automation & Deployment

- **CI (`.github/workflows/ci.yml`):** Runs `npm ci`, `lint`, `format:check`, and `build` on pull requests (`CI / build` is required on `main`).
- **Deploy (`.github/workflows/deploy.yml`):** Builds with `GITHUB_TOKEN` and publishes `dist/` to GitHub Pages on every push to `main`.
- **CV Sync:** `public/Mir_Zaheen_Waseet_CV.pdf` is pushed automatically by the [`zaheen4/resume`](https://github.com/zaheen4/resume) release workflow—update the resume upstream rather than editing the PDF here.
- **Dependabot (`.github/dependabot.yml`):** Opens grouped minor/patch updates for npm and GitHub Actions on the 1st and 15th of each month.

<details>
<summary><strong>Customization Map</strong> — where to edit content and config</summary>

| What to Change                   | File                                                                                      |
| -------------------------------- | ----------------------------------------------------------------------------------------- |
| Hero copy, tagline, CV CTA       | `src/components/Hero.astro`                                                               |
| Nav links & mobile drawer        | `src/components/Navbar.astro`                                                             |
| Bio, location badges, avatar     | `src/components/About.astro` & `public/media/*`                                           |
| Skill chips & row layout         | `src/components/Skills.astro`                                                             |
| Featured repos & language colors | `src/components/Projects.astro` & `src/data/projects-fallback.json`                       |
| Contact links & copyable email   | `src/components/Contact.astro`                                                            |
| SEO meta, OG tags, JSON-LD       | `src/layouts/Layout.astro` & `public/og-image.{svg,png}`                                  |
| Site URL & base path             | `astro.config.mjs` (plus `/portfolio/` refs in `404.astro`, `Layout.astro`, `robots.txt`) |

</details>
