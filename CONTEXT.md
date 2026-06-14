# CONTEXT

This repository is the single-context baseline for isomorph v1.

isomorph exists because user prompt language and model interpretation are not naturally aligned. The product goal is to create a user-owned shared semantic framework that stabilizes high-drift terms, relations, boundaries, cues, examples, and checks before they become agent behavior.

## Domain Language

- `isomorph`: the theory and mechanism for stabilizing prompt semantics between user and agent.
- `shared semantic framework`: the user-owned semantic system that both user and agent can point to.
- `semantic object kernel`: the minimal model for a stable semantic object. It defines identity, scope, facets, relations, source basis, and validation basis without becoming a rigid ontology.
- `vocabulary layer`: the shared language layer. It models high-drift terms, aliases, boundaries, cues, relations, examples, and checks. It is not a `term card`.
- `skill layer`: the first v1 agent-use surface. It turns vocabulary semantics into trigger, boundary, workflow, and validation for agent behavior.
- `semantic basis`: the source vocabulary semantics that justify a skill claim.
- `drift`: the gap between user meaning and agent interpretation, or between vocabulary source and generated skill behavior.
- `density`: an initial reference pressure case for vocabulary semantics becoming a working skill. It can be revised by isomorph theory and does not define isomorph.

## Current Decision

The v1 architecture is:

```text
semantic object kernel
  -> vocabulary layer
  -> skill layer
```

The old mature-chain language remains future material:

```text
prompt -> semantic capture -> typed relation graph -> semantic-frame -> thinking
```

Do not make that mature chain the v1 landing path. v1 lands when a vocabulary object can project into a skill and change agent behavior without the skill becoming source truth.

## Avoided Language

- Do not call the second layer `term card`.
- Do not treat `language/primitive` as a catalog of all domain terms.
- Do not use broad structure names such as `core` when the current concept is `semantic object kernel`, `vocabulary layer`, or `skill layer`.
- Do not treat source-map, semantic-frame, resolver, CLI output, generated files, Codex skills, plugins, or AGENTS snippets as source semantics.

## How To Work Here

Use `lead.md` as the highest theory entry point. Use `architecture.md` for layer position. Use `implementation.md` for migration order. Use ADRs in `docs/adr/` when a decision changes baseline direction.

When writing issues or PRDs, use this glossary vocabulary instead of synonyms that blur the layer model.
