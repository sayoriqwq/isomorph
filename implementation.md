# implementation

This file defines the current migration path for the new isomorph baseline.

## Baseline Goal

Land the smallest structure that proves:

```text
shared semantic framework
  -> vocabulary layer
  -> skill
```

The implementation is documentation-first. It does not build a runtime, CLI, parser, exporter, or generated skill package.

## Current Order

1. Set up agent workflow harness.
2. Keep the v1 PRD in the repo.
3. Define `semantic object kernel`.
4. Define `vocabulary layer`.
5. Define `skill layer`.
6. Use `density` as a provisional pressure case.
7. Add checks only after vocabulary-to-skill drift becomes concrete.

## Harness

`AGENTS.md` and `docs/agents/` define how agent workflows use GitHub Issues, triage labels, and domain docs.

Future `to-prd`, `to-issues`, `triage`, and architecture work should rely on this harness instead of ad hoc setup.

## Migration Rule

Do not copy the old directory tree from `isomorph_old`.

Bring forward only material that serves the v1 path. Old graph, source-map, semantic-frame, capability, contract, and check material can be reintroduced later as consumers or tool support.

## Acceptance

The baseline is acceptable when:

- the repo has a working agent harness;
- `lead.md` and `architecture.md` agree on the three v1 layers;
- `vocabulary layer` is clearly a layer, not a term card;
- `skill layer` is the only third layer;
- `density` is available as a provisional example of vocabulary semantics becoming agent behavior;
- no file makes source-map, semantic-frame, resolver, or CLI output the v1 source of truth.

## Next Work

The next useful work is to express `density` as a small provisional source example:

```text
semantic object: density
vocabulary object: controlled high-density Chinese
skill projection: density skill behavior
```

That work must preserve dependency direction. isomorph theory owns the model; `density` can be corrected when the model improves. The current `density` skill should not become the specification source.

Only after that direction is stable should the repo add verifier language or tool-layer projection machinery.
