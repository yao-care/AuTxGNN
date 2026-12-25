---
layout: default
title: Levothyroxine
parent: Model Prediction Only (L5)
nav_order: 425
evidence_level: L5
indication_count: 4
monitor_inn: "Levothyroxine"
predicted_indications: ["renal hypodysplasia/aplasia", "bilateral renal agenesis", "Potter sequence", "Carney complex"]
last_modified_at: 2026-11-24
description: "Levothyroxine: predicted new indication Renal hypodysplasia/aplasia (evidence level L5). In Australia: 9 PBS items (9 currently listed)"
---

# Levothyroxine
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

## Levothyroxine: Renal hypodysplasia/aplasia
{: .text-alpha }

## One-Sentence Summary

Levothyroxine is a thyroid hormone replacement, recorded in the knowledge graph for hypothyroidism and thyroid-related conditions.
The TxGNN model predicts it may be effective for **renal hypodysplasia/aplasia**, but **no clinical trials and no publications** were found to support this prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Renal hypodysplasia/aplasia |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (9 of 9 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 9 (valid: 9) |
| Recommended Decision | Hold |

Other predictions were bilateral renal agenesis (0.9960), Potter sequence (0.9933) and Carney complex (0.9918). None has any supporting trial or publication.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for levothyroxine: "Thyroid hormones exert their physiologic actions through control of DNA transcription and protein synthesis. Triiodothyronine (T3) and L-thyroxine (T4) diffuse into the cell nucleus and bind to thyroid receptor proteins attached to DNA." ([DailyMed: Levoxyl (levothyroxine sodium) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=758588c3-c63e-491b-0aa2-4f50d80cb174), label version 2026-11-06; accessed 2026-11-19.) Levothyroxine is a synthetic thyroid hormone, and its use in thyroid disease is recorded in the knowledge graph.

Thyroid hormone has a recognised role in kidney development in animal models, which gives a loose biological rationale. However, renal hypodysplasia/aplasia is a structural malformation that arises in utero. Giving levothyroxine after birth is not expected to reverse it. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. One recorded thyroid cancer entry (familial papillary thyroid carcinoma with renal papillary neoplasia) links thyroid and renal disease nodes. This is a computational artefact rather than a therapeutic signal.

The related predictions are also weak:
- **Bilateral renal agenesis:** a lethal structural anomaly with no plausible mechanism for levothyroxine to restore absent kidney tissue.
- **Potter sequence:** a downstream consequence of renal failure or agenesis, determined before birth.
- **Carney complex:** the most biologically plausible, because it involves thyroid nodules and neoplasms. Any use would be adjunctive (for example TSH suppression) rather than disease-modifying, and no data support it.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2173J | Eutroxsig | Levothyroxine | Tablet containing 200 micrograms anhydrous levothyroxine sodium | Valid |
| 2174K | Eutroxsig | Levothyroxine | Tablet containing 50 micrograms anhydrous levothyroxine sodium | Valid |
| 2175L | Eutroxsig | Levothyroxine | Tablet containing 100 micrograms anhydrous levothyroxine sodium | Valid |
| 9287T | Eutroxsig | Levothyroxine | Tablet containing 75 micrograms anhydrous levothyroxine sodium | Valid |
| 12830G | Eltroxin | Levothyroxine | Tablet containing 125 micrograms anhydrous levothyroxine sodium | Valid |
| 12960D | LEVOXINE | Levothyroxine | Tablet containing 75 micrograms anhydrous levothyroxine sodium | Valid |
| 12968M | LEVOXINE | Levothyroxine | Tablet containing 100 micrograms anhydrous levothyroxine sodium | Valid |
| 12969N | LEVOXINE | Levothyroxine | Tablet containing 50 micrograms anhydrous levothyroxine sodium | Valid |
| 12970P | LEVOXINE | Levothyroxine | Tablet containing 200 micrograms anhydrous levothyroxine sodium | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-levothyroxine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Levothyroxine the data hold 9 PBS item(s): 9 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing 75 micrograms anhydrous levothyroxine sodium | 2 |
| Form and strength | Tablet containing 100 micrograms anhydrous levothyroxine sodium | 2 |
| Form and strength | Tablet containing 50 micrograms anhydrous levothyroxine sodium | 2 |
| Form and strength | Tablet containing 200 micrograms anhydrous levothyroxine sodium | 2 |
| Form and strength | Tablet containing 125 micrograms anhydrous levothyroxine sodium | 1 |
| Brand listed on the PBS | LEVOXINE | 4 |
| Brand listed on the PBS | Eutroxsig | 4 |
| Brand listed on the PBS | Eltroxin | 1 |
| Ingredient(s) | Levothyroxine | 9 |

Source: PBS Schedule items as held in the data used for this report; counted over 9 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-levothyroxine-1 -->

## Safety Considerations

Product Information warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI).

- **Relations recorded in the knowledge graph (not label text):** The knowledge graph lists contraindication relations with hypertension, pituitary and growth hormone deficiency conditions (including hypopituitarism and Sheehan syndrome), hypogonadotropic hypogonadism (including Kallmann syndrome), osteoporosis, diabetes mellitus and diabetic ketoacidosis, coronary artery disease and myocardial infarction, and thymus gland disease. These need confirmation against the PI.
- **Drug Interactions:** 100 interactions were found. The main ones listed are mostly moderate.
  - Antidiabetic agents: acarbose, metformin, pioglitazone, alogliptin, canagliflozin, dapagliflozin, empagliflozin, chlorpropamide, albiglutide, dulaglutide
  - Acid suppressants: omeprazole, rabeprazole, dexlansoprazole (moderate); cimetidine (minor)
  - Minerals and antacids: calcium phosphate, calcium acetate, magnesium oxide
  - Sympathomimetics: epinephrine, isometheptene, diethylpropion

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on the TxGNN model (deep learning) score alone, which may reflect similarities the model learned between related diseases, not biological evidence, with no trials or publications on renal hypodysplasia/aplasia. The proposed mechanism is speculative, and a postnatal thyroid hormone is unlikely to correct a structural malformation that arises in utero.

**To proceed, the following is needed:**
- Any preclinical or clinical evidence that directly studies levothyroxine in renal hypodysplasia/aplasia
- Mechanism of action data
- Safety information from the TGA-approved Product Information, including warnings and contraindications
- If a lead is wanted, Carney complex (thyroid manifestations) is the more plausible candidate to examine first

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not currently available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Levoxyl (levothyroxine sodium) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=758588c3-c63e-491b-0aa2-4f50d80cb174) |
| 2026-12-25 | PBS listing facts for Australia (counted over 9 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

