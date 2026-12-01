---
layout: default
title: Chlorobutanol
parent: Model Prediction Only (L5)
nav_order: 154
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Chlorobutanol: predicted new indication erectile dysfunction (disease) (evidence level L5). Approved use: Not stated in the data compiled for this report (the product is an ea…"
monitor_inn: "chlorobutanol"
predicted_indications: ["erectile dysfunction (disease)", "migraine disorder", "migraine with brainstem aura", "Tourette syndrome", "trichotillomania", "attention deficit-hyperactivity disorder", "localized pagetoid reticulosis", "faciodigitogenital syndrome", "atrophoderma vermiculata"]
---

# Chlorobutanol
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

## Chlorobutanol: From Ear Wax Softening (Cerumol) to Erectile Dysfunction (disease)
{: .text-alpha }

## One-Sentence Summary

Chlorobutanol is a preservative with mild sedative and local anaesthetic properties. It appears in the PBS data compiled for this report as an ingredient of Cerumol ear drops, and these data do not state an approved indication.
The TxGNN model predicts it may be effective for **erectile dysfunction**, but **no clinical trials** and **no publications** currently support this prediction.

<!-- review:begin au-lic-20261201s-chlorobutanol-1 -->

> **Review correction (2026-12-01)**: Originally stated: "It is marketed in Australia as an ingredient of Cerumol ear drops, and the data compiled for this report do not state an approved indication." Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-chlorobutanol-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report (the product is an ear-drop formulation) |
| Predicted New Indication | Erectile dysfunction |
| TxGNN Prediction Score | 0.9979 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Chlorobutanol is a chloroform-derived preservative with mild sedative and local anaesthetic properties. In Australia it is present in a multi-ingredient ear-drop product, and no approved indication text was captured for that product.

No mechanistic link to erectile dysfunction has been established. The high TxGNN score (0.9979) is a computational prediction only and should not be read as evidence of efficacy.

Other top-ranked predictions include migraine disorder (0.9971), migraine with brainstem aura (0.9958), Tourette syndrome (0.9954), trichotillomania (0.9950) and attention deficit-hyperactivity disorder (0.9941). The migraine-related scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, so they are likely not independent findings. Most of the remaining predictions are rare conditions with no plausible mechanistic rationale. None has supporting trials or literature.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 4180B | Cerumol | ortho-dichlorobenzene + para-dichlorobenzene + chlorobutanol + arachis oil | Ear drops, ortho-dichlorobenzene 140 mg per mL, para-dichlorobenzene 20 mg per mL, chlorobutanol hemihydrate 50 mg per… | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

## Safety Considerations

Please refer to the TGA-approved Product Information (PI) for safety information.

Note that Cerumol contains arachis (peanut) oil, which is relevant to patients with peanut allergy. This is a general formulation observation drawn from the listed ingredients, not from the compiled safety data. No drug interaction records were found.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (Evidence Level L5). There are no clinical trials, no publications and no known mechanistic link between chlorobutanol and erectile dysfunction. The only Australian product is a topical ear preparation, so route compatibility with any systemic indication is also unresolved.

**To proceed, the following is needed:**
- Mechanism of action data for chlorobutanol
- Approved indication text and Product Information (warnings and contraindications) for Cerumol
- A literature and trial search to find any supporting evidence for erectile dysfunction, or for the migraine predictions if these are prioritised
- Assessment of route and formulation compatibility, since the chlorobutanol product in the PBS data compiled for this report is an ear drop (Cerumol)
- Review of whether the predicted indications are clinically meaningful treatment targets (for example, a genetic susceptibility phenotype is not one)

<!-- review:begin au-lic-20261201s-chlorobutanol-2 -->

> **Review correction (2026-12-01)**: Originally stated: "Assessment of route and formulation compatibility, since the only marketed product is an ear drop" Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-chlorobutanol-2 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | „It is marketed in Australia as an ingredient of Cerumol ear drops, and the data compiled f…“ → „It appears in the PBS data compiled for this report as an ingredient of Cerumol ear drops,…“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |
| 2026-12-01 | „- Assessment of route and formulation compatibility, since the only marketed product is an…“ → „- Assessment of route and formulation compatibility, since the chlorobutanol product in th…“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

