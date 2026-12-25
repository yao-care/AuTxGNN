---
layout: default
title: Telmisartan
parent: Model Prediction Only (L5)
nav_order: 703
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "Telmisartan"
predicted_indications: ["Prinzmetal angina", "brain stem infarction", "ABri amyloidosis", "cerebral artery occlusion", "pulmonary hypertension with unclear multifactorial mechanism", "pulmonary hypertension owing to lung disease and/or hypoxia", "malignant hypertensive renal disease", "intracerebral hemorrhage", "Braddock syndrome"]
description: "Telmisartan: predicted new indication Prinzmetal angina (evidence level L5). In Australia: 18 PBS items (18 currently listed)"
---

# Telmisartan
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

## Telmisartan: Prinzmetal angina
{: .text-alpha }

## One-Sentence Summary

Telmisartan is an angiotensin receptor blocker, originally used to treat hypertension and to reduce the risk of stroke and cerebrovascular disease.
The data compiled for this report cover 10 predicted new indications. The best-supported is **Intracerebral Haemorrhage** (secondary prevention), with **3 clinical trials** and **11 publications**, though the key trial tests a triple-pill combination and the effect cannot be attributed to telmisartan alone.
The top-ranked prediction by TxGNN score, **Prinzmetal angina**, has no supporting trials or literature.

