# Scratchpad

A public notebook of unfinished ideas, small experiments, and implementation lessons.

The point is to **leave traces, not ship polished products**. Each note makes one argument and may include a tiny code example. There is no publishing schedule, maintenance commitment, or promise of production readiness.

**Find topics:** AI agents, memory, long-context retrieval, provenance, workflow reliability, state machines, idempotency, checkpoints, media processing, data reconciliation.  
**AI reader guide:** [llms.txt](llms.txt) (optional, proposal-based index; not a search-ranking guarantee).  
**Language:** English by default, for discoverability.  
**Status:** Draft unless explicitly stated otherwise.  
**Code:** Short illustrative sketches distilled from larger private implementations, **not** copies of the production code.  
**Privacy:** No private datasets, credentials, personal records, third-party documents, or internal service configurations are published here.

## Notes

### Why this exists
- [Why publish unfinished drafts?](notes/2026-11-30-public-drafts.md)

### Context, memory, and discovery
- [Retrieve the relevant source of truth](notes/2026-11-30-context-routing.md)
- [Testing a memory benchmark is not testing memory](notes/2026-11-30-memory-evaluation-splits.md)
- [Correct a memory without rewriting the past](notes/2026-11-30-memory-corrections.md)
- [A knowledge graph is not usable memory](notes/2026-11-30-graph-is-not-memory.md)
- [A new discovery is not always notification-worthy](notes/2026-11-30-radar-utility-filter.md)

### Execution, evidence, and control
- [Saved, verified, and useful are different claims](notes/2026-11-30-saved-verified-useful.md)
- [A completed run is not a completed task](notes/2026-11-30-separate-object-and-run-state.md)
- [Read before retrying an uncertain write](notes/2026-11-30-unknown-write-retry.md)
- [Provenance is more than a link](notes/2026-11-30-provenance-minimum.md)
- [Identify jobs by input, goal, and version](notes/2026-11-30-content-addressed-jobs.md)
- [Structural checks are not human approval](notes/2026-11-30-review-gate.md)
- [A state machine is more than labels](notes/2026-11-30-explicit-state-transitions.md)
- [Test invalid inputs too](notes/2026-11-30-negative-tests.md)
- [Reading an instruction does not grant authority](notes/2026-11-30-authority-as-data.md)
- [Reuse standards without claiming full conformance](notes/2026-11-30-versioned-standards.md)
- [Rules need scope and conflict resolution](notes/2026-11-30-rule-priority-model.md)

### Pipelines, resilience, and observations
- [Resumable long audio processing](notes/2026-11-30-resumable-audio.md)
- [Structured document generation with review gates](notes/2026-11-30-document-to-cuesheet.md)
- [Reconciliation needs source identities](notes/2026-11-30-reconciliation.md)
- [Deduplicate watchdog alerts](notes/2026-11-30-watchdog-de-dup.md)
- [Preserve durable checkpoints](notes/2026-11-30-durable-checkpoints.md)
- [Separate event time from observation time](notes/2026-11-30-event-key-observation.md)
- [Keep the last-known-good backup](notes/2026-11-30-last-good-backup.md)
- [Treat automated alerts as candidates](notes/2026-11-30-alerts-are-candidates.md)

### Project sketches (specific examples)
- [Personal multi-app operating layer](cases/2026-11-30-life-os-integration.md)
- [Reviewing an agent's mistakes](cases/2026-11-30-dreaming-loop.md)
- [Synthetic session graph retrieval experiment](cases/2026-11-30-session-graph-experiment.md)
- [Private finance reconciliation](cases/2026-11-30-private-finance-reconciliation.md)
- [Resumable local media factory](cases/2026-11-30-local-media-factory.md)
- [Reviewable cue sheets from recurring documents](cases/2026-11-30-weekly-document-cuesheets.md)
- [An information radar with a HOLD state](cases/2026-11-30-pioneer-radar.md)

These are dated snapshots of thinking. Some describe tested internal mechanisms; others describe narrow abstractions or open questions. Each note identifies its own limits.
