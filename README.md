# Iranian Media Database

A structured, source-aware catalogue of Iranian films and series for Tamasha Plus.

## Data principles
- Stable internal IDs; source IDs are stored separately.
- Movie/series metadata is kept separate from playback providers.
- A Farsi Hubs playback URL is attached only after a confident title/year match.
- Do not copy posters, biographies, or other copyrighted material unless its reuse is permitted.
- Unknown values are `null` or empty arrays; do not invent metadata.
- The catalogue is text-first: posters and backdrops are optional and are not required for records.
- Store Gregorian years in `year` for compatibility; also store Solar Hijri production/release years in the dedicated Persian-year fields.
- Keep production year separate from theatrical and online release years.
- Add director, writers and principal cast as text credits; normalize person profiles later when reliable person records are available.
- Every record carries a verification status and source URLs. User-submitted facts remain unverified until checked.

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
The initial database contains five movie records. The media schema now supports text credits, Persian-calendar production/release years, release dates, and explicit verification status. Poster and backdrop fields remain optional.
