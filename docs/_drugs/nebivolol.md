---
layout: default
title: Nebivolol
parent: Model Prediction Only (L5)
nav_order: 497
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "Nebivolol"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "Braddock syndrome"]
description: "Nebivolol: predicted new indication Malignant hypertensive renal disease (evidence level L5). In Australia: 6 PBS items (6 currently listed)"
---

# Nebivolol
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

## Nebivolol: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Nebivolol is a third-generation beta-blocker, originally used to treat hypertension.
The TxGNN model predicts it may be effective for **malignant hypertensive renal disease**, but **no clinical trials** and **no publications** currently support this specific prediction.
The score most likely reflects its similarity to the already-approved hypertension indication.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9942 |
| Evidence Level | L5 (model prediction only) |
| Australia Market Status | Listed on the PBS Schedule (6 of 6 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 6 (valid: 6) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for nebivolol: "The mechanism of action of the antihypertensive response of BYSTOLIC has not been definitively established. Possible factors that may be involved include: decreased heart rate, decreased myocardial contractility, diminution of tonic sympathetic outflow to the periphery from cerebral vasomotor centers, suppression of renin activity and vasodilation and decreased peripheral vascular resistance." ([DailyMed: Bystolic (nebivolol hydrochloride) prescribing information, Allergan, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8b8ad213-1dc8-454e-a524-075685c0e1a8), label version 2024-08-01; accessed 2026-11-19.) From general pharmacology, nebivolol is a highly beta-1-selective blocker that also promotes nitric oxide-mediated vasodilation. Its efficacy in hypertension is established.

**Other predicted indications (for context):**

| Rank | Predicted Indication | Score | Evidence Level | Comment |
|---|---|---|---|---|
| 2 | Malignant hypertensive renal disease | 0.9942 | L5 | Theoretical blood pressure-lowering benefit. Rodent renoprotection data come from other indications. |
| 3 | Pulmonary hypertension owing to lung disease and/or hypoxia | 0.9939 | L5 | Only indirect preclinical and beta-blocker safety literature. Beta-blockers are generally not recommended in pulmonary arterial hypertension, so a safety signal must be excluded first. |
| 4 | Pulmonary hypertension, unclear multifactorial mechanism | 0.9939 | L5 | No evidence. Risk of reduced right ventricular output. |
| 5 | Braddock syndrome | 0.9914 | L5 | No identifiable mechanistic link. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. |

---

## Clinical Trial Evidence

Currently no related clinical trials registered for malignant renovascular hypertension.

For context, trials were found for other predicted indications:

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00517725](https://clinicaltrials.gov/study/NCT00517725) | Phase 4 | Completed | 60 | Nebivolol vs bisoprolol vs carvedilol in heart failure: effects on exercise capacity, hypoxia, chemoreceptor response and pulmonary function. Relevant to chronic pulmonary heart disease only indirectly. |
| [NCT06424834](https://clinicaltrials.gov/study/NCT06424834) | Phase 2/3 | Recruiting | 150 | Targeted medical therapy vs placebo for angina with non-obstructive coronary arteries (MVP-ANOCA). It is unclear whether nebivolol is an arm, and no results are available. Indirect relevance to Prinzmetal angina. |

No ANZCTR identifiers were available in the data compiled for this report.

---

## Literature Evidence

No literature is available for malignant hypertensive renal disease. The most relevant publications found for other predicted indications are below (all indirect).

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [23506636](https://pubmed.ncbi.nlm.nih.gov/23506636/) | 2013 | Randomised comparative study | Int J Cardiol | CARNEBI: carvedilol vs nebivolol vs bisoprolol in moderate heart failure. |
| [21883997](https://pubmed.ncbi.nlm.nih.gov/21883997/) | 2012 | RCT | Cardiovasc Ther | Nebivolol vs carvedilol on exercise performance at high altitude in healthy subjects. |
| [15031571](https://pubmed.ncbi.nlm.nih.gov/15031571/) | 2004 | Clinical study | Respiration | Nebivolol vs nifedipine over two weeks in hypertensive patients with COPD. |
| [21516766](https://pubmed.ncbi.nlm.nih.gov/21516766/) | 2011 | Clinical study | Klin Med | Nebivolol in coronary heart disease with COPD (n=50): lowered blood pressure and heart rate, with no adverse effect on bronchial patency. |
| [19815121](https://pubmed.ncbi.nlm.nih.gov/19815121/) | 2009 | Review | J Am Coll Cardiol | Nebivolol as a third-generation beta-blocker with endothelial NO-mediated effects. |
| [30426333](https://pubmed.ncbi.nlm.nih.gov/30426333/) | 2018 | Review | Drugs | Nebivolol and its fixed-dose combinations in hypertension. |
| [29159953](https://pubmed.ncbi.nlm.nih.gov/29159953/) | 2018 | Cohort | Eur J Heart Fail | Beta-blocker use in heart failure with concurrent COPD in Denmark. |
| [32128711](https://pubmed.ncbi.nlm.nih.gov/32128711/) | 2020 | Preclinical (animal) | Pharmacol Rep | Renal protective effect of nebivolol in rat acute renal injury models. |
| [36947849](https://pubmed.ncbi.nlm.nih.gov/36947849/) | 2023 | Preclinical (animal) | Can J Physiol Pharmacol | Nebivolol protected against methotrexate nephrotoxicity in rats. |
| [34693844](https://pubmed.ncbi.nlm.nih.gov/34693844/) | 2022 | Preclinical (animal) | Drug Chem Toxicol | Nebivolol alleviated methotrexate liver damage in rats. |

---

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 9311C | APO-Nebivolol | Nebivolol | Tablet 5 mg (as hydrochloride) | Valid |
| 9312D | APO-Nebivolol | Nebivolol | Tablet 10 mg (as hydrochloride) | Valid |
| 9316H | Nebilet | Nebivolol | Tablet 1.25 mg (as hydrochloride) | Valid |
| 13441K | APO-Nebivolol | Nebivolol | Tablet 10 mg (as hydrochloride) | Valid |
| 13510C | APO-Nebivolol | Nebivolol | Tablet 5 mg (as hydrochloride) | Valid |
| 13568D | Nebilet | Nebivolol | Tablet 1.25 mg (as hydrochloride) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

Only the oral route is available (tablet).

---

<!-- review:begin au-lf-20261225-nebivolol-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Nebivolol the data hold 6 PBS item(s): 6 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 10 mg (as hydrochloride) | 2 |
| Form and strength | Tablet 5 mg (as hydrochloride) | 2 |
| Form and strength | Tablet 1.25 mg (as hydrochloride) | 2 |
| Brand listed on the PBS | APO-Nebivolol | 4 |
| Brand listed on the PBS | Nebilet | 2 |
| Ingredient(s) | Nebivolol | 6 |

Source: PBS Schedule items as held in the data used for this report; counted over 6 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-nebivolol-1 -->

## Safety Considerations

Product Information warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for label safety information.

**Knowledge-graph contraindication signals** (not label text) include:
- Liver failure, liver disease, gallbladder disease
- Diabetes mellitus, diabetic ketoacidosis, hypoglycaemia
- Peripheral vascular disease, intermittent claudication, peripheral arterial disease
- Atrioventricular block, sick sinus syndrome (including familial)
- Bronchial disease

**Drug interactions:** 100 interactions were identified in the data compiled for this report. The main ones listed are mostly Moderate:
- Epinephrine, morphine, bupropion, lorcaserin
- Corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide)
- Anticholinergics (atropine, hyoscyamine, glycopyrronium, dicyclomine)
- Antidiabetics (canagliflozin, dapagliflozin, chlorpropamide)
- Calcium acetate and calcium phosphate

Minor interactions include acetylsalicylic acid and magnesium oxide.

**Indication-specific cautions:** In pulmonary hypertension, beta-blockade may reduce right ventricular output. In vasospastic angina, the safety of nebivolol is unestablished.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for malignant hypertensive renal disease rests on model score alone (L5), with no trials or publications. The score is likely inflated by similarity to nebivolol's approved hypertension indication.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank)
- TGA Product Information warnings and contraindications (a blocking gap for safety screening)
- Targeted literature review on beta-blockers in renovascular and malignant hypertension
- Clinical evidence (observational or trial) in the predicted indication
- Clarification of the approved indication text for the ARTG entry

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Bystolic (nebivolol hydrochloride) prescribing information, Allergan, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8b8ad213-1dc8-454e-a524-075685c0e1a8) |
| 2026-12-25 | PBS listing facts for Australia (counted over 6 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

