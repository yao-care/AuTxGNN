---
layout: default
title: Quinapril
parent: Model Prediction Only (L5)
nav_order: 616
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "Quinapril"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "Braddock syndrome"]
description: "Quinapril: predicted new indication Malignant hypertensive renal disease (evidence level L5). In Australia: 3 PBS items (3 currently listed)"
---

# Quinapril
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

## Quinapril: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Quinapril is an angiotensin-converting enzyme (ACE) inhibitor, originally used to treat hypertension.
The TxGNN model predicts it may be effective for **malignant hypertensive renal disease**,
but there are currently **no clinical trials** and **no publications** supporting this specific prediction, so it rests on model prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (3 of 3 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 3 (valid: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for quinapril: "Quinapril is deesterified to the principal metabolite, quinaprilat, which is an inhibitor of ACE activity in human subjects and animals. ACE is apeptidyl dipeptidase that catalyzes the conversion of angiotensin I to the vasoconstrictor, angiotensin II." ([DailyMed: quinapril prescribing information, Proficient Rx LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f33dbbb1-1a4a-42b0-a5c5-3ac905823206), label version 2021-01-01; accessed 2026-11-19.) Based on known information, quinapril is an ACE inhibitor. It lowers blood pressure by reducing angiotensin II formation, and it may also lower pressure within the kidney's filtering units (intraglomerular pressure).

Malignant hypertensive renal disease is a severe form of hypertension with kidney involvement. It is therefore a close extension of quinapril's original indication rather than a true repurposing candidate. The high score probably reflects this close disease relationship.

Several other predictions were also generated. The most notable is **pulmonary hypertension owing to lung disease and/or hypoxia** (score 0.9985, L4). It is supported by one 1996 animal study (PMID 8873672) in which tissue ACE inhibition with quinapril reduced hypoxic pulmonary hypertension and vascular remodelling. This is preclinical evidence only. The other predictions, including malignant renovascular hypertension, Braddock syndrome, Prinzmetal angina and intracerebral haemorrhage, have no direct clinical evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No literature was retrieved for malignant hypertensive renal disease. The table below lists the publications retrieved for the other predicted indications, all of which are indirect or preclinical.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [8873672](https://pubmed.ncbi.nlm.nih.gov/8873672/) | 1996 | Preclinical animal study | Circulation | Tissue ACE inhibition with quinapril reduced hypoxic pulmonary hypertension and pulmonary vascular remodelling (pulmonary hypertension due to lung disease/hypoxia) |
| [8720418](https://pubmed.ncbi.nlm.nih.gov/8720418/) | 1996 | Preclinical animal study | J Cardiovasc Pharmacol | Quinapril helped preserve left ventricular function and energy metabolism in rats after myocardial infarction (only indirectly relevant) |
| [8160617](https://pubmed.ncbi.nlm.nih.gov/8160617/) | 1994 | Small clinical haemodynamic study | Am J Cardiol | A single dose of quinapril improved left ventricular performance in chronic mitral regurgitation (different condition) |
| [3035534](https://pubmed.ncbi.nlm.nih.gov/3035534/) | 1987 | Adverse-effect report | Presse Med | Eight cases of ACE inhibitor cough (one with quinapril), resolving after withdrawal (a safety issue) |
| [35098999](https://pubmed.ncbi.nlm.nih.gov/35098999/) | 2022 | Preclinical screening (zebrafish) | Dis Model Mech | Drug screen identifying candidate neuroprotective therapies after intracerebral haemorrhage (the role of quinapril is not confirmed) |

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1968N | ACQUIN | Quinapril | Tablet 5 mg (as hydrochloride) | Valid |
| 1969P | APO-Quinapril | Quinapril | Tablet 10 mg (as hydrochloride) | Valid |
| 1970Q | APO-Quinapril | Quinapril | Tablet 20 mg (as hydrochloride) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-quinapril-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Quinapril the data hold 3 PBS item(s): 3 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 5 mg (as hydrochloride) | 1 |
| Form and strength | Tablet 10 mg (as hydrochloride) | 1 |
| Form and strength | Tablet 20 mg (as hydrochloride) | 1 |
| Brand listed on the PBS | APO-Quinapril | 2 |
| Brand listed on the PBS | ACQUIN | 1 |
| Ingredient(s) | Quinapril | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 3 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-quinapril-1 -->

## Safety Considerations

- **Contraindications and conditions of concern (from the knowledge graph, not label text)**: Kidney disease, anuria, liver disease, hepatic encephalopathy, pancreatitis, angioedema (including hereditary and ACE inhibitor-induced forms), systemic lupus erythematosus and other connective tissue diseases, diabetes mellitus and diabetic ketoacidosis, potassium deficiency, hypotension, neutropenia and agranulocytosis, hyperparathyroidism, gout and hyperuricaemia, and neonatal jaundice. These are model-derived associations and should be verified against the Product Information.
- **Drug Interactions**: 100 interactions were identified.
  - **Major**: potassium citrate (risk of hyperkalaemia).
  - **Moderate (examples)**: metformin, canagliflozin, dapagliflozin, chlorpropamide, acetylsalicylic acid, corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), doxycycline, tetracycline, bupropion, morphine and atropine.
- **Additional considerations**: ACE inhibitors carry a known risk of acute renal failure in bilateral renal artery stenosis, which matters for renovascular hypertension. ACE inhibitor cough may be relevant in patients with chronic lung disease.

Please also refer to the TGA-approved Product Information (PI) for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high (0.9986), but there are no clinical trials or publications for this indication, so the evidence level is L5. The indication is also largely an extension of quinapril's existing hypertension use rather than a distinct repurposing opportunity.

**To proceed, the following is needed:**
- Review of the TGA-approved Product Information, including the approved indications, warnings and contraindications (the ARTG indication text and label safety data were unavailable)
- Mechanism of action data
- Clinical studies or a systematic literature search specific to malignant hypertension with renal involvement
- A renal safety assessment, particularly for renovascular disease and existing kidney impairment
- If a distinct opportunity is wanted, further evaluation of pulmonary hypertension (L4), starting with clinical feasibility and safety review

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: quinapril prescribing information, Proficient Rx LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f33dbbb1-1a4a-42b0-a5c5-3ac905823206) |
| 2026-12-25 | PBS listing facts for Australia (counted over 3 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

