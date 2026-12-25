---
layout: default
title: Mannitol
parent: Model Prediction Only (L5)
nav_order: 445
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Mannitol: predicted new indication Nephrogenic syndrome of inappropriate antidiuresis (evidence level L5). Approved use: Brain oedema and intracranial hypertension"
monitor_inn: "Mannitol"
predicted_indications: ["nephrogenic syndrome of inappropriate antidiuresis", "acute pulmonary heart disease", "exercise-induced malignant hyperthermia", "familial periodic paralysis", "hypokalemic periodic paralysis", "congenital multicore myopathy with external ophthalmoplegia", "moderate multiminicore disease with hand involvement", "nephrogenic diabetes insipidus", "King-Denborough syndrome"]
---

# Mannitol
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

## Mannitol: From Intracranial Hypertension and Cerebral Oedema to Nephrogenic Syndrome of Inappropriate Antidiuresis
{: .text-alpha }

## One-Sentence Summary

Mannitol is an osmotic agent originally used for conditions such as brain oedema, intracranial hypertension, ocular hypertension and congestive heart failure, and in Australia is registered as an inhaled product for cystic fibrosis.
The TxGNN model predicts it may be effective for **nephrogenic syndrome of inappropriate antidiuresis (NSIAD)**, but there are **0 clinical trials** and only **1 general review article** that does not support this use.
This prediction should be treated as a model output without clinical backing.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Brain oedema and intracranial hypertension (original indications from the knowledge graph also include ocular hypertension, pseudotumor cerebri, congestive heart failure and cystic fibrosis; the ARTG entry has no indication text recorded) |
| Predicted New Indication | Nephrogenic syndrome of inappropriate antidiuresis |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for mannitol: "Mannitol, when administered intravenously, exerts its osmotic diuretic effect as a solute of relatively small molecular size being largely confined to the extracellular space. Mannitol hinders tubular reabsorption of water and enhances excretion of sodium and chloride by elevating the osmolarity of the glomerular filtrate." ([DailyMed: Osmitrol (mannitol) prescribing information, Baxter Healthcare Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0d914965-7001-45cb-ba51-d7c5964b05bc), label version 2025-08-26; accessed 2026-11-19.) Based on known information, mannitol is an osmotic agent. It is used to draw water out of tissues (for example the brain and eye) and to promote osmotic diuresis. In theory, this could affect water balance.

However, the link to the predicted indication is weak. NSIAD is caused by gain-of-function mutations in the vasopressin V2 receptor (AVPR2). It is managed with fluid restriction and solute loading (for example urea). Mannitol would be expected to worsen osmotic diuresis, and it has no established role in this condition. The high TxGNN score therefore appears to be a network-based prediction rather than a clinically grounded one.

