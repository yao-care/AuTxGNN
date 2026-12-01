---
layout: default
title: Tipiracil
parent: Model Prediction Only (L5)
nav_order: 729
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "tipiracil"
predicted_indications: ["cecum villous adenoma", "lipoma of colon", "cecum neuroendocrine tumor G1", "colonic lymphangioma", "cecal disease", "colon leiomyoma", "benign neoplasm of cecum", "cavernous hemangioma of colon", "colorectal gastrointestinal stromal tumor"]
description: "Tipiracil: predicted new indication Cecum villous adenoma (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Tipiracil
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

## Tipiracil: Cecum villous adenoma
{: .text-alpha }

## One-Sentence Summary

Tipiracil is a thymidine phosphorylase inhibitor used together with trifluridine (the TAS-102 combination) in colorectal cancer treatment.
The TxGNN model predicts it may be relevant to **cecum villous adenoma**, but **no clinical trials and no publications** directly support this prediction, so it rests on the model prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Cecum villous adenoma |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for trifluridine and tipiracil (a combination product containing tipiracil): "LONSURF consists of a thymidine-based nucleoside analog, trifluridine, and the thymidine phosphorylase inhibitor, tipiracil, at a molar ratio 1:0.5 (weight ratio, 1:0.471). Inclusion of tipiracil increases trifluridine exposure by inhibiting its metabolism by thymidine phosphorylase." ([DailyMed: Lonsurf (trifluridine and tipiracil) prescribing information, Taiho Pharmaceutical Co., Ltd.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f5beed22-d71d-4c0d-8dca-2c7317d65d85), label version 2025-11-05; accessed 2026-11-19.) Based on known information, tipiracil inhibits thymidine phosphorylase. In the trifluridine/tipiracil combination it slows the breakdown of trifluridine, a nucleoside-analogue antimetabolite that targets rapidly dividing cells.

A villous adenoma of the cecum is a premalignant lesion of the large bowel, so there is a loose anatomical and biological link to colorectal cancer. However, adenomas are normally managed by endoscopic resection, not systemic chemotherapy. The high score therefore appears to be a model-based association rather than a clinically grounded rationale, and nothing in the compiled data shows benefit in this condition.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for cecum villous adenoma.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11507P | Lonsurf 15/6.14 | Trifluridine + tipiracil | Tablet containing 15 mg trifluridine with 6.14 mg tipiracil (as hydrochloride) | Valid |
| 11524M | Lonsurf 20/8.19 | Trifluridine + tipiracil | Tablet containing 20 mg trifluridine with 8.19 mg tipiracil (as hydrochloride) | Valid |
| 12033H | Lonsurf 20/8.19 | Trifluridine + tipiracil | Tablet containing 20 mg trifluridine with 8.19 mg tipiracil (as hydrochloride) | Valid |
| 12056M | Lonsurf 15/6.14 | Trifluridine + tipiracil | Tablet containing 15 mg trifluridine with 6.14 mg tipiracil (as hydrochloride) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the table above are for the combination product Lonsurf (trifluridine with tipiracil, 15/6.14 and 20/8.19 oral tablets); the table shows the current PBS Schedule status of each.

<!-- review:begin au-lic-20261117-tipiracil-1 -->

> **Review correction (2026-12-01)**: Originally stated: "One valid ARTG entry is recorded, and it is a combination product (trifluridine with tipiracil). It is an oral tablet." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-tipiracil-1 -->

## Cytotoxicity

Tipiracil is used only in combination with the cytotoxic nucleoside analogue trifluridine, so the cytotoxicity considerations below come from the combination.

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic combination (trifluridine is the cytotoxic component; tipiracil is the thymidine phosphorylase inhibitor) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Full blood count, liver and renal function (confirm against the PI) |
| Handling Protection | Follow local cytotoxic drug handling requirements; refer to the PI |

## Safety Considerations

- **Drug Interactions**: 14 interaction records were compiled. Thirteen are rated Moderate, including cimetidine, tafenoquine, ketoconazole, brigatinib, crizotinib, encorafenib, ethinylestradiol, lenvatinib, medroxyprogesterone acetate, megestrol acetate, ribociclib, rucaparib and vandetanib. One further record is a pharmacology entry for a SARS-CoV-2 non-structural protein target, which has no severity rating.

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the model score. There are no trials or publications on cecum villous adenoma, and the usual management of this lesion is endoscopic resection rather than systemic chemotherapy.

**To proceed, the following is needed:**
- Any clinical or preclinical evidence that tipiracil, alone or with trifluridine, has activity in this condition
- Mechanism of action data
- Warnings and contraindications from the TGA-approved Product Information
- A clinical rationale for systemic cytotoxic therapy over standard endoscopic management

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lonsurf (trifluridine and tipiracil) prescribing information, Taiho Pharmaceutical Co., Ltd.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f5beed22-d71d-4c0d-8dca-2c7317d65d85) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

