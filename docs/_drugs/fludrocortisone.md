---
layout: default
title: Fludrocortisone
parent: Model Prediction Only (L5)
nav_order: 304
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
description: "Fludrocortisone: predicted new indication Primary cutaneous T-cell lymphoma (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Fludrocortisone"
predicted_indications: ["primary cutaneous T-cell lymphoma", "cystic teratoma", "spinal cord dermoid cyst", "dermoid cyst of ovary", "disease of orbital part of eye adnexa", "eye disease", "disease of orbital region", "exostosis"]
---

# Fludrocortisone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Fludrocortisone: From Mineralocorticoid Replacement to Primary Cutaneous T-Cell Lymphoma
{: .text-alpha }

## One-Sentence Summary

Fludrocortisone is a synthetic corticosteroid with predominantly mineralocorticoid activity, registered in Australia as a 100 microgram oral tablet. The TxGNN model predicts it may be effective for **primary cutaneous T-cell lymphoma**, but **no clinical trials and no literature** specific to this indication were found. The prediction is currently model-based only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report |
| Predicted New Indication | Primary cutaneous T-cell lymphoma |
| TxGNN Prediction Score | 0.9958 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for fludrocortisone: "Corticosteroids are thought to act at least in part, by controlling the rate of synthesis of proteins. Although there are a number of instances in which the synthesis of specific proteins is known to be induced by corticosteroids, the links between the initial actions of the hormones and the final metabolic effects have not been completely elucidated. […] The physiologic action of fludrocortisone acetate is similar to that of hydrocortisone." ([DailyMed: fludrocortisone acetate prescribing information, Major Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=933e28ef-05e8-419e-a786-21eab67f33a2), label version 2026-06-24; accessed 2026-11-19.) Based on general pharmacology, fludrocortisone is a corticosteroid with strong mineralocorticoid activity and some glucocorticoid activity. Corticosteroids play a general role in symptom control in cutaneous lymphoma, so a loose conceptual link exists.

However, the data compiled for this report show no specific link between fludrocortisone and this lymphoma. The high TxGNN score (0.9958) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence; it should be treated as a hypothesis only.

### Other Predicted Indications (for context)

| Rank | Predicted Indication | Score | Evidence Level | Comment |
|------|------|------|------|------|
| 2 | Cystic teratoma | 0.9920 | L5 | No plausible mechanism; the score may reflect similarities the model learned between related diseases |
| 3 | Spinal cord dermoid cyst | 0.9918 | L5 | No evidence |
| 4 | Dermoid cyst of ovary | 0.9918 | L5 | No evidence |
| 5 | Disease of orbital part of eye adnexa | 0.9917 | L5 | No evidence |
| 6 | Eye disease | 0.9914 | L5 | Indirect preclinical and review literature only |
| 7 | Disease of orbital region | 0.9913 | L5 | No evidence |
| 8 | Exostosis | 0.9908 | L5 | No plausible mechanism |

The only prediction with any supporting literature is "eye disease" (see the note under Literature Evidence). The term is too broad to define a specific therapeutic target.

## Clinical Trial Evidence

Currently no related clinical trials registered for primary cutaneous T-cell lymphoma. No ANZCTR entries were identified either.

## Literature Evidence

Currently no related literature available for primary cutaneous T-cell lymphoma.

