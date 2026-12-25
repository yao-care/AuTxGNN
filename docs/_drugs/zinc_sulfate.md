---
layout: default
title: Zinc Sulfate
parent: Model Prediction Only (L5)
nav_order: 792
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "Zinc sulfate"
predicted_indications: ["pharyngitis", "nasal cavity disease", "acute laryngopharyngitis", "congenital prothrombin deficiency"]
description: "Zinc Sulfate: predicted new indication Pharyngitis (evidence level L5). In Australia: 1 PBS item (1 currently listed)"
---

# Zinc Sulfate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Zinc Sulfate: Pharyngitis
{: .text-alpha }

## One-Sentence Summary

Zinc sulfate is a zinc salt used as a mineral supplement, and the approved indication is not recorded in the local data. The TxGNN model predicts it may be useful for **pharyngitis**, but the evidence is weak: **1 clinical trial** on a related condition (postoperative sore throat) and **1 randomised trial in pharyngitis itself that found no benefit**. The evidence level is **L5**.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pharyngitis |
| TxGNN Prediction Score | 0.9985 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for zinc sulfate: "Zinc is an essential trace element. Zinc functions as a cofactor of various enzymes including DNA polymerases, RNA polymerases, alcohol dehydrogenase, and alkaline phosphatases. Zinc is a coordinator of protein structural folding, such as folding of “Zinc finger” motif that interacts with a variety of proteins, lipids, and nucleic acids." ([DailyMed: zinc sulfate prescribing information, Camber Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=49698d00-f44b-4b1f-ae34-6b9067911757), label version 2026-03-04; accessed 2026-11-19.) Zinc is known to have local antiviral and mucosal-protective effects, and zinc lozenges release zinc ions directly in the oropharynx. Zinc may also support mucosal repair and taste or sensory recovery.

These mechanisms make a role in throat conditions plausible, but the link is indirect. The available studies address postoperative sore throat after intubation and radiation-induced mucosal injury, not infectious pharyngitis. The one randomised trial that studied pharyngitis directly (in radiotherapy patients) did not show a benefit, so the high model score is not supported by clinical findings.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02405832](https://clinicaltrials.gov/study/NCT02405832) | Not applicable | Completed | 87 | Randomised, double-blind, placebo-controlled trial of preoperative zinc lozenges for postoperative sore throat after intubation. This is a related condition, not pharyngitis. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [23720981](https://pubmed.ncbi.nlm.nih.gov/23720981/) | 2013 | RCT | Journal of the Medical Association of Thailand | Zinc sulfate supplementation for radiation-induced oral mucositis and pharyngitis in head and neck cancer patients. No benefit was found for radiation-induced pharyngitis. |
| [20123362](https://pubmed.ncbi.nlm.nih.gov/20123362/) | 2010 | Case report/Observational | Oral Surg Oral Med Oral Pathol Oral Radiol Endod | Recovery from long-lasting post-tonsillectomy taste disturbance; zinc deficiency discussed as a possible factor. |

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 600N | – | Zinc Sulfate | – | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the table above are single-ingredient zinc sulfate items; the table shows the current PBS Schedule status of each.

<!-- review:begin au-lic-20261201s-zinc_sulfate-1 -->

> **Review correction (2026-12-01)**: Originally stated: "At least one valid single-ingredient licence is recorded, and no licences are cancelled." Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-zinc_sulfate-1 -->

<!-- review:begin au-lf-20261225-zinc_sulfate-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Zinc Sulfate the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Ingredient(s) | Zinc Sulfate | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-zinc_sulfate-1 -->

## Safety Considerations

Please refer to the TGA-approved Product Information (PI) for safety information.

**Drug Interactions**: A total of 100 interactions were found in the interaction screen. Most of those listed are minor (for example, with corticosteroids and several biologic immunosuppressants). Moderate interactions include:
- Alendronic acid
- Risedronic acid
- Ibandronate
- Tetracycline
- Baloxavir marboxil

These moderate interactions are likely to involve reduced absorption when taken together, so dosing should be separated. Check this against the PI.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only randomised trial in pharyngitis itself found no benefit, and the other trial studied postoperative sore throat, a related condition. All direct evidence is therefore negative or absent, and the evidence level is L5. The high TxGNN score is not supported by clinical data.

**To proceed, the following is needed:**
- A controlled trial in infectious pharyngitis showing a clinical benefit
- Mechanism of action data
- Product Information warnings and contraindications for the Australian product, to allow safety screening
- Product, dosage form and indication details for the Australian licence

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not currently available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: zinc sulfate prescribing information, Camber Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=49698d00-f44b-4b1f-ae34-6b9067911757) |
| 2026-12-01 | „At least one valid single-ingredient licence is recorded, and no licences are cancelled.“ → „The PBS items in the table above are single-ingredient zinc sulfate items; the table shows…“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

