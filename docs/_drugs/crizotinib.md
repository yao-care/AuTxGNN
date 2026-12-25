---
layout: default
title: Crizotinib
parent: Model Prediction Only (L5)
nav_order: 186
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Crizotinib: predicted new indication Fibromatosis, gingival (evidence level L5). Approved use: Non-small cell lung cancer (lung cancer)"
monitor_inn: "Crizotinib"
predicted_indications: ["fibromatosis, gingival", "fibroma of lung", "hamartoma of lung", "lung benign neoplasm", "pulmonary sulcus neoplasm", "lung germ cell tumor", "inclusion body myopathy with early-onset Paget disease with or without frontotemporal dementia", "junctional epidermolysis bullosa", "Leukomelanoderma-infantilism-intellectual disability-hypodontia-hypotrichosis syndrome"]
---

# Crizotinib
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Crizotinib: From Non-Small Cell Lung Cancer to fibromatosis, gingival
{: .text-alpha }

## One-Sentence Summary

Crizotinib is an oral tyrosine kinase inhibitor originally used to treat ALK-positive non-small cell lung cancer (NSCLC).
The TxGNN model ranks **fibromatosis, gingival** as its top predicted new indication, but this is a network-based prediction only, with **no clinical trials** and **no publications** supporting it.
Among the other predicted indications, only lung germ cell tumour has any trial-level (tumour-agnostic) evidence, and it too is indirect.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Non-small cell lung cancer (lung cancer) |
| Predicted New Indication | Fibromatosis, gingival |
| TxGNN Prediction Score | 0.9981 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for crizotinib: "Crizotinib is an inhibitor of receptor tyrosine kinases including ALK, Hepatocyte Growth Factor Receptor (HGFR, c-Met), ROS1 (c-ros), and Recepteur d'Origine Nantais (RON). Translocations can affect the ALK gene resulting in the expression of oncogenic fusion proteins." ([DailyMed: Xalkori (crizotinib) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2a51b0de-47d6-455e-a94c-d2c737b04ff7), label version 2026-10-29; accessed 2026-11-19.) From the published literature, crizotinib is an ATP-competitive inhibitor of the receptor tyrosine kinases ALK, ROS1 and c-MET. Its efficacy in ALK-rearranged and ROS1-rearranged NSCLC is well established.

For gingival fibromatosis, no mechanistic link to ALK, ROS1 or MET inhibition can be identified. The high TxGNN score (0.9981) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No trials or literature were found to support it, so the prediction should be treated as a hypothesis rather than a lead.

Other predictions in the list show varying degrees of plausibility:
- **Lung hilum carcinoma, pulmonary sulcus neoplasm and lung benign neoplasm**: these overlap with the existing lung cancer indication. The Phase 3 RCTs found (PROFILE 1014, PROFILE 1007, ALEX, ALTA-1L) concern ALK-positive NSCLC, so they do not represent new-indication evidence. For benign lung neoplasms the match appears to be a disease-label artefact.
- **Lung germ cell tumour**: the only prediction with trial-level evidence, but those trials are tumour-agnostic, and any benefit would depend on an actionable ALK, ROS1 or MET alteration.
- **Hamartoma of lung**: the sole publication is a case report of an ALK-negative tumour, which does not support crizotinib activity.

---

## Clinical Trial Evidence

No clinical trials are registered for the top-ranked prediction (gingival fibromatosis). Currently no related clinical trials registered.

