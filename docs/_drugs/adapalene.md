---
layout: default
title: Adapalene
parent: Model Prediction Only (L5)
nav_order: 26
evidence_level: L5
indication_count: 1
monitor_inn: "adapalene"
predicted_indications: ["zinc, elevated plasma"]
last_modified_at: 2026-11-24
description: "Adapalene: predicted new indication zinc, elevated plasma (evidence level L5). In Australia: 3 PBS items (3 currently listed)"
---

# Adapalene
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

## Adapalene: topical retinoid (RAR-beta/gamma agonist) → zinc, elevated plasma
{: .text-alpha }

## One-Sentence Summary

Adapalene is a topical retinoid marketed in Australia as a combination gel. The TxGNN model predicts it may be relevant to **zinc, elevated plasma**, but there are **no clinical trials** and **no publications** supporting this direction, so it rests on model prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | zinc, elevated plasma |
| TxGNN Prediction Score | 0.9951 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (3 of 3 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 3 (valid: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for adapalene: "Adapalene binds to specific retinoic acid nuclear receptors but does not bind to cytosolic receptor protein. Biochemical and pharmacological profile studies have demonstrated that adapalene is a modulator of cellular differentiation, keratinization, and inflammatory processes." ([DailyMed: Differin (adapalene) prescribing information, Galderma Laboratories, L.P.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a0031324-92a6-4c11-90e2-c2818f7278ec), label version 2023-12-27; accessed 2026-11-19.) As general pharmacological background, adapalene is a topical retinoid that selectively binds retinoic acid receptors (RAR-beta and RAR-gamma) and modulates keratinocyte differentiation and inflammation.

No clinically supported mechanistic link between these actions and systemic zinc homeostasis (such as zinc transporters, metallothionein or albumin binding) was identified. The high score (0.9951) is a model output only. It may reflect network proximity through shared gene or pathway nodes rather than a true pharmacological effect.

Elevated plasma zinc is also a laboratory finding more than a disease with a defined treatment target, so the clinical meaning of this prediction is unclear. Adapalene is applied topically, and a route-compatibility assessment for a systemic condition has not been completed.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin au-lt-20261225-adapalene-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Adapalene as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01014689](https://clinicaltrials.gov/study/NCT01014689) | Comparison of Epiduo Associated With Lymecycline Versus Epiduo Vehicle Associated With Lymecycline in Acne Vulgaris | Phase 3 | Completed | 378 | Galderma Investigator site | 2009-08 – 2010-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-adapalene-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8954G | Epiduo | Adapalene + benzoyl peroxide | Gel 1 mg-25 mg per g, 30 g | Valid |
| 8955H | Epiduo | Adapalene + benzoyl peroxide | Gel 1 mg-25 mg per g, 30 g | Valid |
| 13363H | Epiduo | Adapalene + benzoyl peroxide | Gel 1 mg-25 mg per g, 30 g | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

This is a combination product licence (listed as a single-ingredient entry in the data), so it should not be taken to describe how adapalene alone is approved. The dosage form is topical.

<!-- review:begin au-lf-20261225-adapalene-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Adapalene the data hold 3 PBS item(s): 3 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Gel 1 mg-25 mg per g, 30 g | 3 |
| Brand listed on the PBS | Epiduo | 3 |
| Ingredient(s) | Adapalene + benzoyl peroxide | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 3 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-adapalene-1 -->

## Safety Considerations

No label-based warnings or contraindications are available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for safety information.

**Drug Interactions:** 58 potential interactions were identified, all with an unclassified severity level. Examples include:
- Doxycycline, minocycline and tetracycline
- Pantoprazole, omeprazole and rabeprazole
- Prednisone, triamcinolone and budesonide
- Metronidazole, fluconazole and ibuprofen
- Clopidogrel and bupropion

Interaction severity has not been graded, so these should be reviewed against the PI and a clinical interaction resource.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or publications (Evidence Level L5). No plausible mechanistic link to zinc handling was identified, and the target condition is a laboratory finding rather than a treatable disease. The topical-only product also raises a route question for a systemic indication.

**To proceed, the following is needed:**
- Mechanism of action data and a defined mechanistic hypothesis linking adapalene to zinc homeostasis
- Evidence that elevated plasma zinc is a clinically meaningful treatment target
- Assessment of route compatibility (topical product versus a systemic condition)
- TGA Product Information warnings and contraindications for safety screening
- Any preclinical or clinical studies directly examining adapalene and plasma zinc

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Differin (adapalene) prescribing information, Galderma Laboratories, L.P.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a0031324-92a6-4c11-90e2-c2818f7278ec) |
| 2026-12-25 | PBS listing facts for Australia (counted over 3 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

