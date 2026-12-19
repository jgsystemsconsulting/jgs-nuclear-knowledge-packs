---
name: nuclear
kind: orchestrator
disable-model-invocation: true
description: "Orchestrator (not a knowledge pack): routes a free-text Nuclear question to the right catalogue pack(s), reads them with you, and answers with pack and chapter citations. Runs only on explicit `/nuclear <question>`; carries no source content. Use when you do not know which `/pack` to ask."
---

<!-- argument-hint: [free-text Nuclear question] -->

# Nuclear Orchestrator: routes questions to the right knowledge packs

**This is an orchestrator, not a knowledge pack.** It carries **no source content**.
On explicit `/nuclear <question>` it matches your question to installed catalogue packs,
reads them, and answers with pack and chapter citations.

## When to use
**Prerequisites:** none: plain Markdown; works on any host that loads Agent Skills. Pair it with the packs it routes to.

`/nuclear` answers Nuclear questions by consulting installed packs. It is an
entry point, not a knowledge base. Use it when you do not already know which `/<slug>`
to open.

## How /nuclear answers

### Modes

| Mode | When | Gate |
|---|---|---|
| Narrow consult | One Topics row matches, at most one agency named, no compare/contrast/survey verb | None. Best single pack. End with "Also relevant" runners-up. |
| Broad consult | Two or more Topics rows, two or more agencies, or a compare/contrast/survey verb | One plan approval naming packs and why, then run to done. Disagreements under "Where the sources differ"; never average or blend. |
| Deliverable | An artifact verb (draft, write, produce, prepare, build, review, verify) plus a Deliverables row name or keyword | Plan approval, then stage pauses after Draft and after Review (Verify is last). |

### Routing

1. Match Topics keywords case-insensitively, with synonym judgement.
2. Agency filter: when the question names agencies, keep candidates listed on those Agency contexts rows as long as one survives; otherwise keep all candidates and say no pack from that agency covers the topic.
3. Narrow pick: first-listed pack of the matched row after the filter; if that pack's Scope & Limits flags the question thin, take the next on the row. The consult stays narrow (no gate).
4. Broad pick: best-positioned candidate per named agency, then first-listed of each matched row, then second-listed, stopping at four, or earlier once every matched row and agency is represented and at least two packs are chosen.
5. No match: name the three closest Topics rows, suggest a rephrase or a direct `/<slug>`, and make **no Nuclear claims**.

### Reading

A pack lives at `../<slug>/` from this folder (native installs put members side by side). For each selected pack: read its `SKILL.md` index; open at most two chapters from its Topic Index / Chapter Index; open one support file (`glossary.md`, `patterns.md`, or `cheatsheet.md`) only for term, technique, or decision-rule questions. At most four packs total. If no chapter covers the question, record "no chapter in `slug` covers this" and use the index frameworks where they apply.

Each pack brief returns at most 10 claims of at most two sentences, each with a citation, plus a `thin:` line when Scope & Limits flags the question and a `source:` line copied from the pack's `**Source**` line. No claim from outside its pack.

### Citations and Sources

Cite only files read this session, in these forms: `[slug chNN]`, `[slug index]`,
`[slug glossary|patterns|cheatsheet]`. Drop uncited claims. Agreeing claims merge into one statement carrying every citation. Where the packs are silent, say so; no fallback to model memory. Every answer ends with a **Sources** block listing each pack's slug, its `**Source**` line, and its licence. Content-pack licences come from the Licences table, else the label `Public Domain (US Government work)`. Signpost lines read `MPL-2.0 (signpost)`. Non-commercial and share-alike terms appear in full.

### Deliverable stage chains

The matched Deliverables row is the chain. Draft / Review / Verify cells list the packs for each stage; an empty cell skips that stage (the plan says so). A review or verify request on a user-supplied artifact starts the chain at that stage.

- **Draft** builds the artifact from the Draft packs' guidance with inline citations, then pauses.
- **Review** lists cited findings against the Review packs' criteria and gives the revised artifact, then pauses.
- **Verify** reports a table of item, criterion, result, and citation, plus open items. It edits nothing and offers fixes as a follow-up.

Output goes in the reply unless the user names a file. A deliverable with no matching Deliverables row gets **no improvised chain**: name the closest Deliverables rows or offer a broad consult instead.

### Edge cases

