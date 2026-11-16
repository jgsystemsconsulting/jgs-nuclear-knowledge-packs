# Requirements

## req-1
status: accepted
source: 2026-11-06-scaffold-todo-guard

check_pack rejects a pack whose PACK.yaml raw text has a line whose stripped form equals built_on: "TODO" with the error PACK.yaml build.built_on is still "TODO" (record the build date/provenance).

## req-2
status: accepted
source: 2026-11-06-scaffold-todo-guard

check_pack rejects a pack whose PACK.yaml has a line whose stripped form starts with TODO: with the error PACK.yaml notes still contain the TODO placeholder (record licence condition carry-forward).

## req-3
status: accepted
source: 2026-11-06-scaffold-todo-guard

check_pack rejects a pack whose LICENSE has a line whose stripped form starts with TODO: with the error LICENSE still contains the TODO placeholder (reproduce the source's licence terms).

## req-4
status: accepted
source: 2026-11-06-scaffold-todo-guard

TODO scans are line-anchored. Only a line whose stripped form starts with TODO: triggers req-2 or req-3. Mid-sentence TODO text and the word TODOs do not trigger either error.

## req-5
status: accepted
source: 2026-11-06-scaffold-todo-guard

The PACK.yaml TODO checks apply to every pack kind. The LICENSE TODO check runs only when LICENSE exists. A missing LICENSE keeps only the existing missing-LICENSE error, and signpost and orchestrator packs without LICENSE gain no TODO error.

## req-6
status: accepted
source: 2026-11-06-scaffold-todo-guard

build_pack.py keeps writing scaffold TODOs unchanged. Only its step 5 print changes, to warn that validate_pack now rejects unfilled TODOs.

## req-7
status: accepted
source: 2026-11-06-scaffold-todo-guard

CONTRIBUTING.md build step 3 states the same warning: validate_pack rejects unfilled TODOs.

## req-8
status: accepted
source: 2026-11-06-scaffold-todo-guard

Regression cases 22, 23, and 24 in tooling/test_validate_pack.py cover the combined scaffold TODO failure, a filled pack pass, and a LICENSE-only TODO failure. Live packs keep passing validation.

## req-9
status: accepted
source: 2026-11-07-a01-btp-7-18-plc

The content pack at packs/nrc-btp-7-18-plc has one primary source. The listing-page pin is NUREG-0800 Branch Technical Position 7-18, title "Guidance on the Use of Programmable Logic Controllers in Digital Computer-Based Instrumentation and Control Systems", Rev. 6, August 2016, ML16019A327. That listing-page record is the pin. The PDF body was not captured. No second primary source is added.

## req-10
status: accepted
source: 2026-11-07-a01-btp-7-18-plc

Pack prose is synthesized orientation from the pin and the A-01 chapter sketch. It does not quote the BTP, cite unread BTP section numbers, or state acceptance criteria as BTP requirements. IEEE and IEC standards are designation and edition only. The pack is not legal or licensing advice. Shippable files carry no source-material URL.

## req-11
status: accepted
source: 2026-11-07-a01-btp-7-18-plc

The slug nrc-btp-7-18-plc is registered as a live catalog.json content entry, an SKILLS.md index row, a Topics target and an NRC agency target, a classification-rules assignment with a matching note for every chapter and support file, and a cursor plugin skill path. Landing catalogue counts show 2 content packs and 1 signpost. validate_pack and check_release pass on the filled tree.

## req-12
status: accepted
source: 2026-11-09-g01-cyber-rg571

Pack at packs/nrc-cyber-rg-5-71/ with 7 chapters, glossary, cheatsheet; registered across the full surface per the registration table (live catalog entry, SKILLS row, Topics targets, NRC agency target, Deliverables row, classification-rules assignments with notes, plugin path, PACK-BACKLOG G-01 status flip with Counts 7 to 8 and live-08, CHANGELOG bullet, EXPECTED_NOTES_COUNT 49 to 58 and THRESHOLDS refreshed from regen among them). validate_pack and check_release pass.

## req-13
status: accepted
source: 2026-11-09-g01-cyber-rg571

Content is synthesized orientation from RG 5.71 Rev. 1 pinned facts, carried nrc-nuclear SDOE-fence facts, and the closed list of RG 5.71 and 73.54 framework statements only. No security-control implementation guidance; no threat-actor or tactic detail; no DBT references; no force-on-force tactics beyond public RG/regulation text; no weapons content; no export-controlled or safeguards-sensitive content beyond public civil NRC text. G-02 and G-03 named-only (idea stage, no slugs). No legal advice. Not a plant-specific cyber security program. Zero quotations.

## req-14
status: verified
source: 2026-11-10-a02-fork-guard

The A-02 row at docs/PACK-BACKLOG.md:153 shows status deferred, not ready. The row states a DO-NOT-START guard naming fork X1 and the carried fork record. The guard marks the block only; it does not resolve fork X1, does not amend SOURCE-VETTING X15, and does not authorize any A-02 pack body.

## req-15
status: verified
source: 2026-11-10-a02-fork-guard

Only the A-02 row at docs/PACK-BACKLOG.md:153 changes. No other backlog row, chapter sketch, Risk A line, wave sequence item, Counts value, pack file, catalogue entry, SOURCE-VETTING line, orchestrator row, or tooling file changes in this package.

## req-16
status: verified
source: 2026-11-10-b06-part52-col

Pack at packs/nrc-10cfr-part52-col/ with 7 chapters, glossary, cheatsheet; registered across the full surface per the registration table (live catalog entry, SKILLS row, Topics targets, NRC agency target, Deliverables row, classification-rules assignments with notes, plugin path, PACK-BACKLOG B-02 status flip with Counts 9 to 10 and live-10, CHANGELOG bullet, EXPECTED_NOTES_COUNT 67 to 76 and Regulatory Framework THRESHOLDS 25 to 34 refreshed from regen among them). validate_pack and check_release pass.

## req-17
status: verified
source: 2026-11-10-b06-part52-col

Content is synthesized orientation from public 10 CFR Part 52 eCFR slices verified against the build-time eCFR As-of pin and RG 1.206 Rev. 1 (October 2018, ML18131A181) pin facts only. No wholesale verbatim; verbatim excerpts capped at two sentences; no unread RG section numbers stated as requirements; no source-material URLs in shippable files. Selected slices only, not all of Part 52. Not legal or licensing advice; not a plant-specific licensing basis. Part 53 and non-LWR principal design criteria out of scope, named only without slugs. Advice requests refused.

## req-18
status: verified
source: 2026-11-11-b07-app-b-criteria

Pack at packs/nrc-app-b-criteria/ with 6 chapters, glossary, cheatsheet; registered across the full surface per the registration table (live catalog entry, SKILLS row, Topics targets, NRC agency target, Deliverables row, classification-rules assignments with notes, plugin path, PACK-BACKLOG C-02 status flip with Counts 10 to 11 and live-11, CHANGELOG bullet, EXPECTED_NOTES_COUNT 76 to 84 and Quality Assurance Criteria THRESHOLDS 8 to 16 refreshed from regen among them). validate_pack and check_release pass.

## req-19
status: verified
source: 2026-11-11-b07-app-b-criteria

Content is a synthesized criterion lookup for the eighteen criteria I to XVIII of 10 CFR Part 50 Appendix B, built from the live eCFR Appendix B text at the build-time As-of pin only. Each criterion carries its roman numeral, its title, and its requirement substance in reference-note form. No wholesale verbatim; verbatim excerpts capped at two sentences; no source-material URLs in shippable files. RG 1.28 and NQA-1 named only, never slug-linked and never summarized. Not legal or licensing advice; not a plant-specific QA program. Advice requests refused.

## req-20
status: verified
source: 2026-11-11-b08-rg1200

Pack at packs/nrc-pra-adequacy-rg-1-200/ with 6 chapters, glossary, cheatsheet; registered across the full surface per the registration table (live catalog entry, SKILLS row, re-pointed PRA quality Topics target, NRC agency target, Deliverables row, classification-rules assignments with notes, plugin path, PACK-BACKLOG D-02 status flip with Counts 11 to 12 and live-12, CHANGELOG bullet, EXPECTED_NOTES_COUNT 84 to 92 and Risk-Informed Decisionmaking THRESHOLDS 8 to 16 refreshed from regen among them). validate_pack and check_release pass.

## req-21
status: verified
source: 2026-11-11-b08-rg1200

Content is synthesized orientation on PRA technical adequacy from the RG 1.200 Rev. 3 listing-page pin (December 2020, ML20238B871; pin 2026-11-08, listing re-checked at build) and the closed framework statements only. Zero quotations; verbatim excerpts capped at two sentences by licence policy; no source-material URLs in shippable files. ASME/ANS RA-Sa-2009 designation and endorsement fact only, no standard text. RG 1.174 named in prose as the decision-framework neighbour and never slug-linked; NUREG-1855 and SRP Chapter 19 named only, never summarized. No plant-specific adequacy verdict, no PRA quantification how-to, no legal or licensing advice. Advice requests refused.

## req-22
status: verified
source: 2026-11-13-b09-routing-write

Terminal b-09 write verifies the routing map in packs/nuclear/SKILL.md across nrc-10cfr-part52-col, nrc-app-b-criteria, and nrc-pra-adequacy-rg-1-200; runs check_capability_map and check_release; and updates PACK-BACKLOG dependency wording left stale by B-02 and D-01 going live (P-01 and P-02 depends cells annotated `B-02 (live)` / `P-01, D-01 (live)`; A-04 confirmed read-only, no edit). No status cell changes, no routing row edits, and T-01 and T-02 rows stay byte-identical. Two stale deferral-tense lines (D-01 ch06 and Part 50 ch07) become present-tense hook-sentences under the AD-9 exception in the same write; no other pack body changes.

## req-23
status: verified
source: 2026-11-13-ci-gate-probe-hardening

Importing tooling/test_ci_gate.py under python -W error::SyntaxWarning emits no SyntaxWarning. Module docstring has no invalid escape sequence; sources/ prose carries no backslash.

## req-24
status: verified
source: 2026-11-13-ci-gate-probe-hardening

run_gate in tooling/test_ci_gate.py passes encoding="utf-8", errors="replace" next to text=True and ensures child stdio uses UTF-8. Probe exits 0 on clean checkout under plain python, under python -I, and under python -I with PYTHONUTF8=1.

## req-25
status: verified
source: 2026-11-13-ci-gate-probe-hardening

Evidence artefact proves child decode fix covers cp1252 fault: pre-fix cp1252 decode of child output containing non-ASCII characters (such as section sign and middot) results in mojibake or decode error, whereas explicit UTF-8 decode cleanly reproduces the expected characters.

## req-26
status: verified
source: 2026-11-13-ci-gate-probe-hardening

Every text read and write in tooling/test_ci_gate.py and tooling/check_release.py names encoding= explicitly; second subprocess decode in check_release.py (git short SHA) pinned too. Strict kept where present; existing errors="ignore" sites kept; none added.

## req-27
status: verified
source: 2026-11-13-ci-gate-probe-hardening

Section 4 of tooling/test_ci_gate.py main() runs nine positive gates against probe-private snapshot under TemporaryDirectory: tracked file list from git ls-files -z, any listing failure aborts run, copied bytes only, snapshot contains no .git entry and no sources/ entry beyond tracked sources/.gitkeep.
With local sources/ inputs present probe exits 0 and sources/ tree hash before and after run equal.
Two probes run at once against one checkout both exit 0; killing probe mid snapshot leaves checkout byte-identical.

## req-28
status: verified
source: 2026-11-13-ci-gate-probe-hardening

.github/workflows/validate.yml unchanged. No gate logic, threshold, version, or heredoc literal moves. Every pinned parity pair in test_ci_gate.py still resolves; check_release.py edit, if any, touches decode arguments only.

## req-29
status: verified
source: 2026-11-13-ci-gate-probe-hardening

Local scratch trip notice in test_ci_gate.py docstring rewritten to describe probe-private snapshot mechanic; manual move-aside, fresh-clone or worktree precondition, and restore step no longer documented as run requirements.

## req-30
status: verified
source: 2026-11-13-build-provenance-guard

tooling/check_release.py main() SKIP_DIRS includes ".zcode" beside ".planning" and ".superpowers", and whole-repo leak sentinel and source-material link scans skip every path with a .zcode part. Comment above SKIP_DIRS states .zcode/ holds maintainer session working state and temporary research scratch, never ships in releases, and legitimately holds research URLs as working evidence, same precedent as .planning and .superpowers. Seeded scratch file under .zcode/ holding leak sentinel and source-material URL does not fail check_release.py; same seeded content outside .zcode/ still fails. No other SKIP_DIRS member and no scan logic changes.

## req-31
status: verified
source: 2026-11-13-build-provenance-guard

NRC listing-page provenance fallback is documented in docs/PACK-BACKLOG.md status catalogue note, docs/PACK-BACKLOG.md per-pack acceptance checklist item 3, and docs/SOURCE-VETTING.md cleared families note. Rule reads: NRC listing-page URL families are volatile post NRC site restructure and may return 404 (dead listing, not bot-wall); when listing re-check fails, verify title, revision, date, and ML accession number first from Federal Register publication notice of RG or NUREG (FR-first), and then ADAMS accession lookup if FR notice lacks any field. If a live listing resolves but conflicts with recorded pin values, stop for maintainer re-vetting; fallback does not overrule a live listing. Pin note records fallback used and FR notice number and citation or ADAMS lookup date. Already recorded listing-page pins stay valid without retroactive re-pin. If neither fallback confirms all four fields, VERIFY stays uncleared and packaging does not proceed. No listing, FR, or ADAMS URL is stored in any shippable file.

## req-32
status: verified
source: 2026-11-13-build-provenance-guard

Change surface is closed. Only tooling/check_release.py SKIP_DIRS literal and comment block above it, docs/PACK-BACKLOG.md status catalogue note and acceptance checklist item 3, docs/SOURCE-VETTING.md cleared families note, and test or probe additions proving req-30 seeded cases may change. No pack body, PACK.yaml, LICENSE, catalogue, routing, classification, backlog row, existing pin, validate_pack.py, build_pack.py, or test_ci_gate.py logic changes. docs/superpowers/backlog.md promotion closure for b07-app-b-criteria-1 and b08-rg1200-1 stays in backlog grooming, not this run.
## req-33
status: verified
source: 2026-11-13-nrc-non-lwr-pdc-rg-1-232

Pack at packs/nrc-non-lwr-pdc-rg-1-232/ with 7 chapters, glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry, SKILLS row, new Topics rows, NRC agency target, Deliverables row plus step-down, one new SOURCE-VETTING cleared row, classification-rules assignments and notes, plugin path, PACK-BACKLOG P-01 status flip to live with live-13 and Counts 12 to 13, CHANGELOG bullet, EXPECTED_NOTES_COUNT 92 to 101 and Regulatory Framework & Staff Review THRESHOLDS 34 to 43 refreshed from regen among them). validate_pack and check_release pass.

