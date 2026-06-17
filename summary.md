# SleekGamer — Website Summary

## What it is

**SleekGamer** is a static, multi-page marketing/portfolio website with a dark, neon-purple, glassmorphism gaming aesthetic. It is built with plain HTML, CSS, and vanilla JavaScript — no framework, build step, package manager, or backend. The footer notes it is a demo site created for example purposes.

## Pages

| Page | Purpose |
|------|---------|
| `index.html` | Home — hero section, featured projects, and a "Cyber Advantage" feature grid. |
| `projects.html` | Portfolio of project work. |
| `about.html` | About the studio/creator. |
| `contact.html` | Contact page with a submission form (`#gamingContactForm`). |

Each page is a standalone HTML document. The header navigation and footer are duplicated across all four pages (no templating).

## Shared assets

- **`styles.css`** — Single source of truth for styling. Design tokens (colors, glass blur, neon glow, easing) are defined as CSS custom properties on `:root`. Provides reusable classes: `.container`, `.section`, `.grid`, `.card`, `.btn` / `.btn-primary` / `.btn-outline`, `.stat-badge`. Includes a responsive mobile layout via `@media (max-width: 768px)`.
- **`script.js`** — One shared `DOMContentLoaded` handler that feature-detects behavior per page: mobile hamburger menu, scroll-driven header shrink, `IntersectionObserver` reveal animations for cards and hero content, and a simulated contact-form submission (no real network request).

## Design & tone

- **Palette:** dark background (`#121212`) with neon purple accent (`#BB86FC`).
- **Effects:** glassmorphism cards, neon glow, smooth `cubic-bezier` transitions.
- **Typography:** Inter + JetBrains Mono (Google Fonts); uppercase headings with wide letter-spacing.
- **Voice:** in-universe "terminal/cyber" copy (e.g. `// STATUS: READY_TO_PLAY`, `PROJECT_01 // UI_DESIGN`).

## Running locally

No build required. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # visit http://localhost:8000
```
