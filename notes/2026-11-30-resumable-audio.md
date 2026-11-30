# Long-running transcription should be resumable

2026-11-30 · **Draft**

Processing a long recording as one opaque operation risks restarting from zero after an interruption. Freeze the input version, identify chunks, verify completed results, then run only missing chunks.

```python
def missing_chunks(planned, verified):
    return [chunk for chunk in planned if chunk not in verified]
```

Here `planned` contains chunk IDs for a fixed input revision; `verified` contains IDs whose outputs were checked.

**Implemented idea:** Chunk checkpoints, environment reuse/recovery, and a delivery outbox for a local audio-processing workflow.

**Limit:** This illustration is not a speech recognizer. It does not demonstrate transcription accuracy or successful remote delivery.