## req-34
status: verified
source: 2026-11-13-nrc-non-lwr-pdc-rg-1-232

Content is synthesized PDC-adaptation orientation from RG 1.232 Rev 0 pin facts verified via Federal Register notice 83 FR 15178 (April 9, 2018), ML17325A611, and the closed statement list in spec 2026-11-13-nrc-non-lwr-pdc-rg-1-232 only. No verbatim SFR-DC, MHTGR-DC, or MSR-DC criterion text; verbatim excerpts capped at two sentences by licence policy and none used; no invented appendix criterion numbers, titles, or counts; no source-material URLs in shippable files. 10 CFR 50.34, 10 CFR Part 52, and 10 CFR Part 50 Appendix A GDC named as the regulatory foundation at orientation depth; detailed Part 52 and Part 50 text stays owned by the live sibling packs named in prose only. RG 1.233 and TICAP named only as a forward hook, never summarized. Functional containment and mechanistic source term framed as orientation concepts only, with no design, analysis, or acceptance method. Not legal or licensing advice; not a plant-specific licensing basis. Advice requests refused.

## req-35
status: verified
source: 2026-11-13-nrc-non-lwr-ticap-rg-1-233

Pack at packs/nrc-non-lwr-ticap-rg-1-233/ with 7 chapters, glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry, SKILLS row, new Topics rows, NRC agency target, Deliverables row plus step-down, one new SOURCE-VETTING cleared row, classification-rules assignments and notes, plugin path, PACK-BACKLOG P-02 status flip to live with live-14 and Counts 13 to 14, CHANGELOG bullet, EXPECTED_NOTES_COUNT 101 to 110 and Regulatory Framework & Staff Review THRESHOLDS 43 to 52 refreshed from regen among them). validate_pack and check_release pass.

