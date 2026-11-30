# Record counts are not reconciled event counts

2026-11-30 · **Draft**

Multiple sources may record the same underlying event. Collecting more rows does not necessarily mean observing more events. Preserve each source ID and reconcile duplicates and unresolved links explicitly.

```python
def duplicate_ids(records):
    seen, duplicates = set(), set()
    for record in records:
        key = (record["source"], record["source_id"])
        if key in seen:
            duplicates.add(key)
        seen.add(key)
    return duplicates
```

**Implemented idea:** Source, transaction, planning, and audit layers with reconciliation and backup checks in a private data workflow.

**Limit:** This example detects duplicate IDs *within* a source. Cross-provider event matching requires additional evidence. No transactions or account data are included.
