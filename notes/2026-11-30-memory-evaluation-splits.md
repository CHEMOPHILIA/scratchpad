# Testing a memory benchmark is not testing memory itself

2026-11-30 · **Draft**

Passing a benchmark parser or scoring tool does not show that an AI system remembers more accurately. Dataset revisions, answer leakage, evaluation protocol, and held-out cases must be controlled separately.

```python
def comparable(a, b):
    keys = ("dataset_hash", "split", "reader", "judge", "budget")
    return all(a.get(key) == b.get(key) for key in keys)
```

**Implemented idea:** Offline benchmark format adapters, scoring, comparison checks, and synthetic regression cases.

**Limit:** No claim of real-world memory improvement follows from these checks. A matched baseline/variant test and independent held-out evaluation are still needed.
