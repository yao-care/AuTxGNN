---
layout: default
title: Panitumumab
parent: Model Prediction Only (L5)
nav_order: 545
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "Panitumumab"
predicted_indications: ["drug-induced osteoporosis", "severe nonproliferative diabetic retinopathy"]
description: "Panitumumab: predicted new indication Drug-induced osteoporosis (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Panitumumab
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Panitumumab: Drug-induced osteoporosis
{: .text-alpha }

## One-Sentence Summary

Panitumumab is an anti-EGFR monoclonal antibody, originally used to treat metastatic malignant neoplasm of the colon.
The TxGNN model predicts it may be effective for **drug-induced osteoporosis**,
but **no clinical trials and no publications** currently support this direction, so this is a computational prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Drug-induced osteoporosis |
| TxGNN Prediction Score | 0.9913 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for panitumumab: "The EGFR is a transmembrane glycoprotein that is a member of a subfamily of type I receptor tyrosine kinases, including EGFR, HER2, HER3, and HER4. EGFR is constitutively expressed in normal epithelial tissues, including the skin and hair follicle. […] Panitumumab binds specifically to EGFR on both normal and tumor cells, and competitively inhibits the binding of ligands for EGFR." ([DailyMed: Vectibix (panitumumab) prescribing information, Amgen, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e0fa4bca-f245-4d92-ae29-b0c630a315c2), label version 2026-06-23; accessed 2026-11-19.) Based on known information, panitumumab is an anti-EGFR monoclonal antibody, its use in metastatic colon cancer is established, and EGFR signalling has a theoretical link to bone metabolism.

EGFR signalling influences osteoblast differentiation and osteoclast regulation (for example, via RANKL). This gives a theoretical connection between panitumumab and bone biology. However, EGFR blockade would be expected to impair rather than protect bone formation, which runs against the direction of the predicted benefit.

The high TxGNN score (0.9913) is a computational output only. Without supporting clinical or literature evidence, and without curated mechanism data to cross-check it, the prediction should be regarded as a hypothesis with low mechanistic credibility.