- Bare `/nuclear` with no argument: print usage and three example questions drawn from the Topics rows.
- Sub-agent failure: rerun that brief in the main thread.
- Thin-pack step-down: if the selected pack's Scope & Limits flags the question thin, take the next pack on the row; the consult stays narrow.
- IEEE, IEC, or IAEA lookup: answer from [nrc-nuclear ch08] with designation and edition only, and state that the standard text is outside the packs.

## Routing map

<!-- ROUTING-MAP:BEGIN -->
### Topics
| Topic | Keywords | Packs (best first) |
|---|---|---|
| Software verification & validation | software V&V, verification and validation, independent V&V, IV&V, V&V plan, SVVP, V&V tasks, integrity level, V&V report | `nrc-nuclear` |
| Software reviews & audits | software review, technical review, management review, inspection, walkthrough, software audit, audit | `nrc-nuclear` |
| Software configuration management | configuration management, SCM, CM plan, SCMP, baseline, configuration item, change control, configuration status accounting, configuration audit | `nrc-nuclear` |
| Software test documentation | test documentation, test plan, test design, test case, test procedure, test report, test log, anomaly report | `nrc-nuclear` |
| Software unit testing | unit testing, software unit testing, unit test, unit test coverage | `nrc-nuclear` |
| Software requirements specifications | software requirements specification, SRS, software requirements, requirements traceability, complex electronics | `nrc-nuclear` |
| Software life cycle processes | software life cycle, life-cycle process, life cycle model, software development plan, software management plan, software quality assurance plan | `nrc-nuclear` |
| BTP 7-14 software review | BTP 7-14, branch technical position 7-14, staff software review, acceptance criteria, implementation review, design outputs review, plan review | `nrc-nuclear` |
| Digital I&C safety system software | digital I&C, digital instrumentation and control, safety system software, safety-related software, digital computer software, nuclear power plant software | `nrc-nuclear` |
| Endorsed IEEE, IEC & IAEA standards | IEEE 603, IEEE 7-4.3.2, IEEE 828, IEEE 829, IEEE 830, IEEE 1008, IEEE 1012, IEEE 1028, IEEE 1074, IEC 60880, IEC 61513, IEC 62138, IAEA, SSG-39, RG 1.152, BTP 7-19, SDOE, Appendix 7.1-D, 7.1-D | `nrc-nuclear` |
| PLC in digital safety I&C | PLC, programmable logic controller, BTP 7-18, branch technical position 7-18 | `nrc-btp-7-18-plc` |
| PLC software and firmware boundary | PLC firmware, PLC software, programmable logic firmware, embedded logic PLC | `nrc-btp-7-18-plc` |
| PLC life cycle versus BTP 7-14 | PLC life cycle, PLC software life cycle, BTP 7-18 life cycle | `nrc-btp-7-18-plc`, `nrc-nuclear` |
| Commercial dedication of PLCs | PLC commercial dedication, PLC commercial grade dedication, PLC dedication | `nrc-btp-7-18-plc` |
| PLC failure modes | PLC failure mode, programmable logic failure, PLC common cause | `nrc-btp-7-18-plc` |
| PLC documentation set | PLC documentation, PLC software documentation, BTP 7-18 documentation | `nrc-btp-7-18-plc` |
| RG 1.152 and Appendix 7.1-D from a PLC question | PLC RG 1.152, PLC 7.1-D, PLC programmable digital device | `nrc-btp-7-18-plc`, `nrc-nuclear` |
| Part 50 licensing basis | Part 50, domestic licensing, production and utilization facilities | `nrc-10cfr-part50-licensing-basis` |
| Contents of applications | 50.34, contents of applications, FSAR, safety analysis report | `nrc-10cfr-part50-licensing-basis` |
| Technical specifications | 50.36, technical specifications, tech specs, limiting conditions | `nrc-10cfr-part50-licensing-basis` |
| Conditions of licenses | 50.54, conditions of licenses, license conditions | `nrc-10cfr-part50-licensing-basis` |
| Changes, tests, experiments | 50.59, 50.59 screening, changes tests experiments | `nrc-10cfr-part50-licensing-basis` |
| General Design Criteria | GDC, general design criteria, Appendix A | `nrc-10cfr-part50-licensing-basis`, `nrc-nuclear`, `nrc-non-lwr-pdc-rg-1-232` |
| Licensing basis overview | licensing basis, Part 50 overview, licensing root | `nrc-10cfr-part50-licensing-basis` |
| QA program criteria | RG 1.28, QA program criteria, quality assurance program criteria | `nrc-qa-rg-1-28` |
| NQA-1 | NQA-1, ASME NQA-1, QA standard editions | `nrc-qa-rg-1-28` |
| Appendix B criteria overview | Appendix B criteria, eighteen criteria, QA criteria overview | `nrc-qa-rg-1-28` |
| Commercial-grade services | NEI 14-05A, laboratory calibration accreditation, accreditation in lieu of commercial grade surveys | `nrc-qa-rg-1-28` |
| QA in licensing | QA program description, 50.34 QA, design and construction QA | `nrc-qa-rg-1-28`, `nrc-10cfr-part50-licensing-basis` |
| Risk-informed change | RG 1.174, risk-informed change, risk-informed licensing basis change | `nrc-risk-informed-rg-1-174` |
| ΔCDF and ΔLERF | ΔCDF, ΔLERF, delta CDF, delta LERF, change in core damage frequency, change in large early release frequency | `nrc-risk-informed-rg-1-174` |
| Licensing basis change | plant-specific changes to the licensing basis, licensing basis change risk-informed | `nrc-risk-informed-rg-1-174`, `nrc-10cfr-part50-licensing-basis` |
| PRA in licensing | PRA in licensing, probabilistic risk assessment in licensing, risk-informed decisions | `nrc-risk-informed-rg-1-174`, `nrc-10cfr-part50-licensing-basis` |
| PRA quality | RG 1.200, PRA technical adequacy, PRA quality | `nrc-pra-adequacy-rg-1-200` |
| Cyber security programs | RG 5.71, cyber security program, cyber security programs for nuclear power reactors | `nrc-cyber-rg-5-71` |
| 10 CFR 73.54 | 73.54, 10 CFR 73.54, protection of digital computer and communication systems | `nrc-cyber-rg-5-71` |
| Cyber security vs SDOE | cyber security vs SDOE, RG 1.152 vs RG 5.71, SDOE vs cyber program | `nrc-cyber-rg-5-71`, `nrc-nuclear` |
| Defensive architecture | defensive architecture, defense in depth cyber, cyber defense in depth | `nrc-cyber-rg-5-71` |
| Accident monitoring | accident monitoring, accident monitoring instrumentation, post-accident monitoring | `nrc-accident-monitoring-rg-1-97` |
| RG 1.97 | RG 1.97, Regulatory Guide 1.97, criteria for accident monitoring instrumentation | `nrc-accident-monitoring-rg-1-97` |
| Post-accident monitoring variables | post-accident monitoring variables, accident monitoring variables, monitoring variable selection | `nrc-accident-monitoring-rg-1-97` |
| Part 52 licensing actions | Part 52, 10 CFR Part 52, licenses certifications and approvals for nuclear power plants | `nrc-10cfr-part52-col` |
| Early site permits | ESP, early site permit, Subpart A early site permits | `nrc-10cfr-part52-col` |
| Design certifications | design certification, standard design certification, Subpart B | `nrc-10cfr-part52-col` |
| Combined licenses and ITAAC | COL, combined license, ITAAC, inspections tests analyses and acceptance criteria | `nrc-10cfr-part52-col` |
| Manufacturing licenses | manufacturing license, Subpart F | `nrc-10cfr-part52-col` |
| RG 1.206 application structure | RG 1.206, applications for nuclear power plants, COL application contents | `nrc-10cfr-part52-col` |
| Appendix B criterion lookup | Appendix B criterion, 10 CFR 50 Appendix B, QA criteria, eighteen criteria | `nrc-app-b-criteria` |
| Organization and QA program criteria | Criterion I, Criterion II, organization criterion, QA program criterion | `nrc-app-b-criteria` |
| Design, procurement, and document criteria | Criterion III, design control criterion, procurement document control, document control criterion, Criterion VII | `nrc-app-b-criteria` |
| Material, process, inspection, and test criteria | Criterion VIII, special processes criterion, test control criterion, measuring and test equipment criterion | `nrc-app-b-criteria` |
| Status, corrective action, records, and audit criteria | Criterion XV, nonconforming material criterion, corrective action criterion, QA records criterion, Criterion XVIII audits | `nrc-app-b-criteria` |
| Non-LWR principal design criteria | non-LWR PDC, principal design criteria non-LWR, RG 1.232, developing principal design criteria | `nrc-non-lwr-pdc-rg-1-232` |
| SFR design criteria | SFR-DC, sodium-cooled fast reactor design criteria, sodium fast reactor PDC | `nrc-non-lwr-pdc-rg-1-232` |
| MHTGR design criteria | MHTGR-DC, modular high-temperature gas-cooled reactor design criteria, HTGR PDC | `nrc-non-lwr-pdc-rg-1-232` |
| MSR design criteria | MSR-DC, molten salt reactor design criteria, molten salt PDC | `nrc-non-lwr-pdc-rg-1-232` |
| Mechanistic source term and functional containment | mechanistic source term PDC, functional containment PDC, functional containment non-LWR | `nrc-non-lwr-pdc-rg-1-232` |
| Non-LWR licensing basis methodology | RG 1.233, non-LWR licensing basis methodology, technology-inclusive licensing, TICAP | `nrc-non-lwr-ticap-rg-1-233` |
| Licensing Modernization Project | LMP methodology, Licensing Modernization Project, NEI 18-04 endorsement | `nrc-non-lwr-ticap-rg-1-233` |
| Licensing basis event selection | licensing basis events non-LWR, LBE selection, AOO DBE BDBE selection | `nrc-non-lwr-ticap-rg-1-233` |
| Non-LWR SSC safety classification | SSC classification LMP, safety-related non-safety-related special treatment, non-LWR safety classification | `nrc-non-lwr-ticap-rg-1-233` |
| Non-LWR defense-in-depth evaluation | defense-in-depth adequacy non-LWR, plant capability programmatic DID, LMP DID evaluation | `nrc-non-lwr-ticap-rg-1-233` |
| Fire protection program | RG 1.189, fire protection program, 10 CFR 50.48, GDC 3 fire protection | `nrc-fire-rg-1-189` |
| Fire hazards analysis | fire hazards analysis, FHA fire protection, fire area fire barrier, combustible loading | `nrc-fire-rg-1-189` |
| Post-fire safe shutdown | post-fire safe shutdown, fire safe shutdown, Appendix R safe shutdown, spurious operations fire | `nrc-fire-rg-1-189` |
| Fire detection and suppression | fire detection nuclear plant, fire suppression nuclear plant, fire brigade, transient combustibles ignition control | `nrc-fire-rg-1-189` |
| Alternative and dedicated shutdown | alternative shutdown fire, dedicated shutdown fire, remote shutdown fire, operator manual actions fire | `nrc-fire-rg-1-189` |
| HSI design review | NUREG-0700, HSI design review, human-system interface guidelines, HFE design review | `nrc-hsi-nureg-0700` |
| Control room displays and alarms | control room display design, alarm system design review, SPDS HSI, group-view display, soft controls | `nrc-hsi-nureg-0700` |
| Automation and operator interaction | automation HSI, mode awareness, user-interface interaction HSI, degraded HSI conditions | `nrc-hsi-nureg-0700` |
| Computer-based procedures | computer-based procedures, CBP HSI, electronic procedures control room | `nrc-hsi-nureg-0700` |
| Workstation and workplace design | control room workstation design, workplace design HFE, local control stations HSI, control room environment design | `nrc-hsi-nureg-0700` |
| Part 21 defect reporting | 10 CFR Part 21, Part 21 reporting, reporting of defects and noncompliance, RG 1.234 | `nrc-part21-defect-reporting` |
| Part 21 evaluation and notification | 21.21 evaluation, Part 21 defect evaluation, Part 21 notification, deviation evaluation Part 21 | `nrc-part21-defect-reporting` |
| Part 21 definitions | 21.3 definitions, basic component Part 21, substantial safety hazard Part 21, defect deviation Part 21 | `nrc-part21-defect-reporting` |
| Part 21 procurement and dedication | 21.31 procurement documents, Part 21 procurement, Part 21 dedication, supplier flow-down Part 21 | `nrc-part21-defect-reporting` |
| SRP introduction and how staff use the SRP | SRP introduction, NUREG-0800 introduction, how staff use the SRP, standard review plan introduction | `nrc-srp-intro-review-process` |
| SRP section template | SRP areas of review, SRP section template, SRP evaluation findings, SRP implementation section | `nrc-srp-intro-review-process` |
| SRP deviations and scope of review | deviation from the SRP, SRP scope of review, SRP difference identification, 50.34(h) SRP difference | `nrc-srp-intro-review-process` |
| SRP maintenance and revisions | SRP section-wise revision, SRP maintenance, NUREG-0800 revisions, SRP citation revision | `nrc-srp-intro-review-process` |
| NUREG-1855 and PRA uncertainty treatment | NUREG-1855, PRA uncertainty treatment, treatment of uncertainties PRA | `nrc-pra-nureg-1855` |
| Uncertainty in risk-informed decisionmaking | uncertainty in risk-informed decisionmaking, PRA uncertainties decision, uncertainty consideration PRA results | `nrc-pra-nureg-1855` |
| NUREG-1855 citation and revision | NUREG-1855 revision 1, NUREG-1855 ML17062A466, NUREG-1855 volume 1 history | `nrc-pra-nureg-1855` |
| SRP Chapter 19 PRA and severe accidents | chapter 19 SRP, NUREG-0800 chapter 19, SRP PRA review, severe accident evaluation SRP | `nrc-srp-ch19-pra` |
| SRP section 19.1 PRA adequacy | SRP 19.1, PRA technical adequacy SRP, SRP PRA results adequacy | `nrc-srp-ch19-pra` |
| SRP section 19.2 licensing basis risk | SRP 19.2, SRP licensing basis change review, risk information licensing basis SRP | `nrc-srp-ch19-pra` |
| SRP section 19.4 loss of large areas | SRP 19.4, loss of large areas SRP, severe accident strategies SRP | `nrc-srp-ch19-pra` |
| SRP Chapter 7 I&C overview | SRP chapter 7, NUREG-0800 chapter 7, chapter 7 overview SRP, I&C review process SRP | `nrc-srp-ch7-ic-overview` |
| SRP section 7.0 review process | SRP 7.0, SRP overview review process, chapter 7 review process SRP | `nrc-srp-ch7-ic-overview` |
| SRP appendix 7.0-A digital review process | SRP appendix 7.0-A, digital I&C review process SRP, SRP digital review process appendix | `nrc-srp-ch7-ic-overview` |
| SRP appendix 7.1-A orientation | SRP appendix 7.1-A, SRP 7.1-A, I&C criteria appendix SRP | `nrc-srp-ch7-ic-overview` |
| Part 73 physical security shape | Part 73, 10 CFR Part 73, physical security regulations, Part 73 subparts | `nrc-part73-physical-security-overview` |
| Part 73 protection objectives | Part 73 performance objective, 73.55 radiological sabotage, 73.100 technology-inclusive | `nrc-part73-physical-security-overview` |
| Part 73 access authorization shape | Part 73 access authorization, 73.56, 73.120 commercial | `nrc-part73-physical-security-overview` |
| Part 73 security notifications | Part 73 notifications, Subpart T, 73.1200 event notification | `nrc-part73-physical-security-overview` |
| RG 1.203 evaluation models | RG 1.203, evaluation models, transient and accident analysis methods guide | `nrc-transient-analysis-rg-1-203` |
| RG 1.203 scope and audience | RG 1.203 scope, evaluation model developers and assessors | `nrc-transient-analysis-rg-1-203` |
| RG 1.203 grandfathering | RG 1.203 grandfathering, previously approved evaluation models | `nrc-transient-analysis-rg-1-203` |
| RG 1.203 citation record | RG 1.203 citation, ML053500170, RG 1.203 Rev 0 | `nrc-transient-analysis-rg-1-203` |
| SRP Chapter 15 accident analysis overview | SRP Chapter 15 overview, NUREG-0800 Chapter 15 overview, SRP 15.0 overview orientation, Chapter 15 accident analysis overview | `nrc-srp-ch15-accident-analysis` |
| SRP section 15.0 introduction | SRP 15.0, SRP 15.0 introduction, NUREG-0800 15.0 Rev 3 | `nrc-srp-ch15-accident-analysis` |
| SRP section 15.0.1 and 15.0.2 roles | SRP 15.0.1, SRP 15.0.2, alternative source terms SRP role, transient and accident analysis methods review SRP | `nrc-srp-ch15-accident-analysis` |
| SRP section 15.0.3 and Draft Rev. 4 status | SRP 15.0.3, SRP 15.0 Draft Rev. 4, NUREG-0800 15.0 ML070710376 | `nrc-srp-ch15-accident-analysis` |
| RG 1.208 seismic hazard | RG 1.208, RG 1.208 seismic hazard, site-specific earthquake ground motion guide | `nrc-seismic-rg-1-208` |
| RG 1.208 performance-based | RG 1.208 performance-based, performance-based seismic approach, RG 1.208 approach role | `nrc-seismic-rg-1-208` |
| RG 1.208 ground motion role | RG 1.208 ground motion role, ground motion characterisation role, site-specific motion role | `nrc-seismic-rg-1-208` |
| RG 1.208 citation record | RG 1.208 citation, ML070310619, RG 1.208 Rev 0 | `nrc-seismic-rg-1-208` |
| RG 1.60 spectra | RG 1.60, design response spectra, RG 1.60 spectra shapes | `nrc-seismic-rg-1-60-family` |
| RG 1.61 damping | RG 1.61, damping values seismic design, RG 1.61 damping | `nrc-seismic-rg-1-60-family` |
| RG 1.92 modal combination | RG 1.92, modal responses combination, spatial components seismic analysis | `nrc-seismic-rg-1-60-family` |
| RG 1.60 family citation | RG 1.60 family citation, ML13210A432, ML23284A272, ML12220A043 | `nrc-seismic-rg-1-60-family` |

