---
layout: default
title: Flucloxacillin
parent: Model Prediction Only (L5)
nav_order: 301
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Flucloxacillin: predicted new indication Conjunctivitis (evidence level L5). Approved use: Not available in the data compiled for this report (flucloxacillin is…"
monitor_inn: "Flucloxacillin"
predicted_indications: ["conjunctivitis", "rheumatoid arthritis", "leprosy", "Prinzmetal angina", "conjunctivitis (disease)", "brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "thrombotic disease", "antithrombin deficiency type 2", "factor 5 excess with spontaneous thrombosis"]
---

# Flucloxacillin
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

## Flucloxacillin: From Staphylococcal Infections to Conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Flucloxacillin is an anti-staphylococcal penicillin antibiotic, marketed in Australia as an oral capsule. The TxGNN model predicts it may be effective for **conjunctivitis**, but there are **no registered clinical trials** and only **1 publication** (a gonococcal dacryoadenitis case report, which is not direct evidence). The prediction is currently model-driven only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (flucloxacillin is generally used for infections caused by susceptible staphylococci) |
| Predicted New Indication | Conjunctivitis |
| TxGNN Prediction Score | 0.9984 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (9 of 9 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 9 (valid: 9) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Based on known information, flucloxacillin is a penicillinase-resistant beta-lactam antibiotic with activity against susceptible *Staphylococcus aureus*. Bacterial conjunctivitis is sometimes caused by staphylococci, so antibacterial activity against such infections is plausible.

However, the link is weak. The only retrieved publication concerns gonococcal dacryoadenitis, caused by *Neisseria gonorrhoeae*, which is not typically flucloxacillin-susceptible. Flucloxacillin is also not a standard topical ocular agent, and the marketed products are oral capsules and powders for oral liquid. The high model score should be viewed as a hypothesis rather than confirmation.

<!-- review:begin au-lic-20261124b-flucloxacillin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "and the marketed product is an oral capsule." Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-flucloxacillin-1 -->

Other predictions in the list (for example rheumatoid arthritis, leprosy, Prinzmetal angina and several rare genetic syndromes) have no plausible mechanistic link and are likely TxGNN model (deep learning) artefacts. They are not pursued in this report.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [41884366](https://pubmed.ncbi.nlm.nih.gov/41884366/) | 2026 | Case report | Case Reports in Ophthalmology | Gonococcal dacryoadenitis (lacrimal gland involvement) in the context of hyperacute bacterial conjunctivitis; not direct evidence for flucloxacillin in conjunctivitis |

<!-- review:begin au-lt-20261225-flucloxacillin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Flucloxacillin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT04538053](https://clinicaltrials.gov/study/NCT04538053) | BonE and Joint Infections - Simplifying Treatment in Children Trial | Phase 4 | Recruiting | 214 | Nepean Hospital · John Hunter Children's Hospital · Sydney Children's Hospital Network and 6 more site(s) | 2021-06-01 – 2028-02 |
| [NCT03632642](https://clinicaltrials.gov/study/NCT03632642) | Penicillin Against Flucloxacillin Treatment Evaluation | Phase 4 | Withdrawn | 0 | Brisbane Private Hospital | 2019-07-01 – 2020-07 |
| [NCT02334124](https://clinicaltrials.gov/study/NCT02334124) | Comparing the Intravenous Treatment of Skin Infections in Children, Home Versus Hospital | N/A | Completed | 190 | The Royal Children's Hospital Melbourne | 2015-01 – 2022-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-flucloxacillin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1526H | Flopen Viatris | Flucloxacillin | Capsule 250 mg (as sodium monohydrate) | Valid |
| 1527J | Flopen Viatris | Flucloxacillin | Capsule 500 mg (as sodium monohydrate) | Valid |
| 5090X | Flopen Viatris | Flucloxacillin | Capsule 250 mg (as sodium monohydrate) | Valid |
| 5091Y | Flopen Viatris | Flucloxacillin | Capsule 500 mg (as sodium monohydrate) | Valid |
| 5257Q | Flucil | Flucloxacillin | Powder for oral liquid 125 mg (as sodium monohydrate) per 5 mL, 100 mL | Valid |
| 5258R | Flucil | Flucloxacillin | Powder for oral liquid 250 mg (as sodium monohydrate) per 5 mL, 100 mL | Valid |
| 9149M | Flucil | Flucloxacillin | Powder for oral liquid 125 mg (as sodium monohydrate) per 5 mL, 100 mL | Valid |
| 9150N | Flucil | Flucloxacillin | Powder for oral liquid 250 mg (as sodium monohydrate) per 5 mL, 100 mL | Valid |
| 10788T | Flopen Viatris | Flucloxacillin | Capsule 500 mg (as sodium monohydrate) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-flucloxacillin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Flucloxacillin the data hold 9 PBS item(s): 9 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 500 mg (as sodium monohydrate) | 3 |
| Form and strength | Capsule 250 mg (as sodium monohydrate) | 2 |
| Form and strength | Powder for oral liquid 125 mg (as sodium monohydrate) per 5 mL, 100 mL | 2 |
| Form and strength | Powder for oral liquid 250 mg (as sodium monohydrate) per 5 mL, 100 mL | 2 |
| Brand listed on the PBS | Flopen Viatris | 5 |
| Brand listed on the PBS | Flucil | 4 |
| Ingredient(s) | Flucloxacillin | 9 |

Source: PBS Schedule items as held in the data used for this report; counted over 9 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-flucloxacillin-1 -->

## Safety Considerations

Please refer to the TGA-approved Product Information (PI) for safety information.

Related signals appeared in the retrieved literature, although these are case-level reports for other predicted conditions: agranulocytosis with long-term use, liver enzyme elevation, and a fatal case of Stevens-Johnson syndrome/toxic epidermal necrolysis possibly linked to flucloxacillin or doxycycline. No drug interaction records were found.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. There are no clinical trials, and the single publication is an unrelated gonococcal case report. Flucloxacillin is an oral agent not used topically for the eye, and the safety and indication data are incomplete.

**To proceed, the following is needed:**
- The approved indication text and safety information from the TGA Product Information
- Mechanism of action data (for example from DrugBank)
- Microbiological evidence of flucloxacillin susceptibility in the pathogens that cause conjunctivitis
- Clinical studies, or a review of whether a suitable ocular formulation and route are feasible
- Route compatibility assessment (oral capsule versus ocular delivery)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 9 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

