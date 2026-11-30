# A completed run is not a completed task

2026-11-30 · **Draft**

A tool's successful return, a persisted artifact, and a confirmed business effect are different events. Compressing them into one `success` flag hides partial failures.

```python
def outcome(run_ok, artifact_readback, business_effect):
    if not run_ok:
        return "RUN_FAILED"
    if not artifact_readback:
        return "ARTIFACT_UNVERIFIED"
    if business_effect is None:
        return "EFFECT_UNKNOWN"
    return "EFFECT_CONFIRMED" if business_effect else "EFFECT_NOT_CONFIRMED"
```

**Implemented idea:** Separate execution, evidence, and outcome records, including read-back checks.

**Limit:** The snippet models decisions; it does not verify an external service on its own.