> **Note on indication selection:** The top-ranked prediction (Prinzmetal angina) is model-only (L5, Hold). This report therefore centres on the best-evidenced candidate, intracerebral haemorrhage, and summarises the others in a short table.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Prinzmetal angina |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 (intracerebral haemorrhage) |
| Australia Market Status | Listed on the PBS Schedule (18 of 18 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 18 (valid: 18) |
| Recommended Decision | Proceed with Guardrails (intracerebral haemorrhage); Hold for the other predictions without evidence |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for telmisartan: "Angiotensin II is formed from angiotensin I in a reaction catalyzed by angiotensin-converting enzyme (ACE, kininase II). Angiotensin II is the principal pressor agent of the reninangiotensin system, with effects that include vasoconstriction, stimulation of synthesis and release of aldosterone, cardiac stimulation, and renal reabsorption of sodium. […] Telmisartan blocks the vasoconstrictor and aldosterone-secreting effects of angiotensin II by selectively blocking the binding of angiotensin II to the AT 1 receptor in many tissues, such as vascular smooth muscle and the adrenal gland." ([DailyMed: telmisartan prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56a72ddf-c2a2-45ce-91b1-1fcfbff52c10), label version 2026-11-02; accessed 2026-11-19.) Telmisartan is known as an angiotensin II type 1 (AT1) receptor blocker, and preclinical papers also describe partial PPAR-gamma agonist activity. These are the mechanisms discussed in the retrieved literature.

Blood pressure lowering is the main proven way to prevent recurrent stroke. Telmisartan is already used for hypertension and stroke-related conditions, so extending it to prevent recurrent intracerebral haemorrhage is a logical step. The TRIDENT trial tested a single-pill combination of three low-dose antihypertensives, which includes telmisartan, in patients with previous intracerebral haemorrhage. Animal studies also report anti-inflammatory and antioxidant effects in intracerebral and subarachnoid haemorrhage models.

An important caveat is that TRIDENT used a combination pill. Any benefit seen cannot be assigned to telmisartan on its own.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02699645](https://clinicaltrials.gov/study/NCT02699645) | Phase 3 | Completed | 1671 | TRIDENT: double-blind, placebo-controlled trial of a low-dose triple-pill BP-lowering strategy on top of standard care to prevent recurrent stroke after intracerebral haemorrhage. Telmisartan is one component. |
| [NCT03783754](https://clinicaltrials.gov/study/NCT03783754) | NA | Terminated | 4 | TRIDENT MRI sub-study. Too small to give usable evidence. |
| [NCT03785067](https://clinicaltrials.gov/study/NCT03785067) | Phase 3 | Terminated | 1 | TRIDENT cognitive sub-study (memory decline). No analysable data. |

For cerebral artery occlusion, NCT01075698 (Phase 4, completed, 1228 participants) examined telmisartan versus ordinary therapy in high-risk hypertensive patients for cardiovascular prevention. It is only indirectly relevant.

No Australian New Zealand Clinical Trials Registry (ANZCTR) identifiers were included in the data compiled for this report.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42019018](https://pubmed.ncbi.nlm.nih.gov/42019018/) | 2026 | RCT | N Engl J Med | TRIDENT main publication: three low-dose antihypertensives in a single pill after intracerebral haemorrhage. Only the background statement was available in the compiled data, so results should be read directly. |
| [34994269](https://pubmed.ncbi.nlm.nih.gov/34994269/) | 2022 | Trial protocol | Int J Stroke | TRIDENT rationale and design: single-pill combination for secondary prevention in high-risk patients. |
| [24636673](https://pubmed.ncbi.nlm.nih.gov/24636673/) | 2014 | Post-hoc RCT analysis | Int J Stroke | PRoFESS: ischaemic and haemorrhagic stroke recurrence rates across race-ethnic groups. |
| [17538008](https://pubmed.ncbi.nlm.nih.gov/17538008/) | 2007 | Preclinical | J Pharmacol Exp Ther | Telmisartan reduced apoptosis, inflammation and oxidative stress in rats with intracerebral haemorrhage. |
| [27078703](https://pubmed.ncbi.nlm.nih.gov/27078703/) | 2016 | Preclinical | Neurol Res | Telmisartan reduced oxidative stress and vasospasm after subarachnoid haemorrhage in animals. |
| [15834293](https://pubmed.ncbi.nlm.nih.gov/15834293/) | 2005 | Preclinical | J Hypertens | Telmisartan versus ramipril on cerebrovascular structure in hypertensive rats. |
| [22957022](https://pubmed.ncbi.nlm.nih.gov/22957022/) | 2012 | Preclinical | PLoS One | Short-term candesartan versus telmisartan effects on pial arteriole diameter in hypertensive rats. |

Several other retrieved papers were case reports or not specific to telmisartan and are not listed.

For cerebral artery occlusion (L3), the literature is preclinical only, mainly rodent stroke models showing reduced infarct volume, oxidative stress and inflammation, with synergy reported alongside nimodipine.

---

<!-- review:begin au-lt-20261225-telmisartan-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Telmisartan as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00153101](https://clinicaltrials.gov/study/NCT00153101) | Effectiveness and Safety of Ramipril Alone Compared With Telmisartan Alone and in Combination With Ramipril in Patients at High Risk for Cardiovascula… | Phase 4 | Completed | 31546 | 502.373.0534 The Canberra Hospital · 502.373.0536 Royal Prince Alfred Hospital · 502.373.0544 Coffs Harbour Cardiovascular Clinic and 30 more site(s) | 2001-11 |
| [NCT00168857](https://clinicaltrials.gov/study/NCT00168857) | A Prospective, Randomised, Double-blind, Double-dummy, Forced-titration, Multicentre, Parallel Group, One Year Treatment Trial to Compare Telmisartan… | Phase 4 | Completed | 860 | Boehringer Ingelheim Investigational Site · Lyell McEwin Hospital Department of medicine · Geelong Clinical Research Centre | 2003-07-09 |
| [NCT00239538](https://clinicaltrials.gov/study/NCT00239538) | SMOOTH - Blood Pressure Control in Diabetic/Obese Patients | Phase 4 | Completed | 840 | Boehringer Ingelheim Investigational Site · Emeritus Research | 2003-01 – 2004-12 |
| [NCT02699645](https://clinicaltrials.gov/study/NCT02699645) | Triple Therapy Prevention of Recurrent Intracerebral Disease EveNts Trial | Phase 3 | Completed | 1671 | Liverpool Hospital · Port Macquarie Base Hospital · Royal Prince Alfred Hospital and 4 more site(s) | 2017-09-28 – 2025-08-27 |
| [NCT04518293](https://clinicaltrials.gov/study/NCT04518293) | Efficacy and Safety of GMRx2 Compared to Dual Combinations for the Treatment of Hypertension | Phase 3 | Completed | 1385 | Castle Hill Medical Centre · Princess Alexandra Hospital - Hypertension Unit · Hudson Institute of Medical Research and 3 more site(s) | 2021-07-09 – 2023-09-01 |
| [NCT00553267](https://clinicaltrials.gov/study/NCT00553267) | Telmisartan/Amlodipine (80/10) vs. Telmisartan/Amlodipine (40/10) vs. amlodipine10 in Resistant Hypertension | Phase 3 | Completed | 947 | 1235.6.61003 Boehringer Ingelheim Investigational Site · 1235.6.61004 Boehringer Ingelheim Investigational Site · 1235.6.61002 Boehringer Ingelheim Investigational Site and 2 more site(s) | 2007-11 |
| [NCT00624052](https://clinicaltrials.gov/study/NCT00624052) | 26-week Open Study of telmisartan40mg+amlodipine10mg or telmisartan80mg+amlodipine10 mg in Hypertension | Phase 3 | Completed | 838 | 1235.8.61003 Boehringer Ingelheim Investigational Site · 1235.8.61004 Boehringer Ingelheim Investigational Site · 1235.8.61002 Boehringer Ingelheim Investigational Site and 2 more site(s) | 2008-03 |
| [NCT04518306](https://clinicaltrials.gov/study/NCT04518306) | Efficacy and Safety of GMRx2 Compared to Placebo for the Treatment of Hypertension | Phase 3 | Completed | 755 | Castle Hill Medical Centre · Hudson Institute of Medical Research · Barwon Health, Geelong University Hospital and 2 more site(s) | 2021-06-14 – 2023-10-18 |
| [NCT03785067](https://clinicaltrials.gov/study/NCT03785067) | Triple Therapy Prevention of Recurrent Intracerebral Disease EveNts Trial (TRIDENT) Cognitive Sub-Study | Phase 3 | Terminated | 1 | Liverpool Hospital · Royal Prince Alfred Hospital · Royal Melbourne Hospital | 2020-02-27 – 2021-02-03 |
| [NCT06483789](https://clinicaltrials.gov/study/NCT06483789) | Efficacy and Safety of HB-1 for Panic Disorder | Phase 2 | Terminated | 170 | Paratus Clinical Research Canberra · Paratus Clinical Research Western Sydney · Novatrials and 16 more site(s) | 2024-10-29 – 2026-09-09 |
| [NCT03783754](https://clinicaltrials.gov/study/NCT03783754) | Triple Therapy Prevention of Recurrent Intracerebral Disease EveNts Trial Magnetic Resonance Imaging Sub-study | N/A | Terminated | 4 | Liverpool Hospital · Sunshine Coast University Hospital · Royal Melbourne Hospital | 2018-08-09 – 2021-03-21 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 11 record(s) found; 11 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-telmisartan-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8355R | Micardis | Telmisartan | Tablet 40 mg | Valid |
| 8356T | Micardis | Telmisartan | Tablet 80 mg | Valid |
| 8622T | Teltartan HCT 40/12.5 | Telmisartan + hydrochlorothiazide | Tablet 40 mg-12.5 mg | Valid |
| 8623W | Teltartan HCT 80/12.5 | Telmisartan + hydrochlorothiazide | Tablet 80 mg-12.5 mg | Valid |
| 8978M | ARX-Telmisartan/Amlodipine | Telmisartan + amlodipine | Tablet 40 mg-5 mg (as besilate) | Valid |
| 8979N | ARX-Telmisartan/Amlodipine | Telmisartan + amlodipine | Tablet 40 mg-10 mg (as besilate) | Valid |
| 8980P | ARX-Telmisartan/Amlodipine | Telmisartan + amlodipine | Tablet 80 mg-5 mg (as besilate) | Valid |
| 8981Q | ARX-Telmisartan/Amlodipine | Telmisartan + amlodipine | Tablet 80 mg-10 mg (as besilate) | Valid |
| 9381R | Teltartan HCT 80/25 | Telmisartan + hydrochlorothiazide | Tablet 80 mg-25 mg | Valid |
| 13437F | Micardis | Telmisartan | Tablet 40 mg | Valid |
| 13450X | ARX-Telmisartan/Amlodipine | Telmisartan + amlodipine | Tablet 80 mg-5 mg (as besilate) | Valid |
| 13451Y | ARX-Telmisartan/Amlodipine | Telmisartan + amlodipine | Tablet 80 mg-10 mg (as besilate) | Valid |
| 13483P | ARX-Telmisartan/Amlodipine | Telmisartan + amlodipine | Tablet 40 mg-5 mg (as besilate) | Valid |
| 13515H | ARX-Telmisartan/Amlodipine | Telmisartan + amlodipine | Tablet 40 mg-10 mg (as besilate) | Valid |
| 13546Y | Teltartan HCT 40/12.5 | Telmisartan + hydrochlorothiazide | Tablet 40 mg-12.5 mg | Valid |
| 13574K | Teltartan HCT 80/12.5 | Telmisartan + hydrochlorothiazide | Tablet 80 mg-12.5 mg | Valid |
| 13593K | Micardis | Telmisartan | Tablet 80 mg | Valid |
| 13607E | Teltartan HCT 80/25 | Telmisartan + hydrochlorothiazide | Tablet 80 mg-25 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

## Other Predicted Indications

| Rank | Predicted Indication | TxGNN Score | Evidence Level | Comment |
|---|---|---|---|---|
| 1 | Prinzmetal angina | 0.9998 | L5 | Prediction only; no trials or literature |
| 2 | Brain stem infarction | 0.9998 | L5 | Within the original stroke scope, but no direct evidence |
| 3 | ABri amyloidosis | 0.9997 | L5 | Prediction only |
| 4 | Cerebral artery occlusion | 0.9995 | L3 | Preclinical data and one indirect Phase 4 trial |
| 5 | Pulmonary hypertension, unclear multifactorial mechanism | 0.9993 | L5 | Prediction only |
| 6 | Pulmonary hypertension due to lung disease/hypoxia | 0.9993 | L5 | Indirect animal, in vitro and altitude studies only |
| 8 | Malignant hypertensive renal disease | 0.9993 | L5 | Prediction only |
| 9 | Intracerebral haemorrhage | 0.9993 | L5 | Phase 3 TRIDENT (combination therapy) |
| 10 | Braddock syndrome | 0.9992 | L5 | Prediction only; no identifiable mechanistic basis |

---

<!-- review:begin au-lf-20261225-telmisartan-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Telmisartan the data hold 18 PBS item(s): 18 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 40 mg | 2 |
| Form and strength | Tablet 80 mg | 2 |
| Form and strength | Tablet 80 mg-5 mg (as besilate) | 2 |
| Form and strength | Tablet 80 mg-10 mg (as besilate) | 2 |
| Form and strength | Tablet 40 mg-5 mg (as besilate) | 2 |
| Form and strength | Tablet 40 mg-10 mg (as besilate) | 2 |
| Form and strength | 3 further value(s) | 6 |
| Brand listed on the PBS | ARX-Telmisartan/Amlodipine | 8 |
| Brand listed on the PBS | Micardis | 4 |
| Brand listed on the PBS | Teltartan HCT 40/12.5 | 2 |
| Brand listed on the PBS | Teltartan HCT 80/12.5 | 2 |
| Brand listed on the PBS | Teltartan HCT 80/25 | 2 |
| Ingredient(s) | Telmisartan + amlodipine | 8 |
| Ingredient(s) | Telmisartan + hydrochlorothiazide | 6 |
| Ingredient(s) | Telmisartan | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 18 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-telmisartan-1 -->

## Safety Considerations

- **Contraindications (from the knowledge graph, not label text):** liver failure, hepatic coma/encephalopathy, cholestasis (including benign recurrent and familial intrahepatic forms), liver and gallbladder disease, kidney disease, anuria, renal artery obstruction, pancreatitis, diabetes mellitus and diabetic ketoacidosis, gout, hyperuricaemia, hypotensive disorders, systemic lupus erythematosus (including paediatric), potassium deficiency, hypercalcaemia, hyperparathyroidism, osteitis fibrosa, nephrocalcinosis, phosphorus metabolism disease, pyoureter and neonatal jaundice. These come from a model knowledge graph and should be verified against the TGA-approved Product Information.
- **Drug Interactions:** 100 interactions were identified; 20 were reviewed here. Two are classed as **Major**: potassium citrate and potassium bicarbonate (consistent with a risk of raised potassium). Moderate interactions include corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), aspirin, morphine, bupropion, SGLT2 inhibitors (canagliflozin, dapagliflozin, empagliflozin), insulin and exenatide, dronabinol, and bowel-preparation agents (picosulfuric acid, sodium sulfate, polyethylene glycol with electrolytes).

Label warnings and contraindications from the Product Information were not available. Please refer to the TGA-approved Product Information (PI) for full safety information.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails (intracerebral haemorrhage only). Hold for all other predictions without evidence.**

**Rationale:**
- A completed Phase 3 trial (TRIDENT, 1671 participants) tested a telmisartan-containing triple pill after intracerebral haemorrhage, and the NEJM publication has appeared. However, the combination design means telmisartan's individual contribution is unknown, and only one Phase 3 trial supports it (L2).
- The remaining predictions rest on the model alone or on preclinical data, and do not currently justify progression.

**To proceed, the following is needed:**
- Review of the full TRIDENT results (primary outcome, blood pressure effect, safety), which were not available in the compiled data
- Assessment of whether the effect can be attributed to telmisartan or only to the combination
- Mechanism of action data and TGA Product Information warnings and contraindications (both currently missing; label safety data is a blocking gap for safety screening)
- Approved indication text for the Australian ARTG entry
- Confirmation of the knowledge-graph contraindications (renal, hepatic, potassium-related) against the Product Information
- A safety review before any consideration of renovascular or renal indications

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: telmisartan prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=56a72ddf-c2a2-45ce-91b1-1fcfbff52c10) |
| 2026-12-25 | PBS listing facts for Australia (counted over 18 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 11 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

