---
layout: default
title: Ceritinib
parent: Model Prediction Only (L5)
nav_order: 146
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Ceritinib: predicted new indication Fibromatosis, gingival (evidence level L5). Approved use: Non-small cell lung cancer"
monitor_inn: "Ceritinib"
predicted_indications: ["fibromatosis, gingival", "fibroma of lung", "hamartoma of lung", "lung benign neoplasm", "pulmonary sulcus neoplasm", "lung germ cell tumor", "inclusion body myopathy with early-onset Paget disease with or without frontotemporal dementia", "Leukomelanoderma-infantilism-intellectual disability-hypodontia-hypotrichosis syndrome", "junctional epidermolysis bullosa"]
---

# Ceritinib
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

## Ceritinib: From ALK-Positive Non-Small Cell Lung Cancer to fibromatosis, gingival
{: .text-alpha }

## One-Sentence Summary

Ceritinib is an oral ALK inhibitor originally used to treat non-small cell lung cancer (NSCLC) and lung cancer.
The TxGNN model predicts it may be effective for **hereditary gingival fibromatosis**, but this is a purely computational prediction with **0 clinical trials** and **0 publications** supporting it.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Non-small cell lung cancer; lung cancer (approved indication text for the ARTG entry is not available) |
| Predicted New Indication | Fibromatosis, gingival |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for ceritinib: "Ceritinib is a kinase inhibitor. Targets of ceritinib inhibition identified in either biochemical or cellular assays at clinically relevant concentrations include ALK, insulin-like growth factor 1 receptor (IGF-1R), insulin receptor (InsR), and ROS1." ([DailyMed: Zykadia (ceritinib) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fff5d805-4ffd-4e8e-8e63-6f129697563e), label version 2026-10-28; accessed 2026-11-19.) Ceritinib is known from the literature to inhibit ALK, ROS1 and IGF-1R, and its efficacy in ALK-rearranged NSCLC has been established.

No established role for these targets in hereditary gingival fibromatosis was found in the data compiled. Gingival fibromatosis is a benign overgrowth of gum tissue and is biologically unrelated to ALK-driven lung cancer. The high TxGNN score (0.9986) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, so the prediction should be treated as speculative.

### Other Predictions Reviewed

The other top-ranked predictions are also supported only weakly:

- **Lung hilum carcinoma and pulmonary sulcus neoplasm:** These would be relevant only if the tumour is ALK-positive, which falls within the existing approved indication rather than being a new one.
- **Lung benign neoplasm:** The 20 publications retrieved concern ALK biology and ceritinib in malignant ALK-rearranged NSCLC. None shows efficacy in benign lung tumours.
- **Lung germ cell tumour:** The publications concern other ALK-altered tumours (neuroblastoma, glioblastoma, pulmonary carcinoid). This evidence is indirect.
- **Fibroma of lung, hamartoma of lung, inclusion body myopathy, leukomelanoderma syndrome and junctional epidermolysis bullosa:** No supporting mechanism or evidence was found.

## Clinical Trial Evidence

Currently no related clinical trials registered for gingival fibromatosis.

## Literature Evidence

Currently no related literature available for gingival fibromatosis.

