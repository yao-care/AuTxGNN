---
layout: default
title: Vancomycin
parent: Model Prediction Only (L5)
nav_order: 769
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Vancomycin: predicted new indication Diffuse scleroderma (evidence level L5). Approved use: Clostridium difficile colitis, staphylococcal infections…"
monitor_inn: "Vancomycin"
predicted_indications: ["diffuse scleroderma", "paratyphoid fever", "salmonellosis", "congenital analbuminemia", "polyclonal hyperviscosity syndrome", "hyperamylasemia", "typhoid fever", "blood group incompatibility", "streptococcal pneumonia", "premalignant hematological system disease"]
---

# Vancomycin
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

## Vancomycin: From Clostridium difficile Colitis and Gram-Positive Infections to Diffuse Scleroderma
{: .text-alpha }

## One-Sentence Summary

Vancomycin is a glycopeptide antibiotic originally used for Gram-positive infections such as *Clostridium difficile* colitis, staphylococcal infections and endocarditis.
The TxGNN model predicts it may be effective for **diffuse scleroderma**, but **no clinical trials** and only **1 unrelated case report** support this prediction, and the data compiled for this report found no plausible mechanistic link.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | *Clostridium difficile* colitis, staphylococcal infections, endocarditis, bacterial arthritis, staphylococcal pneumonia (approved indication text for the ARTG entry is not available) |
| Predicted New Indication | Diffuse scleroderma |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (10 of 10 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 10 (valid: 10) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for vancomycin: "Vancomycin is an antibacterial drug. […] The bactericidal action of vancomycin results primarily from inhibition of cell-wall biosynthesis. In addition, vancomycin alters bacterial-cell-membrane permeability and RNA synthesis." ([DailyMed: Tyzavan (vancomycin) prescribing information, Hikma Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=72e9c5e2-07cc-4a8b-ba64-b2e7619ea560), label version 2026-08-19; accessed 2026-11-19.) From general knowledge, vancomycin is a glycopeptide antibiotic that inhibits bacterial cell wall synthesis, and its efficacy in Gram-positive infections is well established.

Diffuse scleroderma is an autoimmune, fibrotic disease. Vancomycin has no known immunomodulatory or antifibrotic action, so no plausible mechanistic link to this condition was identified. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The only retrieved paper is a case report of erythroderma with sepsis and eosinophilia, which does not address scleroderma.

**Other predictions reviewed (all lower priority):**

| Predicted Indication | TxGNN Score | Evidence Level | Assessment |
|------|------|------|------|
| Paratyphoid fever | 0.9985 | L5 | Gram-negative pathogen; vancomycin cannot cross the outer membrane. Only an antibiogram survey was found. |
| Salmonellosis | 0.9981 | L5 | Intrinsic resistance. Literature is resistance surveillance and reviews. Oral vancomycin may disrupt colonisation resistance and worsen enteric infection. |
| Congenital analbuminemia | 0.9979 | L5 | No mechanistic link, no literature. |
| Polyclonal hyperviscosity syndrome | 0.9979 | L5 | No mechanistic link, no literature. |
| Hyperamylasemia | 0.9979 | L5 | A laboratory finding, not a treatable target. |
| Typhoid fever | 0.9975 | L5 | Gram-negative; only case reports and general reviews, none showing vancomycin efficacy. |
| Blood group incompatibility | 0.9963 | L5 | Unrelated; one irrelevant microbiology paper. |
| Streptococcal pneumonia | 0.9960 | L4 | Biologically plausible (Gram-positive, reserve option for resistant pneumococci), but largely overlaps existing Gram-positive indications. Evidence is reviews and surveillance only. |
| Premalignant haematological system disease | 0.9954 | L5 | No mechanistic link, no literature. |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31541072](https://pubmed.ncbi.nlm.nih.gov/31541072/) | 2019 | Case report | The American Journal of Case Reports | Case of diffuse exfoliative rash (erythroderma) with sepsis and eosinophilia in a 56-year-old man. It does not address scleroderma or vancomycin efficacy. |

<!-- review:begin au-lt-20261225-vancomycin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Vancomycin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT06148025](https://clinicaltrials.gov/study/NCT06148025) | Antibiotics and Vaccine Immune Responses Study | Phase 4 | Recruiting | 348 | South Australian Health and Medical Research Institute | 2023-11-23 – 2028-10-01 |
| [NCT06637332](https://clinicaltrials.gov/study/NCT06637332) | Daptomycin vs. Vancomycin for the Treatment of Methicillin Resistant S. Aureus Bacteremia | Phase 4 | Recruiting | 300 | Blacktown Hospital · Concord Repatriation and General Hospital · Nepean Hospital and 10 more site(s) | 2024-11-14 – 2029-11 |
| [NCT04948463](https://clinicaltrials.gov/study/NCT04948463) | Early Versus Late Stopping of Antibiotics in Children With Cancer and High-risk Febrile Neutropenia | Phase 4 | Completed | 55 | Royal Children's Hospital | 2021-11-15 – 2025-12-17 |
| [NCT04044703](https://clinicaltrials.gov/study/NCT04044703) | Improving Dosing of Vancomycin in Young Infants With Infections | Phase 4 | Completed | 44 | Royal Hospital for Women · Children's Hospital at Westmead · Royal Children's Hospital Melbourne and 1 more site(s) | 2019-08-30 – 2021-01-03 |
| [NCT01499277](https://clinicaltrials.gov/study/NCT01499277) | Evaluation of Ceftaroline Fosamil Versus Vancomycin Plus Aztreonam in the Treatment of Patients With Skin Infections | Phase 3 | Completed | 802 | Research Site | 2012-05 – 2015-01 |
| [NCT03595553](https://clinicaltrials.gov/study/NCT03595553) | Comparison of Ridinilazole Versus Vancomycin Treatment for Clostridium Difficile Infection | Phase 3 | Completed | 759 | Westmead Hospital · Sunshine Coast University Hospital · Mater Misericordiae and 3 more site(s) | 2019-01-28 – 2021-11-17 |
| [NCT05370885](https://clinicaltrials.gov/study/NCT05370885) | VE202 in Patients With Mild-to-Moderate Ulcerative Colitis | Phase 2 | Terminated | 114 | Concord Repatriation General Hospital · Mater Misericordiae Ltd and Mater Research Ltd · St Vincent's Hospital Melbourne Department of Gastroenterology | 2023-05-08 – 2025-08-29 |
| [NCT01427842](https://clinicaltrials.gov/study/NCT01427842) | Dose Enhancement of Vancomycin IN Everyday Patients | Phase 2 | Unknown | 100 | The Canberra Hospital | 2011-08 – 2012-07 |
| [NCT02210169](https://clinicaltrials.gov/study/NCT02210169) | RCT of Continuous Versus Intermittent Infusion of Vancomycin in Neonates | N/A | Completed | 111 | Royal Hospital for Women · The Royal Children's Hospital | 2014-09 – 2018-05 |
| [NCT01537666](https://clinicaltrials.gov/study/NCT01537666) | Inhaled Vancomycin Tolerability, Safety and Pharmacokinetics | Phase 1 | Completed | 25 | Mater Adult Hospital · Linear Clinical Research Ltd. | 2011-11 – 2012-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 10 record(s) found; 10 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-vancomycin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2269K | Vancomycin Viatris | Vancomycin | Powder for injection 1 g (1,000,000 I.U.) (as hydrochloride) | Valid |
| 2270L | Vancomycin Viatris | Vancomycin | Powder for injection 1 g (1,000,000 I.U.) (as hydrochloride) | Valid |
| 3113W | Vancocin | Vancomycin | Capsule 125 mg (125,000 I.U.) (as hydrochloride) | Valid |
| 3114X | Vancocin | Vancomycin | Capsule 250 mg (250,000 I.U.) (as hydrochloride) | Valid |
| 3130R | Vancomycin Viatris | Vancomycin | Powder for injection 500 mg (500,000 I.U.) (as hydrochloride) | Valid |
| 3131T | Vancomycin Viatris | Vancomycin | Powder for injection 500 mg (500,000 I.U.) (as hydrochloride) | Valid |
| 3323X | Vancomycin Viatris | Vancomycin | Powder for injection 500 mg (500,000 I.U.) (as hydrochloride) | Valid |
| 5083M | Vancomycin Viatris | Vancomycin | Powder for injection 1 g (1,000,000 I.U.) (as hydrochloride) | Valid |
| 14696L | Vancomycin Viatris | Vancomycin | Powder for injection 500 mg (500,000 I.U.) (as hydrochloride) | Valid |
| 14704X | Vancomycin Viatris | Vancomycin | Powder for injection 1 g (1,000,000 I.U.) (as hydrochloride) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-vancomycin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Vancomycin the data hold 10 PBS item(s): 10 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Powder for injection 500 mg (500,000 I.U.) (as hydrochloride) | 4 |
| Form and strength | Powder for injection 1 g (1,000,000 I.U.) (as hydrochloride) | 4 |
| Form and strength | Capsule 125 mg (125,000 I.U.) (as hydrochloride) | 1 |
| Form and strength | Capsule 250 mg (250,000 I.U.) (as hydrochloride) | 1 |
| Brand listed on the PBS | Vancomycin Viatris | 8 |
| Brand listed on the PBS | Vancocin | 2 |
| Ingredient(s) | Vancomycin | 10 |

Source: PBS Schedule items as held in the data used for this report; counted over 10 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-vancomycin-1 -->

## Safety Considerations

**Contraindications and warnings from the knowledge graph (not label text):** the TxGNN knowledge graph links vancomycin to the following conditions as contraindications or cautions:
- Kidney disease
- Pyoureter
- Neutropenia
- Agranulocytosis
- Hearing disorder and auditory system disease

**Drug interactions:** The interaction query returned 100 interactions in total. Examples from the 20 listed include:
- **Major:** human immunoglobulin G (intravenous), human botulinum neurotoxin A/B immune globulin, and live *Vibrio cholerae* CVD 103-HgR vaccine.
- **Moderate:**
  - Nephrotoxic or ototoxic combinations: amikacin, amphotericin B (including lipid complex), bacitracin, capreomycin, carboplatin.
  - NSAIDs: ketorolac, ibuprofen, diclofenac, celecoxib.
  - Others: metformin, estradiol, ethinylestradiol, mesalazine, balsalazide, ibandronate, cholestyramine.

Please also refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (L5). There are no clinical trials, the single paper is unrelated, and vancomycin has no recognised antifibrotic or immunomodulatory mechanism for diffuse scleroderma. None of the other nine predicted indications showed meaningful new evidence. Streptococcal pneumonia is plausible but largely duplicates existing Gram-positive use.

**To proceed, the following is needed:**
- Mechanism of action data (MOA) to enable mechanistic-link analysis
- TGA Product Information, including approved indications, warnings and contraindications for ARTG 14696L
- Any preclinical or clinical rationale linking vancomycin to scleroderma pathophysiology (none identified so far)
- If a new direction is pursued, streptococcal pneumonia is a better candidate for a focused literature review, although it mostly overlaps existing indications

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Tyzavan (vancomycin) prescribing information, Hikma Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=72e9c5e2-07cc-4a8b-ba64-b2e7619ea560) |
| 2026-12-25 | PBS listing facts for Australia (counted over 10 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 10 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

