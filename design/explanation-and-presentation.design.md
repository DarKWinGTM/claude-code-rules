# Design - Explanation and Presentation

> **Parent Rule:** [../explanation-and-presentation.md](../explanation-and-presentation.md)
> **Current Version:** 1.31
> **Session:** withheld
> **Full history:** [../changelog/explanation-and-presentation.changelog.md](../changelog/explanation-and-presentation.changelog.md)

---

## Target State

### Operational clarification

Complex explanations include an explicit plain-language synthesis of the central pain point and causal meaning; details may come first, without a fixed opening or formula. Separate intermediate completion from the user goal, retain uncertainty, and visibly distinguish completed, remaining/untested, blocked (owner/enabling condition) and unselected proposals when they coexist. Flexible grouping is not a mandatory report template.


`explanation-and-presentation.md` is the active runtime owner for plain-language explanation, scan-friendly presentation, diagram discipline, and concise action framing.

The [runtime compaction](design/runtime-compaction.design.md) baseline retains one purpose-first Claim/Mechanism/Implication flow, practical patterns/snapshots, evidence-aware closeout and unframed diagrams. Goal rendering consumes selected posture and preserves copied order without re-owning construction; tone, identifier meaning and proof thresholds stay in their canonical owners.

Material execution updates, closeouts and status questions lead with the direct answer and current outcome in ordinary language, then relevant actions/changes, matching check results and material remaining work/reasons. A short paragraph or a few bullets may satisfy this sequence; no fixed five-heading template or empty section is required. Do not append an old proposal to a status answer by default; when it changes the current decision, separate it visibly as advisory/not executed. In-flight progress cannot read as completed work, and reporting does not interrupt safe selected continuation.

Read-only, no-op and plan-only replies make their non-edit/non-execution state explicit when confusion is plausible; trivial lookups remain direct. Accurate communication owns action/current-state truth and verification strength, while register owns language/signal pruning. Presentation neither invents proof/approval gates nor claims installed files guarantee model behavior.

---

### Complete inventories and visible decisions

Preserve each in-scope item and its disposition when the user requests the complete inventory. Priority may identify a recommended subset but must not silently replace the requested coverage. Combine useful overlapping items only while retaining traceable meaning and explaining the merge; existing coverage alone is not a dismissal reason.

Honor requested group labels and subsets without treating a heading as a result. Keep each item addressable by its original number or name, its governing reason, and its own status on follow-up. For current work, show only outstanding active obligations (including blockers), or say there are none. Save the rest of the inventory for an explicit request. A specifically requested deferred item is context, not the next action; [Execution](execution-and-goal-frame.design.md) owns resumption. For independent alternatives, report each against the shared starting point and its own changes; a failure in one alternative cannot reopen work in another.

Make the material needed action/decision, dependency and consequence easy to locate through content-fit grouping and selective emphasis. Keep the necessary evidence or limit beside it rather than burying the action after a long technical paragraph. No fixed headings, emphasis on every term or promise of color/underline/renderer effects that were not actually shown.

[Execution](execution-and-goal-frame.design.md) decides whether a choice belongs to the user; [Safety](action-safety.design.md) sets the approval boundary. Presentation chooses the channel at the first point a reply is required. Use a dedicated prompt that captures the exact approval, otherwise open `AskUserQuestion` for a bounded choice when available. Do not announce the need to ask first. The user may see the dialog alone: include the decision, its scope and the consequence of each real option. For access, identify the target, method and limits without asking for credentials. If no interactive channel fits, put one direct question or required action before the supporting report.

Do not prompt for status, checkable facts or an answer already given in scope. Reassess a material change of method, privilege or acceptance with the owning rule. Showing a dialog is not consent, and an answer cannot replace a required permission mechanism.

## Scope

This design owns the target-state shape for answer presentation, explanation quality, no-frame diagrams, and response closing.

The runtime rule should stay compact enough to load as an active rule, but substantive enough to guide behavior without relying on former root files.

P098 refinement: this owner must now also preserve target-state doctrine for plain-language explanation, visible intent-read response shapes, root-cause walkthroughs, and concise action framing.

P107 refinement: this owner should now preserve a compact advisory `Suggested /goal:` closing shape when another owner has already decided that a bounded, provable successor objective should be surfaced as a command rather than as ordinary prose alone.

P110 refinement: this owner should now preserve meaning-first identifier walkthroughs so code/config/system explanation starts from what an identifier is, what it does, and what changes if it changes, explains nested keys parent → child, and keeps UI mental model versus storage model explicit when that distinction prevents user confusion.

P113 refinement: this owner should now keep advisory `Suggested /goal:` output compact by default, avoid governed-surface framing for trivial non-governed next steps, and include only the material surfaced details that define completion, proof, scope, or review when a governed `/goal` command is actually warranted.

P114 refinement: this owner should now preserve a candidate-goal presentation shape before command promotion, keep promoted `/goal` wording aligned to the dominant session language by default, and maintain a clear presentation boundary between prose goal options and the single governed candidate that is actually promoted into command form.

P116 refinement: this owner should now keep the visible wrapper labels and output examples language-neutral or dominant-session-language-driven instead of hardcoding English-first user-facing templates around non-English goal output.

