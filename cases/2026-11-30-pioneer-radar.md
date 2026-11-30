# Project sketch: an information radar with an explicit HOLD state

2026-11-30 · **Draft / case study**

**Problem.** Recurring technology searches produce many interesting candidates, but most are not yet actionable. Reporting every discovery spends attention without necessarily improving a decision.

**What I built.** A recurring observation and review workflow that compares candidate claims with existing methods, checks constraints, and records why a candidate is held or rejected. A changed index is not automatically a useful discovery.

**Small sketch (illustrative):**

    for candidate in findings:
        if not source_checked(candidate):
            hold(candidate, "evidence_missing")
        elif not incremental_value_shown(candidate):
            hold(candidate, "benefit_unmeasured")
        else:
            queue_for_review(candidate)

**Status.** The observation and decision-recording workflows exist, but current source coverage and real user benefit can remain unknown.

**Lesson.** An explicit HOLD can be a better outcome than a premature recommendation.
