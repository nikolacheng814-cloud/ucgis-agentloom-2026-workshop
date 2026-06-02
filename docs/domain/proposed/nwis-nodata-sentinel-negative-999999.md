# NWIS uses `-999999` as a no-data sentinel

## Source

- Snapshot: `data/snapshots/d3-usgs-nwis-suwannee-24h.json`
- Live pattern: `https://waterservices.usgs.gov/nwis/iv/?format=json&sites=...`

## Evidence in the snapshot

- The sentinel is declared in the variable metadata:
  - `value.timeSeries[0].variable.noDataValue` = `-999999.0`
- Measurements are emitted under:
  - `value.timeSeries[0].values[0].value[]` (each item has `value`, `qualifiers`, `dateTime`)

## Convention

- Treat any measurement whose numeric value equals the declared `noDataValue` (commonly `-999999`) as **missing**.
- Do not plot or aggregate sentinel values as real streamflow; they can appear as extreme outliers.

## Workshop note

- `docs/workshop/03-data-source-menu.md` explicitly warns: `value=-999999` means no data.