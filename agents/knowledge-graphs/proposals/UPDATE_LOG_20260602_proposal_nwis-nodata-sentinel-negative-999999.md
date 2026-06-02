# UPDATE_LOG: Proposal — NWIS uses -999999 as no-data sentinel

**Date**: 2026-06-02
**Author (agent)**: builder-agent
**Slug**: nwis-nodata-sentinel-negative-999999
**Proposed node type**: knowledge
**Target graph**: domain-knowledge

---

## Justification (the "why")

Catalog ingest must treat -999999 as missing data to avoid plotting and aggregating fake extreme values.

## Source context

data/snapshots/d3-usgs-nwis-suwannee-24h.json: variable.noDataValue=-999999.0; menu notes also warn value=-999999 means no data

## Proposed node

```json
{
  "id": "knowledge:domain:nwis-nodata-sentinel-negative-999999",
  "type": "concept",
  "data": {
    "title": "NWIS uses -999999 as no-data sentinel",
    "description": "Catalog ingest must treat -999999 as missing data to avoid plotting and aggregating fake extreme values.",
    "category": "domain-proposed",
    "path": "docs/domain/proposed/nwis-nodata-sentinel-negative-999999.md",
    "tags": [
      "domain",
      "proposed"
    ]
  },
  "relationships": {
    "parent": "knowledge:domain:root",
    "children": []
  }
}
```

## Reviewer notes

_(none)_
