---
layout: default
title: Ganirelix
parent: Model Prediction Only (L5)
nav_order: 329
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Ganirelix"
predicted_indications: ["hypertrichosis (disease)", "Ambras type hypertrichosis universalis congenita", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "familial male-limited precocious puberty", "persistent fetal circulation syndrome", "aromatase excess syndrome", "centra precocious puberty 1", "familial isolated trichomegaly"]
description: "Ganirelix: predicted new indication Hypertrichosis (disease) (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Ganirelix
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

## Ganirelix: Hypertrichosis (disease)
{: .text-alpha }

## One-Sentence Summary

Ganirelix is a GnRH receptor antagonist used to prevent premature ovulation in women undergoing ovarian stimulation during fertility treatment.
The TxGNN model predicts it may be effective for **hypertrichosis**, but there are currently **0 clinical trials** and **0 publications** supporting this direction.
The prediction is model-based only, and no plausible mechanistic pathway has been identified.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypertrichosis (disease) |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for ganirelix: "The pulsatile release of GnRH stimulates the synthesis and secretion of luteinizing hormone (LH) and follicle-stimulating hormone (FSH). The frequency of LH pulses in the mid and late follicular phase is approximately 1 pulse per hour. […] Ganirelix acetate acts by competitively blocking the GnRH receptors on the pituitary gonadotroph and subsequent transduction pathway." ([DailyMed: Fyremadel (ganirelix acetate) prescribing information, Ferring Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5f0908b5-3551-47fd-95f7-3669b0dff7f1), label version 2026-10-16; accessed 2026-11-19.) Pharmacology data identify ganirelix as an antagonist of the GnRH receptor (GNRHR). By blocking this receptor, it suppresses LH and FSH release and, downstream, gonadal sex steroids.

This mechanism does not clearly connect to hypertrichosis. Hypertrichosis is not primarily driven by gonadotropins, unlike hirsutism, which is androgen-dependent. The high TxGNN score (0.9998) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, so it should be treated as a hypothesis-generating signal only.

The other top-ranked predictions show the same pattern. Most are developmental or structural conditions with no plausible link to GnRH antagonism (for example, Ambras syndrome, Dandy-Walker malformation syndromes and isolated hair shaft abnormalities). A few sit within the reproductive endocrine domain and are biologically more coherent, although none has clinical support here:

- **Central precocious puberty:** GnRH receptor blockade is mechanistically sound, but GnRH agonists are the established standard of care. Ganirelix's short half-life and daily injection limit its practicality.
- **Familial male-limited precocious puberty:** The defect (activating LHCGR mutations) lies downstream of GnRH, so efficacy would be expected to be limited.
- **Aromatase excess syndrome:** Excess oestrogen arises mainly from peripheral aromatisation, which GnRH antagonism would not address.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 9583J | GANIRELIX SUN | Ganirelix | Injection 250 micrograms (as acetate) in 0.5 mL pre-filled syringe | Valid |
| 9584K | GANIRELIX SUN | Ganirelix | Injection 250 micrograms (as acetate) in 0.5 mL pre-filled syringe | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-ganirelix-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Ganirelix the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Injection 250 micrograms (as acetate) in 0.5 mL pre-filled syringe | 2 |
| Brand listed on the PBS | GANIRELIX SUN | 2 |
| Ingredient(s) | Ganirelix | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-ganirelix-1 -->

## Safety Considerations

- **Drug Interactions:** Seven interaction records were identified. Six are rated Moderate (DDInter) and involve other agents acting on the reproductive hormone axis:
  - Gonadorelin
  - Chorionic gonadotropin (human)
  - Menotropins
  - Triptorelin
  - Follitropin
  - Urofollitropin

  The seventh is a pharmacology record confirming ganirelix's target, the GnRH receptor, and is not an interaction.

Warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for these.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for hypertrichosis rests on a TxGNN model (deep learning) score alone, which may reflect similarities the model learned between related diseases, not biological evidence, with no clinical trials, no literature and no plausible mechanism. Of the other top-ranked candidates, only central precocious puberty, familial male-limited precocious puberty and aromatase excess syndrome have any biological coherence. Each of these is better served by existing therapies and has no supporting clinical data.

**To proceed, the following is needed:**
- Product Information (PI) warnings and contraindications, which are currently a blocking gap for safety screening
- Mechanism of action data (for example, from DrugBank) to support a mechanistic-link analysis
- Systematic literature and trial searches for hypertrichosis, and for central precocious puberty if that is pursued as a research question
- Confirmation of the approved indication text for ARTG 9583J
- Route and formulation compatibility assessment for any new indication, including paediatric use

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Fyremadel (ganirelix acetate) prescribing information, Ferring Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5f0908b5-3551-47fd-95f7-3669b0dff7f1) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

