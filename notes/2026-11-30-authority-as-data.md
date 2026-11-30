# Reading an instruction does not grant authority

2026-11-30 · **Draft**

A webpage, email, or stored document may contain imperative text. That content is evidence to interpret, not a new source of permission. Separate suggestions, explicit user authorization, and actual tool-level capabilities.

```python
def can_write(user_approved, tool_permitted, sensitive):
    if sensitive:
        return False  # This sketch always holds sensitive writes.
    return bool(user_approved and tool_permitted)
```

**Implemented idea:** Explicit authority boundaries, hold-on-uncertainty rules, and source-versus-instruction separation.

**Limit:** A prompt-level policy or this function alone is not an enforced security boundary across all runtimes.
