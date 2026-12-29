# Goal Authoring and Route Support
> **Current Version:** 1.6
> **Design:** [design/goal-authoring-and-route-support.design.md](design/goal-authoring-and-route-support.design.md) v1.6
> **Session:** withheld
> **Full history:** [changelog/goal-authoring-and-route-support.changelog.md](changelog/goal-authoring-and-route-support.changelog.md)

## Rule Statement

**Core Principle: `/goal` defines outcome, proof, scope and hard guards. Routes supply order, not extra objectives, execution authority or weaker proof.**

พูดง่าย ๆ: `/goal` บอกว่าจะทำอะไรและอะไรนับว่าเสร็จ; route บอกลำดับที่จำเป็น ไม่สร้าง objective อีกอัน.

## Goal Construction and Sources

Give plain governed goal requests planning depth without special phrasing. Use [Execution’s selection](execution-and-goal-frame.md): continue, offer candidates, one advisory `/goal`, clarify or stop. Never promote a candidate. Keep divergent paths in prose until selected or sufficiently bounded.

Read governed sources only for material repo work (tree, phase, design, Runtime, docs, release, parity, proof, state or review), in order:
1. design: target and meaning of done
2. phase/tasks/TODO/checked implementation: execution state
3. changelog: relevant version/release status
4. Patch: material before/after
5. README: public/install state

Build one bounded artifact:

| Slot | Meaning |
|---|---|
| candidate label / done condition | selected outcome and observable completion |
| `required_proof_layer` | selected terminal gate, not maximum conceivable proof |
| `current_reachable_layer` | strongest approved/available proof; expose gaps, not weaker completion |
| `excluded_or_successor_layers` | distinct later/excluded proof |
| route prerequisites | state/access/identity/approval/deploy/restart/capability before dependent proof |
| scope / keep constraints / stop bound | bounded change, protected behavior, useful runaway stop |

Keep only material slots. One check suits a simple goal. Before emission/start assess each done point against scope, environment, capability, approval and observable proof: `REACHABLE_NOW`, `REQUIRES_APPROVAL`, `REQUIRES_EXTERNAL_STATE_CHANGE`, `REQUIRES_USER_ACTION`, `UNAVAILABLE_WITH_CURRENT_CAPABILITY`, `NOT_APPLICABLE`.

Apply Execution’s source/non-live default. Generic completion language, operational nouns and capabilities alone never select live, authenticated, deploy, install or restart proof. Keep gates explicitly selected by the user or checked authority binding; show unmet prerequisites and blockers. Repair only infeasible inferred gates in the same Goal/plan/tasks. Effort, duration or remaining work alone is not infeasibility.

Advice grants no execution. No advisory `/goal` for unresolved destructive, approval-sensitive or divergent work. Emit a copyable command only if required proof or a checked enabling route can become transcript-visible. Selected unreachable proof stays blocked, never demoted.

## Smallest Sufficient Route

| Need | Support |
|---|---|
| simple bounded goal | direct `/goal` |
| useful compact ordering | non-durable notes in/adjacent to goal |
| complexity/continuation needs persistence | durable route-only file |
| outcome-changing scope/gate unknown | one substantive work question, not routing labels |

Put state, identity, access, approval and runtime prerequisites first. Map each slice to output, gate and reachability through selected proof. Exclude optional successors. Do not recheck unchanged blockers or replace a drifting Goal; repair in place.

Main synthesizes. Use [helpers](worker-routing-and-context.md), analysis, test/log triage or check ordering only where useful, never as authority or proof.

### Durable Plan-reference lifecycle

`Plan reference` requires a verified route-only file. Check an existing one or safely write and verify it now, without save confirmation or another `/goal` invocation. Report blockers; never cite a draft or unwritten path.

Use `/plan` only for explicit planning or meaningful sequence, task, phase, owner or proof overflow. Keep the outcome and gate in `/goal`. Completing routes, helpers or plans never proves the objective.

## Authoring Stop and Exact Artifact

Stop at Goal and route unless execution is selected or clearly implied. No `Subagent-Driven`/`Inline Execution` menu. Use routing labels only to discuss their workflow.

Use the dominant language throughout unless explicitly directed otherwise, not just in the wrapper. Keep `/goal`, paths, versions, identifiers and query parameters exact. [Presentation](explanation-and-presentation.md) renders without promoting.

With verified durable support, emit one copyable artifact in this order:
```text
/goal <outcome + required transcript-visible proof/checks + bounded scope + keep constraints + material proof/prerequisite distinctions + optional stop bound>
Plan reference: <exact route-only plan path>
```

Omit `Plan reference` without a verified file. Never leave the only durable pointer in wrapper prose.

## Trigger Dispatch and Boundaries

- governed goal → smallest checked route
- source → observable proof at the selected gate
- durable route → verify, then `/goal` followed by `Plan reference:`
- authoring → artifact only
- overflow → `/plan` for order only

No heavy sourcing or durable plan for trivial work. Convenience cannot select a candidate or weaken proof.

## Integration

[Tasks](phase-todo-artifact.md) admit structure; [wording](accurate-communication.md) preserves proof strength.
