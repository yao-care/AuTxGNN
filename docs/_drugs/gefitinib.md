---
layout: default
title: Gefitinib
parent: Model Prediction Only (L5)
nav_order: 330
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Gefitinib: predicted new indication Fibromatosis, gingival (evidence level L5). Approved use: Non-small cell lung cancer (lung cancer). The ARTG entry in the data…"
monitor_inn: "Gefitinib"
predicted_indications: ["fibromatosis, gingival", "fibroma of lung", "inclusion body myopathy with early-onset Paget disease with or without frontotemporal dementia", "hamartoma of lung", "lung benign neoplasm", "Leukomelanoderma-infantilism-intellectual disability-hypodontia-hypotrichosis syndrome", "lung germ cell tumor", "pulmonary sulcus neoplasm", "junctional epidermolysis bullosa"]
---

# Gefitinib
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

## Gefitinib: From Non-Small Cell Lung Cancer to Fibromatosis, Gingival
{: .text-alpha }

## One-Sentence Summary

Gefitinib is an oral EGFR tyrosine kinase inhibitor, originally used to treat non-small cell lung cancer (NSCLC).
The TxGNN model predicts it may be effective for **gingival fibromatosis**, but **no clinical trials and no publications** were found for this prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Non-small cell lung cancer (lung cancer). The ARTG entry in the data compiled for this report has no approved indication text. |
| Predicted New Indication | Fibromatosis, gingival |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for gefitinib: "The epidermal growth factor receptor (EGFR) is expressed on the cell surface of both normal and cancer cells and plays a role in the processes of cell growth and proliferation. Some EGFR activating mutations (exon 19 deletion or exon 21 point mutation L858R) within NSCLC cells have been identified as contributing to the promotion of tumor cell growth, blocking of apoptosis, increasing the production of angiogenic factors and facilitating the processes of metastasis. […] Gefitinib reversibly inhibits the kinase activity of wild-type and certain activating mutations of EGFR, preventing autophosphorylation of tyrosine residues associated with the receptor, thereby inhibiting further downstream signaling and blocking EGFR-dependent proliferation." ([DailyMed: Iressa (gefitinib) prescribing information, AstraZeneca Pharmaceuticals LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=827d60e8-7e07-41b7-c28b-49ef1c4a5a41), label version 2023-02-28; accessed 2026-11-19.) Based on known information, gefitinib is a selective inhibitor of the epidermal growth factor receptor (EGFR) tyrosine kinase. Its efficacy in EGFR-mutant NSCLC is well established.

Gingival fibromatosis is a fibroproliferative condition of the gums. A speculative link is EGFR/ErbB signalling in fibroblast proliferation. However, nothing in the compiled data supports this link, and the similarity between the original and predicted indications has not been assessed. The high score most likely reflects the model's network patterns rather than a validated biological rationale.

Other top-ranked predictions were reviewed too. Most are also prediction-only (L5). The ones with literature are not gefitinib-specific:

- **Lung hilum carcinoma** and **pulmonary sulcus neoplasm** are essentially lung cancers, so the existing EGFR-TKI rationale could apply to EGFR-mutant cases. The evidence is limited to case reports and general reviews, so these are best treated as research questions rather than new indications.
- **Lung germ cell tumour** has one linked trial, which studied head and neck cancer and NSCLC rather than germ cell tumours.

## Clinical Trial Evidence

Currently no related clinical trials registered for gingival fibromatosis.

## Literature Evidence

Currently no related literature available for gingival fibromatosis.

