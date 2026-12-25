---
layout: default
title: Cefuroxime
parent: Model Prediction Only (L5)
nav_order: 143
evidence_level: L5
indication_count: 8
monitor_inn: "Cefuroxime"
predicted_indications: ["polyclonal hyperviscosity syndrome", "hyperamylasemia", "congenital analbuminemia", "Peptostreptococcus infectious disease", "blood group incompatibility", "premalignant hematological system disease", "monoclonal gammopathy", "hematological disease associated with an acquired peripheral neuropathy"]
last_modified_at: 2026-11-24
description: "Cefuroxime: predicted new indication polyclonal hyperviscosity syndrome (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Cefuroxime
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Cefuroxime: second-generation cephalosporin (beta-lactam antibacterial) → polyclonal hyperviscosity syndrome
{: .text-alpha }

## One-Sentence Summary

Cefuroxime is a second-generation cephalosporin antibacterial that inhibits bacterial cell wall synthesis. The TxGNN model predicts it may be relevant to **polyclonal hyperviscosity syndrome**, but **no clinical trials and no publications** support this prediction, and the proposed link has no plausible mechanistic basis.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | polyclonal hyperviscosity syndrome |
| TxGNN Prediction Score | 0.9976 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for cefuroxime: "Cefuroxime is a bactericidal agent that acts by inhibition of bacterial cell wall synthesis. Cefuroxime has activity in the presence of some beta-lactamases, both penicillinases and cephalosporinases, of Gram-negative and Gram-positive bacteria." ([DailyMed: cefuroxime sodium prescribing information, Sagent Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0a145288-733a-4966-b7ae-dc96eb103d8c), label version 2025-03-27; accessed 2026-11-19.) Cefuroxime is a beta-lactam antibacterial that inhibits bacterial cell wall synthesis.

Polyclonal hyperviscosity syndrome arises from raised levels of polyclonal immunoglobulins, which thicken the blood. No plausible link was identified between an antibacterial cell wall inhibitor and this condition. The high TxGNN score is likely a model artefact rather than a pharmacological signal. The same score was assigned to a second, equally implausible prediction (hyperamylasemia), which supports this interpretation.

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
| 5052X | Pharmacor Cefuroxime | Cefuroxime | Tablet 250 mg (as axetil) | Valid |
| 8292K | Pharmacor Cefuroxime | Cefuroxime | Tablet 250 mg (as axetil) | Valid |
| 11227X | Zinnat | Cefuroxime | Tablet 250 mg (as axetil) | Valid |
| 11228Y | Zinnat | Cefuroxime | Tablet 250 mg (as axetil) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the table above are single-ingredient oral tablets, and the list is complete; the table shows the current PBS Schedule status of each.

<!-- review:begin au-lic-20261117-cefuroxime-1 -->

> **Review correction (2026-12-01)**: Originally stated: "At least one licence is valid and the product is marketed as a single-ingredient oral tablet. The list is complete (1 licence)." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-cefuroxime-1 -->

---

<!-- review:begin au-lf-20261225-cefuroxime-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Cefuroxime the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 250 mg (as axetil) | 4 |
| Brand listed on the PBS | Zinnat | 2 |
| Brand listed on the PBS | Pharmacor Cefuroxime | 2 |
| Ingredient(s) | Cefuroxime | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-cefuroxime-1 -->

## Safety Considerations

Label-based warnings and contraindications are not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for full safety information.

**Drug Interactions:** 100 interactions were identified. The ones listed below are rated Moderate:
- Acid-suppressing agents: famotidine, ranitidine, cimetidine, nizatidine, omeprazole, esomeprazole, lansoprazole, dexlansoprazole, rabeprazole, pantoprazole
- Antacids: aluminium hydroxide, calcium carbonate, magaldrate, magnesium carbonate, magnesium hydroxide, magnesium oxide
- Aminoglycosides: kanamycin, neomycin
- Other: balsalazide

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. There are no trials or publications for this disease and no plausible mechanistic link, so the evidence level is L5.

**To proceed, the following is needed:**
- A credible mechanistic hypothesis connecting cefuroxime to immunoglobulin-driven hyperviscosity
- Any preclinical or clinical data directly studying this condition
- Mechanism of action data and TGA Product Information safety review

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: cefuroxime sodium prescribing information, Sagent Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0a145288-733a-4966-b7ae-dc96eb103d8c) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

