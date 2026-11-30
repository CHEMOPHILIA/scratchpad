# Reuse standards without claiming full conformance

2026-11-30 · **Draft**

It is often cheaper and safer to reuse established modeling and interchange conventions than invent a new language for every workflow. But implementing a small subset is not a certification of the entire standard.

```python
profile = {
    "model": "typed-resources-v1",
    "provenance": "entity/activity/agent subset",
    "schema_check": True,
    "external_conformance_certified": False,
}
```

**Implemented idea:** Versioned mappings and limited checks for provenance, events, state, authorization, and preservation formats.

**Limit:** Structural format tests do not establish real-world correctness, interoperability across all vendors, or full standards compliance.