The other top-ranked prediction, severe nonproliferative diabetic retinopathy (0.9905), is also L5 (model prediction only). Its score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin au-lt-20261225-panitumumab-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Panitumumab as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01001377](https://clinicaltrials.gov/study/NCT01001377) | ASPECCT: A Study of Panitumumab Efficacy and Safety Compared to Cetuximab in Patients With KRAS Wild-Type Metastatic Colorectal Cancer | Phase 3 | Completed | 1010 | Research Site | 2010-02-02 – 2017-03-07 |
| [NCT06252649](https://clinicaltrials.gov/study/NCT06252649) | Study of Sotorasib, Panitumumab and FOLFIRI Versus FOLFIRI With or Without Bevacizumab-awwb in Treatment-naïve Participants With Metastatic Colorectal… | Phase 3 | Recruiting | 450 | Chris OBrien Lifehouse · Toowoomba Hospital · Princess Alexandra Hospital and 3 more site(s) | 2024-07-17 – 2032-04-25 |
| [NCT05198934](https://clinicaltrials.gov/study/NCT05198934) | Sotorasib and Panitumumab Versus Investigator's Choice for Participants With Kirsten Rat Sarcoma (KRAS) p.G12C Mutation | Phase 3 | Completed | 160 | Chris OBrien Lifehouse · GenesisCare -North Shore (Oncology) · Westmead Hospital and 1 more site(s) | 2022-04-19 – 2026-04-14 |
| [NCT05786924](https://clinicaltrials.gov/study/NCT05786924) | Phase 1/2 Trial of S241656 in Selected RAS/MAPK Mutation- Positive Malignancies | Phase 1/2 | Recruiting | 623 | Scientia Clinical Research · Peninsula & South Eastern Haematology and Oncology Group (PASO) · Peter MacCallum Cancer Centre and 1 more site(s) | 2023-04-18 – 2028-06 |
| [NCT06820463](https://clinicaltrials.gov/study/NCT06820463) | A Study to Evaluate the Adverse Events, and Efficacy of Intravenous (IV) of Telisotuzumab Adizutecan in Combination With IV Oxaliplatin, Fluorouracil,… | Phase 2 | Recruiting | 390 | Macquarie University /ID# 271514 · Mater Misericordiae /ID# 270694 · The Queen Elizabeth Hospital /ID# 270693 and 2 more site(s) | 2025-04-24 – 2028-04 |
| [NCT07644559](https://clinicaltrials.gov/study/NCT07644559) | A Phase 2 Study of VS-7375 in Patients With KRAS G12D-Mutated Pancreatic Cancer | Phase 2 | Recruiting | 240 | Macquarie University Hospital · Calvary Mater Newcastle · ICON Cancer Centre Townsville and 4 more site(s) | 2026-06-16 – 2028-12 |
| [NCT07659795](https://clinicaltrials.gov/study/NCT07659795) | A Phase 2 Study of VS-7375 in Patients With KRAS G12D-Mutated Colorectal Cancer | Phase 2 | Recruiting | 150 | Macquarie University Hospital · Calvary Mater Newcastle · Icon Cancer Centre Townsville and 4 more site(s) | 2026-07-28 – 2028-12 |
| [NCT01139138](https://clinicaltrials.gov/study/NCT01139138) | Safety Study of the Combination of Panitumumab, Irinotecan and Everolimus in the Treatment of Advanced Colorectal Cancer | Phase 1/2 | Completed | 49 | The Queen Elizabeth Hospital | 2010-06 – 2017-06 |
| [NCT05694936](https://clinicaltrials.gov/study/NCT05694936) | Combining Sodium Valproate With Standard-of-care EGFR (Epidermal Growth Factor Receptor) Monoclonal Antibody Treatment in Patients With Metastatic Col… | Phase 2 | Active Not Recruiting | 38 | Royal North Shore Hospital · St Vincent's Hospital Sydney · Western Sydney Local Health District and 9 more site(s) | 2023-01-23 – 2027-06 |
| [NCT07172919](https://clinicaltrials.gov/study/NCT07172919) | A Rollover Study Evaluating Sotorasib With or Without Panitumumab in Participants With KRAS p.G12C Mutation | Phase 2 | Recruiting | 14 | Scientia Clinical Research Ltd | 2026-01-02 – 2028-07-01 |
| [NCT04185883](https://clinicaltrials.gov/study/NCT04185883) | Sotorasib Activity in Subjects With Advanced Solid Tumors With KRAS p.G12C Mutation (CodeBreak 101) | Phase 1 | Active Not Recruiting | 610 | Nepean Cancer Centre · GenesisCare -North Shore Oncology · Icon Cancer Care South Brisbane and 2 more site(s) | 2019-12-17 – 2028-12-05 |
| [NCT07094113](https://clinicaltrials.gov/study/NCT07094113) | AMG 410 Alone and in Combination With Other Agents in Participants With KRAS Altered Advanced or Metastatic Solid Tumors | Phase 1 | Recruiting | 434 | Chris OBrien Lifehouse · The Queen Elizabeth Hospital · Peter MacCallum Cancer Centre | 2025-07-31 – 2031-04-20 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 15 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-panitumumab-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10069Y | Vectibix | Panitumumab | Solution concentrate for I.V. infusion 100 mg in 5 mL | Valid |
| 10082P | Vectibix | Panitumumab | Solution concentrate for I.V. infusion 100 mg in 5 mL | Valid |
| 10508C | Vectibix | Panitumumab | Solution concentrate for I.V. infusion 100 mg in 5 mL | Valid |
| 10513H | Vectibix | Panitumumab | Solution concentrate for I.V. infusion 100 mg in 5 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-panitumumab-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Panitumumab the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Solution concentrate for I.V. infusion 100 mg in 5 mL | 4 |
| Brand listed on the PBS | Vectibix | 4 |
| Ingredient(s) | Panitumumab | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-panitumumab-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (anti-EGFR monoclonal antibody) |
| Myelosuppression Risk | Low; not a conventional myelosuppressive cytotoxic. Please refer to the Product Information (PI) |
| Emetogenicity Classification | Low |
| Monitoring Items | Electrolytes (particularly magnesium, also calcium), skin and ocular assessment, FBC and liver and renal function as clinically indicated |
| Handling Protection | Please refer to the Product Information (PI) warnings and precautions and local institutional policy for handling of antineoplastic agents |

## Safety Considerations

Product Information warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for full safety information.

**Drug Interactions** (27 interactions recorded; selected examples shown):
- **Major:** amiodarone, arsenic trioxide, bevacizumab, dofetilide, dronedarone, droperidol, irinotecan (including liposomal), levacetylmethadol, aminolevulinic acid
- **Moderate:** proton pump inhibitors (rabeprazole, omeprazole, dexlansoprazole, esomeprazole, lansoprazole, pantoprazole), methoxsalen, topical aminolevulinic acid, disopyramide, idelalisib

**Other considerations from the rationale review:** known toxicities include dermatological effects, ocular surface effects such as keratitis, and hypomagnesaemia. These weigh against use in chronic, non-oncology conditions.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score. There are no trials or publications, and the biology suggests EGFR blockade would more likely harm than help bone. The systemic safety profile is also unfavourable for a chronic non-cancer indication.

**To proceed, the following is needed:**
- Parsed TGA Product Information (warnings and contraindications), which is currently a blocking gap
- Curated mechanism of action data (for example, from DrugBank)
- Preclinical or observational evidence that EGFR inhibition benefits bone, rather than impairing it
- Route and dose compatibility assessment for the proposed indication
- A benefit-risk assessment of anti-EGFR toxicity in a non-oncology population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Vectibix (panitumumab) prescribing information, Amgen, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e0fa4bca-f245-4d92-ae29-b0c630a315c2) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

