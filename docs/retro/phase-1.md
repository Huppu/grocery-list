# Phase 1 Retrospective

A running log of observations, lessons, and follow-up candidates from Phase 1.
Newest entries first.

## Session observations

### 2026-07-27

- **AI review is skippable, not enforced.** A docs PR (ADRs 0001–0002) was
  merged before the AI code review ran. No harm this time — docs-only and
  already hand-reviewed — but it shows the review step depends on memory, not on
  any blocking check.
- **Candidate: make PR review a required check in a later phase.** GitHub can
  require an approving review to block merge, the way the `test` check already
  does. Complication on a solo repo: you generally can't approve your own PR, so
  the open question is how the AI review gets recorded as the approval. Revisit
  at a phase boundary.