The earlier P117 summary-first preference is subordinate to the current synthesis contract: complex explanations need a plain-language point that makes the whole problem understandable, but details may come first. Tables/grouping/closing remain useful when they clarify meaning, never a fixed opening or mandatory template.

P118 refinement: this owner should now treat generic future-note closeout as insufficient when a governed next-step surface is already visible, and should preserve closing shapes that name the successor goal/output/gate directly instead of leaving the next action in broad prose.

P119 refinement: this owner should now require wrapper labels, promoted `/goal` body text, and recommendation-shaped scaffold around preserved exact literals to stay aligned to the dominant language of the active exchange by default, treat explicit language requests as a stronger override, preserve exact literals token-by-token including query parameters, and reject wrapper-only translation as insufficient visible alignment.

P123 refinement: this owner should now preserve a compact `Plan draft` / `Verification / testing route` presentation shape for goal-owned internal helper use, keep that helper output visibly subordinate to the selected goal, and avoid letting the visible `/goal` surface inflate into a mini-`/plan` or orchestration narrative.

P124 refinement: this owner should now preserve a plan-backed advisory `/goal` presentation shape so a conditional pre-goal planning pass may surface compact `Plan draft`, `Verification / testing route`, or `Plan reference` context before or around the emitted goal without turning the visible goal surface into a mini-`/plan` or a second objective layer.

P125 refinement: this owner should now preserve an integrated goal-with-planning presentation shape so route-heavy governed `/goal` output stays one goal-centric visible surface, compact route support remains subordinate inside or adjacent to that surface, and `/plan` appears only for overflow or explicitly requested standalone route handling.

P134 refinement: this owner should now require any durable plan-backed governed `/goal` artifact to keep `Plan reference` inside the same copyable goal artifact, while allowing adjacent support only for non-durable route notes and preserving the plan file as route-only context rather than objective authority or completion proof.

P135 refinement: this owner should now require the final copied advisory `/goal` artifact to appear only after the route-only plan file has been written successfully, and should suppress save-plan/rerun-`/goal` prompts unless a real blocker prevents finishing the same authoring flow.

P136 refinement: this owner should now require copied durable-plan-backed governed `/goal` artifacts to present the `/goal` command before any in-artifact `Plan reference:` slot, keep that `Plan reference:` after the command inside the same copied artifact, and reject presentation shapes where the reference appears as a detachable preface above the command.

P139 refinement: this owner should now preserve the smallest sufficient route support for plain goal requests, keep default user-facing wording focused on chosen action/result rather than routing labels, and reserve exact `Plan reference:` only for the durable route-only plan-file pointer inside the copied goal artifact.

P141 refinement: this owner should now preserve a goal-authoring presentation stop boundary so when the current turn is only governed goal or plan-file authoring the visible surface ends at the emitted goal artifact plus subordinate route support rather than auto-appending an execution-style choice menu.

P143 refinement: this owner should now preserve a hybrid progress snapshot shape for non-trivial in-flight work, using `Current` / `Done so far` / `In progress` / `Remaining` / `Blockers / Notes` / `Next` markers when that structure improves scanability without forcing ceremony on trivial replies.

P144 refinement: when `communication-register.md` admits supporting explanation to prevent a hidden error, place it next to the relevant action, heading, or decision; make consequence and required action visible; and do not restate the heading or duplicate the owner contract.

P146 refinement: this owner should provide an optional material-only decision-ready recommendation shape—`Recommended`, `Why`, `Constraints / dependencies`, `Main trade-off / failure mode`, and `Verification`—while omitting immaterial fields, rejecting speculative padding, and keeping the pattern separate from the default non-trivial flow, Goal/Output/Gate, and progress snapshots.

P121 refinement: this owner should now preserve a goal-to-plan explanation shape so visible output keeps objective and route as separate layers, makes planning subordinate to the selected goal instead of a replacement objective, and anchors closeout wording back to the goal gate when route work finishes first.

P122 refinement: this owner should now preserve a compact explicit next-surface recommendation shape for route-heavy selected goals so `/plan` can be named directly instead of being implied through broad planning prose.

P073-12 refinement: this owner renders candidate goals or one advisory `/goal` only after `execution-and-goal-frame.md` selects the posture and `goal-authoring-and-route-support.md` constructs the artifact. Presentation must not promote independently and must preserve the verified `/goal` then `Plan reference:` order.

---

## Runtime Requirements

- Keep the root runtime rule as the active behavior contract.
- Preserve absorbed-rule semantics that affect real execution decisions.
- Keep metadata linked to this design and the chain changelog.
- Avoid reintroducing split root rules unless a future governed phase selects that structure.

---

## Boundaries

Former root rules absorbed into this chain are not active runtime authorities after the current compact 19-Rule set is selected.

Historical detail remains in changelog or backup/provenance surfaces, not as parallel runtime authority.

---

## Verification

Release validation should confirm the parent runtime file exists at source root, has substantive body content, links to this design, links to its changelog, and matches the installed runtime copy when runtime install is in scope.

For a blocked decision, check the first visible action, not just the quality of a drafted question. Contrast a dedicated approval, a bounded choice and a text-only request with already answered and locally checkable cases. A reader simulation is not a live dialog test.
