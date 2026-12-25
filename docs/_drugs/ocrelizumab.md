---
layout: default
title: Ocrelizumab
parent: Model Prediction Only (L5)
nav_order: 517
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
monitor_inn: "Ocrelizumab"
predicted_indications: ["HER2 positive breast carcinoma", "progesterone-receptor positive breast cancer", "normal breast-like subtype of breast carcinoma", "breast tumor luminal A or B", "progesterone-receptor negative breast cancer"]
description: "Ocrelizumab: predicted new indication HER2 positive breast carcinoma (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Ocrelizumab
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

## Ocrelizumab: HER2 positive breast carcinoma
{: .text-alpha }

## One-Sentence Summary

Ocrelizumab is an anti-CD20 monoclonal antibody originally used to treat progressive multiple sclerosis.
The TxGNN model predicts it may be effective for **HER2-positive breast carcinoma**,
but there are currently **0 registered clinical trials** and **0 publications** directly supporting this indication. This is a model prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | HER2 positive breast carcinoma |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for ocrelizumab: "The precise mechanism by which ocrelizumab exerts its therapeutic effects in multiple sclerosis is unknown, but is presumed to involve binding to CD20, a cell surface antigen present on pre-B and mature B lymphocytes. Following cell surface binding to B lymphocytes, ocrelizumab results in antibody-dependent cellular cytolysis and complement-mediated lysis." ([DailyMed: Ocrevus (ocrelizumab) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9da42362-3bb5-4b83-b4bb-b59fd4e55f0d), label version 2026-05-14; accessed 2026-11-19.) Ocrelizumab is known to be a humanised anti-CD20 monoclonal antibody that selectively depletes CD20-expressing B cells. Its efficacy in multiple sclerosis is well established.

No mechanistic link between CD20-directed B-cell depletion and HER2 positive breast carcinoma is supported by the data compiled. The high score (0.9989) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Other breast cancer subtypes (progesterone-receptor positive and negative, luminal A or B, normal breast-like) received near-identical scores. This suggests a shared model signal across the breast cancer group rather than disease-specific evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered for this indication.

## Literature Evidence

Currently no related literature available for HER2-positive breast carcinoma.

For context, 18 records were retrieved for the related prediction "breast tumour luminal A or B". The ten listed all concern multiple sclerosis or other autoimmune and B-cell topics, and none addresses breast cancer. Examples are the pivotal ocrelizumab trials in primary progressive MS (PMID 28002688) and relapsing MS (PMID 28002679). This match appears to be an artefact of drug-name retrieval and should not be read as support for any oncology indication.

