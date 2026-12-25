---
layout: default
title: Sulthiame
parent: Model Prediction Only (L5)
nav_order: 692
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Sulthiame: predicted new indication Cauda equina syndrome (evidence level L5). Approved use: Not recorded in the data compiled for this report"
monitor_inn: "Sulthiame"
predicted_indications: ["cauda equina syndrome", "obsolete neurogenic bladder (disease)", "irritable bowel syndrome", "neurocirculatory asthenia", "anaphylaxis", "food-dependent exercise-induced anaphylaxis", "familial mitral valve prolapse", "mitral valve prolapse (disease)", "MVP1", "autonomic nervous system disease"]
---

# Sulthiame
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

## Sulthiame: From Original Indication (Not Recorded) to Cauda Equina Syndrome
{: .text-alpha }

## One-Sentence Summary

Sulthiame is marketed in Australia as Ospolot tablets (50 mg and 200 mg), but the data compiled for this report do not record an approved indication.
The TxGNN model predicts it may be effective for **cauda equina syndrome**, but there are **0 clinical trials** and **0 publications** supporting this prediction.
The prediction is computational only and should be treated as a hypothesis.

<!-- review:begin au-lic-20261124b-sulthiame-1 -->

> **Review correction (2026-11-24)**: Originally stated: "marketed in Australia as Ospolot 50 mg tablets," Corrected: the earlier wording described the strengths of only the PBS items originally collected for this page. The current PBS items for this ingredient include other strengths (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-sulthiame-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the data compiled for this report (the ARTG entry has no indication text) |
| Predicted New Indication | Cauda equina syndrome |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of sulthiame as: Carbonic anhydrase inhibitor ([ChEMBL CHEMBL328560 (sulthiame): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL328560), CC BY-SA 3.0; accessed 2026-11-19.) Sulthiame is generally known as a carbonic anhydrase inhibitor used mainly as an antiepileptic. This background is general pharmacology and is not confirmed by the compiled data.

Cauda equina syndrome is a compressive injury to the lumbosacral nerve roots. No plausible pharmacological rationale linking sulthiame to this condition is evident, and no mechanistic link is established. The high TxGNN score (0.9997) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. There is no clinical or literature support.

**Other predictions from the model** share the same limitation. All have an L5 evidence level, no trials, no publications, and a recommendation of Hold:

| Rank | Predicted Indication | TxGNN Score |
|------|------|------|
| 2 | Obsolete neurogenic bladder (disease) | 0.9994 |
| 3 | Irritable bowel syndrome | 0.9986 |
| 4 | Neurocirculatory asthenia | 0.9979 |
| 5 | Anaphylaxis | 0.9972 |
| 6 | Food-dependent exercise-induced anaphylaxis | 0.9962 |
| 7 | Familial mitral valve prolapse | 0.9949 |
| 8 | Mitral valve prolapse (disease) | 0.9948 |
| 9 | MVP1 | 0.9943 |
| 10 | Autonomic nervous system disease | 0.9935 |

Several of these cluster together (autonomic themes, and three mitral valve prolapse entries). This suggests the TxGNN model (deep learning) is picking up similarities it learned between related diseases rather than independent evidence. The "obsolete neurogenic bladder" entry is an outdated ontology term, so its score may reflect these learned similarities rather than biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2099L | Ospolot | Sulthiame | Tablet 50 mg | Valid |
| 2100M | Ospolot | Sulthiame | Tablet 200 mg | Valid |
| 13916K | Ospolot | Sulthiame | Tablet 50 mg | Valid |
| 14016Q | Ospolot | Sulthiame | Tablet 200 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-sulthiame-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Sulthiame the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 50 mg | 2 |
| Form and strength | Tablet 200 mg | 2 |
| Brand listed on the PBS | Ospolot | 4 |
| Ingredient(s) | Sulthiame | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-sulthiame-1 -->

## Safety Considerations

Please refer to the TGA-approved Product Information (PI) for safety information. No drug interactions were found in the data compiled for this report, and no knowledge-graph contraindications were identified.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model score. There are no clinical trials or publications, no mechanistic link, and no recorded original indication or safety data. The evidence level is L5.

**To proceed, the following is needed:**
- The approved indication from the TGA-approved Product Information (PI), to establish the original indication
- Mechanism of action data (for example from DrugBank)
- Warnings and contraindications from the PI, so that safety screening can be done
- A literature and trial search for sulthiame in cauda equina syndrome and the other predicted conditions
- A clear pharmacological rationale for the predicted indication before any further evaluation
- Reassessment of the lower-ranked predictions, noting that several are redundant or obsolete ontology terms

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL328560 (sulthiame): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL328560) |
| 2026-11-24 | Corrected: strengths updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

