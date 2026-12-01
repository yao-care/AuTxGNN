---
layout: default
title: Mechlorethamine
parent: Model Prediction Only (L5)
nav_order: 451
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "Mechlorethamine"
predicted_indications: ["relapsing-remitting multiple sclerosis", "follicular lymphoma"]
description: "Mechlorethamine: predicted new indication Relapsing-remitting multiple sclerosis (evidence level L5). In Australia: 1 PBS item (1 currently listed)"
---

# Mechlorethamine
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

## Mechlorethamine: Relapsing-remitting multiple sclerosis
{: .text-alpha }

## One-Sentence Summary

Mechlorethamine is a nitrogen mustard alkylating agent with cytotoxic and immunosuppressive properties.
The TxGNN model predicts it may be effective for **relapsing-remitting multiple sclerosis**.
However, **no clinical trials and no publications** directly support this prediction, so it remains a model-only hypothesis.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Relapsing-remitting multiple sclerosis |
| TxGNN Prediction Score | 0.9913 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for mechlorethamine: "Mechlorethamine, also known as nitrogen mustard, is an alkylating agent which inhibits rapidly proliferating cells." ([DailyMed: Valchlor (mechlorethamine hydrochloride) prescribing information, Helsinn Therapeutics (U.S.), Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6a52e4c2-6a9f-4ebb-bc77-046b4f8bcd57), label version 2024-11-20; accessed 2026-11-19.) Mechlorethamine is a bifunctional alkylating agent. Drugs of this class damage DNA and suppress rapidly dividing immune cells, which causes lymphodepletion.

Relapsing-remitting multiple sclerosis (RRMS) is an immune-mediated disease. Some alkylating or cytotoxic agents, such as cyclophosphamide and mitoxantrone, have been used to dampen the immune response in MS. This class-level link is the most plausible reason for the model's prediction.

The link is indirect, and the safety profile is a major obstacle. Mechlorethamine's systemic toxicity includes myelosuppression, secondary malignancy, gonadal toxicity and severe tissue vesicant effects. A favourable benefit-risk balance in RRMS is unlikely while safer approved options exist.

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
| 14658L | Ledaga | Chlormethine | Gel 160 micrograms (as hydrochloride) per g, 60 g | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The chlormethine PBS items in the table above are single-ingredient topical gels (Ledaga); the table shows the current PBS Schedule status of each. A topical product is not suited to the systemic exposure that an RRMS indication would probably require.

<!-- review:begin au-lic-20261201s-mechlorethamine-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The only marketed Australian form is a topical gel. It is a single-ingredient product with a valid licence." Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-mechlorethamine-2 -->

---

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (nitrogen mustard alkylating agent) |
| Myelosuppression Risk | High with systemic exposure (the topical gel carries lower systemic exposure) |
| Emetogenicity Classification | High with systemic intravenous use; not a typical concern with topical use |
| Monitoring Items | FBC with differential, liver and renal function; skin reactions with topical use |
| Handling Protection | Must follow cytotoxic drug handling regulations; avoid skin and eye contact (vesicant) |

Please refer to the Product Information (PI) warnings and precautions for product-specific detail.

---

## Safety Considerations

- **Drug Interactions**: 100 interactions were recorded. Examples classified as Major:
  - Deferiprone
  - Samarium (153Sm) lexidronam
  - Adalimumab
  - Baricitinib

  Many Moderate interactions involve other immunosuppressants and myelosuppressive agents (for example azathioprine, mercaptopurine, alemtuzumab) and vaccines. Combining immunosuppressive therapies in MS would need careful review.

For warnings and contraindications, please refer to the TGA-approved Product Information (PI).

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on the model score alone (evidence level L5). No trials or publications directly study mechlorethamine in relapsing-remitting multiple sclerosis. The drug's systemic toxicity and the topical-only Australian formulation argue against pursuing this use now.

**To proceed, the following is needed:**
- Direct preclinical or clinical evidence in MS, for example animal models of neuroinflammation
- Mechanism of action data to support the proposed immunological link
- A benefit-risk comparison against approved MS disease-modifying therapies
- Route and formulation feasibility, since the chlormethine product in the PBS data compiled for this report is a topical gel (Ledaga)
- Review of the TGA Product Information for warnings and contraindications

<!-- review:begin au-lic-20261201s-mechlorethamine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Route and formulation feasibility, since only a topical gel is marketed in Australia" Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-mechlorethamine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Valchlor (mechlorethamine hydrochloride) prescribing information, Helsinn Therapeutics (U.S.), Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6a52e4c2-6a9f-4ebb-bc77-046b4f8bcd57) |
| 2026-12-01 | „- Route and formulation feasibility, since only a topical gel is marketed in Australia“ → „- Route and formulation feasibility, since the chlormethine product in the PBS data compil…“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |
| 2026-12-01 | „The only marketed Australian form is a topical gel. It is a single-ingredient product with…“ → „The chlormethine PBS items in the table above are single-ingredient topical gels (Ledaga);…“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

