---
layout: default
title: Lorlatinib
parent: Model Prediction Only (L5)
nav_order: 437
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Lorlatinib: predicted new indication Fibromatosis, gingival (evidence level L5). Approved use: Non-small cell lung cancer"
monitor_inn: "Lorlatinib"
predicted_indications: ["fibromatosis, gingival", "fibroma of lung", "hamartoma of lung", "lung benign neoplasm", "pulmonary sulcus neoplasm", "lung germ cell tumor", "inclusion body myopathy with early-onset Paget disease with or without frontotemporal dementia", "junctional epidermolysis bullosa", "Leukomelanoderma-infantilism-intellectual disability-hypodontia-hypotrichosis syndrome"]
---

# Lorlatinib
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

## Lorlatinib: From ALK-Positive Non-Small Cell Lung Cancer to fibromatosis, gingival
{: .text-alpha }

## One-Sentence Summary

Lorlatinib is an oral kinase inhibitor originally used to treat non-small cell lung cancer (NSCLC) and lung cancer.
The TxGNN model ranks **gingival fibromatosis** as its top predicted new indication (score 0.9981), but **no clinical trials and no publications** support this prediction.
It is a computational signal only and should not be treated as actionable evidence.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Non-small cell lung cancer; lung cancer (the ARTG indication text is not available in the data compiled for this report) |
| Predicted New Indication | Fibromatosis, gingival |
| TxGNN Prediction Score | 0.9981 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for lorlatinib: "Lorlatinib is a kinase inhibitor with in vitro activity against ALK and ROS1 as well as TYK1, FER, FPS, TRKA, TRKB, TRKC, FAK, FAK2, and ACK. Lorlatinib demonstrated in vitro activity against multiple mutant forms of the ALK enzyme, including some mutations detected in tumors at the time of disease progression on crizotinib and other ALK inhibitors." ([DailyMed: Lorbrena (lorlatinib) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2b34d62d-e02a-4af3-bc0d-1571dd4ee76d), label version 2026-06-26; accessed 2026-11-19.) From the literature retrieved, lorlatinib is a brain-penetrant, third-generation ALK/ROS1 tyrosine kinase inhibitor. It is used in ALK-positive advanced NSCLC, where it has Phase 3 evidence (the CROWN study).

The review found **no identifiable link** between ALK/ROS1 inhibition and gingival fibromatosis. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Gingival fibromatosis is not known to be driven by ALK or ROS1 signalling.

The other top-ranked predictions are similarly weak:

- **Fibroma of lung, hamartoma of lung, lung benign neoplasm and pulmonary sulcus neoplasm** likely score highly because the TxGNN model (deep learning) learned similarities between these diseases and the approved lung cancer indication, which may not reflect biological evidence. They are not known to be ALK-driven. The publications retrieved for lung benign neoplasm concern ALK-positive NSCLC and cannot be transferred to benign tumours.
- **Lung germ cell tumour** has no direct evidence. The literature relates to ALK-driven neuroblastoma (including a Phase 1 trial), ALK-fusion glioma and pulmonary large-cell neuroendocrine carcinoma. This suggests activity in ALK-driven tumours generally, not in germ cell tumours.
- **Inclusion body myopathy with Paget disease, junctional epidermolysis bullosa and the leukomelanoderma syndrome** have no mechanistic link to ALK signalling. The publications retrieved for the last of these are adverse-event reports, not therapeutic evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for gingival fibromatosis.

---

## Literature Evidence

Currently no related literature available for gingival fibromatosis.