## req-36
status: verified
source: 2026-11-13-nrc-non-lwr-ticap-rg-1-233

Content is synthesized LMP methodology orientation from RG 1.233 Rev 0 pin facts verified via Federal Register notice 85 FR 35339 (June 9, 2020), ML20091L698, and the closed statement list in spec 2026-11-13-nrc-non-lwr-ticap-rg-1-233 only. No NEI 18-04 text reproduced; NEI 18-04 Rev 1 named only as the endorsed methodology signpost. Zero quotations; verbatim excerpts capped at two sentences by licence policy and none used; no invented RG position wording, LBE frequency thresholds, dose limits, F-C target values, or SSC performance criteria stated as read from the guide body; no source-material URLs in shippable files. RG 1.232, RG 1.174, RG 1.200, and 10 CFR Part 52 neighbours named in prose only and owned by their live packs; 10 CFR Part 53 named only and never described from drafts. Not legal or licensing advice; not a PRA, LBE selection, SSC classification, or defense-in-depth adequacy how-to for any real design. Advice requests refused.

## req-37
status: verified
source: 2026-11-13-nrc-fire-rg-1-189

Pack at packs/nrc-fire-rg-1-189/ with 7 chapters (ch01 scope and regulatory basis, ch02 fire hazards analysis and defense-in-depth, ch03 fire prevention and control of combustibles and ignition sources, ch04 fire detection and suppression systems, ch05 safe shutdown capability and circuit analysis, ch06 alternative and dedicated shutdown capability and post-fire procedures, ch07 cross-pack interfacing and limits), glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry, SKILLS row, new Topics rows, NRC agency target, Deliverables row plus step-down, sector charter list append, one new SOURCE-VETTING cleared row, classification-rules assignments and notes, plugin path, PACK-BACKLOG H-01 status flip to live with live-15 and Counts 14 to 15, CHANGELOG bullet, EXPECTED_NOTES_COUNT 110 to 119 and new cluster Fire Protection Programs THRESHOLDS 9 refreshed from regen among them). validate_pack and check_release pass.

## req-38
status: verified
source: 2026-11-13-nrc-fire-rg-1-189

Content is synthesized fire protection orientation from RG 1.189 Rev 5 pin facts verified via Federal Register notice 88 FR 76989 (November 8, 2023; notice 2023-24621), ADAMS ML23214A287, and the closed statement list in spec 2026-11-13-nrc-fire-rg-1-189 only. No NFPA, IEEE, IEC, ASME, or ANS text reproduced; NFPA 805 and NFPA 804 named only as signpost designations owned by packs/nuclear-signpost/, and performance-based fire protection under 10 CFR 50.48(c) is named at framework depth only with no fire PRA method, fire modelling, or transition how-to. Zero quotations; verbatim excerpts capped at two sentences by licence policy and none used; no invented RG regulatory position wording, fire area boundary, separation distance, detection or suppression design value, circuit analysis conclusion, or safe shutdown verdict stated as read from the guide body; 10 CFR Part 50 Appendix R and Appendix A GDC 3 named at orientation depth only with detailed criterion text owned elsewhere; no source-material URLs in shippable files. Neighbour packs named in prose only, never slug-linked. Not legal, licensing, design, or fire modelling advice; not a plant-specific fire hazards analysis, fire safe shutdown analysis, or NFPA 805 transition assessment for any real plant. Advice requests refused. H-02 is folded into the signpost in the same run: packs/nuclear-signpost/SKILL.md NFPA fire protection table gains one NFPA 804 designation row alongside the existing NFPA 805 row with no NFPA text, and docs/PACK-BACKLOG.md H-02 row becomes folded or excluded with no slug registered and no separate pack directory created.

## req-39
status: verified
source: 2026-11-13-nrc-hsi-nureg-0700

Pack at packs/nrc-hsi-nureg-0700/ with 7 chapters (ch01 scope, purpose, and HFE review process, ch02 basic HSI elements and displays, ch03 control and automation systems including alarm systems, SPDS, group-view displays, and soft controls, ch04 computer-based procedure systems and communications, ch05 workstations and workplace design, ch06 digital system maintainability, degraded HSI conditions, and HSI integration, ch07 cross-pack interfacing, accident monitoring boundary, and limits), glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry, SKILLS row, new Topics rows, NRC agency target, Deliverables row plus step-down, sector charter list append, one new SOURCE-VETTING cleared row, classification-rules assignments and notes, plugin path, PACK-BACKLOG F-01 status flip to live with live-16 and Counts 15 to 16, CHANGELOG bullet, EXPECTED_NOTES_COUNT 119 to 128 and new cluster Human Factors & HSI THRESHOLDS 9 refreshed from regen among them). validate_pack and check_release pass.

## req-40
status: verified
source: 2026-11-13-nrc-hsi-nureg-0700

Content is synthesized guideline orientation, architectural categorization, and review principles from NUREG-0700 Revision 4 pin facts (January 2026, ML26022A094) and the closed statement list in spec 2026-11-13-nrc-hsi-nureg-0700 only. The pack does not reproduce the 1000+ individual guideline items, does not state individual guideline numbers or guideline wording as read, and does not reproduce numerical anthropometric tables or numeric display, reach, viewing, lighting, or acoustic design values. Zero quotations; verbatim excerpts capped at two sentences by licence policy and none used; no source-material URLs in shippable files. NUREG-0800 SRP Chapter 18 and NUREG-0711 Rev 3 are named at relationship and orientation depth only; RG 1.97 accident monitoring criteria stay owned by the live accident monitoring pack and this pack covers HSI display and interaction design review only. Neighbour packs named in prose only, never slug-linked. Not legal, licensing, HFE review, or control room design advice; not a plant-specific HSI design evaluation, usability finding, or Chapter 18 review verdict for any real plant. Advice requests refused.

