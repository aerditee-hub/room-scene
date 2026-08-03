# Room Scene — Walkable 3D CERN Room

An interactive first-person 3D room built with Three.js, featuring embedded triggers, a reactor system, and a live LHC control monitor with beam parameters and a detector event display.

## Demo
[Live Demo](https:///aerditee-hub.github.io/LHCb/)

## Features
- First-person walkable room rendered in Three.js (WASD movement + pointer-lock mouse look)
- Interactive triggers that open embedded content (iframe overlay) on proximity + keypress
- Reactor objects with activation, cooldown, and flash/sound effects
- LHC control monitor overlay showing beam parameters and a detector event display
- Physically lit room (directional, fill, rim, and hemisphere lighting) with PMREM environment reflections

## Controls
- **Click** to look around (enables pointer lock)
- **WASD** to move
- **E** to interact with triggers / reactors
- **Esc** to release the mouse / exit overlays

## Tech Stack
- [Three.js](https://threejs.org/) (loaded via CDN, module import map)
- Vanilla HTML / CSS / JavaScript — no build step, no dependencies to install

## Setup
```bash
git clone https://github.com/aerditee-hub/LHCb.git
cd repo-name
# open index.html in a browser, or serve it locally:
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

> Note: opening the file directly via `file://` may block some browser features (like the iframe/module loading). A local server is recommended.

## Notes
- Single-file build — all logic, styles, and markup live in one HTML file for easy hosting/sharing.
- Part of an ongoing series of CERN/LHC-themed interactive experiences.
