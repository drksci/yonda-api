# yonda-api

> Firebase Cloud Functions and AI Narrative Synthesis Backend for Yonda (`yonda.wiki` / `yonda.fm`).

<p align="center">
  <a href="https://drksci.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://drksci.com/badge/by-drksci-dark.svg"><img src="https://drksci.com/badge/by-drksci.svg" alt="by drksci" height="20"></picture></a>
</p>

## Overview

`yonda-api` provides backend microservices for geospatial bounding box calculations, geohash cluster generation, automated OpenStreetMap scraping, and real-time AI narrative synthesis with RadioLab-style soundscape formatting.

## Endpoints

- `GET /pois` — Queries points of interest by latitude/longitude bounding box with geohash indexing.
- `POST /synthesize` — Synthesizes narrative payloads with speed-adjusted scripts and audio engine routing.
- `GET /health` — Health check endpoint.

## Local Development

```bash
# Install dependencies
npm install

# Build TypeScript
npm run build

# Start Firebase Emulators
npm run serve
```

## Deploying to Firebase

```bash
firebase deploy --only functions
```

## Support

Yonda tells drivers the stories of the road they are on. The goal is the first full drive with stories read aloud along the way, and every story read by a neural voice costs a little. Shout a beer and it becomes a story about somewhere.

<p><a href="https://ko-fi.com/Z6F22BJVPR"><picture><source media="(prefers-color-scheme: dark)" srcset="https://drksci.com/badge/shout-a-beer-dark.svg"><img src="https://drksci.com/badge/shout-a-beer.svg" alt="Shout a beer on Ko-fi" height="20"></picture></a></p>