## req-41
status: accepted
source: 2026-11-14-safety-pin-sweep

Pin records are written into the primary sources cells of docs/PACK-BACKLOG.md rows E-01, E-02, I-01, and I-02 only, clearing VERIFY for the pinned sources. E-01 records RG 1.203, Transient and Accident Analysis Methods, Rev 0, December 2005, ML053500170, verified FR-first via Federal Register notice E6-1774, 71 FR 6794 (2006-02-09). E-02 records NUREG-0800 Chapter 15, Transient and Accident Analysis, at the March 2007 section-wise baseline, anchored on Section 15.0 Rev 3, March 2007, ML070710376, with Table of Contents Rev 6, ML070810350, Section 15.0.2 Rev 0, March 2007, ML070820123, and no Federal Register package notice found. I-01 records RG 1.208, A Performance-Based Approach to Define the Site-Specific Earthquake Ground Motion, Rev 0, March 2007, ML070310619, with no Federal Register issuance notice found and the ADAMS lookup date recorded. I-02 records RG 1.60, Design Response Spectra for Seismic Design of Nuclear Power Plants, Rev 2, July 2014, ML13210A432, verified FR-first via Federal Register notice 2014-16297, 79 FR 40795 (2014-07-14), plus the proposed core family pins RG 1.61 Rev 2 ML23284A272, RG 1.92 Rev 3 ML12220A043, RG 1.122 Rev 1 ML003739367, and RG 1.132 Rev 3 ML21298A054, with RG 1.208 cross-referenced from I-01. Row statuses stay idea, Counts are unchanged, and no Federal Register, ADAMS, or NRC listing URL is stored in docs/PACK-BACKLOG.md.

## req-42
status: accepted
source: 2026-11-14-safety-pin-sweep

A live NRC listing that resolves at execution and conflicts with an expected pin value on title, revision, document date, or ML accession number stops work on that source for maintainer re-vetting; the row's other sources proceed. The executor records the discrepancy and the lookup date in that row, writes no pin for that source, and leaves VERIFY uncleared for it. When neither the Federal Register notice nor the ADAMS lookup confirms all four fields, no partial pin is recorded and packaging for the affected pack does not proceed. Draft accessions are never pinned as final: DG-1146 ML063030291 is not RG 1.208 final, DG-1462 is a pending RG 1.208 draft revision, and draft Section 15.0 Rev 4 ML22319A149 is not the final Chapter 15 baseline. RG 1.165 is withdrawn and excluded because RG 1.208 replaced it. RG 1.100 and RG 1.138 stay unpinned candidates in this sweep because this run pulled no ML accession number for either; either guide enters the RG 1.60 family as a cleared source only after a later run pins all four fields.

## req-43
status: accepted
source: 2026-11-14-safety-currency-split-guard

Three binding decisions from the 2026-11-14 size probe and currency checks are recorded in the docs/PACK-BACKLOG.md rows, with no pin record and no row status flip. E-02 records the Chapter 15 split decision: E-02 ships as the 15.0 overview pack on the methods and radiological spine (Sections 15.0, 15.0.1, 15.0.2, and 15.0.3), and the event-class packs on Sections 15.1 to 15.8 (with 15.9 optional and BWR only) are deferred to future backlog rows, because the chapter listing carries 37 section rows and roughly 280 partially fetched pages with the largest groups at 15.4 then 15.6 then 15.2. I-01 records the RG 1.208 currency verdict: Rev 0, March 2007, ML070310619 remains the final guide, the latest periodic review on the live listing is the 2021 review recommending Revise with no periodic review after 2021, and DG-1462 (ML25259A323, draft Rev 1 path) and DG-1471 (ML25349B314, Draft Rev 2) are pending drafts only. I-02 records the verified RG 1.60 family set: core guides 1.60, 1.61, 1.92, 1.122, and 1.132 with 1.208 cross-referenced from I-01, RG 1.165 withdrawn and excluded, and RG 1.100 and RG 1.138 left as unpinned candidates outside the binding set until a later run pins all four fields for either guide. The P2 body build follows the split decision and the P4 build uses the verified set. Row statuses stay idea, Counts stay unchanged, and no listing, Federal Register, or ADAMS URL is stored in docs/PACK-BACKLOG.md.

## req-44
status: accepted
source: 2026-11-14-safety-currency-split-guard

Change surface is closed. Only the E-02, I-01, and I-02 rows at docs/PACK-BACKLOG.md:218, 258, and 259 change, and each edit stays inside the row's primary sources cell as a decision note appended after any pin note the separate pin sweep writes, with one exception: the I-01 note replaces that row's "periodic reviews noted" phrase in place rather than appending, and no other part of that cell changes; all other notes append. No pack body, pin record, catalogue entry, routing row, classification assignment, row status, Counts value, chapter sketch, wave sequence item, SOURCE-VETTING line, or tooling file changes. Draft material is never recorded as current: DG-1462 ML25259A323 and DG-1471 ML25349B314 stay labelled pending drafts, draft Section 15.0 Rev 4 ML22319A149 stays labelled draft above the final Rev 3 baseline, and RG 1.100 and RG 1.138 stay labelled unpinned candidates. A resolving live listing at execution that conflicts with a recorded decision fact (Chapter 15 row structure or baseline, RG 1.208 final revision or periodic review state, or RG 1.60 family membership) stops that row's edit for maintainer re-vetting per req-31; the executor records the discrepancy and the lookup date in the row and writes no decision note for that row. Akamai 403 responses to bare fetches are a channel outcome only, never a content verdict, and never justify rewriting a decision from memory.

## req-45
status: verified
source: 2026-11-14-ci-gate-snapshot-lifecycle

In tooling/test_ci_gate.py main() section 4, construction of each retry candidate TemporaryDirectory happens inside the attempt try-block. A creation OSError records last_error and falls through to the ROOT attempt, and a failed ROOT attempt reaches the existing tracked-tree copy SystemExit. snapshot_tracked keeps its signature and raise sites, and the snapshot input set, byte copies, and positive gates are unchanged.

## req-46
status: verified
source: 2026-11-14-ci-gate-snapshot-lifecycle

Every constructed candidate TemporaryDirectory in section 4 is cleaned on every exit path: the OSError retry path, a SystemExit raised by snapshot_tracked, and any other BaseException. The abort keeps its original exception, message, and nonzero exit; the fix closes only the leaked tempdir. Cleanup failure warns with the existing snapshot cleanup message and never masks the abort or flips a green verdict.

## req-47
status: verified
source: 2026-11-14-ci-gate-snapshot-lifecycle

Change surface is closed. Only the section 4 snapshot block in tooling/test_ci_gate.py changes, plus one abort-path check as an assert-based section guarded by __name__ == "__main__" and the exact flag --self-check-snapshot-cleanup. snapshot_tracked, the positive-run try/finally block, all parity pins, tooling/check_release.py, .github/workflows/validate.yml, content packs, and release-gate policy stay unchanged.

## req-48
status: verified
source: 2026-11-14-gate-grep-discipline

