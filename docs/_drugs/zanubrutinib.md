---
layout: default
title: Zanubrutinib
parent: Model Prediction Only (L5)
nav_order: 788
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
description: "Zanubrutinib: predicted new indication Myeloid leukaemia (evidence level L5). Approved use: Mantle cell lymphoma, B-cell neoplasm, lymphosarcoma"
monitor_inn: "Zanubrutinib"
predicted_indications: ["myeloid leukemia", "vertebral anomalies and variable endocrine and T-cell dysfunction", "ganglioneuroblastoma (disease)", "retroperitoneal neoplasm", "Ewing sarcoma", "neuroblastoma"]
---

# Zanubrutinib
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
{: .fs-6 .fw-300 }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

<div id="pharmacist" markdown="1">

## Pharmacist Assessment Report

</div>

## Zanubrutinib: From Mantle Cell Lymphoma and B-Cell Malignancies to Myeloid Leukaemia
{: .text-alpha }

## One-Sentence Summary

Zanubrutinib is an oral Bruton tyrosine kinase (BTK) inhibitor, originally used for mantle cell lymphoma and other B-cell malignancies.
The TxGNN model predicts it may be effective for **myeloid leukaemia**, but there is **1 clinical trial** (a Phase 1 study with weak relevance) and **no publications** that directly study zanubrutinib in this disease.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Mantle cell lymphoma, B-cell neoplasm, lymphosarcoma (the ARTG record compiled for this report carries no indication text) |
| Predicted New Indication | Myeloid leukaemia |
| TxGNN Prediction Score | 0.9965 |
| Evidence Level | L5 (mechanistic rationale only; no direct clinical studies in myeloid leukaemia) |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for zanubrutinib: "Zanubrutinib is a small-molecule inhibitor of Bruton's tyrosine kinase (BTK). Zanubrutinib forms a covalent bond with a cysteine residue in the BTK active site, leading to inhibition of BTK activity. BTK is a signaling molecule of the B-cell antigen receptor (BCR) and cytokine receptor pathways." ([DailyMed: Brukinsa (zanubrutinib) prescribing information, BeOne Medicines USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3e08fe23-d70e-424c-bc51-1222e320f902), label version 2026-09-04; accessed 2026-11-19.) Zanubrutinib is a selective, covalent BTK inhibitor. BTK is a core part of B-cell receptor signalling, and this is why the drug works in B-cell cancers such as mantle cell lymphoma, chronic lymphocytic leukaemia (CLL) and Waldenström macroglobulinaemia.

BTK is also expressed in myeloid-lineage cells, where it contributes to B-cell receptor, Toll-like receptor and chemokine signalling. This gives a biological rationale for the model's prediction.

