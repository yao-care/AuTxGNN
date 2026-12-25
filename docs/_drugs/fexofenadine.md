---
layout: default
title: Fexofenadine
parent: Model Prediction Only (L5)
nav_order: 296
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Fexofenadine: predicted new indication Rosacea conjunctivitis (evidence level L5). Approved use: Allergic rhinitis, vasomotor rhinitis, atopic conjunctivitis…"
monitor_inn: "Fexofenadine"
predicted_indications: ["rosacea conjunctivitis"]
---

# Fexofenadine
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

## Fexofenadine: From Allergic Rhinitis to Rosacea Conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Fexofenadine is a selective peripheral H1-receptor antagonist, originally used for allergic rhinitis, allergic and other forms of conjunctivitis, and idiopathic urticaria.
The TxGNN model predicts it may be effective for **rosacea conjunctivitis**,
but there are currently **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Allergic rhinitis, vasomotor rhinitis, atopic conjunctivitis, papillary conjunctivitis, vernal conjunctivitis, idiopathic urticaria |
| Predicted New Indication | Rosacea conjunctivitis |
| TxGNN Prediction Score | 0.9985 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

*Note: The original indications above are the known uses listed for this drug. The ARTG entry in the data compiled for this report has no approved indication text.*

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of fexofenadine as: Histamine H1 receptor antagonist ([ChEMBL CHEMBL1200618 (fexofenadine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200618), CC BY-SA 3.0; accessed 2026-12-01.) Fexofenadine is known to be a selective peripheral H1-receptor antagonist. It is already used for allergic and atopic conjunctivitis, and mechanistically it may relieve a histamine-mediated component of ocular surface inflammation.

The link to rosacea conjunctivitis is weak. Ocular rosacea is driven mainly by meibomian gland dysfunction, Demodex mites, and neutrophil- and MMP-mediated inflammation, not primarily by histamine. At best, an antihistamine might ease itch or allergic-type symptoms. The prediction rests only on the TxGNN score, with no supporting trials or literature.

| Rank | Predicted Indication | Score | Plausibility |
|---|------|------|------|

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin au-lt-20261225-fexofenadine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Fexofenadine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT06205381](https://clinicaltrials.gov/study/NCT06205381) | Assessment of the Safety, Tolerability and Pharmacokinetics of AV078 in Healthy Volunteers | Phase 1 | Completed | 89 | Q-Pharm · Nucleus Network Pty Ltd | 2024-01-31 – 2025-02-08 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-fexofenadine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 4237B | Telfast | Fexofenadine | Tablet 60 mg | Valid |
| 4238C | Telfast 120 | Fexofenadine | Tablet 120 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-fexofenadine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Fexofenadine the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 60 mg | 1 |
| Form and strength | Tablet 120 mg | 1 |
| Brand listed on the PBS | Telfast | 1 |
| Brand listed on the PBS | Telfast 120 | 1 |
| Ingredient(s) | Fexofenadine | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-fexofenadine-1 -->

## Safety Considerations

- **Contraindications flagged in the knowledge graph (not label text):** hypertension and hypertensive disorder, kidney disease, diabetes mellitus and diabetic ketoacidosis, benign prostatic hyperplasia, coronary artery disease, coronary atherosclerosis, arteriosclerosis and atherosclerosis, angle-closure glaucoma, hyperthyroidism, Graves disease and thyrotoxicosis, and pyoureter. These come from graph edges and should be verified against the Product Information (PI), as some are typical of older, sedating or decongestant-containing antihistamine products.
- **Drug Interactions:** The interaction query returned 100 interactions in total; the 20 shown in the compiled data are summarised below.
  - *Moderate:* eliglustat, eluxadoline, rolapitant, and antacids (magnesium hydroxide, aluminium hydroxide, magaldrate, magnesium carbonate). Antacids containing aluminium or magnesium may reduce fexofenadine absorption, so dosing should be separated.
  - *Minor:* clarithromycin, miconazole, clotrimazole.
  - *Severity unclassified:* calcitriol, doxycycline, cimetidine, levocarnitine, epinephrine, dolasetron, dicyclomine, chlorhexidine, famotidine, acetylsalicylic acid.

Warnings and contraindications from the label were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score, with no clinical trials or literature, and the proposed mechanism is weak for rosacea conjunctivitis. Oral fexofenadine is also not an ocular-targeted formulation.

**To proceed, the following is needed:**
- Mechanism of action data to support a mechanistic-link analysis
- Label warnings and contraindications from the TGA PI, to allow safety screening
- A literature and trial search specific to antihistamines in ocular rosacea
- Clarification of the approved indication text for ARTG 4237B
- A route and formulation assessment (oral versus ocular)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200618 (fexofenadine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200618) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

