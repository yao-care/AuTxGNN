---
layout: default
title: Perindopril
parent: Model Prediction Only (L5)
nav_order: 562
evidence_level: L5
indication_count: 4
last_modified_at: 2026-12-01
monitor_inn: "Perindopril"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "Braddock syndrome"]
description: "Perindopril: predicted new indication Malignant hypertensive renal disease (evidence level L5). In Australia: at least 20 PBS items"
---

# Perindopril
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Perindopril: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Perindopril is an ACE inhibitor originally used to treat hypertension.
The TxGNN model predicts it may be effective for **malignant hypertensive renal disease**, but there are **no registered clinical trials** and only **1 off-target publication** supporting this direction, so the prediction rests mainly on model proximity to the original indication.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (at least 20 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | at least 20 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for perindopril: "Perindopril erbumine is a pro-drug for perindoprilat, which inhibits ACE in human subjects and animals. The mechanism through which perindoprilat lowers blood pressure is believed to be primarily inhibition of ACE activity." ([DailyMed: perindopril erbumine prescribing information, Aurobindo Pharma Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=87768fbf-7c63-47da-8925-0316f343d6ef), label version 2024-03-13; accessed 2026-12-01.) Based on known information, perindopril is an angiotensin-converting enzyme (ACE) inhibitor. Its efficacy in hypertension is established, and blocking the renin-angiotensin-aldosterone system (RAAS) is mechanistically plausible in hypertensive kidney injury.

Hypertension and malignant hypertensive renal disease sit very close together in the disease network. The very high TxGNN score is probably driven by this proximity to the original indication rather than by independent evidence. The only linked paper (PMID 36382821) covers solitary kidney function after nephrectomy for renal cancer. It does not test perindopril in malignant hypertensive nephropathy.

**Other predictions in the same analysis** (all currently Hold unless noted):

| Predicted Indication | TxGNN Score | Evidence Level | Comment |
|------|------|------|------|
| Pulmonary hypertension, unclear multifactorial mechanism | 0.9975 | L5 | No established role for systemic RAAS blockade. No evidence. |
| Pulmonary hypertension owing to lung disease/hypoxia | 0.9975 | L5 | One rat study (PMID 11282121) with amlodipine plus perindopril. Other retrieved papers largely unrelated. |
| Braddock syndrome | 0.9966 | L5 | No evidence or clear rationale. Likely a network artefact. |

---

## Clinical Trial Evidence

Currently no related clinical trials registered for malignant hypertensive renal disease (no ClinicalTrials.gov, ICTRP or ANZCTR entries in the data compiled for this report).

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [36382821](https://pubmed.ncbi.nlm.nih.gov/36382821/) | 2022 | Cohort/Observational | Urologiia | Functional state of a solitary kidney after nephrectomy for renal cancer. Off-target: perindopril in malignant hypertensive nephropathy was not tested. |

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [16279041](https://pubmed.ncbi.nlm.nih.gov/16279041/) | 2005 | Clinical study | Klinicheskaia meditsina | Perindopril for 4 weeks in 42 patients with chronic obstructive bronchitis and secondary pulmonary hypertension; haemodynamics and safety evaluated. |
| [16881230](https://pubmed.ncbi.nlm.nih.gov/16881230/) | 2006 | Clinical study | Problemy tuberkuleza i boleznei legkikh | Course and long-term perindopril therapy in COPD with chronic cor pulmonale. |
| [11076421](https://pubmed.ncbi.nlm.nih.gov/11076421/) | 2000 | Clinical study | Terapevticheskii arkhiv | Efficacy and safety of perindopril in chronic cor pulmonale. |
| [11399702](https://pubmed.ncbi.nlm.nih.gov/11399702/) | 2001 | Clinical study | Chest | ACE inhibitor therapy (perindopril) improved respiratory muscle strength in chronic heart failure. |
| [8328368](https://pubmed.ncbi.nlm.nih.gov/8328368/) | 1993 | Clinical study | Am J Cardiol | Acute and long-term haemodynamic efficacy in 15 patients with severe chronic heart failure. |
| [11282121](https://pubmed.ncbi.nlm.nih.gov/11282121/) | 2001 | Preclinical (animal) | Eur J Pharmacol | Amlodipine with perindopril prevented pulmonary vascular remodelling in hypoxic rats. |

These studies are small, older, partly non-English, and their designs cannot be confirmed from titles alone.

---

<!-- review:begin au-lt-20261225-perindopril-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Perindopril as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01089452](https://clinicaltrials.gov/study/NCT01089452) | Angiotensin Receptor Blocker Combined With Calcium Antagonist Evaluation of Safety and Lowering of Systolic Blood Pressure Study | Phase 4 | Withdrawn | 0 | Alfred Hospital | – |
| [NCT00145925](https://clinicaltrials.gov/study/NCT00145925) | Blood Pressure and Glucose Lowering for the Prevention of Vascular Disease in High Risk Patients With Type 2 Diabetes | Phase 3 | Completed | 11140 | The University of Melbourne | 2001-06 – 2008-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-perindopril-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2190G | Coversyl Plus LD 2.5mg/0.625mg | Perindopril + indapamide | Tablet containing perindopril arginine 2.5 mg with indapamide hemihydrate 0.625 mg | Valid |
| 3050M | PERISYL | Perindopril | Tablet containing perindopril erbumine 2 mg | Valid |
| 3051N | PERISYL | Perindopril | Tablet containing perindopril erbumine 4 mg | Valid |
| 8704D | PERISYL | Perindopril | Tablet containing perindopril erbumine 8 mg | Valid |
| 9006B | PREXUM 2.5 | Perindopril | Tablet containing perindopril arginine 2.5 mg | Valid |
| 9007C | PREXUM 5 | Perindopril | Tablet containing perindopril arginine 5 mg | Valid |
| 9008D | PREXUM 10 | Perindopril | Tablet containing perindopril arginine 10 mg | Valid |
| 13371R | PERISYL | Perindopril | Tablet containing perindopril erbumine 4 mg | Valid |
| 13372T | PERISYL | Perindopril | Tablet containing perindopril erbumine 8 mg | Valid |
| 13381G | APO-Perindopril Arginine/Amlodipine 5/10 | Perindopril + amlodipine | Tablet containing 5 mg perindopril arginine with 10 mg amlodipine (as besilate) | Valid |
| 13382H | APO-Perindopril Arginine/Amlodipine 10/10 | Perindopril + amlodipine | Tablet containing 10 mg perindopril arginine with 10 mg amlodipine (as besilate) | Valid |
| 13404L | PERISYL | Perindopril | Tablet containing perindopril erbumine 2 mg | Valid |
| 13413Y | Coversyl Plus LD 2.5mg/0.625mg | Perindopril + indapamide | Tablet containing perindopril arginine 2.5 mg with indapamide hemihydrate 0.625 mg | Valid |
| 13476G | GenRx Perindopril/ Indapamide 4/1.25 | Perindopril + indapamide | Tablet containing perindopril erbumine 4 mg with indapamide hemihydrate 1.25 mg | Valid |
| 13478J | APO-Perindopril Arginine/Amlodipine 10/5 | Perindopril + amlodipine | Tablet containing 10 mg perindopril arginine with 5 mg amlodipine (as besilate) | Valid |
| 13494F | PREXUM 2.5 | Perindopril | Tablet containing perindopril arginine 2.5 mg | Valid |
| 13506W | Coversyl Plus 5mg/1.25mg | Perindopril + indapamide | Tablet containing perindopril arginine 5 mg with indapamide hemihydrate 1.25 mg | Valid |
| 13508Y | APO-Perindopril Arginine/Amlodipine 5/5 | Perindopril + amlodipine | Tablet containing 5 mg perindopril arginine with 5 mg amlodipine (as besilate) | Valid |
| 13555K | PREXUM 10 | Perindopril | Tablet containing perindopril arginine 10 mg | Valid |
| 13585B | PREXUM 5 | Perindopril | Tablet containing perindopril arginine 5 mg | Valid |

The table shows 20 of 26 PBS items for this ingredient in these data (items on the current PBS Schedule first).

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-perindopril-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Perindopril the data hold 20 PBS item(s): 20 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing perindopril erbumine 4 mg | 2 |
| Form and strength | Tablet containing perindopril erbumine 8 mg | 2 |
| Form and strength | Tablet containing perindopril erbumine 2 mg | 2 |
| Form and strength | Tablet containing perindopril arginine 2.5 mg | 2 |
| Form and strength | Tablet containing perindopril arginine 10 mg | 2 |
| Form and strength | Tablet containing perindopril arginine 5 mg | 2 |
| Form and strength | 7 further value(s) | 8 |
| Brand listed on the PBS | PERISYL | 6 |
| Brand listed on the PBS | PREXUM 2.5 | 2 |
| Brand listed on the PBS | PREXUM 10 | 2 |
| Brand listed on the PBS | PREXUM 5 | 2 |
| Brand listed on the PBS | Coversyl Plus LD 2.5mg/0.625mg | 2 |
| Brand listed on the PBS | APO-Perindopril Arginine/Amlodipine 5/10 | 1 |
| Brand listed on the PBS | 5 further value(s) | 5 |
| Ingredient(s) | Perindopril | 12 |
| Ingredient(s) | Perindopril + amlodipine | 4 |
| Ingredient(s) | Perindopril + indapamide | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 20 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-perindopril-1 -->

## Safety Considerations

**Contraindication-related conditions (from the knowledge graph, not label text):** kidney disease, liver disease, gallbladder disease, angioedema (including acquired, hereditary, ACE-inhibitor-induced and non-histaminic forms), neutropenia, agranulocytosis, hypotensive disorder, connective tissue disease, bone disease, cartilage disease, renal artery obstruction, pyoureter.

**Drug Interactions:** 100 interactions were identified. Major-level examples:
- Potassium citrate (hyperkalaemia risk)
- Potassium bicarbonate (hyperkalaemia risk)

Moderate-level examples include corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), antidiabetic agents (metformin, alogliptin, saxagliptin, canagliflozin, dapagliflozin, empagliflozin, chlorpropamide), aspirin, morphine, bupropion and dronabinol.

**Clinical relevance to the predictions:** angioedema is a documented ACE-inhibitor risk (case reports PMIDs 37678466 and 40365500). Renal artery obstruction appears among the knowledge graph contraindications, which matters for the renovascular hypertension prediction. Please refer to the TGA-approved Product Information (PI) for label warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- The prediction for malignant hypertensive renal disease has no clinical trials and only one off-target publication. The high score likely reflects proximity to the original hypertension indication. Perindopril is already marketed in Australia, but evidence for this new indication is at the L4 level.

**To proceed, the following is needed:**
- Mechanism of action data for perindopril (currently unavailable)
- TGA Product Information warnings and contraindications to complete safety screening
- Targeted literature review of ACE inhibitors in malignant hypertensive nephropathy
- Safety assessment for renal impairment, renal artery stenosis, hyperkalaemia and angioedema risk in the target population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: perindopril erbumine prescribing information, Aurobindo Pharma Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=87768fbf-7c63-47da-8925-0316f343d6ef) |
| 2026-12-25 | PBS listing facts for Australia (counted over 20 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

