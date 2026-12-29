# RULES Phase Summary

> **Current Version:** 2.39
> **Target Design:** [../design/phase-todo-artifact.design.md](../design/phase-todo-artifact.design.md) v1.42
> **Session:** withheld
> **Status:** Main [v10.88 release source](../changelog/changelog/v10.88-operation-relevance.changelog.md#version-1088) follows [v10.87](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.87). The v10.84 native-board readback limit is unchanged.
> **Full history:** [../changelog/changelog.md](../changelog/changelog.md)
> **Daily History:** [history/2026-08-10.md](history/2026-08-10.md); [history/2026-08-09.md](history/2026-08-09.md); [history/2026-05-16.md](history/2026-05-16.md); [history/2026-05-08.md](history/2026-05-08.md)
> **Pre-Rollover Snapshot:** [history/2026-08-09-pre-rollover-SUMMARY.md](history/2026-08-09-pre-rollover-SUMMARY.md)
> **Completed Detail:** [done/released-phase-summary-archive.md](done/released-phase-summary-archive.md); [done/](done/)

---

## Current Purpose

This file is the compact active roadmap/index. Start here for current execution state; follow history/done or dedicated phase files only when detailed provenance, rollback, or completed-release evidence is needed.

---

## Active Phase Roadmap

### Active Slice

No new phase is selected. The [v10.88 task relevance](../changelog/changelog/v10.88-operation-relevance.changelog.md#version-1088), [v10.87 interactive decision](../changelog/changelog/v10.87-interactive-decisions.changelog.md#version-1087) and [v10.86 reporting](../changelog/changelog/v10.86-status-and-item-reporting.changelog.md#version-1086) updates are separate from the latest completed phase. [P073-27 / v10.85](phase-073-27-behavior-preserving-runtime-compaction.md) reduced Main19 by 15,177 characters (8.28%) under the [compaction contract](../design/design/runtime-compaction.design.md). Paired decision checks, all 51 Runtime tests and the Linux installer fixtures passed. The user installation matched all 19 files and the ordered manifest. The 26-file total still exceeds the warning threshold.

[P152-02 / v10.84](phase-152-02-context-aware-discussion-continuity.md) passed source/procedure, selected native adoption, Main19 installation and immutable publication gates. Tasks1.41, Execution1.42 and workflow1.2 make task records useful shared discussion memory while preserving implementation authority. The separate receipt's public/installed readback passed, but final Task10 update acknowledgment was followed by missing-task/empty-list readback; native-board administrative closure is unverified under the [child's scoped limit](phase-152-02-context-aware-discussion-continuity.md#native-board-administrative-readback-limit). The immutable source tag remains unchanged. Completed [P152-01 / v10.83](phase-152-01-governed-skill-development-and-adoption.md) and its preservation limits remain provenance. RAM/OOM Task32 stays paused; companion plugin/config, Product work and hosted PR remain excluded.

The earlier six-Skill governance23/23 and [P152](phase-152-portable-skill-library.md)/[P073-26](phase-073-26-context-sensitive-data-decisions.md) receipts remain preserved provenance, not rewritten acceptance. The [library owner](../design/design/skill-library.design.md) and local Skill designs retain target truth; the child owns this wave's proof and limits.

### Latest Verified Slice

- **P152-02 / v10.84:** [Context-aware discussion continuity](phase-152-02-context-aware-discussion-continuity.md) refines Tasks1.41, Execution1.42 and workflow1.2 for readable shared discussion memory without fixed task ceremony or implementation permission. Source82/82, both Linux fixtures, full-draft baseline/candidate interpretations and actual task readback passed without a causal-benefit claim. Selected managed native adoption preserves enriched content; actual Main19/manifest bytes/modes and other-owner/global preservation passed. Exact20-path source `2c05f484b716370d7cfa33a3478513b740d18b02`, immutable annotated `v10.84`, atomic non-force publication, latest [Release](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.84) and64-path fresh-public source bytes/Git modes are verified. Finalizer10 owns this separate receipt's publication/readback without moving the tag. Unrelated work remains unpublished; no successor, reload, deterministic retention, native Windows or whole-project claim.

- **P152-01 / v10.83:** [Governed Skill development/adoption](phase-152-01-governed-skill-development-and-adoption.md) delivers seven Skill-local chains, researched code-design1.0 and diagnosis/continuity1.1; external REA remains unchanged. Source77/77, Linux native fixtures, paired interpretations and bounded source review passed without a causal benefit claim. Native create+diagnosis patch/readback preserve enriched root content; unchanged Main19/manifest parity passed with the missing complete preflight snapshot recorded. Exact33-path source `c14f7928be8810e7bbdd8c777f6ab7b387410ee7`, immutable `v10.83`, atomic non-force publication, latest [Release](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.83) and60-path fresh-public bytes/Git modes are verified. Existing finalizer7 owns this separate receipt and its follow-up publication without moving the source tag; unrelated work remains unpublished. No successor, full-session reload, native Windows or whole-project convergence claim.

- **P073-26 / v10.82:** [Context-sensitive data decisions](phase-073-26-context-sensitive-data-decisions.md) enriches Coding1.14 at its existing owner; purpose/lifecycle/alternatives, hash guarantees/inputs and loop validity preserve legitimate copies/history, security and fresh checks. Node65/65, native Bash fixtures, seven guided synthetic decisions, bounded review and actual Main19/manifest parity passed with six other-owner target entries unchanged. Exact13-file source `e3ef0b61b0bf33faeee5d8a0269e4ff621be661b`, immutable annotated `v10.82`, atomic non-force publication, latest [Release](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.82) and fresh-public36-file byte/Git-mode proof passed. [Receipt boundary/limits](phase-073-26-context-sensitive-data-decisions.md#installation-and-publication-receipt) separate this later six-document record from source-tag parity; no model/performance/adoption/Windows/hosted claim.

- **P073-25 / v10.81:** [Approved refactoring and repository review](phase-073-25-approved-refactoring-and-repository-review.md) delivers Coding1.13/Execution1.41, root AGENTS guidance and source-only `skills/`. Node61/61, native Bash fixtures, eight full-Main19/four AGENTS guided decisions, selected source review, actual Main19/manifest parity and scoped preservation passed. Exact33-file source `f6b003ccb30bf1f910f1dee549d104b212e70ca5`, immutable annotated `v10.81`, atomic non-force publication, latest [Release](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.81) and fresh-public50-file byte/Git-mode proof are verified. [Receipt and exclusions](phase-073-25-approved-refactoring-and-repository-review.md#installation-and-publication-receipt) separate the later six-document receipt from source-tag parity; no hosted/model/adoption claim.

- **P073-24 / v10.80:** [Runtime clarity/lifecycle/compaction](phase-073-24-runtime-clarity-lifecycle-compaction.md), source `9c76f5600ce5b5d607b4c0169809ef418e4c7650`, then-latest Main [Release](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.80), coordinated plugin0.9.43 non-latest Release and103 selected public byte/mode checks are verified. Runtime19 net reduction9.86%; source/install/synthetic/adoption layers remain distinct.

- **P152 / v10.79:** [Portable Skill library](phase-152-portable-skill-library.md) ships six general on-demand procedures and four references under `skill/`, separate from Main19/plugins. Node70/70, both installer fixture suites on Linux, twelve bounded candidate distinctions, actual unchanged Rules installation and preservation passed. Exact21-path source commit `d335a14fdef2225e3999b5a1ea4496063698f8d0`, immutable annotated `v10.79` object `67949d99ce7952f86f3f7010f0f1b003bc85ee99`, atomic non-force master publication and [Release](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.79) are verified. Fresh-public44-path bytes/Git modes and exact source/tag/tree identity passed without executing downloaded code. Tasks11/12 handed proof to finalizer13; later receipts leave the tag immutable. Personal Skills/unrelated work are preserved; no Skill deployment, causal AI benefit or successor claimed. [Target design](../design/design/skill-library.design.md), [history](../changelog/changelog/v10.79-portable-skill-library.changelog.md); Patch not required.

- **P073-23 / v10.78:** [Complexity and test-evidence admission](phase-073-23-complexity-and-test-evidence-admission.md) enriches Coding1.11 at its existing two owners, preserving necessary safeguards and distinct-fault test layers. Node54/54, bounded semantic review, native Linux fixtures, source preservation/references and actual root Main19 parity passed with other18/protected6 unchanged and no quarantine. Exact13-file source commit `59ae04bfb6627cbf4d796ff0140b83c017bfc1c7`, immutable annotated `v10.78` tag object `592e05f9dac9c5c3028aa34d04a086f1f5f240f7`, atomic non-force master publication and [Release](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.78) are verified. Fresh-public33-path byte/Git-mode checks and one isolated Main19 install passed through the trusted canonical installer. Tasks1/2 handed proof to finalizer3 before closure; this later receipt does not retag or change Runtime/install semantics. No new Rule/runner/CPU-RAM/hook/plugin/Skill or successor is selected; authored virtual cases/text checks do not establish model behavior. [History](../changelog/changelog/v10.78-complexity-and-test-evidence-admission.changelog.md); Patch not required.

- **P073-22 / v10.77:** [Mechanism-backed design feasibility](phase-073-22-mechanism-backed-design-feasibility.md) enriches Execution1.39/Evidence1.11 and a separate existing user Skill. Source/guidance, actual root Main19 installation, scoped publication and fresh-public proof are verified: source commit `32dc030ddc09fad4f20df6506a68b256764450be`, immutable `v10.77` tag object `ab49007d63d90cee5a0f17c08cfbe704b6783a3e`, non-draft [Release](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.77), selected nineteen-path public bytes/Git modes and one isolated Main19 installation. Separate managed Skill admission/landing now also passed through native update plus a corrective transcription patch; exact final parent/reference, managed records,125 unrelated files and129 original modes were checked. Main withdrew the overstrict absolute exclusive-window blocker after the user's correction; fresh preflight found no conflicting intent or sweep candidate, not a universal absence of races. Later receipt documentation does not retag or change Runtime/install semantics. Tasks1–3 handed proof to the same last finalizer before closure. [History](../changelog/changelog/v10.77-mechanism-backed-design-feasibility.changelog.md) and the prospective [Patch](../patch/2026-10-26T20-02-55Z--mechanism-backed-design-feasibility.patch.md) own version/review detail. Earlier slices stay closed; no new major, plugin/config action, successor or causal AI-benefit claim.

### Latest Completed Slice

- **P073-21 / v10.76:** [Owner-aligned workflow enrichment](phase-073-21-owner-aligned-workflow-enrichment.md) closes the selected complementary pstack enrichment at existing Coding1.10/Evidence1.10/Presentation1.27 owners, with Execution1.38/Worker1.18 and Main19 membership unchanged. Written15/15 within Node47/47, native Linux fixtures, candidate A–Q synthetic interpretation, four separate managed Skill landings, actual Main19 installation/preservation, atomic non-force source/tag publication, non-draft/non-prerelease [Release](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.76), fresh-public selected23-path payload and isolated exact19 installation passed in scope. Baseline contamination in A/C/H/L and missing managed pre-drain orphan-sweep precheck remain explicit limits; no causal model benefit, session reload, Windows OS, repeated stability or whole-project convergence claim. No successor selected; unrelated dirty state remains unpublished. [History](../changelog/changelog/v10.76-owner-aligned-workflow-enrichment.changelog.md) and [Patch](../patch/2026-10-24T18-36-22Z--owner-aligned-workflow-enrichment.patch.md).

- **P073-20 / v10.75:** [Operation outcome and bounded input](phase-073-20-operation-outcome-and-bounded-input.md) refines Action Safety1.8/Safe I/O1.10 in the existing P073 owner/install family. Focused written-contract baseline failed for four missing contracts; final six checks pass. Node38/38, Bash/PowerShell fixtures on Linux, selected source preservation and exact runtime19 parity passed with other17/protected5 unchanged/no quarantine. Full19 A–L before/candidate synthetic interpretations conform12/12 each. Managed Skill extractions and parent absorption verified separately. Source commit `87c5ef3462d04de5be70fd941d8263c7548cff67` and immutable annotated tag object `afc3b0dbe7e8cc5b7ce106c7876750cb158a5e5d` were atomically non-force fast-forward published; [Release](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.75), remote identity, fresh public tree/selected21-path payload and isolated Main19 installation passed. The tagged pre-publication record stays immutable; this receipt records actual later proof. The [prospective Patch](../patch/2026-10-21T14-40-02Z--operation-outcome-and-bounded-input.patch.md) owns before/after review; nineteen-owner membership and unrelated dirty state remain protected. Managed Skills are a separate user-scope gate, not release payload. No successor selected.

### Latest Verified Follow-up

- **P073-19 / v10.74:** [Settled synthesis without work interruption](phase-073-19-docs-sync-and-task-handoff.md#v1074-follow-up-settled-synthesis-without-work-interruption) refines Execution1.38/Documents1.23 in the same phase/output/proof/recovery family. Task/working records support evolving details; documents synthesize settled conclusions without interrupting work and lead with the selected direction rather than all experiments. Task policy1.39 and proof/prerequisite/history boundaries stay intact. Source conformance/triads/history/references, A–H synthetic interpretation and Linux/Bash fixtures passed. Actual Main19 bytes/modes/body/ordered-manifest parity passed; other17 and protected runtime/global entries remain unchanged, no quarantine. Tasks1/2 handed evidence to final task3 before closing. Source commit `201ca64b46e34a13e472c2392a02a86c5dfb893b` and immutable annotated tag object `4ca8c7434c56b4790a5c803a1655eeeb346dc122` were atomically non-force fast-forward published; remote identity, [Release receipt](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.74), fresh public tree/selected14-path Git-mode payload and isolated exact Main19 installation passed. The tagged pre-publication snapshot stays immutable; this receipt supplies post-commit proof. No successor is opened; no model/session-reload/task-retention/Windows/whole-project claim. No new Rule/checkpoint/checklist/phase/Patch/diagram or plugin scope.

### Preserved v10.73 Verified Follow-up

- **P073-19 / v10.73:** [Interim sync and final reconciliation](phase-073-19-docs-sync-and-task-handoff.md#v1073-follow-up-interim-sync-and-final-reconciliation) reuses the same phase because outcome, two owners, proof and recovery fit. Execution1.37 permits supported interim updates without per-attempt interruption; Tasks1.39 keeps handoff substeps local and reuses the last-family finalization gate. Source conformance/history/triads/references, A–F synthetic semantic walkthrough and Linux/Bash fixtures passed. Actual Main19 bytes/modes/body/ordered-manifest parity passed with other17 and protected runtime/global entries unchanged; no quarantine. Tasks9/10 handed evidence to final task11 before closing. Source commit `41fcec7529d629b557572da792e1b53205e9e756` and immutable annotated tag object `4349aa6427a5f96f414be40bb496ff6c6e2892db` were atomically non-force fast-forward published; the [Release receipt](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.73), remote identity, fresh public tree/selected14 paths and isolated exact Main19 installation passed. The tagged pre-publication record stays immutable; this receipt supplies actual post-commit proof. v10.72 below is preserved baseline; no successor is opened. No new Rule, phase, retention hook, Patch or diagram; no model/session-reload/task-retention or whole-project claim.

### Preserved v10.72 Source/Install/Publication Baseline

- **P073-19 / v10.72:** [Docs cadence and task-evidence handoff](phase-073-19-docs-sync-and-task-handoff.md) — source/install and full publication verified.
  - Six existing owners clarify prerequisite-aware docs cadence, real evidence-before-last-closure handoff, affected-owner synthesis, factual codebase challenge, user/peer recipient clarity and project-owned tooling versus bounded probes. Main19 membership remains unchanged; no new Rule/framework/Product action.
  - Candidate21 synthetic decisions conform; baseline20 conform and S3a partially specifies ordering. Linux/Bash fixtures, exact19 installed parity, thirteen unchanged and other-owner/global preservation passed. This is not causal model-effect/current-session reload or whole-project proof.
  - One real final task received completed/pending source/install evidence before closure. Full publication includes the Main10.69–10.71 baseline and excludes plugin/support/global/shared/additional and unrelated shared-file hunks. Release commit `d6f6dec8c8c4cad8d2e790bc79f2d22967ef1e12`, immutable annotated tag object `24e00938201207ba4d28ebb9fef59d9af31a980a`, exact public77 payload and fresh disposable Main19 installation passed. The non-draft/non-prerelease [Release receipt](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.72) records actual proof.
  - Same P073 family sibling; current P073-18 cannot absorb this distinct outcome. Diagram/Patch: not required. Existing density repair stays visibly deferred, not a broad rewrite.

### Prior Completed Source/Install Slice

- **P073-18:** [Evidence-led coding workflow](phase-073-18-evidence-led-coding-workflow.md) — bounded source/install/docs scope verified, unpublished.
  - Output: coding1.8 and execution1.35 teach behavior/fact/data/owner/lifecycle understanding before conditions/mechanisms, dependency-shaped work/proof and safe canonical reuse/state/persistence; no fourteen-rule or additional set.
  - Source/install proof: fourteen clause checks, nine safeguards, twelve virtual scenarios, both installer fixture suites and root19 bytes/modes/metadata/body/manifest passed; other17/shared/global/additional2 unchanged. Main19:177,387 characters (+2,512/about1.44%).
  - User order: source → matching tests → root installation → one final docs sync. Final triad/history/reference/protection/scoped-diff checks passed; task8 closes this bounded gate. Current-session/model-effect and publication are excluded.
  - Lineage: sibling in the existing P073 runtime-owner/install family. Patch/diagram/new additional: not required. Prior results/history and exact recovery remain in linked children.

### Latest Completed Source/Install Slice

- **P073-17:** [Action reporting clarity](phase-073-17-action-reporting-clarity.md) — bounded source/install scope verified; unpublished.
  - Output: three existing communication owners explain actual actions/results/checks/material remainder, put current plain-language outcomes first and avoid mandatory report headings or old-proposal attachment.
  - Gate passed: doctrine/twelve virtual examples, triad/history/reference/body/mode checks, both installer fixture suites, exact19 source→root bytes/modes/manifest and unchanged16/additional2/shared/global/unrelated source. Main19 is 174,875 characters (+2,060 from the before snapshot).
  - Lineage: sibling in the P073 runtime-owner/install family, not a new major or a reopening of P073-16. Patch/diagram: not required.
  - Tasks23/24 close at the bounded source/install gate; no successor is selected. Original runtime20 recovery snapshots are outside Rules discovery. Publication and current-session/model-effect proof remain unselected.

### Earlier Completed Source/Install Slice

- **P073-16:** [Proportionate runtime compaction and additional convergence](phase-073-16-proportionate-runtime-compaction-and-additional-convergence.md) — bounded source/install scope complete; unpublished.
  - Output: compacted the same body-sufficient Main19, preserved reasoning/closure and safety boundaries, evaluated original JSONL evidence, and removed only approved redundant trials after Main parity.
  - Gate: material clause/exception coverage, metadata/version/refs, focused fixtures, final measured size, exact19 source→root parity, scoped cleanup and durable rollback passed.
  - Lineage: existing P073 runtime compaction/owner/install family; no new major. CLAUDE/frameworks/shared rules remain protected.
  - Publication: commit/push/tag/release not authorized; v10.68 remains latest released baseline. Patch: none.
  - Source [target shard](../design/design/runtime-compaction.design.md); detailed verification/rollback in the child phase. Task18/plugin repair is explicitly deferred until its original-regression gate is met; retained2 trials are not new Main authority.

### Blocked Predecessor

- **P149:** [Proof reachability and authenticated evidence](phase-149-proof-reachability-and-authenticated-evidence.md) — immutable v10.65 published; post-publication diagram-format gate failed.
  - Published output: six Runtime Rule triads and Cases 17/12/04 implement closable proof-layer goals, authenticated/private capability preflight, deterministic no-retry, and bounded supplied-artifact evidence.
  - Blocker: a delayed SHA-bound audit found P149-introduced Unicode Box Drawing markers in the Case 04 and Case 12 flow diagrams, contrary to the existing no-frame contract.
  - Convergence owner: selected child P149-01/v10.66; immutable v10.65 remains unchanged.
  - Release: https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.65

- **P073-14:** [Case 17 goal-first route-branch correction](phase-073-14-case-17-goal-first-route-branch-correction.md) — v10.62 published; semantic closeout blocked.
  - Published output: v10.62 makes the advisory `/goal` visible before subordinate route support and models compact-in-goal versus `/plan` as alternative goal-authoring branches.
  - Blocker: retry/status sibling candidates still act as ordered plan and verification obligations outside the queue/worker-lease-only goal scope.
  - Convergence owner: P073-15; immutable v10.62 remains unchanged.
  - Release: https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.62

### Most Recently Completed

- **P151:** [Active Project Root source authority](phase-151-active-project-root-source-authority.md)
  - Output: v10.68 makes the user- or project-selected Active Project Root the sole development and governed-source authority, limits alternate locations to evidence/disposable verification, and separates exact Runtime payload parity from full-project convergence through two Runtime owner triads and Case 19/M41-M45.
  - Gate: exact 22-path scope, two changed/17 protected Runtime Rules, four ordered 19-file arrays, 366 links, Bash/PowerShell fixtures, Patch tests 32/32, 179/0 Patch inventory, disposable and real two-pass 19/19 installations, independent reviews, fresh-public tag proof, and plugin zero drift passed.
  - Release: https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.68
  - Identity: release commit `04c1c91faa6cff50cdb61b3d31c82cbb3c23819f`; annotated tag object `2a68d0e09511f879327831b5f21170399cf7be2a`.
  - Runtime boundary: exactly two Runtime Rules changed; the other 17 and ordered 19-file inventory remained protected. The approved prior installed state is preserved at `/home/node/.claude/rules-rollback/v10.68-04c1c91faa6cff50cdb61b3d31c82cbb3c23819f-preinstall`.
  - Patch: [Active Project Root Source Authority](../patch/2026-08-11T08-29-05Z--active-project-root-source-authority.patch.md).

- **P150:** [Architecture conformance and no-fork gates](phase-150-architecture-conformance-and-no-fork-gates.md)
  - Output: v10.67 binds material architecture mutation to active design and the existing owner/producer/state/readers/writers/consumers path, distinguishes regressions from verified capability gaps, and blocks invented-path functional success from satisfying architecture completion.
  - Gate: exact 25-path scope, Case 18/M35-M40, three advanced Runtime Rule triads, 16 protected Runtime Rules, exact 19-file arrays, independent reviews, Bash/PowerShell fixtures, Patch tests 32/32, immutable publication, fresh-public master/tag reproduction, rollback capture, and two-pass real 19/19 installation passed.
  - Release: https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.67
  - Identity: release commit `bd3aa36ff0d7c7712270750249031f362968854c`; annotated tag object `24c3b8982c9e8ad01456bb6139a9e6cee9246fa7`.
  - Runtime boundary: exactly three Runtime Rules changed; the other 16 and ordered 19-file inventory remained protected. The approved prior installed state is preserved at `/home/node/.claude/rules-rollback/v10.67-bd3aa36ff0d7c7712270750249031f362968854c-preinstall`.
  - Patch: [Architecture Conformance and No-Fork Gates](../patch/2026-08-11T05-01-55Z--architecture-conformance-and-no-fork-gates.patch.md).

- **P149-01:** [Playground flow-diagram format correction](phase-149-01-playground-flow-diagram-format-correction.md)
  - Output: v10.66 removes P149-introduced Unicode Box Drawing characters from the Case 04 and Case 12 flow diagrams without changing branch wording, ordering, proof strength, or owner boundaries.
  - Gate: exact 9/12/1 commit scopes and 13-path cumulative scope, Unicode and semantic-preservation checks, protected-byte and link/mode integrity, independent reviews, Bash/PowerShell fixtures, immutable publication, and fresh-public master/tag two-pass disposable 19/19 verification passed.
  - Release: https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.66
  - Identity: release commit `d8bffccaa304b949a713b40cd7dd2e7da4f6486e`; annotated tag object `f785e254d844b895340328c3c689a728ae449384`.
  - Runtime boundary: all 19 Runtime Rules and installers remained unchanged; no real runtime reinstall was required. Patch: none.

- **P148:** [Patch timeline governance and RULES Tool](phase-148-patch-timeline-governance-and-rules-tool.md)
  - Output: v10.64 adds verified original-creation Patch chronology, three aligned owner triads, the reusable dependency-free `script/patch-timeline.mjs` Tool, and governed lifecycle coverage without Patch IDs/indexes or Runtime Rule payload expansion.
  - Gate: 32 focused Tool tests, independent Tool/governance reviews, exact references and archive preservation, NodeClaw 576-selected/199-preserved zero mutation, exact 27-path canonical parity, two-pass canonical/root and fresh-public 19/19 installation, Bash/PowerShell fixtures, immutable annotated tag, GitHub Release identity, and fresh-public master/tag reproduction passed.
  - Release: https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.64
  - Identity: release commit `fe44a0af3885b2cf64d3556b6b3e620b9078e5c5`; annotated tag object `aba1ab0775188aa9ae65165a19c30e9138210014`.
  - Patch: [Patch timeline governance and RULES Tool](../patch/2026-08-09T13-49-15Z--patch-timeline-governance-and-rules-tool.patch.md).

- **P073-15:** [Case 17 bounded-goal route-scope correction](phase-073-15-case-17-bounded-goal-route-scope-correction.md)
  - Output: v10.63 keeps queue/worker-lease as the only selected plan/proof slice and retains retry/backoff plus status visibility solely as deferred sibling notes outside execution and proof.
  - Gate: exact nine-path release scope/modes/links, section-bounded semantic assertions, independent pre-publication and fresh-tag whole-file reviews, protected 19-Rule identity, Bash/PowerShell fixtures, disposable installation, canonical convergence, two-pass root installation, immutable annotated tag, GitHub Release identity, and fresh-public master/tag reproduction passed.
  - Release: https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.63
  - Root boundary: the unchanged 19-file canonical payload was installed twice as an operator-requested idempotent parity witness, not a Runtime Rule Git change.
  - Patch: none; the one-scenario semantic diff was directly reviewable.

- **P073-13:** [Case 17 semantic-owner consistency correction](phase-073-13-case-17-semantic-owner-consistency-correction.md)
  - Output: v10.61 corrects candidate/advisory separation, bounded-goal scope, and the semantic owner map while all 19 Runtime Rules and installation payloads remain unchanged; P073-14 owns the later-discovered visible-order/branch residuals and P073-15 owns the final route-scope contradiction.
  - Gate: scoped positive/forbidden owner assertions, exact nine-path/mode/link checks, protected-byte identity, Bash/PowerShell fixtures, disposable install, canonical/public/tag parity, immutable annotated tag, GitHub Release identity, and fresh-public-tag proof passed for the tagged v10.61 scope.
  - Release: https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.61
  - Patch: none; the one-scenario semantic diff was directly reviewable.

- **P073-12:** [runtime owner-boundary repair and bounded compression](phase-073-12-runtime-owner-boundary-repair-and-bounded-compression.md)
  - Output: v10.60 repairs the Runtime Rule goal/diagram/Agent-Team owner contracts, compacts repeated context across all 19 Runtime Rules, synchronizes the exact 77-path release set, and preserves the 19-file active inventory.
  - Gate: Runtime Rule owner contracts, diagram and Agent-Team scenarios, protected literals/force words, all-19 triads, fixtures, disposable install, parity, tag, Release, and fresh-tag proof passed; later Case 17 corrections remain isolated to P073-13 through P073-15.
  - Release: https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.60
  - Patch: [runtime owner-boundary repair and bounded compression](../patch/runtime-owner-boundary-repair-and-bounded-compression.patch.md).

- **P147:** [phase-147-evidence-first-counter-analysis-and-owner-integrity.md](phase-147-evidence-first-counter-analysis-and-owner-integrity.md)
  - Output: v10.59 adds premise-before-expansion, completed-baseline protection, proactive counter-analysis, explicit recommendation retraction, corrected changelog owner vocabulary, and bounded-helper authority clarification without widening the 19-Rule runtime set.
  - Gate: four advanced triads, 15 unchanged Runtime Rules, the exact 35-path allowlist, scenario/matrix anchors, matched Bash/PowerShell fixtures, disposable install, candidate/canonical/root/tag parity, unrelated-file preservation, annotated tag, GitHub Release identity, and fresh-public-tag verification passed.
  - Release: https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.59
  - Children: [P147-01 premise-before-expansion and explicit retraction](phase-147-01-premise-before-expansion-and-explicit-retraction.md); [P147-02 changelog role vocabulary](phase-147-02-changelog-role-vocabulary-correction.md); [P147-03 internal helper authority](phase-147-03-internal-helper-authority-boundary.md).
  - Patches: [counter-analysis/retraction](../patch/evidence-first-counter-analysis-and-retraction.patch.md); [changelog vocabulary](../patch/changelog-role-vocabulary-correction.patch.md); [helper authority](../patch/internal-helper-authority-boundary.patch.md).

- **P146:** [phase-146-active-runtime-strategic-completeness-and-authority-convergence.md](phase-146-active-runtime-strategic-completeness-and-authority-convergence.md)
  - Output: v10.58 strengthened proactive non-trivial design collaboration and made completed migrations converge to one verified active authority with execution-disconnected quarantine and controlled restoration.
  - Gate: nine changed triads, ten unchanged runtime chains, matched Bash/PowerShell fixtures, 19/19 candidate/canonical/root/fresh-clone parity/body, exact manifest order, unrelated-file preservation, clean master, annotated tag, and GitHub Release identity passed.
  - Release: https://github.com/DarKWinGTM/claude-code-rules/releases/tag/v10.58
  - Children: [P146-01](phase-146-01-proactive-analysis-and-design-completeness.md); [P146-02](phase-146-02-single-authority-migration-and-quarantine.md).

Earlier released phase-map detail remains preserved in the [2026-08-09 pre-rollover snapshot](history/2026-08-09-pre-rollover-SUMMARY.md), [released phase archive](done/released-phase-summary-archive.md), and dedicated completed phase files.

---

## P151 Lineage and Lane Map

P151 is a distinct new major because it changes two Runtime Rule owner contracts and adds a new source-authority Scenario/TestKit family. It does not extend P150 architecture-path conformance: P150 governs mutation inside the selected architecture, while P151 governs which project root may own development and how project convergence is proved.

| Lane | Owner/output | Verification gate | Status |
|---|---|---|---|
| Root baseline/startup | Active Project Root audit, plugin baseline, P151 phase/TODO/Patch/summary | exact root identity, no non-plugin pre-existing drift, plugin exclusion | completed |
| Runtime doctrine | authority and integrity Runtime/design/changelog triads plus project-local `CLAUDE.md` | root-only development, proof-layer separation, two changed/17 protected | completed |
| Master governed sync | master design shards, README, changelog, TODO, phase, Patch | links, versions, released wording, stale template reference repair | completed |
| Scenario evidence | Case 19, M41-M45, coverage/index, bounded observed evidence | five branches and fact/observed/virtual separation | completed |
| Verification/publication/install | static checks, fixtures, disposable payload, plugin comparison, reviews, publication, rollback, real install | no plugin drift; payload and project proof reported separately; exact approval before consequential action | completed after exact approvals |

---

## P150 Lineage and Lane Map

P150 is a distinct new major because it changes three Runtime Rule owner contracts and adds a new architecture-conformance Scenario/TestKit family rather than extending P149 proof reachability or its P149-01 presentation correction.

| Lane | Owner/output | Verification gate | Status |
|---|---|---|---|
| Scenario evidence | Case 18, observed August record, M35-M40, coverage/index | fact/observed/virtual separation, mixed dialogue, exact checked transcript, six branches | local checks and doctrine re-review pass |
| Design target | three owner designs plus runtime/verification integration shards | owner split, 1.33/1.6/1.6, architecture delta and fitness boundaries | local checks and doctrine re-review pass |
| Runtime doctrine | execution, action safety, coding discipline | exactly three changed, 16 protected, body-sufficient owner contracts | local and fresh independent payload audit pass |
| Governed sync | README, TODO, summary, phase, Patch, master design/changelog, release shard | links, sessions, lifecycle wording, density defer owner, Patch evidence | candidate checks and release re-review pass |
| Verification/publication/install | focused/full checks, fixtures, disposable payload, exact packets, fresh-public and installed parity | no unresolved review finding; exact approval before each consequential action | completed; immutable release, fresh-public proof, rollback capture, and two-pass real install pass |

---

## Earlier Lineage References

P149/P149-01, P148, P073-13 through P073-15, and P147 are released historical families. Their lineage, lane, verification, and rollback detail remains reachable through dedicated phase files, the [2026-08-09 pre-rollover snapshot](history/2026-08-09-pre-rollover-SUMMARY.md), and the [released phase archive](done/released-phase-summary-archive.md); they no longer occupy detailed active-entrypoint space.

---

## P151 Historical Semantic Coverage

- **Active Project Root:** current user direction or checked project-local authority selects one canonical development workspace for the active objective.
- **Root-only mutation:** source, Runtime Rule, governed document, config, script, test, plugin/support/tooling, commit-source, and publication-source mutation stays inside that root.
- **Alternate-path boundary:** `/tmp`, worktrees, clean clones, alternate checkouts, public remotes, tags, and Releases remain read-only evidence/reference or disposable-verification surfaces unless user/project authority explicitly selects another root.
- **Dirty-root handling:** modified or untracked state is inspected, owner-classified, and preserved pending decision; it neither proves ownership nor authorizes bypass, replacement, or sync-back from public state.
- **Blocked-root behavior:** permission, conflict, or ownership ambiguity produces an exact stop/recovery condition rather than an alternate implementation lane.
- **Proof separation:** Runtime payload parity proves only the selected ordered installation payload; full-project convergence checks the relevant source set from the Active Project Root.
- **Mixed proof:** payload success cannot close the objective while project source/governed/plugin/support/tooling/generated-input/mode or classified working state remains split or unexplained.
- **Protected runtime:** exactly two Runtime Rule triads advance; the other 17 and the ordered 19-file installer/fixture inventory remain protected.
- **Evidence shape:** Case 19 separates rule-enforced doctrine, checked incident evidence when exact anchors are available, and virtual M41-M45 branches.
- **Project-local binding:** `CLAUDE.md` names the checked local Active Project Root; portable Main RULES uses the semantic term rather than exporting the workstation path.
- **Out of scope:** `plugin/**` mutation, a new Runtime Rule, root replacement, alternate-checkout development, force push, unapproved publication, and unapproved real installation.

---

## P151 Historical Development Verification / TestKit Coverage

Selected route: `new_testkit_scenario` through Case 19, with Case 18 protected as prior-family evidence, plus exact doctrine/triad/allowlist/protected-byte checks, Bash/PowerShell installer fixtures, Patch compliance, two-pass disposable installation, plugin baseline comparison, and independent reviews.

Required checks:
- `authority-and-scope.md` is the sole owner of Active Project Root selection; consumers reference rather than redefine that authority.
- Active project contracts contain no positive clean-clone/worktree/alternate-checkout/`/tmp` development or sync-back guidance.
- Temporary paths remain valid for bounded read-only evidence and disposable verification, but their mutations never count as implementation.
- A dirty or blocked Active Project Root causes inspection or an explicit stop/recovery condition, never assistant-selected alternate development.
- `document-integrity.md` states explicitly that Runtime payload parity is not full-project convergence and blocks mixed-proof closeout.
- Case 19 maps forbidden alternate development, correct root-only work, disposable evidence, blocked-root stop behavior, and two-layer proof to M41-M45.
- Exactly two Runtime Rules advance; the other 17 remain byte-and-mode identical and all installer/fixture arrays preserve the exact ordered 19-file payload.
- The candidate has no deletion, rename, symlink, submodule, binary, unexpected mode, or mutation outside the approved P151 allowlist.
- Final `plugin/**` path/status/mode/hash state equals the initial verification-only baseline with zero drift.
- Links, versions, sessions, master maps, substantive bodies, Patch creation evidence, and candidate-safe lifecycle wording align.
- Bash and available PowerShell fixtures plus two-pass disposable installation pass with 19/19 byte/mode/order/body parity, idempotence, unrelated-file preservation, and governed/plugin/support/template/playground exclusion.
- Independent doctrine and release/no-drift reviews pass before exact publication or real-install approval packets are presented.

P151 historical release evidence: release commit `04c1c91faa6cff50cdb61b3d31c82cbb3c23819f` was fast-forwarded from the Active Project Root to public `master`; immutable annotated tag object `2a68d0e09511f879327831b5f21170399cf7be2a` and the non-draft/non-prerelease GitHub Release select that commit. The exact 22-path scope, two changed/17 protected Runtime Rules, four identical ordered 19-file arrays, 366 local-link targets, Case 19/M41-M45 assertions, Bash/PowerShell fixtures, Patch tests 32/32, two-pass disposable 19/19 installation, 179/0 Patch inventory, independent review corrections, and fresh-public full-history tag fixtures pass. The final plugin comparison matches all 1,188 baseline entries. The owner-only rollback snapshot is `/home/node/.claude/rules-rollback/v10.68-04c1c91faa6cff50cdb61b3d31c82cbb3c23819f-preinstall`; two-pass real installation passes 19/19 byte-mode parity, identical second-pass state, and unrelated-file preservation.

---

## P151 Historical Rollback / Containment

Current P073-19 source/install recovery is governed by its [child phase](phase-073-19-docs-sync-and-task-handoff.md#preservation-and-deliberate-recovery). Prior P073-18 recovery remains in its [child phase](phase-073-18-evidence-led-coding-workflow.md#preservation-recovery-and-evidence). Prior P073-16 recovery stays reachable through its [child phase](phase-073-16-proportionate-runtime-compaction-and-additional-convergence.md#risks-preservation-and-rollback); the following P151 record remains historical.

- Preserve all pre-existing `plugin/**` paths, statuses, modes, and bytes against the verification-only baseline; any drift blocks continuation.
- Before publication, rollback is limited to the P151 allowlist inside the Active Project Root and must not reset, clean, restore, checkout, stash, replace, or sync the root from another location.
- Preserve immutable v10.67 release commit `bd3aa36ff0d7c7712270750249031f362968854c`, tag object `24c3b8982c9e8ad01456bb6139a9e6cee9246fa7`, Release, and installed rollback snapshot; P151 uses a later release rather than mutating them.
- Commit/push, annotated v10.68 tag/Release, real installation, and post-release closeout each remain separate exact action-and-scope approval gates.

---

## Next State

[P073-27](phase-073-27-behavior-preserving-runtime-compaction.md) closed at verified source, local installation and [documentation](../TODO.md). No successor opened. Publication, session adoption and model-effect checks were not selected. The [recovery boundary](phase-073-27-behavior-preserving-runtime-compaction.md#containment) requires separate approval for restoration.

P152-02/v10.84 source/procedure, selected native workflow adoption, Main19 installation, immutable tag/Release and separate receipt/public-byte gates passed. Only its final native-board administrative closure readback remains unverified under the child's supported-owner/lifecycle resume condition; no unchanged retry, board reset/recreation or new P152 implementation is selected. The source tag remains immutable. Product, plugin/support/additional changes and model-effect proof remain excluded.

Preserved P073-19 boundary: source/install, scoped publication, exact public-tag payload, disposable installation and Release receipt gates passed. Its real final task received that narrow status reconciliation before closing last, with no successor selected at that boundary. Original P073-16–18 unpublished histories remained intact as the included Main baseline; v10.68/P151 remained its immutable published predecessor.

---

## History and Done References

- Current movement: [history/2026-08-09.md](history/2026-08-09.md)
- Exact pre-rollover summary: [history/2026-08-09-pre-rollover-SUMMARY.md](history/2026-08-09-pre-rollover-SUMMARY.md)
- Earlier movement: [history/2026-05-16.md](history/2026-05-16.md); [history/2026-05-08.md](history/2026-05-08.md)
- Earlier snapshot: [history/2026-05-08-pre-rollover-SUMMARY.md](history/2026-05-08-pre-rollover-SUMMARY.md)
- Released phase archive: [done/released-phase-summary-archive.md](done/released-phase-summary-archive.md); [done/](done/)
- Current master changelog: [../changelog/changelog.md](../changelog/changelog.md)