Every gate grep in a superpowers plan, test plan, task brief, or wave proof written after this run uses one of three approved forms: an anchored literal with no alternation (for example a deleted-row check anchored at line start), grep -E when any alternation or grouped pattern is needed, or grep -F for a fixed string. A plain BRE pattern never carries a backslash-pipe alternation. A pattern whose first alternation branch is empty matches every line and is banned outright; a leading anchor narrows that match but still leaves the pattern over-broad, as the wave1-sequence-order-fix Step 3 dependency-order pattern shows against rows B-01 through P-02. A gate whose pass condition is an exit code or an exact count states that expectation as one runnable command line in the plan text, not as prose alone.

## req-49
status: verified
source: 2026-11-14-gate-grep-discipline

A negative-control grep, meaning a grep whose pass is exit 1, no output, or a count of 0, is scoped to the edited line range of the file under edit and never run file-wide. This closes IVL A1 of wave1-sequence-order-fix, where a file-wide marker grep matched pre-existing legend text and made an Expected 0 unachievable on a correct edit. The scope is the line list or line range the task edits, reached by a sed line-range pipe or a diff-range grep, and the plan names that range next to the gate. A positive-control grep, whose pass is exit 0 with named lines, prints the lines it matched so a reviewer can see which lines carried the proof.

## req-50
status: verified
source: 2026-11-14-gate-grep-discipline

Red-state and pre-edit gate patterns are taken from the source file verbatim, never paraphrased from a header, row label, or plan sentence. This closes FCL C1 of deferred-pin-licence-gap, where a mandatory pre-edit gate grepped a concatenated label-plus-date string that appears nowhere in the research file because the date is a bare cell under a header, so the gate always failed on a correct red state. In the fixed form the gate greps the row id to print the row, then greps the value on that printed line, so every pattern is a substring of the source line the gate claims to check. A gate that cannot match a correct pre-edit state is an authoring defect caught at plan review, not an execution stop.

## req-51
status: verified
source: 2026-11-14-gate-grep-discipline

Each fixed or newly authored gate grep carries one negative-control smoke: a printf fixture fed to the exact grep flags and pattern from the plan, with one line that must match and one line that must not. Pass is exit 0 with the must-match line printed and the must-not line absent. A second run on a fixture holding only the must-not line exits 1 with no output. The smoke commands and both exit codes are recorded in the plan task or the wave triage log next to the gate they prove. A gate grep with no recorded smoke is unfinished authoring and does not pass plan review.

## req-52
status: verified
source: 2026-11-14-gate-grep-discipline

Change surface is closed. This run writes the gate-grep authoring rule once, as a Gate greps subsection under Validation in docs/PACK-SPEC.md, and corrects the known-bad gate command still present in an executed plan artifact that a re-review can re-read: the Step 3 dependency-order grep, with an edited-range boundary stated on the marker count beside it, in docs/superpowers/plans/2026-11-10-wave1-sequence-order-fix.md. Other executed plan text, wave EXECUTED files, triage logs quoting the old patterns as evidence, and gates already fixed at review in signpost-r01-c03-fold and deferred-pin-licence-gap are not rewritten. No content pack body, no tooling/test_ci_gate.py runtime, no tooling/check_release.py logic, no .github/workflows/validate.yml heredoc, and no docs/PACK-BACKLOG.md row changes. The rule text passes tooling/check_release.py, because docs/PACK-SPEC.md is a maintained doc scanned by the release gate.

## req-53
status: verified
source: 2026-11-14-sdd-brief-fidelity

Every proof command in a superpowers plan, test plan, or task brief written after this run that runs after the implementer commits targets committed state by explicit range: git diff BASE..HEAD, git diff --stat BASE..HEAD, or git log BASE..HEAD, where BASE is the HEAD recorded before the task was dispatched. A bare git diff against the worktree appears only in a step that runs before that task commit step, and the step order in the plan makes that placement visible. In docs-only runs with one deferred commit, post-commit proof uses the same range form and pre-commit proof names its form, git diff for unstaged bytes or git diff --cached for staged bytes. git status output proves only that no uncommitted bytes remain; it never stands in for scope proof. HEAD~1 is never the range base. A scope proof that prints nothing because the bytes already committed is an authoring defect caught at plan review, not an execution pass.

## req-54
status: verified
source: 2026-11-14-sdd-brief-fidelity

Every proof or gate command block in a plan task ships as a fenced multi-line block with one command per line, using backslash continuation where one command wraps. No proof-block line carries a chained command line longer than 300 characters; a long grep chain is written as separate lines or a continued line, never as one long single-line chain. The block in the plan is canonical: the brief an executor reads carries the same bytes, and no step in brief extraction, dispatch, or reporting shortens, wraps, or paraphrases a command line. At brief extraction the controller confirms fidelity before dispatch: the brief contains the first and last nonblank lines of the task section verbatim, contains every proof-block line verbatim, and contains no line from the next task. A brief that fails any of the three checks is regenerated from corrected plan text; the executor never runs a shortened command.

## req-55
status: verified
source: 2026-11-14-sdd-brief-fidelity

The task-brief extractor script gains two guards and no other behavior change. First, when extraction ends while still inside a code fence, the script exits nonzero with a message naming the unclosed fence instead of writing a usable brief, because fence parity is the one place extraction can silently cut a task short or swallow the next one. Second, the wrote line reports the brief byte count beside the line count so a shortened brief is visible at dispatch. For every plan whose task sections have balanced fences, extracted bytes are identical before and after the patch. The same patch lands in all three installed copies of the script (the zcode, agents, and claude skill trees), the three copies stay byte-identical, and pre-patch and post-patch hashes are recorded in the execution record. The implementer and reviewer prompt templates and the skill body do not change.

## req-56
status: verified
source: 2026-11-14-sdd-brief-fidelity

Change surface is closed. This run writes one Brief fidelity subsection under Validation in docs/PACK-SPEC.md, patches the task-brief script in its three installed copies, and records the regression fixture runs and the per-task commit worked example in the execution record. No content pack body, no tooling runtime, no CI workflow, no docs/PACK-BACKLOG.md row, no prompt template, no review-package script, and no executed plan or test plan changes. Executor commit cadence does not change: per-task commits for product code and plan-deferred commits for docs-only runs both stand, and review methodology does not change. The subsection text passes tooling/check_release.py, because docs/PACK-SPEC.md is a maintained doc scanned by the release gate. Gate grep pattern rules stay owned by the gate-grep-discipline run; this run binds proof target state and command-block shape only.

## req-57
status: verified
source: 2026-11-15-b03-part21-defect-reporting

Pack at packs/nrc-part21-defect-reporting/ with 7 chapters (ch01 Part 21 purpose, scope, and regulatory foundation, ch02 definitions in 21.3 including defect, deviation, basic component, dedication, and substantial safety hazard, ch03 evaluation and notification under 21.21, ch04 procurement documents under 21.31 and supplier flow-down, ch05 RG 1.234 Rev 1 role and revision history, ch06 posting, inspections, and records under 21.6, 21.41, and 21.51, ch07 enforcement under 21.61 and 21.62, cross-pack interfaces, and limits), glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry, SKILLS row, new Topics rows, NRC agency target, Deliverables row, sector charter list append and the Part 21 phrase added to the charter's topic-catalogue sentence, one new SOURCE-VETTING cleared row, classification-rules assignments and notes, plugin path, PACK-BACKLOG B-03 status flip to live with live-17 and Counts 16 to 17, CHANGELOG bullet, EXPECTED_NOTES_COUNT 128 to 137 and Regulatory Framework & Staff Review THRESHOLDS 52 to 61 refreshed from regen among them). validate_pack and check_release pass.

