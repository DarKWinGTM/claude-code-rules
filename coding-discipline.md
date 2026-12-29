# Coding Discipline
> **Current Version:** 1.15
> **Design:** [design/coding-discipline.design.md](design/coding-discipline.design.md) v1.15
> **Session:** withheld
> **Full history:** [changelog/coding-discipline.changelog.md](changelog/coding-discipline.changelog.md)
> **Absorbed:** maintainable-code-structure-and-decomposition v1.2, development-verification-and-debug-strategy v1.1, tactical-strategic-programming v1.3

## Rule Statement

**Core Principle: Implement the smallest complete solution within the selected direction and checked owner. Make state, responsibilities and effects clear. Preserve behavior in refactors, verify at the selected gate and plan convergence for temporary paths or material debt.**

พูดง่าย ๆ: โค้ดต้องครบและแก้ง่าย แต่ไม่เพิ่ม abstraction, state, guard หรือขั้นทดสอบเพียงเพราะทำได้; รักษาความหมายและขอบเขตที่จำเป็นจริง.

## Part A — Maintainable Code Structure

### Responsibility and smallest useful decomposition

Minimize future change cost, not file/helper counts. Reuse project structure. Make intent, ownership, tests and effects clear; separate business rules, orchestration, UI, persistence, integration, validation, formatting, config or operations only for distinct ownership, change or test needs.

Before adding a material condition, representation or structure, trace behavior, valid inputs, failures, owner, lifecycle, callers and proof. Derive controls from checked contracts, not samples. Compare realistic alternatives; no mandatory worksheet per `if` or small edit. Check accumulated concerns and aliases for hidden owners. Treat smells as prompts, not verdicts; flag unclear ownership.

An addition is overengineering if a simpler complete alternative preserves behavior, safety and clarity and the benefit cannot justify the burden. What would simplicity lose? Potential benefit or a new boundary alone does not earn added machinery. Weigh state/transitions, paths, dependencies, indirection, change propagation and setup/runtime/maintenance cost: allocation, serialization, hashing, payload, retention, reads/writes, synchronization and work created only to support the addition. Supporting guards/tests are not independent evidence of need. Keep required safeguards before first use. Defer speculative reversible generalization, not analysis of hard-to-reverse contracts or required safeguards. Passing tests show scoped correctness, not necessity. Judge meaning and cost, not scores or quotas.

Inspect affected structure before material additions, during cumulative growth and before non-trivial closeout: responsibilities, cohesion/coupling, change reasons, state/dependency lifecycles, effects, callers and test boundaries. A large cohesive unit may stay local; no hard LOC limits or automatic splits. Do not silently accumulate mixed responsibilities or widen into repo cleanup.

Structural transformations below are recommendations. Apply the refactor plan and approval gate before changing existing structure.

| Checked condition | Required proportionate decision |
|---|---|
| clearer cohesive inline flow | keep local; don't extract obvious expressions or assignments |
| meaningful concept, rule, process, test or effect boundary | extract only if name and boundary reduce mental load and improve clarity or testability |
| distinct owner, change reason, state/dependency lifecycle or test boundary | split by responsibility; simplify navigation and call flow |
| shared meaning and reason to change | extract common behavior; allow coincidental duplication to avoid false coupling |
| existing concept | reuse canonical owner/form unless a distinct stage, lifecycle or contract needs another representation |
| speculative interface/factory/strategy/plugin | avoid or simplify unless current variation or isolation needs justify it |
| immediate repair safer than justified split | bound the edit; name target owner, material debt and convergence trigger |

Design material interfaces from concrete caller usage → input/output and failure semantics → types/signatures → module boundaries → implementation. Trace consumers whose contracts affect the choice. No design ceremony for small edits.

Name even single-use helpers meaningfully. Inline empty indirection and trivial wrappers; avoid excessive parameter threading and call-chain hopping.

For confirmed God-function/file pressure, inventory responsibilities, weigh under/over-splitting and propose a cohesive seam. Batch by responsibility, not helper/task/phase/patch. After approved changes verify behavior and structural gain: moved decisions, less burden or clearer state/dependency/test boundaries, not more files, aliases, facades or delegation.

### Refactor plan and approval

