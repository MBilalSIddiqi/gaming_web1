# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

"SleekGamer" — a static, multi-page marketing/portfolio website with a dark, neon-purple, glassmorphism gaming aesthetic. Plain HTML + CSS + vanilla JavaScript with no build step, package manager, framework, or backend. It is a demo site (see the disclaimer in each footer).

## Running

There is nothing to build or compile. Open `index.html` directly in a browser, or serve the folder for correct relative-path behavior:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Architecture

Four standalone pages — `index.html`, `projects.html`, `about.html`, `contact.html` — each a full HTML document. There is no templating or includes, so the `<header>` nav and `<footer>` are **duplicated in every page**. When editing nav links, the logo, footer content, or the social links, change all four files. The current page's nav link carries `class="active"`.

Three shared assets are linked by every page:
- `styles.css` — the single source of truth for styling. All design tokens (colors, glass blur, neon glow, the `--transition-sleek` easing) are CSS custom properties on `:root`. Reusable classes: `.container`, `.section`, `.grid` (auto-fit responsive grid), `.card` (glassmorphism), `.btn`/`.btn-primary`/`.btn-outline`, `.stat-badge`. Prefer these tokens and classes over hardcoded values. The `@media (max-width: 768px)` block drives the mobile layout and the slide-in nav.
- `script.js` — one `DOMContentLoaded` handler shared by all pages. It feature-detects each behavior (null-checks `.nav-toggle`, `header`, `#gamingContactForm`) so the same file runs safely on every page. Handles: mobile hamburger toggle (`.nav-links.active`), scroll-driven header shrink/opacity, an `IntersectionObserver` that reveals `.card`/`.hero-content` elements (injects a `.revealed` style rule at runtime), and a simulated contact-form submit (`preventDefault` + fake transmission delay; no real network call).

Page-specific CSS sometimes lives in an inline `<style>` block in the `<head>` (e.g. `.hero` rules in `index.html`), and many one-off layout tweaks use inline `style="..."` attributes. Match whichever pattern the surrounding markup already uses.

## Conventions

- Typography is uppercased with wide letter-spacing for headings (`h1–h3`) and uses the in-universe "terminal/cyber" voice (e.g. `// STATUS: READY_TO_PLAY`, `PROJECT_01 // UI_DESIGN`). Keep new copy in that style.
- Fonts (Inter + JetBrains Mono) load from Google Fonts via `<link>` in each page's `<head>`.
- The contact form is wired by its id `gamingContactForm`; keep that id if the form is moved or duplicated, or `script.js` won't bind to it.
