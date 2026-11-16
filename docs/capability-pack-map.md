# Capability to Knowledge-Pack Map

Live working map. Working artifact mapping sector technical capabilities to the pack chapters that provide reference depth for each capability. Entries include support files.

Rules of construction:
- Every chapter in every pack under `packs/<slug>/chapters/` is assigned to exactly one capability cluster (best fit).
- Signpost packs contain no chapters and are not mapped.
- Machine-readable version: `docs/capability-pack-map.json`.
- Machine-readable classification rules: `docs/classification-rules.json`.
- Changelog (v0.1.0): live working map over packs under packs/.

## Summary

| Cluster | Entries |
|---|---|
| 1. Life Cycle & Requirements | 8 |
| 2. Verification & Testing | 2 |
| 3. Regulatory Framework & Staff Review | 110 |
| 4. Quality Assurance Criteria | 16 |
| 5. Risk-Informed Decisionmaking | 31 |
| 6. Cyber Security Programs | 8 |
| 7. Accident Monitoring | 8 |
| 8. Fire Protection Programs | 9 |
| 9. Human Factors & HSI | 9 |
| **Total** | **201** |

## 1. Life Cycle & Requirements

| Pack | Chapter | Why it fits / one-line value |
|---|---|---|
| nrc-nuclear | ch02-software-life-cycle-processes.md | RG 1.173 Rev 1 software life cycle processes and BTP 7-14 plan-level review of life cycle plans |
| nrc-nuclear | ch03-software-requirements-specifications.md | RG 1.172 Rev 1 software requirements specifications for software and complex electronics |
| nrc-nuclear | ch04-software-configuration-management-plans.md | RG 1.169 Rev 1 software configuration management plans and the BTP 7-14 CM plan review |
| nrc-btp-7-18-plc | ch02-software-vs-firmware-boundary.md | Where this pack draws the software versus firmware line, without unread BTP criteria |
| nrc-btp-7-18-plc | ch03-life-cycle-vs-btp-7-14.md | How PLC life-cycle questions leave this pack for nrc-nuclear BTP 7-14 chapters |
| nrc-btp-7-18-plc | ch06-documentation-set.md | Documentation-set questions as a life-cycle product list this pack does not invent |
| nrc-10cfr-part50-licensing-basis | ch02-50-34-contents-of-applications.md | 50.34 application contents: the preliminary and final safety analysis report categories |
| nrc-10cfr-part50-licensing-basis | ch03-50-36-technical-specifications.md | 50.36 technical specification categories and the four limiting-condition criteria |

## 2. Verification & Testing

| Pack | Chapter | Why it fits / one-line value |
|---|---|---|
| nrc-nuclear | ch05-verification-validation-reviews-audits.md | RG 1.168 Rev 2 verification, validation, reviews, and audits with the BTP 7-14 V&V plan review |
| nrc-nuclear | ch06-test-documentation-and-unit-testing.md | RG 1.170 Rev 1 test documentation and RG 1.171 Rev 1 unit testing with the BTP 7-14 test plan review |

## 3. Regulatory Framework & Staff Review