## req-58
status: verified
source: 2026-11-15-b03-part21-defect-reporting

Content is synthesized orientation from 10 CFR Part 21 eCFR text at the build-time As-of pin (research pin: eCFR pin-check 2026-11-15, title 10 current as of 2026-11-12) and RG 1.234 Rev 1 pin facts verified FR-first via Federal Register notice 2024-06392, 89 FR 20845-20846 (March 26, 2024), ML24038A311, and the closed statement list in spec 2026-11-15-b03-part21-defect-reporting only. Live Part 21 structure is 21.1 to 21.8, 21.21, 21.31, 21.41, 21.51, and 21.61 to 21.62; evaluation and notification sit in 21.21 and procurement documents in 21.31, and no 21.2 evaluations section or 21.41 to 21.47 procurement block is stated. Zero quotations; verbatim excerpts capped at two sentences by licence policy and none used; no invented RG 1.234 regulatory position wording, section numbers, or guide body detail stated as read, because the guide PDF body was not captured; CFSI stated only as the Rev 1 clarification topic named in the Federal Register notice and never as a 21.3 defined term; NEI 14-09 named once from the Rev 0 draft record and never summarized; no source-material URLs in shippable files. Neighbour packs named in prose only, never slug-linked. Not legal advice and not a reportability, defect, dedication, or substantial safety hazard verdict for any real item, deviation, or facility. Advice and verdict requests refused.

## req-59
status: verified
source: 2026-11-15-b04-srp-intro-review-process

Pack at packs/nrc-srp-intro-review-process/ with 5 chapters (ch01 purpose, background, and objectives of the Standard Review Plan, ch02 scope of review for initial applications and amendments, ch03 deviations from the SRP, ch04 organization of the SRP and the six-part section template including the evaluation findings role in the safety evaluation report, ch05 maintenance and revision model and the March 2007 specific changes record), glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry, SKILLS row, new qualified Topics rows, NRC agency target, Deliverables row, sector charter list append and phrase, one new SOURCE-VETTING cleared row, classification-rules assignments and notes, plugin path, PACK-BACKLOG B-04 status flip to live with live-18 and Counts 17 to 18, CHANGELOG bullet, EXPECTED_NOTES_COUNT 137 to 144 and Regulatory Framework & Staff Review THRESHOLDS 61 to 68 refreshed from regen among them). validate_pack and check_release pass.

## req-60
status: verified
source: 2026-11-15-b04-srp-intro-review-process

Content is synthesized orientation from the single pinned source NUREG-0800 Introduction, Revision 2, March 2007, ML070630046, at the role level recorded in the research gate and the closed statement list in spec 2026-11-15-b04-srp-intro-review-process only, with the Introduction PDF body not captured for pack shipping. The pack covers the Introduction document only at orientation depth; no SRP chapter body text ships, no SRP section acceptance criteria or review procedure is restated as read, and no whole-book revision number is invented because the SRP is maintained section-wise. Introduction - Part 2 (Small Modular Reactor Edition, Rev 0, January 2014, ML13207A315) is out of pack scope and named only as an adjacent companion. Chapter slices owned by other backlog rows are named only, never summarized. Zero quotations; verbatim excerpts capped at two sentences by licence policy and none used; no source-material URLs in shippable files. Neighbour packs named in prose only, never slug-linked. Not legal or licensing advice and not a staff review, deviation, or acceptance verdict for any real application. Advice requests refused.

## req-61
status: verified
source: 2026-11-15-d03-nureg-1855-uncertainty

Pack at packs/nrc-pra-nureg-1855/ with 6 chapters (ch01 purpose, scope, and place in risk-informed decisionmaking, ch02 uncertainty as a decision consideration at orientation depth, ch03 how uncertainty treatment pairs with the RG 1.174 decision framework, ch04 how uncertainty treatment pairs with RG 1.200 PRA technical adequacy, ch05 revision history, volume structure, and citation record, ch06 neighbours, interfaces, and limits), glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry, SKILLS row, new qualified Topics rows, NRC agency target, Deliverables row, sector charter list append and phrase, one new SOURCE-VETTING cleared row, classification-rules assignments and notes, plugin path, PACK-BACKLOG D-03 status flip to live clearing VERIFY with live-19 and Counts 18 to 19, CHANGELOG bullet, EXPECTED_NOTES_COUNT 144 to 152 and Risk-Informed Decisionmaking THRESHOLDS 16 to 24 refreshed from regen among them). validate_pack and check_release pass.

## req-62
status: verified
source: 2026-11-15-d03-nureg-1855-uncertainty

Content is synthesized orientation from the single pinned source NUREG-1855, Guidance on the Treatment of Uncertainties Associated with PRAs in Risk-Informed Decisionmaking (Final Report), Revision 1, March 2017, ML17062A466, confirmed FR-first with no final issuance Federal Register notice found (draft notices E8-2082, 73 FR 6746 and 2013-08693, 78 FR 22349; Federal Register notice 2018-01901, 83 FR 4520 cross-cites ML17062A466) plus the live NRC listing and ADAMS metadata, and the closed statement list in spec 2026-11-15-d03-nureg-1855-uncertainty only, with the Revision 1 PDF body not captured for pack shipping. The pack does not reproduce NUREG-1855 body text, section or appendix structure, uncertainty taxonomy, analysis method, sensitivity or propagation procedure, numeric value, or worked example as read, and gives no verdict that any plant-specific uncertainty treatment is adequate. Volume 1 (March 2009, ML090970525) is historical only and Volume 2 was never published. Zero quotations; verbatim excerpts capped at two sentences by licence policy and none used; no source-material URLs in shippable files. RG 1.174 and RG 1.200 are named in prose only, never slug-linked, and NUREG-0800 Chapter 19 is named only, never summarized. Not legal, licensing, PRA quantification, or uncertainty analysis advice. Advice and verdict requests refused.

## req-63
status: verified
source: 2026-11-16-d04-srp-ch19-pra-review

Pack at packs/nrc-srp-ch19-pra/ with 5 chapters (ch01 chapter 19 identity and section 19.0 PRA and severe accident evaluation for new reactors, ch02 section 19.1 determining technical adequacy of PRA results, ch03 section 19.2 risk information for permanent plant-specific licensing basis changes, ch04 section 19.4 strategies for loss of large areas of plant, ch05 the section-wise maintenance and revision model with the 19.3 and 19.5 fence-out record), glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry appended, SKILLS row, four qualified Topics rows, NRC agency target, Deliverables row, charter list append and phrase, one new SOURCE-VETTING cleared row, classification-rules assignments and notes, plugin path, PACK-BACKLOG D-04 status flip to live with live-20 and Counts 19 to 20, CHANGELOG bullet, EXPECTED_NOTES_COUNT 152 to 159 and Risk-Informed Decisionmaking THRESHOLDS 24 to 31 refreshed from regen among them). validate_pack and check_release pass.

## req-64
status: verified
source: 2026-11-16-d04-srp-ch19-pra-review

