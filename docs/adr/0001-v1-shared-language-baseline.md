# ADR-0001: v1 shared language baseline

## Status

Accepted.

## Context

The old isomorph repository contained valuable but heavy material around graph, source-map, semantic-frame, capability projection, contracts, and checks.

That material made the first landing path unclear. The current user pressure is simpler: human and AI are not using the same language, so isomorph must create a shared semantic framework that can affect agent behavior quickly.

## Decision

The new baseline uses three v1 layers:

```text
semantic object kernel
  -> vocabulary layer
  -> skill layer
```

The third layer is only `skill layer` for v1.

Graph, source-map, semantic-frame, resolver, generated files, CLI output, rule projection, script projection, and AGENTS projection are deferred future material.

## Consequences

The repo starts smaller than the old repository.

Future work must first prove vocabulary-to-skill behavior before restoring broader projection or tool-layer mechanisms.

Old material under `/Users/sayori/Desktop/isomorph_old` can be mined for useful language, but it is not architecture authority.