| Pack | Chapter | Why it fits / one-line value |
|---|---|---|
| nrc-nuclear | ch01-nrc-software-assurance-framework.md | How NRC Regulatory Guides, the SRP, and BTP 7-14 fit together for digital safety system software |
| nrc-nuclear | ch07-btp-7-14-staff-software-review.md | BTP 7-14 Rev 6 staff review of software implementation activities and design outputs |
| nrc-nuclear | ch08-endorsed-standards-and-adjacent-guidance.md | Endorsed IEEE and IEC standards, IAEA guides, and adjacent NRC documents by designation and edition only |
| nrc-nuclear | ch09-rg-1-152-pdd-criteria-and-sdoe.md | RG 1.152 Rev 4 criteria for programmable digital devices and the secure development and operational environment |
| nrc-nuclear | ch10-app-7-1-d-ieee-7-4-3-2-evaluation.md | NUREG-0800 Appendix 7.1-D Rev 1 staff evaluation of the application of IEEE Std 7-4.3.2 |
| nrc-nuclear | glossary.md (support file) | Software assurance terms used across the nrc-nuclear chapters |
| nrc-nuclear | cheatsheet.md (support file) | Decision rules routing software assurance questions to the right nrc-nuclear chapter |
| nrc-btp-7-18-plc | ch01-plc-role-in-safety-ic.md | What BTP 7-18 Rev. 6 is for in digital safety I&C, as orientation from the listing-page pin |
| nrc-btp-7-18-plc | ch04-commercial-dedication-touchpoints.md | Commercial-dedication questions this pack owns, with no invented dedication procedure |
| nrc-btp-7-18-plc | ch05-failure-modes-staff-eye.md | Staff-eye failure-mode questions as a review lens, not a test procedure |
| nrc-btp-7-18-plc | ch07-anti-patterns.md | Pack-use failures: quoting the BTP, citing unread sections, treating IEEE text as in-pack |
| nrc-btp-7-18-plc | ch08-rg-1-152-and-app-7-1-d.md | Pointers to nrc-nuclear ch09 and ch10 for RG 1.152 and Appendix 7.1-D |
| nrc-btp-7-18-plc | glossary.md (support file) | Terms this pack uses, IEEE and IEC designation only |
| nrc-btp-7-18-plc | cheatsheet.md (support file) | Edition rule, name-only rule, and which chapter owns the question |
| nrc-10cfr-part50-licensing-basis | ch01-part50-overview-and-definitions.md | Part 50 structure, license classes, and the 50.2 definitions a licensing question reaches for first |
| nrc-10cfr-part50-licensing-basis | ch04-50-54-conditions-of-licenses.md | 50.54 standing license conditions: quality program, operators, emergency plans, security, insurance |
| nrc-10cfr-part50-licensing-basis | ch05-50-59-changes-tests-experiments.md | 50.59 no-amendment change lane: definitions, two-condition gate, and eight screening criteria |
| nrc-10cfr-part50-licensing-basis | ch06-appendix-a-gdc-overview.md | Appendix A General Design Criteria as an index: six groups, criteria numbers and titles |
| nrc-10cfr-part50-licensing-basis | ch07-appendix-b-pointer.md | Appendix B pointer: scope sentence and the 50.34 and 50.54 hooks, criteria bodies left to the QA pack |
| nrc-10cfr-part50-licensing-basis | glossary.md (support file) | Licensing-basis terms this pack uses, keyed to the eCFR slices |
| nrc-10cfr-part50-licensing-basis | cheatsheet.md (support file) | Which chapter owns the question, the pin rule, and the licensing-basis limits |
| nrc-qa-rg-1-28 | ch07-licensing-hooks-part-50-52.md | QA program description in Part 50 and Part 52 license applications and the 50.54(a) license condition |
| nrc-risk-informed-rg-1-174 | ch07-implementation-monitoring-and-staff-review.md | Implementation and monitoring after decision and staff review framing at orientation level |
| nrc-cyber-rg-5-71 | ch07-the-part-73-shape-and-staff-review.md | Where 73.54 and RG 5.71 sit for civil power reactors; program documentation and staff review framing at framework level |
| nrc-accident-monitoring-rg-1-97 | ch07-regulatory-frame-and-staff-review.md | Regulatory frame and staff review orientation; specific variables and design detail directed to the guide; NUREG-0700 and IEEE 497 named only |
| nrc-10cfr-part52-col | ch01-part52-frame-and-licensing-actions.md | Part 52 purpose and subpart map, general-provisions slice, and the Part 50 two-step contrast |
| nrc-10cfr-part52-col | ch02-early-site-permits-subpart-a.md | Early site permit contents and 52.39 finality; site redress and LWA hooks named only |
| nrc-10cfr-part52-col | ch03-design-certifications-subpart-b.md | Standard design certification shape and 52.63 finality; design-specific appendices named only |
| nrc-10cfr-part52-col | ch04-combined-licenses-subpart-c-and-itaac.md | Combined license contents (52.79), 52.97 finality, ITAAC during construction (52.99) and closure (52.103) |
| nrc-10cfr-part52-col | ch05-standing-mechanics-amendments-variances-52-98.md | 52.98 and the exemption and variance hooks at orientation level; 50.59 named as Part 50 pack territory |
| nrc-10cfr-part52-col | ch06-rg-1-206-rev-1-applications-guide.md | RG 1.206 Rev 1 pin orientation only (ML18131A181, FR 2018-22262); guide PDF body not captured |
| nrc-10cfr-part52-col | ch07-manufacturing-licenses-subpart-f-and-finality.md | Manufacturing licenses and the finality pattern collected across subparts; staff-review shape at framework level |
| nrc-10cfr-part52-col | glossary.md (support file) | Terms the Part 52 pack uses, synthesized from the covered slices |
| nrc-10cfr-part52-col | cheatsheet.md (support file) | Which chapter owns a Part 52 question, the pin rules, thin classes, and not-advice limits |
| nrc-non-lwr-pdc-rg-1-232 | ch01-rg-1-232-scope-purpose-and-regulatory-foundation.md | RG 1.232 frame: scope, purpose, and regulatory foundation for developing non-LWR principal design criteria |
| nrc-non-lwr-pdc-rg-1-232 | ch02-non-lwr-pdc-adaptation-framework.md | Adaptation framework: how the GDC baseline becomes non-LWR principal design criteria |
| nrc-non-lwr-pdc-rg-1-232 | ch03-sfr-dc-sodium-cooled-fast-reactor-criteria.md | SFR-DC family orientation: sodium-cooled fast reactor criteria at family level, no criterion text |
| nrc-non-lwr-pdc-rg-1-232 | ch04-mhtgr-dc-modular-high-temperature-gas-cooled-criteria.md | MHTGR-DC family orientation: modular high-temperature gas-cooled criteria at family level, no criterion text |
| nrc-non-lwr-pdc-rg-1-232 | ch05-msr-dc-molten-salt-reactor-criteria.md | MSR-DC family orientation: molten salt reactor criteria at family level, no criterion text |
| nrc-non-lwr-pdc-rg-1-232 | ch06-functional-containment-and-mechanistic-source-term.md | Functional containment and mechanistic source term orientation for PDC framing, no numeric values |
| nrc-non-lwr-pdc-rg-1-232 | ch07-cross-pack-neighbours-and-limits.md | Neighbours and limits: Part 50, Part 52, RG 1.233, and TICAP named only, not-advice closer |
| nrc-non-lwr-pdc-rg-1-232 | glossary.md (support file) | Terms the RG 1.232 pack uses, synthesized from the covered orientation notes |
| nrc-non-lwr-pdc-rg-1-232 | cheatsheet.md (support file) | Which chapter owns a non-LWR PDC question, the pin rule, and not-advice limits |
| nrc-non-lwr-ticap-rg-1-233 | ch01-rg-1-233-scope-purpose-and-lmp-relationship.md | RG 1.233 frame: scope, purpose, and LMP relationship with pin facts and pack map |
| nrc-non-lwr-ticap-rg-1-233 | ch02-technology-inclusive-risk-informed-performance-based-framework.md | Technology-inclusive risk-informed performance-based framework overview at outline depth |
| nrc-non-lwr-ticap-rg-1-233 | ch03-selection-of-licensing-basis-events.md | Licensing basis event selection: AOO DBE BDBE families and LMP event classes named only |
| nrc-non-lwr-ticap-rg-1-233 | ch04-safety-classification-of-sscs.md | SSC safety classification families and special treatment at definition depth, no numeric values |
| nrc-non-lwr-ticap-rg-1-233 | ch05-defense-in-depth-adequacy-evaluation.md | Defense-in-depth adequacy: plant capability and programmatic faces at outline depth |
| nrc-non-lwr-ticap-rg-1-233 | ch06-content-of-application-and-pdc-integration.md | Application content orientation and PDC integration: TICAP name and purpose only |
| nrc-non-lwr-ticap-rg-1-233 | ch07-cross-pack-neighbours-and-limits-ticap.md | Neighbours and limits: sibling packs named in prose only, not-advice closer |
| nrc-non-lwr-ticap-rg-1-233 | glossary.md (support file) | Terms the RG 1.233 pack uses, synthesized from the covered orientation notes |
| nrc-non-lwr-ticap-rg-1-233 | cheatsheet.md (support file) | Which chapter owns a non-LWR licensing basis methodology question, the pin rule, and not-advice limits |
| nrc-part21-defect-reporting | ch01-part21-purpose-scope-and-regulatory-foundation.md | Part 21 purpose, scope, and regulatory foundation from 21.1 and 21.2 with both pins |
| nrc-part21-defect-reporting | ch02-definitions-21-3-defect-deviation-and-dedication.md | 21.3 definitions vocabulary with the defect and deviation distinction |
| nrc-part21-defect-reporting | ch03-evaluation-and-notification-21-21.md | 21.21 evaluation and notification duty flow |
| nrc-part21-defect-reporting | ch04-procurement-documents-21-31-and-supplier-flow-down.md | 21.31 procurement documents and supplier flow-down with dedication as the 21.3 acceptance process |
| nrc-part21-defect-reporting | ch05-rg-1-234-rev1-role-and-revision-history.md | RG 1.234 Rev 1 role and revision history from pin facts only |
| nrc-part21-defect-reporting | ch06-posting-inspections-and-records.md | 21.6 posting, 21.41 inspections, and 21.51 records duty classes |
| nrc-part21-defect-reporting | ch07-enforcement-interfaces-and-limits.md | 21.61 and 21.62 enforcement categories with interfaces named in prose and pack limits |
| nrc-part21-defect-reporting | glossary.md (support file) | Synthesized definitions keyed to chapters |
| nrc-part21-defect-reporting | cheatsheet.md (support file) | Chapter ownership, pin rules, section map, thin classes, and honest fallback wording |
| nrc-srp-intro-review-process | ch01-purpose-background-and-objectives-of-the-srp.md | SRP purpose, background timeline, and objectives with Part 50 and Part 52 review families named at orientation depth under the single Introduction pin |
| nrc-srp-intro-review-process | ch02-scope-of-review-applications-and-amendments.md | Scope of review as an audit of applicant analysis with depth set up front, covering initial applications and amendments and naming scoping inputs once |
| nrc-srp-intro-review-process | ch03-deviations-from-the-srp.md | Applicant duty to identify differences from the SRP under 50.34(h) and Part 52 analogues, evaluated by staff rather than judged here |
| nrc-srp-intro-review-process | ch04-organization-of-the-srp-section-template-i-vi.md | Six-part SRP section template I to VI at role depth with review responsibilities and assembly of evaluation findings into the safety evaluation report |
| nrc-srp-intro-review-process | ch05-maintenance-revision-model-and-2007-changes.md | Section-wise maintenance and citation rule with the March 2007 Specific Changes record, Part 2 named only, and an honest fallback |
| nrc-srp-intro-review-process | glossary.md (support file) | Synthesized definitions keyed to chapters |
| nrc-srp-intro-review-process | cheatsheet.md (support file) | Chapter ownership, pin rule, section map, section-wise citation rule, thin classes, and honest fallback wording |
| nrc-srp-ch7-ic-overview | ch01-srp-chapter-7-identity-and-7-0-overview.md | Chapter 7 identity and section-wise inventory, 7.0 overview review process role, Rev. 7 ML16020A049 via FR 2016-20873. |
| nrc-srp-ch7-ic-overview | ch02-srp-7-1-introduction-role.md | 7.1 framing introduction role, Rev. 6 ML16020A050, organization detail stays in section. |
| nrc-srp-ch7-ic-overview | ch03-srp-7-0-a-digital-ic-review-process.md | 7.0-A review-process companion role for digital systems, Rev. 6 ML16019A085, BTP-depth material named only. |
| nrc-srp-ch7-ic-overview | ch04-srp-7-1-a-criteria-appendix-role.md | 7.1-A subject-and-role only, Rev. 6 ML16019A088, no criterion or guideline value packaged. |
| nrc-srp-ch7-ic-overview | ch05-chapter-7-maintenance-model-and-boundaries.md | Section-wise citation rule, fence-out records named only, no whole-book or whole-chapter revision. |
| nrc-srp-ch7-ic-overview | glossary.md (support file) | Synthesized definitions keyed to chapters. |
| nrc-srp-ch7-ic-overview | cheatsheet.md (support file) | Chapter-ownership, slice map, pin rule, citation rule, thin classes, honest fallback wording. |
| nrc-part73-physical-security-overview | ch01-part-73-identity-and-subpart-map.md | Part 73 identity and subpart map A through J plus T, civil slice inventory, 73.1 purpose and scope role, eCFR issue date pin. |
| nrc-part73-physical-security-overview | ch02-protection-objectives-roles.md | 73.20 general performance objective, 73.50 licensed activities, 73.55 power-reactor radiological sabotage, 73.100 technology-inclusive, roles only. |
| nrc-part73-physical-security-overview | ch03-access-authorization-family.md | 73.56 personnel access authorization, 73.120 commercial program, 73.58 safety/security interface, roles only. |
| nrc-part73-physical-security-overview | ch04-cyber-and-notifications.md | 73.110 technology-inclusive digital-systems role with RG 5.71 neighbour named only, 73.54 named only, Subpart T notifications family roles. |
| nrc-part73-physical-security-overview | ch05-maintenance-model-and-boundaries.md | Current-eCFR citation rule, safeguards boundary named once, fence-out records named once, no invented revision number. |
| nrc-part73-physical-security-overview | glossary.md (support file) | Synthesized definitions keyed to chapters. |
| nrc-part73-physical-security-overview | cheatsheet.md (support file) | Chapter-ownership, slice map, pin rule, citation rule, thin classes, honest fallback wording. |
| nrc-transient-analysis-rg-1-203 | ch01-rg-1-203-identity-and-scope.md | RG 1.203 identity and scope, Rev. 0 ML053500170 via 71 FR 6794, regulatory basis named only |
| nrc-transient-analysis-rg-1-203 | ch02-evaluation-model-expectations.md | Evaluation-model expectations at role depth, guide body not captured |
| nrc-transient-analysis-rg-1-203 | ch03-model-development-and-assessment-roles.md | Development and assessment roles, NRC staff review named as SRP 15.0.2 subject |
| nrc-transient-analysis-rg-1-203 | ch04-grandfathering-and-srp-15-0-2-pairing.md | Grandfathering at recorded depth, SRP 15.0.2 pairing one statement |
| nrc-transient-analysis-rg-1-203 | ch05-history-and-citation-record.md | Draft lineage at history depth, Rev. 0 citation rule, neighbours named only |
| nrc-transient-analysis-rg-1-203 | glossary.md (support file) | Synthesized definitions keyed to chapters |
| nrc-transient-analysis-rg-1-203 | cheatsheet.md (support file) | Chapter-ownership, pin rule, citation rule, thin classes, honest fallback wording |
| nrc-srp-ch15-accident-analysis | ch01-ch15-identity-and-slice-inventory.md | Chapter 15 identity and 15.0 overview slice inventory, sections 15.1 through 15.10 named only |
| nrc-srp-ch15-accident-analysis | ch02-alternative-source-terms-role.md | Section 15.0.1 alternative source terms role at section-role depth, section body not captured |
| nrc-srp-ch15-accident-analysis | ch03-review-of-transient-and-accident-analysis-methods.md | Section 15.0.2 methods review role and RG 1.203 pairing at one-statement depth |
| nrc-srp-ch15-accident-analysis | ch04-advanced-reactor-role-and-draft-rev-4-pending.md | Section 15.0.3 naming role and Draft Rev. 4 pending status via FR notices, no revision content |
| nrc-srp-ch15-accident-analysis | ch05-maintenance-model-and-fence-out.md | Maintenance model and event-class fence-out, sections 15.1 through 15.10 fence records only |
| nrc-srp-ch15-accident-analysis | glossary.md (support file) | Synthesized definitions keyed to chapters |
| nrc-srp-ch15-accident-analysis | cheatsheet.md (support file) | Chapter-ownership, pin rule, slice map, citation rule, thin classes, honest fallback wording |
| nrc-seismic-rg-1-208 | ch01-rg-1-208-identity-and-scope.md | RG 1.208 identity and scope, Rev. 0 March 2007 ML070310619 via live Division 1 listing, regulatory basis named only |
| nrc-seismic-rg-1-208 | ch02-performance-based-approach-role.md | Performance-based approach role defining ground motion toward target performance goal, no criteria or targets |
| nrc-seismic-rg-1-208 | ch03-earthquake-ground-motion-role.md | Earthquake ground motion role as design input definition, no spectra frequencies or parameters |
| nrc-seismic-rg-1-208 | ch04-periodic-review-and-replacement.md | Periodic review record and RG 1.165 replacement lineage at history depth only |
| nrc-seismic-rg-1-208 | ch05-citation-record-and-neighbours.md | Citation rule and neighbour ownership at naming depth, honest fallback wording |
| nrc-seismic-rg-1-208 | glossary.md (support file) | Synthesized definitions keyed to chapters |
| nrc-seismic-rg-1-208 | cheatsheet.md (support file) | Chapter-ownership, pin rule, role map, citation rule, thin classes, honest fallback wording |
| nrc-seismic-rg-1-60-family | ch01-family-identity-and-membership.md | RG 1.60 design response spectra family identity and membership, three recorded pins with Federal Register anchors, role orientation only |
| nrc-seismic-rg-1-60-family | ch02-rg-1-60-spectra-role.md | RG 1.60 Rev. 2 July 2014 ML13210A432 design response spectra role, no spectra values or parameters |
| nrc-seismic-rg-1-60-family | ch03-rg-1-61-damping-role.md | RG 1.61 Rev. 2 December 2023 ML23284A272 damping values role, no damping numbers or method content |
| nrc-seismic-rg-1-60-family | ch04-rg-1-92-modal-combination-role.md | RG 1.92 Rev. 3 October 2012 ML12220A043 modal combination role, no equations rule tables or criteria |
| nrc-seismic-rg-1-60-family | ch05-family-citation-record-and-neighbours.md | Family citation record and neighbour ownership at naming depth, honest fallback wording |
| nrc-seismic-rg-1-60-family | glossary.md (support file) | Synthesized definitions keyed to chapters |
| nrc-seismic-rg-1-60-family | cheatsheet.md (support file) | Chapter-ownership, pin rule, role map, citation rule, thin classes, honest fallback wording |

