# Architecture Decision Records (ADRs)

An **ADR** captures a single significant architectural or technical decision:
the context that forced a choice, the decision itself, and the consequences we
accept as a result. They give future readers (including us) the *why* behind a
choice that the code alone can't explain.

We use the [Michael Nygard template](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
(Title, Status, Context, Decision, Consequences).

## Numbering convention

- ADRs are numbered sequentially with a zero-padded four-digit prefix:
  `0001`, `0002`, `0003`, …
- Filename format: `NNNN-short-kebab-case-title.md`
  (e.g. `0001-python-over-nodejs.md`).
- Numbers are never reused. A superseded decision keeps its number and its file;
  its **Status** is updated to point at the ADR that replaces it.