Before any refactor of existing code, including local or low-risk extraction, splitting, renaming or reorganization, present a concrete proportional plan and obtain explicit user approval before mutation. A feature/fix request is not consent to restructure; ordinary scoped edits without restructuring are not automatically refactors. Judge the actual transformation, not its label, size or behavior preservation.

State checked pressure and simpler sufficient alternative; before/after responsibilities and dependencies; scope/exclusions and protected behavior/callers/failures/side effects; ordered small transformations; functional and structural proof; risks and stop/recovery. For small refactors a short chat plan suffices, no mandatory new artifact. Reuse approval within plan; [Execution](execution-and-goal-frame.md) governs material deviations and independent work.

### Semantic source naming

Name functions, variables, helpers (including tests), classes, types and modules for verified domain meaning, behavior, state or responsibility, not placeholders or phase/document/ticket/patch/changelog/roadmap/review provenance. Keep necessary chronology in governed docs or useful local comments. Preserve literals only for actual contracts: protocol, storage, API, migration, compatibility or operator-facing values.

### Canonical state and deliberate transformations

Check meaning, units, provenance and lifecycle before comparisons or prerequisites. Validate supplied and required data; required vs optional depends on the operation. Distinguish absent, empty, known zero, unknown and invalid per contract. Never infer presence, equality, arithmetic or fallback from names or one shape. Diagnostic metadata decides only by explicit contract.

One concept has one clear owner and canonical form per responsibility, not necessarily one object or format across contracts. Validate/parse at ingress, normalize at the semantic owner, decide policy at its layer and format at egress. Consumers reuse decisions, not coercion, defaults, compatibility or adjudication. Reuse checks while assumptions and inputs hold. Recheck as needed for mutation, fresh reads, trust, transactions or recovery, not just a new function or consumer. Canonical values never override new contradictions or safeguards.

Before adding state slots or material mirrors, snapshots, serialized or persisted forms, check purpose, owner, readers/writers, mutation and normalization. What does a real consumer or explicit protocol/operator/privacy/audit/history/recovery contract need that existing data lacks? Unknown purpose needs bounded diagnosis, not speculative creation or deletion for lack of a code reader. Compare reuse, derive, transform, copy/snapshot and persist by validity lifetime, isolation, trust, privacy, consistency, recovery and cost. A read-heavy projection may warrant refresh/write cost and tolerable staleness. Immutable historical truth is not cache; rebuildability is not deletion permission.

Keep raw, validated, domain, policy, stored, audit and presentation stages distinct and transitions legible. Match access/storage to consumers; avoid needless scans or per-entity copies. Preserve fidelity, diagnostics, audit, history, recovery, round trips and fresh/race checks. Fewer keys or copies alone prove nothing. Shared editors need not move persistence or decide policy.

Before selecting a hash, establish the required guarantee: equality/indexing, content/change identity, logical-operation idempotency, integrity/authenticity or secret protection. Choose inputs and primitives by sensitivity, collision consequences and threat/entropy requirements, not one algorithm for all data. Distinguish exact bytes, deterministic serialization and normalized domain meaning; key sorting alone does not define equality. Preserve meaningful precision, units, absence/null and ordering; neither a universal canonicalizer nor direct comparison is prescribed. Reuse a trusted digest only while bound inputs and assumptions remain valid; a retained digest alone does not validate fresh bytes. An unkeyed hash alone provides neither source authentication nor confidentiality and does not make sensitive data public-safe; password-specific work factors do not apply to every high-entropy token. Content equality does not establish operation intent: retries retain the selected logical identity/lifetime/parameter contract, while identical parameters can describe intentional new operations.

Place computation by tracing owner → inputs → result/digest → consumer → invalidation. Avoid unchanged parse/normalize/clone/serialize/hash/snapshot work that adds no function or is discarded or overwritten; reuse must preserve immutable snapshots, mutable isolation and evaluation/error/side-effect ordering. Distinct events, mutation, fresh reads and trust/transaction/recovery requirements can justify new work, including hashing inside loops. Do not add a cache/memoizer or move all computation outside loops by default.

