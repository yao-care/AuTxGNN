---
layout: default
title: Natalizumab
parent: Model Prediction Only (L5)
nav_order: 496
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
monitor_inn: "Natalizumab"
predicted_indications: ["bronchitis", "parapsoriasis", "psoriasis", "severe nonproliferative diabetic retinopathy", "acute lichenoid pityriasis"]
description: "Natalizumab: predicted new indication Bronchitis (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Natalizumab
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Natalizumab: Bronchitis
{: .text-alpha }

## One-Sentence Summary

Natalizumab is an alpha-4 integrin–blocking monoclonal antibody originally used for multiple sclerosis and Crohn's disease (inflammatory bowel disease).
The TxGNN model predicts it may be effective for **bronchitis**, but there are **0 clinical trials** and **0 publications** supporting this prediction.
The score is a computational prediction only, so the recommendation is to **hold**.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Bronchitis |
| TxGNN Prediction Score | 0.9946 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for natalizumab: "Natalizumab binds to the α4-subunit of α4β1 and α4β7 integrins expressed on the surface of all leukocytes except neutrophils, and inhibits the α4-mediated adhesion of leukocytes to their counter-receptor(s). The receptors for the α4 family of integrins include vascular cell adhesion molecule-1 (VCAM-1), which is expressed on activated vascular endothelium, and mucosal addressin cell adhesion molecule-1 (MAdCAM-1) present on vascular endothelial cells of the gastrointestinal tract." ([DailyMed: Tysabri (natalizumab) prescribing information, Biogen Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c5fdde91-1989-4dd2-9129-4f3323ea2962), label version 2026-10-09; accessed 2026-11-19.) Based on known pharmacology, natalizumab blocks alpha-4 integrin, which inhibits leukocyte adhesion and migration into inflamed tissue. This is the basis of its use in multiple sclerosis and Crohn's disease.

Bronchitis involves airway inflammation, so there is a theoretical link through reduced leukocyte trafficking. However, no trials or publications support this use. The high TxGNN score reflects a model-based association, not clinical proof.

There is also a counter-concern. Natalizumab causes immunosuppression, and respiratory infections are a recognised concern, so it could plausibly worsen rather than help infective bronchitis.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for bronchitis.

For context, the other top-ranked predictions were also reviewed. The literature for them mostly describes natalizumab causing skin conditions (such as psoriasis, pustular psoriasis and cutaneous drug reactions) rather than treating them. One observational report (PMID 33589543, 2021) described improvement of comorbid psoriasis in 18 patients with MS on natalizumab, but this is a small observational series, and conflicting case reports exist.

---

<!-- review:begin au-lt-20261225-natalizumab-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Natalizumab as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02342704](https://clinicaltrials.gov/study/NCT02342704) | Impact of Natalizumab Versus Fingolimod in Relapsing-Remitting Multiple Sclerosis (RRMS) Participants | Phase 4 | Terminated | 111 | Research Site | 2014-11-30 – 2016-05-18 |
| [NCT00297232](https://clinicaltrials.gov/study/NCT00297232) | Natalizumab (Tysabri) Re-Initiation of Dosing | Phase 3 | Terminated | 1094 | Research Site | 2006-03 – 2014-04 |
| [NCT03689972](https://clinicaltrials.gov/study/NCT03689972) | A Study to Evaluate Efficacy, Safety, and Tolerability of EID of Natalizumab (BG00002) in Participants With RRMS Switching From Treatment With Nataliz… | Phase 3 | Completed | 585 | Royal North Shore Hospital · Brain and Mind Centre · Lyell McEwin Hospital and 3 more site(s) | 2018-11-27 – 2023-07-24 |
| [NCT01058005](https://clinicaltrials.gov/study/NCT01058005) | Study Evaluating Rebif, Copaxone, and Tysabri for Active Multiple Sclerosis | Phase 3 | Terminated | 84 | Research Site | 2010-03 – 2012-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-natalizumab-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 9505G | Tysabri | Natalizumab | Solution concentrate for I.V. infusion 300 mg in 15 mL | Valid |
| 9624M | Tysabri | Natalizumab | Solution concentrate for I.V. infusion 300 mg in 15 mL | Valid |
| 13820J | Tysabri | Natalizumab | Injection 150 mg in 1 mL single dose pre-filled syringe | Valid |
| 13825P | Tysabri | Natalizumab | Injection 150 mg in 1 mL single dose pre-filled syringe | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-natalizumab-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Natalizumab the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Injection 150 mg in 1 mL single dose pre-filled syringe | 2 |
| Form and strength | Solution concentrate for I.V. infusion 300 mg in 15 mL | 2 |
| Brand listed on the PBS | Tysabri | 4 |
| Ingredient(s) | Natalizumab | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-natalizumab-1 -->

## Safety Considerations

- **Contraindication (knowledge graph, not label text)**: Progressive multifocal leukoencephalopathy (PML).
- **Drug Interactions**: 100 interactions were identified. The main Major-level interactions include:
  - Corticosteroids: hydrocortisone, prednisolone, prednisone, dexamethasone, betamethasone, budesonide, triamcinolone
  - Mercaptopurine, levamisole and trimetrexate
  - Radiopharmaceuticals and related agents: iobenguane (I-131), ibritumomab tiuxetan and tositumomab
- Moderate: naltrexone. Minor: zinc salts.
- The published literature highlights PML (a rare, often fatal JC virus brain infection) as a key risk of natalizumab, along with hypersensitivity reactions and cutaneous adverse events.

Please refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The bronchitis prediction rests only on a model score, with no trials, no literature, and a plausible safety concern (infection risk under immunosuppression). The evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data and a mechanistic case for airway inflammation
- Preclinical or early clinical evidence in bronchitis or related airway disease
- Review of the PI warnings and contraindications, with a risk assessment of PML and respiratory infection
- An assessment of whether an alternative indication is better supported (for example, the psoriasis signal is mixed and carries a paradoxical-reaction risk, so it is also not recommended at this stage)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Tysabri (natalizumab) prescribing information, Biogen Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c5fdde91-1989-4dd2-9129-4f3323ea2962) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