## 4. Quality Assurance Criteria

| Pack | Chapter | Why it fits / one-line value |
|---|---|---|
| nrc-qa-rg-1-28 | ch01-rg-1-28-role-and-app-b.md | RG 1.28 Rev 6 role: what the guide endorses for design and construction QA programs and how it relates to Appendix B |
| nrc-qa-rg-1-28 | ch02-app-b-to-nqa-1-bridge.md | Appendix B eighteen criteria as a names-only orientation list and how NQA-1 Part I requirements map onto them |
| nrc-qa-rg-1-28 | ch03-nqa-1-edition-pathway.md | The three NQA-1 editions Rev 6 endorses, named with owner ASME only and no standard text |
| nrc-qa-rg-1-28 | ch04-part-i-vs-part-ii.md | Part I and Part II requirements shape as RG 1.28 Rev 6 endorses them, described from NRC discussion only |
| nrc-qa-rg-1-28 | ch05-clarifications-and-positions.md | How RG 1.28 Rev 6 clarifications and regulatory positions condition the NQA-1 endorsement |
| nrc-qa-rg-1-28 | ch06-commercial-grade-nei-14-05a.md | NEI 14-05A Rev 1 name hook: accreditation in lieu of commercial grade surveys for laboratory calibration and test services |
| nrc-qa-rg-1-28 | glossary.md (support file) | QA program criteria terms this pack uses, keyed to the RG 1.28 Rev 6 orientation chapters |
| nrc-qa-rg-1-28 | cheatsheet.md (support file) | Which chapter owns the QA criteria question, the pin rule, and the not-advice limits |
| nrc-app-b-criteria | ch01-appendix-b-frame-and-18-criteria-map.md | Appendix B frame, introduction and QA definition, activities-affecting-quality scope, and the eighteen-criteria map |
| nrc-app-b-criteria | ch02-criteria-i-ii-organization-and-program.md | Criteria I to II: Organization and Quality Assurance Program as reference-note lookups |
| nrc-app-b-criteria | ch03-criteria-iii-vii-design-procurement-document-control.md | Criteria III to VII: design control, procurement documents, instructions, document control, purchased items control |
| nrc-app-b-criteria | ch04-criteria-viii-xii-material-process-inspection-test.md | Criteria VIII to XII: material identification, special processes, inspection, test control, measuring equipment |
| nrc-app-b-criteria | ch05-criteria-xiii-xviii-handling-status-corrective-action-records-audits.md | Criteria XIII to XVIII: handling and storage, status, nonconforming material, corrective action, records, audits |
| nrc-app-b-criteria | ch06-appendix-b-neighbours-and-limits.md | Neighbours and limits: RG 1.28 and NQA-1 named only, lookup boundary and thin classes |
| nrc-app-b-criteria | glossary.md (support file) | Terms the Appendix B pack uses, synthesized from the covered criteria |
| nrc-app-b-criteria | cheatsheet.md (support file) | Which chapter owns a criterion question, the pin rule, thin classes, and not-advice limits |

