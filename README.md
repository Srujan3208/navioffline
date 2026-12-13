# NaviOffline

An offline-oriented navigation project.

## Live deployment

- **Website:** https://navioffline.vercel.app/

## Project overview

This repository contains the NaviOffline application. The name and deployment indicate an offline-navigation direction; exact map-data sources, routing coverage, location permissions and offline-storage behavior should be verified against the implementation before relying on them in real-world navigation.

## Repository

- **Source code:** https://github.com/Srujan3208/navioffline

## Getting started

1. Clone the repository.
2. Install dependencies using the package manager and manifest included in the project.
3. Configure only the map/location services documented by the codebase; keep private keys server-side where applicable.
4. Start the development server using the script in the project manifest.

## Reliability and safety

- Confirm map-data licensing and freshness.
- Clearly distinguish cached/offline map coverage from live network data.
- Do not present GPS or route results as guaranteed; users should follow local signs and official instructions.

## Author

[Srujan](https://github.com/Srujan3208)
