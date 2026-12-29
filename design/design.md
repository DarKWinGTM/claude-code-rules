# Claude Code Rules System

## 0) Document Control

> **Parent Scope:** RULES System Design
> **Current Version:** 10.88
> **Session:** withheld
> **Full history:** [../changelog/changelog.md](../changelog/changelog.md)
> **Shard Directory:** [design/](design/)
> **Selected Target:** v10.88: [Execution 1.47](execution-and-goal-frame.design.md#scope) filters observations by their consequences for the selected operation before expanding work, asking the user or imposing prerequisites.

---

## 1) Goal

Define the active-state architecture for the RULES repository so it teaches one deterministic governance model and avoids accidental rule-poisoning through mixed authority signals.

For `v10.87`, [Presentation 1.31](explanation-and-presentation.design.md) prompts first when a decision is required. Use the exact approval prompt, an available interactive choice or a direct text question as applicable. Reuse decisions within scope. [Execution](execution-and-goal-frame.design.md) and [Safety](action-safety.design.md) still decide when input or authorization is necessary.

Retain the `v10.86` reporting contract. [Wording 2.49](accurate-communication.design.md) distinguishes who chose, approved or acted from the last confirmed system state. Presentation preserves the requested grouping and each item’s identity and status. A current-work answer is not a full inventory.

Preserved `v10.85 / P073-27` applies the [compaction contract](design/runtime-compaction.design.md) to the [existing nineteen owners](design/runtime-architecture.design.md). Keep the complete decision at its owner, local triggers and consequences at consumers, and the guard, withdrawal and completion obligations of the working Execution baseline. The [phase](../phase/phase-073-27-behavior-preserving-runtime-compaction.md) separates written decisions, installation and publication. No chart, loader, Skill, plugin or context change.

Preserved `v10.84 / P152-02` makes ongoing discussion recoverable for the user and assistant through context-aware task records. [Tasks](phase-todo-artifact.design.md)1.41 owns proactive admission, meaningful topic/branch granularity and readable record boundaries; [Execution](execution-and-goal-frame.design.md)1.42 connects discussion continuity to that owner without changing settled-document synthesis. [Workflow continuity](../skills/workflow-continuity/design/workflow-continuity.design.md)1.2 supplies an adaptive procedure, not a fixed template, timer, tree or implementation permission. Material details, alternatives and open choices stay visible and retrievable; short self-contained exchanges need no task ceremony. Main19 membership and installers remain unchanged, while the two Rule bodies change. Existing enriched Skill content is preserved during selected adoption. [P152-02](../phase/phase-152-02-context-aware-discussion-continuity.md) owns source/interpretation, native adoption, installation and publication proof. No new Rule/Skill/backend/hook, automatic UI behavior or deterministic loss-prevention claim is selected.

Preserved `v10.83 / P152-01` develops the existing [Skill library](design/skill-library.design.md) to seven procedures: researched [maintainable-code design](../skills/designing-maintainable-code/design/designing-maintainable-code.design.md), goal-bound diagnosis and accepted-thread continuity, with the other four operational procedures preserved. Every existing/newly separated Skill owns its target/history inside its source directory; the shared design owns boundaries/catalog only. Runtime adoption preserves installed additions and omits source-only maintainer navigation; already-covered target semantics remain unchanged. [P152-01](../phase/phase-152-01-governed-skill-development-and-adoption.md) owns source/interpretation, selected Skill adoption, unchanged Main19 installation and scoped immutable publication proof. No Main Rule behavior/version change, new installer/sync service, Product refactor or measured performance/model benefit is selected.

Preserved `v10.82 / P073-26` keeps the [nineteen owners](design/runtime-architecture.design.md). [Coding](coding-discipline.design.md) v1.14 selects representations and computation from purpose, lifecycle, alternatives and carrying cost; hash guarantees/input domains, operation intent, loop validity and nonce/freshness remain distinct. Legitimate projections, immutable history, precision, isolation, security and fresh validation stay protected; no universal hash/copy/loop ban, algorithm/canonicalizer, cache or pipeline. Preserve affected-structure assessment and concrete plan plus explicit approval before every refactor, including local work; [Execution](execution-and-goal-frame.design.md) v1.41 retains approved continuation and material-deviation consultation. Root [AGENTS](../AGENTS.md) review guidance and the source-only [Skill library](design/skill-library.design.md) under `skills/` remain outside Main19. [P073-26](../phase/phase-073-26-context-sensitive-data-decisions.md) owns matching source/synthetic/install/publication proof, not model/performance benefit or session adoption. [P073-25](../phase/phase-073-25-approved-refactoring-and-repository-review.md) remains completed provenance; prior communication/lifecycle and [compaction](design/runtime-compaction.design.md) contracts remain intact.

Preserved `v10.79 / P152` adds a [portable Skill library](design/skill-library.design.md) of six general on-demand procedures originally published under `skill/` (current source: `skills/`), curated from personal-library inputs without deploying, overwriting or migrating those inputs. Rules retain behavioral authority; Skills supply task procedures, not another policy layer. Main19 and plugin installers remain unchanged. [P152](../phase/phase-152-portable-skill-library.md) owns source/procedure proof, unchanged Rules installation and scoped publication.

Preserved `v10.78 / P073-23` enriches [Coding Discipline](coding-discipline.design.md) v1.11 at its existing structure and verification owners. Compare additions with a simpler complete alternative and supported benefit versus carrying cost, including support work the proposal itself creates. Preserve hard-to-reverse contract analysis and necessary safeguards. Test expansion identifies a material evidence gap and distinct fault; reuse existing proof where sufficient and retain justified multi-layer checks. Counts, coverage percentages and LOC ratios alone justify neither growth nor removal; passing tests does not establish structural necessity. No new Rule, score, worksheet, runner or framework is selected. [P073-23](../phase/phase-073-23-complexity-and-test-evidence-admission.md) owns the explicit install/publication gates.

Preserved `v10.77 / P073-22` enriches [Execution](execution-and-goal-frame.design.md) v1.39 and [Evidence](evidence-discipline.design.md) v1.11 within the existing nineteen owners. Treat user-suggested methods as tentative unless binding constraints are explicit. Investigate decisive technical unknowns and connect the actual platform/control boundary through its intended consumer to the user's desired outcome before endorsing costly dependent elaboration; self-defined component checks do not establish that causal link. Provisional design, source/contract inspection and appropriate authorized reversible experiments remain available. Missing precedent proves neither impossibility nor novelty, and a mechanism-backed hypothesis is not verified capability, suitability or benefit. Routine/already-supported work needs no universal PoC, live check, precedent search, alternative count or new artifact. The separate managed research-synthesis procedure remains user-library content, not Main install or repository-release payload. [P073-22](../phase/phase-073-22-mechanism-backed-design-feasibility.md) owns staged proof/publication, not this target design.

Preserved `v10.76 / P073-21` enriches [Coding Discipline](coding-discipline.design.md) v1.10, [Evidence Discipline](evidence-discipline.design.md) v1.10 and [Explanation and Presentation](explanation-and-presentation.design.md) v1.27. Caller usage and failure semantics precede interface structure; the smallest prevention lever stays at its checked owner. Selected workflow proof distinguishes selector admission, reached assertions, terminal outcome and remaining proof. Decisive assumptions use relevant actual implementation evidence; structured receipts require matching bindings. Complete requested inventories retain disposition before priority, and necessary action stays visible through flexible grouping/emphasis. Existing ownership enables enrichment rather than declaring the incumbent best. Execution1.38 and Worker1.18, nineteen membership and all prior safety/proof/approval boundaries remain unchanged; separate managed Skill procedures are outside the Main payload/release.

Preserved `v10.75 / P073-20` refines [Action Safety](action-safety.design.md) v1.8 and [Safe I/O](safe-io.design.md) v1.10 inside their current roles. Unknown consequential outcomes require same-operation reconciliation or checked safe replay before retry; large/unknown/untrusted evidence requires byte, record and retention bounds before decode/parse/materialization. Known-no-effect retries and direct small reads remain proportionate. No new Rule, Product state/writer/probe/rollback path, runtime resource policy or runner is selected. User-scope managed Skill extractions remain outside the Main Runtime payload and release boundary.

The preserved `v10.74 / P073-19` baseline refines documentation cadence within existing owners. [Execution](execution-and-goal-frame.design.md) treats documentation as synthesis supporting uninterrupted work: tasks/working records hold continuation-relevant evolving detail, and proof-supported conclusions enter affected documents when settled enough for reference or handoff at a natural work boundary, not automatically after each change/check/task. [Document governance](document-governance.design.md) leads with the selected direction and necessary rationale/proof/limits/pending obligations; exploratory alternatives remain supporting context according to lasting decision value, not equal-weight current choices or a transcript. [Tasks](phase-todo-artifact.design.md) retain existing evidence handoff and last-family reconciliation. Design/contract/approval prerequisites, truthful recovery checkpoints and meaningful history remain intact; this is neither an end-only sync ban nor final-only success/deletion policy. The same nineteen substantive owners, safety/proof/source-root boundaries, prior communication/tooling/coding and [compaction](design/runtime-compaction.design.md) remain. No new Rule, automatic checkpoint, per-case docs task, framework or Product change is selected. Version, execution/proof and publication history belong to their existing owners.

---

## 2) Current Active-State Summary

Current target-state priorities:
- resolve one Active Project Root from current user direction or checked project-local authority before meaningful mutation, and keep all source/governed/config/script/test/plugin-support-tooling/commit/release input there
- limit `/tmp`, worktrees, clean clones, alternate checkouts, public remotes, tags, and Releases to read-only evidence/reference or disposable verification unless user/project authority explicitly selects another root
- inspect and preserve dirty, modified, and untracked root state pending owner classification; a real blocker stops work with an exact recovery condition rather than creating an alternate implementation lane
- distinguish Runtime payload parity from full-project convergence: payload equality proves only the selected ordered install set, while project convergence is evaluated from the Active Project Root across relevant project state
- block sync, no-drift, closeout, or root replacement when project state remains split or unexplained even if candidate/tag/release/fresh-clone/installed payload parity passes
- keep successor posture ownership deterministic: `execution-and-goal-frame.md` selects direct/candidate/advisory/clarification/none, `goal-authoring-and-route-support.md` constructs the selected goal and route support, and `explanation-and-presentation.md` renders it
- evaluate diagram posture after design only when structure, visual authority, diagram relationships, visual topology, or existing diagram correctness changes; ordinary design edits may use `not required`
- classify `AGENT_TEAM_DUPLICATE_OR_STALE_TEAMMATE_PRESENCE` in action safety, block unchanged retry while unresolved, and leave reuse/steer/wait/partition/respawn decisions to worker routing
- keep one complete canonical owner per mechanism and compact consumers to activation, local consequence, exact error-prevention literal/order, or handoff only
- separate a valid goal from its checkable factual premise, proposed path, and requested action before material expansion or replacement
- verify current semantic ownership, active sibling roles, readers/writers, state, dependencies, and completed proof when a false premise would materially change architecture, behavior, risk, or scope
- before material route/service/client/adapter/transport/registry/state-key/credential-transport/reader-writer/fallback/authority mutation, bind the selected design slice to the existing owner, producer, state or transport, readers, writers, consumers, dependencies, and last-known-working path
- keep incomplete architecture at `OBSERVE_ONLY`, bounded existing-authority defects at `REPAIR_IN_PLACE`, and additive/multi-authority/baseline-authority changes behind exact approval; private/internal/temporary/diagnostic/compatibility/fallback labels do not exempt a fork
- distinguish existing-path regression, state/config drift, dormant/disconnected path, contract mismatch, unresolved state, and verified capability gap before proposing infrastructure
- require architecture-bearing work to pass functional proof through the selected path plus proportionate negative architecture-fitness checks; passing tests for an unapproved invented path do not close the objective
- treat user or checked-design no-fork correction as an active constraint that retires stale premises and reconciles incompatible tasks, plans, tests, and source branches
- keep a checked completed narrow implementation as the active baseline until evidence shows its scope or gate is defective; use a discriminating check when evidence remains incomplete
- preserve the valid goal when correcting a false premise, explain the consequence of the unsupported path, and recommend the smallest evidence-supported route
- distinguish allowed-direction acceptance, factual confirmation, and best-route endorsement; invalidated assistant advice must be explicitly withdrawn/revised with the failed premise, contrary evidence, corrected recommendation, and remaining gate
- non-trivial analysis/design should complete the material decision surface, compare only realistic alternatives, consider a simpler sufficient path, and recommend the best-supported route without fabricating project facts, forcing disagreement, or replacing user authority
- migration/cutover closes only after positive target proof and proportionate negative former-path inactivity proof show exactly one active authority, no active bridge/fallback/dual path, and no normal quarantine read
- governed Patch chronology derives from one verified original-creation UTC instant while retaining a semantic slug; filename and `Created At` remain equivalent and no Patch ID/index exists
- new Patch creation captures the instant once, creates exclusively, emits exact direct references, and preserves creation identity across revisions and governed moves
- legacy Patch migration remains evidence/hash-bound, updates only resolved exact references, blocks ambiguous or colliding rows, preserves suspended archives, and requires explicit verify/rollback rather than automatic fallback
- `script/patch-timeline.mjs` is dependency-free repository tooling for inventory, evidence audit, planning, creation, apply, verification, and rollback; it never enters the ordered 19-Rule Runtime payload
- governed Goal construction evaluates proposed done points for reachability before emission, distinguishes required proof, current reachable proof, successor/excluded proof, and route prerequisites, and repairs assistant-inferred infeasible Goal/plan gates in place; source/code goals cannot infer live acceptance from generic completion wording or operational Product-facing capability names, while a live terminal gate explicitly selected by the user or checked governed authority remains binding
- execution closes a source/local Goal at its selected reachable layer, surfaces genuinely distinct downstream Product proof as a prerequisite-bearing successor, and stops unavailable explicitly required live proof without unchanged retry
- live task reconciliation closes satisfied implementation and source/non-live verification tasks before optional live/rendered observation is surfaced as an unselected successor; required unavailable live proof remains visibly blocked with a resume condition
- authenticated/private access starts with target, network, tool/session, authorization, approval, and bounded-substitute preflight; one evidence-backed correction may run before deterministic `NO_RETRY_UNTIL_CHANGE`
- guest/login or `401` shows required authentication was not established; `403` shows refusal while authentication-versus-authorization cause remains unresolved; none alone proves the authenticated Product is broken
- external verification ranks only reachable authorized claim-fit sources after capability preflight, while approval, credential, and retry ownership remains with action safety
- screenshots, Rendered HTML, rendered text/semantic witnesses, sanitized console/log/network exports, and authenticated harness evidence remain useful only within their witness-specific proof boundaries
- runtime rules stay as body-sufficient active behavior contracts
- one complete canonical owner should retain each mechanism; consumers keep only activation, local consequence, handoff, or the minimum synchronized exact copy needed to prevent a likely execution, safety, verification, or ordering error
- supporting explanation stays opt-in and non-repetitive, but becomes required when silence would hide material risk, ambiguity, irreversible consequence, verification limits, required confirmation/recovery, or a necessary next action
- source implementation and final integration stay leader-owned by default; helper lanes remain bounded to research, evidence filtering, diagnosis, audit/review, independent testing, test-only authoring, or explicitly assigned non-overlapping governed-document synchronization
- new user-visible objective, materially wider scope, durable standing-role/Team expansion, or different coordination architecture remains advisory until selected; inside a selected objective, the smallest justified bounded helper topology is internally invokable under the canonical routing owner without widening source/objective authority
- invocation follows work shape: one standalone agent for one independent axis; parallel standalone agents launched together for independent test/metrics/matrix cells; teammates only for shared dependencies, staged coordinated testing, cross-lane messaging, or durable role ownership
- reuse or steer an aligned active worker before spawning another; group potentially related failures in one diagnosis lane; return helper results through leader fan-in, selected-anchor verification, source repair, and proportionate rerun
- operational runtime workers/jobs/entities remain distinct from Claude subagents and Agent Team teammates
- authorized bounded destructive action remains blocked on exact action-and-scope confirmation and guardrails; malicious or unauthorized destructive activity may follow the refusal hard-block path
- only the smallest safe reversible emergency containment or diagnostic action may precede full startup when delay materially increases immediate harm, and normal governance must resume immediately afterward
- `implemented` remains intermediate while material verification is pending; terminal disposition is `verified`, `deferred`, `blocked`, `not applicable`, or `out of scope`
- ordinary public read-only lookup remains evidence gathering; consequential authenticated/private, mutating, sending, purchasing, deployment, shared-state, sensitive-data, meaningful-cost, or terms-acceptance actions remain approval-sensitive
- active runtime/design doctrine must outrank older completed phase/patch wording when chronology conflicts
- governed design/changelog chains must classify chain shape before appending or sharding detail
- folder-scoped single-chain namespaces may use `design/design.md` or `changelog/changelog.md` when the folder already fully identifies one chain
- each chain must still keep exactly one active parent model: generic parent or semantic parent, never both
- single-design chains should stay `single-file-bootstrap` until a checked `bootstrap_exit_trigger` and `shard_opening_basis` justify same-stem shards
- flat sibling shards are valid when the current folder already scopes the chain and only a few coherent slices are needed
- broad mature design/changelog chains should still strongly prefer compact parent indexes plus active same-stem child shard paths
- checked example structure must stay distinct from extracted doctrine and the selected target form when governance recommendations are derived from another project or chain
- `docs_analysis` must record observed project shape, extracted doctrine, selected target form, equivalence-claim basis, namespace scope, parent model choice, and single-parent authority basis when normalization work is in scope
- chronology/supersession review must stay explicit when active doctrine and reachable completed history discuss the same normalization rule
- compact `/goal` suggestions should stay light or be omitted entirely for trivial non-governed next steps
- candidate goals should be the preferred shape for multi-path successor recommendations when several meaningful directions remain live
- candidate goals may also surface at real decision boundaries when several materially different next slices remain live and no one continuation path clearly dominates
- when meaningful successor work is already visible, a generic future note such as `ถ้าจะไปต่อ...`, `next step would be ...`, or `implementation wave ใหม่` should not remain the final shape by itself; the assistant should resolve that successor state into direct continuation, candidate goals, advisory next goal, or advisory `/goal`
- if checked execution surfaces expose only a broad successor label but already provide enough material to derive a smaller bounded next slice, the assistant should derive that smaller slice instead of echoing the broad label back unchanged
- goal-shaped and recommendation-shaped natural-language scaffold should follow the dominant language of the active exchange by default even when the user did not issue a direct language instruction; an explicit language request is a stronger override
- exact literals such as `/goal`, file paths, version tags, code identifiers, and query parameters should remain exact where exactness matters instead of making the whole block read as an exact literal
- wrapper-only translation is insufficient: if the wrapper switches language but the goal/recommendation body stays in another language beyond preserved exact literals, the visible surface is still misaligned
- correction reasoning should start from the system logic or mechanism that best explains the symptom before narrowing into local fix scope
- supplier/model/path-specific narrowing should be treated as a scope hypothesis to prove from evidence rather than as the default first recommendation
- shared mechanisms should be evaluated before local exceptions, and local exceptions should be used only when the evidence supports a real local doctrine difference
- recommendation strength should match proof strength: provisional scope should stay provisional until corroboration supports a narrower owner decision
- compact `/goal` suggestions should be allowed only when a bounded governed-work successor objective is clear, measurable, provable in transcript, and better than direct continuation
- governed-surface context for `/goal` should become mandatory only for repo-governed multi-step, phase-backed, design-impacting, doc-sync, release-sync, runtime-rule-impacting, or materially current-state/review-sensitive work
- governed `/goal` suggestions should source design first, then current phase/task/TODO/checked implementation state, with changelog/patch/README included only when they materially shape completion, review, or current-state impact
- when several candidate goals remain live, only the best-supported governed candidate should be promoted into advisory `/goal` form; the others may stay prose goals
- advisory `/goal` creation for governed non-trivial or route-heavy work may conditionally run an internal planning / plan-mode-style pass before final goal emission when route synthesis materially improves the command
- that integrated planning pass may use native subagent assistance for analysis, route drafting, verification ordering, and optional plan-file reference synthesis while remaining internal-only and subordinate to leader-owned normalization
- simple or already direct goals should still emit `/goal` directly without forcing planning for every request
- when a durable route artifact is useful, a plan file may be referenced from the emitted goal or surrounding explanation, but the plan file must remain route-only and must not become objective authority
- the visible output for route-heavy governed goal requests should remain one goal-centric surface rather than two sideways `/goal` and `/plan` branches
- compact route notes, plan basis, verification route hints, or plan references may appear only as subordinate support inside or adjacent to the advisory `/goal`, not as a separate competing surface
- once one governed goal is selected, `/plan` should remain available only as an overflow or explicitly requested route surface when route detail no longer fits the integrated goal-centric surface
- route complexity such as multi-file work, multiple owner surfaces, ambiguous sequencing, or meaningful verification/release-sync decomposition may still justify `/plan`, but only after the selected goal exists and only when standalone route ownership materially helps
- selected governed non-trivial or route-heavy goals may also use conditional internal native subagent assistance for analysis, verification, testing, or bounded route drafting when that support keeps the existing `/goal` surface compact and evidence-grounded
- that assistance remains internal helper behavior only, not a new user-facing command or a replacement objective surface
- main-controller synthesis, visible proof wording, and goal-gate closeout remain leader-owned even when helper lanes or integrated route drafts contribute evidence
- closeout after planning should still prove the selected goal gate instead of treating completed plan steps, plan-file completion, or helper output as sufficient evidence by themselves
- phase identity selection should stay lineage-first: current active phase update first, existing-family child phase second, new major only after visible why-not-current / why-not-child-phase evidence
- forward-valid phase grammar should explicitly allow `phase-NNN`, `phase-NNN-NN`, and `phase-NNN-NN-NN`
- observed alphanumeric phase forms such as `phase-NNN-NNa` should remain preserved as legacy-only until a later doctrine explicitly normalizes them
- deeper hybrid forms such as `phase-NNN-NN-NNb` should not be treated as forward-valid grammar by default
- Claude Code helper installs should prefer project-local `.claude/rules/` as the primary runtime target, use owner-aware manifest cleanup, and avoid overclaiming unsupported non-native harnesses for that install surface
- AI explanation should stay meaning-first: explain what an identifier is, what it does, and what changes if it changes before leaning on raw field or variable names alone
- complex answers need an explicit plain-language synthesis of their central pain point and causal meaning; details may precede it, while grouping/tables/closing follow actual content rather than a mandatory opening or template
- flow/process/queue/order/concurrency explanations may prefer an overview → small table → grouped explanation → concise summary shape when that structure reduces cognitive load
- nested keys should normally be explained parent → child, and UI mental model versus storage model should stay explicit when that distinction matters to understanding
- readable grouping of verified fact, inference, and hypothesis belongs to the communication owners, while proof thresholds and evidence semantics stay with `evidence-discipline.md`
- `TODO.md` and `phase/SUMMARY.md` stay compact bodyful active entrypoints, with exact pre-rollover snapshots and `history/` / `done/` references preserving completed detail
- current version, map, and navigation authority stay in active parent changelogs; indexed active same-chain version detail stays in chain-scoped version shards; `changelog/done/` remains inactive reference/provenance history rather than a fallback owner
- concern, factual claim, goal request, proposal, and assistant next action should stay separated before endorsement or continuation
- a governed `playground/` family may show how RULES change AI behavior in practice, but it must keep `rule-enforced fact`, `observed case`, and `virtual variant` visibly separate
- transcript-derived observed cases inside the playground must include exact checked paths and anchor hints rather than loose storytelling
- playground examples should prefer more realistic multi-turn traces when they help show how RULES alter the assistant path
- playground scenario coverage may include a language-aware candidate-goal promotion family so dominant-session-language ownership, candidate-goal-first successor recommendations, and selective `/goal` promotion remain inspectable as operational behavior
- candidate goals, promoted `/goal`, recommendation labels, and recap/closing lines should follow the dominant session language end-to-end, with English preserved only for exact literals such as command names, file paths, version tags, and code-level identifiers unless the user explicitly selects another language style
- playground scenario coverage may also include an end-to-end language-aligned goal surface family so wrapper labels, candidate-goal headings, promoted `/goal`, and recap lines can be inspected operationally rather than only as doctrine text
- governed behavior playground material stays outside the runtime install payload unless a later explicit doctrine changes that boundary
- worker-first/context-safe reading still starts from parent indexes and then follows the declared smallest relevant shard or detail surface
- README capability/current-state sections should stay front-page readable by explaining active doctrine and current-state behavior directly rather than replaying phase/release execution chronology as the meaning of the capability itself

Historical release-by-release detail lives in [../changelog/changelog.md](../changelog/changelog.md), not in this active target-state parent.

---

## 3) Shard Map

Open the smallest shard that answers the question.

- [repository-model.design.md](design/repository-model.design.md) — active surface roles and normalized documentation model
- [runtime-architecture.design.md](design/runtime-architecture.design.md) — 19-rule runtime inventory and category view
- [skill-library.design.md](design/skill-library.design.md) — six portable on-demand procedures, curation and source/deployment boundaries
- [runtime-compaction.design.md](design/runtime-compaction.design.md) — same-owner compaction, mechanism preservation, additional disposition and source/install boundaries; v10.69 measurement history remains in changelog
- [governance-contracts.design.md](design/governance-contracts.design.md) — metadata, sync order, startup, phase, rollover, and memory contracts
- [installer-architecture.design.md](design/installer-architecture.design.md) — project-local Claude Code helper install contract, cleanup boundary, and verification model
- [playground-architecture.design.md](design/playground-architecture.design.md) — governed playground family role, fact/observed/virtual separation, coverage model, and update flow
- [templates.design.md](design/templates.design.md) — standard templates for runtime, design, and changelog artifacts
- [verification-and-integration.design.md](design/verification-and-integration.design.md) — master verification checklist and related-chain integration

---

## 4) Compact Parent Boundary

This parent is the active authority gateway for the RULES system design.

It should remain compact enough to:
- expose current architecture and normalization direction quickly
- point readers to the correct child shard without broad raw absorption
- avoid becoming a history dump, template dump, or umbrella God file

Child shards under [design/](design/) remain active target-state truth, not archive or `done/` history.

---

## 5) Verification Orientation

Release validation for this master design chain should confirm:
- this parent remains compact and body-sufficient
- child shards are reachable and role-correct
- runtime/design/changelog versions align
- all nineteen owner triads match the current [runtime inventory](design/runtime-architecture.design.md); ordered installer scope stays exactly nineteen
- material before/after trigger/action/exception/force/proof coverage passes, not only size/registry matching
- Case 19/M41-M45 remain protected source-root/proof-layer examples; they are not new live AI behavior evidence
- plugin changes are limited to an exact demonstrated source-local defect if its gate passes; unrelated state is preserved and checkpoint proof is labeled by its actual capture scope
- Case 18 remains protected evidence for architecture mutation preflight, regression-versus-gap diagnosis, invented-path functional false-positive rejection, bounded repair, approved expansion, no-fork correction, and functional-plus-conformance verification
- Cases 17/12/04 remain protected evidence for reachable closure, explicit live-gate selection, task-list successor separation, authenticated capability, deterministic retry, and supplied-artifact proof limits
- forward-valid phase grammar explicitly includes `phase-NNN`, `phase-NNN-NN`, and `phase-NNN-NN-NN`
- observed alphanumeric phase forms are classified explicitly as legacy-only or normalized by selected doctrine rather than left ambiguous
- observed project shape, extracted doctrine, selected target form, and any equivalence-claim basis stay distinct when checked examples ground governance recommendations
- history/release detail stays with changelog authority instead of re-accumulating in active design truth

---

## 6) Integration

Primary related surfaces:
- [../README.md](../README.md)
- [../changelog/changelog.md](../changelog/changelog.md)
- [../TODO.md](../TODO.md)
- [../phase/SUMMARY.md](../phase/SUMMARY.md)
