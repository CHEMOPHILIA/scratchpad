# Generate structured documents without pretending they are final

2026-11-30 · **Draft**

A document with repeated sections can be parsed into editable output, a review PDF, and structured evidence. The crucial distinction is between extracting fields and validating them against the original.

```python
def normalize_section(name, items):
    return {
        "section": name,
        "items": list(items),
        "status": "NEEDS_REVIEW",
    }
```

**Implemented idea:** A separate document-to-cue-sheet project with source detection, section extraction, multiple output formats, and source-change detection.

**Limit:** Complex layouts, late source revisions, and real-world operational use still require review. No third-party source documents or live equipment instructions are published here.
