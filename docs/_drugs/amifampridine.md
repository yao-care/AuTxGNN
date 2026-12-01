---
layout: default
title: Amifampridine
parent: Model Prediction Only (L5)
nav_order: 41
evidence_level: L5
indication_count: 2
monitor_inn: "Amifampridine"
predicted_indications: ["glaucoma", "acute intermittent porphyria"]
last_modified_at: 2026-11-24
description: "Amifampridine: predicted new indication Glaucoma (evidence level L5). In Australia: 1 PBS item (1 currently listed)"
---

# Amifampridine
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

## Amifampridine: Voltage-gated potassium channel blocker → Glaucoma (glaucoma)
{: .text-alpha }

## One-Sentence Summary

Amifampridine is a potassium channel blocker that appears in the PBS data compiled for this report as an oral tablet (Ruzurgi). The TxGNN model predicts it may be useful for **glaucoma** with a score of 0.9971, but there are currently **no clinical trials** and **no publications** supporting this prediction, so it rests on model output alone.

<!-- review:begin au-lic-20261201s-amifampridine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Amifampridine is a potassium channel blocker that is marketed in Australia as an oral tablet." Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-amifampridine-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Glaucoma (glaucoma) |
| TxGNN Prediction Score | 0.9971 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for amifampridine: "The mechanism by which amifampridine exerts its therapeutic effect in LEMS patients has not been fully elucidated. Amifampridine is a broad-spectrum potassium channel blocker." ([DailyMed: Firdapse (amifampridine phosphate) prescribing information, Catalyst Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f015fe60-3128-4a43-8c31-19fc6b5def3f), label version 2026-04-16; accessed 2026-11-19.) Based on general pharmacology, amifampridine (3,4-diaminopyridine) blocks voltage-gated potassium channels. This prolongs presynaptic depolarisation and increases acetylcholine release at the neuromuscular junction.

A theoretical link to glaucoma could involve potassium channel modulation in retinal ganglion cells or the trabecular meshwork, or a neuroprotective effect. However, potassium channel blockade can also raise neuronal excitability, and there is no established benefit in optic neuropathy. The high TxGNN score is a computational output only. No mechanism-specific data were supplied to support it, so the relevance remains speculative.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 13032X | Ruzurgi | Amifampridine | Tablet 10 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

## Safety Considerations

**Drug Interactions:** The interaction screening returned 68 recorded interactions. Examples include:

- **Major:** bupropion
- **Moderate:** corticosteroids (hydrocortisone, betamethasone, dexamethasone, prednisolone, prednisone), levofloxacin, metoclopramide, opioids (morphine, opium), ephedrine, and anorectic or stimulant agents (phentermine, fenfluramine, dexfenfluramine, diethylpropion, mazindol, sibutramine), dronabinol, and polyethylene glycol with electrolytes

General pharmacology also suggests that amifampridine lowers the seizure threshold, so co-administration with agents that do the same needs particular care.

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The glaucoma prediction has no supporting clinical trials or publications and no mechanism-specific data, so evidence is limited to model output (L5). The possible link to potassium channel modulation is speculative, and a potassium channel blocker may raise neuronal excitability.

**To proceed, the following is needed:**
- Mechanism of action data for amifampridine
- Preclinical evidence of a benefit in glaucoma models (for example, retinal ganglion cell protection or intraocular pressure effects)
- Warnings and contraindications from the TGA-approved PI, with a seizure-risk assessment
- An assessment of ocular route feasibility, since only an oral tablet is currently registered

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Firdapse (amifampridine phosphate) prescribing information, Catalyst Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f015fe60-3128-4a43-8c31-19fc6b5def3f) |
| 2026-12-01 | „Amifampridine is a potassium channel blocker that is marketed in Australia as an oral tabl…“ → „Amifampridine is a potassium channel blocker that appears in the PBS data compiled for thi…“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

