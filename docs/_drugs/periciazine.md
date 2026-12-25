---
layout: default
title: Periciazine
parent: Model Prediction Only (L5)
nav_order: 561
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
description: "Periciazine: predicted new indication Migraine disorder (evidence level L5). Approved use: Not recorded in the ARTG data compiled for this report (the approved…"
monitor_inn: "Periciazine"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "atrophoderma vermiculata", "dysthymic disorder", "ulerythema ophryogenesis"]
---

# Periciazine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Periciazine: From Antipsychotic Use (Original Indication Not Recorded) to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Periciazine (also spelled pericyazine) is a phenothiazine antipsychotic, marketed in Australia as Neulactil tablets (2.5 mg and 10 mg). The TxGNN model predicts it may be effective for **migraine disorder**, but **no clinical trials and no publications** currently support this prediction. The evidence is a model prediction only.

<!-- review:begin au-lic-20261124b-periciazine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "marketed in Australia as Neulactil 2.5 mg tablets." Corrected: the earlier wording described the strengths of only the PBS items originally collected for this page. The current PBS items for this ingredient include other strengths (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-periciazine-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the ARTG data compiled for this report (the approved indication text is empty). Pharmacology reference data describe use in schizophrenia and other psychoses, and as short-term adjunctive management of severe anxiety, psychomotor agitation and violent or dangerously impulsive behaviour (UK approval) |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Detailed mechanism of action data are not available for periciazine in the data compiled for this report. Pharmacology reference data list the dopamine D1 receptor (DRD1) as a target, but note that no peer-reviewed data could be sourced to map a primary molecular target. Periciazine is a phenothiazine antipsychotic. Drugs in this class generally act through dopamine D2 antagonism, with additional antihistaminic, anticholinergic and alpha-adrenergic blocking activity. These class-level properties are not confirmed for periciazine specifically.

Other phenothiazines, such as chlorpromazine and prochlorperazine, are used in acute migraine, mainly to relieve headache and nausea. This gives the prediction a class-level rationale. However, no periciazine-specific data in migraine were identified, and the high TxGNN score is a computational prediction only.

The second-ranked prediction (migraine with brainstem aura) and the fifth (migraine susceptibility) are closely related to migraine and likely reflect ontology proximity rather than separate evidence. Other predictions have weaker or no plausible rationale:

| Predicted Indication | TxGNN Score | Comment |
|------|------|------|
| Migraine with brainstem aura | 0.9984 | Same class-level rationale as migraine; no subtype-specific evidence |
| Atrophoderma vermiculata | 0.9936 | No plausible mechanism; likely a TxGNN model (deep learning) artefact |
| Dysthymic disorder | 0.9925 | Theoretical relevance only; chronic phenothiazine use may worsen mood or cause sedation |
| Ulerythema ophryogenesis | 0.9916 | No plausible mechanism |

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

For the top-ranked prediction (migraine disorder), currently no related literature is available.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35361275](https://pubmed.ncbi.nlm.nih.gov/35361275/) | 2022 | Case report / pharmacokinetic study | J Pharm Health Care Sci | Measured transfer of brotizolam, periciazine and sulpiride into cord blood and breast milk (and alprazolam into breast milk). This is a drug-transfer study, not evidence of efficacy in anxiety |

---

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 3052P | Neulactil | Periciazine | Tablet 2.5 mg | Valid |
| 3053Q | Neulactil | Periciazine | Tablet 10 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-periciazine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Periciazine the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 2.5 mg | 1 |
| Form and strength | Tablet 10 mg | 1 |
| Brand listed on the PBS | Neulactil | 2 |
| Ingredient(s) | Periciazine | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-periciazine-1 -->

## Cytotoxicity

Periciazine is not an antineoplastic drug, so this section does not apply.

---

## Safety Considerations

- **Drug Interactions**: The interaction query completed, but returned only a pharmacology entry (dopamine D1 receptor, DRD1, as a target) and no drug-drug interactions with a severity level.
- **Class-related concern**: Anticholinergic activity may raise intraocular pressure or precipitate angle-closure. Chronic phenothiazine use may also cause sedation or worsen mood.

Warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for full safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All predictions are supported only by the TxGNN model (Evidence Level L5). No clinical trials or efficacy literature were found, and warnings and contraindications from the product information were not available. The migraine prediction has a plausible class-level rationale through other phenothiazines, but nothing specific to periciazine.

**To proceed, the following is needed:**
- The approved indication text and Product Information (warnings and contraindications) for Neulactil from the TGA, to allow safety screening
- Mechanism of action data for periciazine (for example, from DrugBank)
- A systematic search for periciazine data in migraine, and a comparison against established phenothiazine use in acute migraine
- Early-phase clinical evidence (for example, a pilot study in acute migraine) before any further consideration
- An assessment of whether the oral tablet form is suitable for acute migraine treatment (route compatibility is still pending)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Corrected: strengths updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

