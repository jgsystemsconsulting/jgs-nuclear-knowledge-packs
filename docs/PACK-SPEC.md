<!--
Copyright (c) 2026 JG Systems Consulting Ltd. - MPL-2.0 License (see ../LICENSE).
SPDX-License-Identifier: MPL-2.0
-->

# Pack Specification

A **knowledge pack** is a self-contained, installable agent skill built from one vetted
open source. It follows the [Agent Skills](https://github.com/agentskills/agentskills)
`SKILL.md` convention, so it loads in Claude Code, GitHub Copilot CLI, and Amp without
modification.

## Required layout (content packs)

```
packs/<slug>/
├── SKILL.md          # REQUIRED. Always-loaded index: frontmatter + core frameworks
│                     #   + chapter index + topic index. Keep body < ~4,000 tokens.
├── PACK.yaml         # REQUIRED. Provenance + licence metadata (schema below).
├── LICENSE           # REQUIRED. Reproduces the SOURCE's licence/terms.
├── chapters/         # REQUIRED. On-demand chapter files, chNN-<slug>.md.
│   └── chNN-*.md     #   Loaded only when a topic routes to them (progressive disclosure).
├── glossary.md       # optional: key terms, alphabetical, with chapter refs.
├── patterns.md       # optional: concrete techniques (when to use / how / trade-offs).
└── cheatsheet.md     # optional: decision rules, selection tables, tells & smells.
```

## `SKILL.md` rules

- **YAML frontmatter** with `name` (= folder slug) and a `description` that states what
  the pack covers **and its scope limits** (be honest about what the source is thin on).
- Body order: most important first (hosts truncate from the end on compaction).
  - `## When to use` (immediately followed by a `**Prerequisites:**` line naming what
    the reader should already have/know; enforced by tooling/check_release.py)
  - `## How to Use This Skill`
  - `## Core Frameworks & Mental Models` (~2,000 tokens: the toolkit, not a summary)
  - `## Chapter Index` (table linking every `chapters/chNN-*.md`)
  - `## Topic Index` (alphabetical term → chapter routing: this is how the agent
    navigates)
  - `## Supporting Files`
  - `## Scope & Limits` (what the pack does *not* cover; which source version)
- Every `chapters/` link in the index must resolve to a real file
  (`tooling/validate_pack.py` checks this locally).

## Chapter file rules

Reference-depth structure (prose bodies of knowledge): `Core Idea`, `Frameworks
Introduced`, `Key Concepts`, `Mental Models`, `Anti-patterns` (if any), `Key Takeaways`,
`Connects To`. Ground every claim in the source slice. **Do not invent frameworks the
source does not contain.** Synthesize compactly; never copy long verbatim passages
(both a quality rule and a licence-safety rule).

## `PACK.yaml` schema

```yaml
slug: <first-pack>                 # folder name, kebab-case
title: "[exact source title]"
publisher: "[publisher / rights holder]"
source_version: "[version (date)]"
license: "[the SOURCE licence, verbatim name]"
license_tier: 2                    # 1 | 2 | 3  (see docs/SOURCE-VETTING.md)
commercial_use: false              # false if NC; true if PD or non-NC
share_alike: true                  # true if SA: pack content inherits the licence
attribution_required: true
build:
  method: "[extraction + generation method used]"
  source_pages: <NNN>
  chapters: <NNN>
  built_on: "[YYYY-MM-DD]"
notes: >
  Example: a CC BY-NC-SA source yields a pack released under the same licence as the
  source, not the repo's MPL-2.0. Non-commercial; attribution and share-alike carried
  forward.
```

`title`, `publisher`, `license`, `license_tier`, and `commercial_use` are **mandatory**
and checked by `tooling/validate_pack.py`. `license_tier` must be 1, 2, or 3, never the
Excluded tier. **No `source_url` / source-material link is stored or published.** The
source is identified textually (title + publisher + version), and `publisher` carries the
attribution, per the no-source-link policy in [LICENSING.md](LICENSING.md).

## Installing packs (end user)

Root `install.py` installs every pack under `packs/` into a coding agent. Default target
is Claude Code (native folder copy under the vendor namespace).

```bash
python install.py --dry-run             # preview packs + target, write nothing
python install.py                       # Claude Code (default)
python install.py --agent openclaw      # one agent (see --list-agents)
python install.py --agent all           # every user-global agent
python install.py --flat                # native only: drop vendor namespace
python install.py --list-agents         # agents, kind, scope, base path
```

Native agents (`claude`, `openclaw`, `copilot`) receive a full pack folder. Transform
agents (`codex`, `gemini`, `cursor`) receive one file per pack with the `SKILL.md` index
inlined — see [other-agents.md](other-agents.md). After install, restart the agent and
invoke a pack by slug (for example `/<slug> <topic>`).

## Validation

```bash
python tooling/validate_pack.py packs/<slug>
```

Member kinds (`kind:` in SKILL.md frontmatter):

| Kind | Members | Requires | Skips |
|---|---|---|---|
| content pack (default) | the catalogue's content packs | Full layout above: `LICENSE` reproducing the source's terms and `chapters/` with at least one chapter | Nothing |
| `signpost` | sector signpost packs (e.g. `packs/<domain>-signpost`) | `SKILL.md` + `PACK.yaml`, all remaining checks | The `LICENSE` and `chapters/` checks (citation-only, zero reproduced content) |
| `orchestrator` | `packs/nuclear` | `SKILL.md` + `PACK.yaml`, all remaining checks | The `LICENSE` and `chapters/` checks (routes to packs, no source content). Its `SKILL.md` body carries the whole routing map and ships in every transform prompt, so it is reviewed against a 24,000-byte ceiling (a review criterion, not a gate). |

Checks: required files present, frontmatter valid, every chapter link resolves,
`PACK.yaml` mandatory fields filled, and `license_tier ∈ {1,2,3}`. Run this script
locally on every pack before merge. CI (`.github/workflows/validate.yml`) runs
self-contained inline twin gates and does **not** execute `validate_pack.py`.

### Gate greps

A gate grep is a grep whose pass condition is an exit code or an exact count stated as one runnable command line in the plan text. Every gate grep in a plan, test plan, task brief, or wave proof uses one of three approved forms: an anchored literal with no alternation for a single fixed anchor, grep -E when any alternation or grouped pattern is needed, or grep -F for a fixed string. A plain BRE pattern never carries a backslash-pipe alternation, and a pattern with an empty first alternation branch matches every line; both forms are banned in gate greps.

A negative-control grep, meaning a grep whose pass is exit 1, no output, or a count of 0, runs against the edited line range only, reached by a sed line-range pipe or a diff-range grep, and the plan names that range next to the gate. A file-wide count is invalid where legend or history text can pre-contain the marker. A positive-control grep prints the lines it matched so a reviewer can see which lines carried the proof.

Red-state and pre-edit gate patterns are substrings of the source line they check, taken verbatim and never paraphrased from a header, row label, or plan sentence. Where a table splits label and value across cells, grep the row id to print the row, then count the value on that printed line. The deferred-pin-licence-gap plan Gate 2 is the worked example of that shape; the signpost-r01-c03-fold deleted-row check is the worked example of the anchored literal.

Each gate grep records two printf smoke runs beside the gate, one must-match fixture and one must-not fixture, with both exit codes. Pass is exit 0 with the must-match line printed and the must-not line absent, and exit 1 with no output on the must-not line alone. A gate grep with no recorded smoke is unfinished authoring.

This criterion binds at plan ARL review, plan FCL review, and SDD brief extraction: every gate grep matches an approved form, every negative control is scoped to the edited range, every red-state pattern is a substring of its source line, and every gate grep has a recorded smoke.

### Brief fidelity

Every proof command in a plan, test plan, or task brief that runs after the implementer commits targets committed state by explicit range: `git diff BASE..HEAD`, `git diff --stat BASE..HEAD`, or `git log BASE..HEAD`, where BASE is the HEAD recorded before the task was dispatched. Test plans count as plan text under this rule. A bare `git diff` against the worktree appears only in a step that runs before that task commit step, and the step order in the plan makes that placement visible. `git status` output proves only that no uncommitted bytes remain and never stands in for scope proof. `HEAD~1` is never the range base. A scope proof that prints nothing because the bytes already committed is an authoring defect caught at plan review, not an execution pass.

Where a plan defers one commit to its final task, pre-commit proof names its form (`git diff` for unstaged bytes, `git diff --cached` for staged bytes) and post-commit proof uses the range form above.

Every proof or gate command block in a plan task ships as a fenced multi-line block with one command per line, using backslash continuation where one command wraps. No proof-block line carries a chained command line longer than 300 characters; a long grep chain is written as separate lines or a continued line, never as one long single-line chain. The 300-character budget exists because a proof line over a display or diff-review width cannot be compared by eye at review, so the budget bounds what a reviewer must eyeball. The block in the plan is canonical: the brief an executor reads carries the same bytes, and no step in brief extraction, dispatch, or reporting shortens, wraps, or paraphrases a command line.

Before dispatch, the controller confirms the brief contains the first and last nonblank lines of the task section verbatim, contains every proof-block line verbatim, and contains no line from the next task. A brief that fails any of the three checks is regenerated from corrected plan text; the executor never runs a shortened command.

This criterion binds at plan ARL review, plan FCL review, and SDD brief extraction, beside the Gate greps criterion: every post-commit proof uses the range form, every proof block is canonical multi-line within the line budget, and every brief passes the three-part fidelity check.
