# Project sketch: reviewing an agent's mistakes

2026-11-30 · **Draft / case study**

**Problem.** An assistant can repeat a mistake even after its correction is documented. Adding more instructions may not fix a failure to retrieve or apply existing instructions.

**What I built.** A review workflow connecting original evidence, the decision made at that time, a later outcome review, and a candidate reusable correction. Failed retrieval and missing rules are treated as different defects.

**Small sketch (illustrative):**

    incident -> original_decision -> later_review
    later_review -> correction_candidate
    candidate + evidence + applicability -> review_gate

**Status.** The data contracts and comparison gates were added and tested in limited scope. Improvement in real repeated tasks remains unmeasured.

**Lesson.** A correction is not effective merely because it was saved.
