# Test invalid inputs, not just successful examples

2026-11-30 · **Draft**

A validator that only accepts the happy path may also accept silently corrupted inputs. Write explicit negative cases that a correct implementation must reject.

```python
def contract_ok(record):
    return (
        isinstance(record.get("revision"), str)
        and record.get("state") in {"READY", "BLOCKED"}
    )

assert contract_ok({"revision": "v1", "state": "READY"})
assert not contract_ok({"revision": None, "state": "READY"})
assert not contract_ok({"revision": "v1", "state": "DONE"})
```

**Implemented idea:** Regression cases for bad states, corrupted references, unsupported versions, tampering, and unsafe paths.

**Limit:** Passing continuous integration tests does not guarantee production behavior or user benefit.
