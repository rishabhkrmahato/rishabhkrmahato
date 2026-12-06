# Banner Vault Studio

Offline, single-file SVG banner workbench for `rishabhkrmahato`. Alternate banner concepts live inside [preview.html](./preview.html) instead of loose files, keeping the active top cover ([../banner.svg](../banner.svg)) and closing sign-off ([../footer-banner.svg](../footer-banner.svg)) in `assets/`.

## Quick Start

- Open `assets/studio/preview.html` directly in Edge or Chrome via `file://` (zero build steps, servers, or external requests).
- Active top cover [../banner.svg](../banner.svg) stays pinned at the top as `ACTIVE` for side-by-side comparison across GitHub themes (`GH Dark`, `Dimmed`, `GH Light`, `AMOLED`) and viewports (`896px`, `1200px`, `390px`, `2-Col`).
- [OGbanner.svg](./OGbanner.svg) preserves the original pre-studio profile banner intact as a standalone keepsake.
- Toggle **Profile Context** (and **Edit Profile**) to preview banners with the README hero header and badges below.
- Filter by **All**, **Active**, **Vault**, or **Pinned ★**, toggle **Compare Pinned**, or click any banner to inspect it at **Fit** / **1:1 (1200px)** scale.

## Adding & Saving Banners

1. **Ingest:** Press `Ctrl+V` anywhere, drop `.svg` / `.txt` files onto the window, or click **+ Add SVG**.
   - `<metadata>` and `xmlns:c2pa` attributes are stripped automatically, and banners are named sequentially (`banner1.svg`, `banner2.svg`, …).
   - Each vault card displays dimensions, KB size, and lint chips (`BLUR` for `feGaussianBlur`, `NO-PRM` when `prefers-reduced-motion` is missing).
2. **Persist:** Unsaved edits store an emergency draft in `localStorage` (`bannerVault.draft`), arm an `onbeforeunload` warning, and trigger a pulsing amber alert bar.
   - Click **Save Vault HTML** and **Right-click → Save link as…** to overwrite `assets/studio/preview.html` directly (zero `Downloads` clutter).
   - Or left-click to download and run the modal's 1-click PowerShell `Move-Item` command before clearing browser data.

## Promoting a Winner

1. Click **Export as banner.svg** on the winning vault card (or inside the Lightbox) — or **Export .svg** to download a numbered archive copy (`bannerN.svg`).
2. Overwrite [../banner.svg](../banner.svg) (top cover) or [../footer-banner.svg](../footer-banner.svg) (closing sign-off) with the exported `banner.svg`, then commit and push.

## Keyboard Shortcuts

| Key | Context | Action |
| :--- | :--- | :--- |
| `Ctrl+V` | Studio (outside inputs) | Paste `<svg>` markup straight into the vault |
| `←` / `→` | Lightbox | Step to previous / next visible banner |
| `P` | Lightbox | Toggle pin (`★`) on the active banner |
| `T` | Lightbox | Cycle GitHub surface theme (`GH Dark` → `Dimmed` → `GH Light` → `AMOLED`) |
| `Esc` | Any modal / Lightbox | Close the active overlay |