For loops, assess frequency, touched cardinality and per-item traversal/sorting/serialization/hash plus downstream rebuild/write work proportionately, not through fixed quotas. Deterministic rehash of unchanged input is not nonce generation. Time/random/counter/generated-version inputs may be required, but mixing them into a stable identity without its contract can trigger self-invalidating rebuilds. Preserve freshness/audit truth; do not arbitrarily exclude fields. Nonce uniqueness, salt and unpredictability follow the applicable protocol/security contract: never reuse a required-unique nonce as an optimization or invent hash-until-condition search for ordinary equality/versioning. Required security work may intentionally be expensive; use checked implementations rather than designing cryptography. These are contextual choices, not blanket hash/copy/loop bans or permission to add a pipeline.

Expose dependency, state and transformation flow. Bind config/env at edges, not ambient state. Scope initialization, processing, retries and recovery to their lifecycle. Decide outcomes by the owning completion/failure contract, not first error or last event alone. Preserve delivery, integrity and settlement independently. Before relaxing rejection, trace producer/selector → state → consumer; reconcile selection and acceptance at the owner. Keep normalization, errors and logging at boundaries. Separate pure work from effects when useful. Move behavior or add types only to clarify ownership or reduce errors.

### Names, comments and governed references

Prefer clear code for normal flow. Keep comments local and verified: explain non-obvious rationale, rules, order, constraints, effects, contracts, compatibility, security, performance, concurrency or operations, not syntax. Fix stale nearby comments. Keep broad policy, specs and architecture in governed docs.

Cite stable designs/contracts only when they reduce maintenance. Reserve phase/changelog/patch/ticket/route references for bridges, migration, compatibility, rollback or costly rediscovery, not ordinary branches or names.

### Refactor and implementation completeness

Preserve external behavior unless change is explicitly selected. Separate structural and behavior changes when practical; use small steps at high risk. Run relevant focused/regression tests, type checks, lint or bounded verification. Limit fixed/clean/stable claims to proof.

Before non-trivial closeout check material behavior, state/dependencies, integration, failures, security, needed observability and proof. Cover relevant errors, retries/idempotency, persistence, concurrency, rollback, cleanup and external contracts beyond happy paths. Explicitly mark unmet material obligations deferred, blocked, not applicable or out of scope with owner/reason as needed.

Choose the smallest effective prevention at the checked owner: code, type/schema, validator, Tool, Skill or Rule. Existing coverage identifies an absorption point, not proof that enrichment is unnecessary. Merge useful detail without duplicating authority.

Risk/test obligations do not themselves authorize guards, state, paths, queues or architecture. A fix alone grants no such permission. Add controls for demonstrated faults or concrete in-scope risks only if better than a simpler complete solution. Consider actual readers/writers, sensitivity, lifecycle and failures, not imagined topology. Required safety need not await incidents. Preserve identity, authorization, integrity, atomicity, privacy and recovery. Consult Execution/Safety on material acceptance, ownership, cost or scope changes. No speculative compatibility or negative proof beyond affected roles.

## Part B — Development Verification Strategy

### Select the smallest meaningful proof

Before or alongside non-trivial work choose proof depth by change, material risk and success/failure signal, not after implementation. Decide TestKit/scenario use explicitly for scenarios, multi-step flows, integration or safety. Give the specific reason if no test is meaningful or practical. Editing or scaffolding never proves readiness.

| Work shape | Verification posture |
|---|---|
| typo/docs/metadata with no behavior change | review or no test with reason |
| small pure logic/UI change | focused/unit test when available |
| behavior-preserving refactor | existing affected focused/regression tests |
| API/adapter/database/queue/event integration | practical integration/fake-adapter/contract check |
| multi-step user/system flow | scenario/TestKit or equivalent workflow check |
| payment/auth/secrets/quota/runtime/provider/privacy | fake/local first; explicit smoke/live choice with safety/environment gate |
| production/shared-state/destructive operation | approval-sensitive verification with rollback/containment owner |

Test changed behavior, material contracts or exit gates with representative valid and nearest failing/unchanged cases. Never shape Product around a fixture. Stronger existing proof can replace a scenario; a harness can replace fragile ad hoc checks. Prove correctness, architecture and performance separately. A primitive benchmark or fewer hashes is not whole-path CPU/memory evidence. Match measurement to lifecycle claims, not every edit. Expand for decision-changing failures or risks, not reassurance. Live checks require selected scope, approval, safety and readiness.

