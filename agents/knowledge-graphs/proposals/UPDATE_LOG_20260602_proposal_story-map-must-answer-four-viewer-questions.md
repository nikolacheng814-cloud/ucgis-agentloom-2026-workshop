# UPDATE_LOG: Proposal — Story map must answer four viewer questions

**Date**: 2026-06-02
**Author (agent)**: builder-agent
**Slug**: story-map-must-answer-four-viewer-questions
**Proposed node type**: knowledge
**Target graph**: domain-knowledge

---

## Justification (the "why")

Catalog UIs must answer where it comes from, what it is, how to reuse it, and what is on screen now so first-time viewers can orient without reading JSON paths.

## Source context

Workshop narrative polish: starter/streamflow-catalog/index.html + need for at-a-glance answers beyond 8-section structure

## Proposed node

```json
{
  "id": "knowledge:domain:story-map-must-answer-four-viewer-questions",
  "type": "concept",
  "data": {
    "title": "Story map must answer four viewer questions",
    "description": "Catalog UIs must answer where it comes from, what it is, how to reuse it, and what is on screen now so first-time viewers can orient without reading JSON paths.",
    "category": "domain-proposed",
    "path": "docs/domain/proposed/story-map-must-answer-four-viewer-questions.md",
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