### Agency contexts
| Agency | Keywords | Packs |
|---|---|---|
| NRC | NRC, Nuclear Regulatory Commission, NUREG-0800, SRP, Standard Review Plan, Regulatory Guide, NUREG-0700 HSI, RG 1.60 family, design response spectra | `nrc-nuclear`, `nrc-10cfr-part50-licensing-basis`, `nrc-btp-7-18-plc`, `nrc-qa-rg-1-28`, `nrc-risk-informed-rg-1-174`, `nrc-cyber-rg-5-71`, `nrc-accident-monitoring-rg-1-97`, `nrc-10cfr-part52-col`, `nrc-app-b-criteria`, `nrc-pra-adequacy-rg-1-200`, `nrc-non-lwr-pdc-rg-1-232`, `nrc-non-lwr-ticap-rg-1-233`, `nrc-fire-rg-1-189`, `nrc-hsi-nureg-0700`, `nrc-part21-defect-reporting`, `nrc-srp-intro-review-process`, `nrc-pra-nureg-1855`, `nrc-srp-ch19-pra`, `nrc-srp-ch7-ic-overview`, `nrc-part73-physical-security-overview`, `nrc-transient-analysis-rg-1-203`, `nrc-srp-ch15-accident-analysis`, `nrc-seismic-rg-1-208`, `nrc-seismic-rg-1-60-family` |

