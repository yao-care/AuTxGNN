---
layout: default
title: Thyrotropin Alfa
parent: Model Prediction Only (L5)
nav_order: 722
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Thyrotropin Alfa: predicted new indication Migraine disorder (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Thyrotropin alfa"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "Raynaud disease", "atrophoderma vermiculata", "ulerythema ophryogenesis", "pulmonary hypertension", "kyphoscoliotic heart disease", "postural orthostatic tachycardia syndrome", "hyperthyroidism"]
---

# Thyrotropin Alfa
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

## Thyrotropin alfa: From Thyroid Diagnostic/Adjunctive Use to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Thyrotropin alfa is recombinant human thyroid-stimulating hormone (TSH) that appears in the PBS data compiled for this report as Thyrogen; no approved indication text was available in the data compiled for this report. The TxGNN model predicts it may be effective for **migraine disorder**, but there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on model output alone.

<!-- review:begin au-lic-20261201s-thyrotropin_alfa-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Thyrotropin alfa is recombinant human thyroid-stimulating hormone (TSH), marketed in Australia as Thyrogen;" Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-thyrotropin_alfa-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for thyrotropin alfa: "Thyrotropin (TSH) is a pituitary hormone that stimulates the thyroid gland to produce thyroid hormone. Binding of thyrotropin alfa to TSH receptors on normal thyroid epithelial cells or on well-differentiated thyroid cancer tissue stimulates iodine uptake and organification, and synthesis and secretion of thyroglobulin (Tg), triiodothyronine (T3) and thyroxine (T4)." ([DailyMed: Thyrogen (thyrotropin alfa) prescribing information, Genzyme Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b52dfa36-f90b-4e19-9b5e-26db9d04df2b), label version 2023-02-24; accessed 2026-11-19.) Thyrotropin alfa is a recombinant form of human TSH that acts on TSH receptors in thyroid tissue.

There is no established mechanistic link between TSH receptor stimulation and migraine. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Any link to migraine is speculative.

The other top-ranked predictions are not independent support. Migraine with brainstem aura, and migraine with or without aura (susceptibility), are closely related to the parent migraine prediction. Several others (Raynaud disease, pulmonary hypertension, postural orthostatic tachycardia syndrome) have only loose associations with thyroid status, not with TSH administration. Hyperthyroidism scored highly but is biologically contradictory, since TSH stimulation would be expected to worsen it. It should be treated as a warning signal, not a candidate.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2700D | Thyrogen | Thyrotropin alfa | Powder for injection 0.9 mg, 2 | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-thyrotropin_alfa-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Thyrotropin Alfa the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Powder for injection 0.9 mg, 2 | 1 |
| Brand listed on the PBS | Thyrogen | 1 |
| Ingredient(s) | Thyrotropin alfa | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-thyrotropin_alfa-1 -->

## Safety Considerations

**Drug Interactions:** 45 potential interactions were identified, all graded Moderate in the DDInter database. The 20 listed in the compiled data are all glucose-lowering agents, including:
- Biguanides and sulfonylureas: metformin, chlorpropamide, glimepiride, glipizide, glyburide, acetohexamide
- Insulins: human insulin and insulin aspart (including aspart protamine)
- GLP-1 receptor agonists: albiglutide, dulaglutide, exenatide, semaglutide
- DPP-4 inhibitors: alogliptin, saxagliptin
- SGLT2 inhibitors: canagliflozin, dapagliflozin, empagliflozin, ertugliflozin
- Alpha-glucosidase inhibitor: acarbose

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications.

Mechanism-based concerns noted in the prediction analysis: thyrotropin alfa can transiently raise thyroid hormone levels and may cause tachycardia. This is relevant to several of the predicted cardiovascular indications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the TxGNN model (Evidence Level L5). There are no clinical trials or publications, and no plausible mechanistic link between TSH receptor agonism and migraine. Safety information from the product label has not been reviewed.

**To proceed, the following is needed:**
- Review of the TGA-approved Product Information (PI) for warnings, contraindications and approved indications
- Mechanism of action data (for example, from DrugBank)
- A biological rationale connecting TSH signalling to migraine, supported by preclinical or observational evidence
- Confirmation of route and dosing feasibility (the product is an injectable powder for diagnostic or adjunctive use)
- A cardiovascular safety assessment, given transient thyroid hormone elevation

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Thyrogen (thyrotropin alfa) prescribing information, Genzyme Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b52dfa36-f90b-4e19-9b5e-26db9d04df2b) |
| 2026-12-01 | „Thyrotropin alfa is recombinant human thyroid-stimulating hormone (TSH), marketed in Austr…“ → „Thyrotropin alfa is recombinant human thyroid-stimulating hormone (TSH) that appears in th…“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

