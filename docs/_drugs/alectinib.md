---
layout: default
title: Alectinib
parent: Model Prediction Only (L5)
nav_order: 30
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Alectinib: predicted new indication Fibromatosis, gingival (evidence level L5). Approved use: Non-small cell lung carcinoma"
monitor_inn: "Alectinib"
predicted_indications: ["fibromatosis, gingival", "fibroma of lung", "hamartoma of lung", "lung benign neoplasm", "pulmonary sulcus neoplasm", "lung germ cell tumor", "Leukomelanoderma-infantilism-intellectual disability-hypodontia-hypotrichosis syndrome", "inclusion body myopathy with early-onset Paget disease with or without frontotemporal dementia", "junctional epidermolysis bullosa"]
---

# Alectinib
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

## Alectinib: From ALK-Positive Non-Small Cell Lung Cancer to Fibromatosis, Gingival
{: .text-alpha }

## One-Sentence Summary

Alectinib is an oral ALK inhibitor, originally used to treat non-small cell lung cancer (NSCLC) and lung cancer.
The TxGNN model (deep learning) predicts it may be effective for **Fibromatosis, Gingival** (score 0.9997), but **no clinical trials and no publications** currently support this prediction. It is a model-based prediction only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Non-small cell lung carcinoma; lung cancer (approved indication text is not available in the ARTG data compiled for this report) |
| Predicted New Indication | Fibromatosis, gingival |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for alectinib: "Alectinib is a tyrosine kinase inhibitor that targets ALK and RET. In nonclinical studies, alectinib inhibited ALK phosphorylation and ALK-mediated activation of the downstream signaling proteins STAT3 and AKT, and decreased tumor cell viability in multiple cell lines harboring ALK fusions, amplifications, or activating mutations." ([DailyMed: Alecensa (alectinib hydrochloride) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=42c49deb-713b-427a-9670-08af08adcffb), label version 2026-08-21; accessed 2026-11-19.) Based on known information, alectinib is a selective anaplastic lymphoma kinase (ALK) tyrosine kinase inhibitor. Its efficacy in ALK-positive NSCLC is well established, but no mechanism has been identified that would link it to gingival fibromatosis.

Gingival fibromatosis is a benign overgrowth of gum tissue. It is not known to be driven by ALK signalling. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, so the prediction should be treated as a hypothesis only.

Other top-ranked predictions show the same pattern. Most are benign or rare conditions with no ALK link. The exceptions are lung hilum carcinoma and pulmonary sulcus neoplasm, which are anatomically related to the approved indication. Lung germ cell tumour is the only prediction with a tumour-agnostic, ALK-fusion-driven rationale, based on case reports of ALK inhibitors in rare ALK-fusion tumours. That rationale is not specific to germ cell tumours.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for fibromatosis, gingival.

---

## Literature Evidence

Currently no related literature available for fibromatosis, gingival.

The strong Phase 3 evidence retrieved for alectinib (ALEX, J-ALEX and ALINA) relates to ALK-positive NSCLC, which is already the approved indication. It does not support this predicted indication.

---