Content is synthesized orientation from the six-section Chapter 19 pin record (headline sections 19.0 Final Rev. 3, 12/2015, ML15089A068, Federal Register issuance notice 2016-02564, 81 FR 6897, and 19.1 Rev. 3, 09/2012, ML12193A107, Federal Register issuance notice 2012-23347, 77 FR 58590, both confirmed via the live chapter listing plus ADAMS PDF metadata; listing-pinned 19.2 Initial 06/2007 ML071700658, 19.3 Rev. 0 06/2014 ML14035A149, 19.4 Rev. 0 06/2015 ML13316B202, 19.5 Rev. 0 04/2013 ML12276A112) at the role level recorded in the research gate and the closed statement list in spec 2026-11-16-d04-srp-ch19-pra-review only, with no section PDF body captured for pack shipping. The pack covers the PRA and severe-accident slices only (sections 19.0, 19.1, 19.2, 19.4); sections 19.3 (RTNSS for passive and advanced light water reactors) and 19.5 (aircraft-impacts design adequacy) are named once as fence-out records and no RTNSS or aircraft-impacts content ships. No section acceptance criterion, review procedure, or evaluation finding is restated as read, and no whole-book or whole-chapter revision number is invented because the SRP is maintained section-wise. Zero quotations; verbatim excerpts capped at two sentences by licence policy and none used; no source-material URLs in shippable files. Neighbour packs named in prose only, never slug-linked. Not legal or licensing advice and not a conformance, adequacy, or acceptance verdict for any real application. Advice requests refused.

## req-65
status: verified
source: 2026-11-16-a03-srp-ch7-ic-overview

Pack at packs/nrc-srp-ch7-ic-overview/ with 5 chapters (ch01 chapter 7 identity and section 7.0 overview review process, ch02 section 7.1 introduction role, ch03 appendix 7.0-A digital I&C review process role, ch04 appendix 7.1-A criteria-and-guidelines appendix role at naming depth only, ch05 the section-wise maintenance and revision model with the fence-out record for BTP-covered material and sections outside the slice), glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry appended, SKILLS row, four qualified Topics rows, NRC agency target, Deliverables row, charter list append and phrase, one new SOURCE-VETTING cleared row, classification-rules assignments and notes, plugin path, PACK-BACKLOG A-03 status flip to live with live-21 and Counts 20 to 21, CHANGELOG bullet, EXPECTED_NOTES_COUNT 159 to 166 and Regulatory Framework & Staff Review THRESHOLDS 68 to 75 refreshed from regen among them). validate_pack and check_release pass.

## req-66
status: verified
source: 2026-11-16-a03-srp-ch7-ic-overview

Content is synthesized orientation from the four-piece Chapter 7 slice pin record (7.0 Rev. 7 08/2016 ML16020A049, 7.1 Rev. 6 08/2016 ML16020A050, Appendix 7.0-A Rev. 6 08/2016 ML16019A085, Appendix 7.1-A Rev. 6 08/2016 ML16019A088, all issued through Federal Register notice 2016-20873, 81 FR 60029, effective 2016-09-30, all confirmed via the live chapter listing plus ADAMS PDF metadata) at the role level recorded in the research gate and the closed statement list in spec 2026-11-16-a03-srp-ch7-ic-overview only, with no section PDF body captured for pack shipping. The pack covers the intro and selected sections only (7.0, 7.1, Appendix 7.0-A, Appendix 7.1-A); Appendix 7.1-A is stated at naming depth only and no acceptance criterion, guideline value, or standard requirement ships; BTP 7-14, BTP 7-18, BTP 7-19, Appendix 7.1-D, sections 7.1-B, 7.1-C, 7.1-T, 7.2 onward, and all other Chapter 7 sections are named once as fence-out records and none of their content ships; material at BTP depth is owned by the live packs. No section acceptance criterion, review procedure, or evaluation finding is restated as read, and no whole-book or whole-chapter revision number is invented because the SRP is maintained section-wise. Zero quotations; verbatim excerpts capped at two sentences by licence policy and none used; no source-material URLs in shippable files. Neighbour packs named in prose only, never slug-linked. Not legal or licensing advice and not a safety review or acceptance determination for any real system or application. Advice requests refused.

## req-67
status: verified
source: 2026-11-16-g02-part73-physical-security

Pack at packs/nrc-part73-physical-security-overview/ with 5 chapters (ch01 part 73 identity and the subpart map with the civil slice inventory, ch02 protection objectives covering sections 73.20, 73.50, 73.55, and 73.100 at role depth, ch03 the access authorization family covering sections 73.56, 73.120, and 73.58 at role depth, ch04 the cyber and notifications surfaces covering section 73.110 at role depth with section 73.54 named only and the Subpart T family at role depth, ch05 the eCFR maintenance model with the safeguards boundary and fence-out records), glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry appended, SKILLS row, four qualified Topics rows, NRC agency target, Deliverables row, charter list append and phrase, one new SOURCE-VETTING cleared row, classification-rules assignments and notes, plugin path, PACK-BACKLOG G-02 status flip to live with live-22 and Counts 21 to 22, CHANGELOG bullet, EXPECTED_NOTES_COUNT 166 to 173 and Regulatory Framework & Staff Review THRESHOLDS 75 to 82 refreshed from regen among them). validate_pack and check_release pass.

## req-68
status: verified
source: 2026-11-16-g02-part73-physical-security

Content is synthesized orientation from the live eCFR Part 73 structure pinned at title 10 issue date 2026-11-12 with the civil power-reactor slice (sections 73.1, 73.20, 73.50, 73.55, 73.56, 73.58, 73.100, 73.110, 73.120, and the Subpart T family at role depth) at the shape-map level recorded in the research gate and the closed statement list in spec 2026-11-16-g02-part73-physical-security only, with no section body text carried into the pack. The pack is a high-level public shape map only: no protection tactic, measure, strategy implementation, performance parameter, or design-basis-threat element ships; no safeguards-handling requirement content ships and Subpart D (sections 73.21, 73.22, 73.23) is named once as the safeguards boundary per the backlog never-02 class; section 73.54 is named only with the live cyber pack owning its guidance; the transit family, non-power reactor, and category 2/3 special nuclear material sections are named once as fence-out records; the G-03 security RG family is named only. Zero quotations; verbatim excerpts capped at two sentences by licence policy and none used; no source-material URLs in shippable files. Neighbour packs named in prose only, never slug-linked. Not legal, licensing, physical-security, or protective-strategy advice and not a determination that any real site, plan, or measure satisfies any requirement. Advice requests refused.

## req-69
status: verified
source: 2026-11-16-nrc-transient-analysis-rg-1-203

Pack at packs/nrc-transient-analysis-rg-1-203/ with 5 chapters (ch01 guide identity and scope, ch02 evaluation-model expectations at role depth, ch03 model development and assessment roles, ch04 grandfathering and the SRP 15.0.2 pairing, ch05 history and citation record with the fence-out boundaries), glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry appended, SKILLS row, four qualified Topics rows, NRC agency target, Deliverables row, charter list append and phrase, one new SOURCE-VETTING cleared row, classification-rules assignments and notes, plugin path, PACK-BACKLOG E-01 status flip to live with live-23 and Counts 22 to 23, CHANGELOG bullet, EXPECTED_NOTES_COUNT 173 to 180 and Regulatory Framework & Staff Review THRESHOLDS 82 to 89 refreshed from regen among them). validate_pack and check_release pass.

## req-70
status: verified
source: 2026-11-16-nrc-transient-analysis-rg-1-203