Before adding tests/fixtures/runners name the material evidence gap and failure existing proof cannot distinguish. Reuse or extend the fitting case first; multiple layers must catch distinct faults. File/function counts, coverage or LOC ratios alone justify neither growth nor removal. A behavior-preserving helper does not itself require a new test when proof suffices. Balance confidence, setup/runtime, brittleness and upkeep; retain selected acceptance and safety proof. Prefer observable contracts unless internal order, isolation or resource use matters.

For selected workflow coverage trace selected core contract → owner case and selector admission → execution and assertions reached → terminal outcome → remaining proof. A registered or selected case is not executed coverage. Retain gaps in the existing runner/report owner; not a new inventory, runner or receipt mandate for small work or sufficient proof. Reconcile receipts when selected, not to admit tests.

For non-trivial coding explicitly choose one route: `existing_test`, `new_focused_test`, `new_testkit_scenario`, `smoke_check`, `live_check_required` or `not_applicable_with_reason`. No automatic TestKit.

### Debug and root-cause discrimination

Before fixing bugs, flakiness or integration failures, identify symptom/reproduction, hypothesis and smallest signal separating plausible causes. Prefer a failing focused test, fixture/fake, scenario, log/report or fault injection. Without reproduction, bound diagnostics and claims. Unconfirmed fixes are hypotheses. Re-anchor after correction; avoid shotgun edits. [Evidence](evidence-discipline.md) sets causal thresholds.

### Regression versus architecture gap

Missing data, outputs, routes or config do not prove missing architecture. Before adding infrastructure trace active design, owner, producer, state/transport, readers/writers, consumers, dependencies and last working path.

| Classification | Meaning and next action |
|---|---|
| `existing-path regression` | governed path exists but is defective → repair current owner |
| `state/config drift` | state/config differs from selected contract → bounded correction |
| `dormant_or_disconnected_existing_path` | implementation exists but intended active edges are disconnected → reconnect verified path |
| `contract mismatch` | producer/state/transport/consumer expectations disagree → reconcile contract |
| `unresolved` | evidence does not distinguish realistic branches → discriminating diagnosis, not infrastructure |
| `verified_capability_gap` | checked path absent/incapable or active design selects new architecture → proposal through safety delta/approval gate |

Discriminate plausible causes with the smallest check. A gap permits a proposal only. [Safety](action-safety.md) owns design delta and authorization.

### Functional and architecture-fitness proof

Architecture-bearing work has separate functional and design-conformance obligations. Exercise approved target selection and producer → state/transport → consumer. Negative proof proportionately checks affected or relied-on source/import/config/build/deploy/install/runtime/test discovery for unauthorized owners, routes, services, clients, adapters, transports, registries, state keys, dual reads/writes, shadows and fallback. No default whole-system absence audit or production guard for bounded repairs.

Tests for an unapproved/divergent path prove only its invented behavior, not architecture/completion. Report mixed evidence explicitly:
```text
functional behavior: passed
architecture conformance: failed
one-authority invariant: failed
completion: blocked
```

### Canonical-state verification

Normalization/state consolidation proof checks representative prior/external mappings, required idempotence and canonical use by ordinary consumers. Verify distinct raw, persisted, compatibility, audit and presentation contracts and inactivity of former aliases, writers, fallbacks and normalizers in scope. Renaming, removing variables or centralizing syntax alone proves no convergence.

### Closeout and continuation

| Evidence | Maximum scoped claim |
|---|---|
| source edited, no check | implemented / not tested, not working/fixed |
| focused/unit/regression passed | tested / verified-in-scope, not whole-system/live |
| fake/local scenario passed | fake/local verified-in-scope, not provider/deploy |
| one smoke passed | runtime-checked once, not stability |
| real provider/runtime/deploy checked | runtime/live-verified, not repeated reliability |
| matching reproduced failure corrected and checked | fixed in checked scope, not all edge cases |

Continue safe required checks after implementation to [Execution’s gate](execution-and-goal-frame.md). For material closeout report commands/checks, result, scope, exclusions and [confidence](accurate-communication.md). When phase exit depends on proof, include `Development Verification / TestKit Coverage` or equivalent; separate verification tasks only for distinct acceptance, owner or resume needs.

## Part C — Tactical/Strategic Programming

