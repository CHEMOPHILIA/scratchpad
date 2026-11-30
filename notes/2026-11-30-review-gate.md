# Passing a structural check is not human approval

2026-11-30 · **Draft**

A system can extract rows, fields, and sections automatically without knowing whether the output is correct for the real-world situation. Structural checks should not silently promote a draft to an approved deliverable.

```python
def release_state(structure_ok, semantic_reviewed):
    if not structure_ok:
        return "BLOCKED"
    if not semantic_reviewed:
        return "NEEDS_REVIEW"
    return "REVIEWED"
```

**Implemented idea:** A separate quality module and a review-required output state.

**Limit:** `REVIEWED` is a conceptual status. This snippet does not authenticate the reviewer or authorize external delivery.