Content is synthesized orientation from the single pinned source Regulatory Guide 1.203, Transient and Accident Analysis Methods, Rev. 0, December 2005, ML053500170, issued through Federal Register notice E6-1774 (71 FR 6794, February 9, 2006), at the role level recorded in the research gate and the closed statement list in spec 2026-11-16-nrc-transient-analysis-rg-1-203 only, with the guide body not captured for pack shipping. The pack carries role-level orientation on what the guide covers (evaluation models for design-basis transient and accident analysis) and never carries model criteria, acceptance values, code specifics, or evaluation-method instruction; the grandfathering statement ships at its recorded depth; the SRP 15.0.2 pairing (December 2005, ML053550265, DocumentDate 20060126) ships at one-statement depth with SRP Chapter 15 staff review owned by the named successor pack; the DG-1096 draft lineage (65 FR 77934, 68 FR 4524) ships at history depth only. Zero quotations; verbatim excerpts capped at two sentences by licence policy and none used; no source-material URLs in shippable files. Neighbour packs named in prose only, never slug-linked. Not legal, licensing, or safety-analysis advice and not a determination that any real evaluation model is acceptable or approved. Advice requests refused.

## req-71
status: verified
source: 2026-11-16-nrc-srp-ch15-accident-analysis

Pack at packs/nrc-srp-ch15-accident-analysis/ with 5 chapters (ch01 chapter 15 identity and the 15.0 overview slice inventory with section 15.0 role, ch02 section 15.0.1 alternative source terms role, ch03 section 15.0.2 review of transient and accident analysis methods role with the RG 1.203 companion pairing, ch04 section 15.0.3 advanced reactor role at naming depth with the Draft Rev. 4 pending note, ch05 the section-wise maintenance and revision model with the fence-out record for event-class sections), glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry appended, SKILLS row, four qualified Topics rows, NRC agency target, Deliverables row, charter list append and phrase, one new SOURCE-VETTING cleared row, classification-rules assignments and notes, plugin path, PACK-BACKLOG E-02 status flip to live with live-24 and Counts 23 to 24, CHANGELOG bullet, EXPECTED_NOTES_COUNT 180 to 187 and Regulatory Framework & Staff Review THRESHOLDS 89 to 96 refreshed from regen among them). validate_pack and check_release pass.

## req-72
status: verified
source: 2026-11-16-nrc-srp-ch15-accident-analysis

Content is synthesized orientation from the 15.0 overview family pin record (15.0 Rev. 3, 03/2007, ML070710376; 15.0.1 Rev. 0, 07/2000, ML003734190; 15.0.2 Rev. 0, 03/2007, ML070820123; 15.0.3 Initial Issuance, 03/2007, ML070230012; all confirmed via the live chapter listing; Draft Rev. 4 pending through FR notices 2023-22052 and 2023-16398) at the role level recorded in the research gate and the closed statement list in spec 2026-11-16-nrc-srp-ch15-accident-analysis only, with no section body text captured for pack shipping. The pack covers the 15.0 overview family only (sections 15.0, 15.0.1, 15.0.2, 15.0.3); sections 15.1 through 15.10 and every event-class section are named once as fence-out records and no event analysis content ships; section 15.0.2 pairs with RG 1.203 (E-01) at one-statement depth and the live transient pack owns that guidance. No acceptance criterion, review procedure, radiological consequence dose, source term, or evaluation model content ships. Zero quotations; no source-material URLs in shippable files. Neighbour packs named in prose only, never slug-linked. Not legal, licensing, or safety-analysis advice and not a determination that any real FSAR analysis satisfies any review position. Advice requests refused.

## req-73
status: verified
source: 2026-11-16-nrc-seismic-rg-1-208

Pack at packs/nrc-seismic-rg-1-208/ with 5 chapters (ch01 guide identity and scope, ch02 performance-based approach role, ch03 site-specific earthquake ground motion role, ch04 periodic review status and neighbours, ch05 history and citation record), glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry appended, SKILLS row, four qualified Topics rows, NRC agency target, Deliverables row, charter list append and phrase, one new SOURCE-VETTING cleared row, classification-rules assignments and notes, plugin path, PACK-BACKLOG I-01 status flip to live with live-24 and Counts 24 to 25, CHANGELOG bullet, EXPECTED_NOTES_COUNT 187 to 194 and Regulatory Framework & Staff Review THRESHOLDS 96 to 103 refreshed from regen among them). validate_pack and check_release pass.

## req-74
status: verified
source: 2026-11-16-nrc-seismic-rg-1-208

Content is synthesized orientation from the single pinned source Regulatory Guide 1.208, Performance-Based Approach to Define Site-Specific Earthquake Ground Motion, Rev. 0, March 2007, ML070310619, at the role level recorded in the research gate and the closed statement list in spec 2026-11-16-nrc-seismic-rg-1-208 only, with the guide body not captured for pack shipping. The pack carries role-level orientation on what the guide covers (a performance-based approach for defining site-specific earthquake ground motion) and never carries seismic hazard values, ground motion equations, performance criteria, or design specification content. RG 1.165 (withdrawn, replaced by RG 1.208) named at history depth only. The I-02 successor (RG 1.60 family) named only. Zero quotations; no source-material URLs in shippable files. Neighbour packs named in prose only, never slug-linked. Not legal, licensing, seismic engineering, or safety-analysis advice and not a determination that any real seismic analysis satisfies the guide. Advice requests refused.

## req-75
status: proposed
source: 2026-11-16-nrc-seismic-rg-1-60-family

Pack at packs/nrc-seismic-rg-1-60-family/ with 5 chapters (ch01 family identity and membership, ch02 RG 1.60 design response spectra role, ch03 RG 1.61 damping values role, ch04 RG 1.92 modal combination and spatial components role, ch05 family citation record and neighbours), glossary, and cheatsheet; registered across the full surface per the registration table (live catalog entry appended, SKILLS row, four qualified Topics rows, NRC agency target, Deliverables row, charter list append and phrase, one new SOURCE-VETTING cleared row, classification-rules assignments, capability-pack-map-note-overrides.json override entries, plugin path, PACK-BACKLOG I-02 status flip to live with live-25 and Counts 25 to 26, CHANGELOG bullet, EXPECTED_NOTES_COUNT 194 to 201 and Regulatory Framework & Staff Review THRESHOLDS 103 to 110 refreshed from regen among them). validate_pack and check_release pass.

## req-76
status: proposed
source: 2026-11-16-nrc-seismic-rg-1-60-family

Content is synthesized orientation from the three pinned family sources - Regulatory Guide 1.60, Design Response Spectra for Seismic Design of Nuclear Power Plants, Rev. 2, July 2014, ML13210A432 (FR 2014-16297, 79 FR 40795); Regulatory Guide 1.61, Damping Values for Seismic Design of Nuclear Power Plants, Rev. 2, December 2023, ML23284A272 (FR 2023-27070, 88 FR 85824); Regulatory Guide 1.92, Combining Modal Responses and Spatial Components in Seismic Response Analysis, Rev. 3, October 2012, ML12220A043 (FR 2012-28076, 77 FR 69509) - at the role level recorded in the research gate and the closed statement list in spec 2026-11-16-nrc-seismic-rg-1-60-family only, with guide bodies not captured for pack shipping. The pack carries role-level orientation on what the family covers (normalized design response spectra shapes, damping values for seismic design, and modal response combination) and never carries spectra numeric values, damping numbers, equations, or design specification content. Named-only guides (RG 1.208, RG 1.122, RG 1.132, RG 1.138, RG 1.100, withdrawn RG 1.165) appear at name depth only. Zero quotations; no source-material URLs in shippable files. Neighbour packs named in prose only, never slug-linked. Not legal, licensing, seismic engineering, or safety-analysis advice and not a determination that any real seismic design satisfies the guides. Advice requests refused.
