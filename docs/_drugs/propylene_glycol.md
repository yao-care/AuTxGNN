---
layout: default
title: Propylene Glycol
parent: Model Prediction Only (L5)
nav_order: 609
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Propylene Glycol: predicted new indication Bronchitis (evidence level L5). Approved use: Dry eye syndrome / xerophthalmia"
monitor_inn: "Propylene glycol"
predicted_indications: ["bronchitis", "severe nonproliferative diabetic retinopathy", "diabetic retinopathy", "nuclear senile cataract", "cortical cataract", "senile cataract", "diabetic cataract", "immature cataract", "mature cataract", "tetanic cataract"]
---

# Propylene Glycol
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

## Propylene Glycol: From Dry Eye Syndrome to Bronchitis
{: .text-alpha }

## One-Sentence Summary

Propylene glycol is an ophthalmic lubricant ingredient, originally used for dry eye syndrome (xerophthalmia).
The TxGNN model predicts it may be effective for **bronchitis**, but the data compiled for this report show **no clinical trials** and **3 publications** (none testing propylene glycol as a treatment for bronchitis), so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Dry eye syndrome / xerophthalmia (from the TxGNN knowledge graph; no approved indication text is recorded for the Australian entries) |
| Predicted New Indication | Bronchitis |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (12 of 12 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 12 (valid: 12) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Based on known information, propylene glycol is used as a humectant and lubricant in ophthalmic products, which is consistent with its use in dry eye. A mechanistic link to bronchitis is not supported.

The retrieved literature on bronchitis concerns propylene glycol as a constituent of e-cigarette liquids. Those papers describe it as a potential airway irritant and a possible contributor to asthma and lung disease, which points to possible harm rather than benefit. The remaining paper (a quercetin study in a mouse COPD model) does not involve propylene glycol as a therapeutic agent. The high TxGNN score is therefore not backed by clinical or mechanistic evidence.

Other predicted indications (for context, all Hold):
- **Diabetic retinopathy** (L4): indirect evidence only. The one trial compares anti-inflammatory drops and artificial tears for post-injection pain, and a retinopathy paper concerns propylene glycol mannate sulfate, a different compound.
- **Severe nonproliferative diabetic retinopathy, and cataract types (nuclear senile, cortical, senile, diabetic, immature, mature, tetanic)**: prediction only (L5), with no plausible mechanism identified. The only linked paper (diabetic cataract) is an ocular insert formulation study in which propylene glycol is an excipient.

## Clinical Trial Evidence

Currently no related clinical trials registered for bronchitis.

For reference, one trial is linked to the related prediction of diabetic retinopathy:

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT07090044](https://clinicaltrials.gov/study/NCT07090044) | Phase 4 | Completed | 77 | Compared loteprednol, bromfenac and preservative-free artificial tears for pain after intravitreal injection. It does not test propylene glycol as a disease treatment. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26408554](https://pubmed.ncbi.nlm.nih.gov/26408554/) | 2015 | Review | Am J Physiol Lung Cell Mol Physiol | Reviews whether chronic e-cigarette use may cause lung disease, including chronic bronchitis and COPD. Suggests potential harm, not benefit. |
| [28983782](https://pubmed.ncbi.nlm.nih.gov/28983782/) | 2017 | Review | Curr Allergy Asthma Rep | E-cigarette constituents (including propylene glycol) are airway irritants with possible links to asthma. |
| [20920189](https://pubmed.ncbi.nlm.nih.gov/20920189/) | 2010 | Preclinical (animal) | Respir Res | Quercetin reduced lung inflammation in a mouse COPD model. Propylene glycol is not the therapeutic agent. |

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 425J | – | Propylene Glycol | – | Valid |
| 5524R | Systane | polyethylene glycol-400 + propylene glycol | Eye drops 4 mg-3 mg per mL, 15 mL | Valid |
| 8676P | Systane | polyethylene glycol-400 + propylene glycol | Eye drops 4 mg-3 mg per mL, 15 mL | Valid |
| 13100L | Systane | polyethylene glycol-400 + propylene glycol | Eye drops 4 mg-3 mg per mL, single dose units 0.8 mL, 30 | Valid |
| 13113E | Systane | polyethylene glycol-400 + propylene glycol | Eye drops 4 mg-3 mg per mL, single dose units 0.8 mL, 30 | Valid |
| 14421B | Systane | polyethylene glycol-400 + propylene glycol | Eye drops 4 mg-3 mg per mL, 15 mL | Valid |
| 14520F | Systane | polyethylene glycol-400 + propylene glycol | Eye drops 4 mg-3 mg per mL, single dose units 0.8 mL, 30 | Valid |
| 14768G | Systane Balance | Propylene glycol | Eye drops 60 micrograms per mL, 10 mL | Valid |
| 15242F | Systane Balance | Propylene glycol | Eye drops 60 micrograms per mL, 10 mL | Valid |
| 15272T | Systane | polyethylene glycol-400 + propylene glycol | Eye drops 4 mg-3 mg per mL, single dose units 0.8 mL, 28 | Valid |
| 15320H | Systane | polyethylene glycol-400 + propylene glycol | Eye drops 4 mg-3 mg per mL, single dose units 0.8 mL, 28 | Valid |
| 15326P | Systane | polyethylene glycol-400 + propylene glycol | Eye drops 4 mg-3 mg per mL, single dose units 0.8 mL, 28 | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the data compiled for this report are single-ingredient propylene glycol items and Systane eye drops combining polyethylene glycol-400 with propylene glycol; the table above shows the current PBS Schedule status of each. The only recorded route of the product with a stated dosage form is ophthalmic.

<!-- review:begin au-lic-20261117-propylene_glycol-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Both entries are valid single-ingredient listings." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-propylene_glycol-1 -->

<!-- review:begin au-lf-20261225-propylene_glycol-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Propylene Glycol the data hold 12 PBS item(s): 12 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Eye drops 4 mg-3 mg per mL, single dose units 0.8 mL, 30 | 3 |
| Form and strength | Eye drops 4 mg-3 mg per mL, 15 mL | 3 |
| Form and strength | Eye drops 4 mg-3 mg per mL, single dose units 0.8 mL, 28 | 3 |
| Form and strength | Eye drops 60 micrograms per mL, 10 mL | 2 |
| Brand listed on the PBS | Systane | 9 |
| Brand listed on the PBS | Systane Balance | 2 |
| Ingredient(s) | polyethylene glycol-400 + propylene glycol | 9 |
| Ingredient(s) | Propylene glycol | 2 |
| Ingredient(s) | Propylene Glycol | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 12 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-propylene_glycol-1 -->

## Safety Considerations

Please refer to the TGA-approved Product Information (PI) for safety information.

No drug interactions were found in the data compiled for this report. Note that the retrieved literature raises the possibility of airway irritation from inhaled propylene glycol (e-cigarette aerosols), which is relevant to any respiratory use.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The bronchitis prediction is supported only by a model score (L5). The available literature suggests possible respiratory harm rather than benefit, and the existing Australian products are ophthalmic, so there is no plausible route or mechanism for bronchitis.

**To proceed, the following is needed:**
- Mechanism of action data and a plausible pharmacological rationale for respiratory disease
- Evidence from controlled studies, with propylene glycol as the active agent, in bronchitis
- Safety review of inhaled exposure, given the airway irritation concerns
- Product Information warnings and contraindications for the Australian entries
- Route and formulation compatibility assessment (current products are ophthalmic)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 12 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