For context, the following tumour-agnostic trials were linked to the rank 7 prediction (lung germ cell tumour). Neither reports results specific to germ cell tumours.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT01121588](https://clinicaltrials.gov/study/NCT01121588) | Phase 1 | Terminated | 44 | Phase 1b basket study of crizotinib in non-lung tumours with ALK genetic alterations; safety and activity in genomically selected tumours |
| [NCT02465060](https://clinicaltrials.gov/study/NCT02465060) | Phase 2 | Active, not recruiting | 6452 | NCI-MATCH: genetically directed treatment in advanced, refractory solid tumours, lymphomas and myeloma; relevant only to alteration-matched patients |

---

## Literature Evidence

No publications were found for the top-ranked prediction (gingival fibromatosis). Currently no related literature available.

For context, the key publications linked to other predictions are shown below. They concern the approved NSCLC indication or are indirect.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [23724913](https://pubmed.ncbi.nlm.nih.gov/23724913/) | 2013 | RCT (Phase 3) | N Engl J Med | Crizotinib versus chemotherapy in previously treated advanced ALK-positive lung cancer (approved indication) |
| [25470694](https://pubmed.ncbi.nlm.nih.gov/25470694/) | 2014 | RCT (Phase 3) | N Engl J Med | First-line crizotinib versus chemotherapy in ALK-positive lung cancer (approved indication) |
| [28586279](https://pubmed.ncbi.nlm.nih.gov/28586279/) | 2017 | RCT (Phase 3) | N Engl J Med | Alectinib versus crizotinib in untreated ALK-positive NSCLC |
| [30280657](https://pubmed.ncbi.nlm.nih.gov/30280657/) | 2018 | RCT (Phase 3) | N Engl J Med | Brigatinib versus crizotinib in ALK-positive NSCLC |
| [31313100](https://pubmed.ncbi.nlm.nih.gov/31313100/) | 2019 | Review | Drugs | Crizotinib and newer inhibitors in ROS1-rearranged NSCLC |
| [33568345](https://pubmed.ncbi.nlm.nih.gov/33568345/) | 2021 | Clinical study | Clin Cancer Res | Crizotinib activity in ALK-aberrant relapsed/refractory neuroblastoma (Children's Oncology Group ADVL0912) |
| [34011083](https://pubmed.ncbi.nlm.nih.gov/34011083/) | 2021 | Case report | Medicine | ALK-negative lung inflammatory myofibroblastic tumour; does not support crizotinib activity |
| [39716454](https://pubmed.ncbi.nlm.nih.gov/39716454/) | 2024 | Case report | Am J Case Rep | Pathological complete response to neoadjuvant crizotinib plus chemotherapy in ROS1-positive lung adenocarcinoma |

---

<!-- review:begin au-lt-20261225-crizotinib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Crizotinib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT07804186](https://clinicaltrials.gov/study/NCT07804186) | Study of Adjuvant Darovasertib and Crizotinib in Participants With Primary Non-metastatic Uveal Melanoma | Phase 3 | Recruiting | 450 | Westmead Hospital · Princess Alexandra Hospital · Alfred Health and 1 more site(s) | 2026-09-04 – 2034-04 |
| [NCT05987332](https://clinicaltrials.gov/study/NCT05987332) | IDE196 (Darovasertib) in Combination With Crizotinib as First-line Therapy in Metastatic Uveal Melanoma | Phase 2/3 | Active Not Recruiting | 420 | Westmead Hospital · Princess Alexander Hospital · Peter MacCallum Cancer Centre and 3 more site(s) | 2023-10-31 – 2028-01-15 |
| [NCT02075840](https://clinicaltrials.gov/study/NCT02075840) | A Study Comparing Alectinib With Crizotinib in Treatment-Naive Anaplastic Lymphoma Kinase-Positive Advanced Non-Small Cell Lung Cancer Participants | Phase 3 | Completed | 303 | Kinghorn Cancer Centre · Royal North Shore Hospital · Calvary Mater Newcastle and 2 more site(s) | 2014-08-19 – 2025-04-28 |
| [NCT03052608](https://clinicaltrials.gov/study/NCT03052608) | A Study Of Lorlatinib Versus Crizotinib In First Line Treatment Of Patients With ALK-Positive NSCLC | Phase 3 | Active Not Recruiting | 296 | Peter MacCallum Cancer Centre | 2017-04-27 – 2028-12-31 |
| [NCT02767804](https://clinicaltrials.gov/study/NCT02767804) | eXalt3: Study Comparing X-396 (Ensartinib) to Crizotinib in ALK Positive Non-Small Cell Lung Cancer (NSCLC) Patients | Phase 3 | Active Not Recruiting | 290 | Border Medical Oncology Research Unit · Chris O'Brien Lifehouse · Chris O Brien Lifehouse | 2016-06 – 2025-12-31 |
| [NCT02737501](https://clinicaltrials.gov/study/NCT02737501) | ALTA-1L Study: A Study of Brigatinib Versus Crizotinib in Anaplastic Lymphoma Kinase Positive (ALK+) Advanced Non-small Cell Lung Cancer (NSCLC) Parti… | Phase 3 | Completed | 275 | Saint George Hospital · Royal North Shore Hospital · Monash Medical Centre and 1 more site(s) | 2016-05-26 – 2021-01-29 |
| [NCT01970865](https://clinicaltrials.gov/study/NCT01970865) | A Study Of PF-06463922 An ALK/ROS1 Inhibitor In Patients With Advanced Non Small Cell Lung Cancer With Specific Molecular Alterations | Phase 1/2 | Completed | 364 | Chris O'Brien Lifehouse · Royal Prince Alfred Hospital · Peter MacCallum Cancer Centre and 1 more site(s) | 2014-01-08 – 2023-05-24 |
| [NCT03947385](https://clinicaltrials.gov/study/NCT03947385) | Study of IDE196 in Patients With Solid Tumors Harboring GNAQ/11 Mutations or PRKC Fusions | Phase 1/2 | Recruiting | 336 | Westmead Hospital · Queensland | 2019-06-28 – 2027-06-15 |
| [NCT02584634](https://clinicaltrials.gov/study/NCT02584634) | Study to Evaluate Safety, Efficacy, Pharmacokinetics And Pharmacodynamics Of Avelumab In Combination With Either Crizotinib Or PF-06463922 In Patients… | Phase 1/2 | Terminated | 43 | Chris O'Brien Lifehouse · The Prince Charles Hospital · Peter MacCallum Cancer Centre and 1 more site(s) | 2015-12-18 – 2022-07-13 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 9 record(s) found; 9 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-crizotinib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10322G | Xalkori | Crizotinib | Capsule 250 mg | Valid |
| 10323H | Xalkori | Crizotinib | Capsule 200 mg | Valid |
| 11589Y | Xalkori | Crizotinib | Capsule 200 mg | Valid |
| 11594F | Xalkori | Crizotinib | Capsule 250 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-crizotinib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Crizotinib the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 250 mg | 2 |
| Form and strength | Capsule 200 mg | 2 |
| Brand listed on the PBS | Xalkori | 4 |
| Ingredient(s) | Crizotinib | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-crizotinib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (ALK/ROS1/MET tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Please refer to the PI; the literature also highlights cardiac monitoring (bradycardia, QT prolongation) |
| Handling Protection | Please refer to the PI and local cytotoxic drug handling policies |

---

## Safety Considerations

Label-based warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for these.

- **Drug Interactions**: The interaction screen returned 100 interacting drugs; the first 20 are summarised here.
  - **Major**: clarithromycin, cisapride, dolasetron, eliglustat, granisetron. Several of these are associated with QT prolongation or CYP3A-mediated interactions.
  - **Moderate**: famotidine, metformin, loperamide, bupropion, aprepitant, dexamethasone, bisacodyl, budesonide, clotrimazole, among others.
- **Literature-reported adverse events** (case reports): cardiac toxicity including bradycardia and QT prolongation (PMID 29717400), sick sinus syndrome (PMID 25922742), erythema multiforme (PMID 25994067), and erosive oesophagitis in a paediatric patient (PMID 29357780).

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, gingival fibromatosis, rests solely on a network-based score. There are no trials or publications, and no plausible link to crizotinib's ALK/ROS1/MET mechanism. The evidence level is L5. Most other predictions either duplicate the approved NSCLC indication or rely on non-transferable evidence. Lung germ cell tumour (L3) is the only one worth a research question, and only for tumours carrying actionable ALK, ROS1 or MET alterations.

**To proceed, the following is needed:**
- Mechanism of action data and a biological rationale linking crizotinib to gingival fibromatosis
- Preclinical or case-level evidence in the predicted indication
- The TGA-approved Product Information, including approved indication text, warnings and contraindications
- For lung germ cell tumour, molecular profiling data showing actionable ALK, ROS1 or MET alterations, and a review of tumour-agnostic trial outcomes

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Xalkori (crizotinib) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2a51b0de-47d6-455e-a94c-d2c737b04ff7) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 9 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

