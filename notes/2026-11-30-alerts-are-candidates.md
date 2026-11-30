# An automated alert is a candidate, not a recommendation

2026-11-30 · **Draft**

Search notifications and authorized APIs can surface possible matches. They do not confirm condition, authenticity, cost, or transaction eligibility. Do not promote matches to buying decisions without separate checks.

```python
def classify(item):
    if not item.get("source_verified"):
        return "UNVERIFIED_SOURCE"
    if not item.get("conditions_checked"):
        return "CANDIDATE_ONLY"
    return "READY_FOR_HUMAN_REVIEW"
```

**Implemented idea:** A candidate-ingestion pipeline with basic parsing, duplicate handling, and guarded output.

**Limit:** No claim of live monitoring or fresh inventory follows from the parser. The original monitoring activity was subsequently stopped by user instruction.
