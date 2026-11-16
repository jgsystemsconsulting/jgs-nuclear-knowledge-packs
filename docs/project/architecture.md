# Architecture

## AD-1
status: accepted
source: 2026-11-06-scaffold-todo-guard

Scan raw text, not parsed fields. parse_simple_yaml skips block scalars and nested mapping headers, so notes and build.built_on never reach parsed meta. The guard reads PACK.yaml and LICENSE with read_text and scans lines.

## AD-2
status: accepted
source: 2026-11-06-scaffold-todo-guard

Keep three separate checks and three exact error strings, appended in built_on, notes, LICENSE order inside check_pack before return errors. Exact-list test asserts pin that order. No shared helper and no new module.

## AD-3
status: accepted
source: 2026-11-06-scaffold-todo-guard

build_pack behavior stays unchanged. Scaffolds still carry TODOs as author prompts. Rejection lives in validate_pack, so an unfilled scaffold fails validation instead of shipping silently.

## AD-4
status: accepted
source: 2026-11-06-scaffold-todo-guard

The test helper build_pack in tooling/test_validate_pack.py stays unchanged. New cases overwrite the helper-written PACK.yaml and LICENSE in place, so cases 1 to 21 keep their fixtures.

## AD-5
status: accepted
source: 2026-11-07-a01-btp-7-18-plc

Chapter files are the eight A-01 sketch topics with the filenames locked in spec 2026-11-07-a01-btp-7-18-plc. No ninth chapter. No rename that follows an unread BTP outline.

## AD-6
status: accepted
source: 2026-11-07-a01-btp-7-18-plc

PACK.yaml licence fields are license "Public Domain (US Government work, 17 U.S.C. 105)", license_tier 1, commercial_use true, share_alike false, attribution_required false. Scaffold TODO lines in PACK.yaml and LICENSE are replaced before validation.

## AD-7
status: accepted
source: 2026-11-07-a01-btp-7-18-plc

Orchestrator edits add routing rows for nrc-btp-7-18-plc only. Rows for A-02, A-03, and the A-04 package are not added. Files under packs/nrc-nuclear are not edited.

## AD-8
status: verified
source: 2026-11-10-a02-fork-guard

Guard mechanism is dual signal on the A-02 row only: status value deferred from the existing legend plus explicit DO-NOT-START guard text naming fork X1. No new status value and no legend edit. The row guard text carries the why, so the legend stretch from dependency or size to fork-blocked stays self-documenting on the row. Wave sequence item 2 at docs/PACK-BACKLOG.md:373 is not annotated in this package; the A-02 row is the status source of truth and the stale sequence listing is a documented residual owned by later routing or status-hygiene work.

## AD-9
status: verified
source: 2026-11-13-b09-routing-write

A terminal routing write is the routing or touch run earlier pack specs defer cross-pack staleness to. It may fix a stale deferral-tense line in a live pack body if the change is one line, names the now-live replacement in prose only with no slug link and no source-material URL, adds no substance or structure, and preserves named-only and pointer discipline. Everything beyond that narrow class stays owned by a future pack-touch run.

## AD-10
status: verified
source: 2026-11-13-ci-gate-probe-hardening

Snapshot, never mutate. Positive runs take cwd inside probe-private TemporaryDirectory. Input set is tracked file list from git ls-files -z at ROOT. Copies land in tree mirroring recorded relative paths with bytes copied, no links, so .git and untracked or gitignored inputs never enter.
Listing failure (no git, nonzero exit, empty listing, unparseable path) raises SystemExit naming cause and never falls back to running against ROOT.
Alternatives rejected: skip-on-sources, canonical move-aside with unique temp stash (still renames live checkout and needs restore protocol), allowlist parameter on consumer side (name collision class stays open).

## AD-11
status: verified
source: 2026-11-13-ci-gate-probe-hardening

Child decode in run_gate and check_release.py short-SHA call pinned encoding="utf-8", errors="replace" beside text=True. Child subprocess environment sets PYTHONIOENCODING="utf-8" so child stdout emits UTF-8 across all platforms. Never switch to raw bytes mode: text mode universal-newline translation preserved, so demo needles keep matching CRLF child output on Windows.

## AD-12
status: verified
source: 2026-11-13-ci-gate-probe-hardening

Module docstring stays plain string, no raw prefix. sources\ becomes sources/ and backslash leaves docstring entirely. Section-marker and catalogue prose survive verbatim, so native triple-quote literals need no rewrite.

## AD-13
status: verified
source: 2026-11-13-build-provenance-guard

Mechanism is one name, ".zcode", added to existing SKIP_DIRS set literal in check_release.py main(), matched by path part like every other member. No allowlist parameter, no .gitignore parsing, no glob rule, and no per-scan exemption. Any directory named .zcode at any depth is skipped, matching .build and .planning semantics; tracked-tree check (git ls-files, zero .zcode paths, .gitignore line .zcode/) boundary keeps skip from hiding shippable content. Explanation extends comment block already above SKIP_DIRS; no new document.

## AD-14
status: verified
source: 2026-11-13-build-provenance-guard

Provenance fallback is a maintainer procedure in existing docs only, Federal Register first and ADAMS second. No tooling fetches, parses, or validates Federal Register or ADAMS records, and no fallback URL is stored. Enforcement is pin-note review plus existing VERIFY gate in docs/PACK-BACKLOG.md acceptance checklist. Alternatives rejected: waiting for new NRC listing URL family (volatile, blocks re-checks), PDF cover sheet only (PDF body often not captured for pin-only packs), and automated listing fetch (network dependency and bot-wall variance for four metadata fields).
## AD-15
status: verified
source: 2026-11-13-nrc-non-lwr-pdc-rg-1-232

