# Domain Docs

This repo is single-context.

Before exploring substantial work, read:

- root `CONTEXT.md`;
- relevant ADRs under `docs/adr/`;
- `lead.md` and `architecture.md` for isomorph theory direction.

If an ADR does not exist for the area, proceed from `CONTEXT.md`, `lead.md`, and the current user request.

## Use The Glossary Vocabulary

When naming a domain concept in an issue, PRD, refactor proposal, hypothesis, test, or review note, use the vocabulary in `CONTEXT.md`.

If the concept is missing, do not silently invent a near-synonym. Either use the closest established term and call out the gap, or create a small follow-up for glossary clarification.

## ADR Conflicts

If a proposal contradicts an ADR, surface the conflict explicitly instead of silently overriding it.
