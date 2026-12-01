---
layout: default
title: Vitamin A
parent: Model Prediction Only (L5)
nav_order: 783
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "vitamin a"
predicted_indications: ["congenital prothrombin deficiency", "biotin metabolic disease", "non-syndromic esophageal malformation", "injury", "cell proliferation disorder", "perinatal disease", "florid cemento-osseous dysplasia", "segmental odontomaxillary dysplasia", "disease by subcellular system affected", "radiation or chemically induced disorder"]
description: "Vitamin A: predicted new indication Congenital prothrombin deficiency (evidence level L5). In Australia: 2 PBS items (1 currently listed)"
---

# Vitamin A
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

## Vitamin A: Congenital prothrombin deficiency
{: .text-alpha }

## One-Sentence Summary

Vitamin A is a fat-soluble vitamin, originally used to treat and prevent vitamin A deficiency.
The TxGNN model predicts it may be effective for **congenital prothrombin deficiency**, but **no clinical trials and no publications** were found to support this prediction.
The very high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Congenital prothrombin deficiency |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Based on known information, vitamin A is an essential nutrient. Its role in vitamin A deficiency is well established, and it acts through retinoid signalling to support vision, epithelial integrity and immune function.

The link to congenital prothrombin deficiency is not convincing. Prothrombin (factor II) synthesis depends on vitamin K-dependent gamma-carboxylation, and vitamin A has no established role in that pathway. A congenital factor II defect is not expected to respond to vitamin A. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 12191P | Renastep | protein formula with vitamins and minerals, and low in potassium, phosphorus, calcium, ch… | Oral liquid 125 mL, 24 (Renastep) | Valid |
| 14426G | tearsagain | soy lecithin + tocopherol + vitamin A | Eye spray 10 mg per mL, 10 mL | No longer listed on the PBS Schedule |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The entries are 12191P (Renastep) and 14426G (Tearsagain); 14426G was absent from the PBS Schedule from 1 June 2026, and the table above shows the current status of each. Approved indication text was not available in the data compiled for this report.

<!-- review:begin au-lic-20261106-vitamin_a-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Both entries are valid single-ingredient products." Corrected: the earlier wording described both PBS items as current. Item 14426G is no longer on the PBS Schedule (PBS public data API, current Schedule effective 2026-11-01); this concerns PBS listing only, not TGA (ARTG) registration. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) and the previous 12 monthly Schedules (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261106-vitamin_a-1 -->

---

## Safety Considerations

Product Information (PI) warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for label safety information. The following items come from other sources.

- **Knowledge-graph contraindication signals (not label text)**: The graph links vitamin A to caution in the following conditions.
  - Renal and urinary: kidney disease, nephrolithiasis, nephrocalcinosis, primary hyperoxaluria
  - Hepatic and gastrointestinal: liver disease, gallbladder disease, peptic ulcer disease, inflammatory bowel disease
  - Metabolic and mineral: hypercalcaemia, hyperphosphataemia, hypervitaminosis, iron metabolism disorders, Wilson disease
  - Other: sarcoidosis, sickle cell anaemia, haemolytic anaemia, arteriosclerosis obliterans
- **Drug Interactions** (68 interactions found; main ones shown):
  - **Major**:
    - Retinoids: isotretinoin, acitretin, tretinoin
    - Tetracyclines: doxycycline, minocycline, tetracycline, oxytetracycline, demeclocycline, omadacycline, eravacycline, sarecycline
  - **Moderate**: bexarotene, cholestyramine, colesevelam, colestipol, sevelamer, selpercatinib
  - **Minor**: orlistat

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- The prediction for congenital prothrombin deficiency has no supporting trials or publications, and it has no plausible mechanism, because prothrombin synthesis depends on vitamin K rather than vitamin A.
- Of the lower-ranked predictions in the same analysis, the most developed evidence is for perinatal disease, specifically bronchopulmonary dysplasia in very low birth weight infants. That evidence is supported by repeated Cochrane reviews, and it is graded L1 for proceeding with guardrails.
- That evidence is specific to preterm infants, the benefit is modest, and the usual route is intramuscular injection. The Australian products identified here are an eye spray and an oral liquid, so they do not match that use.

**To proceed, the following is needed:**
- Mechanism of action data for vitamin A
- Product Information warnings and contraindications for the Australian products
- A biologically plausible mechanism, followed by preclinical or clinical evidence, if congenital prothrombin deficiency is to be pursued
- A separate evaluation of the neonatal bronchopulmonary dysplasia indication, including route and formulation compatibility with the Australian products

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: one of the two PBS items is no longer listed | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) and the previous 12 monthly Schedules (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

