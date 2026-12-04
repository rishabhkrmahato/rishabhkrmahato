# Project: rishabhkrmahato

**Goal:** GitHub profile repository (`rishabhkrmahato/rishabhkrmahato`) rendering the public GitHub profile landing page with a custom animated SVG banner, toolkit summary, and featured repository links.

**Stack & Build:** GitHub-flavored Markdown + inline HTML (`README.md`) and hand-authored SVG assets. No build step, scripts, or GitHub Actions workflows.

## Key Files

- `README.md` — GitHub profile view: animated banner header, `drrkm.pages.dev/web` & `/me` badges, `fastfetch`-style bio block, hardware/toolkit `<kbd>` links, Featured Tools table (`de-reddit`, `my-links`, `my-gists`, `rishabhkrmahato.github.io`), and profile view counter.
- `banner.svg` — Active 1200x320 animated dark-theme SVG banner with OB-GYN fetal heart rate / TOCO monitor waveform styling.
- `canyon-orb.svg` — 32x32 gradient orb SVG embedded inline in the Toolkit `<kbd>` badge.
- `old.banner.svg` — Previous banner SVG kept in repo (currently unreferenced by `README.md`).

## Env / Secrets (Names Only)

None

## Current State & Quirks

- **HEAD:** `2bc3020` (`Update featured tools in README`); no tags, workflows, or `.gitignore`.
- **Deploy Trigger:** Direct rendering by GitHub whenever `README.md` or SVG assets are pushed to `main`.
- **Cross-Repo Sync:** Keep `Main quest` and Featured Tools aligned with `rishabhkrmahato.github.io` and sibling repos (`README.md` links relative `./banner.svg` and `./canyon-orb.svg` plus external `shields.io` and `komarev.com` badges).

## Next Up (Queue)

- None queued yet — add next task here (update `Main quest` in `README.md` alongside career milestones).
