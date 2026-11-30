# A newly found item is not necessarily worth notifying about

2026-11-30 · **Draft**

A monitor can discover many items while offering little value. Before sending a notification, distinguish novelty, source verification, and whether the information can change a decision.

```python
def notify(is_new, evidence_ok, changes_decision):
    return bool(is_new and evidence_ok and changes_decision)
```

**Implemented idea:** Novelty and utility filters, with correction and review criteria, were incorporated into recurring information-discovery workflows.

**Limit:** This is a compact decision sketch, not a measured improvement in real-world notification quality.
