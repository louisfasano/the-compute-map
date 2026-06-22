<div align="center">

# The Compute Map

### *Where AI lives*

An interactive, cinematic map of every major U.S. data center training frontier AI.

[![Live Demo](https://img.shields.io/badge/Live_Demo-the--compute--map.netlify.app-06080d?style=for-the-badge&logo=netlify&logoColor=white)](https://the-compute-map.netlify.app)
[![Data: Epoch AI](https://img.shields.io/badge/Data-Epoch_AI_(CC--BY_4.0)-blue?style=for-the-badge)](https://epoch.ai)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**58 clusters · 9.6 GW of power · ~8.9M H100-equivalent GPUs · $332B in capital**

</div>

---

## Overview

The Compute Map visualizes the physical infrastructure behind modern AI: which lab trains where, how much power each site draws, and what it costs. The data exists in open form but isn't legible — this project turns it into one explorable, cinematic interface.

Built on open [Epoch AI Frontier Data Centers](https://epoch.ai) data, with a Python pipeline that transforms the source data into GeoJSON, rendered through a custom HTML5 Canvas effects layer. Vanilla JavaScript, **no build step**, deployed on Netlify.

## Features

- **Interactive map** of 58 U.S. frontier-AI data centers, plotted at city-level coordinates
- **Four data lenses** — view sites by Compute, Power, Capital, or Efficiency
- **60-second guided tour** that walks through the scale of the buildout
- **Live leaderboard** of who holds the most compute
- **Build-out timeline** toggling between online and announced sites
- **Lab networks** — hover a lab to highlight its full footprint
- **Cinematic Canvas FX** layer (press `F` to toggle effects)

## Tech Stack

| Layer | Technology |
|---|---|
| Data pipeline | Python (Epoch AI open data → GeoJSON) |
| Rendering | Vanilla JavaScript, HTML5 Canvas |
| Basemap | CARTO, OpenStreetMap |
| Deployment | Netlify (static, no build step) |

## How It Works

1. **Ingest** — A Python pipeline pulls Epoch AI's open Frontier Data Centers dataset.
2. **Transform** — Records are cleaned and converted into GeoJSON with computed fields (power, compute in H100-equivalents, capital).
3. **Render** — The front end draws the map and a custom Canvas effects layer on top, with interaction handlers for the tour, lenses, leaderboard, and timeline.

## Run Locally

No build step required — it's static files. Serve the folder with any static server:

```bash
# clone
git clone https://github.com/louisfasano/the-compute-map.git
cd the-compute-map

# serve (Python)
python -m http.server 8000
# then open http://localhost:8000
```

## Project Structure

```
the-compute-map/
├── index.html          # entry point
├── css/                # styles
├── js/                 # map, Canvas FX, interactions
├── data/               # GeoJSON + source data
├── pipeline/           # Python data-processing scripts
└── assets/             # images, og.png
```

## Data & Credits

- **Data:** [Epoch AI — Frontier Data Centers](https://epoch.ai) (CC-BY 4.0)
- **Basemap:** © CARTO, © OpenStreetMap contributors
- Coordinates are city-level approximations.

## License

MIT — see [LICENSE](LICENSE).

---

<div align="center">
Built by <a href="https://www.linkedin.com/in/louisfasano">Louis Fasano</a>
</div>
