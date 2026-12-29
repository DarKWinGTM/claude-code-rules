# Phase, TODO, and Artifact Initiation
> **Current Version:** 1.42
> **Design:** [design/phase-todo-artifact.design.md](design/phase-todo-artifact.design.md) v1.42
> **Session:** withheld
> **Full history:** [changelog/phase-todo-artifact.changelog.md](changelog/phase-todo-artifact.changelog.md)
> **Absorbed:** artifact-initiation-control v1.9, phase-implementation v2.35, todo-standards v2.28

## Rule Statement

**Core Principle: Open artifacts, phases and tasks for real ownership, continuity or outputs. Keep discussion memory visible, execution grouped by outcome, lineage and proof intact. Neither findings nor available helpers authorize work.**

พูดง่าย ๆ: หลายคำสั่งเป็นงานเดียวได้; เปิดเอกสาร/task/phaseเมื่อมีหน้าที่จริง และจบตามผลลัพธ์ที่เลือก.

## Part A — Artifact Startup and Ownership

Before meaningful governed work classify artifacts `use existing`, `create now`, `ask now` or `not required`; live tasks `initialize now` or `not required`. Light exploration may precede, not target planning, staging, durable decomposition or Patch review. Reuse owners; one outcome/owner check covers non-triggers. Clarify only material ownership, scope, workflow or approval. Revisit changes only. Late artifacts are repair. Neither `trivial`, cleanup nor `not required` permits removal.

Default order: design → diagram when triggered → changelog → TODO → phase → Patch.

| Surface | Real trigger |
|---|---|
| design | new/material target behavior, policy, contract or architecture |
| diagram | changed structure/visual authority/relationships/topology or existing diagram correctness; ordinary design edits may be `not required`, no automatic subject diagram |
| changelog | new governed chain or version-impacting behavior |
| TODO | execution must persist beyond interaction, spans real slices or needs durable index—not command count |
| live tasks | independently meaningful acceptance/block/handoff/resume gates, phase work, material continuity or explicit tracking request |
| phase | independent stages/dependencies/approval/proof/rollback, rollout/multi-owner integration or explicit request—not individual helpers/files |
| Patch | before/after review/rollback boundary adds real value or user requests it—not ordinary edits/greenfield by reflex |

For a new Patch derive name and `Created At` from one UTC instant to seconds. Follow [governance](document-governance.md) grammar/evidence. Create exclusively; fail on collision without overwrite or suffix. Preserve creation identity on revision or move. Only [Safety](action-safety.md) permits minimal reversible containment/diagnosis first if delay materially increases harm. Resume recording immediately.

### Touched artifact pressure

For material overload beyond safe local repair use active design shards, same-chain `changelog/<chain>/v*.changelog.md` (inactive `changelog/done/`, no fallback), TODO/phase history or done, God Phase lineage or God Patch review family. Reuse or create with clear ownership; ask narrowly if ambiguous. Unrelated pressure stays advisory. `create now` does not imply a major. Split for outputs or gates, not helpers.

Report posture and unresolved gates only if continuation changes. [Integrity](document-integrity.md) governs lossless rollover.

### Governed-chain startup

Before append/split/normalize design/changelog, apply the document owner and record decision-changing `docs_analysis`:
- `document_role`, `namespace_and_subject`
- `active_parent` with generic/semantic/coexistence basis
- `selected_chain_shape`, `transition_basis` (bootstrap exit/shard/append basis)
- `action` (`append | sibling shard | same-stem child | normalize | history/done`)
- `example_basis` (observed/extracted/selected/equivalence when used)
- `integrity_updates` (map/backlinks/version/orphan prevention)

Resolve authority before growth. Neither infer children from filenames nor append for lack of shards. Do not restate chain policy.

## Part B — Phase Execution and Lineage

Do not stage one owner’s outcome plus focused tests. Require a substantive `phase/SUMMARY.md` linking active children; never execute from Patch. Daily movement goes to `phase/history/YYYY-MM-DD*.md`, completed detail to inactive `phase/done/` with active links.

