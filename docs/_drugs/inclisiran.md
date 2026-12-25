---
layout: default
title: Inclisiran
parent: Model Prediction Only (L5)
nav_order: 372
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Inclisiran: predicted new indication Potassium deficiency disease (evidence level L5). Approved use: Not stated in the data compiled for this report"
monitor_inn: "Inclisiran"
predicted_indications: ["potassium deficiency disease", "esophageal disease", "atypical coarctation of aorta", "migraine disorder", "non-syndromic esophageal malformation", "migraine with brainstem aura", "aortic malformation", "esophageal ulcer", "Raynaud disease"]
---

# Inclisiran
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

## Inclisiran: From Lipid-Lowering Therapy to Potassium Deficiency Disease
{: .text-alpha }

## One-Sentence Summary

Inclisiran (Leqvio) is a small interfering RNA (siRNA) medicine that lowers LDL cholesterol by silencing PCSK9, and it is marketed in Australia.
The TxGNN model predicts it may be effective for **potassium deficiency disease**, but this is a model prediction only, with **0 clinical trials** and **0 publications** supporting it.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report (the ARTG entry carries no indication text) |
| Predicted New Indication | Potassium deficiency disease |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for inclisiran: "Inclisiran is a double-stranded small interfering ribonucleic acid (siRNA), conjugated on the sense strand with triantennary N-Acetylgalactosamine (GalNAc) to facilitate uptake by hepatocytes. In hepatocytes, inclisiran utilizes the RNA interference mechanism and directs catalytic breakdown of mRNA for PCSK9." ([DailyMed: Leqvio (inclisiran) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6fc0afca-4513-4c35-b594-6544aee29a44), label version 2026-08-19; accessed 2026-11-19.) From general pharmacology, inclisiran is an siRNA that targets PCSK9 mRNA in hepatocytes, which raises LDL receptor recycling and lowers LDL-C.

The review found no plausible mechanistic link between PCSK9 silencing and potassium homeostasis. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence; it should not be read as evidence of efficacy.

Other top-ranked predictions are similarly unsupported: esophageal disease, atypical coarctation of aorta, migraine disorder (and related subtypes), esophageal ulcer and Raynaud disease all have no trials or literature. Aortic malformation was linked to two inclisiran trials, but these appear to be a mapping artefact (see below).

## Clinical Trial Evidence

Currently no related clinical trials are registered for potassium deficiency disease.

For context, the two trials below were linked to the lower-ranked prediction "aortic malformation". Both were graded as not relevant to that condition, because they are paediatric familial hypercholesterolaemia studies and do not test efficacy in the predicted indication.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT06597019](https://clinicaltrials.gov/study/NCT06597019) | Phase 3 | Recruiting | 60 | Inclisiran vs placebo, then open-label, in children aged 6 to <12 years with heterozygous familial hypercholesterolaemia |
| [NCT06597006](https://clinicaltrials.gov/study/NCT06597006) | Phase 3 | Recruiting | 9 | Inclisiran vs placebo, then open-label, in children aged 2 to <12 years with homozygous familial hypercholesterolaemia |

<!-- review:begin au-lt-20261225-inclisiran-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Inclisiran as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT05030428](https://clinicaltrials.gov/study/NCT05030428) | Study of Inclisiran to Prevent Cardiovascular (CV) Events in Participants With Established Cardiovascular Disease | Phase 3 | Active Not Recruiting | 17004 | Novartis Investigative Site | 2021-11-23 – 2027-05-10 |
| [NCT05739383](https://clinicaltrials.gov/study/NCT05739383) | A Study of Inclisiran to Prevent Cardiovascular Events in High-risk Primary Prevention Patients. | Phase 3 | Active Not Recruiting | 14012 | Novartis Investigative Site | 2023-03-09 – 2029-04-16 |
| [NCT05360446](https://clinicaltrials.gov/study/NCT05360446) | Coronary Computed Tomography Study to Assess the Effect of Inclisiran in Addition to Maximally Tolerated Statin Therapy on Atherosclerotic Plaque Prog… | Phase 3 | Active Not Recruiting | 610 | Novartis Investigative Site | 2022-07-08 – 2026-10-27 |
| [NCT07102628](https://clinicaltrials.gov/study/NCT07102628) | Evaluation of Efficacy and Safety of Early in Hospital Initiation of Inclisiran Treatment in Patients With Acute Coronary Syndromes | Phase 3 | Active Not Recruiting | 305 | Novartis Investigative Site | 2025-10-03 – 2027-01-16 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-inclisiran-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 14087K | Leqvio | inclisiran | Injection 284 mg in 1.5 mL single use pre-filled syringe | Valid |
| 14101E | Leqvio | inclisiran | Injection 284 mg in 1.5 mL single use pre-filled syringe | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-inclisiran-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Inclisiran the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Injection 284 mg in 1.5 mL single use pre-filled syringe | 2 |
| Brand listed on the PBS | Leqvio | 2 |
| Ingredient(s) | inclisiran | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-inclisiran-1 -->

## Safety Considerations

Please refer to the TGA-approved Product Information (PI) for safety information. No drug interactions were found in the data compiled for this report, and no knowledge-graph contraindications were identified.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone, with no supporting trials or literature and no plausible mechanistic link between PCSK9 silencing and potassium deficiency. The safety and original-indication data for the Australian product are also incomplete.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) and a defensible mechanistic hypothesis for potassium deficiency
- The TGA-approved Product Information, to confirm the approved indication, warnings and contraindications
- Any preclinical or clinical evidence in potassium disorders; none was found
- Verification of the trial-to-condition mapping for aortic malformation, if that prediction is to be pursued

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Leqvio (inclisiran) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6fc0afca-4513-4c35-b594-6544aee29a44) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

