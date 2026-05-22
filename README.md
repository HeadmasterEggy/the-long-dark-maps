# The Long Dark Maps

> 🗺️ Interactive map atlas for [The Long Dark](https://www.intothelongdark.com/). Browse all 27 regions with connection routes.

## Preview

[Open Atlas →](https://headmastereggy.github.io/the-long-dark-maps)

## Features

- **27 region maps** — Full coverage of all open-world areas (Ash Canyon, Blackrock, Mystery Lake, Timberwolf Mountain, etc.)
- **Interactive navigation** — Quick region switching with thumbnail previews
- **Connections & exits** — See how regions link via caves, mines, ropes, and rail lines
- **Responsive design** — Works on desktop and mobile

## Tech Stack

- Pure frontend (HTML + CSS + JavaScript)
- Hosted on GitHub Pages
- HD map images sourced from Into the Long Dark Wiki

## File Structure

```
thelongdark_maps/
├── index.html          # Main entry / grid view
├── atlas.html          # Topology atlas with connections
├── view.html           # Full-screen single map viewer
├── maps.js             # Map metadata & positions
├── guides.js           # Per-region guide notes
├── manifest.json       # Source metadata
├── map_definitions/    # 27 JSON map configs
└── images/             # HD map images
```

## Data Source

- Map images: Into the Long Dark Wiki
- Camera icon: Into the Long Dark Wiki Camera page
- Curated & adapted by Joey

---

Made for survivors wandering the Quiet Apocalypse.
