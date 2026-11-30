# Rules need explicit scope and conflict resolution

2026-11-30 · **Draft**

Two individually reasonable rules can conflict when applied to the same object. Make applicability conditions, priorities, and exceptions explicit before using them to drive a decision.

```python
def applicable(rule, context):
    return all(context.get(k) == v for k, v in rule["when"].items())

def select_rule(rules, context):
    matches = [r for r in rules if applicable(r, context)]
    return max(matches, key=lambda r: r["priority"]) if matches else None
```

**Implemented idea:** Conditional constraints, authority boundaries, and decision receipts in domain-specific models.

**Limit:** This sketch does not resolve equal-priority conflicts or implement a general legal or policy reasoning engine.