Contents provenance is fixed as first pin: RG 1.232 Rev 0 (April 2018) verified via Federal Register notice 83 FR 15178 (April 9, 2018), ADAMS ML17325A611, with no prior on-record listing pin and no on-record captured RG 1.232 body. PACK.yaml follows the live single-RG tier-1 pattern: license "Public Domain (US Government work, 17 U.S.C. 105)" (the Public Domain prefix satisfies check_release licences parity and the test_ci_gate P17 pin), license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, mirroring packs/nrc-risk-informed-rg-1-174/LICENSE, naming one source. Repository tooling stays under the repository MIT licence; dispatch wording "PACK.yaml license MIT" rejected because every tier-1 RG pack records Public Domain and check_release.py licences rule 6 exempts only licences starting with "Public Domain". A live NRC listing that resolves at build but conflicts with the FR pin stops the build for maintainer re-vetting per req-31; a dead or absent listing never blocks on the FR pin alone.

## AD-16
status: verified
source: 2026-11-13-nrc-non-lwr-pdc-rg-1-232

All nine new notes (seven chapters, glossary.md, cheatsheet.md) sit in the existing cluster "Regulatory Framework & Staff Review"; no new cluster is created despite the dispatch allowing one. The pack subject is design-criteria formulation under 10 CFR 50.34 and 10 CFR Part 52 application-content rules, the same licensing-frame family as packs/nrc-10cfr-part50-licensing-basis/ and packs/nrc-10cfr-part52-col/, and one-cluster placement keeps capability-map retrieval with those neighbours and limits THRESHOLDS edits to one cluster value (34 to 43) plus EXPECTED_NOTES_COUNT (92 to 101). A new cluster (for example Advanced Reactors & Non-LWR Licensing) is deferred until a second non-LWR pack (nrc-non-lwr-ticap-rg-1-233) ships; that later run re-clusters as one documented move. Rejected: Risk-Informed Decisionmaking (the pack is PDC development, not PRA adequacy) and a new nine-note cluster (single-pack clusters fragment retrieval and add threshold-key churn for no retrieval gain).

## AD-17
status: verified
source: 2026-11-13-nrc-non-lwr-ticap-rg-1-233

Contents provenance is fixed as first pin: RG 1.233 Rev 0 (June 2020) verified via Federal Register notice 85 FR 35339 (June 9, 2020), ADAMS ML20091L698, with no prior on-record listing pin and no on-record captured RG 1.233 or NEI 18-04 body. PACK.yaml follows the live single-RG tier-1 pattern: license "Public Domain (US Government work, 17 U.S.C. 105)" (the Public Domain prefix satisfies check_release licences parity and the test_ci_gate P17 pin), license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, mirroring packs/nrc-risk-informed-rg-1-174/LICENSE, naming one source. Repository tooling stays under the repository MIT licence; MIT never governs pack content. NEI 18-04 is a copyrighted industry document named only and never a pack source. A live NRC listing that resolves at build but conflicts with the FR pin stops the build for maintainer re-vetting per req-31; a dead or absent listing never blocks on the FR pin alone.

## AD-18
status: verified
source: 2026-11-13-nrc-non-lwr-ticap-rg-1-233

All nine new notes (seven chapters, glossary.md, cheatsheet.md) sit in the existing cluster "Regulatory Framework & Staff Review" and all nine notes of packs/nrc-non-lwr-pdc-rg-1-232/ stay put; no new cluster is created and no note moves cluster in this run. One-cluster placement keeps capability-map retrieval with the Part 50, Part 52, and RG 1.232 licensing-frame neighbours and limits THRESHOLDS edits to one cluster value (43 to 52) plus EXPECTED_NOTES_COUNT (101 to 110). The new cluster AD-16 anticipated "until a second non-LWR pack ships" is declined at that trigger in this run: dispatch fixes cluster counts 43 to 52 (52 equals 43 plus this pack alone, which requires zero moves), re-clustering two packs would touch 18 note assignments and two threshold keys for no retrieval gain before any retrieval evidence exists, and a later run may re-cluster as one documented move. Rejected: Risk-Informed Decisionmaking (the pack is licensing-basis and application-content methodology, not PRA adequacy) and a new eighteen-note non-LWR cluster (no retrieval evidence, contradicts the dispatched count).

## AD-19
status: verified
source: 2026-11-13-nrc-fire-rg-1-189

Contents provenance is fixed as first pin: RG 1.189 Rev 5, Fire Protection for Nuclear Power Plants (October 2023; published November 2023), verified via Federal Register notice 88 FR 76989 (November 8, 2023; notice 2023-24621), ADAMS ML23214A287, with no prior on-record listing pin and no on-record captured RG 1.189 PDF body. PACK.yaml follows the live single-RG tier-1 pattern: license "Public Domain (US Government work, 17 U.S.C. 105)" (the Public Domain prefix satisfies check_release licences parity and the test_ci_gate P17 pin), license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, mirroring packs/nrc-risk-informed-rg-1-174/LICENSE, naming one source. Repository tooling stays under the repository MIT licence; MIT never governs pack content. NFPA standards are copyrighted paywalled documents and are never a pack source; NFPA 805 and NFPA 804 appear only as signpost designations in packs/nuclear-signpost/. A live NRC listing that resolves at build but conflicts with the FR pin stops the build for maintainer re-vetting per req-31; a dead or absent listing never blocks on the FR pin alone.

