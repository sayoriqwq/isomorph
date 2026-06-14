# PRD: isomorph v1 shared language

## Problem Statement

人和 AI 不是在用同一种语言交流。

用户在 prompt 里说出的词、关系、边界和意图，进入模型后会被模型用自己的语料先验、英文语义、当前上下文和旧文档压力重新解释。结果是：用户以为自己已经说清楚了，agent 仍然会把同一个词理解成别的意思，或者在不同轮次使用不同含义。

isomorph v1 要解决的不是“把文档写得更漂亮”，也不是建立一个完整 ontology。它要建立用户和 agent 之间的 shared semantic framework：一套用户拥有、agent 可回指、可扩展、可投影到 agent behavior 的共享语言。

旧仓库已经有 graph、source-map、semantic-frame、capability、contract、check 等材料，但这些材料容易把 v1 推向过重的机制。现在需要回到第一性问题：先让用户维护的 shared language 能影响 agent 行为，再谈复杂投影和工具链。

## Solution

v1 采用三层架构：

```text
semantic object kernel
  -> vocabulary layer
  -> skill layer
```

第一层是 `semantic object kernel`。它不列满所有术语，也不规定固定 term card 字段。它只定义一个可扩展语义对象最小需要承担的责任：稳定身份、语义边界、可扩展 facets、typed relations、source basis 和 validation basis。它回答“什么东西可以成为 shared semantic framework 里的稳定对象”。

第二层是 `vocabulary layer`。它是 shared language 的主体层，而不是一个 `term card`。它让用户维护高漂移术语、关系、边界、例子、触发线索、反例和检查依据。它的目标不是穷举所有词，而是让用户和 agent 对关键术语的含义、非含义、关系和使用条件达成可回指的一致。

第三层 v1 只保留 `skill layer`。skill 是 shared language 的第一个 agent-use surface：它把 vocabulary layer 中确认过的语义，转成 agent 在当前任务中可以执行的 trigger、boundary、workflow 和 validation。skill 不是 source truth；skill 只是投影出的行为面。

`density` 是 v1 的临时参考案例，不是规范源：用户先有一个稳定语义对象 `density`，再有对应 vocabulary semantics，最后投影成 `density` skill。skill 里的 `Capability`、`Trigger`、`Soft Boundary`、`Hard Boundary`、`Workflow`、`Validation` 都应该能回指到 vocabulary layer，而不是由 skill runtime 反向定义 isomorph。随着 isomorph 理论推进，`density` 可以被反向修正。

v1 成功的判断标准：

- 用户可以说明一个高漂移术语在 vocabulary layer 中的含义、边界和关系。
- agent 可以在 prompt 进入 thinking 前回指这套共享语义。
- 一个 vocabulary object 可以被投影成 skill，并改变 agent 的实际行为。
- 第三层不会扩张成 source-map、semantic-frame、resolver、rule、script、AGENTS 片段和完整 projection system 的总称。
- 新 baseline 不再让旧目录或旧机制压过这个 v1 架构。

## User Stories

1. As a user, I want AI to use my meaning of a term, so that I do not need to re-explain the same concept in every prompt.
2. As a user, I want important terms to have stable boundaries, so that AI does not map my vocabulary onto a common but wrong industry template.
3. As a user, I want a shared language layer, so that human explanation and agent behavior can point to the same semantic source.
4. As a user, I want isomorph to focus on high-drift terms first, so that v1 stays practical instead of becoming an exhaustive dictionary.
5. As a user, I want vocabulary to be a layer, so that a single term object does not pretend to be the whole architecture.
6. As a user, I want vocabulary objects to support extensible facets, so that new cases can be modeled without redesigning the whole system.
7. As a user, I want terms, relations, cases, cues and checks to live under one shared framework, so that agent interpretation can use the whole semantic context.
8. As a user, I want examples and counterexamples attached to vocabulary meaning when useful, so that boundary cases are not lost in abstract definitions.
9. As a user, I want relation language between concepts, so that agent does not memorize isolated words without understanding how they constrain each other.
10. As a user, I want aliases and trigger phrases to point to canonical semantics, so that natural prompts can enter the shared language without rigid syntax.
11. As a user, I want negative cues and avoid terms to be representable, so that agent can reject meanings that look similar but are wrong.
12. As a user, I want each semantic object to preserve ownership and scope, so that project-specific vocabulary does not become isomorph core theory.
13. As a user, I want concrete skills to be generated or written from vocabulary semantics, so that shared language changes agent behavior rather than remaining documentation.
14. As a user, I want skill behavior to preserve semantic basis, so that a skill cannot silently add triggers, boundaries or workflows absent from vocabulary source.
15. As a user, I want `density` to serve as a provisional example, so that the first v1 path can be inspected without making the current skill shape authoritative.
16. As a user, I want v1 to keep only skill as the third layer, so that implementation does not stall inside projection theory.
17. As a theory author, I want the architecture to name each layer precisely, so that `vocabulary layer` is not confused with `term card`, `primitive catalog` or old directory names.
18. As a theory author, I want existing graph/source-map/semantic-frame material to be deferred, so that v1 architecture is not governed by older mechanism-heavy documents.
19. As a theory author, I want the semantic object kernel to be small, so that it enables extensibility without creating a rigid schema too early.
20. As a skill author, I want skill sections to map back to shared semantics, so that `Capability`, `Trigger`, `Boundary`, `Workflow` and `Validation` remain derivable from user meaning.
21. As a skill author, I want runtime plumbing to stay outside core architecture, so that Codex skill runtime, resolver rows, plugins and exporters do not become source truth.
22. As an agent, I want prompt-facing cues to resolve to vocabulary semantics before thinking, so that I act according to the user's language instead of my default priors.
23. As an agent, I want rejected candidate meanings to remain visible when relevant, so that I can avoid known semantic traps.
24. As a reviewer, I want a simple acceptance path, so that I can judge whether v1 landed without auditing the entire old graph/projection system.
25. As a reviewer, I want drift checks between vocabulary source and skill output, so that behavior surfaces cannot diverge from the shared language.
26. As a future tool author, I want source-map and semantic-frame to remain possible later, so that v1 does not block future inspect/check/project work.
27. As a future tool author, I want those tool mechanisms to consume vocabulary source, so that CLI or projection output never becomes the source of meaning.
28. As a repo maintainer, I want AGENTS guidance to match the v1 architecture, so that future agents do not revive stale projection-heavy priorities.
29. As a repo maintainer, I want the PRD to reject old-layer preservation, so that implementation starts from current user pressure instead of directory archaeology.
30. As a user, I want v1 to land quickly, so that isomorph becomes usable before the theory tries to explain every possible projection surface.