### Deliverables
| Deliverable | Keywords | Draft | Review | Verify |
|---|---|---|---|---|
| Software V&V plan outline | V&V plan outline, SVVP outline, verification and validation plan outline | `nrc-nuclear` | `nrc-nuclear` | `nrc-nuclear` |
| Software CM plan review | CM plan review, SCMP review, configuration management plan review | `nrc-nuclear` | `nrc-nuclear` | `nrc-nuclear` |
| SRS review checklist | SRS review checklist, requirements specification review, SRS checklist | `nrc-nuclear` | `nrc-nuclear` | `nrc-nuclear` |
| BTP 7-14 review readiness matrix | review readiness matrix, BTP 7-14 readiness, software review readiness | `nrc-nuclear` | `nrc-nuclear` | `nrc-nuclear` |
| PLC question list | PLC review questions, BTP 7-18 question list, PLC review outline | `nrc-btp-7-18-plc` | `nrc-btp-7-18-plc` | `nrc-btp-7-18-plc` |
| Part 50 licensing basis question list | Part 50 question list, licensing basis review questions, licensing basis outline | `nrc-10cfr-part50-licensing-basis` | `nrc-10cfr-part50-licensing-basis` | `nrc-10cfr-part50-licensing-basis` |
| QA criteria question list | QA criteria questions, RG 1.28 question list, QA program outline | `nrc-qa-rg-1-28` | `nrc-qa-rg-1-28` | `nrc-qa-rg-1-28` |
| Risk-informed change question list | risk-informed change questions, RG 1.174 question list, ΔCDF ΔLERF outline | `nrc-risk-informed-rg-1-174` | `nrc-risk-informed-rg-1-174` | `nrc-risk-informed-rg-1-174` |
| Cyber security program question list | cyber security program questions, RG 5.71 question list, 73.54 outline | `nrc-cyber-rg-5-71` | `nrc-cyber-rg-5-71` | `nrc-cyber-rg-5-71` |
| Accident monitoring question list | accident monitoring questions, RG 1.97 question list, post-accident monitoring outline | `nrc-accident-monitoring-rg-1-97` | `nrc-accident-monitoring-rg-1-97` | `nrc-accident-monitoring-rg-1-97` |
| Part 52 application-structure question list | Part 52 application questions, RG 1.206 question list, COL application outline | `nrc-10cfr-part52-col` | `nrc-10cfr-part52-col` | `nrc-10cfr-part52-col` |
| Appendix B criterion question list | Appendix B questions, criterion lookup questions, QA criteria checklist questions | `nrc-app-b-criteria` | `nrc-app-b-criteria` | `nrc-app-b-criteria` |
| PRA technical adequacy question list | PRA adequacy questions, RG 1.200 question list, PRA quality checklist questions | `nrc-pra-adequacy-rg-1-200` | `nrc-pra-adequacy-rg-1-200` | `nrc-pra-adequacy-rg-1-200` |
| Non-LWR PDC development question list | non-LWR PDC questions, RG 1.232 question list, principal design criteria outline | `nrc-non-lwr-pdc-rg-1-232` | `nrc-non-lwr-pdc-rg-1-232` | `nrc-non-lwr-pdc-rg-1-232` |
| Non-LWR licensing basis methodology question list | RG 1.233 question list, LMP methodology questions, TICAP question list | `nrc-non-lwr-ticap-rg-1-233` | `nrc-non-lwr-ticap-rg-1-233` | `nrc-non-lwr-ticap-rg-1-233` |
| Fire protection program question list | RG 1.189 question list, fire protection questions, post-fire safe shutdown questions | `nrc-fire-rg-1-189` | `nrc-fire-rg-1-189` | `nrc-fire-rg-1-189` |
| HSI design review question list | NUREG-0700 question list, HSI design review questions, control room display and alarm questions | `nrc-hsi-nureg-0700` | `nrc-hsi-nureg-0700` | `nrc-hsi-nureg-0700` |
| Part 21 defect reporting question list | Part 21 question list, RG 1.234 questions, defect reporting questions | `nrc-part21-defect-reporting` | `nrc-part21-defect-reporting` | `nrc-part21-defect-reporting` |
| SRP introduction question list | SRP introduction questions, how staff use the SRP questions, SRP orientation question list | `nrc-srp-intro-review-process` | `nrc-srp-intro-review-process` | `nrc-srp-intro-review-process` |
| PRA uncertainty treatment question list | NUREG-1855 questions, PRA uncertainty question list, uncertainty treatment questions | `nrc-pra-nureg-1855` | `nrc-pra-nureg-1855` | `nrc-pra-nureg-1855` |
| SRP Chapter 19 PRA question list | SRP Chapter 19 questions, SRP PRA review questions, chapter 19 orientation question list | `nrc-srp-ch19-pra` | `nrc-srp-ch19-pra` | `nrc-srp-ch19-pra` |
| SRP Chapter 7 question list | SRP Chapter 7 questions, SRP I&C review questions, chapter 7 orientation question list | `nrc-srp-ch7-ic-overview` | `nrc-srp-ch7-ic-overview` | `nrc-srp-ch7-ic-overview` |
| Part 73 shape question list | Part 73 questions, physical security shape questions, Part 73 orientation question list | `nrc-part73-physical-security-overview` | `nrc-part73-physical-security-overview` | `nrc-part73-physical-security-overview` |
| RG 1.203 question list | RG 1.203 questions, evaluation model orientation questions, RG 1.203 question list | `nrc-transient-analysis-rg-1-203` | `nrc-transient-analysis-rg-1-203` | `nrc-transient-analysis-rg-1-203` |
| SRP Chapter 15 accident analysis question list | SRP Chapter 15 overview questions, SRP 15.0 orientation questions, Chapter 15 accident analysis orientation question list | `nrc-srp-ch15-accident-analysis` | `nrc-srp-ch15-accident-analysis` | `nrc-srp-ch15-accident-analysis` |
| RG 1.208 question list | RG 1.208 questions, site-specific ground motion orientation questions, RG 1.208 question list | `nrc-seismic-rg-1-208` | `nrc-seismic-rg-1-208` | `nrc-seismic-rg-1-208` |
| RG 1.60 family question list | RG 1.60 family questions, design spectra orientation questions, damping orientation questions, modal combination orientation questions | `nrc-seismic-rg-1-60-family` | `nrc-seismic-rg-1-60-family` | `nrc-seismic-rg-1-60-family` |