## 5. Risk-Informed Decisionmaking

| Pack | Chapter | Why it fits / one-line value |
|---|---|---|
| nrc-risk-informed-rg-1-174 | ch01-rg-1-174-role-and-scope.md | RG 1.174 Rev. 3 role and scope: using PRA in risk-informed decisions on plant-specific licensing basis changes, pinned ML17317A256 |
| nrc-risk-informed-rg-1-174 | ch02-integrated-decisionmaking-framework.md | Integrated decisionmaking framework and the four stages, with PRA insights weighed beside defense-in-depth and safety margins |
| nrc-risk-informed-rg-1-174 | ch03-engineering-analysis-and-risk-metrics.md | Engineering analysis orientation; ΔCDF and ΔLERF named as the guide's change-in-risk metrics only, numeric tables stay in the guide |
| nrc-risk-informed-rg-1-174 | ch04-licensing-basis-and-50-59-connection.md | Licensing basis connection: the carried 50.59 two-limb gate, minimal-increase wording, and FSAR as updated baseline, orientation only |
| nrc-risk-informed-rg-1-174 | ch05-defense-in-depth-and-safety-margins.md | Defense-in-depth, safety margins, and performance-based consideration as framework considerations through the change |
| nrc-risk-informed-rg-1-174 | ch06-uncertainty-and-pra-adequacy-hooks.md | Uncertainty and PRA technical adequacy as named considerations; RG 1.200 Rev 3 and NUREG-1855 name hooks, no criteria or methods |
| nrc-risk-informed-rg-1-174 | glossary.md (support file) | Risk-informed decisionmaking terms this pack uses, keyed to the RG 1.174 Rev. 3 orientation chapters |
| nrc-risk-informed-rg-1-174 | cheatsheet.md (support file) | Which chapter owns the risk-informed change question, the pin rule, and the no-numeric-value limits |
| nrc-pra-adequacy-rg-1-200 | ch01-rg-1-200-frame-and-adequacy-question.md | RG 1.200 frame and the adequacy question: acceptability of PRA results for risk-informed activities, pin facts and pack map |
| nrc-pra-adequacy-rg-1-200 | ch02-adequacy-relative-to-the-application.md | Adequacy relative to the application: a judgement scoped to the named use, never a blanket verdict |
| nrc-pra-adequacy-rg-1-200 | ch03-endorsed-pra-standard-hook.md | Endorsed PRA standard hook: ASME/ANS RA-Sa-2009 designation and Rev. 3 endorsement fact only, no standard text |
| nrc-pra-adequacy-rg-1-200 | ch04-adequacy-questions-for-an-application.md | Adequacy questions for an application: what the PRA covers, what it leaves out, and whether scope matches the use |
| nrc-pra-adequacy-rg-1-200 | ch05-pra-results-in-risk-informed-decisions.md | PRA results in risk-informed decisions: one input weighed with defense-in-depth and safety margins |
| nrc-pra-adequacy-rg-1-200 | ch06-rg-1-200-neighbours-and-limits.md | Neighbours and limits: RG 1.174 named in prose, NUREG-1855 and SRP Chapter 19 named only, anti-scope closer |
| nrc-pra-adequacy-rg-1-200 | glossary.md (support file) | Terms the RG 1.200 pack uses, synthesized from the covered adequacy statements |
| nrc-pra-adequacy-rg-1-200 | cheatsheet.md (support file) | Which chapter owns an adequacy question, the pin rule, thin classes, and not-advice limits |
| nrc-pra-nureg-1855 | ch01-nureg-1855-purpose-and-place.md | NUREG-1855 purpose and place, Rev 1 single pin ML17062A466, NUREG character as staff guidance not regulation |
| nrc-pra-nureg-1855 | ch02-uncertainty-as-a-decision-consideration.md | uncertainty as a decision consideration stated once without taxonomy or method, point result read without uncertainty overstates the analysis |
| nrc-pra-nureg-1855 | ch03-pairing-with-rg-1-174-decisionmaking.md | pairing with RG 1.174 decision framework at framework depth, FR 2018-01901 cross-cites ML17062A466, no neighbour principle restated |
| nrc-pra-nureg-1855 | ch04-pairing-with-rg-1-200-technical-adequacy.md | pairing with RG 1.200 technical adequacy as a distinct question behind the same PRA input, no adequacy criterion restated |
| nrc-pra-nureg-1855 | ch05-revision-history-and-citation-record.md | revision history dates and accessions only, Volume 1 historical, Volume 2 never published, cite Rev 1 with ML17062A466 and one-word Decisionmaking |
| nrc-pra-nureg-1855 | ch06-neighbours-interfaces-and-limits.md | neighbour ownership in prose, Chapter 19 named only, three-family picture and limits with honest fallback |
| nrc-pra-nureg-1855 | glossary.md (support file) | synthesized definitions keyed to chapters |
| nrc-pra-nureg-1855 | cheatsheet.md (support file) | chapter-ownership, pin rule, citation record, three-pack pairing map, thin classes, honest fallback wording |
| nrc-srp-ch19-pra | ch01-pra-and-severe-accident-evaluation-new-reactors.md | Chapter 19 identity and section-wise inventory, 19.0 role for new-reactor PRA and severe-accident evaluation, Final Rev. 3 ML15089A068 via FR 2016-02564. |
| nrc-srp-ch19-pra | ch02-determining-pra-technical-adequacy.md | 19.1 role determining PRA technical adequacy for risk-informed activities, Rev. 3 ML12193A107 via FR 2012-23347, pairing with RG 1.200 and NUREG-1855 named only. |
| nrc-srp-ch19-pra | ch03-risk-information-licensing-basis-changes.md | 19.2 role for risk information in permanent licensing-basis changes, Initial Issuance ML071700658, pairing with RG 1.174 named only. |
| nrc-srp-ch19-pra | ch04-loss-of-large-areas-guidance.md | 19.4 severe-accident strategies role for loss of large areas, Rev. 0 ML13316B202. |
| nrc-srp-ch19-pra | ch05-maintenance-model-and-chapter-boundaries.md | Section-wise citation rule, fence-out records 19.3 and 19.5 named only, no whole-book or whole-chapter revision. |
| nrc-srp-ch19-pra | glossary.md (support file) | Synthesized definitions keyed to chapters. |
| nrc-srp-ch19-pra | cheatsheet.md (support file) | Chapter-ownership, slice map, pin rule, citation rule, thin classes, honest fallback wording. |