<!-- review:begin au-lt-20261225-ocrelizumab-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ocrelizumab as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT05269004](https://clinicaltrials.gov/study/NCT05269004) | A Rollover Study to Evaluate the Long-Term Safety and Efficacy of Ocrelizumab In Patients With Multiple Sclerosis | Phase 3 | Active Not Recruiting | 1300 | Royal North Shore Hospital · St Vincent's Hospital Melbourne | 2022-05-03 – 2027-12-31 |
| [NCT03085810](https://clinicaltrials.gov/study/NCT03085810) | Study to Evaluate the Effectiveness and Safety of Ocrelizumab in Participants With Early Stage Relapsing Remitting Multiple Sclerosis (RRMS) | Phase 3 | Terminated | 1225 | Brain and Mind Centre · Liverpool Hospital · John Hunter Hospital and 6 more site(s) | 2017-03-24 – 2023-04-27 |
| [NCT04035005](https://clinicaltrials.gov/study/NCT04035005) | A Study to Evaluate the Efficacy and Safety of Ocrelizumab in Adults With Primary Progressive Multiple Sclerosis | Phase 3 | Active Not Recruiting | 1013 | Brain and Mind Research Institute · Austin Hospital · Royal Melbourne Hospital | 2019-08-12 – 2028-04-15 |
| [NCT04544449](https://clinicaltrials.gov/study/NCT04544449) | A Study to Evaluate the Efficacy and Safety of Fenebrutinib Compared With Ocrelizumab in Adult Participants With Primary Progressive Multiple Sclerosi… | Phase 3 | Active Not Recruiting | 985 | Brain and Mind Research Institute · Liverpool Hospital · John Hunter Hospital and 4 more site(s) | 2020-10-26 – 2027-07-21 |
| [NCT04544436](https://clinicaltrials.gov/study/NCT04544436) | A Study to Evaluate the Efficacy, Safety and Pharmacokinetics (PK) of a Higher Dose of Ocrelizumab in Adults With Relapsing Multiple Sclerosis (RMS) | Phase 3 | Active Not Recruiting | 864 | Austin Hospital | 2020-11-26 – 2027-04-01 |
| [NCT00476996](https://clinicaltrials.gov/study/NCT00476996) | A Study of Ocrelizumab Compared to Placebo in Patients With Active Rheumatoid Arthritis Who Don't Have a Response to Anti-TNF-α Therapy (SCRIPT) | Phase 3 | Terminated | 836 | Sunshine Coast Rheumatology Research Unit · Princess Alexandra Hospital; Rheumatology · Royal Perth Hospital; Rheumatology | 2007-05-15 – 2018-05-14 |
| [NCT01247324](https://clinicaltrials.gov/study/NCT01247324) | A Study of Ocrelizumab in Comparison With Interferon Beta-1a (Rebif) in Participants With Relapsing Multiple Sclerosis | Phase 3 | Completed | 821 | Royal North Shore Hospital; Department of Neurology | 2011-08-31 – 2022-12-31 |
| [NCT01194570](https://clinicaltrials.gov/study/NCT01194570) | A Study of Ocrelizumab in Participants With Primary Progressive Multiple Sclerosis | Phase 3 | Completed | 735 | Royal Hobart Hospital · St Vincent's Hospital Melbourne; Clinical Neuroscience and Neurological Research | 2011-03-02 – 2022-12-31 |
| [NCT02861014](https://clinicaltrials.gov/study/NCT02861014) | A Study of Ocrelizumab in Participants With Relapsing Remitting Multiple Sclerosis (RRMS) Who Have Had a Suboptimal Response to an Adequate Course of… | Phase 3 | Completed | 681 | St George Hospital | 2016-09-09 – 2020-12-15 |
| [NCT06846281](https://clinicaltrials.gov/study/NCT06846281) | Efficacy and Safety of Remibrutinib After Switching From Ocrelizumab in Participants Living With Relapsing Multiple Sclerosis. | Phase 3 | Recruiting | 400 | Novartis Investigative Site | 2025-06-23 – 2031-06-25 |
| [NCT05123703](https://clinicaltrials.gov/study/NCT05123703) | A Study to Evaluate Safety and Efficacy of Ocrelizumab in Comparison With Fingolimod in Children and Adolescents With Relapsing-remitting Multiple Scl… | Phase 3 | Active Not Recruiting | 188 | Royal Children's Hospital Melbourne - PIN | 2022-05-19 – 2029-09-17 |
| [NCT07282574](https://clinicaltrials.gov/study/NCT07282574) | A Study to Evaluate the Safety, Pharmacokinetics, Pharmacodynamics, and Efficacy of RO7268489 as Add-on Therapy to Ocrelizumab, in Participants With P… | Phase 2 | Recruiting | 360 | Brain and Mind Centre · Southern Neurology · John Hunter Hospital and 2 more site(s) | 2026-03-10 – 2030-05-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 14 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-ocrelizumab-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11237K | Ocrevus | Ocrelizumab | Solution concentrate for I.V. infusion 300 mg in 10 mL | Valid |
| 11242Q | Ocrevus | Ocrelizumab | Solution concentrate for I.V. infusion 300 mg in 10 mL | Valid |
| 15113K | Ocrevus SC | Ocrelizumab | Solution for subcutaneous injection 920 mg in 23 mL | Valid |
| 15120T | Ocrevus SC | Ocrelizumab | Solution for subcutaneous injection 920 mg in 23 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-ocrelizumab-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Ocrelizumab the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Solution concentrate for I.V. infusion 300 mg in 10 mL | 2 |
| Form and strength | Solution for subcutaneous injection 920 mg in 23 mL | 2 |
| Brand listed on the PBS | Ocrevus | 2 |
| Brand listed on the PBS | Ocrevus SC | 2 |
| Ingredient(s) | Ocrelizumab | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-ocrelizumab-1 -->

## Safety Considerations

- **Drug Interactions**: Interaction screening returned 100 entries. The main ones shown are:
  - **Moderate**: corticosteroids (hydrocortisone, prednisolone, prednisone, dexamethasone, betamethasone, budesonide, triamcinolone), radiopharmaceuticals (iobenguane I-131, ibritumomab tiuxetan, tositumomab, samarium-153 lexidronam), and albendazole, pentamidine and levamisole.
  - **Minor**: zinc salts (sulfate, acetate, gluconate, chloride).

For warnings and contraindications, please refer to the TGA-approved Product Information (PI).

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests entirely on the TxGNN model score. There are no clinical trials, no relevant literature, and no supported mechanistic link between CD20 B-cell depletion and HER2-positive breast carcinoma. Established HER2-directed therapies already exist for this disease.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) and a defined biological hypothesis linking CD20 or B cells to HER2-positive breast cancer
- Preclinical or translational evidence, then registered clinical studies
- The TGA-approved PI (warnings, contraindications, approved indications) to complete safety screening
- Review of the immunosuppression and infection risks in a cancer population, including interactions with chemotherapy and corticosteroids

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ocrevus (ocrelizumab) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9da42362-3bb5-4b83-b4bb-b59fd4e55f0d) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

