# When a write result is unknown, read before retrying

2026-11-30 · **Draft**

A lost network response does not mean the remote write failed. Blind retries can create duplicates. First compare the intended object, version, and content with the observed remote state.

```python
def next_step(readback_digest, expected_digest):
    if readback_digest == expected_digest:
        return "KEEP_EXISTING"
    if readback_digest is None:
        return "HOLD_AND_INVESTIGATE"
    return "CONFLICT_REVIEW"
```

**Implemented idea:** Stable task identifiers, attempt tracking, read-back verification, and duplicate suppression.

**Limit:** An empty read-back does not itself authorize a safe retry; a failed query may be indistinguishable from an absent object.