## 6. Cyber Security Programs

| Pack | Chapter | Why it fits / one-line value |
|---|---|---|
| nrc-cyber-rg-5-71 | ch01-rg-5-71-role-and-scope.md | RG 5.71 Rev. 1 role and scope: cyber security programs for nuclear power reactors, pinned ML22258A204, guide character orientation |
| nrc-cyber-rg-5-71 | ch02-10-cfr-73-54-the-regulation.md | 10 CFR 73.54 at orientation level from public eCFR text; protection goal stated without control detail; named-site programs named out |
| nrc-cyber-rg-5-71 | ch03-cyber-security-program-shape.md | Graded, defense-in-depth program shape; defensive controls named as categories only, no product or tuning guidance |
| nrc-cyber-rg-5-71 | ch04-defensive-architecture-and-defense-in-depth.md | Defensive architecture as mutually reinforcing defensive layers and controls across the systems and networks the regulation covers |
| nrc-cyber-rg-5-71 | ch05-cyber-security-versus-sdoe-contrast.md | Cyber program versus RG 1.152 SDOE contrast from carried nrc-nuclear fence facts; which side of the fence a question belongs to |
| nrc-cyber-rg-5-71 | ch06-program-lifecycle-and-periodic-review.md | Program lifecycle elements: establish, implement, monitor, sustain, and reassess; change concerns named without tactic detail |
| nrc-cyber-rg-5-71 | glossary.md (support file) | Cyber security program terms this pack uses, keyed to the RG 5.71 Rev. 1 and 73.54 orientation chapters |
| nrc-cyber-rg-5-71 | cheatsheet.md (support file) | Which chapter owns the cyber program question, the pin rules, and the sensitive-content limits |

