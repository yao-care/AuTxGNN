---
layout: default
title: Dexpanthenol
parent: Model Prediction Only (L5)
nav_order: 211
evidence_level: L5
indication_count: 7
monitor_inn: "Dexpanthenol"
predicted_indications: ["anorectal stricture", "imperforate anus", "anal polyp", "vulvar inverted follicular keratosis", "proctitis", "exanthem (disease)", "punctate epithelial keratoconjunctivitis"]
last_modified_at: 2026-11-24
description: "Dexpanthenol: predicted new indication Anorectal stricture (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Dexpanthenol
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Dexpanthenol: topical pantothenic acid precursor → anorectal stricture
{: .text-alpha }

## One-Sentence Summary

Dexpanthenol is a topical provitamin of pantothenic acid (vitamin B5), which is a precursor of coenzyme A and supports skin and mucosal repair. The TxGNN model predicts it may be useful for **anorectal stricture**, but **no clinical trials and no publications** directly study this condition, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Anorectal stricture |
| TxGNN Prediction Score | 0.9972 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Detailed mechanism of action data is not available in the data compiled for this report. Based on general pharmacology, dexpanthenol is converted in the body to pantothenic acid, a precursor of coenzyme A. Coenzyme A is involved in epithelial repair and wound healing, and topical dexpanthenol is used to support skin barrier function and hydration.

A role in mucosal healing could plausibly relate to anorectal stricture, where tissue repair and scarring are central. This link is hypothetical. No study in the compiled data tests dexpanthenol in strictures, and the TxGNN score reflects a model-derived association only. The score is not evidence of clinical benefit.

## Clinical Trial Evidence

Currently no related clinical trials registered for anorectal stricture.

One Phase 3 trial of dexpanthenol-containing cream relates to a different condition (a predicted skin rash indication ranked lower), so it does not support the main prediction:

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT01136005](https://clinicaltrials.gov/study/NCT01136005) | Phase 3 | Completed | 160 | Bepanthen cream vs cetomacrogol cream for prevention of papulopustular eruption in patients receiving EGFR inhibitors; results not provided |

## Literature Evidence

Currently no related literature available.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 4510J | SebiRinse | panthenol | Cream 200 g | Valid |
| 15408Y | SebiRinse | panthenol | Cream 250 g | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The panthenol products in the table above are topical creams (SebiRinse); the table shows the current PBS Schedule status of each. No rectal or anal formulation appears in the local data, so route compatibility with an anorectal indication is unconfirmed.

<!-- review:begin au-lic-20261201s-dexpanthenol-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The only listed product is a topical cream." Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-dexpanthenol-1 -->

## Safety Considerations

Please refer to the TGA-approved Product Information (PI) for safety information. No drug interactions were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score (0.9972) and a plausible but unproven tissue-repair rationale. No trial or publication directly studies anorectal stricture, so the evidence level is L5.

**To proceed, the following is needed:**
- Systematic literature search for dexpanthenol in anorectal or mucosal stricture and healing
- Mechanism of action data to support the proposed link
- Assessment of whether a suitable rectal or anal formulation exists, since the only local product is a topical cream
- Product Information review for warnings and contraindications

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | „The only listed product is a topical cream.“ → „The panthenol products in the table above are topical creams (SebiRinse); the table shows …“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