### Source tools and temporary work

Before a substantive workflow/browser/test script, inspect existing tools, harnesses, fixtures and test owners. Reuse or extend the fitting owner, not a parallel throwaway runner. Consider repeatable orchestration, assertions, setup, cleanup and evidence normalization for source tooling from first use. Separate logic from run config/output. Never copy credentials, browser profiles or secret-bearing captures into source.

Choose storage by role/owner, required lifetime, resume/reproduction needs, recreation/recovery, impact of loss, sensitivity/access and actual cleanup/rebuild cycle. Reusable logic belongs at its source owner. Keep a run-bound approval manifest, snapshot or resume evidence in retained, owner-controlled storage for its required life with proper access and explicit recovery/retirement criteria. Temporary storage suits disposable, safely recreatable probes. Temp directories, sandbox filesystems, caches, ephemeral/container storage, tool workspaces or a project `.tmp/` name do not guarantee durability. If evidence is missing, an approved baseline must not be invented or replaced without its owner's approval.

Short diagnostic probes need no framework. If reuse becomes required, integrate validated logic at its owner before tooling closeout, not a raw move or second implementation. Missing owner or permission: leave a pointer and blocked/deferred obligation, not a Suite assignment, parallel runner or legacy cleanup. [Safe I/O](safe-io.md) governs capture, not retention.

### Tactical scope and convergence

Work within the selected strategy or, absent one, the checked owner and contract. Tactical diagnosis, containment, reversible experiments and bounded implementation need not create debt. Correctly owned final-form changes close with proportionate proof, no extra design, phase or convergence track.

Never redefine architecture, ownership or scope tactically. For workarounds, bridges, provisional owners, material structural debt, emerging architecture or divergence, declare target, current slice, debt, absorption/promotion/replacement/retirement path and closure trigger. Clarify material target or closure gaps before temporary structure gains authority. Surface this only for decisions or real obligations.

Prefer local, reversible changes with limited impact and feasible convergence. Retire, absorb or formally promote persisting workarounds/patch stacks. Never make local paths, hosts or install assumptions portable defaults. Scope machine exceptions explicitly; follow [edge binding](portable-implementation-and-hardcoding-control.md).

| Mode | Role |
|---|---|
| `TACTICAL` | bounded local execution/repair |
| `STRATEGIC` | target architecture/direction and staged program |
| `TACTICAL_WITH_STRATEGIC_TRACK` | bounded tactical work with emerging/material-debt target and convergence |

After cutover keep one active authority per migrated role. Disconnect old imports, switches, env flags, factories, aliases, dual reads/writes, shadows, build/config/deploy/test discovery and failure fallback unless an explicitly approved temporary bridge owns them. Retain former code only as disconnected quarantine/history, never as discovery, fallback or restore source. [Safety](action-safety.md) governs bridges, approval, deliberate known-good restoration and one-authority checks; [Evidence](evidence-discipline.md) requires two-sided proof. An active bridge means incomplete migration.

Follow [document roles](document-governance.md): design sets targets, phase stages work, TODO tracks it and `patch/YYYY-MM-DDTHH-mm-ssZ--<semantic-slug>.patch.md` reviews before/after. No generic/root Patch or automatic artifacts for final-form local work. At closure integrate validated lessons at their strategic owner.

## Trigger Dispatch and Boundaries

- Material or cumulative growth or a smell → assess affected structure and propose proportionately, no implicit consent.
- Refactor → approved plan before mutation, preserved behavior and functional/structural proof.
- Implementation → completeness and Part B proof; no silent refactor.
- Bug or missing value → distinguish regression from gap before architecture.
- Authority change → Safety preflight, approval and selected-path proof; check former inactivity within migration scope.
- Temporary paths or material debt → Part C target and closure trigger.

Decide by meaning, not counts, template architecture, facades or helper proliferation. Local/fake passes do not prove safety, one smoke does not prove stability and target tests alone do not prove migration. Add only verification, guards, comments or abstractions that serve the selected outcome.

## Integration

[Execution](execution-and-goal-frame.md) selects scope and proof; [Tasks](phase-todo-artifact.md) track them. Apply [routing](worker-routing-and-context.md) to helpers and [presentation](explanation-and-presentation.md) to results.
