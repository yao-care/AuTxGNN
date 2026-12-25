---
layout: default
title: Olmesartan
parent: Model Prediction Only (L5)
nav_order: 523
evidence_level: L5
indication_count: 10
last_modified_at: 2026-12-01
description: "Olmesartan: predicted new indication Prinzmetal angina (evidence level L5). Approved use: Not available in the data compiled for this report (olmesartan is an…"
monitor_inn: "Olmesartan"
predicted_indications: ["Prinzmetal angina", "hypotrichosis simplex of the scalp", "migraine disorder", "alopecia", "pulmonary hypertension", "congenital hypotrichosis milia", "diffuse alopecia areata", "migraine with brainstem aura", "kyphoscoliotic heart disease", "open-angle glaucoma"]
---

# Olmesartan
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Olmesartan: From Hypertension to Prinzmetal Angina
{: .text-alpha }

## One-Sentence Summary

Olmesartan is an angiotensin II receptor blocker (ARB) that is registered in Australia as an oral tablet. The approved indication text was not available in the data compiled for this report. The TxGNN model predicts it may be effective for **Prinzmetal angina**, but **no clinical trials and no publications** currently support this prediction. The strongest evidence among the top 10 predictions is for **migraine disorder** (3 publications, including a 2019 systematic review of ACE inhibitors and ARBs).

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (olmesartan is an ARB, generally used for hypertension) |
| Predicted New Indication | Prinzmetal angina |
| TxGNN Prediction Score | 0.9984 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (at least 20 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | at least 20 |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for olmesartan: "Angiotensin II is formed from angiotensin I in a reaction catalyzed by angiotensin converting enzyme (ACE, kininase II). Angiotensin II is the principal pressor agent of the renin-angiotensin system, with effects that include vasoconstriction, stimulation of synthesis and release of aldosterone, cardiac stimulation and renal reabsorption of sodium. […] Olmesartan blocks the vasoconstrictor effects of angiotensin II by selectively blocking the binding of angiotensin II to the AT 1 receptor in vascular smooth muscle." ([DailyMed: Benicar (olmesartan medoxomil) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dc3f1fd4-5578-4c5d-be7b-12e3f8f3e7df), label version 2025-09-23; accessed 2026-12-01.) Based on known information, olmesartan is an angiotensin II type 1 (AT1) receptor blocker. It lowers blood pressure and may modestly improve endothelial function.

Prinzmetal (vasospastic) angina is driven mainly by coronary vasospasm. Calcium channel blockers and nitrates are the standard therapy. A link to AT1 blockade is plausible only indirectly, through vascular tone and endothelial effects. The high TxGNN score is a computational prediction only. No trials or literature were found to support it.

**Other predictions in the top 10**

- **Migraine disorder (rank 3)** has the most substantial support. Renin-angiotensin system modulation may reduce migraine frequency through effects on vascular tone, inflammation and sympathetic activity. Evidence is limited to small studies in hypertensive populations. Generalisability to normotensive patients is uncertain.
- **Pulmonary hypertension (rank 5)** has preclinical support only (rat and mouse models). There is no human efficacy data.
- **Open-angle glaucoma (rank 10)** has only indirect evidence.
- **Hair disorders (ranks 2, 4, 6, 7)** have no plausible mechanistic link and no clinical evidence. These predictions appear to arise from network associations rather than relevant biology.
- **Migraine with brainstem aura (rank 8) and kyphoscoliotic heart disease (rank 9)** are speculative extrapolations without direct evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials are registered for Prinzmetal angina.

For reference, the only trial retrieved among the top 10 predictions was listed under pulmonary hypertension and is not relevant to that indication:

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04330300](https://clinicaltrials.gov/study/NCT04330300) | Phase 4 | Suspended | 2414 | CORONACION: continuation of ACE inhibitors/ARBs in COVID-19. It does not address pulmonary hypertension. |

---

## Literature Evidence

Currently no related literature is available for Prinzmetal angina. The table below lists the most relevant publications found for the other top predictions (migraine and pulmonary hypertension).

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31515634](https://pubmed.ncbi.nlm.nih.gov/31515634/) | 2019 | Systematic review | Curr Pain Headache Rep | ACE inhibitors and ARBs for preventing episodic migraine in adults; identifies research gaps and guides future trials (migraine) |
| [16618270](https://pubmed.ncbi.nlm.nih.gov/16618270/) | 2006 | Clinical study | Headache | Effect of olmesartan on migraine frequency and severity in patients with hypertension or prehypertension (migraine) |
| [16942482](https://pubmed.ncbi.nlm.nih.gov/16942482/) | 2006 | Commentary | Headache | Commentary on olmesartan, migraine and blood pressure (migraine) |
| [18209564](https://pubmed.ncbi.nlm.nih.gov/18209564/) | 2008 | Preclinical | J Cardiovasc Pharmacol | Olmesartan medoxomil tested in the rat monocrotaline model of pulmonary hypertension |
| [16336959](https://pubmed.ncbi.nlm.nih.gov/16336959/) | 2005 | Preclinical | Eur J Pharmacol | Olmesartan medoxomil in chronic hypoxic rats, assessing hypoxic pulmonary hypertension |
| [17089097](https://pubmed.ncbi.nlm.nih.gov/17089097/) | 2006 | Preclinical | Naunyn Schmiedebergs Arch Pharmacol | Olmesartan and hypoxia-induced ERK1/2 activation and pro-inflammatory signals in the mouse lung |

---

<!-- review:begin au-lt-20261225-olmesartan-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Olmesartan as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01089452](https://clinicaltrials.gov/study/NCT01089452) | Angiotensin Receptor Blocker Combined With Calcium Antagonist Evaluation of Safety and Lowering of Systolic Blood Pressure Study | Phase 4 | Withdrawn | 0 | Alfred Hospital | – |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-olmesartan-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2147B | Olmesartan - MYL | Olmesartan | Tablet containing olmesartan medoxomil 20 mg | Valid |
| 2148C | Olmesartan - MYL | Olmesartan | Tablet containing olmesartan medoxomil 40 mg | Valid |
| 2161R | Olmesartan HCT - MYL 20/12.5 | Olmesartan + hydrochlorothiazide | Tablet containing olmesartan medoxomil 20 mg with hydrochlorothiazide 12.5 mg | Valid |
| 2166B | Olmesartan HCT - MYL 40/12.5 | Olmesartan + hydrochlorothiazide | Tablet containing olmesartan medoxomil 40 mg with hydrochlorothiazide 12.5 mg | Valid |
| 2170F | Olmesartan HCT - MYL 40/25 | Olmesartan + hydrochlorothiazide | Tablet containing olmesartan medoxomil 40 mg with hydrochlorothiazide 25 mg | Valid |
| 5292M | Olmesartan/Amlodipine - MYL 20/5 | Olmesartan + amlodipine | Tablet containing olmesartan medoxomil 20 mg with amlodipine 5 mg (as besilate) | Valid |
| 5293N | Olmesartan/Amlodipine - MYL 40/5 | Olmesartan + amlodipine | Tablet containing olmesartan medoxomil 40 mg with amlodipine 5 mg (as besilate) | Valid |
| 5294P | Olmesartan/Amlodipine - MYL 40/10 | Olmesartan + amlodipine | Tablet containing olmesartan medoxomil 40 mg with amlodipine 10 mg (as besilate) | Valid |
| 10005N | Sevikar HCT 20/5/12.5 | Olmesartan + amlodipine + hydrochlorothiazide | Tablet containing olmesartan medoxomil 20 mg with amlodipine 5 mg (as besilate) and hydrochlorothiazide 12.5 mg | Valid |
| 13447R | Olmesartan HCT - MYL 20/12.5 | Olmesartan + hydrochlorothiazide | Tablet containing olmesartan medoxomil 20 mg with hydrochlorothiazide 12.5 mg | Valid |
| 13449W | Olmesartan/Amlodipine - MYL 20/5 | Olmesartan + amlodipine | Tablet containing olmesartan medoxomil 20 mg with amlodipine 5 mg (as besilate) | Valid |
| 13481M | Sevikar HCT 20/5/12.5 | Olmesartan + amlodipine + hydrochlorothiazide | Tablet containing olmesartan medoxomil 20 mg with amlodipine 5 mg (as besilate) and hydrochlorothiazide 12.5 mg | Valid |
| 13482N | Sevikar HCT 40/10/12.5 | Olmesartan + amlodipine + hydrochlorothiazide | Tablet containing olmesartan medoxomil 40 mg with amlodipine 10 mg (as besilate) and hydrochlorothiazide 12.5 mg | Valid |
| 13505T | Olmesartan - MYL | Olmesartan | Tablet containing olmesartan medoxomil 20 mg | Valid |
| 13512E | Sevikar HCT 40/5/25 | Olmesartan + amlodipine + hydrochlorothiazide | Tablet containing olmesartan medoxomil 40 mg with amlodipine 5 mg (as besilate) and hydrochlorothiazide 25 mg | Valid |
| 13533G | Olmesartan - MYL | Olmesartan | Tablet containing olmesartan medoxomil 40 mg | Valid |
| 13601W | Olmesartan HCT - MYL 40/12.5 | Olmesartan + hydrochlorothiazide | Tablet containing olmesartan medoxomil 40 mg with hydrochlorothiazide 12.5 mg | Valid |
| 13602X | Olmesartan HCT - MYL 40/25 | Olmesartan + hydrochlorothiazide | Tablet containing olmesartan medoxomil 40 mg with hydrochlorothiazide 25 mg | Valid |
| 13943W | Olmesartan/Amlodipine - MYL 40/10 | Olmesartan + amlodipine | Tablet containing olmesartan medoxomil 40 mg with amlodipine 10 mg (as besilate) | Valid |
| 13964Y | Olmesartan/Amlodipine - MYL 40/5 | Olmesartan + amlodipine | Tablet containing olmesartan medoxomil 40 mg with amlodipine 5 mg (as besilate) | Valid |

The table shows 20 of 26 PBS items for this ingredient in these data (items on the current PBS Schedule first).

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-olmesartan-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Olmesartan the data hold 20 PBS item(s): 20 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing olmesartan medoxomil 20 mg | 2 |
| Form and strength | Tablet containing olmesartan medoxomil 40 mg | 2 |
| Form and strength | Tablet containing olmesartan medoxomil 20 mg with hydrochlorothiazide 12.5 mg | 2 |
| Form and strength | Tablet containing olmesartan medoxomil 20 mg with amlodipine 5 mg (as besilate) | 2 |
| Form and strength | Tablet containing olmesartan medoxomil 40 mg with hydrochlorothiazide 12.5 mg | 2 |
| Form and strength | Tablet containing olmesartan medoxomil 40 mg with hydrochlorothiazide 25 mg | 2 |
| Form and strength | 5 further value(s) | 8 |
| Brand listed on the PBS | Olmesartan - MYL | 4 |
| Brand listed on the PBS | Olmesartan HCT - MYL 20/12.5 | 2 |
| Brand listed on the PBS | Olmesartan/Amlodipine - MYL 20/5 | 2 |
| Brand listed on the PBS | Olmesartan HCT - MYL 40/12.5 | 2 |
| Brand listed on the PBS | Olmesartan HCT - MYL 40/25 | 2 |
| Brand listed on the PBS | Olmesartan/Amlodipine - MYL 40/10 | 2 |
| Brand listed on the PBS | 4 further value(s) | 6 |
| Ingredient(s) | Olmesartan + hydrochlorothiazide | 6 |
| Ingredient(s) | Olmesartan + amlodipine | 6 |
| Ingredient(s) | Olmesartan | 4 |
| Ingredient(s) | Olmesartan + amlodipine + hydrochlorothiazide | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 20 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-olmesartan-1 -->

## Safety Considerations

**Drug Interactions:** The interaction screen identified 94 potential interactions. The main ones are:

- **Major:** potassium bicarbonate and potassium chloride (risk of raised potassium).
- **Moderate:** a range of insulin products, exenatide, hydrocortisone, eluxadoline and polyethylene glycol 3350 with electrolytes.

Warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for these. As with ARBs generally, use in pregnancy is a recognised concern.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The Prinzmetal angina prediction rests on a model score alone, with no trials or publications and only an indirect mechanistic link. Calcium channel blockers and nitrates remain the established therapy. Migraine is the more promising direction (L3 evidence, class-level signal), but the data are limited and come from small studies in hypertensive patients.

**To proceed, the following is needed:**
- The approved indication, warnings and contraindications from the TGA Product Information
- Detailed mechanism of action data
- For migraine: a focused review of ARB migraine-prevention studies and, if warranted, a trial in normotensive patients
- For Prinzmetal angina: any human or mechanistic evidence comparing olmesartan with standard vasospasm therapy

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Benicar (olmesartan medoxomil) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dc3f1fd4-5578-4c5d-be7b-12e3f8f3e7df) |
| 2026-12-25 | PBS listing facts for Australia (counted over 20 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

