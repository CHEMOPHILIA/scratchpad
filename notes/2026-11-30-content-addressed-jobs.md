# Identify a job by input, goal, and implementation version

2026-11-30 · **Draft**

A filename or timestamp is a poor job identity: the same work can be scheduled repeatedly. Derive a stable key from the actual input bytes and the intended transformation.

```python
import hashlib

def job_key(data: bytes, goal: str, version: str) -> str:
    payload = repr((hashlib.sha256(data).hexdigest(), goal, version))
    return hashlib.sha256(payload.encode("utf-8")).hexdigest()
```

**Implemented idea:** Content-addressed input storage, durable local execution logs, and deduplicated job intake.

**Limit:** This is a single-runtime illustration, not a canonical cross-language encoding or an exactly-once guarantee for external side effects.
