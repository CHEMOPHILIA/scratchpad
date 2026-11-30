# Project sketch: a personal multi-app operating layer

2026-11-30 · **Draft / case study**

**Problem.** Notes, tasks, files, and scheduled agents lived in separate systems. Reopening a project could confuse a historical record with current operating state.

**What I built.** A lightweight entry-point router and shared records for resources, evidence, runs, and changes. Each system keeps ownership of its own data; the router points to the relevant current source instead of cloning everything.

**Small sketch (illustrative, not production code):**

    source = index.get(task.domain)
    evidence = source.read_current() if source else None
    decision = "REVIEW" if evidence is None else "CHECK_ORIGINAL"

**Status.** The routing and contract code have been implemented and tested in defined paths. Automatic recovery across every chat and app is not established.

**Lesson.** Integration can begin with better pointers, not a new central database.
