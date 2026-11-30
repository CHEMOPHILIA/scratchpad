# Saved, verified, and useful are different claims

2026-11-30 · **Draft**

Saving an output does not establish that the task was done correctly or that anyone benefited. **Persistence, verification, and utility require separate evidence.**

Illustrative Python:

```python
def report(saved: bool, checked: bool, useful: bool | None) -> str:
    if not saved:
        return "not_saved"
    if not checked:
        return "saved_unverified"
    if useful is None:
        return "verified_utility_unknown"
    return "useful" if useful else "verified_not_useful"
```

**Limit:** This does not define the verification test or a measurement of utility. It is a conceptual sketch, not a production validator.