For context, the publications retrieved for the lower-ranked prediction "lung benign neoplasm" mostly describe the approved NSCLC use. The key example is below:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [28126333](https://pubmed.ncbi.nlm.nih.gov/28126333/) | 2017 | RCT | Lancet | ASCEND-4: first-line ceritinib versus platinum-based chemotherapy in advanced ALK-rearranged NSCLC (Phase 3) |

This trial concerns the approved malignant indication, not a new one.

<!-- review:begin au-lt-20261225-ceritinib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ceritinib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02584933](https://clinicaltrials.gov/study/NCT02584933) | Roll-over Study to Allow Access to Certinib (LDK378) for Patients Who Are on Ceritinib Treatment in a Novartis-sponsored Study | Phase 4 | Active Not Recruiting | 233 | Novartis Investigative Site | 2015-12-11 – 2027-06-09 |
| [NCT01828099](https://clinicaltrials.gov/study/NCT01828099) | LDK378 Versus Chemotherapy in Previously Untreated Patients With ALK Rearranged Non-small Cell Lung Cancer | Phase 3 | Completed | 376 | Novartis Investigative Site | 2013-07-09 – 2024-01-07 |
| [NCT02336451](https://clinicaltrials.gov/study/NCT02336451) | A Phase II Study to Evaluate the Efficacy and Safety of Oral Ceritinib in Patients With ALK-positive NSCLC Metastatic to the Brain and/or to Leptomeni… | Phase 2 | Completed | 156 | Novartis Investigative Site | 2015-04-01 – 2019-02-06 |
| [NCT01685138](https://clinicaltrials.gov/study/NCT01685138) | LDK378 in Crizotinib naïve Adult Patients With ALK-activated Non-small Cell Lung Cancer | Phase 2 | Completed | 124 | Novartis Investigative Site | 2012-12-20 – 2018-01-22 |
| [NCT02299505](https://clinicaltrials.gov/study/NCT02299505) | Pharmacokinetic and Safety Study of Lower Doses of Ceritinib Taken With a Low-fat Meal Versus 750 mg of Ceritinib in the Fasted State in Adult Patient… | Phase 1 | Completed | 306 | Novartis Investigative Site | 2015-04-09 – 2020-03-06 |
| [NCT01742286](https://clinicaltrials.gov/study/NCT01742286) | Phase I Study of LDK378 in Pediatric, Malignancies With a Genetic Alteration in Anaplastic Lymphoma Kinase (ALK) | Phase 1 | Completed | 83 | Novartis Investigative Site | 2013-08-28 – 2019-04-26 |
| [NCT02393625](https://clinicaltrials.gov/study/NCT02393625) | Study of Safety and Efficacy of Ceritinib in Combination With Nivolumab in Patients With ALK-positive Non-small Cell Lung Cancer | Phase 1 | Active Not Recruiting | 57 | Novartis Investigative Site | 2015-05-27 – 2027-04-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 7 record(s) found; 7 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-ceritinib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11056X | Zykadia | Ceritinib | Capsule 150 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-ceritinib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Ceritinib the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 150 mg | 1 |
| Brand listed on the PBS | Zykadia | 1 |
| Ingredient(s) | Ceritinib | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-ceritinib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (ALK tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Please refer to the PI. The literature raises cardiac (QT prolongation), renal and hypersensitivity concerns with ALK inhibitors and related TKIs. |
| Handling Protection | Please refer to the Product Information (PI) warnings and precautions |

## Safety Considerations

- **Drug Interactions:** The interaction screen returned 100 interactions, with 20 shown in the data compiled. Two are rated **Major**: triamcinolone and budesonide. Most others are rated Moderate, including:
  - acid-suppressing drugs (famotidine, ranitidine, omeprazole, rabeprazole);
  - corticosteroids (hydrocortisone, dexamethasone, betamethasone);
  - antidiabetic drugs (metformin, pioglitazone, acarbose, alogliptin, canagliflozin, albiglutide);
  - loperamide, aprepitant and bisacodyl.

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high, but there are no clinical trials or publications for gingival fibromatosis, and no plausible mechanism links ALK/ROS1/IGF-1R inhibition to this condition. Ceritinib is also a cytotoxic-class oncology agent with significant safety considerations, which makes a benign, non-life-threatening condition a poor benefit-risk fit without supporting data.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) and any biological evidence linking ALK, ROS1 or IGF-1R signalling to gingival fibroblast overgrowth
- Preclinical evidence in relevant models
- Safety information (warnings and contraindications) from the TGA Product Information
- The approved indication text for the ARTG entry
- A benefit-risk assessment for a benign condition

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Zykadia (ceritinib) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fff5d805-4ffd-4e8e-8e63-6f129697563e) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 7 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

