# Retrieve the relevant source of truth, not the entire history

2026-11-30 · **Draft**

Reloading every historical note when resuming a long-running project is expensive and may let outdated decisions override the current request. Start with a small topic-to-source index, then expand only when evidence is needed.

```python
def locate(topic, current_index):
    ref = current_index.get(topic)
    return {"status": "FOUND", "ref": ref} if ref else {"status": "UNKNOWN"}
```

**Implemented idea:** Topic-specific entry points and context-recovery instructions were connected in the private project.

**Limit:** The snippet only chooses a pointer. It does not validate that a source is accessible, current, or successfully applied in a real session.
