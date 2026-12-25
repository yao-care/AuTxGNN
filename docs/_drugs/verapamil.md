---
layout: default
title: Verapamil
parent: Model Prediction Only (L5)
nav_order: 776
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
monitor_inn: "Verapamil"
predicted_indications: ["obsolete bundle branch block", "malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "Braddock syndrome", "periodic paralysis with transient compartment-like syndrome"]
description: "Verapamil: predicted new indication Obsolete bundle branch block (evidence level L5). In Australia: 10 PBS items (10 currently listed)"
---

# Verapamil
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Verapamil: Obsolete bundle branch block
{: .text-alpha }

## One-Sentence Summary

Verapamil is an L-type calcium channel blocker, originally used for hypertension, atrial fibrillation, angina and ventricular tachycardia.
The TxGNN model's top-ranked prediction is **obsolete bundle branch block**, but the best-supported candidate in the data compiled for this report is **arrhythmogenic right ventricular cardiomyopathy (ARVC)**.
There are **no registered clinical trials** and only **indirect literature** for any candidate, so the evidence is limited to model prediction and background literature.

> The top-ranked prediction by TxGNN score is "obsolete bundle branch block". All other candidates are summarised in the table that follows.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication (top-ranked) | Obsolete bundle branch block |
| TxGNN Prediction Score (top-ranked) | 0.9962 |
| Evidence Level | L5 for the top-ranked prediction; L4 for ARVC |
| Australia Market Status | Listed on the PBS Schedule (10 of 10 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 10 (valid: 10) |
| Recommended Decision | Hold (top-ranked prediction); Research Question (ARVC) |

### All Candidates at a Glance

| Rank | Predicted Indication | Score | Evidence Level | Recommendation |
|---|---|---|---|---|
| 1 | Obsolete bundle branch block | 0.9962 | L5 | Hold |
| 2 | Malignant hypertensive renal disease | 0.9927 | L5 | Hold |
| 4 | Pulmonary hypertension owing to lung disease and/or hypoxia | 0.9926 | L5 | Hold |
| 5 | Pulmonary hypertension with unclear multifactorial mechanism | 0.9926 | L5 | Hold |
| 6 | Braddock syndrome | 0.9915 | L5 | Hold |
| 7 | Periodic paralysis with transient compartment-like syndrome | 0.9908 | L5 | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for verapamil: "Angina: The precise mechanism of action of verapamil hydrochloride as an antianginal agent remains to be fully determined, but includes the following two mechanisms: 1. Relaxation and prevention of coronary artery spasm: Verapamil hydrochloride dilates the main coronary arteries and coronary arterioles, both in normal and ischemic regions, and is a potent inhibitor of coronary artery spasm, whether spontaneous or ergonovine-induced." ([DailyMed: verapamil hydrochloride prescribing information, Preferred Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c7a54ee0-80c0-4c7e-a6a3-cb60142f860c), label version 2026-10-30; accessed 2026-11-19.) Based on known pharmacology, verapamil is an L-type calcium channel blocker. It slows atrioventricular (AV) nodal conduction and relaxes arterial smooth muscle, which underlies its use in hypertension, supraventricular arrhythmias and angina.

**Top-ranked prediction (bundle branch block):** The mechanistic link is weak. Bundle branch block is an infranodal conduction defect, and slowing conduction could make it worse. The disease term is also marked obsolete in the ontology. The high TxGNN score therefore looks like a model artefact rather than a credible new use.

Standard care includes beta-blockers, sotalol, amiodarone and ablation, and verapamil's negative inotropic effect is a concern in cardiomyopathy.

**Other candidates:** The hypertension-related predictions (ranks 2 and 3) are plausible because verapamil lowers blood pressure, but they are managed with other agents in practice. The pulmonary hypertension predictions (ranks 4 and 5) have a plausible vasodilatory rationale, but calcium channel blockers are not recommended for these groups and negative inotropy is a concern with right heart dysfunction. Ranks 6 to 8 and 10 have no clear mechanistic rationale or only a symptomatic link.

## Clinical Trial Evidence

Currently no related clinical trials registered for any of the ten predicted indications.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [24827485](https://pubmed.ncbi.nlm.nih.gov/24827485/) | 2014 | Case report | Intern Med | Verapamil-sensitive fascicular ventricular tachycardia in a patient with isolated left ventricular noncompaction |
| [18375968](https://pubmed.ncbi.nlm.nih.gov/18375968/) | 2008 | Case report | Europace | Electrical storm in a patient with ARVC and an SCN5A mutation |
| [15475817](https://pubmed.ncbi.nlm.nih.gov/15475817/) | 2004 | Review | AACN Clin Issues | Diagnosis and treatment of idiopathic ventricular tachycardia |
| [11729615](https://pubmed.ncbi.nlm.nih.gov/11729615/) | 2001 | Review | Lijec Vjesn | Current management of ventricular tachycardia |
| [8869252](https://pubmed.ncbi.nlm.nih.gov/8869252/) | 1996 | Review | Arch Mal Coeur Vaiss | Idiopathic monomorphic ventricular tachycardia |
| [8846953](https://pubmed.ncbi.nlm.nih.gov/8846953/) | 1995 | Review | Harefuah | Arrhythmogenic right ventricular dysplasia: clinical description of a case and overview |
| [8213549](https://pubmed.ncbi.nlm.nih.gov/8213549/) | 1993 | Cohort | Am J Cardiol | Reentry with an excitable gap in sustained VT unrelated to coronary artery disease, including ARVD patients |
| [7884360](https://pubmed.ncbi.nlm.nih.gov/7884360/) | 1994 | Cohort | J Electrocardiol | Signal-averaged ECG in patients with VT, including ARVD and verapamil-sensitive left ventricular tachycardia |

For pulmonary hypertension due to lung disease or hypoxia (rank 4), the most relevant paper is a 1985 review, [PMID 3881914](https://pubmed.ncbi.nlm.nih.gov/3881914/) (Packer, Am J Cardiol), on calcium-channel antagonists for pulmonary hypertension. The remaining papers retrieved for that candidate are mostly preclinical or unrelated.

<!-- review:begin au-lt-20261225-verapamil-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Verapamil as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01720056](https://clinicaltrials.gov/study/NCT01720056) | Verapamil vs Steroid to Prevent Keloid Recurrence | Phase 4 | Terminated | 14 | Royal Perth Hospital | 2012-10 – 2014-03 |
| [NCT06483789](https://clinicaltrials.gov/study/NCT06483789) | Efficacy and Safety of HB-1 for Panic Disorder | Phase 2 | Terminated | 170 | Paratus Clinical Research Canberra · Paratus Clinical Research Western Sydney · Novatrials and 16 more site(s) | 2024-10-29 – 2026-09-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-verapamil-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1241H | Cordilox SR | Verapamil | Tablet containing verapamil hydrochloride 240 mg (sustained release) | Valid |
| 1250T | Isoptin | Verapamil | Tablet containing verapamil hydrochloride 80 mg | Valid |
| 2208F | Cordilox 180 SR | Verapamil | Tablet containing verapamil hydrochloride 180 mg (sustained release) | Valid |
| 2857J | Tarka 4/240 | Trandolapril + verapamil | Tablet containing trandolapril 4 mg with verapamil hydrochloride 240 mg (sustained release) | Valid |
| 9387C | Tarka 2/180 | Trandolapril + verapamil | Tablet containing trandolapril 2 mg with verapamil hydrochloride 180 mg (sustained release) | Valid |
| 13408Q | Cordilox SR | Verapamil | Tablet containing verapamil hydrochloride 240 mg (sustained release) | Valid |
| 13434C | Cordilox 180 SR | Verapamil | Tablet containing verapamil hydrochloride 180 mg (sustained release) | Valid |
| 13530D | Isoptin | Verapamil | Tablet containing verapamil hydrochloride 80 mg | Valid |
| 13591H | Tarka 4/240 | Trandolapril + verapamil | Tablet containing trandolapril 4 mg with verapamil hydrochloride 240 mg (sustained release) | Valid |
| 13594L | Tarka 2/180 | Trandolapril + verapamil | Tablet containing trandolapril 2 mg with verapamil hydrochloride 180 mg (sustained release) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-verapamil-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Verapamil the data hold 10 PBS item(s): 10 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing verapamil hydrochloride 240 mg (sustained release) | 2 |
| Form and strength | Tablet containing verapamil hydrochloride 80 mg | 2 |
| Form and strength | Tablet containing verapamil hydrochloride 180 mg (sustained release) | 2 |
| Form and strength | Tablet containing trandolapril 4 mg with verapamil hydrochloride 240 mg (sustained release) | 2 |
| Form and strength | Tablet containing trandolapril 2 mg with verapamil hydrochloride 180 mg (sustained release) | 2 |
| Brand listed on the PBS | Cordilox SR | 2 |
| Brand listed on the PBS | Isoptin | 2 |
| Brand listed on the PBS | Cordilox 180 SR | 2 |
| Brand listed on the PBS | Tarka 4/240 | 2 |
| Brand listed on the PBS | Tarka 2/180 | 2 |
| Ingredient(s) | Verapamil | 6 |
| Ingredient(s) | Trandolapril + verapamil | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 10 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-verapamil-1 -->

## Safety Considerations

- These come from knowledge graph edges and should be checked against the approved Product Information.
- **Drug Interactions (100 interactions recorded; examples):**
  - **Major:** Loperamide.
  - **Moderate:** Clarithromycin, cimetidine, aprepitant, bupropion, metformin, canagliflozin, acetylsalicylic acid, several corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone) and calcium salts.
  - **Minor:** Morphine.

For authoritative warnings and precautions, refer to the TGA-approved Product Information (PI).

## Conclusion and Next Steps

**Rationale:**
- The model's top-ranked prediction (bundle branch block) has no supporting evidence and a mechanistic rationale that suggests possible harm. No candidate has clinical trial support, and the literature is indirect, so none supports a change in practice.

**To proceed, the following is needed:**
- Mechanism of action data for verapamil
- TGA Product Information (warnings, contraindications and approved indication text for Cordilox SR), which was not available for this report
- A comparison against standard therapies (beta-blockers, sotalol, amiodarone, ablation)
- Safety assessment for cardiomyopathy populations, particularly regarding negative inotropy, heart failure and AV block

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: verapamil hydrochloride prescribing information, Preferred Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c7a54ee0-80c0-4c7e-a6a3-cb60142f860c) |
| 2026-12-25 | PBS listing facts for Australia (counted over 10 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