The only literature found relates to lower-ranked predictions, and all of it concerns ALK-driven cancers or lorlatinib adverse events:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33207094](https://pubmed.ncbi.nlm.nih.gov/33207094/) | 2020 | RCT (Phase 3) | N Engl J Med | First-line lorlatinib vs crizotinib in advanced ALK-positive NSCLC (CROWN) |
| [38819031](https://pubmed.ncbi.nlm.nih.gov/38819031/) | 2024 | RCT (Phase 3, 5-year follow-up) | J Clin Oncol | Long-term progression-free survival and intracranial benefit of lorlatinib vs crizotinib in NSCLC |
| [42217582](https://pubmed.ncbi.nlm.nih.gov/42217582/) | 2026 | Phase 3 update | Ann Oncol | 7-year CROWN update confirming long-term outcomes |
| [36535300](https://pubmed.ncbi.nlm.nih.gov/36535300/) | 2023 | RCT subanalysis | Lancet Respir Med | 3-year CROWN data, including intracranial activity |
| [39368244](https://pubmed.ncbi.nlm.nih.gov/39368244/) | 2024 | Network meta-analysis | Lung Cancer | Lorlatinib compared with other ALK inhibitors as first-line therapy |
| [37012551](https://pubmed.ncbi.nlm.nih.gov/37012551/) | 2023 | Phase 1 trial | Nat Med | Lorlatinib with or without chemotherapy in ALK-driven relapsed or refractory neuroblastoma |
| [37934724](https://pubmed.ncbi.nlm.nih.gov/37934724/) | 2023 | Case report | Am J Case Rep | Pathological complete response after neoadjuvant lorlatinib in advanced ALK-positive lung cancer |
| [38554546](https://pubmed.ncbi.nlm.nih.gov/38554546/) | 2024 | Review | Lung Cancer | Practical guide to managing lorlatinib adverse events |

These papers support lorlatinib's use in ALK-positive NSCLC. They do not support the predicted new indication.

---

<!-- review:begin au-lt-20261225-lorlatinib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Lorlatinib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT03052608](https://clinicaltrials.gov/study/NCT03052608) | A Study Of Lorlatinib Versus Crizotinib In First Line Treatment Of Patients With ALK-Positive NSCLC | Phase 3 | Active Not Recruiting | 296 | Peter MacCallum Cancer Centre | 2017-04-27 – 2028-12-31 |
| [NCT06333899](https://clinicaltrials.gov/study/NCT06333899) | Lorlatinib for Newly-Diagnosed High-Grade Glioma With ROS or ALK Fusion | Early Phase 1 | Recruiting | 15 | Sydney Children's Hospital · Queensland Children's Hospital · Perth Children's Hospital | 2025-08-03 – 2035-06-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-lorlatinib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 12091J | Lorviqua | Lorlatinib | Tablet 100 mg | Valid |
| 12096P | Lorviqua | Lorlatinib | Tablet 25 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-lorlatinib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Lorlatinib the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 100 mg | 1 |
| Form and strength | Tablet 25 mg | 1 |
| Brand listed on the PBS | Lorviqua | 2 |
| Ingredient(s) | Lorlatinib | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-lorlatinib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (ALK/ROS1 tyrosine kinase inhibitor), not a conventional cytotoxic |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Please refer to the PI. The literature highlights lipid profile (hypercholesterolaemia and hypertriglyceridaemia), central nervous system effects and pulmonary symptoms |
| Handling Protection | Please refer to the PI and local institutional policy for oral anticancer agents |

---

## Safety Considerations

Warnings and contraindications are not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for these.

**Drug interactions:** A screen identified 100 potential interactions. The main ones from the listed entries are:

- **Major:** dexamethasone, clarithromycin
- **Moderate (examples):** hydrocortisone, betamethasone, triamcinolone, bupropion, aprepitant, cimetidine, morphine, alosetron, eliglustat, dronabinol, naldemedine, naloxegol
- **Moderate (glucose-lowering agents):** chlorpropamide, glimepiride, dapagliflozin, empagliflozin, saxagliptin, linagliptin

**Safety signals from the retrieved literature (case-level or observational):**

- Hyperlipidaemia and complex dyslipidaemia
- Acute respiratory distress syndrome
- Pulmonary toxicity when given concurrently with anti-GD2 antibody therapy
- Drug-induced Sweet syndrome
- Metabolic effects such as weight gain

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, gingival fibromatosis, has a high model score but no clinical trials, no publications and no plausible mechanistic link to ALK/ROS1 inhibition. Evidence is L5 (model prediction only). Phase 3 evidence exists only for the already-approved NSCLC indication and cannot be extended to this condition.

**To proceed, the following is needed:**
- Detailed mechanism of action data, to test whether any biological rationale exists
- Preclinical or mechanistic evidence linking ALK/ROS1 signalling to gingival fibromatosis
- The ARTG approved indication text and TGA Product Information, to complete the safety screen
- If a lung-related use is of interest, a focused evaluation of **lung hilum carcinoma** restricted to ALK-positive disease, which falls largely within the existing NSCLC indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data for lorlatinib is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lorbrena (lorlatinib) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2b34d62d-e02a-4af3-bc0d-1571dd4ee76d) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