However, the link is indirect. The publications retrieved concern zanubrutinib in CLL/SLL, mantle cell lymphoma and Waldenström macroglobulinaemia, not myeloid leukaemia. The only trial found tests a different drug (PRT2527, a CDK9 inhibitor), with zanubrutinib as one possible combination partner in a B-cell malignancy setting. The high TxGNN score is not backed by direct clinical evidence.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT05665530](https://clinicaltrials.gov/study/NCT05665530) | Phase 1 | Completed | 86 | Dose-escalation study of PRT2527 (CDK9 inhibitor) alone or combined with zanubrutinib or venetoclax in relapsed/refractory haematologic malignancies. Results are not summarised in the data compiled. Relevance to myeloid leukaemia is weak. |

## Literature Evidence

None of the publications below studies zanubrutinib in myeloid leukaemia. They cover related B-cell diseases and general safety.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [39647999](https://pubmed.ncbi.nlm.nih.gov/39647999/) | 2025 | RCT (Phase 3) | J Clin Oncol | SEQUOIA 5-year follow-up: zanubrutinib vs bendamustine plus rituximab in treatment-naive CLL/SLL |
| [36400069](https://pubmed.ncbi.nlm.nih.gov/36400069/) | 2023 | Cohort (Phase 2) | Lancet Haematol | Zanubrutinib in B-cell malignancies intolerant of earlier BTK inhibitors |
| [40334067](https://pubmed.ncbi.nlm.nih.gov/40334067/) | 2025 | Cohort | Blood Adv | Updated results: zanubrutinib well tolerated and effective in CLL/SLL patients intolerant of ibrutinib/acalabrutinib |
| [40829104](https://pubmed.ncbi.nlm.nih.gov/40829104/) | 2026 | Cohort | Blood Adv | Pooled analysis of zanubrutinib in CLL/SLL with del(17p) and/or TP53 mutation (N = 301) |
| [34959482](https://pubmed.ncbi.nlm.nih.gov/34959482/) | 2021 | Review | Pharmaceutics | Tyrosine kinase inhibitors in chronic leukaemias (CML and CLL) |
| [36402930](https://pubmed.ncbi.nlm.nih.gov/36402930/) | 2023 | Review | Leukemia | BTK inhibitors in Waldenström macroglobulinaemia |
| [37150651](https://pubmed.ncbi.nlm.nih.gov/37150651/) | 2023 | Cohort | Clin Lymphoma Myeloma Leuk | Hepatitis B reactivation in patients receiving BTK inhibitors, including zanubrutinib |
| [42192981](https://pubmed.ncbi.nlm.nih.gov/42192981/) | 2026 | Review | Cancers | BTK inhibitors in CLL: selectivity, hypogammaglobulinaemia and infection risk |
| [36325357](https://pubmed.ncbi.nlm.nih.gov/36325357/) | 2022 | Case report | Front Immunol | Rare coexistence of Waldenström macroglobulinaemia and B-cell ALL; not efficacy evidence |

<!-- review:begin au-lt-20261225-zanubrutinib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Zanubrutinib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT04170283](https://clinicaltrials.gov/study/NCT04170283) | A Study to Evaluate Long-term Safety of Zanubrutinib Regimens in Participants With B-Cell Malignancies Who Participated in BeiGene Parent Studies of Z… | Phase 3 | Active Not Recruiting | 955 | Paratus Clinical Research Woden · Concord Repatriation General Hospital · Border Medical Oncology and 23 more site(s) | 2020-01-16 – 2026-12-31 |
| [NCT05100862](https://clinicaltrials.gov/study/NCT05100862) | A Study of Zanubrutinib Plus Anti-CD20 Versus Lenalidomide Plus Rituximab in Participants With Relapsed/Refractory Follicular or Marginal Zone Lymphom… | Phase 3 | Active Not Recruiting | 799 | Concord Repatriation General Hospital · Gosford Hospital · St George Hospital and 14 more site(s) | 2022-03-10 – 2030-06 |
| [NCT03734016](https://clinicaltrials.gov/study/NCT03734016) | A Study of Zanubrutinib (BGB-3111) Versus Ibrutinib in Participants With Relapsed/Refractory Chronic Lymphocytic Leukemia | Phase 3 | Completed | 652 | Calvary Mater Newcastle · Princess Alexandra Hospital · Icon Cancer Foundation and 4 more site(s) | 2018-11-01 – 2024-02-28 |
| [NCT06073821](https://clinicaltrials.gov/study/NCT06073821) | Study of Sonrotoclax (BGB-11417) Plus Zanubrutinib (BGB-3111) Compared With Venetoclax Plus Obinutuzumab in Participants With Chronic Lymphocytic Leuk… | Phase 3 | Active Not Recruiting | 652 | Concord Repatriation General Hospital · Genesiscare North Shore · Pindara Private Hospital and 9 more site(s) | 2023-11-11 – 2032-12 |
| [NCT03336333](https://clinicaltrials.gov/study/NCT03336333) | A Study Comparing Zanubrutinib With Bendamustine Plus Rituximab in Participants With Previously Untreated CLL or SLL | Phase 3 | Active Not Recruiting | 590 | Concord Repatriation General Hospital · The Tweed Valley Hospital · Calvary Mater Newcastle and 13 more site(s) | 2017-10-31 – 2027-10-31 |
| [NCT04002297](https://clinicaltrials.gov/study/NCT04002297) | A Study to Investigate the Efficacy of Zanubrutinib Plus Rituximab Compared With Bendamustine Plus Rituximab in Adults With Previously Untreated Mantl… | Phase 3 | Active Not Recruiting | 510 | Canberra Hospital · Concord Repatriation General Hospital · The Tweed Valley Hospital and 12 more site(s) | 2019-08-20 – 2031-09-30 |
| [NCT04662255](https://clinicaltrials.gov/study/NCT04662255) | Study of BTK Inhibitor LOXO-305 Versus Approved BTK Inhibitor Drugs in Patients With Mantle Cell Lymphoma (MCL) | Phase 3 | Active Not Recruiting | 500 | The St. George Hospital · Royal Hobart Hospital · Linear Clinical Research and 2 more site(s) | 2021-04-08 – 2030-06 |
| [NCT07277231](https://clinicaltrials.gov/study/NCT07277231) | A Study to Investigate Sonrotoclax (BGB-11417) Plus Zanubrutinib (BGB-3111) Compared With Venetoclax Plus Acalabrutinib in Adults With Previously Untr… | Phase 3 | Recruiting | 500 | Blacktown Cancer and Haematology Centre · Concord Repatriation General Hospital · Princess Alexandra Hospital and 4 more site(s) | 2026-01-22 – 2031-11 |
| [NCT06742996](https://clinicaltrials.gov/study/NCT06742996) | A Study to Investigate the Efficacy and Safety of Sonrotoclax Plus Zanubrutinib Compared With Placebo Plus Zanubrutinib in Adults With Relapsed/Refrac… | Phase 3 | Recruiting | 300 | Sunshine Coast Hospital and Health Service · Box Hill Hospital · Monash Health and 2 more site(s) | 2025-03-05 – 2032-03-30 |
| [NCT02343120](https://clinicaltrials.gov/study/NCT02343120) | Study of the Safety and Pharmacokinetics of BGB-3111 in Subjects With B-Cell Lymphoid Malignancies | Phase 1/2 | Completed | 385 | Concord Repatriation General Hospital · St George Hospital · Westmead Hospital and 8 more site(s) | 2014-09-04 – 2021-03-31 |
| [NCT06697184](https://clinicaltrials.gov/study/NCT06697184) | A Study to Investigate the Safety of Novel Dose Ramp-up Schedule(s) When Initiating Sonrotoclax in Participants Treated for Blood Cancers. | Phase 1/2 | Recruiting | 258 | Blacktown Cancer and Haematology Centre · Genesiscare St Andrews · Cabrini Hospital Malvern and 3 more site(s) | 2025-01-23 – 2032-11-30 |
| [NCT03332017](https://clinicaltrials.gov/study/NCT03332017) | A Study Comparing Obinutuzumab and BGB-3111 Versus Obinutuzumab Alone in Treating R/R Follicular Lymphoma | Phase 2 | Completed | 217 | Canberra Hospital · Concord Repatriation General Hospital · Saint Vincents Hospital Sydney and 9 more site(s) | 2017-11-14 – 2024-12-27 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 25 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-zanubrutinib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 12891L | Brukinsa | Zanubrutinib | Capsule 80 mg | Valid |
| 13041J | Brukinsa | Zanubrutinib | Capsule 80 mg | Valid |
| 13616P | Brukinsa | Zanubrutinib | Capsule 80 mg | Valid |
| 13628G | Brukinsa | Zanubrutinib | Capsule 80 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-zanubrutinib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Zanubrutinib the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 80 mg | 4 |
| Brand listed on the PBS | Brukinsa | 4 |
| Ingredient(s) | Zanubrutinib | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-zanubrutinib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (BTK inhibitor), not a conventional cytotoxic |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions. Cytopenias are a recognised concern with this drug class. |
| Emetogenicity Classification | Please refer to the PI. This is an oral targeted agent. |
| Monitoring Items | Full blood count (with differential) is the main parameter. Also consider liver function and hepatitis B status, given reports of HBV reactivation with BTK inhibitors. |
| Handling Protection | Please refer to the PI and local institutional policy for oral anticancer agents |

## Safety Considerations

- **Drug Interactions**: The interaction screen returned 100 interacting drugs. The Major-level interactions in the portion reviewed include:
  - Aprepitant
  - Acetylsalicylic acid (aspirin)
  - Dexamethasone
  - Clarithromycin
  - Cobicistat
  - Deferasirox
  - Deferiprone
  - Samarium (153Sm) lexidronam
  - Ibritumomab tiuxetan
  - Tositumomab (I-131)

  Moderate-level interactions include cimetidine, miconazole, clotrimazole and several others.
- **Literature-based concerns**: The retrieved publications report hepatitis B virus reactivation with BTK inhibitors, and hypogammaglobulinaemia with increased infection risk.

Warnings and contraindications from the TGA-approved Product Information were not available. Please refer to the PI for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is high, but no direct evidence supports zanubrutinib in myeloid leukaemia. The only trial is an early-phase study of a different drug, and the literature covers B-cell diseases. The rationale for BTK signalling in myeloid cells has not been tested clinically.

**To proceed, the following is needed:**
- Preclinical or translational data showing BTK dependence in myeloid leukaemia models
- Detailed mechanism of action data
- Results and cohort details from NCT05665530, to see whether any myeloid patients were treated with zanubrutinib
- TGA-approved PI warnings and contraindications, to complete safety screening
- Consideration of other predicted indications for this drug. B-cell non-Hodgkin lymphoma (rank 9) has far stronger trial and publication support, though it largely extends the existing B-cell neoplasm label.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Brukinsa (zanubrutinib) prescribing information, BeOne Medicines USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3e08fe23-d70e-424c-bc51-1222e320f902) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

