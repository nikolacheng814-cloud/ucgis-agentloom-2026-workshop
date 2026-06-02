# Quickstart places: `observed_at` is ISO 8601 with timezone offset

## Source

- `data/workshop/quickstart-places.geojson`

## Field

- GeoJSON Feature `properties.observed_at`
- Stored as an **ISO 8601 datetime string** that includes a **timezone offset**.
  - Example: `2026-05-15T12:00:00+00:00`

## Notes / contrast

- This teaching sample intentionally uses a human-readable ISO 8601 string.
- Other workshop sources (e.g., D1 USGS earthquakes) may represent time as **epoch milliseconds**; do not assume timestamps are always ISO strings across sources.