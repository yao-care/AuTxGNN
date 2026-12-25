---
layout: default
title: Eflornithine
parent: Model Prediction Only (L5)
nav_order: 241
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Eflornithine: predicted new indication Esotropia (evidence level L5). Approved use: Human African trypanosomiasis"
monitor_inn: "Eflornithine"
predicted_indications: ["esotropia", "neurotrophic keratopathy"]
---

# Eflornithine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Eflornithine: From Human African Trypanosomiasis to Esotropia
{: .text-alpha }

## One-Sentence Summary

Eflornithine was originally used to treat human African trypanosomiasis (sleeping sickness).
The TxGNN model predicts it may be effective for **esotropia**, but the prediction rests on the model score alone, with **0 clinical trials** and **0 publications** supporting it.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Human African trypanosomiasis (the Australian licence record has no approved indication text) |
| Predicted New Indication | Esotropia |
| TxGNN Prediction Score | 0.9985 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Eflornithine irreversibly inhibits ornithine decarboxylase (ODC), the first enzyme in polyamine synthesis. This is the basis of its use in human African trypanosomiasis. The data compiled for this report did not include a detailed mechanism of action, so this description relies on the pharmacology records.

No mechanistic link was identified between ODC inhibition and esotropia (a form of strabismus). No known pathway connects polyamine synthesis to ocular motor control. The high score (0.9985) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Esotropia is also unrelated to the original infectious indication.

For context, the other top-ranked predictions were also reviewed. Most had no identifiable mechanistic link and no supporting evidence. The one biologically coherent prediction was **bovine trypanosomiasis** (rank 6, L4). It is essentially an extension of the original indication to a veterinary host, and the supporting studies are indirect: one preclinical study of eflornithine and hydroxyurea against *Babesia* and *Theileria*, and one mechanistic study of trypanosomatid polyamine pathways. It is a research question rather than a new human repurposing opportunity.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for esotropia.

<!-- review:begin au-lt-20261225-eflornithine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Eflornithine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT03794349](https://clinicaltrials.gov/study/NCT03794349) | Irinotecan Hydrochloride, Temozolomide, and Dinutuximab With or Without Eflornithine in Treating Patients With Relapsed or Refractory Neuroblastoma | Phase 2 | Active Not Recruiting | 94 | John Hunter Children's Hospital · Sydney Children's Hospital · The Children's Hospital at Westmead and 4 more site(s) | 2019-07-08 – 2029-03-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-eflornithine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 14880E | Ifinwil | Eflornithine | Tablet 192 mg (as hydrochloride) | Valid |
| 14894X | Ifinwil | Eflornithine | Tablet 192 mg (as hydrochloride) | Valid |
| 14900F | Ifinwil | Eflornithine | Tablet 192 mg (as hydrochloride) | Valid |
| 14910R | Ifinwil | Eflornithine | Tablet 192 mg (as hydrochloride) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-eflornithine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Eflornithine the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 192 mg (as hydrochloride) | 4 |
| Brand listed on the PBS | Ifinwil | 4 |
| Ingredient(s) | Eflornithine | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-eflornithine-1 -->

## Safety Considerations

- **Contraindications (knowledge graph, not label text)**: Exanthem (rash) and dermatitis are recorded as contraindication associations.
- **Drug Interactions**: The interaction query returned only a pharmacological target record (ornithine decarboxylase, ODC1), not a drug-drug interaction. No clinically graded interactions were identified.

Please refer to the TGA-approved Product Information (PI) for full warnings and contraindications. The PI safety data could not be retrieved for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The esotropia prediction has no clinical, literature or mechanistic support and is based solely on a score from the TxGNN model (deep learning). At L5 evidence, there is no basis to progress.

**To proceed, the following is needed:**
- A plausible mechanistic hypothesis linking polyamine/ODC inhibition to esotropia or ocular motor control
- Preclinical or clinical evidence in strabismus
- Retrieval and review of the TGA Product Information, including warnings and contraindications
- The approved indication text for the Australian ARTG entry
- Confirmation of the drug's mechanism of action from a primary source
- Route and formulation assessment (the only Australian product is an oral tablet, and an ocular condition may need a different approach)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

