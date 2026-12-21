# Iranian Media Database

A structured, source-aware catalogue of Iranian films and series for Tamasha Plus.

## Data principles
- Stable internal IDs; source IDs are stored separately.
- Movie/series metadata is kept separate from playback providers.
- A Farsi Hubs playback URL is attached only after a confident title/year match.
- Do not copy posters, biographies, or other copyrighted material unless its reuse is permitted.
- Unknown values are `null` or empty arrays; do not invent metadata.

## Repository layout
- `manifest.json`: database version and entry points.
- `movies/index.json`: movie catalogue index.
- `series/index.json`: series catalogue index.
- `people/index.json`: actors and crew index.
- `genres/index.json`: controlled genre list.
- `schemas/`: JSON data contracts.

## Raw JSON base URL
`https://raw.githubusercontent.com/zadheb11-glitch/Iranian-Media-Database/main/`

## Status
Initial structure only. No film records have been added or verified yet.
