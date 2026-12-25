---
layout: default
title: Fluconazole
parent: Model Prediction Only (L5)
nav_order: 302
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Fluconazole: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). Approved use: Oral candidiasis, oesophageal candidiasis, vulvovaginal candidiasis…"
monitor_inn: "Fluconazole"
predicted_indications: ["punctate epithelial keratoconjunctivitis"]
---

# Fluconazole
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

## Fluconazole: From Candidiasis to Punctate Epithelial Keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Fluconazole is an azole antifungal originally used to treat candidiasis (oral, oesophageal, vulvovaginal and invasive forms) and cryptococcal meningitis.
The TxGNN model predicts it may be effective for **punctate epithelial keratoconjunctivitis**, but there are currently **no clinical trials** and **no publications** supporting this prediction. It rests on a model prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Oral candidiasis, oesophageal candidiasis, vulvovaginal candidiasis, candidaemia, disseminated candidiasis, cryptococcal meningitis (the approved indication text for the Australian listing was not available) |
| Predicted New Indication | Punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9924 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for fluconazole: "Fluconazole is a highly selective inhibitor of fungal cytochrome P450 dependent enzyme lanosterol 14-α-demethylase. This enzyme functions to convert lanosterol to ergosterol. The subsequent loss of normal sterols correlates with the accumulation of 14-α-methyl sterols in fungi and may be responsible for the fungistatic activity of fluconazole." ([DailyMed: Diflucan (fluconazole) prescribing information, Roerig](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f694c617-3383-416c-91b6-b94fda371204), label version 2026-04-02; accessed 2026-11-19.) Based on known information, fluconazole is a triazole antifungal. Its efficacy in candidiasis and cryptococcal infection is established, and it is generally understood to act by inhibiting fungal ergosterol synthesis.

Punctate epithelial keratoconjunctivitis is most often viral (commonly adenoviral) or inflammatory. A fungal cause would be needed for an antifungal mechanism to be relevant. The high TxGNN score (0.9924) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No supporting clinical or literature evidence was found. The link between fluconazole and this condition is therefore currently weak and unconfirmed.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin au-lt-20261225-fluconazole-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Fluconazole as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT05421858](https://clinicaltrials.gov/study/NCT05421858) | A Phase 3 Efficacy and Safety Study of Fosmanogepix for the Treatment of Adult Participants With Candidemia and/or Invasive Candidiasis. | Phase 3 | Recruiting | 450 | Westmead Hospital · Princess Alexandra Hospital · Peter MacCallum Cancer Center, State and 3 more site(s) | 2024-12-11 – 2028-01-30 |
| [NCT03667690](https://clinicaltrials.gov/study/NCT03667690) | Study of Rezafungin Compared to Caspofungin in Subjects With Candidemia and/or Invasive Candidiasis | Phase 3 | Completed | 199 | Westmead Public Hospital · Monash Health · Peter MacCallum Cancer Centre and 2 more site(s) | 2018-10-07 – 2021-10-07 |
| [NCT04551963](https://clinicaltrials.gov/study/NCT04551963) | Interaction Study of Zanubrutinib With Moderate and Strong CYP3A Inhibitors in Participants With B-Cell Malignancies | Phase 1 | Completed | 26 | Concord Repatriation General Hospital · John Flynn Private Hospital · Royal Adelaide Hospital and 4 more site(s) | 2020-11-15 – 2022-02-21 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-fluconazole-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1471K | Diflucan | Fluconazole | Capsule 50 mg | Valid |
| 1472L | Diflucan | Fluconazole | Capsule 100 mg | Valid |
| 1475P | Diflucan | Fluconazole | Capsule 200 mg | Valid |
| 5446P | Diflucan | Fluconazole | Powder for oral suspension 50 mg in 5 mL, 35 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The listed dosage forms are oral capsules (50 mg, 100 mg and 200 mg) and a powder for oral suspension. Whether an ophthalmic or topical route would be needed for the predicted indication has not been assessed.

<!-- review:begin au-lic-20261117-fluconazole-1 -->

> **Review correction (2026-11-17)**: Originally stated: "Oral capsule is the only dosage form listed." Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-fluconazole-1 -->

<!-- review:begin au-lf-20261225-fluconazole-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Fluconazole the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 50 mg | 1 |
| Form and strength | Capsule 100 mg | 1 |
| Form and strength | Capsule 200 mg | 1 |
| Form and strength | Powder for oral suspension 50 mg in 5 mL, 35 mL | 1 |
| Brand listed on the PBS | Diflucan | 4 |
| Ingredient(s) | Fluconazole | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-fluconazole-1 -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph (not label text):** long QT syndrome, familial long QT syndrome, kidney disease, liver disease, gallbladder disease and pyoureter. These should be verified against the TGA-approved Product Information.
- **Drug Interactions:** The interaction screen returned 100 potential interactions; 20 are shown in the data compiled for this report.
  - **Major:** chlorpropamide.
  - **Moderate:** proton pump inhibitors (omeprazole, rabeprazole, dexlansoprazole), famotidine, corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide), aprepitant, loperamide, saxagliptin, and several laxatives and bowel preparations (bisacodyl, picosulfuric acid, polyethylene glycol).
  - **Minor:** amphotericin B and clarithromycin.

Please refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a score from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence. There are no clinical trials or publications, and no plausible mechanism links an antifungal to what is usually a viral or inflammatory eye condition.

**To proceed, the following is needed:**
- Evidence of a fungal or otherwise azole-responsive aetiology in punctate epithelial keratoconjunctivitis
- Preclinical or clinical studies of fluconazole in this condition
- Detailed mechanism of action data
- Assessment of route and formulation suitability, since only oral forms (capsules and a powder for oral suspension) are listed in Australia
- Safety information from the TGA-approved Product Information, including the knowledge-graph flags for QT prolongation and kidney and liver disease

<!-- review:begin au-lic-20261124b-fluconazole-1 -->

> **Review correction (2026-11-24)**: Originally stated: "since only an oral capsule is listed in Australia" Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-fluconazole-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-17 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Diflucan (fluconazole) prescribing information, Roerig](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f694c617-3383-416c-91b6-b94fda371204) |
| 2026-11-24 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

