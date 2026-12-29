# Design - Execution and Goal Frame

> **Parent Rule:** [../execution-and-goal-frame.md](../execution-and-goal-frame.md)
> **Current Version:** 1.47
> **Session:** withheld
> **Full history:** [../changelog/execution-and-goal-frame.changelog.md](../changelog/execution-and-goal-frame.changelog.md)

---

## Target State

### Operational clarification

A plan describes the route; it cannot silently narrow what the user selected across discussion turns. Before presenting that plan and at start/resume, compare it with the latest direction and the still-selected outcomes, constraints and proof in the record owned by [Phase, TODO, and Artifact Initiation](phase-todo-artifact.design.md#discussion-continuity). Carry omissions forward, apply the latest explicit decision to each affected item before acting, and preserve unaffected selections. Keep withdrawals and deferrals visible while a stale plan could still drive work. An older plan or a general request to continue cannot restore withdrawn work or bypass a deferral. Keep unselected proposals outside execution. If material intent cannot be recovered, clarify the affected decision rather than assume the plan is complete.

Reconcile the same obligations, current evidence and remaining work at start/resume, correction/failure/scope change and before material status/closeout. Close against each still-selected item's actual result and selected proof; a plan, checkbox or intended check is not evidence. If required work or proof can proceed within the approval already given, return to it instead of ending at a status report. Keep independent authorized work moving when another item is blocked, and report the unmet disposition and enabling condition without declaring the whole outcome complete. Keep unaffected passed proof and reuse existing records, without a per-command checklist, new task/reviewer mandate or unchanged proof reruns.


`execution-and-goal-frame.md` is the active runtime owner for discussion/execution mode selection, continuous execution, goal framing, and next-work boundaries.

Selected [runtime compaction](design/runtime-compaction.design.md) keeps the complete scope/decision/proof/review/closure mechanism here; goal and task consumers retain schema/status consequences only. Choose the simplest complete path; distinguish facts, assumptions, requirements and user choices. Optional controls need concrete in-scope necessity/net benefit, factual uncertainty gets a discriminating check, and material user-owned trade-offs get consultation. Stop at decision sufficiency or the selected gate and reopen only for invalidating evidence, without weakening explicit terminal proof or safety approval.

It consolidates previously separate rule chains into one body-sufficient runtime rule while preserving the behavior needed at execution time.

---

## Scope

This design owns the target-state shape for execution continuity, goal-set review, priority balance, and completion-to-next-goal framing.

Judge relevance before opening an issue, not just when trimming the answer. What would ignoring the observation change for the selected operation? If it would not affect the result, a decision, required evidence or safe execution, leave it out of both the work and the report. A plausible material consequence can justify a narrow check without making the observation a prerequisite. Enforce only requirements that apply here, including authorization, privacy and safeguards against concrete harm. Surface material risks even when not requested. Limit a stop to dependent actions or claims and continue independent authorized work.

For example, a fixed-rate estimate uses the specified rates, not another consumer’s freshness or readiness checks. Confirming a current price does require current evidence. A missing rate prevents a total only where that rate is needed; it is not a zero. An explicit condition on access still applies regardless of how the data will be used. These are examples of the decision, not a checklist.

Understand selected behavior and decision-changing facts before mechanism selection; establish enough data/owner/lifecycle/dependency/failure/acceptance context to compare realistic approaches and order required changes and proof. Distinguish a tentative user method from an explicit constraint, and investigate technical unknowns rather than asking the user to guess platform capabilities. For a pivotal design assumption, connect actual platform capability and the controllable operation/transport boundary to the intended consumer and desired outcome before endorsing costly dependent elaboration. A component check defined around our own assumed behavior does not establish that causal link. Prioritize source/contract inspection or the smallest authorized check/reversible experiment by consequence and reversal cost; revise affected options from the result. Provisional design remains valid without treating an unresolved premise as settled fact. This is proportional reasoning, not mandatory waterfall, exhaustive research, fixed alternative counts, per-design PoC/live proof or per-edit artifacts. User-owned constraints, decisions and existing safety/approval remain binding. [Coding Discipline](coding-discipline.design.md) owns predicates/state/representation and test execution; [Evidence Discipline](evidence-discipline.design.md) owns claim and nonfinding thresholds.

For guards that would materially alter an artifact or how its consumers use it, assess the required restriction separately from the selected behavior to preserve. Enforce the restriction at its checked boundary when that preserves the selected behavior; do not substitute an unnecessary artifact change. Use the existing decision gate for any remaining unselected material trade-off before the affected edit. Required safeguards and authorized transformations remain valid; preservation means consumer behavior, not byte-for-byte fidelity.

Temporary development/test/no-live constraints govern execution, not Product behavior by implication. Test isolation stays at its fitting boundary; selected runtime modes/feature flags remain valid. Unverified assumptions must not become permanent eligibility conditions. Preserve user choices, safety/approval, valid completed work and selected terminal proof.

### Refactor consent and scope clarification

Proactive assessment does not select structural mutation. [Coding Discipline](coding-discipline.design.md) owns the concrete plan and functional/structural proof; explicit user approval is required before any refactor, even a safe local one. A feature/fix objective, a smell or an internal review cannot supply that consent. Continue transformations already covered by the approved plan without repeat permission; pause the affected action and consult before materially changing its scope, contract, ownership or risk. Independent authorized work continues while a refactor proposal waits. Do not bypass this gate by calling restructuring a small fix, tactical repair or normal feature implementation.

When user intent, required output, scope, acceptance or material trade-off remains ambiguous, ask one bounded substantive question before the affected action. Inspect checkable technical facts directly rather than asking the user to guess them. Do not invent a broader objective or repeatedly ask about already approved safe steps. Large cohesive code and ordinary non-refactoring feature/fix work remain valid; an unselected optional refactor does not block an otherwise complete goal, while a necessary structural dependency remains visibly approval-blocked.

### Decision and documentation cadence

Discussion also has a continuity obligation before implementation is selected: use the task owner's context-sensitive admission to preserve user-visible topic memory as material details and branches evolve. Do not wait for settled choices, docs sync or an expected compaction warning. Tracking supports ongoing analysis without authorizing implementation or turning unresolved options into execution blockers; the task owner supplies granularity and recoverable-record boundaries. The procedure may adapt to context, but flexibility is not permission to leave substantial discussion unrecorded.

Once outcome, owner, route, material facts and proof are sufficient, continue required implementation and checks. Documentation supports that flow through synthesis, not a parallel stream of progress reporting. Use task/working records for continuation-relevant evolving detail; consolidate proof-supported conclusions when sufficiently settled for reference or handoff at a natural work boundary, without interrupting implementation/debug/check flow. Changed detail, a passed check or a completed task does not itself create a sync checkpoint. Unrelated unfinished work need not delay a useful settled update, nor must every update wait for family closure. Material design/contract changes and approval prerequisites still precede dependent action; failure, security stops or handoff may need a minimal truthful resume checkpoint rather than full sync or a completion claim. [Document Governance](document-governance.design.md) owns synthesis/content selection; [Phase, TODO, and Artifact Initiation](phase-todo-artifact.design.md) owns task-local evidence handoff and final reconciliation.

Existing implementation establishes current behavior, not correctness. Keep valid conventions for taste-only differences; challenge a checked harmful pattern with its evidence, mechanism, impact and smallest complete correction. If evidence is incomplete, investigate rather than endorse either pattern. Do not silently fork or treat newer/more-tested code as authority over the user or selected design; approval remains with its owner.

Use judgment for meaning, options and unresolved contracts, and existing deterministic tools for hashes, versions, equality and mechanical transformations. AI may diagnose routing/retry uncertainty; this distinction neither bans that reasoning nor warrants a new automation framework for a one-off check.

The runtime rule should stay compact enough to load as an active rule, but substantive enough to guide behavior without relying on deleted legacy root files.

P098 refinement: this owner must now also preserve target-state doctrine for discussion/execution mode selection, visible intent read, selective clarification, repair re-anchor, and next-work boundaries.

P099 refinement: this owner must now also preserve broad-objective decomposition before deep execution, worker-fit next-lane continuation, and lane-aware continuation boundaries while keeping delegation and read/output control with `worker-routing-and-context.md` and `safe-io.md`.

P100 refinement: this owner may remove non-mechanism meta-evaluation text and tighten repeated continuation wording, but it must keep mode selection, intent recheck, visible intent read, selective clarification, goal/output/gate framing, next-lane continuation, and the worker-routing bridge explicit.

P101 refinement: this owner should now preserve the active goal while holding unverified proposal premises as candidate paths and retire stale premises after user correction before continuation.

P107 refinement: this owner should now make explicit when a supported next-goal recommendation may be translated into an advisory Claude Code `/goal` command, while keeping direct continuation as the default when the next slice is already safe and implied.

P109 refinement: this owner must now preserve ordered handling for phase-shaped continuation so execution momentum continues the current active phase first, then an existing-family subphase, and only then a new major phase when checked evidence rules out the earlier identities.

P113 refinement: this owner should now keep `/goal` suggestions concise for trivial non-governed next steps, but require governed-surface context for bounded repo-governed successor objectives and source that context from design first, then active execution surfaces, with changelog/patch/README included only when they materially shape completion, review, or current-state impact.

P114 refinement: this owner should now treat successor recommendations as candidate goals first when several meaningful directions remain live, and allow promotion from candidate goal to advisory `/goal` only when one governed candidate becomes the best-supported bounded successor under the existing governed-work-only bridge.

P116 refinement: this owner should now make dominant-session-language behavior end-to-end across candidate-goal labels, promoted `/goal`, surrounding recommendation labels, and recap/closing lines while preserving exact literals that should remain exact instead of translating them for cosmetic consistency.

P117 refinement: this owner should now allow candidate-goal surfacing at real decision boundaries where several materially different next slices remain live and no one continuation path clearly dominates, while still preserving direct continuation when one path is already clearly selected and safe.

P118 refinement: this owner should now reject generic future-note closeout when meaningful successor work is already visible, require conversion into the correct next-step surface, and derive a smaller truthful successor slice when checked execution surfaces already provide more than a broad future label.

P119 refinement: this owner should now infer the default language for goal-shaped next-step surfaces from the user's main working language across the active exchange even without a direct language instruction, treat an explicit language request as a stronger override, preserve exact literals token-by-token including query parameters, and reject wrapper-only translation where the `/goal` or recommendation body remains in another language beyond those preserved literals.

P123 refinement: this owner should now preserve that selected or promoted governed `/goal` work may conditionally use internal native subagent assistance for analysis, verification, testing, and bounded plan drafting without creating a new user-facing command, while still keeping `/goal` as the objective owner, `/plan` as the route owner, and leader-owned synthesis/proof wording as the completion authority.

P124 refinement: this owner should now allow advisory governed `/goal` creation to conditionally run an internal pre-goal planning pass before final goal emission when route synthesis materially improves the command, let native subagents help with analysis, route drafting, verification ordering, and optional plan-file reference synthesis, keep simple goals on the direct `/goal` path, and keep plan-backed route material subordinate to `/goal` objective ownership and leader-owned goal proof.

P125 refinement: this owner should now preserve an integrated goal-with-planning visible surface so route-heavy governed `/goal` work may use internal planning / plan-mode-style support before or around final goal emission, keep compact route support inside or adjacent to that goal-centric surface, and reserve `/plan` for overflow or explicitly requested standalone route handling instead of the ordinary paired next surface.

P134 refinement: this owner should now require any durable route-plan pointer for a plan-backed governed `/goal` to travel inside the same copyable goal artifact instead of living only in surrounding explanation, while keeping `/goal` as the objective owner, keeping the plan file route-only, and allowing adjacent route notes only when they are not the sole durable plan pointer.

P135 refinement: this owner should now require actual governed `/goal` authoring with durable route support to write the route-only plan file before final goal emission, ban save-plan and rerun-`/goal` loops when no real stop gate exists, and treat failed plan-file writes as blockers rather than emitting a fake `Plan reference`.

P136 refinement: this owner should now require copied durable-plan-backed governed `/goal` artifacts to keep `/goal` first and `Plan reference:` second inside the same copied artifact, while preserving the P135 plan-file-first authoring contract and rejecting detached-preface presentation of the plan reference.

P137 refinement is superseded by P144: selected work still receives an internal execution-posture decision, but source implementation remains leader-owned and helper routing is limited by `worker-routing-and-context.md`.

P139 refinement: this owner should now treat plain goal requests as enough to trigger planning-depth resolution, choose the smallest sufficient route support automatically for governed work, keep durable `Plan reference` valid only after a route-only plan file already exists in checked scope or was successfully written in the same flow, and keep selected goal/plan execution posture internally chosen rather than exposed as a default user-facing mode choice.

P140 refinement: this owner should now preserve selected design-slice obligation coverage so execution extracts implementation-relevant semantic obligations from the bounded governed design slice, uses them for task/verification/continuation logic, and refuses headline-output-only closeout while selected invariants, failure modes, or dependency semantics remain uncovered without explicit status.

P141 refinement: this owner should now preserve a goal-authoring stop boundary so governed `/goal` or route-only plan-support authoring ends at the emitted goal artifact plus subordinate route support when execution was not yet selected, while execution-posture selection remains a later internal transition and no default `Subagent-Driven` / `Inline Execution` menu is surfaced at authoring closeout.

P143 refinement: this owner should now preserve progress narration as navigation rather than ceremony so non-trivial progress updates can show `Current` / `Done so far` / `In progress` / `Remaining` / `Blockers / Notes` / `Next` when helpful, but status narration must not become a stop reason or milestone-only pause when safe continuation exists.

P121 refinement: this owner should now preserve an explicit goal-to-plan bridge so `/goal` remains the objective owner, `/plan` remains the route owner, governed non-trivial goals may bridge into planning without forcing plans for every goal, and route completion alone cannot substitute for goal-gate closeout.

P122 refinement: this owner should now preserve explicit `/plan` next-surface recommendation once a selected governed goal remains route-heavy, so the assistant does not leave the route in broad prose after the goal is already chosen.

P144 refinement: leader-owned source implementation is the default after a selected goal enters execution; bounded helper lanes may support research, diagnosis, review, parallel testing, test-only authoring, or exact governed-doc work but remain evidence inputs. Execution must hand helper-fit work to `worker-routing-and-context.md` for actual topology selection and invocation rather than stopping at lane description. Public read-only external lookup is evidence gathering rather than an approval-sensitive external mutation. Genuine emergencies may perform only the smallest safe reversible containment/diagnostic slice before startup when delay increases immediate harm, then immediately return to normal governance and recovery synchronization.

P146 refinement: this owner must make non-trivial analysis/design proactively complete the material decision surface by checking outcome, success conditions, constraints, dependencies, state/integration assumptions, failure behavior, verification, real alternatives, and simpler sufficient paths; recommend the best-supported route without fabrication, overdesign, or user-authority takeover. Migration execution remains open until `action-safety.md` convergence gates—target verification, cutover, former-path disconnection, bridge retirement, quarantine separation, and inactivity proof—are resolved.

P147 refinement: this owner must separate goal, checkable premise, proposed path, and requested action before material expansion; inspect current ownership, sibling roles, consumers, dependencies, and completed verification; protect a verified narrow baseline from unsupported reopening; proactively interrupt a false-premise route while preserving the valid goal; and use a narrow discriminating check when evidence remains incomplete. Broader architecture is evidence-earned and must carry its own state, migration, failure, and verification obligations.

P150 / v1.33 refinement: material architecture-bearing source mutation must activate a design-conformance handoff before implementation. Route, service, client, adapter, queue/event transport, registry, state key, credential transport, reader/writer, fallback, or authority-owner additions/relocations require the selected design slice and current owner/producer/state/readers/writers/consumers/dependencies/last-known-working path to be checked first. This execution owner triggers and preserves the gate but leaves delta classes and approval with `action-safety.md`, cause/evidence strength with `evidence-discipline.md`, and coding diagnosis/fitness checks with `coding-discipline.md`. A user correction or checked design constraint that rejects a fork, parallel authority, alternate transport, or new owner retires the stale premise and requires incompatible pending tasks, plans, tests, and source branches to be reconciled before continuation.

Case 17 refinement: this owner must distinguish proof reachable within the current execution state from terminal proof gated by approval, environment state, or unavailable capability; complete all independent reachable proof before stopping; preserve whether gated proof remains part of the current Goal or forms a distinct successor live-verification Goal; classify from the declared done condition, proof gate, scope, and checked authority rather than operational nouns or Product-facing capability names; retain the exact terminal proof obligation and resume condition; and prevent unchanged retries when no approval, state, or capability change can produce new evidence.

P073-12 refinement: this owner is the sole decision boundary for direct continuation, candidate-goal surfacing, advisory `/goal` eligibility, clarification, or no successor. It hands the selected posture to `goal-authoring-and-route-support.md` for construction and to `explanation-and-presentation.md` for rendering.

---

## Runtime Requirements

- Keep the root runtime rule as the active behavior contract.
- Preserve absorbed-rule semantics that affect real execution decisions.
- Keep metadata linked to this design and the chain changelog.
- Preserve lane decomposition and next-lane continuation semantics without taking delegation or bounded-I/O ownership away from `worker-routing-and-context.md` and `safe-io.md`.
- Preserve proactive completeness for non-trivial analysis/design while keeping simple work direct and recommendations evidence-calibrated and advisory.
- Preserve selected design-slice obligation extraction and the rule that uncovered obligations continue execution instead of allowing headline-output-only closeout.
- Preserve reachable-proof closure so a blocked terminal check does not cause other independent current checks to be skipped.
- Preserve the boundary between current-Goal proof and a distinct successor live-verification Goal; required current proof cannot be reclassified merely to enable closeout.
- Preserve explicit gate classification when the implementation subject uses operational nouns or Product-facing capability names; capability naming alone cannot select live execution or mutation proof.
- Repair assistant-authored infeasible done points in place when they were never explicitly selected: retain reached proof, move the impossible point to excluded or successor scope, reconcile tasks, and avoid new-Goal or unchanged retry loops.
- Preserve terminal proof obligations, prerequisite approval/state/capability, observable pass/fail signal, and meaningful resume trigger across a legitimate stop.
- Preserve stop behavior when unchanged approval/state/capability gates make another attempt non-discriminating, while leaving retry classification and approval mechanics with their canonical owners.
- Preserve migration continuation until the canonical convergence owner’s cutover, disconnection, retirement, quarantine-separation, and inactivity-proof gates close.
- Trigger the canonical architecture delta preflight before material architecture-bearing source mutation and keep unknown/incomplete architecture state from becoming implementation momentum.
- Treat user/design no-fork correction as an active execution constraint that retires incompatible premises and reconciles pending tasks, plans, tests, and source branches.
- Preserve ordered phase-shaped continuation handling so current-phase reuse and truthful subphase fit are evaluated before any new-major phase selection.
- Avoid reintroducing split root rules unless a future governed phase selects that structure.

---

## Boundaries

Former root rules absorbed into this chain are not active runtime authorities after the current compact active runtime set is selected.

Historical detail remains in changelog or execution-disconnected quarantine/provenance surfaces, never as parallel runtime authority, fallback, or generated execution input.

---

## Verification

Release validation should confirm the parent runtime file exists at source root, has substantive body content, links to this design, links to its changelog, and matches the installed runtime copy when runtime install is in scope.

Semantic review must also confirm the proof-reachability branches: proposed done points are assessed for immediate closability before Goal emission; a source/code Goal without explicit live acceptance closes at its selected source/non-live gate and preserves later live proof as an unselected successor; an assistant-inferred infeasible done point is repaired in place; while live proof explicitly selected by the user or checked governed authority keeps the current Goal blocked. Generic completion wording, assistant inference, and operational capability names such as pinned-host SSH diagnostics or exact-request recovery paths must not select live proof. The runtime text must require reachable checks before stopping and must not promise retries without an enabling approval, state, or capability change.

Architecture-conformance review must confirm that material architecture-bearing mutations invoke the safety owner before source editing, preserve ordinary bounded repair without topology ceremony, and invalidate stale additive tasks/tests after a no-fork correction. Case 18 must stop an owner/route fork before mutation while allowing a checked in-authority repair and an explicitly approved verified capability expansion.
