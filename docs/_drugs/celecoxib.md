---
layout: default
title: Celecoxib
parent: Model Prediction Only (L5)
nav_order: 144
evidence_level: L5
indication_count: 7
monitor_inn: "Celecoxib"
predicted_indications: ["acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis", "hypermobility of coccyx", "brachyolmia", "rheumatoid nodulosis", "WHIM syndrome"]
last_modified_at: 2026-11-24
description: "Celecoxib: predicted new indication acromesomelic dysplasia, Hunter-Thompson type (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Celecoxib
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

## Celecoxib: COX-2 inhibitor (NSAID) → acromesomelic dysplasia, Hunter-Thompson type
{: .text-alpha }

## One-Sentence Summary

Celecoxib is a selective COX-2 inhibitor, a type of nonsteroidal anti-inflammatory drug (NSAID), marketed in Australia as an oral capsule.
The TxGNN model predicts it may be relevant to **acromesomelic dysplasia, Hunter-Thompson type**, but **no clinical trials and no publications** currently support this prediction.
The prediction is model-based only (evidence level L5).

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | acromesomelic dysplasia, Hunter-Thompson type |
| TxGNN Prediction Score | 0.9988 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for celecoxib: "Celecoxib has analgesic, anti-inflammatory, and antipyretic properties. The mechanism of action of celecoxib is believed to be due to inhibition of prostaglandin synthesis, primarily via inhibition of COX-2. Celecoxib is a potent inhibitor of prostaglandin synthesis in vitro." ([DailyMed: Vyscoxa (celecoxib) prescribing information, Carwin Pharmaceutical Associates, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5094d47e-f791-4190-9397-b7500143a74d), label version 2025-07-31; accessed 2026-11-19.) Celecoxib is known as a selective COX-2 inhibitor that reduces prostaglandin-mediated inflammation and pain.

Acromesomelic dysplasia, Hunter-Thompson type, is a rare skeletal dysplasia linked to a defect in the CDMP1/GDF5 gene, which is involved in skeletal development. A connection between COX-2/prostaglandin signalling and skeletal development is conceivable, but it is speculative and unsupported by any study in the compiled data. The high TxGNN score reflects a model-based prediction only, not a demonstrated mechanistic rationale. Because the underlying problem is a genetic developmental defect, an anti-inflammatory drug is not expected to correct it.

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
| 8439E | Celebrex | Celecoxib | Capsule 100 mg | Valid |
| 8440F | Celebrex | Celecoxib | Capsule 200 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the table above are single-ingredient capsules (Celebrex 100 mg and 200 mg); the table shows the current PBS Schedule status of each.

<!-- review:begin au-lic-20261117-celecoxib-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The compiled data list one valid single-ingredient licence and no cancelled licences." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-celecoxib-1 -->

---

## Cytotoxicity

Celecoxib is not an antineoplastic drug, so this section does not apply.

---

## Safety Considerations

Label-based warnings and contraindications are not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for safety information.

**Drug interactions** (100 interactions were identified in the data compiled for this report; the list below is a sample):
- **Major:** eliglustat
- **Moderate:** hydrocortisone, metformin, several sulfonylureas (acetohexamide, chlorpropamide, glimepiride, glipizide, glyburide), nateglinide, exenatide, balsalazide, mesalazine, olsalazine, cimetidine, levofloxacin, metronidazole, kanamycin, naltrexone, fenfluramine, dexfenfluramine

Conditions of concern in the compiled data (not from label text) include hypertension, kidney disease, liver disease, congestive heart failure, peptic ulcer disease, asthma, stroke and cerebrovascular disorders, myocardial infarction and other cardiovascular disease, anaemia, and substance abuse/dependence. These should be checked against the PI.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a high TxGNN score (0.9988), with no clinical trials, no publications and no supported mechanistic link for this rare skeletal dysplasia. Evidence level is L5.

**To proceed, the following is needed:**
- Mechanistic evidence linking COX-2/prostaglandin pathways to GDF5/CDMP1-related skeletal development
- Preclinical studies in relevant disease models
- Detailed mechanism of action data for celecoxib
- Review of the TGA-approved PI for warnings and contraindications
- Risk-benefit assessment for a rare paediatric-onset skeletal condition, given the cardiovascular, gastrointestinal and renal risks of long-term NSAID use

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Vyscoxa (celecoxib) prescribing information, Carwin Pharmaceutical Associates, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5094d47e-f791-4190-9397-b7500143a74d) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

