# A watchdog should not report the same failure forever

2026-11-30 · **Draft**

Repeated checks can produce repeated alerts for one unchanged incident. Compare a stable incident key with the last observed state and notify on meaningful transitions instead.

```python
def alert_needed(event_key, current_state, previous):
    before = previous.get(event_key)
    return current_state == "FAILED" and before != "FAILED"
```

**Implemented idea:** Recurring checks, state-based follow-up logic, and duplicate-incident suppression.

**Limit:** The function decides whether to raise a candidate alert; it does not prove alert delivery, recovery, or real-time monitoring.
