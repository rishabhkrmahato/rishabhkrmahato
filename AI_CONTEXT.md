# Project: rishabhkrmahato

**Goal:** GitHub profile repository (`rishabhkrmahato/rishabhkrmahato`) rendering a cohesive obsidian-and-neon public landing page with animated SVG covers, Dark/Light typing hero headers, ANSI `fastfetch` bio, hardware/stack toolkit, 2×3 Bento project grid, and an offline banner studio.

**Stack & Build:** GitHub-flavored Markdown + inline HTML (`README.md`), 100% self-contained SVG + CSS `@keyframes` assets under `assets/`, and an offline single-file HTML/CSS/JS Banner Vault Studio (`assets/studio/preview.html`). Zero build steps, helper scripts, external icon services, or GitHub Actions workflows.

## Key Files

- `README.md` — GitHub profile view: top cover (`./assets/banner.svg`), `<picture>` Dark/Light typing hero, obsidian action buttons, ≤46-char ANSI `$ fastfetch`, two-tier `Toolkit` (`Hardware` `<kbd>` pills + `Stack` SVGs), 2×3 `Featured Tools` Bento grid (`de-reddit`, `my-links`, `git-scrub`, `my-gists`, `simkl-search-hub`, `slate`), closing Canyon Doppler cover (`./assets/footer-banner.svg`), encoded `komarev.com` counter, and zero-AI `MAINTAINER GUIDE`.
- `assets/banner.svg` — Active `1200×230` top cover (`USG OB-GYN × Code Matrix`) with `prefers-reduced-motion` support and zero `feGaussianBlur`.
- `assets/footer-banner.svg` — Active `1200×230` closing sign-off cover (`Geek × Dr. — Canyon Doppler`), extracted from vault `banner3.svg`.
- `assets/canyon-orb.svg` — `32×32` Canyon sphere orb embedded in the Pixel 11 Pro `<kbd>` pill (`#64748b` rim stroke for Light mode).
- `assets/ui/` — 17 pure SVG+CSS UI assets: `hero-dark.svg`, `hero-light.svg` (3-line typing cycle + reduced-motion fallback), `btn-web.svg`, `btn-hub.svg`, `icon-laptop.svg`, `icon-pixel.svg`, 4 `stack-*.svg` pills, and 7 `tag-*.svg` Bento micro-tags (including spare `tag-android.svg` and `tag-tool.svg`).
- `assets/studio/preview.html` — Offline Banner Vault Studio (`file://`-compatible; pins `../banner.svg` live as `ACTIVE`, embeds 18-banner `#banner-vault` JSON with baseline-diff `localStorage` draft recovery/auto-clear, C2PA metadata stripping, fixed center transforms on `banner15`/`17`/`18`, `Export .svg` / `Export as banner.svg`, Lightbox, and self-serializing `Save Vault HTML`).
- `assets/studio/README.md` — Concise studio quick-start, save/promote workflow, and keyboard shortcuts.
- `assets/studio/OGbanner.svg` — Preserved original pre-studio `1200×320` profile banner keepsake.
- `.gitignore` — Ignores local scratch clutter (`export-diff.bat`, `*-audit.txt`, `Thumbs.db`, `.DS_Store`, `*.tmp`, `*.bak`).

## Env / Secrets (Names Only)

None

## Current State & Quirks

- **Deploy Trigger:** Direct rendering by GitHub whenever `README.md` or `assets/` are pushed to `main`.
- **Root Layout:** Strictly 4 tracked entries at repo root (`assets/`, `README.md`, `AI_CONTEXT.md`, `.gitignore`).
- **SVG Rules:** Pure self-contained SVG + CSS only (`<title>`, `role="img"`, `aria-label`, quoted multi-word fonts, `prefers-reduced-motion` on animated hero/banner SVGs, zero `feGaussianBlur`/`<script>`/`foreignObject`).
- **Set-and-Forget Maintenance:** Self-serve edits (Bento cards up to 6, banner swaps via `assets/studio/preview.html`, career milestones) are documented inside `README.md`'s `MAINTAINER GUIDE`.
- **Cross-Repo Sync:** Keep `Main quest` and the 6-card `Featured Tools` Bento grid aligned with `rishabhkrmahato.github.io` and sibling repos.

## Next Up (Queue)

- Set-and-forget maintenance only: update hero subtitle / `Main quest` on career milestones or swap covers via `assets/studio/preview.html`.