Other candidates in the top 10 predictions (for example malignant hyperthermia-related conditions and periodic paralysis) appear to arise because mannitol is used as an excipient or vehicle in other products (such as dantrolene formulations or potassium infusions), not because of a therapeutic effect.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26706473](https://pubmed.ncbi.nlm.nih.gov/26706473/) | 2016 | Review | European Journal of Internal Medicine | Describes ten common pitfalls in evaluating and treating hyponatraemia. It is a general review and does not support mannitol use in NSIAD. |

<!-- review:begin au-lt-20261225-mannitol-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Mannitol as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00669331](https://clinicaltrials.gov/study/NCT00669331) | Inhaled Mannitol as a Mucoactive Therapy for Bronchiectasis | Phase 3 | Completed | 485 | Woolcock Institute of Medical Research · St George Hospital · The Prince Charles Hospital and 7 more site(s) | 2009-11 – 2014-01 |
| [NCT02134353](https://clinicaltrials.gov/study/NCT02134353) | A Safety and Efficacy Trial of Inhaled Mannitol in Adult Cystic Fibrosis Subjects | Phase 3 | Completed | 423 | Mater Adult Hospital | 2014-09 – 2017-02 |
| [NCT00277537](https://clinicaltrials.gov/study/NCT00277537) | Safety and Efficacy of Bronchitol in Bronchiectasis | Phase 3 | Completed | 354 | Canberra Hospital · Royal Prince Alfred Hospital · St George Hospital and 12 more site(s) | 2006-03 – 2008-07 |
| [NCT00446680](https://clinicaltrials.gov/study/NCT00446680) | Long Term Administration of Inhaled Dry Powder Mannitol In Cystic Fibrosis - A Safety and Efficacy Study | Phase 3 | Completed | 340 | Childrens Hospital at Westmead · Sydney Childrens Hospital · Royal Brisbane Children's Hospital and 3 more site(s) | 2007-03 – 2010-05 |
| [NCT00117182](https://clinicaltrials.gov/study/NCT00117182) | Aridol Challenge as a Tool to Predict Treatment Response to Inhaled Corticosteroids in COPD | Phase 2 | Completed | 140 | Respiratory Clinic · Peninsula Medical Centre · Wesley Medical Centre and 10 more site(s) | 2005-07 – 2006-08 |
| [NCT05660850](https://clinicaltrials.gov/study/NCT05660850) | A Study To Evaluate The Efficacy, Safety, Pharmacokinetics, And Pharmacodynamic Effects Of GDC-6599 In Patients With Chronic Cough | Phase 2 | Completed | 49 | TrialsWest Pty Ltd | 2023-03-22 – 2024-10-20 |
| [NCT00730977](https://clinicaltrials.gov/study/NCT00730977) | A Pilot Study to Investigate Administration of Mannitol Via a Novel Dry Powder Inhaler Device | Phase 1/2 | Completed | 15 | Royal Prince Alfred Hospital | 2008-08 – 2008-09 |
| [NCT01076491](https://clinicaltrials.gov/study/NCT01076491) | High Dose Inhaled Mannitol Study | Phase 1/2 | Completed | 10 | Royal Prince Alfred Hospital | 2009-01 – 2009-04 |
| [NCT00446667](https://clinicaltrials.gov/study/NCT00446667) | A Pilot Safety Study of Inhaled Dry Powder Mannitol in Acute Exacerbations of COPD | Phase 1/2 | Withdrawn | 0 | Royal Prince Alfred Hospital · St George Hospital | 2006-10 – 2008-06 |
| [NCT00455130](https://clinicaltrials.gov/study/NCT00455130) | A Phase 2 Study to Determine the Safety and Efficacy of Inhaled Dry Powder Mannitol in Cystic Fibrosis | Phase 2 | Completed | – | Royal Prince Alfred Hospital · Childrens Hospital at Westmead · Prince Charles Hospital and 4 more site(s) | 2004-03 – 2005-08 |
| [NCT05034367](https://clinicaltrials.gov/study/NCT05034367) | Reference Ranges for the Cough Responsiveness to Inhaled Mannitol | N/A | Completed | 132 | John Hunter Hospital | 2022-01-17 – 2023-12-31 |
| [NCT01748838](https://clinicaltrials.gov/study/NCT01748838) | Phase 1 Study Assessing the Safety and Tolerability of CTX-4430 | Phase 1 | Completed | 96 | Sir Charles Gairdner Hospital | 2012-12 – 2013-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 13 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-mannitol-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2008Q | Bronchitol | Mannitol | Pack containing 280 capsules containing powder for inhalation 40 mg and 2 inhalers | Valid |
| 2015C | Bronchitol | Mannitol | Pack containing 280 capsules containing powder for inhalation 40 mg and 2 inhalers | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-mannitol-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Mannitol the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Pack containing 280 capsules containing powder for inhalation 40 mg and 2 inhalers | 2 |
| Brand listed on the PBS | Bronchitol | 2 |
| Ingredient(s) | Mannitol | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-mannitol-1 -->

## Safety Considerations

- **Contraindications flagged in the knowledge graph (not label text):** anuria, impaired renal function, pulmonary oedema, intracranial haemorrhage, liver failure, hepatic coma and encephalopathy, and others. Other listed conditions include thrombocytopenia, neutropenia, agranulocytosis, anaemia, porphyria, and sleep apnoea syndromes.
- **Drug Interactions:** 100 interactions were identified. Examples from the first 20 include:
  - **Major:** amikacin
  - **Moderate:** lamivudine, formoterol, salbutamol, arformoterol, benazepril, captopril, carbamazepine, citalopram, dapagliflozin, canagliflozin, desvenlafaxine, cisatracurium, amifostine, bisacodyl, picosulfuric acid, polyethylene glycol with electrolytes, iothalamic acid, diatrizoate
  - **Minor:** doxycycline

In the context of the predicted indication, mannitol may worsen volume shifts and diuresis. Please refer to the TGA-approved Product Information (PI) for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a high model score. There are no registered trials, and the one linked publication is a general hyponatraemia review. Mannitol's osmotic diuretic action is mechanistically at odds with NSIAD management, so the prediction is likely a false positive.

**To proceed, the following is needed:**
- Mechanism of action data for mannitol (for example from DrugBank)
- Product Information warnings and contraindications from the TGA for the registered product
- Any direct preclinical or clinical evidence of benefit in NSIAD, which is currently absent
- Review of the other top-ranked predictions, which show a similar pattern of excipient-driven associations without therapeutic backing

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Osmitrol (mannitol) prescribing information, Baxter Healthcare Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0d914965-7001-45cb-ba51-d7c5964b05bc) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

