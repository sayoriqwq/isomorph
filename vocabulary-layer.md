# vocabulary layer

The vocabulary layer is the shared language layer between user and agent.

It models the high-drift language that the user needs the agent to interpret consistently: terms, aliases, boundaries, cues, relations, examples, counterexamples, and checks.

## Layer Meaning

`vocabulary layer` is a layer.

`term card` is not the layer. A term card can be one object shape inside the layer, but the layer must also accept relation-heavy, example-heavy, cue-heavy, operation-heavy, or boundary-heavy cases.

## What Enters The Layer

A vocabulary object should enter the layer when misunderstanding is likely or repeated.

Good candidates:

- a term the agent repeatedly maps to the wrong common meaning;
- a phrase whose Chinese nuance is lost in model interpretation;
- a boundary between two similar concepts;
- a project term that should not become generic industry language;
- a trigger phrase that should activate a skill behavior;
- a relation that changes how an agent should judge a task.

Do not model every noun. The layer exists to reduce semantic drift, not to become a dictionary.

## Use By Agent

The agent uses this layer before action:

```text
prompt wording
  -> matched vocabulary semantics
  -> bounded interpretation
  -> skill behavior when applicable
```

The agent should prefer vocabulary semantics over model priors when a user prompt hits a known object, alias, boundary, or cue.

## Drift Check

Vocabulary-to-skill drift exists when a skill claim cannot be traced back to vocabulary semantics.

Examples:

- a skill trigger not justified by vocabulary cues;
- a hard boundary invented by the skill;
- a workflow step that changes the meaning of the vocabulary object;
- validation that checks runtime shape but not semantic invariance.

The fix is to update vocabulary source or adjust the skill projection. Do not let the skill become the source.
