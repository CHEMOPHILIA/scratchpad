# A state machine is more useful than a list of status labels

2026-11-30 · **Draft**

A final `DONE` label can hide steps that were skipped. Define permitted transitions so a record cannot jump from queued to approved without evidence.

```python
ALLOWED = {
    "QUEUED": {"RUNNING"},
    "RUNNING": {"FAILED", "NEEDS_REVIEW"},
    "NEEDS_REVIEW": {"APPROVED", "FAILED"},
    "FAILED": {"QUEUED"},
}

def allowed(before, after):
    return after in ALLOWED.get(before, set())
```

**Implemented idea:** Durable execution states, review gates, and limited explicit transition validation.

**Limit:** This toy state machine does not implement concurrent claims, authenticated approvals, or a complete production workflow.