## 7. Accident Monitoring

| Pack | Chapter | Why it fits / one-line value |
|---|---|---|
| nrc-accident-monitoring-rg-1-97 | ch01-rg-1-97-role-and-scope.md | RG 1.97 Rev. 5 role and scope: accident monitoring instrumentation criteria, oriented as control-room operator information during and after accidents |
| nrc-accident-monitoring-rg-1-97 | ch02-revision-history-and-the-rev-5-pin.md | Revision history at pin level: Rev. 5 current (ML18136A762), DG-1335 issued as final Rev. 5, Rev. 4 predecessor, older Type and Category schemes |
| nrc-accident-monitoring-rg-1-97 | ch03-variables-and-selection-criteria.md | The guide frames which variables are monitored and selection criteria; severe-accident-management-guideline variables named as a Rev. 5 addition; variable lists named out |
| nrc-accident-monitoring-rg-1-97 | ch04-categorization-and-design-criteria.md | Design criteria and categorization of monitored variables at framework level; category labels and design detail live in the guide; no how-to |
| nrc-accident-monitoring-rg-1-97 | ch05-ieee-497-2016-endorsement-hook.md | Rev. 5 endorsement of IEEE Std 497-2016 with exceptions and clarifications; the standard is named only and its text is not packaged |
| nrc-accident-monitoring-rg-1-97 | ch06-applicability-and-licensing-basis.md | Applicability orientation: technology-neutral, Part 52 language, and the governing revision read from the plant licensing record |
| nrc-accident-monitoring-rg-1-97 | glossary.md (support file) | Accident monitoring terms this pack uses, keyed to the RG 1.97 Rev. 5 orientation chapters |
| nrc-accident-monitoring-rg-1-97 | cheatsheet.md (support file) | Which chapter owns the accident monitoring question, the pin rule, and the named-only limits |

