<div align="center">

![Vintra — Aerial Vineyard Operations Dashboard](./assets/readme-hero.svg)

<br/>

[![Zero Libraries](https://img.shields.io/badge/Dependencies-Zero%20Frameworks-f2b25c?style=for-the-badge&labelColor=1a0f06)](./index.html)
[![Motion Engine](https://img.shields.io/badge/Animation-Web%20Animations%20API-c8873a?style=for-the-badge&labelColor=1a0f06)](./index.html)
[![Assets](https://img.shields.io/badge/Field%20Imagery-10%20Synced%20WebPs-f6ead8?style=for-the-badge&labelColor=1a0f06)](#-synchronized-field-imagery-10-assets)
[![Font](https://img.shields.io/badge/Font-Self--Hosted%20Inter%20WOFF2-e9a043?style=for-the-badge&labelColor=1a0f06)](#-project-structure)
[![License: MIT](https://img.shields.io/badge/License-MIT-2b1a06?style=for-the-badge&labelColor=f2b25c)](./LICENSE)

**A single-file, zero-library full-screen aerial vineyard operations dashboard built with inline CSS, plain JavaScript (`element.animate` WAAPI), a seamless dual-`<video>` mist-over-vines background loop, Catmull-Rom SVG parcel contours, a live `Start picking` telemetry chain reaction, and 10 synchronized field assets.**

</div>

---

## Live Animated Showcase

> Captured directly from the running dashboard across the settled aerial layout, Harvest/Brix layer, Block 07 detail card, `Start picking` chain reaction, Crews inspector, and Cellar Barrel Orders.

<div align="center">

![Vintra Live Animated Showcase](./assets/vintra-showcase.gif)

</div>

---

## Synchronized Field Imagery (10 Assets)

Every map marker, search result, right-rail inspector view, varietal spotlight, and live alert pulls from **10 synchronized autumn vineyard WebP photographs** stored in [`images/`](./images/) alongside the aerial plate, Block 07 grape photo, and 1920×1080 background mist loop.

<div align="center">

![Vintra 10-Asset Field Gallery](./assets/vintra-gallery.gif)

</div>

| Asset | Linked Surface | Telemetry & Role |
|---|---|---|
| [`images/block-03-chardonnay.webp`](./images/block-03-chardonnay.webp) | `Block 03` marker, Search, `Blocks` rail | Chardonnay · 4.8 ha · 22.4 Brix · Scout dispatch |
| [`images/block-05-riesling.webp`](./images/block-05-riesling.webp) | `Block 05` marker, Search, `Blocks` rail | Riesling · 3.9 ha · 21.8 Brix · Scout dispatch |
| [`images/crew-01-theo.webp`](./images/crew-01-theo.webp) | `#wo` Field lead, `#msgs`, `Crews` rail | Theo B. · Crew 3 · Work order `WO-0837` |
| [`images/crew-02-ruby.webp`](./images/crew-02-ruby.webp) | `#msgs`, `Crews` rail, Bell alerts | Ruby M. · Crew 2 · Block 05 harvest lead |
| [`images/crew-03-carter.webp`](./images/crew-03-carter.webp) | `#msgs`, `Crews` rail, Search | Carter J. · Viticulturist · Brix QC |
| [`images/varietal-pinot.webp`](./images/varietal-pinot.webp) | `#var` Pinot noir row, Search | 46% planted (58 ha) · Clone 667 & Pommard |
| [`images/varietal-chardonnay.webp`](./images/varietal-chardonnay.webp) | `#var` Chardonnay row, Search | 34% planted (43 ha) · Wente Clone |
| [`images/varietal-riesling.webp`](./images/varietal-riesling.webp) | `#var` Riesling row, Search | 20% planted (25 ha) · Mosel Selection |
| [`images/harvest-valley-mist.webp`](./images/harvest-valley-mist.webp) | `#ov` Expand modal, Bell alerts | Dawn mist & valley intake briefing |
| [`images/cellar-reserve-harvest.webp`](./images/cellar-reserve-harvest.webp) | `#bo` Filter/Info, `Orders` rail, Search | Cellar barrel allocation & peak `Oct · 3.1k` cases |

---

## Key Engineering & Motion Highlights

- **Container-Locked World Map (`.world`):** `2688×1520` cover-scaled container keeping the Catmull-Rom cubic Bézier Block 07 SVG outline (`viewBox 0 0 2575 1456`), blurred ripe glows, and percentage-anchored markers locked to the aerial photo across every desktop, tablet, and phone aspect ratio.
- **Seamless Dual-Video Mist Loop (`#bgA` / `#bgB`):** A `requestAnimationFrame` watcher cross-fades two stacked muted MP4 players over `200 ms` at `currentTime >= 4.9 s` (`240 ms` handoff) with zero visible loop seam, automatically disabled under `prefers-reduced-motion: reduce`.
- **`Start picking` Chain Reaction (`runPickingChain`):** Clicking **Start picking** on Block 07 triggers a timed `2.3 s` cascade across all cards:
  - `300 ms`: **Tonnes picked** `48.6 → 49.3 t`, sparkline clip `150 → 182`, 11th lollipop `scaleY(0→1)`
  - `420 ms`: **Picked today** `3,920 → 4,310 kg`, sparkline clip `160 → 190`
  - `540 ms`: **Grade A fruit** 34-tick semicircle gauge sweeps `88% → 91%`
  - `1250 ms`: **Pickers out** flips vertically `14 → 15`
  - `1700 ms`: **WO-0837** segments 2 & 3 fill sequentially (`Progress 25% → 75%`, `3 of 4`)
  - `2300 ms`: **Recent Messages** prepends `C3 · Crew 3 · Picking started on Block 07. · now`
- **Expanding Glass Rail & Synchronized Inspector (`#rail`, `#inspector`):** Smooth `63u → 196u` hover expansion, sliding amber active/hover pills, live **Brix** / **Canopy** / **Harvest** layers, keyboard-navigable search palette, and live crew radio dispatch with quick-reply chips & crew **Radio ping** triggers.
- **Every Card Interactive:**
  - **Harvest Overview (`#ov`):** Clickable metric info buttons & expand briefing featuring **+ Log 250 kg Bin**, live **− / + Pickers (`1–20`)**, and **Grade A** audit sweep.
  - **Work Order (`#wo`):** Clickable 4-stage segments (`25% / 50% / 75% / 100%`), clickable Field Lead card, and auto-logged completion message at `4 of 4`.
  - **Barrel Orders (`#bo`):** Working **`Next 12 mo ⌄`** dataset switcher (`Next 12 mo`, `Last 12 mo`, `Pinot Reserve`), click-to-pin monthly bars, and live **`+ Reserve 0.2k Cases`** allocation.
  - **Map Blocks & Manager Controls (`#b03`, `#b05`, `#userPill`, `#bellBtn`):** Scout dispatch on Blocks 03 & 05, clickable alerts with **Mark all read**, and a Manager Control Popover to **Pause/Resume Mist Loop**, **Export Shift Report (.json)**, or **Reset Harvest Simulation**.
- **Responsive Zero-Scroll Desktop & Stacked Mobile (`<= 820px`):** Fixed `1440×900` proportional `--u` canvas on desktop; cleanly stacked cards, horizontal bottom dock, and re-parented detail card on tablet (`768×1024`) and phone (`390×844`).

---

## Project Structure

```text
vintra/
├── index.html                        # Complete single-file dashboard (inline CSS + WAAPI JS)
├── README.md                         # Animated project documentation
├── LICENSE                           # MIT License
├── .gitignore
├── assets/
│   ├── readme-hero.svg               # Animated SVG telemetry header
│   ├── wave-footer.svg               # Animated SVG footer banner
│   ├── vintra-showcase.gif           # Real browser capture showcase loop
│   └── vintra-gallery.gif            # Animated 10-asset field gallery
├── fonts/
│   └── inter-latin.woff2             # Self-hosted Inter variable font (100–900)
└── images/
    ├── block-03-chardonnay.webp
    ├── block-05-riesling.webp
    ├── cellar-reserve-harvest.webp
    ├── crew-01-theo.webp
    ├── crew-02-ruby.webp
    ├── crew-03-carter.webp
    ├── harvest-valley-mist.webp
    ├── varietal-chardonnay.webp
    ├── varietal-pinot.webp
    └── varietal-riesling.webp
```

---

## Quick Start

Serve the folder locally with any static HTTP server:

```bash
python -m http.server 8792
```

Then open **`http://localhost:8792/`** in your browser.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for full details.

<div align="center">

![Vintra Footer Banner](./assets/wave-footer.svg)

</div>
