# skill layer

The skill layer is the first v1 agent-use surface for isomorph.

It turns vocabulary semantics into agent behavior. For v1, this is the only third layer.

## Skill As Projection

A skill can express:

- capability;
- trigger;
- soft boundary;
- hard boundary;
- workflow;
- references;
- validation.

These sections are useful only when they preserve vocabulary semantics. They are not proof that every vocabulary object must have the same fields.

## V1 Boundary

For v1, do not expand the third layer into:

- source-map;
- semantic-frame;
- resolver;
- rule;
- script;
- AGENTS projection;
- generated files;
- CLI output;
- host-specific runtime package.

Those can be future projection surfaces or tool-layer consumers. They are not the v1 landing layer.

## Derivation Order

The correct order is:

```text
vocabulary semantics
  -> skill behavior
  -> target runtime shape
```

Do not start from plugin/export scaffolding and work backward into meaning.

## Validation

A valid skill projection should answer:

- Which vocabulary object or relation is this behavior based on?
- Which prompt cues activate it?
- Which meanings are excluded?
- Which boundaries are adaptive judgment?
- Which boundaries are hard constraints?
- How can a reviewer detect drift?

If those answers are missing, the skill may still be useful locally, but it is not yet a clean isomorph v1 projection.
