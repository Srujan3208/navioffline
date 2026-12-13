# NaviOffline — Offline-Oriented Navigation

NaviOffline is a web mapping and navigation project exploring map-based location experiences with an emphasis on offline use.

## Problem it addresses

Navigation can become unreliable when network connectivity is limited. NaviOffline explores a map interface that can be extended with locally available map resources and offline-aware workflows.

## Main application direction

- Interactive map rendering.
- Map navigation and geographic exploration.
- Location-aware interface concepts.
- Offline map capability as a project goal.

The exact offline tile coverage, routing engine, GPS tracking and turn-by-turn directions must be verified against the implementation and configured data sources. The project name alone is not a guarantee of offline navigation coverage.

## Technology stack

| Technology | Role |
|---|---|
| React 18 | User interface |
| TypeScript | Type-safe application code |
| Vite 6 | Development server and build tooling |
| MapLibre GL JS | Interactive map rendering |
| Lucide React | Interface icons |
| Vercel | Web deployment |

## Run locally

Requirements: Node.js and npm.

```bash
git clone https://github.com/Srujan3208/navioffline.git
cd navioffline
npm install
npm run dev
```

Create a production build with:

```bash
npm run build
npm run preview
```

## Live website

- **Application:** https://navioffline.vercel.app/

## Architecture considerations

- Map rendering and map data are separate concerns.
- Offline use requires downloadable/cached tiles and a clear coverage policy.
- Routing requires a routing dataset or service; MapLibre itself is a map renderer, not a route engine.
- Location access must be permission-based and communicated clearly.
- Map tile licensing and attribution must be respected.

## Roadmap

- Define offline tile download and cache lifecycle.
- Display offline coverage and data freshness.
- Integrate a suitable routing engine and licensed data.
- Add location permission handling and graceful failure states.
- Test low-connectivity and airplane-mode scenarios.

## Author

**Srujan** · [GitHub](https://github.com/Srujan3208)