<!-- review:begin au-lt-20261225-alectinib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Alectinib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT03178552](https://clinicaltrials.gov/study/NCT03178552) | A Study to Evaluate the Efficacy and Safety of Multiple Targeted Therapies as Treatments for Participants With Non-Small Cell Lung Cancer (NSCLC) | Phase 2/3 | Active Not Recruiting | 1000 | Royal North Shore Hospital · The Prince Charles Hospital · Ashford Cancer Center Research | 2017-09-22 – 2027-06-30 |
| [NCT03768063](https://clinicaltrials.gov/study/NCT03768063) | A Study in Patients Previously Enrolled in a Genentech and/or F. Hoffmann-La Roche Ltd Sponsored Atezolizumab Study | Phase 3 | Active Not Recruiting | 1000 | St Vincent'S Hospital | 2019-02-28 – 2028-07-05 |
| [NCT06765109](https://clinicaltrials.gov/study/NCT06765109) | Neladalkib (NVL-655) for TKI-naive Patients With Advanced ALK-Positive NSCLC | Phase 3 | Recruiting | 450 | Westmead Hospital · Austin Health · Peter MacCallum Cancer Centre | 2025-07-17 – 2029-12 |
| [NCT02075840](https://clinicaltrials.gov/study/NCT02075840) | A Study Comparing Alectinib With Crizotinib in Treatment-Naive Anaplastic Lymphoma Kinase-Positive Advanced Non-Small Cell Lung Cancer Participants | Phase 3 | Completed | 303 | Kinghorn Cancer Centre · Royal North Shore Hospital · Calvary Mater Newcastle and 2 more site(s) | 2014-08-19 – 2025-04-28 |
| [NCT05170204](https://clinicaltrials.gov/study/NCT05170204) | A Study Evaluating the Efficacy and Safety of Multiple Therapies in Cohorts of Participants With Locally Advanced, Unresectable, Stage III Non-Small C… | Phase 3 | Active Not Recruiting | 68 | Peter MacCallum Cancer Centre · One Clinical Research | 2022-11-01 – 2030-06-16 |
| [NCT06624059](https://clinicaltrials.gov/study/NCT06624059) | A Study to See How Well and How Safely Different Treatments Work in a Group of Participants With Non-Small Cell Lung Cancer (NSCLC) | Phase 3 | Completed | 11 | Royal North Shore Hospital · Sir Charles Gairdner Hospital | 2024-11-18 – 2026-07-31 |
| [NCT04589845](https://clinicaltrials.gov/study/NCT04589845) | Tumor-agnostic Precision Immuno-oncology and Somatic Targeting Rational for You (TAPISTRY) Platform Study | Phase 2 | Active Not Recruiting | 920 | Kinghorn Cancer Centre · Princess Alexandra Hospital · Peter MacCallum Cancer Centre and 1 more site(s) | 2021-01-18 – 2032-09-25 |
| [NCT03498521](https://clinicaltrials.gov/study/NCT03498521) | A Phase II Randomized Study Comparing the Efficacy and Safety of Targeted Therapy or Cancer Immunotherapy Versus Platinum-Based Chemotherapy in Patien… | Phase 2 | Completed | 529 | Blacktown Hospital · GenesisCare North Shore · Icon Cancer Foundation | 2018-07-10 – 2024-11-07 |
| [NCT01801111](https://clinicaltrials.gov/study/NCT01801111) | A Study of Alectinib (RO5424802) in Participants With Non-Small Cell Lung Cancer Who Have Anaplastic Lymphoma Kinase (ALK) Mutation and Failed Crizoti… | Phase 1/2 | Completed | 138 | Royal North Shore Hospital · Prince Charles Hospital · Townsville General Hospital | 2013-06-20 – 2017-10-27 |
| [NCT04774718](https://clinicaltrials.gov/study/NCT04774718) | A Study Evaluating the Safety, Pharmacokinetics, and Efficacy of Alectinib in Pediatric Participants With ALK Fusion-Positive Solid or CNS Tumors | Phase 1/2 | Active Not Recruiting | 42 | Sydney Children's Hospital · Royal Children's Hospital | 2021-09-14 – 2032-02-28 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 10 record(s) found; 10 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-alectinib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11226W | Alecensa | Alectinib | Capsule 150 mg | Valid |
| 15376G | Alecensa | Alectinib | Capsule 150 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-alectinib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Alectinib the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 150 mg | 2 |
| Brand listed on the PBS | Alecensa | 2 |
| Ingredient(s) | Alectinib | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-alectinib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (ALK tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions. Literature notes anaemia, usually mild, including a case of haemolytic anaemia. |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Please refer to the PI. Literature reports on alectinib suggest monitoring of full blood count, lipids, and cardiac parameters (heart rate, ECG) and weight. |
| Handling Protection | Please refer to the PI and local cytotoxic drug handling policy |

---

## Safety Considerations

- **Drug Interactions**: 92 potential interactions were identified in the DDI data. Examples include:
  - **Major**: aminolevulinic acid
  - **Moderate**: dolasetron, naltrexone, mefloquine, quinine, methoxsalen, atazanavir, bedaquiline, atenolol, acebutolol, bisoprolol, betaxolol, edrophonium and physostigmine
- **Adverse events reported in the literature (not from the label)**: hypertriglyceridaemia-induced pancreatitis, haemolytic anaemia, drug reaction with eosinophilia and systemic symptoms (DRESS), erythema multiforme, and serious weight gain.

Warnings and contraindications from the TGA-approved Product Information (PI) were not available for this report. Please refer to the PI for full safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model (deep learning) score, which may reflect similarities the model learned between related diseases, not biological evidence. There are no trials or publications, and no plausible ALK-related mechanism for gingival fibromatosis. Safety screening cannot proceed because the label warnings and contraindications were not available.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) and a plausible biological link to gingival fibromatosis
- Preclinical or case-level evidence for alectinib in this condition
- The approved indication text and the Product Information (PI) warnings and contraindications for Alecensa
- A review of the other top-ranked predictions. The lung germ cell tumour prediction (rank 7) is a possible research question, using a biomarker-driven approach in ALK-fusion-positive tumours.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Alecensa (alectinib hydrochloride) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=42c49deb-713b-427a-9670-08af08adcffb) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 10 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

