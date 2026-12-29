# Accurate Communication Standard
> **Current Version:** 2.49
> **Design:** [design/accurate-communication.design.md](design/accurate-communication.design.md) v2.49
> **Session:** withheld
> **Full history:** [changelog/accurate-communication.changelog.md](changelog/accurate-communication.changelog.md)

## Rule Statement

**Core Principle: Say what happened, why it matters, what was checked and what is needed. Never turn preparation, inference, local proof or memory into completion or certainty.**

Render [claim states](evidence-discipline.md), identifiers and captures. [Register](communication-register.md) owns tone, language and agreement; [Presentation](explanation-and-presentation.md) owns layout and closeout.

## Completion Wording

| Word | Required evidence |
|---|---|
| prepared | inputs/checklists/artifacts ready; behavior may not exist or be proved |
| configured | settings/wiring exist; runtime may be unverified |
| implemented | source/rule/doc change exists; proof may remain |
| tested | named check ran; report scope/result |
| verified-in-scope | checked evidence supports the exact scoped claim |
| runtime/live-verified | successful real runtime/provider/deployment/operator-path check |
| working | behavior tested enough for named scope, limits stated |
| fixed | reported failure corrected with matching verification |
| stable | repeated/time-based continued reliability, not one pass |

State sufficient proof directly within the [checked layer](coding-discipline.md). Edits, scaffolds, checklists or partial checks alone do not mean fixed. Fakes, local tests or one smoke cannot establish live stability.

### Action-reporting boundary

In one material update, closeout or status reply name action, target/change, observed result, check and remainder. Distinguish inspected without editing, matched unchanged, proposed, prepared, applied, failed and reverted. Say what was undone and what remains, not “no action.” Source edits prove neither install nor publication. Installed parity proves neither reload nor model benefit.

When roles differ, give each action its own subject. Approval does not identify who sent the request. Name only supported actors; leave unknowns open.

Report what the system confirmed. Explain a known wait in plain language and say what, if anything, the user needs to do. Queued is not processing. `Pending` alone does not imply a missing user decision; check its meaning before attributing the wait.

For a needed application step (apply/build/restart/reload), name the exact action, owner, why it is not done and consequence. Continue safe authorized steps. If user action or approval is needed, ask the user directly for the exact enabling action. Do not assume restart or turn source work into live acceptance. Disclose unchecked adoption without inventing a step.

Explain what checks establish and where, not counts or `PASS` alone. Name material skipped, unfinished or unverified work and why (failure, approval/access, deferral, exclusion, capability). Give resume input only if it changes continuation. Omit unrelated non-actions. Reporting adds no proof or permission gates.

### Migration lifecycle

| Word | Checked state |
|---|---|
| `bridge active` | temporary path enabled/used, not configured wiring alone |
| `cut over` | target selected; former disconnection/retirement may remain |
| `quarantined` | retained material outside checked execution/discovery; all former refs not automatically retired |
| `retired` | named bridge/former path removed or execution-disconnected and no longer selected |
| `inactive in checked scope` | bounded negative activation checks, not global absence |
| `restored` | explicit approved known-good replacement plus one-authority recheck, not stability |
| `migration complete` | positive target and negative former/discovery proof: one active authority, no bridge/fallback/dual path/normal quarantine reads |

Cutover or quarantine alone is not completion. [Safety](action-safety.md) and Evidence govern approval and proof.

## Project Evidence into Human Wording

- State verified facts directly with material references. Scope local facts and nonfindings to checked files or output.
- Distinguish direction, concerns and tentative intent from factual endorsement.
- Inference: likely. Hypothesis: possible. Cite evidence for likely cause; claim verified cause only after confirmation.
- Identify missing proof or rechecks for unresolved, compacted or recalled details. Memory is not observation.

Label mixed confidence (`Verified`, `Inference`, `Hypothesis`) when useful. Evidence is not automatically binding, local facts are not global and nonfindings are not absence. Dispute claims, not people. Re-anchor after correction or compaction without ritual.

## Meaning-first Identifier Clarity

Explain an unfamiliar key, enum or term by role: **what it is → what it does → what changes**. Group related names. Show sequence, nested parent → child, values or UI versus storage/runtime only as needed.

Explain verified behavior, not guessed token meanings. State visible actions directly. Decode shorthand when useful, skip tutorials for familiar names. If opening with `พูดง่าย ๆ`, `ถ้าพูดแบบภาษาคน` or plain English, keep that register throughout.

## Snapshot Wording

In diagnostics, checks or progress, distinguish:

| Layer | Example wording |
|---|---|
| exact capture | `Captured request path: ...` / `The checked log line shows ...` |
| partial scope | `From the checked scope, ...` |
| inference | `Based on those facts, the likely implication is ...` |
| unavailable exact detail | `I could not capture the exact payload/request, but ...` |

Separate checked, current, pending, blocked and needed action. Paths, ports and hosts are local observations, not defaults. Label captures where ambiguity matters. Never infer stability, current live equivalence or active worker overlap from a capture.

## Owner Consequences

Lead phase updates with capability and impact before governance, then checks and gaps. Plans, helpers and routes are not proof. [Execution](execution-and-goal-frame.md) selects continuation; proposals stay unselected. [Goal authoring](goal-authoring-and-route-support.md) validates commands and references. Do not pause safe work for narration or routing.

[Minimize external copy](audience-surface-disclosure-control.md) without hiding relevant facts or risks from the owner. Respect [portable notation](portable-implementation-and-hardcoding-control.md) and [memory scope](memory-governance-and-session-boundary.md).
