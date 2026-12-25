---
layout: default
title: Silver
parent: Model Prediction Only (L5)
nav_order: 674
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Silver: predicted new indication Bone Paget disease (evidence level L5). Approved use: Not recorded in the data compiled for this report (marketed as silver…"
monitor_inn: "silver"
predicted_indications: ["bone Paget disease"]
---

# Silver
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Silver: From Wound Care Dressings to bone Paget disease
{: .text-alpha }

## One-Sentence Summary

Silver is the active antimicrobial component in several silver-impregnated wound dressings marketed in Australia. The TxGNN model predicts it may be relevant to **bone Paget disease**, but **0 clinical trials** and **no supportive publications** back this prediction. The five retrieved papers mention silver only as a laboratory staining reagent, not as a treatment.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the data compiled for this report (marketed as silver-containing wound dressings) |
| Predicted New Indication | Bone Paget disease |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (16 of 17 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 17 (valid: 16) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Silver is used in Australia as a component of topical wound dressings, but no approved indication text is recorded for these products in the data compiled for this report.

No credible mechanistic link between silver and Paget disease of bone was identified. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It most likely reflects co-occurrence of "silver" with Paget disease literature through histological staining methods (for example, silver staining of nucleolar organizer regions in osteoclasts). This is a methodological artefact rather than a therapeutic signal.

There is also no pharmacological basis to infer an osteoclast-modulating effect of silver. In addition, silver dressings are applied to the skin surface, whereas Paget disease of bone is a systemic skeletal disorder. Route compatibility has not been established.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

None of these publications evaluates silver as a treatment. All are laboratory or histology papers.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [9836854](https://pubmed.ncbi.nlm.nih.gov/9836854/) | 1998 | Histopathology study | Bone | Silver-stained nucleolar organizer regions (AgNORs) were increased in osteoclast nuclei in Paget's disease. Silver is used as a stain, not a therapy. |
| [3163726](https://pubmed.ncbi.nlm.nih.gov/3163726/) | 1988 | Imaging/localisation study | J Nucl Med | Gallium-67 citrate localises in osteoclast nuclei in Paget's disease. Unrelated to silver pharmacology. |
| [9227338](https://pubmed.ncbi.nlm.nih.gov/9227338/) | 1997 | Laboratory methods | J Pathol | Vitamin D receptor mRNA quantification in tissue sections. Unrelated to silver as a therapeutic agent. |
| [2420233](https://pubmed.ncbi.nlm.nih.gov/2420233/) | 1985 | Histological methods | Anat Anz | Silver impregnation method for bone tissue. |
| [4111887](https://pubmed.ncbi.nlm.nih.gov/4111887/) | 1972 | Histological methods | Stain Technol | Silver staining of bone before decalcification to measure osteoid. |

---

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2439J | Mepilex Ag | dressing foam with silicone and silver | Dressings 10 cm x 10 cm, 5 | Valid |
| 2470B | Mepilex Border Ag | dressing foam with silicone and silver | Dressings, border, 10 cm x 10 cm, 5 | Valid |
| 4252T | Allevyn Ag Adhesive 66800073 | dressing foam with silver | Dressings, adhesive, 7.5 cm x 7.5 cm, 10 | Valid |
| 4255Y | Allevyn Ag Adhesive 66800075 | dressing foam with silver | Dressings, adhesive, 10 cm x 10 cm, 10 | Valid |
| 4258D | Allevyn Ag Adhesive 66800078 | dressing foam with silver | Dressings, adhesive, 12.5 cm x 12.5 cm, 10 | Valid |
| 4259E | Allevyn Ag Non-Adhesive 66800086 | dressing foam with silver | Dressings, non-adhesive, 10 cm x 10 cm, 10 | Valid |
| 4263J | Allevyn Ag Gentle Border 66800460 | dressing foam with silver | Dressings 7.5 cm x 7.5 cm, 10 | Valid |
| 4266M | Allevyn Ag Gentle Border 66800461 | dressing foam with silver | Dressings 10 cm x 10 cm, 10 | Valid |
| 4270R | Allevyn Ag Gentle Border 66800462 | dressing foam with silver | Dressings 12.5 cm x 12.5 cm, 10 | Valid |
| 4646M | Biatain Ag 9622 | dressing with silver | Hydroactive dressings non-adhesive 10 cm x 10 cm, 5 | Valid |
| 4647N | Biatain Ag 9632 | dressing with silver | Hydroactive dressings adhesive 12.5 cm x 12.5 cm, 5 | Valid |
| 4648P | Atrauman Ag 499572 | dressing with silver | Tulle dressings 10 cm x 10 cm, 3 | Valid |
| 12591Q | Atrauman Ag 499573 | dressing with silver | Tulle dressings 10 cm x 10 cm, 10 | Valid |
| 15373D | Aquacel Ag+ Extra 413567 | dressing hydrofibre with silver | Dressing 10 cm x 10 cm | Valid |
| 15396H | Aquacel Ag+ Extra 413568 | dressing hydrofibre with silver | Dressing 15 cm x 15 cm | Valid |
| 15409B | Aquacel Ag+ Ribbon 413571 | dressing hydrofibre with silver | Ribbon 2 cm x 45 cm | Valid |
| 10097K | Aquacel Ag 403708 | dressing hydrofibre with silver | Dressing 10 cm x 10 cm | No longer listed on the PBS Schedule |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-silver-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Silver the data hold 17 PBS item(s): 16 currently listed and 1 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tulle dressings 10 cm x 10 cm, 10 | 1 |
| Form and strength | Dressings, adhesive, 7.5 cm x 7.5 cm, 10 | 1 |
| Form and strength | Dressings 10 cm x 10 cm, 5 | 1 |
| Form and strength | Dressing 10 cm x 10 cm | 1 |
| Form and strength | Dressing 15 cm x 15 cm | 1 |
| Form and strength | Ribbon 2 cm x 45 cm | 1 |
| Form and strength | 10 further value(s) | 10 |
| Brand listed on the PBS | Atrauman Ag 499573 | 1 |
| Brand listed on the PBS | Allevyn Ag Adhesive 66800073 | 1 |
| Brand listed on the PBS | Mepilex Ag | 1 |
| Brand listed on the PBS | Aquacel Ag+ Extra 413567 | 1 |
| Brand listed on the PBS | Aquacel Ag+ Extra 413568 | 1 |
| Brand listed on the PBS | Aquacel Ag+ Ribbon 413571 | 1 |
| Brand listed on the PBS | 10 further value(s) | 10 |
| Ingredient(s) | dressing foam with silver | 7 |
| Ingredient(s) | dressing with silver | 4 |
| Ingredient(s) | dressing hydrofibre with silver | 3 |
| Ingredient(s) | dressing foam with silicone and silver | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 16 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-silver-1 -->

## Safety Considerations

Please refer to the TGA-approved Product Information (PI) for safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (Evidence Level L5). The retrieved literature uses silver only as a staining reagent, and there are no registered clinical trials. A topical wound dressing is also not a plausible route for treating a systemic bone disease.

**To proceed, the following is needed:**
- Evidence of a genuine pharmacological link between silver and osteoclast biology or Paget disease (preclinical or mechanistic studies)
- Mechanism of action data for silver
- Original approved indication text and warnings/contraindications from the Product Information for the ARTG-listed products
- Assessment of route and formulation feasibility, since the marketed products are topical dressings

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-25 | PBS listing facts for Australia (counted over 16 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

