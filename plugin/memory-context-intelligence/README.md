# memory-context-intelligence

> **Status:** Package `0.9.44` checks a requested session across the selected dates and reports which days supplied excerpts. [Phase078](phase/phase-078-incremental-analysis-progress.md) verified the [local update](changelog/v0.1.92-calendar-session-inspection.changelog.md), not a reload of the running session. See [GitHub Releases](https://github.com/DarKWinGTM/claude-code-rules/releases) for published packages. Check `claude plugin list --json` for your installed version.
> **Previous public release:** [Package `0.9.43`](https://github.com/DarKWinGTM/claude-code-rules/releases/tag/memory-context-intelligence--v0.9.43) / governed `0.1.91` ([Phase075-01](phase/phase-075-01-incremental-rule-enrichment.md), [verification and exclusions](changelog/v0.1.91-incremental-rule-enrichment.changelog.md)).
> **Current Version:** 0.1.92
> **Plugin Package Version:** 0.9.44
> **Updated:** 2026-12-29

---

## What this plugin does

`memory-context-intelligence` turns bounded work evidence into advisory Topic cards. Manual summary combines the full/refined Topics and your purpose with focused public research, compares genuine alternatives/counterevidence against explicit criteria, and revises practical principles into an integrated work pattern. Finding issues, researching/synthesizing guidance and applying changes remain separate actions.

In plain terms, this plugin is not for writing product features directly. It is for questions like:
- Are we getting stuck on the same workflow problem repeatedly?
- Is there a RULES gap that should be turned into a proposal?
- Which governance or workflow topic should we investigate first to improve the next wave of work?

<p align="center">
  <img src="img/MCI.png" alt="Memory Context Intelligence visual" width="520">
</p>

> ภาพนี้เป็น visual identity ของ plugin ตัวนี้ — มันสื่อแนวคิดหลักของ plugin ว่าใช้ memory + context + evidence เพื่อช่วย review pattern การทำงาน ไม่ใช่เพื่อกระโดดไปแก้ product code ตรง ๆ

Public surfaces defined in the current source:
- `/memory-context-intelligence:analysis` — ask only for missing period/Topic-target choices, then analyze one bounded batch inside the selected1–14-day period including today. Explicit whole-period intent uses acknowledged catch-up within those same dates; strict eligibility and non-advancing narrow inspection remain
- `/memory-context-intelligence:init` — guided setup/configuration
- `/memory-context-intelligence:summary` — manual adaptive research synthesis; package0.9.34 revises provisional criteria, re-compares viable options and explains the research delta. Its earlier source/install checks are historical for0.9.34 only

Current checked behavior that matters:
- the default mode is **historical-first analysis**, not current-session-only summary
- startup does fileless discovery only, then Claude interprets the natural-language request before preparation. Topic count, subject, language and depth stay as analysis/output instructions; only requested evidence restrictions/config/mode reach runtime. Before reading, choose1/3/7/14 calendar days and a Topic target or no minimum; ask only for missing values and preserve prior answers. Configured defaults may narrow that interval, not extend it; user text is not interpolated into eager shell execution
- the selected dates include today and bound the whole run. Missing dates are not replaced with older data. A date range is not a promise that every message was analyzed
- incremental analysis reads at most 10 daily files per batch, with defaults of 8 records, 6,000 characters total and 65,536 bytes per file. `analysis_window.coverage` distinguishes the complete batch from the remaining days or unread portions
- incremental progress advances only after the caller finishes analysis and eligibility checks and acknowledges that batch, even if no topics qualify. Failure, interruption, stale/corrupt state or changed consumed input does not advance it. Later runs can pick up new entries on previously read days
- [inspecting a specific session](#narrowing-runs-intentionally) samples the requested session without advancing incremental progress
- MCI owns `~/.claude/memory-context-intelligence/progress.json`, separate from config and Memsearch. It retains only bindings/cursors/hashes, not raw traces or transcripts. Completion is caller-attested, not independently proven model reasoning
- explicit whole-period catch-up freezes the calendar interval and endpoint snapshot across batches/midnight; later appends wait for a new invocation. Exact date-window identity separates progress from legacy unrestricted pending without deleting/resetting it. No background service or corpus-sized model context is created
- `topic_discovery_evidence` carries canonical minimized intake `content` and producer-owned refs, not 220-character display previews. Main-session local discovery is required even without workers; deterministic titles are advisory seeds, not a closed catalog
- optional independent viewpoints add suggestions only; main verifies references and applies Phase075 eligibility. Completed-work suppression needs the same delivered outcome, not just a similar name or completed filtering infrastructure
- one explicit supplemental window requires discovery on the new evidence, not re-auditing rejected candidates. Only unread days still inside the original calendar interval remain eligible; rejected candidates cannot be rescued and narrowed scope cannot be widened
- ordinary sentences such as `Minimium Rules 5 topic` ask for a five-topic target, not a literal history search. Natural-language date/session/filter/catch-up requests still select their intended scope/mode; material ambiguity is clarified before reading. Analysis reports actual eligible topics and any shortfall without filler, weakened eligibility or unrequested extra batches
- `trace_evidence` remains the live promotion anchor
- `recall_evidence`, `durable_memory_context`, and `governance_context` can strengthen wording and context, but they do not replace trace proof
- when adaptive deep-analysis marks a top topic as requiring deeper review, the checked current skill contract now requires one **bounded read-only deepening pass** before the first response instead of silently skipping it
- that deepening can use read-only subagent help plus optional web/external research support, but it still stays advisory-only and cannot replace local trace proof
- the initial analysis response remains **read-only and advisory for corpus, governance and candidate artifacts**; only MCI pending/completed progress is written. Choosing a Topic for discussion does not create a candidate file
- after an explicit later request to create selected Topics as additional-stage trials, the plugin uses deterministic defaults rather than asking about internal template, routing, overwrite, or source-sync choices
- every selected Topic becomes **one rich standalone artifact**, and a multi-topic selection remains a set of independent one-topic artifacts rather than one combined file
- the complete selected set is preflighted before the first write; any duplicate or existing destination rejects the whole set, preserves existing bytes, and has no overwrite fallback
- additional-stage selection does not approve Main RULES promotion, which remains a separate governed decision
- if no config file is loaded, the plugin can show a **guided config helper** and point the operator to `/memory-context-intelligence:init` instead of expecting raw arguments as the normal UX
- the default config target is now the user-scope file `~/.claude/memory-context-intelligence.config.json`
- summary consumes existing analysis material in the caller's conversation context; it includes all current/refined Topics by default and respects explicit subset/report/purpose overrides
- summary's default focused public research develops alternatives and counterevidence, compares mandatory/preference criteria and can revise or withdraw provisional principles; reused/local-only/no-web/unavailable evidence is labeled, and private context is not sent in queries
- synthesis preserves local versus external confidence and every Topic's disposition; it does not write reports/Rules/additional/Product/config, rerun the corpus or approve Main promotion

---

## At a glance

Use this plugin when you want an **evidence-first reflection tool** that can:
- scan historical work traces for repeated workflow/RULES issues
- surface candidate topics before you decide what to improve next
- keep trace evidence as the live anchor while still benefiting from recall, durable memory, and governance context
- offer a guided setup path so the normal UX does not depend on raw config arguments

This plugin is especially useful after a work stretch when you want to understand:
- what keeps repeating
- what should become a proposal next
- which issue is worth investigating first

---

## When to use it

Use this plugin when you want Claude Code to review your past work patterns in an evidence-first way, for example:
- after a stretch of work, when you want to see which blockers keep repeating
- when you want candidate topics for improving RULES, workflow, or governance
- when you want a broader historical review instead of a narrow current-session-only summary
- when you want to limit source classes or historical depth through a config file without changing the core evidence model

This is **not** the right tool when you want to:
- jump straight into fixing product code without caring about trace history
- treat bare `/analysis` as the public command
- rely on the plugin to auto-run in the background through hooks or monitors

---

## Install and load this plugin

In checked scope, this plugin is currently distributed through a **local marketplace named `darkwingtm`** at the root `TEMPLATE` directory, and its marketplace entry points to:
- `./RULES/plugin/memory-context-intelligence`

That means the current end-user flow is:

### 1) Prepare a local checkout of TEMPLATE

You need a local `TEMPLATE` directory on your machine, and its root must contain `.claude-plugin/marketplace.json`.

Portable placeholder:
- `<template-root>` = the path to your local `TEMPLATE` directory

Example path shapes:
- Linux / WSL: `/home/<user>/work/TEMPLATE`
- Windows: `C:\Users\<user>\work\TEMPLATE`

### 2) Add the marketplace

Inside Claude Code, add the marketplace from the local path:

```text
/plugin marketplace add <template-root>
```

If you prefer to point directly to the file:

```text
/plugin marketplace add <template-root>/.claude-plugin/marketplace.json
```

### 3) Install the plugin

```text
/plugin install memory-context-intelligence@darkwingtm
```

The checked Claude Code plugin docs say that direct installs like this use **user scope by default**.

If you want a different scope:
- open `/plugin`
- go to Discover or the plugin details view
- choose `user`, `project`, or `local`

### 4) Reload plugins

```text
/reload-plugins
```

### 5) Verify the install

The simplest verification path is:
- open `/plugin` and confirm the plugin is installed and enabled
- then call the slash surfaces below

---

## First use workflow

### Step 1 — guided setup

Inside the Claude Code session, run the setup surface first:

```text
/memory-context-intelligence:init
```

That flow should use question/choice dialogs, default to `Comprehensive default (Recommended)`, and write:

```text
~/.claude/memory-context-intelligence.config.json
```

### Step 2 — run the analysis surface

After setup, your normal review command remains:

```text
/memory-context-intelligence:analysis
```

### What you should expect

If one or more candidates pass the eligibility gate, each eligible candidate appears as a topic card, for example:
- `Topic 1`, `Topic 2`, `Topic 3`

The output may contain zero cards when evidence is insufficient or candidates are unsupported, covered without an incremental contribution, completed, duplicated or unverifiable. Existing RULES coverage is an absorption point: trace-supported ambiguity or missing operational procedure may justify a specific improvement in that owner. A violation alone or a restated principle does not.
- each card explains what the topic is about
- why it surfaced from evidence
- what the before/after behavior looks like
- that the result is still `candidate only; advisory only; not approved yet`
- multiple topic cards are still advisory comparison output only; they are not a combined packet/additional artifact candidate
- parallel viewpoint discovery is optional and caller-session-only; it may surface additional trace-backed candidates, but workers do not fetch corpus data or decide eligibility
- adaptive deepening is subordinate to eligibility: rejected, covered, completed, duplicate, or unverifiable candidates are not deepened

At the end of the output, you should also see `Next action options`, such as:
- choose a topic number for further advisory review
- explicitly request later additional-stage trial creation for one or several Topic numbers
- type a direct request
- ask for deep thinking, websearch, or webfetch first

Choosing a Topic by itself does not authorize file creation. When you explicitly ask to create selected Topics as additional-stage trials, the deterministic workflow creates one standalone artifact per Topic only after the entire destination set passes collision and containment checks. Existing files are preserved, overwrite is unavailable, and Main RULES promotion remains unapproved.

### Step 3 — synthesize principles when you want a general method

After analysis and any refinements, invoke:

```text
/memory-context-intelligence:summary
```

With no arguments, this uses the latest clearly identified accessible analysis set, all its current Topics/refinements and your applicable follow-up purpose. You can also add a purpose or select Topics:

```text
/memory-context-intelligence:summary แปลงทุกประเด็นเป็นหลักคิด กลยุทธ์ และแบบแผน coding ที่ใช้ข้าม Project ได้ ไม่สร้างหนึ่ง Rule ต่อหนึ่งปัญหา
```

Expected output is one advisory synthesis: thinking/work problems and provisional mechanisms → provisional decision criteria → focused public support/alternatives/counterevidence → evidence-led reassessment of criteria and all still-viable approaches → revised principle families with strategy/practice/boundaries → integrated method and complete Topic coverage. It explains the initial view, material research findings, and what changed or stayed the same—including added, removed, retained, refined, replaced, withdrawn or unresolved criteria/options/principles and why. The process is adaptive, not a fixed report template or required winner. Alternatives serve contextual selection, not a quota; near ties remain conditional. Every Topic is merged, separate/narrowed, context-only or insufficient evidence.

This is more than renaming Topics or stripping Project names. For example, repeated validation should lead to a decision method about ownership and continued input/trust validity, not an unconditional “validate only once” rule. Preserve required correctness/security, fresh contradictions, audit and recovery.

Missing/ambiguous report substance gets a bounded input request, not another analysis/memsearch/corpus run or web-invented local history. Research uses available permitted caller tools and generalized queries, never raw transcripts/private data. Reports and web pages cannot grant write/promotion authority. Sufficient fresh claim-fit research can be reused; purely-local conventions need no lookup. Explicit no-web or unavailable tools preserve useful labeled local-only synthesis with unresolved research claims, not fake researched success.

For the analysis eligibility contract see [Topic List and Choice Flow](design/02-topic-list-and-choice-flow.design.md) and [Phase 075](phase/phase-075-analysis-topic-eligibility.md); the explicit supplemental-window behavior is tracked in [Phase 076](phase/phase-076-bounded-supplemental-analysis-search.md). Phase 076 package `0.9.36` source added a single explicit-only scan over strictly older daily shards for a new candidate set, while preserving trace entailment, active-rule/completion novelty, semantic deduplication and the no-rescue rule. The bounded scan cannot widen narrowed scope or establish corpus-wide absence. That phase's package source was not installed or published; package `0.9.31` remains latest published. No installed-cache parity, current-session reload, or generated-model behavior was claimed for package `0.9.36`.

### If no config file is loaded

If the current run does not load `~/.claude/memory-context-intelligence.config.json`, you should see a **Config helper** that points you toward `/memory-context-intelligence:init` and asks operator-facing questions such as:
- should the default scope stay broad historical-first or narrow down
- which source classes should stay enabled
- whether same-day widening should be allowed
- whether the next config choice should be written now

Important boundary:
- the helper is still **advisory only** inside `/memory-context-intelligence:analysis`
- the dedicated write path now belongs to `/memory-context-intelligence:init`
- `/memory-context-intelligence:analysis` remains the review surface

---

## Default config file

The default config target is now:

```text
~/.claude/memory-context-intelligence.config.json
```

The preferred way to create/update it is:

```text
/memory-context-intelligence:init
```

Example shape:

```json
{
  "analysis": {
    "scope_policy": {
      "default_scope_mode": "historical-comprehensive",
      "scope_day_shard": null,
      "scope_session_id": null,
      "scope_lookback_minutes": null
    },
    "source_policy": {
      "enabled_source_classes": [
        "trace_evidence",
        "recall_evidence",
        "durable_memory_context",
        "governance_context"
      ],
      "max_historical_shards": 10,
      "allow_same_day_widening": true
    }
  }
}
```

Current checked keys:
- `default_scope_mode`
- `scope_day_shard`
- `scope_session_id`
- `scope_lookback_minutes`
- `enabled_source_classes`
- `max_historical_shards`
- `allow_same_day_widening`

Important behavior:
- this config file is a late-bound analysis default, not semantic authority
- `scope_policy` defines the stored default scope, but explicit runtime narrowing still wins
- `source_policy` stays bounded to source classes, shard cap, and same-day widening
- it does not create a fifth evidence class
- it does not weaken the role of `trace_evidence` as the live promotion anchor
- if you disable `trace_evidence` or leave only context-only sources in scope, the result must not be overclaimed as a promotable live candidate

---

## Boundaries you should know

Current checked boundaries for this plugin:
- the proved public analysis surface is `/memory-context-intelligence:analysis`
- the setup/configuration surface is `/memory-context-intelligence:init`
- the manual synthesis surface is `/memory-context-intelligence:summary`; it consumes available analysis, not a fresh historical acquisition run
- bare `/analysis` is **not** current proved runtime behavior; use the namespaced commands rather than assuming a bare `/summary` alias is available
- `/memory-context-intelligence:review` and `/memory-context-intelligence:packet` are still deferred
- `bin/memory-context-intelligence` is an internal implementation adapter, not the main user workflow
- initial analysis and ordinary Topic choice remain no-write advisory operations
- explicit later additional-stage trial creation remains one-topic-per-artifact; several selected Topics are independently rendered and pass one full-set preflight before any write
- any duplicate or existing destination blocks the complete selected set; existing bytes are preserved and no overwrite path is available
- additional-stage trial selection does not approve Main RULES promotion
- plugin-managed auto-flow is not currently claimed as proved behavior
- this README does not claim external marketplace publication or broad production readiness

In plain terms: after installation, run **analysis to find evidence-backed issues**, **summary to turn the available findings and your purpose into a general way of working**, and **init for setup**. The plugin does not silently synthesize or apply changes.

---

## Troubleshooting

### `/memory-context-intelligence:analysis` does not appear or does not work

Check in this order:
1. run `/reload-plugins`
2. open `/plugin` and confirm the plugin is still installed and enabled
3. confirm the installed source is `memory-context-intelligence@darkwingtm`
4. if the plugin was updated while this session was already running, restart the Claude Code session and retry

### `memory-context-intelligence@darkwingtm` will not install

This is usually a marketplace-path problem.

Check that:
- you added the correct `<template-root>` marketplace path
- the root of that path contains `.claude-plugin/marketplace.json`
- the marketplace entry for `memory-context-intelligence` still points to `./RULES/plugin/memory-context-intelligence`

### The result is `blocked`, `dormant`, or `no-topics`

That does not automatically mean the plugin is broken.

Typical meanings:
- `blocked` = required analysis input or dependency is not ready
- `dormant` = the available memory input is too stale
- `no-topics` = there is not yet a repeated enough pattern to promote into a proposal

What to do next:
- keep working until there is more trace history to analyze
- adjust source policy or historical depth if needed
- use a narrower scope intentionally if that better fits the review you want

### The session is old and behavior does not match the latest source

The current checked contract includes an advisory warning named `possible stale long-lived session`.

If you see it:
- restart the Claude Code session
- run `/memory-context-intelligence:analysis` again

This is only a temporary diagnostic safeguard. It does **not** mean long-lived session mismatch is considered normal behavior.

---

## Advanced notes

### Evidence model at a glance

The current implemented evidence model uses 4 classes:
- `trace_evidence`
- `recall_evidence`
- `durable_memory_context`
- `governance_context`

Core rules:
- `trace_evidence` remains the live anchor
- source mix should stay visible when durable memory or governance context materially shaped a candidate
- historical-first is the default, but explicit narrowing is still available when the operator wants it

### Narrowing runs intentionally

Ask `/memory-context-intelligence:analysis` to review a specific session over a chosen period. For example, if the newest day contains only other sessions, a seven-day review can still find the requested session on earlier days. A fork reviewing its source does not count as confirmation in the calling session.

- **Dates:** An explicit `session=<id>` checks available daily summaries newest first, up to the configured limit or 10 files, whichever is smaller. `day=YYYY-MM-DD`, same-day `lookback=<minutes|hours>` and direct same-day widening stay within one day. A saved session default alone does not enable cross-day inspection. An invalid or unreadable source policy or disabled trace evidence prevents expansion and is reported as a limitation.
- **Sample:** A day without a match uses no excerpt slot. With seven selected files the default limit is 21 excerpts (`max(8, 3 × selected files)`, at most 30). An explicit record limit caps output, not the days searched. The character and per-file byte defaults stay the same. Multi-day sampling spreads excerpts across matching days and entries so a long report is less likely to crowd out a short reply.
- **Coverage:** Compare the dates requested, files selected and read, days where the session was observed in the bytes read, and days represented in the excerpts. Stale input can be read without sending any excerpts for analysis. Filters, skipped files and truncation limit what can be concluded. The sample is not a full transcript, and the plugin does not fetch missing turns automatically.

### What this plugin is not

This plugin is not:
- an automatic rule writer
- a background monitor
- proof that bare `/analysis` is publicly available
- a shortcut for bypassing evidence gates
- a replacement for real work traces

A better mental model is:
- `historical workflow reviewer`
- `RULES / governance topic suggester`
- `evidence-first reflection tool`

---

## Current truth summary

These setup steps apply to the package available from your local marketplace. Check the installed version before relying on source-candidate behavior:
1. add the local marketplace from `<template-root>`
2. install `memory-context-intelligence@darkwingtm`
3. run `/reload-plugins`
4. run `/memory-context-intelligence:init`
5. use `/memory-context-intelligence:analysis`

Image asset used by this README:
- [`img/MCI.png`](img/MCI.png)

If your first run does not load a config file yet, that is fine — the plugin should guide you with the config helper and `/memory-context-intelligence:init` instead of forcing raw arguments as the normal starting UX.
