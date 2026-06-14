# lead

This file is the highest-priority theory entry point for the new isomorph baseline.

isomorph starts from one problem:

```text
Human and AI do not naturally share the same language.
```

The user's prompt carries terms, relations, boundaries, examples, and intent from the user's own semantic system. The model receives those words through model priors, training language, current context, and old document pressure. The same word can therefore become a different meaning before the agent acts.

isomorph builds a shared semantic framework between the user and the agent. The framework is owned by the user, maintained as durable semantic material, and projected into agent behavior only after its meaning is stable enough to use.

## V1 Architecture

The v1 landing path is:

```text
semantic object kernel
  -> vocabulary layer
  -> skill layer
```

The `semantic object kernel` defines the smallest useful model for a stable semantic object.

The `vocabulary layer` is the shared language layer. It models high-drift terms, aliases, boundaries, relations, examples, cues, and checks. It is not a `term card`.

The `skill layer` is the first agent-use surface. It turns vocabulary semantics into agent trigger, boundary, workflow, and validation. A skill does not own source meaning.

## Why This Is The Baseline

The earlier repo contained useful material for graph, source-map, semantic-frame, capability projection, and checks. Those are future tool and projection concerns. They are not the fastest v1 landing path.

v1 should first prove this:

```text
shared semantic framework
  -> vocabulary object
  -> skill behavior
```

If a concept, file, layer, or mechanism does not help that path, keep it out of the baseline until the need is concrete.

## Non Goals

isomorph v1 is not:

- a runtime system;
- a CLI;
- a source-map implementation;
- a semantic-frame generator;
- a resolver system;
- a workflow engine;
- a plugin system;
- a complete ontology;
- a concrete project vocabulary catalog.

These may become future consumers or tool layers. They MUST NOT define v1 source semantics.

## Working Test

A reader should be able to answer:

```text
What language does the user and AI share here?
Where is that language maintained?
How does it change agent behavior?
```

The expected answer starts with `vocabulary layer` and `skill layer`, not with source-map or semantic-frame.
