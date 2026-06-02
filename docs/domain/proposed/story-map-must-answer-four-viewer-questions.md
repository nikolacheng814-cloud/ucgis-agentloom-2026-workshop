# Story map must answer four viewer questions

## Why this exists

The 8-section catalog structure is a useful checklist, but first-time viewers still need
plain-language orientation without reading JSON paths or code.

## The four questions (plain language)

1. **Where is this data from?** (organization + source system)
2. **What is it?** (what the measurements represent)
3. **How can I reuse it?** (common downstream uses, limits, and how to swap parameters)
4. **What is on screen right now?** (how many sites/points, time window, filters applied)

## Evidence / context

- In the workshop streamflow catalog (`starter/streamflow-catalog/index.html`), the map and sidebar
  benefit from an “At a glance” panel that answers these questions using the currently loaded
  snapshot (e.g., site count, parameter code, and time range).