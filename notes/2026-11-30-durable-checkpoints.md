# Save a restart point before producing a final report

2026-11-30 · **Draft**

A long analysis should preserve intermediate checkpoints instead of relying on one final export. A public progress view should be separate from the private authoritative data.

```python
def progress_view(checkpoint):
    return {
        "completed": checkpoint["completed"],
        "total": checkpoint["total"],
        "digest": checkpoint["digest"],
    }
```

**Implemented idea:** Durable local checkpoints with a separate, sanitized progress mirror.

**Limit:** Counts and digests alone cannot prove that the underlying analysis is correct or complete. Raw material stays private.
