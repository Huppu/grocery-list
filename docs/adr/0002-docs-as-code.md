# 2. Docs-as-code: Markdown in the repo, PR-reviewed

## Status

Accepted.

## Context

We need a home for project documentation, starting with the Architecture
Decision Records introduced in [ADR 0001](0001-python-over-nodejs.md). The
question is *where* docs live and *how* they're reviewed and kept current.

Options weighed:

- **Hosted wiki (Confluence or an OSS equivalent)** — rejected. Hosting and
  upkeep overhead is disproportionate for a solo project, with real yak-shave
  risk. Self-hosted Confluence Server is discontinued, so that path is a dead
  end anyway.
- **GitHub Wiki** — rejected. It's a separate repo that sits outside the normal
  PR and CI loop, so it isn't reviewed alongside the code it describes and
  drifts out of sync over time.
- **Markdown in the repo** — chosen. No extra tooling to run, docs are reviewed
  in the same PR as the code they relate to, and they can't silently drift from
  the codebase because they travel with it under version control.

## Decision

Adopt **docs-as-code**: project documentation lives as Markdown files in this
repository, version-controlled and reviewed through pull requests, starting with
the ADRs under `docs/adr/`.

## Consequences

- Documentation is version-controlled and reviewed like code — changes land via
  PR, with history and blame alongside the source.
- Docs stay close to the code they describe and can't drift unnoticed, since a
  change and its documentation move through the same review.
- Nothing renders the Markdown into a documentation site yet; readers consume it
  as raw Markdown (in the repo or via GitHub's viewer).
- `ruff` and CI don't lint Markdown, so **PR review is the only quality gate**
  for docs — no automated check catches broken links, formatting, or staleness.
- Rendering the docs into a site (e.g. MkDocs) is deferred to a later story.
