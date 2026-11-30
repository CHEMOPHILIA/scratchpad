# Scratchpad

A public, English-language notebook about AI agent reliability, context engineering, AI memory evaluation, workflow automation, data provenance, fault-tolerant jobs, and small Python experiments.

The point is to **leave traces, not ship polished products**. Each note makes one argument and may include a tiny code example. There is no publishing schedule, maintenance commitment, or promise of production readiness.

These drafts address practical questions: How can an AI agent recover the right context, avoid duplicate writes, review errors, and resume long-running tasks? What does a successful automated run actually prove?

**AI reader guide:** [llms.txt](llms.txt) (optional, proposal-based index; not a search-ranking guarantee).  
**Language:** English by default, for discoverability.  
**Status:** Draft unless explicitly stated otherwise.  
**Code:** Short illustrative sketches distilled from larger private implementations, **not** copies of the production code.  
**Privacy:** No private datasets, credentials, personal records, third-party documents, or internal service configurations are published here.

## Notes

### Why this exists
- [Why publish unfinished drafts?](notes/2026-11-30-public-drafts.md) — Why an unfinished public note can be useful without promising a finished product.

### Context, memory, and discovery
- [Retrieve the relevant source of truth](notes/2026-11-30-context-routing.md) — Recover the current source of truth instead of reloading every historical conversation.
- [Testing a memory benchmark is not testing memory](notes/2026-11-30-memory-evaluation-splits.md) — Separate benchmark adapter tests, held-out evaluation, and actual AI memory performance.
- [Correct a memory without rewriting the past](notes/2026-11-30-memory-corrections.md) — Append evidence-based corrections while preserving decisions made at the time.
- [A knowledge graph is not usable memory](notes/2026-11-30-graph-is-not-memory.md) — Distinguish linked knowledge records from reliable retrieval and context use.
- [A new discovery is not always notification-worthy](notes/2026-11-30-radar-utility-filter.md) — Filter technology discoveries by evidence and incremental decision value.

### Execution, evidence, and control
- [Saved, verified, and useful are different claims](notes/2026-11-30-saved-verified-useful.md) — Keep persistence, independent verification, and real-world utility separate.
- [A completed run is not a completed task](notes/2026-11-30-separate-object-and-run-state.md) — Model tool execution, artifact read-back, and business outcome independently.
- [Read before retrying an uncertain write](notes/2026-11-30-unknown-write-retry.md) — Avoid duplicate writes when a remote API response is missing or ambiguous.
- [Provenance is more than a link](notes/2026-11-30-provenance-minimum.md) — Record entities, activities, revisions, and resulting artifacts using provenance concepts.
- [Identify jobs by input, goal, and version](notes/2026-11-30-content-addressed-jobs.md) — Deduplicate local jobs using input digests, transformation goals, and versions.
- [Structural checks are not human approval](notes/2026-11-30-review-gate.md) — Prevent structurally valid outputs from being mistaken for human-approved results.
- [A state machine is more than labels](notes/2026-11-30-explicit-state-transitions.md) — Specify permitted workflow transitions rather than trusting a generic DONE flag.
- [Test invalid inputs too](notes/2026-11-30-negative-tests.md) — Use rejected inputs and regression tests to catch unsafe acceptance paths.
- [Reading an instruction does not grant authority](notes/2026-11-30-authority-as-data.md) — Keep external instructions separate from authenticated permissions and user approval.
- [Reuse standards without claiming full conformance](notes/2026-11-30-versioned-standards.md) — Reuse established formats without overstating formal standards conformance.
- [Rules need scope and conflict resolution](notes/2026-11-30-rule-priority-model.md) — Represent rule scope, applicability conditions, priorities, and unresolved conflicts.

### Pipelines, resilience, and observations
- [Resumable long audio processing](notes/2026-11-30-resumable-audio.md) — Process large audio recordings through verified chunks and restart checkpoints.
- [Structured document generation with review gates](notes/2026-11-30-document-to-cuesheet.md) — Generate structured documents with mandatory review before real-world use.
- [Reconciliation needs source identities](notes/2026-11-30-reconciliation.md) — Reconcile records across sources without equating row counts to unique events.
- [Deduplicate watchdog alerts](notes/2026-11-30-watchdog-de-dup.md) — Suppress repeated alerts for the same unchanged monitoring incident.
- [Preserve durable checkpoints](notes/2026-11-30-durable-checkpoints.md) — Keep private authoritative checkpoints separate from public progress summaries.
- [Separate event time from observation time](notes/2026-11-30-event-key-observation.md) — Distinguish source event times, observation times, and stable event identities.
- [Keep the last-known-good backup](notes/2026-11-30-last-good-backup.md) — Retain the last verified backup until a new candidate can be restored.
- [Treat automated alerts as candidates](notes/2026-11-30-alerts-are-candidates.md) — Treat marketplace and API matches as unverified candidates, not recommendations.

### Project sketches (specific examples)
- [Personal multi-app operating layer](cases/2026-11-30-life-os-integration.md) — Case study: coordinate AI agents, tasks, and files using a minimal source-of-truth router.
- [Reviewing an agent's mistakes](cases/2026-11-30-dreaming-loop.md) — Case study: use an evidence-backed feedback loop to review recurring agent errors.
- [Synthetic session graph retrieval experiment](cases/2026-11-30-session-graph-experiment.md) — Case study: test synthetic conversation retrieval without claiming real memory gains.
- [Private finance reconciliation](cases/2026-11-30-private-finance-reconciliation.md) — Case study: private transaction reconciliation with separate evidence and recovery states.
- [Resumable local media factory](cases/2026-11-30-local-media-factory.md) — Case study: durable local processing, resumable audio, and explicit review gates.
- [Reviewable cue sheets from recurring documents](cases/2026-11-30-weekly-document-cuesheets.md) — Case study: turn recurring documents into reviewable structured outputs.
- [An information radar with a HOLD state](cases/2026-11-30-pioneer-radar.md) — Case study: evaluate emerging AI tools while retaining an explicit HOLD state.

These are dated snapshots of thinking. Some describe tested internal mechanisms; others describe narrow abstractions or open questions. Each note identifies its own limits.
