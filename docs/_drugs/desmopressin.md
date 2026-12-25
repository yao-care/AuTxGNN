---
layout: default
title: Desmopressin
parent: Model Prediction Only (L5)
nav_order: 208
evidence_level: L5
indication_count: 6
monitor_inn: "Desmopressin"
predicted_indications: ["congenital prothrombin deficiency", "inherited thrombophilia", "Glanzmann thrombasthenia", "primary release disorder of platelets", "Scott syndrome", "flood factor deficiency"]
last_modified_at: 2026-11-24
description: "Desmopressin: predicted new indication congenital prothrombin deficiency (evidence level L5). In Australia: 17 PBS items (16 currently listed)"
---

# Desmopressin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Desmopressin: synthetic vasopressin analogue (V2 receptor agonist) → congenital prothrombin deficiency (congenital prothrombin deficiency)
{: .text-alpha }

## One-Sentence Summary

Desmopressin is a synthetic analogue of vasopressin. The desmopressin PBS items in the data compiled for this report include Minirin and Desmomed nasal sprays, Minirin tablets, and Minirin Melt and Desmopressin ADVZ sublingual wafers and tablets, as well as an earlier nasal spray item (12458Q, Apotex) that was absent from the PBS Schedule from 1 May 2026; the table under Australia Market Information shows the current status of each.
The TxGNN model predicts it may be effective for **congenital prothrombin deficiency**, but there are **0 clinical trials** and only **1 publication** (a general 1993 review of congenital bleeding disorders) linked to this prediction, and that publication does not study desmopressin in this disease.

