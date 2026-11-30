# When something happened is not when I first observed it

2026-11-30 · **Draft**

Repeated polling can record the same source change many times. Mixing source timestamps with observation timestamps also distorts chronological analysis. Keep event identity and observation time separate.

```python
def event_key(source, revision, kind):
    return (source, revision, kind)

def should_record(key, observed_keys):
    return key not in observed_keys
```

**Implemented idea:** Stable event keys, timestamp distinctions, and no-change/no-notification behavior in multi-app observation models.

**Limit:** An event count cannot by itself measure work duration, productivity, or causation.
