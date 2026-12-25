---
layout: default
title: Pembrolizumab
parent: Model Prediction Only (L5)
nav_order: 555
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "Pembrolizumab"
predicted_indications: ["fibromatosis, gingival", "inclusion body myopathy with early-onset Paget disease with or without frontotemporal dementia", "hamartoma of lung", "fibroma of lung", "lung benign neoplasm", "ovarioleukodystrophy", "pulmonary sulcus neoplasm", "lung germ cell tumor", "Leukomelanoderma-infantilism-intellectual disability-hypodontia-hypotrichosis syndrome"]
description: "Pembrolizumab: predicted new indication Fibromatosis, gingival (evidence level L5). In Australia: 13 PBS items (12 currently listed)"
---

# Pembrolizumab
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

## Pembrolizumab: Fibromatosis, gingival
{: .text-alpha }

## One-Sentence Summary

Pembrolizumab is a PD-1 immune checkpoint inhibitor, originally used to treat non-small cell lung cancer and metastatic melanoma.
The TxGNN model predicts it may be effective for **gingival fibromatosis** (score 0.9940), but **no clinical trials and no publications** support this prediction.
The prediction is a computational signal only, and the other top-ranked predictions show similar gaps (see the note below the Conclusion).

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Fibromatosis, gingival |
| TxGNN Prediction Score | 0.9940 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (12 of 13 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 13 (valid: 12) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for pembrolizumab: "Binding of the PD-1 ligands, PD-L1 and PD-L2, to the PD-1 receptor found on T cells, inhibits T cell proliferation and cytokine production. Upregulation of PD-1 ligands occurs in some tumors and signaling through this pathway can contribute to inhibition of active T-cell immune surveillance of tumors. […] Pembrolizumab is a monoclonal antibody that binds to the PD-1 receptor and blocks its interaction with PD-L1 and PD-L2, releasing PD-1 pathway-mediated inhibition of the immune response, including the anti-tumor immune response." ([DailyMed: Keytruda (pembrolizumab) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9333c79b-d487-4538-a9f0-71b91a02b287), label version 2026-10-16; accessed 2026-11-19.) Based on known pharmacology, pembrolizumab is a monoclonal antibody that targets programmed cell death protein 1 (PD-1, CD279; gene PDCD1). It blocks PD-1 and so restores T-cell activity against tumour cells.

Its efficacy in lung cancer and melanoma is well established. However, gingival fibromatosis is a benign, fibroproliferative (often hereditary) condition. No mechanistic link between PD-1 blockade and this condition has been established. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should not be read as evidence of benefit.

---

## Clinical Trial Evidence

Currently no related clinical trials are registered for gingival fibromatosis.

---

## Literature Evidence

Currently no related literature is available for gingival fibromatosis.

---

<!-- review:begin au-lt-20261225-pembrolizumab-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Pembrolizumab as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT05203172](https://clinicaltrials.gov/study/NCT05203172) | The FLOTILLA Study: Providing Continued Access to The Study Medicines Encorafenib and Binimetinib for Participants in Prior Clinical Trials | Phase 4 | Recruiting | 210 | Peter MacCallum Cancer Centre | 2022-07-05 – 2032-06-30 |
| [NCT04489888](https://clinicaltrials.gov/study/NCT04489888) | A Study of Pembrolizumab (MK-3475) Plus Carboplatin and Paclitaxel as First-line Treatment of Recurrent/Metastatic Head and Neck Squamous Cell Carcino… | Phase 4 | Completed | 101 | Orange Health Services ( Site 0106) · The Townsville Hospital ( Site 0105) · Gold Coast University Hospital ( Site 0103) and 1 more site(s) | 2020-10-27 – 2024-06-28 |
| [NCT03486873](https://clinicaltrials.gov/study/NCT03486873) | Long-term Safety and Efficacy Extension Study for Participants With Advanced Tumors Who Are Currently on Treatment or in Follow-up in a Pembrolizumab… | Phase 3 | Recruiting | 3500 | Chris OBrien Lifehouse ( Site 3003) · Royal Prince Alfred Hospital-A.W. Morrow Gastroenterology and Liver Centre ( Site 3016) · Liverpool Hospital-Medical Oncology ( Site 3021) and 27 more site(s) | 2018-08-21 – 2043-08-04 |
| [NCT06966700](https://clinicaltrials.gov/study/NCT06966700) | A Clinical Study of Sacituzumab Tirumotecan (Sac-TMT, MK-2870) in People With Breast Cancer (MK-2870-032) | Phase 3 | Recruiting | 2400 | Chris O'Brien Lifehouse ( Site 1206) · Macquarie University ( Site 1203) · Westmead Hospital ( Site 1200) and 1 more site(s) | 2025-06-30 – 2034-12-29 |
| [NCT04736706](https://clinicaltrials.gov/study/NCT04736706) | A Study of Pembrolizumab (MK-3475) in Combination With Belzutifan (MK-6482) and Lenvatinib (MK-7902), or Pembrolizumab/Quavonlimab (MK-1308A) in Combi… | Phase 3 | Active Not Recruiting | 1688 | Liverpool Hospital ( Site 4006) · Macquarie University ( Site 4007) · Lyell McEwin Hospital ( Site 4004) and 2 more site(s) | 2021-04-14 – 2027-04-22 |
| [NCT05665595](https://clinicaltrials.gov/study/NCT05665595) | A Study of Adjuvant Pembrolizumab/Vibostolimab (MK-7684A) Versus Pembrolizumab for Resected High-Risk Melanoma in Participants With High-Risk Stage II… | Phase 3 | Terminated | 1594 | Blacktown Hospital-Blacktown Cancer and Haematology Centre - Medical Oncology ( Site 1464) · Calvary Mater Newcastle-Medical Oncology ( Site 1462) · Melanoma Institute Australia-Clinical Trials Unit ( Site 1450) and 8 more site(s) | 2023-01-19 – 2025-09-24 |
| [NCT03675737](https://clinicaltrials.gov/study/NCT03675737) | Pembrolizumab (MK-3475) Plus Chemotherapy Versus Placebo Plus Chemotherapy in Participants Gastric or Gastroesophageal Junction (GEJ) Adenocarcinoma (… | Phase 3 | Completed | 1579 | Liverpool Hospital ( Site 2301) · Southern Medical Day Care Centre ( Site 2303) · Box Hill Hospital ( Site 2300) | 2018-11-08 – 2025-03-03 |
| [NCT05352672](https://clinicaltrials.gov/study/NCT05352672) | Clinical Study of Fianlimab in Combination With Cemiplimab Versus Pembrolizumab in Adolescent and Adult Patients With Previously Untreated Unresectabl… | Phase 3 | Active Not Recruiting | 1546 | Gold Coast Hospital and Health Service · Townsville University Hospital · Calvary North Adelaide Hospital and 3 more site(s) | 2022-07-14 – 2031-09-16 |
| [NCT06393374](https://clinicaltrials.gov/study/NCT06393374) | Sacituzumab Tirumotecan (MK-2870) Plus Pembrolizumab Versus TPC in TNBC Who Did Not Achieve pCR (MK-2870-012) | Phase 3 | Recruiting | 1530 | Macquarie University-MQ Health Clinical Trials Unit ( Site 2703) · Westmead Hospital ( Site 2700) · Royal Brisbane and Women's Hospital-Medical Oncology Clinical Trials Unit, Cancer Care Services ( Site 2701) and 1 more site(s) | 2024-06-24 – 2037-12-14 |
| [NCT05633654](https://clinicaltrials.gov/study/NCT05633654) | Study of Sacituzumab Govitecan-hziy and Pembrolizumab Versus Treatment of Physician's Choice in Patients With Triple Negative Breast Cancer Who Have R… | Phase 3 | Recruiting | 1514 | Macarthur Cancer Therapy Centre, Campbelltown Hospital · Kinghorn Cancer Centre · Lake Macquarie Private Hospital and 8 more site(s) | 2022-12-12 – 2031-08 |
| [NCT03711032](https://clinicaltrials.gov/study/NCT03711032) | Efficacy and Safety of Pembrolizumab (MK-3475) in Combination With Bacillus Calmette-Guerin (BCG) in High-Risk Non-Muscle Invasive Bladder Cancer (HR… | Phase 3 | Active Not Recruiting | 1397 | GenesisCare North Shore ( Site 0010) · Northern Cancer Institute. ( Site 0003) · Sydney Adventist Hospital ( Site 0001) and 1 more site(s) | 2018-12-24 – 2034-11-20 |
| [NCT03740165](https://clinicaltrials.gov/study/NCT03740165) | Study of Chemotherapy With Pembrolizumab (MK-3475) Followed by Maintenance With Olaparib (MK-7339) for the First-Line Treatment of Women With BRCA Non… | Phase 3 | Completed | 1367 | St George Hospital ( Site 2207) · Cairns and Hinterland Hospital and Health Service ( Site 2201) · Ballarat Health Services ( Site 2202) and 2 more site(s) | 2018-12-18 – 2026-06-16 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 199 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-pembrolizumab-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 12120X | Keytruda | Pembrolizumab | Solution concentrate for I.V. infusion 100 mg in 4 mL | Valid |
| 12125E | Keytruda | Pembrolizumab | Solution concentrate for I.V. infusion 100 mg in 4 mL | Valid |
| 12127G | Keytruda | Pembrolizumab | Solution concentrate for I.V. infusion 100 mg in 4 mL | Valid |
| 12130K | Keytruda | Pembrolizumab | Solution concentrate for I.V. infusion 100 mg in 4 mL | Valid |
| 13739D | Keytruda | Pembrolizumab | Solution concentrate for I.V. infusion 100 mg in 4 mL | Valid |
| 13752T | Keytruda | Pembrolizumab | Solution concentrate for I.V. infusion 100 mg in 4 mL | Valid |
| 15208K | Keytruda | Pembrolizumab | Solution concentrate for I.V. infusion 100 mg in 4 mL | Valid |
| 15210M | Keytruda | Pembrolizumab | Solution concentrate for I.V. infusion 100 mg in 4 mL | Valid |
| 15329T | Keytruda | Pembrolizumab | Solution concentrate for I.V. infusion 100 mg in 4 mL | Valid |
| 15335D | Keytruda | Pembrolizumab | Solution concentrate for I.V. infusion 100 mg in 4 mL | Valid |
| 15519T | Keytruda | Pembrolizumab | Solution concentrate for I.V. infusion 100 mg in 4 mL | Valid |
| 15523B | Keytruda | Pembrolizumab | Solution concentrate for I.V. infusion 100 mg in 4 mL | Valid |
| 10424P | Keytruda | Pembrolizumab | Solution concentrate for I.V. infusion 100 mg in 4 mL | No longer listed on the PBS Schedule |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-pembrolizumab-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Pembrolizumab the data hold 13 PBS item(s): 12 currently listed and 1 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Solution concentrate for I.V. infusion 100 mg in 4 mL | 12 |
| Brand listed on the PBS | Keytruda | 12 |
| Ingredient(s) | Pembrolizumab | 12 |

Source: PBS Schedule items as held in the data used for this report; counted over 12 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-pembrolizumab-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Immunotherapy (anti-PD-1 monoclonal antibody), not a conventional cytotoxic agent |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Please refer to the PI; immune-related adverse events (for example thyroid, liver, endocrine and pulmonary effects) are the usual focus |
| Handling Protection | Please refer to the PI and local institutional policy |

---

## Safety Considerations

- **Drug Interactions** (13 entries, from the DDI screening):
  - **Major:** lenalidomide, pomalidomide, thalidomide.
  - **Moderate:** systemic and inhaled corticosteroids, including hydrocortisone, triamcinolone, dexamethasone, betamethasone, budesonide, prednisolone, prednisone, methylprednisolone and deflazacort.
  - The remaining entry is the pharmacological target record (PD-1), which is not an interaction.

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (L5), with no trials, no literature and no plausible mechanism for a benign fibroproliferative condition. Immune-related adverse events also add a safety concern for a non-malignant indication.

**To proceed, the following is needed:**
- Mechanistic data showing a role for PD-1 in gingival fibromatosis
- Preclinical or case-level evidence of benefit
- Detailed mechanism of action data (MOA)
- Review of the TGA-approved PI for warnings and contraindications
- A risk-benefit assessment for a benign condition

**Note on other predictions:** The remaining top-ranked predictions are also weak. Most have no supporting evidence. Several are essentially the already-approved lung cancer indication (lung hilum carcinoma, lung benign neoplasm, pulmonary sulcus neoplasm), where the Phase 3 lung cancer evidence does not transfer to benign tumours. Lung germ cell tumour (L3) has only indirect trial data and is better treated as a research question than a repurposing candidate.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Keytruda (pembrolizumab) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9333c79b-d487-4538-a9f0-71b91a02b287) |
| 2026-12-25 | PBS listing facts for Australia (counted over 12 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

