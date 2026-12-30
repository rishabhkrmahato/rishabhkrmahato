# Project: rishabhkrmahato

**Goal:** GitHub profile repository (`rishabhkrmahato/rishabhkrmahato`) rendering a cohesive **AG Dark/Light + Brass** public landing page synced 1-to-1 with `my-gists/site/theme.css`, featuring dual Dark/Light `<picture>` parity across animated SVG covers, typing hero headers, action buttons, hardware icons, stack pills, Bento micro-tags, and a scrolling UA Doppler closing banner.

**Stack & Build:** GitHub-flavored Markdown + inline HTML (`README.md`), 100% self-contained pure SVG + CSS `@keyframes` assets under `assets/` (37 SVGs total). Zero build steps, studio bloat, helper scripts, external icon services, or GitHub Actions workflows.

## Key Files

- `README.md` — GitHub profile view: `<picture>` top cover (`banner.svg` / `banner-light.svg`), `<picture>` Dark/Light typing hero, brass-rimmed action buttons, ≤46-char ANSI `$ fastfetch` (amber/yellow keys + bright-black rules), two-tier `Toolkit` (`Hardware` `<kbd>` pills with `<picture>` icons + `Stack` dual-theme SVGs), 2×3 `Featured Tools` Bento grid (`slate`, `my-links`, `git-scrub`, `my-gists`, `simkl-search-hub`, `de-reddit`), `<picture>` closing UA Doppler banner (`footer-banner.svg` / `footer-banner-light.svg`), brass `komarev.com` counter (`color=946318`), and zero-AI `MAINTAINER GUIDE`.
- `assets/banner.svg` & `assets/banner-light.svg` — `1200×230` top cover (`USG OB-GYN × Code Matrix`) repainted in AG Dark/Light + Brass with subtle brass hairline rules, warm brass focal telemetry, muted slate/steel/brass matrix bars, zero neon glow, and `prefers-reduced-motion`.
- `assets/footer-banner.svg` & `assets/footer-banner-light.svg` — `1200×230` AG Dark/Light + Brass scrolling UA Doppler closing banner (`UA DOPPLER · 24W · S/D 3.8 · RI 0.74`, pixel-fitted 24-week concave-up sawtooth across a `150px` seamless loop over a `y=178` zero-flow baseline, `S`/`D` dashed caliper guides at `y=56`/`146`, scanline spectral window fill, bottom-right `GEEK × DR.`, and `prefers-reduced-motion` fallback).
- `assets/canyon-orb.svg` — `32×32` Pixel 11 Pro Canyon sphere orb embedded in the Pixel `<kbd>` pill (`#606875` neutral rim stroke for Light mode legibility).
- `assets/ui/` — 32 pure SVG+CSS UI assets (16 Dark/Light pairs): `hero-dark.svg` / `hero-light.svg` (3-line typing cycle + brass surname highlight + brass hairline rule + reduced-motion fallback), `btn-web` / `btn-hub` (`+ -light`), `icon-laptop` / `icon-pixel` (`+ -light`), 4 `stack-*` pills (`web`, `ps`, `termux`, `git`, `+ -light`), and 7 `tag-*` Bento micro-tags (`pwa`, `cloud`, `cli`, `guides`, `tool`, plus spares `web` and `android`, `+ -light`) using exact `my-gists` muted semantic tokens.
- `.gitignore` — Ignores local scratch clutter (`export-diff.bat`, `*-audit.txt`, `Thumbs.db`, `.DS_Store`, `*.tmp`, `*.bak`).

## Palette Tokens (`my-gists/site/theme.css`)

- **AG Dark:** bg `#0D0F13`→`#14181F`, paper `#101215`, surface `#15181C`/`#171A1F`, border `#22262E`/`#252A34`, ink `#F2F4F8`/`#DFE3EA`, muted `#868E9B`, brass `#D6AA64` (`#E5B567` ochre).
- **AG Light:** bg `#FAFBFC`→`#F0F2F5`, paper/surface `#FFFFFF`, border `#E2E6EC`/`#D8DEE7`, ink `#111418`/`#1F242C`, muted `#606875`, brass `#946318` (`#9A6700` ochre).
- **Semantic pills/tags (Dark / Light):** sage `#67C587`/`#1A7F37`, note `#7AA8F8`/`#0969DA`, slate `#8996A8`/`#57606A`, brass `#D6AA64`/`#946318`, ochre `#E5B567`/`#9A6700`, plum `#B89AF4`/`#6E40C9`, rust `#F07178`/`#CF222E`.

## Env / Secrets (Names Only)

None

## Current State & Quirks

- **Deploy Trigger:** Direct rendering by GitHub whenever `README.md` or `assets/` are pushed to `main`.
- **Root Layout:** Strictly 4 tracked entries at repo root (`assets/`, `README.md`, `AI_CONTEXT.md`, `.gitignore`). `assets/studio/` has been removed.
- **SVG Rules:** Pure self-contained SVG + CSS only (`<title>`, `role="img"`, `aria-label`, quoted multi-word fonts, `prefers-reduced-motion` on animated SVGs, transparent outer canvas on floating UI SVGs, zero `feGaussianBlur`/`<script>`/`foreignObject`).
- **`<picture>` Rule:** Every `<img>` inside `<picture>` carries explicit `alt`, `width`, and `height` (banners use `width="100%"` without fixed height for mobile scaling).
- **Komarev Counter:** Uses `color=946318` (AG Light brass) so white badge numerals keep WCAG AA contrast (5.05:1) on both dark and light GitHub pages.
- **ANSI Escape Bytes:** `$ fastfetch` relies on literal `0x1B` ESC bytes in `README.md`; preserve raw bytes when editing.
- **Cross-Repo Sync:** Keep `Main quest` and the 6-card `Featured Tools` Bento grid aligned with `rishabhkrmahato.github.io` and sibling repos (`my-gists` is the design-token source of truth).

## Next Up (Queue)

- Set-and-forget maintenance only: update hero subtitle / `Main quest` on career milestones or swap Bento cards via `README.md`'s `MAINTAINER GUIDE`.

## Licensing & Headers

- **License:** **All Rights Reserved** with no root `LICENSE` (preserving the strict 4-entry root layout; `README.md` retains raw `0x1B` ANSI bytes and stays untouched by automated header passes).
- **Headers:** If any future first-party source file (`.js`/`.css`/`.html`/`.py`/`.ps1`) is ever added here, stamp the 7-bit ASCII 2-line `Copyright (c) 2026 Rishabh Kumar Mahato (rishabhkrm) | All Rights Reserved` + `https://github.com/rishabhkrmahato/rishabhkrmahato` header.