Forward-valid paths: `phase/phase-NNN-*.md`, `phase/phase-NNN-NN-*.md`, `phase/phase-NNN-NN-NN-*.md`. Major `NNN`, subphase `NNN-NN`, nested child `NNN-NN-NN`; observed `NNN-NNa` is legacy-only; deeper hybrid `NNN-NN-NNb` is not forward-valid unless later doctrine explicitly normalizes it.

### Strict fall-through, not a menu

1. **Update current active phase first** if checked summary/child/tasks share execution slice, goal/output/gate, dependency or rollback boundary.
2. **Existing-family child second** if current cannot absorb but bounded rollout/gate family continues: major opens `NNN-NN`, subphase opens `NNN-NN-NN`.
3. **New major third** only when checked current/child fit fails and a distinct top-level capability/output/rollout/proof-release/rollback family exists; record failed earlier bases.
4. Ask/record governing basis only when several lineages remain materially plausible.

Files, completed phases, continued tasks, concerns and milestones do not break lineage. Child fit requires shared meaning, immediate lineage and bounded rollout, not topic alone.

A God Phase mixes independent primary goals/unrelated outputs/gates/rollback or design/changelog/TODO/Patch roles. Apply the same lineage order, update navigation/tasks, preserve history and block closeout until repaired or visibly planned.

### Design-to-phase synthesis and coverage

Derive `/phase` stages from normalized design/Patch review, dependencies, risk, rollout, output and proof. Update summary, children and tasks, not target truth. Group setup through correction under one gate. Helpers stay subordinate; Main integrates source.

Record selected behavior, invariants, failures, state, dependencies, acceptance and exclusions compactly. `not started` and `implemented` are intermediate. Resolve each as `verified`, `deferred`, `blocked`, `not applicable` or `out of scope`. Keep durability, recovery, retry, idempotency and rollback obligations visible.

### Summary, child and reference roles

Summary: context, target, risk, dependencies, roadmap, active/latest-completed slices, lineage, design/Patch links, handoffs, TODO, changelog, end-to-end proof and rollback. Children: summary, ID, status, design, local TODO/changelog, objective and why, output, gate, entry, exclusions, semantics, affected artifacts, checklist, proof, containment and next state. Coding exits include `Development Verification / TestKit Coverage` or equivalent. Route history to history/done.

Ground roadmap entries in evidence: goal, output, gate, dependencies, deliverables and posture (`active`, `selected`, `implied-unblocked`, `proposal`, `blocked`, `needs-approval`, `none opened`). Visibility grants no execution. [Execution](execution-and-goal-frame.md) decides continuation.

Summary and Patch-derived children use exact timestamped `Patch References`, never guessed IDs, indexes, basenames or wildcards. Use `none` only if unnecessary. Close with impact, proof, limits, dispositions and actual next phase state, not counts.

## Part C — Durable TODO and Live Tasks

`TODO.md` indexes durable active/deferred work, release context and highlights linked to history/done. Changelog owns versions, phase owns stages. TODO is not a timeline, log, roadmap or live board. Tasks coordinate, not replace persistence.

Apply the startup triggers, including meaningful discussion, multiple outcomes or gates, phase work, material handoffs or explicit requests, not command counts. Keep implementation and focused checks together unless owner, approval, rollback, proof or resume differs. Record relevant ordered steps, selections, changes, actual checks, evidence and remainder in the working language; honor Thai checklist requests. Checkpoint continuation risk, not every action.

### Discussion continuity

Use the Task List to help the user and assistant remember evolving threads. Proactively create or update tasks when accumulating detail, concurrent topics or branches threaten continuity. Judge revisit value, not a fixed template, turn count or schedule. Skip ceremony for short self-contained exchanges. Never postpone substantial capture until settlement or compaction.

Reuse topic records. Separate an independently revisitable branch when that improves recall, not to impose a tree or one task per message. Preserve substantive requirements, alternatives, reasons, contract details and open questions as decided, proposed, assumed or revised. Update without losing valid detail. Use searchable names and readable descriptions, not dashboards, progress feeds, transcripts or private reasoning.

