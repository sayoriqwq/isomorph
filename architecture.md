# architecture

This file explains how the v1 lead becomes a small maintainable document system.

The architecture is:

```text
semantic object kernel
  -> vocabulary layer
  -> skill layer
```

## Semantic Object Kernel

See `semantic-object-kernel.md`.

The kernel defines what can be treated as a stable semantic object inside a shared semantic framework. It keeps the model open enough for many cases while still requiring identity, scope, facets, relations, source basis, and validation basis.

The kernel is not a primitive catalog. It does not list all possible domain terms.

## Vocabulary Layer

See `vocabulary-layer.md`.

The vocabulary layer is the user's shared language with the agent. It captures high-drift terms, aliases, boundaries, cues, examples, relations, and checks.

The vocabulary layer is not a `term card`. A term card is at most one possible object shape inside the layer.

## Skill Layer

See `skill-layer.md`.

The skill layer is the only v1 third layer. It projects vocabulary semantics into agent behavior: trigger, boundary, workflow, and validation.

For v1, do not generalize this layer into source-map, semantic-frame, resolver, rule, script, AGENTS projection, generated files, or CLI output.

## Source And Projection

Vocabulary semantics are source material.

Skills are projection surfaces.

If a skill says something that cannot be traced back to vocabulary semantics, that is drift. Fix the vocabulary source or fix the skill projection. Do not make the skill the source of truth.

## Current Documents

- `lead.md`: highest-priority baseline direction.
- `CONTEXT.md`: domain glossary for agent workflows.
- `implementation.md`: migration and next-work order.
- `semantic-object-kernel.md`: minimal semantic object model.
- `vocabulary-layer.md`: shared language layer.
- `skill-layer.md`: skill as the first v1 agent-use surface.
- `examples/density.md`: provisional pressure case for vocabulary-to-skill behavior.
- `prd/isomorph-v1-shared-language.md`: product requirement behind this baseline.
- `docs/agents/`: setup for agent workflows and issue tracker behavior.

## Deferred Material

The old mature chain remains useful future language:

```text
prompt -> semantic capture -> typed relation graph -> semantic-frame -> thinking
```

It should return only when v1 needs tool support for inspect, check, or projection. It is not the baseline architecture.
