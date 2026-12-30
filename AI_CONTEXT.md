# Project: rishabhkrmahato

**Goal:** GitHub profile repository (`rishabhkrmahato/rishabhkrmahato`) rendering a cohesive **Monochrome Dark/Light + Brass** public landing page (anchored `#070708`/`#FFFFFF` Dark, `#FFFFFF`/`#0A0A0C` Light; unified Brass `#D5A848`/`#8C6314`), featuring dual Dark/Light `<picture>` parity across animated SVG covers, typing hero headers, action buttons, hardware icons, stack pills, Bento micro-tags, and a scrolling UA Doppler closing banner.

**Stack & Build:** GitHub-flavored Markdown + inline HTML (`README.md`), 100% self-contained pure SVG + CSS `@keyframes` assets under `assets/` (39 SVGs total). Zero build steps, studio bloat, helper scripts, external icon services, or GitHub Actions workflows.

## Key Files

- `README.md` — GitHub profile view: `<picture>` top cover (`banner.svg` / `banner-light.svg`), `<picture>` Dark/Light typing hero, brass-rimmed action buttons, ≤46-char ANSI `$ fastfetch` (amber/yellow keys + bright-black rules), two-tier `Toolkit` (`Hardware` `<kbd>` pills with `<picture>` icons + `Stack` dual-theme SVGs), 2×3 `Featured Tools` Bento grid (`slate`, `my-links`, `git-scrub`, `my-gists`, `simkl-search-hub`, `de-reddit`), `<picture>` closing UA Doppler banner (`footer-banner.svg` / `footer-banner-light.svg`), brass `komarev.com` counter (`color=8C6314`), and zero-AI `MAINTAINER GUIDE`.
- `assets/banner.svg` & `assets/banner-light.svg` — `1200×230` top cover (`USG OB-GYN × Code Matrix`) repainted in Monochrome Dark/Light + Brass with subtle brass hairline rules, warm brass focal telemetry, neutral monochrome/brass matrix bars, zero neon glow, and `prefers-reduced-motion`.
- `assets/footer-banner.svg` & `assets/footer-banner-light.svg` — `1200×230` Monochrome Dark/Light + Brass scrolling UA Doppler closing banner (`UA DOPPLER · 24W · S/D 3.8 · RI 0.74`, pixel-fitted 24-week concave-up sawtooth across a `150px` seamless loop over a `y=178` zero-flow baseline, `S`/`D` dashed caliper guides at `y=56`/`146`, scanline spectral window fill, bottom-right `GEEK × DR.`, and `prefers-reduced-motion` fallback).
- `assets/canyon-orb.svg` — `32×32` Pixel 11 Pro Canyon sphere orb embedded in the Pixel `<kbd>` pill (`#737373` neutral rim stroke; sole polychrome hardware swatch exempt from the monochrome + brass hex audit).
- `assets/ui/` — 34 pure SVG+CSS UI assets (17 Dark/Light pairs): `hero-dark.svg` / `hero-light.svg` (3-line typing cycle + brass surname highlight + brass hairline rule + reduced-motion fallback), `btn-web` / `btn-hub` (`+ -light`), `icon-laptop` / `icon-pixel` (`+ -light`), 4 `stack-*` pills (`web`, `ps`, `termux`, `git`, `+ -light`), and 8 `tag-*` Bento micro-tags (active: `pwa`, `cloud`, `cli`, `guides`, `search`; spares: `tool`, `web`, `android`, `+ -light`) using unified Monochrome + Brass tokens.
- `.gitignore` — Ignores local scratch clutter (`export-diff.bat`, `*-audit.txt`, `Thumbs.db`, `.DS_Store`, `*.tmp`, `*.bak`).

## Palette Tokens (Monochrome + Unified Brass)

- **Dark:** anchor `#070708`, paper/tag `#0C0C0C`, surface `#121212`/`#181818`, pale/border `#242424`, frame `#2E2E2E`, rim `#3A3A3A`, dim `#737373`, muted `#9A9A9A`, secondary `#E5E5E5`, ink `#FFFFFF`, brass `#D5A848`.
- **Light:** anchor/paper `#FFFFFF`, surface `#F7F7F7`/`#F2F2F2`, pale `#EAEAEA`, border `#E0E0E0`, frame `#D4D4D4`, rim `#C4C4C4`, dim `#737373`, muted `#595959`/`#404040`, secondary `#1C1C1C`, ink `#0A0A0C`, brass `#8C6314`.
- **Unified Brass Pills/Tags:** Dark `#0C0C0C` base + `#D5A848` (`0.10` fill / `0.35` stroke / text); Light `#FFFFFF` base + `#8C6314` (`0.08` fill / `0.30` stroke / text); `stack-*` dots use `#D5A848`/`#8C6314`.
- **Solid Matte Surfaces:** Banners use flat `#070708`/`#FFFFFF` (`banner*.svg` sector: `#0C0C0C`/`#F7F7F7`, no ambient washes); action buttons (`btn-web*`, `btn-hub*`) use flat `#121212`/`#FFFFFF` with brass `rim` gradient.

## Env / Secrets (Names Only)

None

## Current State & Quirks

- **Deploy Trigger:** Direct rendering by GitHub whenever `README.md` or `assets/` are pushed to `main`.
- **Root Layout:** Strictly 4 tracked entries at repo root (`assets/`, `README.md`, `AI_CONTEXT.md`, `.gitignore`). `assets/studio/` has been removed.
- **SVG Rules:** Pure self-contained SVG + CSS only (`<title>`, `role="img"`, `aria-label`, quoted multi-word fonts, `prefers-reduced-motion` on animated SVGs, transparent outer canvas on floating UI SVGs, zero `feGaussianBlur`/`<script>`/`foreignObject`).
- **`<picture>` Rule:** Every `<img>` inside `<picture>` carries explicit `alt`, `width`, and `height` (banners use `width="100%"` without fixed height for mobile scaling).
- **Komarev Counter:** Uses `color=8C6314` (Light brass) so white badge numerals keep WCAG AA contrast (5.37:1) on both dark and light GitHub pages.
- **ANSI Escape Bytes:** `$ fastfetch` relies on literal `0x1B` ESC bytes in `README.md`; preserve raw bytes when editing.
- **Cross-Repo Sync:** Keep `Main quest` and the 6-card `Featured Tools` Bento grid aligned with `rishabhkrmahato.github.io` and sibling repos.

## Next Up (Queue)

- Set-and-forget maintenance only: update hero subtitle / `Main quest` on career milestones or swap Bento cards via `README.md`'s `MAINTAINER GUIDE`.

## Licensing & Headers

- **License:** **All Rights Reserved** with no root `LICENSE` (preserving the strict 4-entry root layout; `README.md` retains raw `0x1B` ANSI bytes and stays untouched by automated header passes).
- **Headers:** If any future first-party source file (`.js`/`.css`/`.html`/`.py`/`.ps1`) is ever added here, stamp the 7-bit ASCII 2-line `Copyright (c) 2026 Rishabh Kumar Mahato (rishabhkrm) | All Rights Reserved` + `https://github.com/rishabhkrmahato/rishabhkrmahato` header.
