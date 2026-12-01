---
layout: default
title: Adalimumab
parent: Model Prediction Only (L5)
nav_order: 25
evidence_level: L5
indication_count: 3
monitor_inn: "Adalimumab"
predicted_indications: ["hypermobility of coccyx", "Kummell disease", "vertebral disease"]
last_modified_at: 2026-11-24
description: "Adalimumab: predicted new indication hypermobility of coccyx (evidence level L5). In Australia: at least 20 PBS items"
---

# Adalimumab
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Adalimumab: TNF-alpha inhibitor → hypermobility of coccyx
{: .text-alpha }

## One-Sentence Summary

Adalimumab is a TNF-alpha inhibitor (a biologic monoclonal antibody) marketed in Australia as an injectable product.
The TxGNN model predicts it may be effective for **hypermobility of coccyx**, but **no clinical trials and no publications** directly support this prediction, so it remains a computational signal only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | hypermobility of coccyx |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (at least 20 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | at least 20 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for adalimumab: "Adalimumab products bind specifically to TNF-alpha and block its interaction with the p55 and p75 cell surface TNF receptors. Adalimumab products also lyse surface TNF expressing cells in vitro in the presence of complement." ([DailyMed: Simlandi (adalimumab-ryvk) prescribing information, Teva Pharmaceuticals USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=12f609c9-2088-bb05-e063-6394a90a9ecc), label version 2026-11-11; accessed 2026-11-19.) Adalimumab is known to be a monoclonal antibody that neutralises TNF-alpha, a cytokine that drives inflammation and structural damage in several immune-mediated conditions, including those affecting the axial skeleton and sacroiliac region.

A plausible but unsupported link is that this TNF-alpha blockade could affect inflammatory conditions around the spine and pelvis. However, coccygeal hypermobility is generally mechanical or post-traumatic rather than inflammatory, so the mechanistic rationale is weak. The high TxGNN score is a computational output and should not be read as evidence of benefit.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for hypermobility of coccyx.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10399H | Hadlima | Adalimumab | Injection 40 mg in 0.8 mL pre-filled syringe | Valid |
| 10400J | Hyrimoz | Adalimumab | Injection 40 mg in 0.8 mL pre-filled pen | Valid |
| 10412B | Hadlima | Adalimumab | Injection 40 mg in 0.8 mL pre-filled syringe | Valid |
| 10413C | Hyrimoz | Adalimumab | Injection 40 mg in 0.8 mL pre-filled pen | Valid |
| 10419J | Hadlima | Adalimumab | Injection 40 mg in 0.8 mL pre-filled syringe | Valid |
| 10420K | Hyrimoz | Adalimumab | Injection 40 mg in 0.8 mL pre-filled pen | Valid |
| 10944B | Hadlima | Adalimumab | Injection 40 mg in 0.8 mL pre-filled syringe | Valid |
| 10955N | Hyrimoz | Adalimumab | Injection 40 mg in 0.8 mL pre-filled pen | Valid |
| 10960W | Hadlima | Adalimumab | Injection 40 mg in 0.8 mL pre-filled syringe | Valid |
| 10961X | Hyrimoz | Adalimumab | Injection 40 mg in 0.8 mL pre-filled pen | Valid |
| 12325Q | Hadlima | Adalimumab | Injection 40 mg in 0.8 mL pre-filled syringe | Valid |
| 12326R | Hadlima | Adalimumab | Injection 40 mg in 0.8 mL pre-filled syringe | Valid |
| 12327T | Hadlima | Adalimumab | Injection 40 mg in 0.8 mL pre-filled syringe | Valid |
| 12328W | Hyrimoz | Adalimumab | Injection 40 mg in 0.8 mL pre-filled pen | Valid |
| 12329X | Hyrimoz | Adalimumab | Injection 40 mg in 0.8 mL pre-filled pen | Valid |
| 12330Y | Hyrimoz | Adalimumab | Injection 40 mg in 0.8 mL pre-filled pen | Valid |
| 12331B | Hadlima | Adalimumab | Injection 40 mg in 0.8 mL pre-filled syringe | Valid |
| 12332C | Amgevita | Adalimumab | Injection 20 mg in 0.4 mL pre-filled syringe | Valid |
| 12333D | Hadlima | Adalimumab | Injection 40 mg in 0.8 mL pre-filled syringe | Valid |
| 12334E | Hyrimoz | Adalimumab | Injection 40 mg in 0.8 mL pre-filled pen | Valid |

The table shows 20 of 298 PBS items for this ingredient in these data (items on the current PBS Schedule first).

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items shown in the table above are single-ingredient injections; the Quick Overview and the table show their current PBS Schedule status.

<!-- review:begin au-lic-20261117-adalimumab-1 -->

> **Review correction (2026-12-01)**: Originally stated: "At least the data compiled for this report show one valid single-ingredient licence and no cancelled or non-marketed licences." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-adalimumab-1 -->

## Safety Considerations

**Drug Interactions** (100 interactions were found in the interaction database; the main ones are listed below):

- **Major:** corticosteroids (betamethasone, budesonide, dexamethasone, hydrocortisone, prednisolone, prednisone, triamcinolone including ophthalmic), deferiprone, and the radiopharmaceuticals ibritumomab tiuxetan, iobenguane (I-131), tositumomab and tositumomab (I-131).
- **Moderate:** metronidazole, tinidazole, rosuvastatin, simvastatin.
- **Minor:** zinc acetate, zinc gluconate, zinc sulfate.

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications, as these were not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. No trials or publications address hypermobility of coccyx, and the proposed mechanism is weak because the condition is mainly mechanical rather than TNF-driven.

**To proceed, the following is needed:**
- Any clinical or observational evidence linking TNF inhibition to coccygeal hypermobility, or a clear pathophysiological rationale
- Detailed mechanism of action data
- Warnings and contraindications from the TGA-approved Product Information
- Confirmation of the approved indications for the Australian product

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available for this drug" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Simlandi (adalimumab-ryvk) prescribing information, Teva Pharmaceuticals USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=12f609c9-2088-bb05-e063-6394a90a9ecc) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