## Implementation Decisions

- v1 architecture is exactly three product layers: `semantic object kernel`, `vocabulary layer`, and `skill layer`.
- `vocabulary layer` is the name of the second layer. Do not call the layer `term card`. A term card may be one object shape inside the layer, but it is not the layer.
- `semantic object kernel` defines minimal extension rules for semantic objects. It should not become an exhaustive primitive catalog or a fixed ontology.
- Vocabulary modeling should be high-drift-first. The system should model terms and relations that repeatedly cause agent misunderstanding, not every noun in a domain.
- Vocabulary objects should be extensible through facets. v1 can start with common facets such as definition, boundary, cue, relation, example and check, but the architecture must not freeze that list as the only possible model.
- Relations are first-class enough for agent interpretation, but v1 does not need to land the full typed relation graph runtime.
- The third layer is only `skill layer` for v1. Other projection surfaces remain future consumers, not current architecture layers.
- A skill is a projection surface. It changes agent behavior, but it does not own the semantic source.
- Skill material should be derived from semantic material first, then shaped for the target skill runtime. Do not start from plugin/export scaffolding and work backward into meaning.
- `density` is a provisional reference example because it already demonstrates vocabulary-like semantics becoming actual agent behavior.
- `density` should be used as a pressure case, not copied as a universal template. Its section names are evidence of one working skill shape, not proof that every semantic object needs the same fields.
- Dependency direction MUST stay theory-first: isomorph theory may revise `density`; the current `density` skill must not define isomorph.
- Existing `source-map`, `semantic-frame`, `capability`, `contract`, and `check` material may be kept as later design material only where it does not obscure the v1 path.
- Concrete project vocabulary should not be moved into isomorph core. Core owns the mechanism; users own their semantic frameworks.
- Codex skills, plugins, resolver rows, exporters and runtime packages must remain downstream surfaces.
- v1 should not introduce a new app, runtime, parser, CLI or database. The artifact being landed is architecture and theory source alignment.

## Testing Decisions

- The highest useful test seam is documentation behavior: after reading the core documents, an agent should describe v1 as `semantic object kernel -> vocabulary layer -> skill layer`.
- The second seam is projection behavior: a skill should be explainable as a projection from vocabulary semantics, not as an independent source of truth.
- The third seam is drift behavior: if a skill contains trigger, boundary, workflow or validation claims absent from vocabulary source, review should flag it as drift.
- Tests should focus on external comprehension and behavior, not internal file layout. A reader should not need to know old directory history to understand v1.
- Manual review is acceptable for the first pass because this repo is theory-first and no runtime verifier exists yet.
- Future deterministic checks may verify layer naming, source/projection drift, missing semantic basis, and accidental re-expansion of the third layer beyond skill.
- `density` can be used as provisional regression evidence: it should show semantic invariance, trigger boundary, workflow and validation as behavior derived from shared semantics, while remaining revisable by theory.
- Existing graph/source-map/semantic-frame fixtures should not be used as v1 acceptance gates unless they are explicitly reframed as later tool-layer material.
- Good regression evidence is a short prompt asking what isomorph v1 is for. The expected answer should mention shared language, vocabulary layer and skill layer before any source-map or semantic-frame mechanism.
- The implementation is not complete if core docs still make source-map, semantic-frame or capability projection look like the required third layer for v1.

## Out of Scope

- Building a CLI.
- Building source-map inspect/check/project.
- Building semantic-frame projection.
- Building a graph parser or runtime resolution graph.
- Building a resolver system.
- Generating AGENTS sections, rules, scripts or plugin packages.
- Creating a complete ontology or exhaustive domain dictionary.
- Turning `language/primitive` into a catalog of all user terms.
- Treating `density` or any Craft skill as isomorph source truth.
- Copying Waza taxonomy or Codex skill runtime structure into isomorph core.
- Publishing a new downstream package.
- Designing every future projection surface before skill v1 works.

## Further Notes

The first landing path should be:

1. Define the semantic object kernel.
2. Define vocabulary layer as the shared language layer.
3. Show how one vocabulary object projects to one skill.
4. Use `density` as a provisional pressure case that can be revised by the theory.
5. Remove or defer architecture text that makes v1 depend on broader projection machinery.

GitHub Issues for `sayoriqwq/isomorph` are the configured issue tracker for follow-up PRDs and implementation issues.