For context, the broader "eye disease" prediction (rank 6) retrieved some literature. The most relevant items are below. None provides direct evidence for the lead prediction.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [34509498](https://pubmed.ncbi.nlm.nih.gov/34509498/) | 2021 | Preclinical | Experimental Eye Research | Fludrocortisone showed anti-inflammatory and neuroprotective properties in retinal degeneration models |
| [36161841](https://pubmed.ncbi.nlm.nih.gov/36161841/) | 2022 | Phase 1B | BMJ Open Ophthalmology | Safety and tolerability of a single intravitreal fludrocortisone acetate injection in geographic atrophy |
| [11008895](https://pubmed.ncbi.nlm.nih.gov/11008895/) | 1999 | Clinical study | International Ophthalmology | Haemodynamic effects of fludrocortisone in glaucoma patients with systemic hypotension |
| [17998043](https://pubmed.ncbi.nlm.nih.gov/17998043/) | 2007 | Review | Survey of Ophthalmology | Non-IOP-lowering glaucoma approaches, including fludrocortisone to avoid blood pressure dips |
| [23430676](https://pubmed.ncbi.nlm.nih.gov/23430676/) | 2013 | Review | Klinische Monatsblätter für Augenheilkunde | Non-IOP-lowering glaucoma therapy, including fludrocortisone |
| [25354755](https://pubmed.ncbi.nlm.nih.gov/25354755/) | 2015 | Diagnostic study | Rheumatology (Oxford) | Furosemide plus fludrocortisone urinary acidification test for distal renal tubular acidosis in Sjögren's syndrome |

<!-- review:begin au-lt-20261225-fludrocortisone-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Fludrocortisone as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT07898462](https://clinicaltrials.gov/study/NCT07898462) | A Trial of Adjunctive Fludrocortisone (50mcg, 100mcg or Placebo) in Critically Ill Patients With Septic Shock Receiving Hydrocortisone, Evaluating Sur… | Phase 3 | Recruiting | 2200 | Nepean Hospital · Royal North Shore Hospital · Royal Brisbane and Women's hospital and 5 more site(s) | 2026-10-16 – 2031-03-01 |
| [NCT06136650](https://clinicaltrials.gov/study/NCT06136650) | A Study of Opevesostat (MK-5684) Versus Alternative Next-generation Hormonal Agent (NHA) in Metastatic Castration-resistant Prostate Cancer (mCRPC) Po… | Phase 3 | Recruiting | 1314 | Macquarie University-MQ Health Clinical Trials Unit ( Site 0214) · Westmead Hospital ( Site 0212) · Royal Brisbane and Women's Hospital-Medical Oncology Clinical Trials Unit, Cancer Care Services ( Site 0211) and 2 more site(s) | 2023-12-18 – 2030-12-02 |
| [NCT06136624](https://clinicaltrials.gov/study/NCT06136624) | Study of Opevesostat (MK-5684) Versus Alternative NHA in mCRPC (MK-5684-003) | Phase 3 | Recruiting | 1310 | Dubbo Hospital ( Site 0235) · Macquarie University-MQ Health Clinical Trials Unit ( Site 0234) · Westmead Hospital ( Site 0232) and 2 more site(s) | 2023-12-31 – 2030-03-29 |
| [NCT06409364](https://clinicaltrials.gov/study/NCT06409364) | FLudrocortisone Administration in Aneurysmal Subarachnoid Haemorrhage | Phase 2 | Recruiting | 524 | John Hunter Hospital · Nepean Hospital · Prince of Wales Hospital and 11 more site(s) | 2025-08-13 – 2030-07-31 |
| [NCT06353386](https://clinicaltrials.gov/study/NCT06353386) | Substudy 01A: Safety and Efficacy of Opevesostat (MK-5684)-Based Treatment Combinations or Opevesostat Alone in Participants With Metastatic Castratio… | Phase 1/2 | Active Not Recruiting | 220 | Macquarie University-MQ Health Clinical Trials Unit ( Site 0108) · Gallipoli Medical Research Ltd-GMRF CTU ( Site 0107) · Peter MacCallum Cancer Centre-Parkville Cancer Clinical Trials Unit (PCCTU) ( Site 0110) | 2024-05-20 – 2029-01-15 |
| [NCT04494789](https://clinicaltrials.gov/study/NCT04494789) | Fludrocortisone Dose Response Relationship in Septic Shock - FluDReSS | Phase 2 | Completed | 155 | Blacktown Hospital · Royal North Shore Hospital · Royal Brisbane Women's Hospital and 6 more site(s) | 2021-02-11 – 2023-06-30 |
| [NCT05440851](https://clinicaltrials.gov/study/NCT05440851) | Platform of Randomized Adaptive Clinical Trials in Critical Illness | N/A | Recruiting | 6250 | Royal Prince Alfred Hospital · Nepean Hospital · Wollongong Hospital and 8 more site(s) | 2023-04-30 – 2027-03-31 |
| [NCT00103597](https://clinicaltrials.gov/study/NCT00103597) | Efficacy of Therapeutic Interventions for Orthostatic Hypotension in Parkinson's Disease and Multiple System Atrophy | Phase 1 | Completed | 50 | Royal Brisbane and Women's Hospital | 2005-01 – 2005-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 8 record(s) found; 8 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-fludrocortisone-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1433K | FLUDROCORTISONE MEDSURGE | Fludrocortisone | Tablet containing fludrocortisone acetate 100 micrograms | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-fludrocortisone-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Fludrocortisone the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing fludrocortisone acetate 100 micrograms | 1 |
| Brand listed on the PBS | FLUDROCORTISONE MEDSURGE | 1 |
| Ingredient(s) | Fludrocortisone | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-fludrocortisone-1 -->

## Safety Considerations

Warning and contraindication text was not available. Please refer to the TGA-approved Product Information (PI) for safety information.

**Drug Interactions:** The interaction screen returned 100 entries. Most listed entries are of Moderate severity.

- **Major:** Bupropion
- **Moderate (examples):**
  - Antidiabetic agents: acarbose, alogliptin, pioglitazone, chlorpropamide, canagliflozin, dapagliflozin, empagliflozin, linagliptin, albiglutide, dulaglutide
  - Amphotericin B (including lipid complex)
  - Aprepitant
  - Acetylsalicylic acid
  - Clarithromycin
  - Laxatives: bisacodyl, picosulfuric acid
  - Anabolic steroids: oxandrolone, oxymetholone

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The lead prediction is supported only by a score from the TxGNN model (deep learning), with no clinical trials or literature (evidence level L5). The prediction is not suitable for progression at this stage.

**To proceed, the following is needed:**
- Mechanism of action data to assess a plausible link to cutaneous T-cell lymphoma
- A targeted literature review of corticosteroid use in cutaneous lymphoma, and whether mineralocorticoid activity is relevant
- The approved indication from the ARTG entry, and the PI warnings and contraindications
- Preclinical or early clinical data for fludrocortisone in this disease
- If an alternative direction is wanted, clarification of the broad "eye disease" signal. Candidates are geographic atrophy (the Phase 1B intravitreal study) or glaucoma-related systemic hypotension. Either would be a separate research question, not a repurposing decision.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: fludrocortisone acetate prescribing information, Major Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=933e28ef-05e8-419e-a786-21eab67f33a2) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 8 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

