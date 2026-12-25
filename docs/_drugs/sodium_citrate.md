---
layout: default
title: Sodium Citrate
parent: Model Prediction Only (L5)
nav_order: 681
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
description: "Sodium Citrate: predicted new indication Papillary conjunctivitis (evidence level L5). Approved use: Peptic ulcer disease, gastroesophageal reflux disease, dyspepsia…"
monitor_inn: "Sodium citrate"
predicted_indications: ["papillary conjunctivitis", "nasal cavity disease", "stomach disease", "postgastrectomy syndrome", "gastroduodenitis", "familial visceral myopathy", "rosacea conjunctivitis", "allergic urticaria"]
---

# Sodium Citrate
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

## Sodium Citrate: From Peptic Ulcer Disease and Reflux to Papillary Conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Sodium citrate is an acid-buffering agent, originally used for upper gastrointestinal conditions such as peptic ulcer disease, gastroesophageal reflux disease and dyspepsia, as well as upper-airway conditions such as the common cold and pharyngitis.
The TxGNN model predicts it may be effective for **papillary conjunctivitis**, but **no clinical trials and no publications** currently support this prediction.
The prediction is a model output only and should be treated as a hypothesis.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Peptic ulcer disease, gastroesophageal reflux disease, dyspepsia, pharyngitis, common cold (the registered ARTG indication text is not available) |
| Predicted New Indication | Papillary conjunctivitis |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Detailed mechanism of action data are not available for this report. Based on known information, sodium citrate is a buffering agent and antacid. Its efficacy in acid-related upper gastrointestinal conditions is the basis for the original indications.

For papillary conjunctivitis, no plausible mechanistic link to acid buffering is evident. Papillary conjunctivitis is an allergic or mechanically induced inflammatory eye condition. The high score (0.9995) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, so it should not be taken as independent evidence of benefit.

Other high-ranking predictions are closer to the original indications and are noted for context:
- **Nasal cavity disease** and **acute laryngopharyngitis** sit close to the existing rhinitis, nasopharyngitis, pharyngitis and common cold labels. Their scores likely reflect that proximity, and neither has trial or literature support.
- **Stomach disease** (score 0.9989) is the only prediction with a plausible mechanism (gastric acid buffering). Its evidence level is L4, but the supporting literature is mostly preclinical oncology work or incidental mentions of sodium citrate, which offer only indirect support.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for papillary conjunctivitis. No ANZCTR entries were identified.

---

## Literature Evidence

Currently no related literature available for papillary conjunctivitis.

For context, the closest-supported prediction (stomach disease) returned publications that are largely indirect:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [25316860](https://pubmed.ncbi.nlm.nih.gov/25316860/) | 2014 | Community-based randomised trial | J Infect Dis | Tested whether a buffer solution improves the immune response to oral poliovirus vaccine in Bangladesh, based on the idea that stomach acid may neutralise vaccine viruses |
| [7086102](https://pubmed.ncbi.nlm.nih.gov/7086102/) | 1982 | Clinical study | J Clin Gastroenterol | Most patients with active duodenal ulcers did not develop ulcer-type pain after gastroduodenal acidification |
| [1777551](https://pubmed.ncbi.nlm.nih.gov/1777551/) | 1991 | Clinical/pharmacology study | Aliment Pharmacol Ther | Adding glucose and sodium citrate to azapropazone reduced gastric mucosal damage in rats, with a trend towards less blood loss in volunteers |
| [26708213](https://pubmed.ncbi.nlm.nih.gov/26708213/) | 2016 | Preclinical | Oncol Rep | 3-Bromopyruvate with sodium citrate targeted glycolysis and induced apoptosis in gastric cancer cells and slowed tumour growth in an animal model |
| [27163639](https://pubmed.ncbi.nlm.nih.gov/27163639/) | 2016 | Preclinical | Biochem Biophys Res Commun | The same combination induced apoptosis in a gastric cancer cell line |
| [29115645](https://pubmed.ncbi.nlm.nih.gov/29115645/) | 2018 | Animal xenograft/imaging | Oncol Rep | PET/CT imaging in a mouse model used to evaluate glycolysis-targeted therapy |

These papers do not demonstrate clinical efficacy of sodium citrate for the predicted indications.

---

<!-- review:begin au-lt-20261225-sodium_citrate-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Sodium Citrate as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT05018221](https://clinicaltrials.gov/study/NCT05018221) | Better Evidence and Translation for Calciphylaxis | Phase 3 | Recruiting | 350 | Concord Repatriation General Hospital · St George Hospital · Liverpool Hospital and 13 more site(s) | 2021-08-26 – 2029-12 |
| [NCT04395768](https://clinicaltrials.gov/study/NCT04395768) | International ALLIANCE Study of Therapies to Prevent Progression of COVID-19 | Phase 2 | Unknown | 200 | National Institute of Integrative Medicine | 2020-09-09 – 2021-12-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-sodium_citrate-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 457C | – | Sodium Citrate | – | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the table above are single-ingredient sodium citrate items, and their product name, dosage form and indication text are not available in the data compiled for this report; the table shows the current PBS Schedule status of each.

<!-- review:begin au-lic-20261201s-sodium_citrate-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Only one valid single-ingredient licence is on record, and the product name, dosage form and indication text are not available in the data compiled for this report." Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-sodium_citrate-1 -->

---

<!-- review:begin au-lf-20261225-sodium_citrate-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Sodium Citrate the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Ingredient(s) | Sodium Citrate | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-sodium_citrate-1 -->

## Safety Considerations

Label-based warnings and contraindications are not available. Please refer to the TGA-approved Product Information (PI) for safety information.

- **Knowledge-graph contraindication signals** (not label text): hypertension, pancreatitis, adrenal insufficiency (including Addison disease and congenital adrenal hyperplasia), benign prostatic hyperplasia, anuria, impaired renal function, rhabdomyolysis, hypercalcaemia, nephrocalcinosis, coronary artery disease, myocardial infarction, metabolic acidosis, angle-closure glaucoma and ocular hypertension. These should be verified against the PI.
- **Drug Interactions** (100 interactions recorded; main ones listed):
  - **Major:** aluminium hydroxide
  - **Moderate:** tetracyclines (doxycycline, minocycline, tetracycline), levofloxacin, aspirin, iron, rosuvastatin, acalabrutinib, ephedrine and pseudoephedrine
  - **Minor:** sulfonylureas (for example glipizide, glyburide, tolbutamide), lactulose and misoprostol

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for papillary conjunctivitis rests on a model score alone. There are no trials or publications, and no plausible mechanism links an acid buffer to this eye condition. The evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data for sodium citrate, to allow a proper mechanistic-link analysis
- The full ARTG record (product name, dosage form, approved indication) and the PI warnings and contraindications, which are currently a blocking gap for safety screening
- Route and formulation compatibility assessment, since an ocular indication would need a suitable topical ophthalmic product
- A systematic literature search for any direct evidence in papillary conjunctivitis
- If a repurposing direction is pursued, consideration of better-supported candidates such as stomach disease, which would still need clinical-level evidence

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | „Only one valid single-ingredient licence is on record, and the product name, dosage form a…“ → „The PBS items in the table above are single-ingredient sodium citrate items, and their pro…“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

