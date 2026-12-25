---
layout: default
title: Granisetron
parent: Model Prediction Only (L5)
nav_order: 345
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Granisetron: predicted new indication Manic bipolar affective disorder (evidence level L5). Approved use: Not recorded in the data compiled for this report"
monitor_inn: "Granisetron"
predicted_indications: ["manic bipolar affective disorder", "Tourette syndrome", "acute contagious conjunctivitis", "angioedema", "allergic urticaria", "nephrogenic syndrome of inappropriate antidiuresis", "trichotillomania", "bronchitis", "cold urticaria", "conjunctivitis"]
---

# Granisetron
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

## Granisetron: From Chemotherapy-Associated Nausea and Vomiting to Manic Bipolar Affective Disorder
{: .text-alpha }

## One-Sentence Summary

Granisetron is a selective 5-HT3 receptor antagonist marketed in Australia as an oral tablet (Kytril). The TxGNN model predicts it may be effective for **manic bipolar affective disorder**, but this is a model prediction only, with **no clinical trials** and **no publications** currently supporting it.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the data compiled for this report |
| Predicted New Indication | Manic bipolar affective disorder |
| TxGNN Prediction Score | 0.9962 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (3 of 3 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 3 (valid: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for granisetron: "Granisetron is a selective 5-hydroxytryptamine 3 (5-HT 3 ) receptor antagonist with little or no affinity for other serotonin receptors, including 5-HT 1, 5-HT 1A, 5-HT 1B/C, 5-HT 2; for alpha 1-, alpha 2-, or beta-adrenoreceptors; for dopamine-D 2; or for histamine-H 1; benzodiazepine; picrotoxin or opioid receptors. Serotonin receptors of the 5-HT 3 type are located peripherally on vagal nerve terminals and centrally in the chemoreceptor trigger zone of the area postrema." ([DailyMed: Sustol (granisetron) prescribing information, Heron Therapeutics, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f7c7ffdd-8270-4030-bc1e-a1cb28a6de56), label version 2026-04-30; accessed 2026-11-19.) Granisetron is known to be a selective 5-HT3 receptor antagonist.

It has been hypothesised that 5-HT3 modulation may influence the dopaminergic and serotonergic signalling relevant to mood regulation. This link is speculative. The original indication was not recorded, so the relationship between the original and new indication cannot be assessed here.

The high TxGNN score (0.9962) is a computational prediction only. It is not backed by any trial or literature data.

**Other predicted indications (all L5, all Hold):**

| Rank | Predicted Indication | TxGNN Score | Mechanistic Plausibility |
|---|---|---|---|
| 2 | Tourette syndrome | 0.9952 | Speculative. 5-HT3 antagonism may indirectly modulate dopaminergic circuits, and other agents in the class (e.g. ondansetron) have been explored. |
| 3 | Acute contagious conjunctivitis | 0.9949 | No clear rationale. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. |
| 4 | Angioedema | 0.9936 | Weak. Granisetron does not target histamine or bradykinin pathways. |
| 5 | Allergic urticaria | 0.9932 | Weak. Serotonin may contribute to itch and mast cell responses. |
| 6 | Nephrogenic syndrome of inappropriate antidiuresis | 0.9932 | No plausible mechanism (AVPR2 gain-of-function). |
| 7 | Trichotillomania | 0.9923 | Speculative. Serotonergic dysregulation is implicated in the obsessive-compulsive spectrum. |
| 8 | Bronchitis | 0.9918 | No established mechanistic connection. |
| 9 | Cold urticaria | 0.9910 | Minor, indirect role of serotonin in mast cell-related itch. |
| 10 | Conjunctivitis | 0.9909 | No plausible mechanistic link. |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 5898K | Kytril | Granisetron | Tablet 2 mg (as hydrochloride) | Valid |
| 8728J | Kytril | Granisetron | Tablet 2 mg (as hydrochloride) | Valid |
| 8873B | Kytril | Granisetron | Tablet 2 mg (as hydrochloride) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-granisetron-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Granisetron the data hold 3 PBS item(s): 3 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 2 mg (as hydrochloride) | 3 |
| Brand listed on the PBS | Kytril | 3 |
| Ingredient(s) | Granisetron | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 3 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-granisetron-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (from drug-disease edges in the TxGNN knowledge graph, not product label text): long QT syndrome, familial long QT syndrome, potassium deficiency disease, sudden cardiac arrest, and heart conduction disease. These point to a QT-prolongation and cardiac conduction concern and should be checked against the label.
- **Drug interactions:** 100 interactions were identified in total (DDInter). Examples from the first 20 reviewed:
  - **Major:** fentanyl, dextromethorphan, tramadol, alfentanil, almotriptan, sumatriptan, amiodarone, amisulpride, amitriptyline, anagrelide. Several of these involve QT prolongation or serotonergic effects.
  - **Moderate:** abametapir (topical), abiraterone, dihydrocodeine, codeine, famotidine, formoterol, adenosine, salbutamol, alfuzosin, propofol.

Please also refer to the TGA-approved Product Information (PI) for full warnings and contraindications, as label data were not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (L5). There are no registered trials or publications, the mechanistic link to mania is speculative, and the compiled data contain no label-based safety information. The knowledge-graph cardiac contraindication signals and the many major interactions add further caution.

**To proceed, the following is needed:**
- The TGA Product Information, to confirm the approved indication, warnings and contraindications
- Mechanism of action data (e.g. from DrugBank)
- A systematic literature and trial registry search (including ANZCTR) for granisetron or 5-HT3 antagonists in bipolar mania
- A mechanistic and preclinical rationale for mood-disorder use
- A cardiac safety assessment (QT and conduction) for the target population, which often takes interacting psychotropic medicines
- Route and formulation compatibility assessment for the proposed use

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Sustol (granisetron) prescribing information, Heron Therapeutics, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f7c7ffdd-8270-4030-bc1e-a1cb28a6de56) |
| 2026-12-25 | PBS listing facts for Australia (counted over 3 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