## AD-20
status: verified
source: 2026-11-13-nrc-fire-rg-1-189

All nine new notes (seven chapters, glossary.md, cheatsheet.md) sit in a new cluster "Fire Protection Programs" with THRESHOLDS 9; no existing note moves cluster in this run. EXPECTED_NOTES_COUNT moves 110 to 119. A dedicated cluster is taken this run rather than reusing Regulatory Framework & Staff Review or Risk-Informed Decisionmaking because fire protection program, fire hazards analysis, and post-fire safe shutdown queries form a distinct retrieval family from licensing-frame and PRA-adequacy queries, and the dispatch allows a new cluster. Rejected: Regulatory Framework & Staff Review (the pack is a plant fire protection program guide, not licensing-frame machinery) and Risk-Informed Decisionmaking (the pack covers deterministic fire protection and safe shutdown orientation with the performance-based NFPA 805 path named at framework depth only, not PRA adequacy).

## AD-21
status: verified
source: 2026-11-13-nrc-hsi-nureg-0700

Contents provenance is fixed as first pin: NUREG-0700 Revision 4, Human-System Interface Design Review Guidelines (January 2026; manuscript completed August 2025; authors J.M. O'Hara, S. Fleger, N. Hughes Green, and S. Morrow, BNL and NRC RES), ADAMS ML26022A094, verified via the official NRC NUREG-0700 publication page (reading-rm/doc-collections/nuregs/staff/sr0700/r4/), with no prior on-record pin in this repo and no on-record captured full guideline body. PACK.yaml follows the live tier-1 NRC pattern: license "Public Domain (US Government work, 17 U.S.C. 105)" (the Public Domain prefix satisfies check_release licences parity and the test_ci_gate P17 pin), license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, mirroring packs/nrc-risk-informed-rg-1-174/LICENSE, naming one source. Repository tooling stays under the repository MIT licence; MIT never governs pack content. A resolving live NRC listing that conflicts with the pinned revision, date, or ML number stops the build for maintainer re-vetting per req-31; a dead or absent listing never blocks when the ADAMS accession record confirms the same fields.

## AD-22
status: verified
source: 2026-11-13-nrc-hsi-nureg-0700

All nine new notes (seven chapters, glossary.md, cheatsheet.md) sit in a new capability cluster "Human Factors & HSI" with THRESHOLDS 9; no existing note moves cluster in this run. EXPECTED_NOTES_COUNT moves 119 to 128. A dedicated cluster is taken this run because control room HSI design, display and alarm review, computer-based procedures, and workstation design queries form a distinct retrieval family from licensing-frame, digital I&C design, and accident monitoring variable queries, and the dispatch allows a new cluster. Rejected: Regulatory Framework & Staff Review (the pack is HSI design review guidance, not licensing-frame machinery, even though SRP Chapter 18 frames its review use), Accident Monitoring (HSI scope is wider than post-accident variables, and merging would blur the RG 1.97 boundary), and Life Cycle & Requirements (the pack states design review principles, not a digital system life cycle).

## AD-23
status: accepted
source: 2026-11-14-safety-pin-sweep

Evidence route per source is fixed, matching the research outcome under the req-31 fallback rule (AD-14). RG 1.203 and RG 1.60 pins rest FR-first on Federal Register notices E6-1774 (71 FR 6794, 2006-02-09) and 2014-16297 (79 FR 40795, 2014-07-14), agreed by the recovered live Division 1 listing and the ADAMS PDF cover; the FR publication date is the notice date, never the document date. RG 1.208 and NUREG-0800 Chapter 15 have no Federal Register issuance or package notice on record, so the recovered live listing plus the ADAMS accession record is the primary evidence and each pin note states that no FR notice was found; Federal Register items E7-2372 (impending issuance) and 2010-10113 (RG 1.165 withdrawal) are corroboration only, never the pin source. The old division-1.html listing family returns 404 and is dead per the repo rule; the recovered regulations-legislation listing paths are the live listings, and a resolving live listing that conflicts on revision or date stops the sweep for that source. NUREG-0800 has no whole-book revision after 2007 and is maintained section-wise, so the Chapter 15 pin anchors on Section 15.0 Rev 3 and Table of Contents Rev 6 and never invents an SRP revision number. The RG 1.60 family core is proposed: 1.60, 1.61, 1.92, 1.122, and 1.132 with 1.208 cross-referenced, binding at P6; only 1.60 is a core seismic guide inside the 1.41 to 1.60 range, 1.142 is excluded as structural concrete, 1.70 is excluded as application format, 1.165 is excluded as withdrawn and replaced by RG 1.208, and 1.100 and 1.138 stay unpinned candidates until a later run pulls their ML numbers. This sweep is records work only: no tooling fetches, parses, or validates Federal Register or ADAMS data, and no URL lands in docs/PACK-BACKLOG.md.

## AD-24
status: accepted
source: 2026-11-14-safety-currency-split-guard

Binding decisions are recorded on the backlog rows, not in pin records. This run writes no pin and flips no status; the separate pin sweep owns the FR-first pin writes and its research file stands as the fact store for pin values, restated inline here without citation. The Chapter 15 split follows the listing structure: the 15.0 family is the cross-cutting methods and radiological spine (15.0 ties to RG 1.203 method review at 15.0.2, and 15.0.1 and 15.0.3 carry radiological consequence methods), so E-02 ships as that overview pack while 15.1 to 15.8 become future event-class packs, one future row per group at most, with combined multi-ID sections kept as one source artifact per listing package and the legacy radiological appendices left to the 15.0.3 pointer the listing already gives new applications. Alternatives rejected: one oversized Chapter 15 pack (37 listing rows and roughly 280 partially fetched pages rot on every section-wise SRP revision and exceed the one chapter to one pack pattern the E-02 row itself qualifies with the split if huge note), event-class packs first with no spine pack (every event pack would restate the same methods and radiological basis), and waiting for draft Section 15.0 Rev 4 to finalize (a 2023 draft above a 2007 final blocks nothing and may never issue in that form). The RG 1.208 currency verdict treats periodic review state from the live listing as the evidence: the 2021 Revise result stands, no later periodic review row exists, and the DG-1462 Rev 1 path plus the DG-1471 Draft Rev 2 are watch items named in the row so a later build re-checks them, never sources. The RG 1.60 family binds the verified core set 1.60, 1.61, 1.92, 1.122, and 1.132 with 1.208 cross-referenced; only 1.60 is a core seismic guide inside 1.41 to 1.60, so the family reaches outside that band by design, while 1.142 (structural concrete) and 1.70 (application format) stay out and 1.100 and 1.138 stay unpinned candidates because no ML accession was pulled for either. Enforcement is row-note review plus the package dependency order (P5 then P6 then body builds); no tooling fetches or validates listing, Federal Register, or ADAMS data, and no URL lands in docs/PACK-BACKLOG.md per req-31 and AD-14.

## AD-25
status: verified
source: 2026-11-14-ci-gate-snapshot-lifecycle

Cleanup mechanism is a nested try/finally inside the two-attempt loop. Each attempt constructs its TemporaryDirectory inside the outer try so a creation OSError records last_error and the loop advances from the default temp location to ROOT. The accepted candidate local is set to None before break, so the finally clause cleans only unaccepted candidates and the positive-run finally block keeps sole ownership after acceptance. SystemExit and KeyboardInterrupt propagate unchanged through the finally after cleanup, so req-27 fail-closed behavior and AD-10 snapshot semantics stand. Rejected: except BaseException with manual re-raise (easy to swallow the abort by mistake), a context-manager helper spanning the attempt loop (a with block cannot span break without the same disarm state under another name), atexit registration (cleanup deferred past the abort and lost when the process is hard killed), and delete=False with a name-based sweep (weakest guarantee and a second deletion path by name).

## AD-26
status: verified
source: 2026-11-14-gate-grep-discipline

The gate-grep authoring rule lives in docs/PACK-SPEC.md as a Gate greps subsection under the Validation section, the maintained-doc home a plan author already opens for gate and validation commands; that section gives the validate_pack command, the member-kind table, and the checks validate_pack runs. docs/PACK-SPEC.md is a required file in tooling/check_release.py and is scanned by the release gate, so the rule text is held to maintained-doc standards. docs/FLEET-CONVENTIONS.md was rejected because it ships to every minted sector repo and states fleet layout and licensing rules; a repo-local grep discipline would land in repos that never run this pipeline. A new docs/ file was rejected because nothing would point a plan author at it. The rule fixes one criterion for plan review, applied at ARL and FCL plan review and at SDD brief extraction: every gate grep matches an approved form in req-48, any negative-control grep is scoped to the edited line range per req-49, red-state patterns are substrings of the source line per req-50, and each grep has a recorded negative-control smoke per req-51. Enforcement is review, not a new lint, because plan text under docs/superpowers/ is outside the release-gate scan and a scanner would flag triage logs that quote bad patterns as evidence. Historical boundary: executed plan artifacts are records and are not rewritten, with one exception, the still-wrong dependency-order command and the marker-count scope boundary beside it in the wave1-sequence-order-fix plan, corrected because future wave re-reviews re-read that plan as proof machinery. Briefs are regenerated at execution, so the rule reaches them through the plan text they extract from, not through saved brief files.

## AD-27
status: verified
source: 2026-11-14-sdd-brief-fidelity

The fix lands in two layers and the repo layer carries the rule. Brief proof commands are authored in plan text in this repo, so the committed-state range form and the multi-line canonical block form are recorded once in docs/PACK-SPEC.md under Validation, beside the gate-grep rule a plan author already reads there, and bind at plan ARL review, plan FCL review, and SDD brief extraction. The extractor script is user-owned config outside this repo git history, installed in three byte-identical copies; it gains only an unclosed-fence stop and a byte count, so a skill update that overwrites the script loses the guard but never the rule, and any machine without the patch still authors faithful briefs. A script-only fix was rejected because nothing in the current extractor truncates a long line (a 932 character command line extracted byte-identical at spec authoring) and because committed-state targeting is plan authoring, not extraction. docs/skill-usage.md and docs/other-agents.md were rejected as rule homes because both are end-user install docs for pack consumers who never run this pipeline. Editing the prompt templates was rejected because the reviewer templates already take explicit BASE..HEAD ranges; the vacuous proofs live in plan-authored step text. History boundary matches the gate-grep run: executed plans stay unrewritten, and briefs regenerate from plan text under the new rule.

## AD-28
status: verified
source: 2026-11-15-b03-part21-defect-reporting

Contents provenance is fixed as a dual pin. Source one is 10 CFR Part 21, Reporting of Defects and Noncompliance, from eCFR at the build-time As-of date, with research pin-check 2026-11-15 (title 10 current as of 2026-11-12) recorded in PACK.yaml in the Part 50 pack form. Source two is RG 1.234 Rev 1, Evaluating Deviations and Reporting Defects and Noncompliance, available March 26, 2024, ADAMS ML24038A311, verified FR-first via Federal Register notice 2024-06392, 89 FR 20845-20846, with no newer draft or revision found at research. The Rev 1 title drops the Rev 0 suffix Under 10 CFR Part 21 and the pack pins the Rev 1 form. PACK.yaml follows the live tier-1 pattern: license "Public Domain (US Government work, 17 U.S.C. 105)", license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, naming both sources. CFR text and regulatory guides are US Government works; the Federal Register issuance notice states regulatory guides are not copyrighted. Repository tooling stays under the repository MIT licence and MIT never governs pack content. At build the executor re-checks the eCFR title 10 As-of date and replaces the research As-of value if it moved, and a resolving live NRC listing that conflicts with the RG pin stops the build for maintainer re-vetting per req-31.

## AD-29
status: verified
source: 2026-11-15-b03-part21-defect-reporting

All nine new notes (seven chapters, glossary.md, cheatsheet.md) sit in the existing cluster "Regulatory Framework & Staff Review"; no new cluster is created and no existing note moves cluster in this run. EXPECTED_NOTES_COUNT moves 128 to 137 and that cluster THRESHOLDS value moves 52 to 61, refreshed from regen output. Part 21 is a Theme B licensing and regulatory framework duty that pairs with Parts 50, 52, and 53 and depends on B-01 in the backlog, so retrieval belongs with the live Part 50 and Part 52 packs. Rejected: Quality Assurance Criteria (that cluster is the Appendix B criterion lookup and RG 1.28 QA program family; Part 21 evaluation, notification, and enforcement duties are wider than QA program criteria and merging would blur both) and a new defect-reporting cluster (one nine-note pack with no retrieval evidence; a later run may re-cluster as one documented move if evidence appears).

## AD-30
status: verified
source: 2026-11-15-b04-srp-intro-review-process

Contents provenance is fixed as a single pin: NUREG-0800 Introduction, Revision 2, March 2007 (ADAMS document date 2007-03-29), ML070630046, from the live Cover, Table of Contents, and Introduction listing plus ADAMS PDF cover metadata recorded in docs/superpowers/research/2026-11-15-b04-srp-intro-review-process-research.md, with no Federal Register issuance notice found for the March 2007 package and no Introduction PDF body captured for pack shipping. PACK.yaml follows the live tier-1 pattern: license "Public Domain (US Government work, 17 U.S.C. 105)", license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, naming one source. Repository tooling stays under the repository MIT licence and MIT never governs pack content. At build the executor re-checks the listing pin; a resolving live listing that conflicts with the recorded title, revision, date, or ML stops the build for maintainer re-vetting per req-31, and a dead, absent, or bot-walled listing never blocks on the recorded listing-plus-ADAMS pin alone. The SRP is maintained section-wise after 2007; this pack never invents a whole-book revision number.

## AD-31
status: verified
source: 2026-11-15-b04-srp-intro-review-process

All seven new notes (five chapters, glossary.md, cheatsheet.md) sit in the existing cluster "Regulatory Framework & Staff Review"; no new cluster is created and no existing note moves cluster in this run. EXPECTED_NOTES_COUNT moves 137 to 144 and that cluster THRESHOLDS value moves 61 to 68, refreshed from regen output. The pack subject is how staff use the Standard Review Plan in safety reviews, the licensing-frame and staff-review family of the live Part 50 and Part 52 packs, so retrieval belongs with those neighbours. Rejected: a new SRP or staff-review-process cluster (one seven-note pack with no retrieval evidence, under a cluster name that would promise chapter coverage the whole-SRP exclusion forbids) and splitting notes across clusters (the Introduction is one document; fragmenting its notes would blur the single-source boundary).

## AD-32
status: verified
source: 2026-11-15-d03-nureg-1855-uncertainty

Contents provenance is fixed as a single pin: NUREG-1855, Guidance on the Treatment of Uncertainties Associated with PRAs in Risk-Informed Decisionmaking (Final Report), Revision 1, March 2017 (ADAMS DocumentDate 2017-03-31), ML17062A466, recorded in docs/superpowers/research/2026-11-15-d03-nureg-1855-research.md. The FR-first route found no final issuance Federal Register notice; the draft records are E8-2082 (73 FR 6746) and 2013-08693 (78 FR 22349), and Federal Register notice 2018-01901 (83 FR 4520) cross-cites ML17062A466. The live regulations-legislation listing and ADAMS PDF metadata confirm the title, revision, date, and accession; the old reading-rm path returning 403 to bare fetches is a dead channel, not a content verdict. Revision 1 is pinned as the single current PDF; Volume 1 (March 2009, ML090970525) is historical only and Volume 2 was never published. The current title uses Decisionmaking as one word. PACK.yaml follows the live tier-1 pattern: license "Public Domain (US Government work, 17 U.S.C. 105)", license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, naming one source. Repository tooling stays under the repository MIT licence and MIT never governs pack content. At build the executor re-checks the listing pin; a resolving live listing that conflicts with the recorded title, revision, date, or ML stops the build for maintainer re-vetting per req-31, and a dead, absent, or bot-walled listing never blocks on the recorded FR cross-cite plus listing plus ADAMS pin alone.

## AD-33
status: verified
source: 2026-11-15-d03-nureg-1855-uncertainty

All eight new notes (six chapters, glossary.md, cheatsheet.md) sit in the existing cluster "Risk-Informed Decisionmaking"; no new cluster is created and no existing note moves cluster in this run. EXPECTED_NOTES_COUNT moves 144 to 152 and that cluster THRESHOLDS value moves 16 to 24, refreshed from regen output. The pack subject is treatment of uncertainties associated with PRAs in risk-informed decisionmaking, the same family as the live RG 1.174 and RG 1.200 packs whose notes make the cluster 16, so retrieval belongs with those neighbours. Rejected: Regulatory Framework & Staff Review (NUREG-1855 is PRA uncertainty guidance for risk-informed decisions, not licensing-frame or staff-review-process machinery) and a new PRA uncertainty cluster (one eight-note pack with no retrieval evidence, fragmenting retrieval from the two packs this pack pairs with).

## AD-34
status: verified
source: 2026-11-16-d04-srp-ch19-pra-review

Contents provenance is fixed as section-wise pins: NUREG-0800 Chapter 19 (live hub label "Chapter 19, Severe Accidents"), each section pinned in docs/superpowers/research/2026-11-16-d04-srp-ch19-pra-review-research.md, 19.0 Final Rev. 3 12/2015 ML15089A068 (FR 2016-02564, 81 FR 6897, effective 2016-03-10), 19.1 Rev. 3 09/2012 ML12193A107 (FR 2012-23347, 77 FR 58590, effective 2012-10-22), 19.2 Initial 06/2007 ML071700658, 19.3 Rev. 0 06/2014 ML14035A149, 19.4 Rev. 0 06/2015 ML13316B202, 19.5 Rev. 0 04/2013 ML12276A112, from the live chapter listing plus ADAMS PDF metadata on the two headline sections, with no section PDF body captured for pack shipping. PACK.yaml follows the live tier-1 pattern: license "Public Domain (US Government work, 17 U.S.C. 105)", license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, naming one source. Repository tooling stays under the repository MIT licence and MIT never governs pack content. At build the executor re-checks the chapter listing per section; a resolving live listing conflict on any pinned section's title, revision, date, or ML stops the build for maintainer re-vetting per req-31, and a dead, absent, or bot-walled listing never blocks on the recorded listing-plus-ADAMS pins alone. The SRP is maintained section-wise after 2007; this pack never invents a whole-book or whole-chapter revision number.

## AD-35
status: verified
source: 2026-11-16-d04-srp-ch19-pra-review

All seven new notes (five chapters, glossary.md, cheatsheet.md) sit in the existing cluster "Risk-Informed Decisionmaking"; no new cluster is created and no existing note moves cluster in this run. EXPECTED_NOTES_COUNT moves 152 to 159 and that cluster THRESHOLDS value moves 24 to 31, refreshed from regen output. The pack subject is staff review of PRA in applications, the risk-informed family of the live RG 1.174, RG 1.200, and NUREG-1855 packs, so retrieval belongs with those neighbours. Rejected: a new severe-accidents or SRP-chapter cluster (one seven-note pack with no retrieval evidence, under a name that would promise chapter coverage the slice fence forbids) and splitting notes across clusters (the chapter slice is one fence record; fragmenting it would blur the slice boundary).

## AD-36
status: verified
source: 2026-11-16-a03-srp-ch7-ic-overview

Contents provenance is fixed as section-wise pins: NUREG-0800 Chapter 7 (live hub label "Chapter 7, Instrumentation and Controls"), each slice piece pinned in docs/superpowers/research/2026-11-16-a03-srp-ch7-ic-overview-research.md, 7.0 Rev. 7 08/2016 ML16020A049, 7.1 Rev. 6 08/2016 ML16020A050, Appendix 7.0-A Rev. 6 08/2016 ML16019A085, Appendix 7.1-A Rev. 6 08/2016 ML16019A088, all issued through Federal Register notice 2016-20873 (81 FR 60029, effective 2016-09-30) with draft notice 2015-23185 (80 FR 55654) behind them, from the live chapter listing plus ADAMS PDF metadata, with no section PDF body captured for pack shipping. PACK.yaml follows the live tier-1 pattern: license "Public Domain (US Government work, 17 U.S.C. 105)", license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, naming one source. Repository tooling stays under the repository MIT licence and MIT never governs pack content. At build the executor re-checks the chapter listing per slice piece; a resolving live listing conflict on any pinned piece's title, revision, date, or ML stops the build for maintainer re-vetting per req-31, and a dead, absent, or bot-walled listing never blocks on the recorded listing-plus-ADAMS pins alone. The SRP is maintained section-wise after 2007; this pack never invents a whole-book or whole-chapter revision number.

## AD-37
status: verified
source: 2026-11-16-a03-srp-ch7-ic-overview

All seven new notes (five chapters, glossary.md, cheatsheet.md) sit in the existing cluster "Regulatory Framework & Staff Review"; no new cluster is created and no existing note moves cluster in this run. EXPECTED_NOTES_COUNT moves 159 to 166 and that cluster THRESHOLDS value moves 68 to 75, refreshed from regen output. The pack subject is SRP Chapter 7 review-process orientation at system level, the same staff-review frame as the live Part 50 and SRP Introduction packs and the Chapter 7 BTP-depth material the nuclear and BTP 7-18 packs already carry, so retrieval belongs with the staff-review cluster. Rejected: Life Cycle & Requirements (some IC notes sit there, but this pack is review-process orientation, not life-cycle guidance) and a new instrumentation-and-controls cluster (one seven-note pack with no retrieval evidence, under a name that would promise chapter coverage the slice fence forbids).

## AD-38
status: verified
source: 2026-11-16-g02-part73-physical-security

Contents provenance is fixed as the live eCFR structure: 10 CFR Part 73, Physical Protection of Plants and Materials, pinned at the title 10 issue date 2026-11-12 recorded in docs/superpowers/research/2026-11-16-g02-part73-physical-security-research.md, with the civil power-reactor slice sections 73.1, 73.20, 73.50, 73.55, 73.56, 73.58, 73.100, 73.110, 73.120, and the Subpart T family pinned from the eCFR structure listing and the amendment history carried at one depth through Federal Register notices 2023-03944 (88 FR 15864) and 2015-27855 (80 FR 67264); no ADAMS publication pin and no section body text captured for pack shipping. PACK.yaml follows the live tier-1 pattern: license "Public Domain (US Government work, 17 U.S.C. 105)", license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, naming one source. Repository tooling stays under the repository MIT licence and MIT never governs pack content. At build the executor re-fetches the eCFR structure at the pinned issue date (or the current issue date if eCFR has advanced, with any section-list change stopping the build for maintainer re-vetting per req-31) and confirms the slice inventory still stands; a dead or absent eCFR response never blocks on the recorded structure alone. The pack is a shape map only: the safeguards boundary (Subpart D, sections 73.21, 73.22, 73.23) is named once and no safeguards-handling content ships per the backlog never-02 class.

## AD-39
status: verified
source: 2026-11-16-g02-part73-physical-security

All seven new notes (five chapters, glossary.md, cheatsheet.md) sit in the existing cluster "Regulatory Framework & Staff Review"; no new cluster is created and no existing note moves cluster in this run. EXPECTED_NOTES_COUNT moves 166 to 173 and that cluster THRESHOLDS value moves 75 to 82, refreshed from regen output. The pack subject is the physical security regulatory shape for civil power reactors, the same staff-review and licensing-frame cluster as the live Part 50, SRP Introduction, and cyber packs, so retrieval belongs with the staff-review cluster. Rejected: a new physical-security cluster (one seven-note pack with no retrieval evidence, under a name that could promise protection content the shape-map fence forbids) and Cyber Security Programs (only the 73.110 role naming touches cyber, which stays one statement with the live cyber pack owning that guidance).

## AD-40
status: verified
source: 2026-11-16-nrc-transient-analysis-rg-1-203

Contents provenance is fixed as a single pin: Regulatory Guide 1.203, Transient and Accident Analysis Methods, Rev. 0, December 2005 (guide cover date; ADAMS XMP corroboration blocked this pass by Wayback rate limiting and recorded), ML053500170, issued through Federal Register notice E6-1774 (71 FR 6794, February 9, 2006), recorded in docs/superpowers/research/2026-11-16-nrc-transient-analysis-rg-1-203-research.md, with the guide body not captured for pack shipping. The companion SRP section 15.0.2 (December 2005, ML053550265, DocumentDate 20060126, ADAMS XMP confirmed) is recorded as the E-02 pairing neighbour, not a pack source. PACK.yaml follows the live tier-1 pattern: license "Public Domain (US Government work, 17 U.S.C. 105)", license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, naming one source. Repository tooling stays under the repository MIT licence and MIT never governs pack content. At build the executor re-checks the pin (FR record re-fetch confirming 71 FR 6794 names RG 1.203 and ML053500170); a resolving FR conflict stops the build for maintainer re-vetting per req-31, and a dead FR endpoint never blocks on the recorded pin alone. The guide remains Rev. 0; no later revision notice was found.

## AD-41
status: verified
source: 2026-11-16-nrc-transient-analysis-rg-1-203

All seven new notes (five chapters, glossary.md, cheatsheet.md) sit in the existing cluster "Regulatory Framework & Staff Review"; no new cluster is created and no existing note moves cluster in this run. EXPECTED_NOTES_COUNT moves 173 to 180 and that cluster THRESHOLDS value moves 82 to 89, refreshed from regen output. The pack subject is evaluation-model method expectations, the same staff-review frame as the live Part 50, SRP Introduction, and RG family packs, so retrieval belongs with the staff-review cluster. Rejected: a new transient-analysis cluster (one seven-note pack with no retrieval evidence) and Cyber Security Programs or any analysis-methods cluster (wrong frame; the guide is staff method guidance, not plant systems or cyber content).

## AD-42
status: verified
source: 2026-11-16-nrc-srp-ch15-accident-analysis

Contents provenance is fixed as section-wise pins: NUREG-0800 Chapter 15 (live hub label Transient and Accident Analysis), each slice piece pinned in docs/superpowers/research/2026-11-16-nrc-srp-ch15-accident-analysis-research.md, 15.0 Rev. 3 03/2007 ML070710376, 15.0.1 Rev. 0 07/2000 ML003734190, 15.0.2 Rev. 0 03/2007 ML070820123, 15.0.3 Initial Issuance 03/2007 ML070230012, from the live chapter listing plus ADAMS PDF metadata on the headline sections, with no section body text captured for pack shipping; Draft Rev. 4 (07/2023, ML22319A149, FR 2023-22052 and 2023-16398) is pending and not the current final. PACK.yaml follows the live tier-1 pattern: license "Public Domain (US Government work, 17 U.S.C. 105)", license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, naming one source. Repository tooling stays under the repository MIT licence and MIT never governs pack content. At build the executor re-checks the chapter listing per slice piece; a resolving live listing conflict on any pinned piece's title, revision, date, or ML stops the build for maintainer re-vetting per req-31; a Draft Rev. 4 final issuance appearing between research and build stops the build; a dead, absent, or bot-walled listing never blocks on the recorded pins alone. The SRP is maintained section-wise after 2007; this pack never invents a whole-book or whole-chapter revision number.

## AD-43
status: verified
source: 2026-11-16-nrc-srp-ch15-accident-analysis

All seven new notes (five chapters, glossary.md, cheatsheet.md) sit in the existing cluster "Regulatory Framework & Staff Review"; no new cluster is created and no existing note moves cluster in this run. EXPECTED_NOTES_COUNT moves 180 to 187 and that cluster THRESHOLDS value moves 89 to 96, refreshed from regen output. The pack subject is SRP Chapter 15 staff review of transient and accident analysis, the same staff-review frame as the live Part 50, SRP Introduction, RG 1.203, and SRP Chapter 7 overview packs, so retrieval belongs with the staff-review cluster. Rejected: a new accident-analysis cluster (one seven-note pack with no retrieval evidence, under a name that could promise event-class coverage the slice fence forbids) and splitting notes across clusters (the 15.0 overview family is one slice; fragmenting it would blur the slice boundary).

## AD-44
status: verified
source: 2026-11-16-nrc-seismic-rg-1-208

Contents provenance is fixed as a single pin: Regulatory Guide 1.208, Performance-Based Approach to Define Site-Specific Earthquake Ground Motion, Rev. 0, March 2007, ML070310619, confirmed via the live listing page (prior P5 safety-pin-sweep PDF cover check), recorded in docs/superpowers/research/2026-11-16-nrc-seismic-rg-1-208-research.md, with the guide body not captured for pack shipping. No dedicated FR issuance notice exists; E7-2372 (72 FR 6620) lists RG 1.208 / DG-1146 in an impending table. PACK.yaml follows the live tier-1 pattern: license "Public Domain (US Government work, 17 U.S.C. 105)", license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, naming one source. Repository tooling stays under the repository MIT licence and MIT never governs pack content. At build the executor re-checks the pin (listing page re-fetch confirming ML070310619 still carries the guide); a resolving listing conflict stops the build per req-31; a dead, absent, or bot-walled listing never blocks on the recorded pin alone. The guide remains Rev. 0; no later revision exists.

## AD-45
status: verified
source: 2026-11-16-nrc-seismic-rg-1-208

All seven new notes (five chapters, glossary.md, cheatsheet.md) sit in the existing cluster "Regulatory Framework & Staff Review"; no new cluster is created and no existing note moves cluster in this run. EXPECTED_NOTES_COUNT moves 187 to 194 and that cluster THRESHOLDS value moves 96 to 103, refreshed from regen output. The pack subject is site-specific seismic hazard methodology, the same staff-review frame as the live Part 50, SRP, and RG family packs, so retrieval belongs with the staff-review cluster. Rejected: a new seismic cluster (one seven-note pack with no retrieval evidence) and any engineering-design cluster (the guide is staff method guidance, not design specification).

## AD-46
status: verified
source: 2026-11-16-nrc-seismic-rg-1-60-family

Contents provenance is fixed as three pins: Regulatory Guide 1.60, Design Response Spectra for Seismic Design of Nuclear Power Plants, Rev. 2, July 2014, ML13210A432; Regulatory Guide 1.61, Damping Values for Seismic Design of Nuclear Power Plants, Rev. 2, December 2023, ML23284A272; Regulatory Guide 1.92, Combining Modal Responses and Spatial Components in Seismic Response Analysis, Rev. 3, October 2012, ML12220A043. Each pin is FR-anchored (2014-16297, 79 FR 40795; 2023-27070, 88 FR 85824; 2012-28076, 77 FR 69509) and confirmed against the live Division 1 listing ranges (2026-11-14 safety-pin-sweep inventory, listing footer 2026-09-22) and fresh FR API records (2026-11-16), recorded in docs/superpowers/research/2026-11-16-nrc-seismic-rg-1-60-family.md, with guide bodies not captured for pack shipping. PACK.yaml follows the live tier-1 pattern: license "Public Domain (US Government work, 17 U.S.C. 105)", license_tier 1, commercial_use true, share_alike false, attribution_required false. The pack LICENSE carries the standard public domain notice for US Government work, naming the three sources. Repository tooling stays under the repository MIT licence and MIT never governs pack content. At build the executor re-checks the pins (Division 1 listing range re-fetches confirming revs and ML links; FR API JSON re-fetch for the three issuance records; a dead, absent, or bot-walled listing never blocks on the recorded pins and FR anchors alone; a resolving rev, ML, or withdrawal conflict stops the build per req-31; the known RG 1.92 listing-month note (09/2012 listing vs October 2012 PDF cover) does not stop the build). No member has a later revision; RG 1.60 periodic review January 2025 (ML25042A133) marks Revise with the final remaining Rev. 2.

## AD-47
status: verified
source: 2026-11-16-nrc-seismic-rg-1-60-family

All seven new notes (five chapters, glossary.md, cheatsheet.md) sit in the existing cluster "Regulatory Framework & Staff Review"; no new cluster is created and no existing note moves cluster in this run. EXPECTED_NOTES_COUNT moves 194 to 201 and that cluster THRESHOLDS value moves 103 to 110, refreshed from regen output. The pack subject is seismic design input guidance (design response spectra shapes, damping values, and modal response combination), the same staff-review frame as the live RG family packs including the RG 1.208 ground motion pack, so retrieval belongs with the staff-review cluster. Rejected: a new seismic spectra cluster (one seven-note pack with no retrieval evidence) and any engineering-design cluster (the guides are staff design-input guidance, not design specification).
