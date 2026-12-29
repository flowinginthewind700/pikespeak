# Pikes Peak · Residen3d

**▶ Live demo: <https://flowinginthewind700.github.io/pikespeak/>**

A source-faithful local packaging of the browser racing game originally
published at <https://calculatorio.games/TechLab/Render/PikesPeak/>. All
credit for the game, its design and code goes to the original author.
Drive the 19.9 km Pikes Peak hillclimb on real USGS terrain.

## What this repo is

The original game is a single self-contained ~10 MB HTML page: the whole
engine (WebGL renderer, physics, procedural track from elevation data),
fonts and images are embedded inline as data URIs or inline code.
`index.html` here is byte-for-byte the original document (SHA-256
`42db0008c6ec7cb36c883f937900f5c23635e89ef63e3e8c68dfec770a2f611c`).
No game code was rewritten, rebuilt or approximated; Vite is used only as
a static dev server / build tool for GitHub Pages hosting, and it passes
the inline classic script through untouched.

Credits as embedded in the page: terrain © OpenStreetMap contributors
(ODbL) and USGS 3DEP; track data from VDrift; Barlow fonts (OFL); sounds
from Kenney and OpenGameArt (CC0). See the in-game about panel for the
full list.

## Online multiplayer

The original site runs a WebSocket relay at `/race` for online peer races.
This static mirror has no backend, so online rooms degrade gracefully;
same-device local multiplayer, single player, time attack and the
benchmark modes all work fully offline.

## Run locally

```sh
npm install
npm run dev
```

## Build

```sh
npm run build            # outputs dist/
npm run preview          # serve the build locally
```

The GitHub Actions workflow in `.github/workflows/deploy.yml` builds with
`--base=/<repo-name>/` and deploys to GitHub Pages on every push to `main`.

## Controls

- Gas / brake: `H` / `B` (or arrows / gamepad)
- `Esc` pause and tune · `C` camera · `R` restart
- Benchmark suite: append `?bench&s=688&tarmac&cam=0&preset=Ultra`