Keep critical content readable through the supported path, not only unchecked metadata. Verify substantive readback at meaningful continuity boundaries; acknowledgment is insufficient. After compaction or returning to a branch read contents, not titles. If unavailable, disclose limits and continue useful discussion where possible. Never invent persistence, reset/recreate records or add a backend.

Recording does not authorize implementation or select options; topic links are not execution dependencies. Use supported lifecycle fields, keep tentative/paused meaning visible and close at the discussion boundary, not each reply. Status is no retention or completeness guarantee. Preserve safety, privacy and board ownership. Synthesize selected docs at the design owner.

### Phase-linked task lifecycle

- inspect current phase first; keep applicable phase/goal links in subject or description; do not jump to unselected phases
- group by output and gate; split proof or governance only for distinct acceptance, owner or resume
- fold required same-owner fixes into the task, not optional cleanup or successors
- mark `in_progress` before work; `completed` promptly only after the gate passes
- preserve selected semantics, proof coverage and material verification tasks; record unavailable capabilities, blockers and resume conditions
- reconcile selected work done, remaining and blocked at Execution boundaries (start/resume, changes, closeout) in the existing record
- discover work via tasks → active phase/SUMMARY → compact TODO → checked implementation; history/done only by active reference

Apply Execution’s proof decision. Close satisfied source tasks before optional live/rendered checks; create no task for those unless selected. Remove infeasible inferred blockers immediately on Goal/plan repair, retaining completed proof. Keep unavailable explicitly selected live proof blocked with enabling condition and `NO_RETRY_UNTIL_CHANGE`. Never demote required proof.

Execution tasks require admitted work. Discussion may precede selection; recording, authoring and helper support grant no execution or task split. Ask one work question only for missing scope, gate, access or approval, never routing menus. Let Presentation show progress without dashboards or pauses.

### Evidence handoff and finalization

When durable docs are owed, reuse or open one finalization task before all family tasks close. Treat evidence, handoff and owner sync as steps unless owner, acceptance or resume differ. Dependencies gate final completion, not local handoff or supported interim [sync](execution-and-goal-frame.md). Keep required proof binding. Technical tasks may close after verified handoff. Reconcile completed and pending detail against source, design, proof and durable owners; verify handoff and finish last. Never empty the board to reconstruct transcripts, assume cleanup or rely on open status for persistence.

No docs due: no final task or sentinel. Never hold or close unrelated or other-session tasks. For missing evidence give the limit and resume condition; never fabricate, reset or recreate. [Governance](document-governance.md) requires role-specific synthesis, not copied logs.

### Tracking failures and synchronization

If task creation/update fails, decide whether tracking is material. Repair title, scope and phase linkage before substantial phase-backed sync/closeout. Non-material tracking gaps allow bounded research with disclosure, never skipping required durable records. Checked design, implementation and proof outrank board status for ownership and completion.

Keep only pending work under pending. Move completed detail to completed, history or linked done. Avoid counters, priority grids, task timestamps, deadlines, telemetry and per-command tasks. Sync design → runtime rule → changelog → TODO with rollover links. Late sync never replaces startup.

## Trigger Dispatch and Boundaries

- Material governed work → classify once; activate real owners only.
- Staged rollout, approval or proof → apply ordered lineage and track semantics.
- Selected execution → visible outcome, owner and gate.
- Required proof pending → stay open; optional proof does not block.
- Oversized entry → preserve first; size never permits deletion.
- Gate met → reconcile and close; successors remain unselected.

No filler phases, artifacts per step, automatic majors, orphan history, parallel design authority, edit-only closure, unchanged retries or successor scaffolding.

## Integration

[Goal authoring](goal-authoring-and-route-support.md) constructs goals; [Coding](coding-discipline.md) governs proof methods, [Routing](worker-routing-and-context.md) helpers and [Safe I/O](safe-io.md) capture.