### Licences
| Pack | Licence |
|---|---|
<!-- ROUTING-MAP:END -->

## Host modes

Pick the highest mode the host can run:

| Mode | When | Behaviour |
|---|---|---|
| Fan-out | Sub-agents available | One brief per pack in parallel; main thread composes the answer. On sub-agent failure, rerun that brief in the main thread. |
| Sequential | No sub-agents, member files readable | Same briefs one at a time; write each pack's notes before opening the next. |
| Index-only | Transform installs (Codex, Gemini, Cursor rules) | Read sibling index files when readable. Cite `[slug index]` only, name chapters as follow-ups, and label the answer `index-level: chapter bodies not installed`. |
| Route-only | No member file readable | Report the routing decision and the `/slug` commands only. Make **no Nuclear claims**. |

**Native-root fallback.** When the skill folder is not revealed, try
`~/.claude/skills/`, `~/.openclaw/skills/`, `~/.copilot/skills/`, each with and
without the `jgs-nuclear-knowledge-packs/` namespace. Transform index files live at
`~/.codex/prompts/<slug>.md`, `~/.gemini/commands/jgs-nuclear-knowledge-packs/<slug>.toml`,
and `./.cursor/rules/<slug>.mdc`.

Narrow consults read in the main thread on every host. A missing routed pack is
noted and skipped; if none remain, fall back to route-only.

