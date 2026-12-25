---
layout: default
title: Cortisone
parent: Model Prediction Only (L5)
nav_order: 185
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-24
monitor_inn: "Cortisone"
predicted_indications: ["primary cutaneous T-cell lymphoma", "myelodysplastic syndrome", "lymphosarcoma", "candidiasis", "refractory cytopenia of childhood", "unclassified myelodysplastic syndrome", "partial deletion of the long arm of chromosome 5"]
description: "Cortisone: predicted new indication Primary cutaneous T-cell lymphoma (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Cortisone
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

## Cortisone: Primary cutaneous T-cell lymphoma
{: .text-alpha }

## One-Sentence Summary

Cortisone is an oral corticosteroid (glucocorticoid) marketed in Australia.
The TxGNN model predicts it may be relevant to **primary cutaneous T-cell lymphoma**, but the supporting evidence is thin: **1 clinical trial** that does not study this disease or cortisone, and **5 publications**, all historical case reports or reviews from 1951 to 1964.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Primary cutaneous T-cell lymphoma |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Detailed mechanism of action data is not available in the data compiled for this report. As a class, corticosteroids have lympholytic activity: they act through the glucocorticoid receptor and can trigger apoptosis in lymphoid cells. This offers a plausible biological link to T-cell lymphoma.

The link is general rather than specific to cortisone. The literature on this disease consists of mid-20th-century case reports on mycosis fungoides, the most common form of cutaneous T-cell lymphoma. No modern study tests cortisone in this condition. The mechanistic argument therefore rests on the glucocorticoid class, not on evidence for cortisone itself.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04799275](https://clinicaltrials.gov/study/NCT04799275) | Phase 2/3 | Active, not recruiting | 422 | R-miniCHOP with or without oral azacitidine in patients aged 75 or older with diffuse large B-cell lymphoma. This is a B-cell disease, and cortisone is not studied (prednisone is only a regimen component). Not directly relevant. |

No trial directly studies primary cutaneous T-cell lymphoma.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [14169182](https://pubmed.ncbi.nlm.nih.gov/14169182/) | 1964 | Review | Journal de medecine et de chirurgie pratiques | General review of mycosis fungoides (no abstract available). |
| [14884116](https://pubmed.ncbi.nlm.nih.gov/14884116/) | 1951 | Case report | Svenska lakartidningen | Combined ACTH and cortisone therapy in a patient with impetigo herpetiformis, mycosis fungoides and erythroderma psoriatica. |
| [14896727](https://pubmed.ncbi.nlm.nih.gov/14896727/) | 1951 | Case report | Dermatologica | Effects of cortisone in two cases of mycosis fungoides. |
| [13612293](https://pubmed.ncbi.nlm.nih.gov/13612293/) | 1958 | Case report | Lyon medical | Two cases of mycosis treated with delta-cortisone; a terminal ulceronecrotic process was probably linked to the medication. |
| [13536705](https://pubmed.ncbi.nlm.nih.gov/13536705/) | 1957 | Case report | Bulletin de la Societe francaise de dermatologie et de syphiligraphie | Two cases of bronchial epithelioma in patients with mycosis fungoides treated with cortisone. |

---

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1246N | Cortate | Cortisone | Tablet containing cortisone acetate 5 mg | Valid |
| 1247P | Cortate | Cortisone | Tablet containing cortisone acetate 25 mg | Valid |
| 13862N | Cortate | Cortisone | Tablet containing cortisone acetate 25 mg | Valid |
| 13946B | Cortate | Cortisone | Tablet containing cortisone acetate 5 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-cortisone-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Cortisone the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing cortisone acetate 5 mg | 2 |
| Form and strength | Tablet containing cortisone acetate 25 mg | 2 |
| Brand listed on the PBS | Cortate | 4 |
| Ingredient(s) | Cortisone | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-cortisone-1 -->

## Safety Considerations

Please refer to the TGA-approved Product Information (PI) for safety information. No drug interaction records were found in the data compiled for this report.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No cited study directly tests cortisone in primary cutaneous T-cell lymphoma in a controlled or modern setting. The only evidence is 1950s–1960s case reports, and the single linked trial concerns a different (B-cell) lymphoma. The prediction is therefore at the model-prediction level (L5), with a plausible but class-level glucocorticoid mechanism.

**To proceed, the following is needed:**
- Mechanism of action data for cortisone specifically
- Contemporary clinical evidence for cortisone, or for systemic corticosteroids more broadly, in cutaneous T-cell lymphoma
- Safety information from the TGA-approved Product Information, including warnings and contraindications
- Comparison against current standard therapies for cutaneous T-cell lymphoma to define any added role

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

