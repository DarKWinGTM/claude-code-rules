# P073-27: Behavior-preserving Runtime compaction

> **Summary File:** [SUMMARY.md](SUMMARY.md)
> **Phase ID:** 073-27
> **Current Version:** 10.85
> **Status:** Verified locally: source, user installation and documentation. Publication was outside this phase; see [Main v10.87](../changelog/changelog/v10.87-interactive-decisions.changelog.md#version-1087).
> **Target Design:** [System design](../design/design.md) v10.85
> **Design References:** [Compaction](../design/design/runtime-compaction.design.md), [Runtime inventory](../design/design/runtime-architecture.design.md)
> **Patch References:** none; approved plan and working-copy comparison define the boundary
> **Full history:** [v10.85 local candidate](../changelog/changelog/v10.85-behavior-preserving-runtime-compaction.changelog.md#version-1085)
> **Session:** withheld

## Objective and lineage

Reduce repeated instructions without changing decisions, user experience or the ordered nineteen-Rule payload. [P152-02](phase-152-02-context-aware-discussion-continuity.md) closed its discussion-continuity delivery, not this Runtime change. [P073-26](phase-073-26-context-sensitive-data-decisions.md) closed its data-decision contract. Reuse their existing Runtime family as a sibling of P073-26 with its own installation and recovery boundary, not a new major.

Use the working source (including unpublished Execution1.43–1.45), never replace it with a tag. Preserve outside files, settings, Skills, plugins, additional rules, CLAUDE.md, loading and existing uncommitted work. No diagram change: topology and authority are unchanged. No publication or branch changes. See [TODO](../TODO.md) for separate pending obligations.

## Development Verification / TestKit Coverage

- [x] Preserve the working source, installed Main19 and manifest outside discovery. Check content, SHA-256 and modes. Baseline: 183,298 Main characters; seven excluded files add 43,228. The strict net-reduction check rejects the unchanged baseline.
- [x] Check owner versions, links, ordered inventories, bodies, modes, positive net reduction and written decisions against the snapshot. Use the existing Runtime suite plus paired decision walkthroughs; no new runner.
- [x] Run the Linux installer fixtures and two disposable launcher passes with unrelated files before one authorized user-level update. Check ordered manifest identities, bytes, modes and unrelated entries.
- [x] Reconcile the seven Rule/design/history versions, master inventory, local changelog, README, summary and TODO. The focused README catalog test passed. The recorded release remains v10.84.

## Evidence basis

The comparison starts from the approved working-tree snapshot, not the last published source. The guard and continuity paragraphs in Execution1.45 and the terminal-proof section are literal preservation checks in addition to the unmodified contract tests. Removing the guard in a pre-change in-memory control still passed the suite; a green suite alone cannot decide semantic acceptance.

Each Rule keeps its own design and history parent. Coding and Goal use existing inline history; Execution continues its indexed detail chain. Tasks, Register, Wording and Presentation use linked same-stem detail for new versions rather than expanding long historical bodies. Prior version anchors stay in place. Master design and changelog retain their mapped child structure. No historical rewrite, retrospective Patch or extra runner.

## Decisions at changed owners

Compared the same cases against the saved working Rules and the revised text. The decisions below matched after correction. These are written-contract walkthroughs, not observations of model behavior.

| Case | Decision before and after |
|---|---|
| Ordinary bug fix vs. local extraction or rename | A nonstructural fix can proceed. Even a low-risk refactor needs a concrete plan and explicit approval. Reuse approval within the plan; consult on a material deviation and continue independent authorized work. A smell prompts inspection, not splitting. |
| A guard would change an artifact relied on by its consumer | Control the unwanted effect at the checked boundary. Preserve selected behavior; explain any remaining material trade-off and obtain the decision before editing. A test restriction cannot silently disable a Product mode. |
| An older plan omits a commitment or revives withdrawn or deferred work | Retain selected obligations, apply the latest decision, respect deferrals and exclude proposals. Resume reachable work; a blocked item needs its own enabling condition, not a repeat attempt or a claim that everything is complete. |
| Missing value, additional state or an apparently successful alternate path | Distinguish absent, empty, zero, unknown and invalid by operation. Trace owner and consumers before adding state or diagnosing a gap. Equal content need not mean the same operation. A functional pass cannot approve a fork or establish migration. |
| Small check vs. substantive script or selected workflow | Inspect tool owners before substantive scripts. Add tests for a material gap, not helper counts. For selected workflows distinguish registration from assertions reached. Separate architecture proof where applicable; retain approval evidence for its required lifetime. |
| Source verification vs. explicitly required terminal proof | Generic verification does not select live work. An explicitly selected install or live check stays required if blocked. Repair only infeasible inferred gates in place. Authoring is not execution; omit an unwritten Plan reference and put a verified one after `/goal`. |
| Short exchange vs. branching discussion | Record meaningful continuity early and check readable content on return. A discussion record grants no execution permission. Reuse the current phase before a child or new major, group work by outcome and finalize owed documentation after evidence handoff. Never reset a board to repair missing readback. |
| Simple answer vs. material recommendation, reversal or blocker | Follow the requested language and tone. Assess material proposals before endorsement; withdraw a disproved recommendation with evidence and a correction. Keep complete inventories distinct from priorities. Put the needed decision beside its consequence and the blocker beside its owner and enabling condition. |
| Prepared, applied, reversed or installed | Report the actual action, result, check and remainder concisely. Distinguish inference from proof, source from install and install from reload or publication. One smoke is not stability. Limit public detail without hiding material facts from the owner. |

Independent review caught lost scope in “substantive” scripts and “material” endorsements. Both were restored against the snapshot. The final comparison also restored narrower triggers for governed startup, readback, multi-step work, workflow and architecture proof, staged replacement, task failures and decision-relevant reporting. The guard, commitment and terminal-proof passages in Execution1.45 (lines 33, 73–75 and 91–100) remain verbatim.

## Source results

- `node --test --test-concurrency=1 script/test-runtime-safety.mjs`: 51 passed, none skipped or failed on the corrected text. No test changes. All 19 bodies exceed 2,000 characters and retain their headings, literal tokens and link targets. Versions agree across Rules, designs, changelogs and inventory. The 12 untouched triads match the snapshot in content and mode.
- Main19: 183,298 → 168,121 characters, down 15,177 (8.28%). The same seven excluded instructions add 43,228: 226,526 → 211,349 for the 26-file comparison, still 61,349 over 150,000. This is character accounting, not a new-session warning or a token, latency or cost measurement.

## Decisions at unchanged owners

The following paired cases use the same written branches before and after. They exercise interpretation, not real external actions.

- A timed-out consequential operation with unknown completion cannot replay until the same operation is reconciled or a verified replay contract covers it. Known no-effect or safe replay still requires approval, budget and provider wait. No new writer or probe.
- For a small known file, read directly. For a growing log, bound bytes, record and retained results before parsing; hold a byte watermark and disclose omissions. An unsupported private route does not justify collecting credentials or retrying as a guest. Use an authorized sanitized witness and limit claims to what it shows.
- A dirty source tree remains authoritative. A matching install cannot prove full-project convergence. Keep changes at the selected root; unknown ownership blocks only the affected action. Passing a target test does not retire a bridge or make a rejected alternate path acceptable.
- A bounded known edit stays with Main. Narrow noisy evidence before deciding whether an independent read-only helper earns its cost; availability alone is insufficient. Check decisive results at source. Peer reports and loaded context do not prove adoption or effect.

## Installer checks

- `bash script/test-setup-claude-code-rules.sh` passed on Linux. Its temporary tree exercised valid upgrades, idempotence, modified and unrelated files, known-good v10.57 restoration, rejection of invalid targets and isolation of historical quarantine. These fixture moves are not approvals to move user files.
- The Bash and PowerShell installer and fixture arrays match the same 19 names in order. Only Bash ran. A separate two-pass launcher check started with the saved installation plus five unrelated sentinels. The first pass changed seven bodies and the manifest; the second changed no contents or modes. Both matched all source bodies, modes and ordered SHA-256/Git-blob records. No extra files or quarantine appeared.

### User-level installation

Preflight matched the private originals for all 19 managed files, the previous manifest and seven protected instructions. The source matched the tested payload. No symlinks, obsolete ownership records, retired targets or legacy moves were found in the checked paths.

Ran `bash script/launcher.sh --project-root "$HOME"` once from the source repository on Linux (exit 0). The installer replaced the managed set. All 19 installed files matched source bytes, modes, substantive bodies and versions. The manifest matched the ordered names, SHA-256 digests and Git blob IDs. Compared with the saved installation, only seven Rule contents and the manifest changed. The seven protected files retained their contents and modes, no quarantine or staging paths appeared after installation, and neither the workspace nor the repository gained a Rule set.

## Containment

Block installation on a semantic discrepancy, changed baseline, uncertain ownership, symlink or potential quarantine move. Use the source launcher only. On failure inspect rollback and actual state; do not force, replay or auto-restore. Keep the private recovery set through acceptance. Restoring exact checked originals requires separate approval; never roll back unrelated work.

## Local closeout

The installed set has less repeated guidance with the same owners, activation paths and decisions in the compared cases. Source, user installation and documentation are verified in scope. Native Windows, session reload, model adherence, whole-project convergence and publication were not tested or selected. No successor opened. The earlier publication, administrative readback and paused work remain separate in [TODO](../TODO.md).
