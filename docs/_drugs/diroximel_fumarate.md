---
layout: default
title: Diroximel Fumarate
parent: Model Prediction Only (L5)
nav_order: 219
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Diroximel Fumarate: predicted new indication Diabetic cataract (evidence level L5). Approved use: Not recorded in the data compiled for this report"
monitor_inn: "Diroximel fumarate"
predicted_indications: ["diabetic cataract", "diabetic retinopathy", "severe nonproliferative diabetic retinopathy", "tetanic cataract", "mature cataract", "nuclear senile cataract", "diabetes mellitus type 2 associated cataract", "cortical cataract", "immature cataract", "craniostenosis cataract"]
---

# Diroximel Fumarate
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

## Diroximel Fumarate: From an Unspecified Original Indication to Diabetic Cataract
{: .text-alpha }

## One-Sentence Summary

Diroximel fumarate is an oral prodrug of monomethyl fumarate that appears in the PBS data compiled for this report as Vumerity, but these data do not record its approved indication.
The TxGNN model predicts it may be effective for **diabetic cataract**, although there are currently **0 clinical trials** and **0 publications** supporting this direction.
The prediction is therefore model-based only.

<!-- review:begin au-lic-20261201s-diroximel_fumarate-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Diroximel fumarate is an oral prodrug of monomethyl fumarate and is marketed in Australia as Vumerity, but the data compiled for this report do not record its approved indication." Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-diroximel_fumarate-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the data compiled for this report |
| Predicted New Indication | Diabetic cataract |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for diroximel fumarate: "The mechanism by which diroximel fumarate exerts its therapeutic effect in multiple sclerosis is unknown. MMF, the active metabolite of diroximel fumarate, has been shown to activate the nuclear factor (erythroid-derived 2)-like 2 (Nrf2) pathway in vitro and in vivo in animals and humans." ([DailyMed: Vumerity (diroximel fumarate) prescribing information, Biogen Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d74414f-6b83-4ea2-9a95-3cecabbce774), label version 2025-05-29; accessed 2026-11-19.) Diroximel fumarate is a prodrug of monomethyl fumarate (MMF), which is generally understood to activate the Nrf2 antioxidant pathway and to have anti-inflammatory activity. This is background knowledge rather than a sourced finding in this dataset.

The original indication was not captured, so the relationship between it and diabetic cataract cannot be assessed directly. The proposed link is that oxidative stress and polyol-pathway damage contribute to lens opacification in diabetes, so Nrf2 activation is a plausible but unvalidated protective mechanism. Systemic drug exposure reaching the lens is unverified.

The same model also ranks several other eye conditions highly: diabetic retinopathy, severe nonproliferative diabetic retinopathy, and multiple cataract subtypes. Many of these scores are identical (1.0000), which may reflect similarities the TxGNN model (deep learning) learned between related diseases, not biological evidence. Some predictions, such as tetanic cataract and craniostenosis cataract, have no evident mechanistic link.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 13059H | Vumerity | Diroximel fumarate | Capsule (enteric) 231 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The route of administration is oral.

<!-- review:begin au-lf-20261225-diroximel_fumarate-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Diroximel Fumarate the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule (enteric) 231 mg | 1 |
| Brand listed on the PBS | Vumerity | 1 |
| Ingredient(s) | Diroximel fumarate | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-diroximel_fumarate-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction screen was completed and returned 100 interactions. The 20 reviewed here were all rated Moderate. They include:
  - Corticosteroids: hydrocortisone, triamcinolone (including ophthalmic), dexamethasone, betamethasone, budesonide, prednisolone and prednisone
  - Naltrexone and ethanol
  - Immunomodulating or myelosuppressive agents: mercaptopurine, levamisole, trimetrexate, dexrazoxane, roflumilast and dupilumab
  - Radiopharmaceuticals and related agents: ibritumomab tiuxetan, iobenguane (I-131), tositumomab and tositumomab (I-131)

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the TxGNN score, with no registered trials or publications. The high scores across closely related cataract and retinopathy entries come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Warnings, contraindications and the original indication are also missing from the data compiled for this report.

**To proceed, the following is needed:**
- Confirmation of the approved indication and the full safety profile (warnings and contraindications) from the TGA-approved PI
- Mechanism of action data from DrugBank
- Preclinical evidence that Nrf2 activation protects against diabetic lens or retinal injury, including evidence that systemic dosing reaches ocular tissue
- A literature and trial registry search (including ANZCTR) specific to diabetic cataract and diabetic retinopathy
- A review of the diabetic retinopathy prediction as a possible alternative lead, since the data suggest a more plausible mechanism there than for several of the cataract subtypes

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Vumerity (diroximel fumarate) prescribing information, Biogen Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d74414f-6b83-4ea2-9a95-3cecabbce774) |
| 2026-12-01 | „Diroximel fumarate is an oral prodrug of monomethyl fumarate and is marketed in Australia …“ → „Diroximel fumarate is an oral prodrug of monomethyl fumarate that appears in the PBS data …“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