## 8. Fire Protection Programs

| Pack | Chapter | Why it fits / one-line value |
|---|---|---|
| nrc-fire-rg-1-189 | ch01-rg-1-189-scope-regulatory-basis-and-program-goals.md | RG 1.189 frame: scope, regulatory basis, and program goals with pin facts and pack map |
| nrc-fire-rg-1-189 | ch02-fire-hazards-analysis-and-fire-defense-in-depth.md | Fire hazards analysis and fire defense-in-depth doctrine at orientation depth |
| nrc-fire-rg-1-189 | ch03-fire-prevention-combustible-and-ignition-controls.md | Fire prevention orientation: combustible and ignition controls named only, no design values |
| nrc-fire-rg-1-189 | ch04-fire-detection-and-suppression-systems.md | Fire detection and suppression systems orientation, no design or layout values |
| nrc-fire-rg-1-189 | ch05-post-fire-safe-shutdown-capability-and-circuit-analysis.md | Post-fire safe shutdown capability and circuit analysis concepts, no plant verdicts |
| nrc-fire-rg-1-189 | ch06-alternative-and-dedicated-shutdown-and-post-fire-procedures.md | Alternative and dedicated shutdown with post-fire procedures as human half, no feasibility verdicts |
| nrc-fire-rg-1-189 | ch07-cross-pack-interfacing-nfpa-signpost-boundary-and-limits.md | Cross-pack interfacing with NFPA signpost boundary and limits, not-advice closer |
| nrc-fire-rg-1-189 | glossary.md (support file) | Terms the RG 1.189 pack uses, synthesized from the covered orientation notes |
| nrc-fire-rg-1-189 | cheatsheet.md (support file) | Which chapter owns a fire protection question, the pin rule, and not-advice limits |

