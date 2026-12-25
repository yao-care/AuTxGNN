---
layout: default
title: Pioglitazone
parent: Model Prediction Only (L5)
nav_order: 577
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Pioglitazone: predicted new indication Opsismodysplasia (evidence level L5). Approved use: Type 2 diabetes mellitus"
monitor_inn: "Pioglitazone"
predicted_indications: ["opsismodysplasia", "classic stiff person syndrome", "focal stiff limb syndrome", "thiamine-responsive dysfunction syndrome", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy", "idiopathic localized lipodystrophy", "pancreatic agenesis"]
---

# Pioglitazone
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

## Pioglitazone: From Type 2 Diabetes Mellitus to Opsismodysplasia
{: .text-alpha }

## One-Sentence Summary

Pioglitazone is an oral insulin-sensitising medicine originally used to treat type 2 diabetes mellitus.
The TxGNN model predicts it may be effective for **Opsismodysplasia** (a rare skeletal dysplasia), but there are currently **0 clinical trials** and **0 publications** specific to this disease, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Type 2 diabetes mellitus |
| Predicted New Indication | Opsismodysplasia |
| TxGNN Prediction Score | 0.9959 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (12 of 12 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 12 (valid: 12) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for pioglitazone: "ACTOS is a thiazolidinedione that depends on the presence of insulin for its mechanism of action. ACTOS decreases insulin resistance in the periphery and in the liver resulting in increased insulin-dependent glucose disposal and decreased hepatic glucose output. […] Pioglitazone is not an insulin secretagogue." ([DailyMed: Actos (pioglitazone) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d2ddc491-88a9-4063-9150-443b4fa4330c), label version 2025-03-28; accessed 2026-11-19.) Pioglitazone is generally recognised as a PPAR-gamma agonist (a thiazolidinedione insulin sensitiser), and its efficacy in type 2 diabetes is well established.

Opsismodysplasia is a rare skeletal dysplasia caused by mutations in INPPL1 (SHIP2), a negative regulator of PI3K/insulin signalling. A link to pioglitazone through insulin-signalling pathways is conceivable, but no mechanistic link is supported by the data compiled for this report. The high TxGNN score (0.9959) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence; it should be read as a hypothesis, not evidence of benefit.

Other predicted indications were also reviewed, and all remain at evidence level L5 with a "Hold" recommendation:

| Rank | Predicted Indication | TxGNN Score | Comment |
|------|------|------|------|
| 2 | Classic stiff person syndrome | 0.9950 | Possible immunomodulatory rationale; hypothetical |
| 3 | Focal stiff limb syndrome | 0.9950 | Same score as the classic form; the score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence |
| 4 | Thiamine-responsive dysfunction syndrome | 0.9948 | Associated with diabetes, but pioglitazone does not address the thiamine transport defect |
| 5 | Drug-induced localised lipodystrophy | 0.9930 | PPAR-gamma adipogenesis is plausible; withdrawing the causative agent is usual management |
| 6 | Centrifugal lipodystrophy | 0.9926 | Plausible but unverified; often self-limiting |
| 7 | Pressure-induced localised lipoatrophy | 0.9924 | Mechanically induced and localised |
| 8 | Idiopathic localised lipodystrophy | 0.9919 | No clinical data supplied |
| 9 | Pancreatic agenesis | 0.9918 | Retrieved papers concern type 2 diabetes, not this disease; mechanistically unlikely |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No literature specific to opsismodysplasia is available. The only publications retrieved were for rank 9 (pancreatic agenesis), and they concern type 2 diabetes rather than that disease, so they are not presented as supporting evidence.

<!-- review:begin au-lt-20261225-pioglitazone-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Pioglitazone as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00437970](https://clinicaltrials.gov/study/NCT00437970) | Medication in Early Diabetes (MED) Study | Phase 4 | Withdrawn | 0 | Menzies School of Health Research | 2008-04 – 2009-02 |
| [NCT00091949](https://clinicaltrials.gov/study/NCT00091949) | Insulin Resistance Intervention After Stroke Trial | Phase 3 | Completed | 3876 | Flinders Medical Centre · Royal Prince Alfred · John Hunter Hospital (University of Newcastle) and 5 more site(s) | 2005-02 – 2015-11 |
| [NCT01931566](https://clinicaltrials.gov/study/NCT01931566) | Biomarker Qualification for Risk of Mild Cognitive Impairment (MCI) Due to Alzheimer's Disease (AD) and Safety and Efficacy Evaluation of Pioglitazone… | Phase 3 | Terminated | 3494 | North Ryde · Southport · West Heidelberg and 1 more site(s) | 2013-08-01 – 2018-09-06 |
| [NCT00328627](https://clinicaltrials.gov/study/NCT00328627) | Efficacy and Safety of Alogliptin Combined With Pioglitazone in Treating Subjects With Type 2 Diabetes Mellitus. | Phase 3 | Completed | 1554 | Multiple Cities | 2006-05 – 2008-03 |
| [NCT00121667](https://clinicaltrials.gov/study/NCT00121667) | Study Assessing Saxagliptin Treatment In Type 2 Diabetic Subjects Who Are Not Controlled With Metformin Alone | Phase 3 | Completed | 1462 | Local Institution | 2005-08 – 2010-02 |
| [NCT00106808](https://clinicaltrials.gov/study/NCT00106808) | Study of Muraglitazar Versus Pioglitazone in Type 2 Diabetes | Phase 3 | Completed | 1440 | Local Institution | 2005-08 – 2006-08 |
| [NCT00909597](https://clinicaltrials.gov/study/NCT00909597) | A Study of Taspoglutide Versus Pioglitazone in Patients With Type 2 Diabetes | Phase 3 | Completed | 756 | Camperdown · Wollongong | 2009-05 – 2010-11 |
| [NCT00395512](https://clinicaltrials.gov/study/NCT00395512) | Efficacy of Alogliptin With Pioglitazone (Actos®) in Subjects With Type 2 Diabetes Mellitus | Phase 3 | Completed | 655 | Kingswood · Fitzroy · Frankston | 2006-11 – 2008-02 |
| [NCT00286494](https://clinicaltrials.gov/study/NCT00286494) | Study of Alogliptin Combined With Pioglitazone in Subjects With Type 2 Diabetes Mellitus | Phase 3 | Completed | 493 | Multiple Cities | 2006-02 – 2007-08 |
| [NCT00408850](https://clinicaltrials.gov/study/NCT00408850) | Effects of Pioglitazone Treatment on Sympathetic Nervous System Function in Metabolic Syndrome Obesity | Phase 3 | Unknown | 44 | Baker Heart Research Institute | 2008-11 – 2013-02 |
| [NCT02284906](https://clinicaltrials.gov/study/NCT02284906) | AD-4833/TOMM40_303 Extension Study of the Safety and Efficacy of Pioglitazone to Slow Cognitive Decline in Participants With Mild Cognitive Impairment… | Phase 3 | Terminated | 40 | North Ryde · Southport · Heidelberg West and 1 more site(s) | 2015-02-12 – 2018-05-08 |
| [NCT00196989](https://clinicaltrials.gov/study/NCT00196989) | Study In People With Type 2 Diabetes | Phase 2 | Completed | 448 | GSK Investigational Site | 2005-09 – 2007-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 15 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-pioglitazone-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8694N | ARX-PIOGLITAZONE | Pioglitazone | Tablet 15 mg (as hydrochloride) | Valid |
| 8695P | ARX-PIOGLITAZONE | Pioglitazone | Tablet 30 mg (as hydrochloride) | Valid |
| 8696Q | ARX-PIOGLITAZONE | Pioglitazone | Tablet 45 mg (as hydrochloride) | Valid |
| 13898L | ARX-PIOGLITAZONE | Pioglitazone | Tablet 15 mg (as hydrochloride) | Valid |
| 13921Q | ARX-PIOGLITAZONE | Pioglitazone | Tablet 30 mg (as hydrochloride) | Valid |
| 14057W | ARX-PIOGLITAZONE | Pioglitazone | Tablet 45 mg (as hydrochloride) | Valid |
| 15222E | Actos | Pioglitazone | Tablet 45 mg (as hydrochloride), pack of 30 | Valid |
| 15223F | Actos | Pioglitazone | Tablet 30 mg (as hydrochloride), pack of 30 | Valid |
| 15229M | Actos | Pioglitazone | Tablet 45 mg (as hydrochloride), pack of 30 | Valid |
| 15236X | Actos | Pioglitazone | Tablet 15 mg (as hydrochloride), pack of 30 | Valid |
| 15261F | Actos | Pioglitazone | Tablet 15 mg (as hydrochloride), pack of 30 | Valid |
| 15267M | Actos | Pioglitazone | Tablet 30 mg (as hydrochloride), pack of 30 | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-pioglitazone-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Pioglitazone the data hold 12 PBS item(s): 12 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 15 mg (as hydrochloride) | 2 |
| Form and strength | Tablet 30 mg (as hydrochloride) | 2 |
| Form and strength | Tablet 45 mg (as hydrochloride) | 2 |
| Form and strength | Tablet 45 mg (as hydrochloride), pack of 30 | 2 |
| Form and strength | Tablet 30 mg (as hydrochloride), pack of 30 | 2 |
| Form and strength | Tablet 15 mg (as hydrochloride), pack of 30 | 2 |
| Brand listed on the PBS | ARX-PIOGLITAZONE | 6 |
| Brand listed on the PBS | Actos | 6 |
| Ingredient(s) | Pioglitazone | 12 |

Source: PBS Schedule items as held in the data used for this report; counted over 12 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-pioglitazone-1 -->

## Safety Considerations

- **Contraindications (from the knowledge graph, not label text)**: kidney disease, liver disease, gallbladder disease, congestive heart failure, adrenocortical insufficiency/Addison disease, thymus gland disease, infectious disease, and a range of pituitary hormone deficiencies and hypogonadotropic hypogonadism conditions (including Kallmann syndrome and Sheehan syndrome). These come from graph associations and should be verified against the Product Information.
- **Drug Interactions**: 100 interactions were identified. Examples at Moderate level include abiraterone, acetazolamide, hydrochlorothiazide, hydrocortisone, salbutamol, formoterol, epinephrine, phenylephrine, pseudoephedrine, alpelisib and ethanol. Minor examples include nifedipine, ethinylestradiol and lipoic acid.

Please refer to the TGA-approved Product Information (PI) for authoritative warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for opsismodysplasia is based solely on a score from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence; there are no clinical trials, no disease-specific literature and no identified mechanistic link. Evidence is at level L5.

**To proceed, the following is needed:**
- Mechanism of action data for pioglitazone, and a plausible biological link to INPPL1/SHIP2 signalling
- Disease-specific preclinical or clinical evidence
- TGA Product Information warnings and contraindications, including the approved indication text for ARTG 13898L
- A safety review for the paediatric population, given that opsismodysplasia is a childhood-onset skeletal disorder and the KG-derived contraindications include heart failure, liver and kidney disease
- Consideration of better-supported candidates, such as lipodystrophy-type conditions, where a PPAR-gamma rationale is more biologically plausible

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Actos (pioglitazone) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d2ddc491-88a9-4063-9150-443b4fa4330c) |
| 2026-12-25 | PBS listing facts for Australia (counted over 12 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

