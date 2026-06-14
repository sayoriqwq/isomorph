@/Users/sayori/.codex/RTK.md

# AGENTS.md

## Required First Reads

Before doing theory, documentation, planning, issue, or migration work in this repository, read these files in order:

1. `/Users/sayori/.codex/RTK.md`
2. `CONTEXT.md`
3. `lead.md`
4. `architecture.md`

Read `implementation.md` when changing the baseline, migration path, or next work.

All shell commands MUST be prefixed with `rtk`.

## Repository Purpose

This repository is the new baseline for isomorph. It is a theory and harness workspace for one problem:

```text
Human and AI do not naturally share the same language.
isomorph builds a user-owned shared semantic framework between prompt and model behavior.
```

This repository is not an app, runtime exporter, workflow system, plugin system, ontology platform, or concrete project vocabulary catalog.

## Current Baseline

The v1 architecture is:

```text
semantic object kernel
  -> vocabulary layer
  -> skill layer
```

`vocabulary layer` is the shared language layer. Do not call the layer `term card`; a term card may be one object shape inside the layer, but it is not the layer.

For v1, the third layer is only `skill layer`. Do not expand it into source-map, semantic-frame, resolver, rule, script, AGENTS projection, CLI output, or a general projection framework.

## Working Rules

- Start from prompt semantic drift, not from existing directory names.
- Keep source semantics separate from agent-use surfaces.
- Skill material MUST derive from vocabulary semantics, not from plugin or export scaffolding.
- Concrete project vocabulary belongs to a user semantic framework, not to isomorph core.
- Old material under `/Users/sayori/Desktop/isomorph_old` is reference material only. It is not architecture authority.
- Prefer direct Chinese for theory documents unless a target surface requires English.
- Do not add broad placeholder layers such as `core` when a precise concept name exists.
- Do not preserve legacy taxonomy for compatibility. Git history and `isomorph_old` are the migration record.

## Agent skills

### Issue tracker

Issues and PRDs for this repo live in GitHub Issues for `sayoriqwq/isomorph`. See `docs/agents/issue-tracker.md`.

### Triage labels

This repo uses the default five-label triage vocabulary. See `docs/agents/triage-labels.md`.

### Domain docs

This repo is single-context: read root `CONTEXT.md` and relevant `docs/adr/` entries. See `docs/agents/domain.md`.