<!-- review:begin au-lt-20261225-gefitinib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Gefitinib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00242801](https://clinicaltrials.gov/study/NCT00242801) | Iressa vs Best Supportive Care - 2nd/3rd Line Survival Study | Phase 3 | Completed | 1692 | Research Site | 2003-07 – 2005-04 |
| [NCT02296125](https://clinicaltrials.gov/study/NCT02296125) | AZD9291 Versus Gefitinib or Erlotinib in Patients With Locally Advanced or Metastatic Non-small Cell Lung Cancer | Phase 3 | Completed | 674 | Research Site | 2014-12-03 – 2025-11-20 |
| [NCT02588261](https://clinicaltrials.gov/study/NCT02588261) | A Study of ASP8273 vs. Erlotinib or Gefitinib in First-line Treatment of Patients With Stage IIIB/IV Non-small Cell Lung Cancer Tumors With EGFR Activ… | Phase 3 | Terminated | 530 | Site AU61003 · Site AU61007 · Site AU61005 and 3 more site(s) | 2016-02-11 – 2017-12-21 |
| [NCT00080340](https://clinicaltrials.gov/study/NCT00080340) | Study of TLK286 (Telcyta) vs. Gefitinib in Locally Advanced or Metastatic Non-Small Cell Lung Cancer | Phase 3 | Completed | 520 | Albury Base Hospital · West Albury Barker's Pharmacy · Department of Medical Oncology-Newcastle Mater Misericordiae Hospital and 11 more site(s) | 2005-05 |
| [NCT00206219](https://clinicaltrials.gov/study/NCT00206219) | Head and Neck Phase III Iressa Versus Methotrexate Refractory: Iressa Versus Methotrexate (IMEX) | Phase 3 | Completed | 477 | Research Site | 2003-11 – 2007-09 |
| [NCT04248829](https://clinicaltrials.gov/study/NCT04248829) | Clinical Trial of YH25448(Lazertinib) as the First-line Treatment in Patients With EGFR Mutation Positive Locally Advanced or Metastatic NSCLC (LASER3… | Phase 3 | Completed | 393 | Princess Alexandra Hospital | 2020-02-13 – 2026-04-22 |
| [NCT00259064](https://clinicaltrials.gov/study/NCT00259064) | Iressa v BSC (Best Supportive Care) in First Line NSCLC | Phase 2/3 | Completed | 216 | Research Site | 2004-09 – 2016-04 |
| [NCT01466660](https://clinicaltrials.gov/study/NCT01466660) | LUX-Lung 7: A Phase IIb Trial of Afatinib(BIBW2992) Versus Gefitinib for the Treatment of 1st Line EGFR Mutation Positive Adenocarcinoma of the Lung | Phase 2 | Completed | 319 | Chris Obrien Lifehouse · St George Hospital · The Prince Charles Hospital and 4 more site(s) | 2011-12-13 – 2019-04-12 |
| [NCT00229697](https://clinicaltrials.gov/study/NCT00229697) | Phase II Metastatic ER+/PgR+ Nolvadex +/- Iressa Study | Phase 2 | Completed | 317 | Research Site | 2003-10 – 2015-06 |
| [NCT00256711](https://clinicaltrials.gov/study/NCT00256711) | Phase II Iressa Versus Vinorelbine (INVITE) | Phase 2 | Completed | 192 | Research Site | 2004-07 – 2006-02 |
| [NCT01610336](https://clinicaltrials.gov/study/NCT01610336) | A Safety and Efficacy Study of INC280 and Gefitinib in Patients With EGFR Mutated, c-MET-amplified NSCLC Who Have Progressed After EGFRi Treatment | Phase 2 | Completed | 161 | Novartis Investigative Site | 2012-04-05 – 2020-05-27 |
| [NCT00023699](https://clinicaltrials.gov/study/NCT00023699) | Gefitinib in Treating Patients With Recurrent or Persistent Ovarian Epithelial Cancer or Primary Peritoneal Cancer | Phase 2 | Completed | – | Australia New Zealand Gynaecological Oncology Trials Group | 2001-08 – 2006-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 13 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-gefitinib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8769M | Cipla Gefitinib | Gefitinib | Tablet 250 mg | Valid |
| 11264W | Cipla Gefitinib | Gefitinib | Tablet 250 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-gefitinib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Gefitinib the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 250 mg | 2 |
| Brand listed on the PBS | Cipla Gefitinib | 2 |
| Ingredient(s) | Gefitinib | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-gefitinib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (EGFR tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Liver function and respiratory symptoms are of particular interest (see Safety Considerations). Please refer to the PI for the full monitoring schedule. |
| Handling Protection | Please refer to the PI and local cytotoxic or hazardous drug handling policies |

## Safety Considerations

- **Knowledge-graph contraindication signals** (from drug-disease relationships, not label text): liver disease, gallbladder disease, interstitial lung disease, pulmonary fibrosis and post-inflammatory pulmonary fibrosis. Literature retrieved for other predictions also describes gefitinib-associated pneumonitis and interstitial lung disease, including a fatal case, QT prolongation (preclinical), and cutaneous toxicity (acneiform eruption, paronychia, xerosis).
- **Drug interactions**: 100 interactions were identified, and the main ones listed are Moderate or Unknown severity.
  - Acid-suppressing agents (H2 blockers and PPIs): famotidine, ranitidine, cimetidine, nizatidine, omeprazole, esomeprazole, lansoprazole, dexlansoprazole, pantoprazole, rabeprazole.
  - Other moderate-level interactions: clarithromycin, aprepitant, dexamethasone, naltrexone, miconazole, clotrimazole, troglitazone.
  - Unknown-level interactions: calcitriol, glimepiride.

Please also refer to the TGA-approved Product Information (PI) for full warnings and contraindications, as label text was not available in the compiled data.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for gingival fibromatosis is supported only by a model score, with no clinical trials, no literature and no established mechanistic link. A skin and mucosal toxicity profile for gefitinib is also a potential concern in fibroproliferative or epithelial conditions.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) and a documented rationale for EGFR/ErbB involvement in gingival fibroblast proliferation
- Preclinical studies (for example fibroblast models) and a literature search specific to gingival fibromatosis
- The TGA Product Information, including warnings, contraindications and the approved indication text, to enable safety screening
- Assessment of route and dosing suitability, since only an oral 250 mg tablet is registered
- Separately, consider whether the lung hilum carcinoma and pulmonary sulcus neoplasm predictions merit a research question, since they fall within the existing lung cancer setting

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Iressa (gefitinib) prescribing information, AstraZeneca Pharmaceuticals LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=827d60e8-7e07-41b7-c28b-49ef1c4a5a41) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

