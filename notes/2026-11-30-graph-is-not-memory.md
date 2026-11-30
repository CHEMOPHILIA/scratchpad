# A knowledge graph is not the same as usable memory

2026-11-30 · **Draft**

Representing entities and relations creates material for retrieval; it does not show that an agent can find the right context and use it correctly at the right time.

```python
edges = [("decision-1", "supported_by", "evidence-1")]

def neighbors(subject, relation):
    return [
        dst for src, rel, dst in edges
        if src == subject and rel == relation
    ]
```

**Implemented idea:** Explicit provenance relations and a limited synthetic lookup test.

**Limit:** A synthetic connectivity check does not demonstrate ingestion of real conversation history, automatic context injection, or improved memory accuracy.