## 9. Human Factors & HSI

| Pack | Chapter | Why it fits / one-line value |
|---|---|---|
| nrc-hsi-nureg-0700 | ch01-nureg-0700-scope-purpose-and-hfe-review-process.md | NUREG-0700 frame: scope, purpose, and HFE review process with pin facts and pack map |
| nrc-hsi-nureg-0700 | ch02-basic-hsi-elements-displays-and-interaction.md | Basic HSI elements, displays, and interaction at orientation depth |
| nrc-hsi-nureg-0700 | ch03-control-and-automation-systems-alarms-and-soft-controls.md | Control and automation systems including alarms and soft controls orientation |
| nrc-hsi-nureg-0700 | ch04-computer-based-procedures-and-communications.md | Computer-based procedures and communications orientation |
| nrc-hsi-nureg-0700 | ch05-workstations-local-control-stations-and-workplace-design.md | Workstations, local control stations, and workplace design orientation |
| nrc-hsi-nureg-0700 | ch06-maintainability-degraded-hsi-conditions-and-integration.md | Maintainability, degraded HSI conditions, and integration orientation |
| nrc-hsi-nureg-0700 | ch07-cross-pack-interfacing-accident-monitoring-boundary-and-limits.md | Cross-pack interfacing with accident monitoring boundary and limits, not-advice closer |
| nrc-hsi-nureg-0700 | glossary.md (support file) | Terms the NUREG-0700 pack uses, synthesized from the covered orientation notes |
| nrc-hsi-nureg-0700 | cheatsheet.md (support file) | Which chapter owns an HSI design review question, the pin rule, and not-advice limits |