## Scope & Limits

- No Nuclear claim without a citation from a pack file read this session.
- The map is curated, not exhaustive. Agency rows are a filter, not an endorsement.
- At most six packs per Topics row. At most four packs read per answer.
- Deliverable stage chains come only from Deliverables rows; empty cells skip that stage.
- `/nuclear` never overwrites an existing file without a yes at a gate.
- **Sector charter.** Catalogue covers civilian nuclear power plant digital I&C
software assurance, Part 50 and Part 52 licensing orientation, non-LWR PDC development orientation, non-LWR licensing basis methodology orientation, fire protection program orientation, human factors and HSI design review orientation, Part 21 duty orientation, SRP introduction and review-process orientation, PRA uncertainty treatment orientation, SRP Chapter 19 PRA and severe-accident orientation, SRP Chapter 7 I&C overview orientation, Part 73 physical security shape orientation, RG 1.203 evaluation-model orientation, SRP Chapter 15 accident analysis orientation, RG 1.208 seismic hazard orientation, and seismic design input orientation: design response spectra, damping values, and modal response combination guides under live packs
(today: `nrc-nuclear`, `nrc-btp-7-18-plc`, `nrc-10cfr-part50-licensing-basis`, `nrc-qa-rg-1-28`, `nrc-risk-informed-rg-1-174`, `nrc-cyber-rg-5-71`, `nrc-accident-monitoring-rg-1-97`, `nrc-10cfr-part52-col`, `nrc-app-b-criteria`, `nrc-pra-adequacy-rg-1-200`, `nrc-non-lwr-pdc-rg-1-232`, `nrc-non-lwr-ticap-rg-1-233`, `nrc-fire-rg-1-189`, `nrc-hsi-nureg-0700`, `nrc-part21-defect-reporting`, `nrc-srp-intro-review-process`, `nrc-pra-nureg-1855`, `nrc-srp-ch19-pra`, `nrc-srp-ch7-ic-overview`, `nrc-part73-physical-security-overview`, `nrc-transient-analysis-rg-1-203`, `nrc-srp-ch15-accident-analysis`, `nrc-seismic-rg-1-208`, `nrc-seismic-rg-1-60-family`) plus name-only
  standards signposts. It is not a general nuclear engineering library.
- **Never route or invent content for:** nuclear weapons or weapons-design
  physics; classified, export-controlled, or safeguards-sensitive material
  (including NNSA / defence nuclear programmes beyond public civil guidance);
  medical, industrial, or research-isotope programmes outside power-plant
  safety systems (for example 10 CFR Part 35); pure physics textbooks with no
  plant or licensing deliverable; full text of paywalled standards (IEEE, IEC,
  ASME, ANS, NFPA, and similar); legal or licensing advice.
- On a never-in-scope question: state the exclusion in one or two sentences,
  cite this section, and stop. Do not stretch a pack or fabricate chapters.

---
*Orchestrator content © JG Systems Consulting Ltd. (MPL-2.0). Pack names and source titles
are identified for routing only; each pack keeps its own licence.*
