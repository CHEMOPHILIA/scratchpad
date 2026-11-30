# Provenance is a relationship, not just a link

2026-11-30 · **Draft**

A URL alone does not say which revision was read, what activity used it, or which artifact was produced. Keep the source entity, execution activity, and resulting entity distinct.

```python
receipt = {
    "entity": {"id": "sample-input", "revision": "v2"},
    "activity": {"id": "sample-run", "used": "sample-input"},
    "result": {"id": "sample-output", "generated_by": "sample-run"},
}
```

**Implemented idea:** Versioned evidence and execution receipts using a subset of W3C PROV concepts.

**Limit:** Recording a provenance relation does not prove that the input is truthful or the agent trustworthy.
