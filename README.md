# CosmicLens — Astro Basics

A small static site for beginners learning **naked-eye observing**, **smart telescopes**, and **night-sky imaging**. Linked field guides cover first steps under the stars, first-night scope setup, exposure choices, beginner deep-sky targets, and the Bortle dark-sky scale.

**Live site:** [pomfret-coders.github.io/astrobasics](https://pomfret-coders.github.io/astrobasics/)

---

## Preview

### Hub

[![CosmicLens Astro Basics hub](docs/preview-hub.png)](https://pomfret-coders.github.io/astrobasics/)

### Naked-Eye Observing

Dark adaptation, finding north, Moon phases, filterable targets by sky brightness, and a seasonal constellation guide for northern mid-latitudes.

**Live:** [naked_eye_observing.html](https://pomfret-coders.github.io/astrobasics/naked_eye_observing.html)

### Using a Smart Telescope

[![Smart telescope guide preview](docs/preview-smart-telescopes.png)](https://pomfret-coders.github.io/astrobasics/smart_telescopes.html)

First-night routine (charge → level → Wi-Fi → plate solve → stack), an interactive exposure planner (mount / sky / target), scope class comparison (Seestar, Dwarf, Vespera, Origin), and quick troubleshooting.

### Targets & Bortle Scale

[![Astrophotography targets and Bortle scale preview](docs/preview-targets-bortle.png)](https://pomfret-coders.github.io/astrobasics/astrophotography_guide_bortle_scale.html)

Filterable deep-sky target cards (nebulae, galaxies, clusters) plus an interactive Bortle 1–9 explorer with sky appearance notes and imaging tips.

---

## Pages

| File | URL | What it does |
| --- | --- | --- |
| `index.html` | [/](https://pomfret-coders.github.io/astrobasics/) | Landing hub with links to all guides |
| `naked_eye_observing.html` | [/naked_eye_observing.html](https://pomfret-coders.github.io/astrobasics/naked_eye_observing.html) | Naked-eye first steps, targets, seasonal sky |
| `smart_telescopes.html` | [/smart_telescopes.html](https://pomfret-coders.github.io/astrobasics/smart_telescopes.html) | Smart-scope workflow, exposure planner, gear notes |
| `astrophotography_guide_bortle_scale.html` | [/astrophotography_guide_bortle_scale.html](https://pomfret-coders.github.io/astrobasics/astrophotography_guide_bortle_scale.html) | Target catalog + Bortle scale explorer |

All guides share a top nav: **Naked eye**, **Targets & sky**, and **Smart telescopes**.

---

## Features

- **Dark “space” UI** — Tailwind via CDN, Inter, cyan/purple accents on a deep navy background
- **No build step** — plain HTML/CSS/JS; open a file or serve the folder
- **Interactive tools**
  - Naked-eye target filters by sky brightness + seasonal sky picker
  - Target category filters (All / Nebulae / Galaxies / Star Clusters)
  - Bortle class slider and buttons (1–9)
  - Exposure planner choices for mount mode, sky brightness, and target type
- **Beginner-focused copy** — from unaided eyes up through Seestar, Dwarf, Vespera, and Origin

---

## Project layout

```
astrobasics/
├── index.html
├── naked_eye_observing.html
├── smart_telescopes.html
├── astrophotography_guide_bortle_scale.html
├── docs/
│   ├── preview-hub.png
│   ├── preview-smart-telescopes.png
│   └── preview-targets-bortle.png
├── LICENSE
└── README.md
```

---

## Local preview

No install required. From the repo root:

```bash
# Option A — open in the browser
open index.html

# Option B — local static server (Python 3)
python3 -m http.server 8080
# then visit http://localhost:8080
```

---

## Deploy (GitHub Pages)

This repo is published from the **`main`** branch, site root `/`.

1. Push HTML (and any assets) to `main`
2. **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **`main`** / **`/`**
3. Site URL: `https://pomfret-coders.github.io/astrobasics/`

After a push, GitHub usually rebuilds within a minute or two.

---

## Tech

- HTML5
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- Vanilla JavaScript for filters, Bortle explorer, and exposure planner
- Hosted on [GitHub Pages](https://pages.github.com/)

---

## License

[MIT](LICENSE) © 2026 Pomfret Coders