<!-- review:begin au-lic-20261117-desmopressin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Desmopressin is a synthetic analogue of vasopressin that is marketed in Australia as a nasal spray." Corrected: the earlier wording said the drug is marketed only as a nasal spray. Current PBS items include nasal sprays, tablets and sublingual wafers (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) and the previous 12 monthly Schedules (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-desmopressin-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | congenital prothrombin deficiency |
| TxGNN Prediction Score | 0.9970 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (16 of 17 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 17 (valid: 16) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for desmopressin: "Desmopressin acetate increases plasma levels of factor VIII activity in patients with hemophilia and von Willebrand's disease Type I. The antidiuretic effects of desmopressin acetate are mediated by stimulation of vasopressin 2 (V2) receptors, thereby increasing water re-absorption in the kidney, and hence reducing urine production. Desmopressin acetate is a replacement hormone for antidiuretic hormone in the treatment of central diabetes insipidus." ([DailyMed: Ddavp (desmopressin acetate) prescribing information, Ferring Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=651f6fee-a2c7-431b-8d5d-58b156c72244), label version 2022-09-28; accessed 2026-11-19.) Desmopressin is generally understood to raise plasma von Willebrand factor (VWF) and factor VIII by promoting their release from endothelial cells, and this is the basis of its use in some bleeding disorders.

Prothrombin (factor II) is not a known target of this release mechanism, so no plausible direct mechanism links desmopressin to congenital prothrombin deficiency. The single retrieved paper is a generic review of treatment options for inherited bleeding disorders and does not support desmopressin for this condition. The high TxGNN score is probably driven by the model's proximity to other bleeding disorders rather than by a specific biological link.

This prediction should be treated as a hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [7684674](https://pubmed.ncbi.nlm.nih.gov/7684674/) | 1993 | Review | Drugs | General review of treatment options for common inherited bleeding disorders (haemophilia A, von Willebrand disease); does not address desmopressin in prothrombin deficiency |

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8662X | Minirin | Desmopressin | Tablet containing desmopressin acetate 200 micrograms | Valid |
| 8663Y | Minirin | Desmopressin | Tablet containing desmopressin acetate 200 micrograms | Valid |
| 8711L | Minirin Nasal Spray | Desmopressin | Nasal spray (pump pack) containing desmopressin acetate 10 micrograms per actuation, 60 actuations, 6 mL | Valid |
| 8712M | Minirin Nasal Spray | Desmopressin | Nasal spray (pump pack) containing desmopressin acetate 10 micrograms per actuation, 60 actuations, 6 mL | Valid |
| 8975J | Minirin Melt | Desmopressin | Wafer 240 micrograms (as acetate) | Valid |
| 9398P | Minirin Melt | Desmopressin | Wafer 120 micrograms (as acetate) | Valid |
| 13889B | Minirin | Desmopressin | Tablet containing desmopressin acetate 200 micrograms | Valid |
| 13890C | Minirin Melt | Desmopressin | Wafer 240 micrograms (as acetate) | Valid |
| 13945Y | Minirin | Desmopressin | Tablet containing desmopressin acetate 200 micrograms | Valid |
| 14004C | Minirin Melt | Desmopressin | Wafer 120 micrograms (as acetate) | Valid |
| 15282H | Desmomed | Desmopressin | Nasal spray (pump pack) containing desmopressin acetate 10 micrograms per actuation, 50 actuations, 5 mL | Valid |
| 15291T | Desmopressin ADVZ | Desmopressin | Tablet (sublingual) 240 micrograms (as acetate) | Valid |
| 15312X | Desmopressin ADVZ | Desmopressin | Tablet (sublingual) 240 micrograms (as acetate) | Valid |
| 15313Y | Desmopressin ADVZ | Desmopressin | Tablet (sublingual) 120 micrograms (as acetate) | Valid |
| 15323L | Desmopressin ADVZ | Desmopressin | Tablet (sublingual) 120 micrograms (as acetate) | Valid |
| 15333B | Desmomed | Desmopressin | Nasal spray (pump pack) containing desmopressin acetate 10 micrograms per actuation, 50 actuations, 5 mL | Valid |
| 12458Q | Desmopressin Nasal Spray USP (Apotex) | Desmopressin | Nasal spray (pump pack) containing desmopressin acetate 10 micrograms per actuation, 50 actuations, 5 mL, USP (Apotex) | No longer listed on the PBS Schedule |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-desmopressin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Desmopressin the data hold 17 PBS item(s): 16 currently listed and 1 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing desmopressin acetate 200 micrograms | 4 |
| Form and strength | Wafer 240 micrograms (as acetate) | 2 |
| Form and strength | Wafer 120 micrograms (as acetate) | 2 |
| Form and strength | Nasal spray (pump pack) containing desmopressin acetate 10 micrograms per actuation, 50 actuations, 5 mL | 2 |
| Form and strength | Tablet (sublingual) 240 micrograms (as acetate) | 2 |
| Form and strength | Tablet (sublingual) 120 micrograms (as acetate) | 2 |
| Form and strength | 1 further value(s) | 2 |
| Brand listed on the PBS | Minirin | 4 |
| Brand listed on the PBS | Minirin Melt | 4 |
| Brand listed on the PBS | Desmopressin ADVZ | 4 |
| Brand listed on the PBS | Desmomed | 2 |
| Brand listed on the PBS | Minirin Nasal Spray | 2 |
| Ingredient(s) | Desmopressin | 16 |

Source: PBS Schedule items as held in the data used for this report; counted over 16 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-desmopressin-1 -->

## Safety Considerations

**Drug Interactions**: The interaction screen returned 100 records. Those shown in the data include:
- **Major**: hydrocortisone, triamcinolone, dexamethasone, beclomethasone dipropionate, betamethasone, budesonide, prednisolone, prednisone
- **Moderate**: epinephrine, loperamide, morphine (including liposomal), opium, chlorpropamide
- **Minor**: acetylsalicylic acid

Other safety information (warnings and contraindications) is not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for safety information. Desmopressin is a pro-haemostatic agent and is known to carry a risk of hyponatraemia and, rarely, arterial thrombotic events.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trial or publication studies desmopressin in congenital prothrombin deficiency, and there is no plausible mechanistic link, because prothrombin is not released by the pathway through which desmopressin acts. The evidence level is L5 (model prediction only).

**To proceed, the following is needed:**
- Mechanistic data showing a plausible route by which desmopressin could affect prothrombin levels or function
- Any direct preclinical or clinical study of desmopressin in congenital prothrombin deficiency
- Product Information (PI) warnings and contraindications for the Australian-registered product
- Review of safety, including hyponatraemia and thrombotic risk, before any further assessment

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: current PBS items include nasal sprays, tablets and wafers | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) and the previous 12 monthly Schedules (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ddavp (desmopressin acetate) prescribing information, Ferring Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=651f6fee-a2c7-431b-8d5d-58b156c72244) |
| 2026-12-25 | PBS listing facts for Australia (counted over 16 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

