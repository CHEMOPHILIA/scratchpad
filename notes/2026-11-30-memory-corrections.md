# Correct a memory without rewriting the past

2026-11-30 · **Draft**

When a previous decision turns out to be wrong, keep what was believed at the time and append the later assessment. Replacing the original destroys the evidence needed to understand the mistake.

```python
def append_review(history, old_id, finding):
    return [*history, {
        "kind": "review",
        "reviews": old_id,
        "finding": finding,
    }]
```

**Implemented idea:** Separate at-the-time decisions, later reviews, and reusable memory; model supersession as a relation rather than silent deletion.

**Limit:** Keeping an audit trail does not establish that the corrected memory will be retrieved or help future work.
