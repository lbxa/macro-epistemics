# Show the authors in the ICML working draft

- **Date:** 2026-12-05
- **Status:** Accepted
- **Deciders:** Lucas Barbosa
- **Area:** report

## Context

The [initial ICML build](use-icml-template-for-working-manuscript.md) used the
template's review mode, which hid the byline in the working PDF. Lucas
flagged the missing authors.

## Decision

Keep the ICML template and show the authors and affiliations in the working
build. Use the template's `accepted` option to render the byline and keep
the local working-draft notice in place of the proceedings notice.

## Consequences

The working PDF shows the authors in its title block and metadata.
The [template guide](../../report/.AGENTS.md) describes how to switch back
to review mode for a future double-blind submission.
