---
layout: default
title: Palbociclib
parent: Model Prediction Only (L5)
nav_order: 542
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Palbociclib: predicted new indication Hyperthyroidism (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Palbociclib"
predicted_indications: ["hyperthyroidism", "rheumatoid arthritis", "thrombotic disease", "resistance to thyroid hormone due to a mutation in thyroid hormone receptor beta"]
---

# Palbociclib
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

## Palbociclib: From Breast Cancer (Original Indication Not Recorded) to Hyperthyroidism
{: .text-alpha }

**Note on selection:** The prompt specifies using the first predicted indication (rank 1, hyperthyroidism). It has no supporting evidence, so this report also summarises the better-supported candidates (rheumatoid arthritis and myeloid leukaemia) where they inform the decision.

## One-Sentence Summary

Palbociclib is a CDK4/6 inhibitor marketed in Australia as Ibrance (tablet), and the data compiled for this report do not record its approved indication text.
The TxGNN model's top-ranked prediction is **hyperthyroidism** (score 0.9944), but there are **0 clinical trials** and **0 publications** supporting it.
Among lower-ranked predictions, **myeloid leukaemia** (4 early-phase trials, 20 publications) and **rheumatoid arthritis** (preclinical data, 1 case report, 1 cohort study) have more support.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (the ARTG indication text is blank) |
| Predicted New Indication | Hyperthyroidism |
| TxGNN Prediction Score | 0.9944 |
| Evidence Level | L5 (model prediction only) |
| Australia Market Status | Listed on the PBS Schedule (3 of 3 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 3 (valid: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for palbociclib: "Palbociclib is an inhibitor of cyclin-dependent kinases (CDK) 4 and 6. Cyclin D1 and CDK4/6 are downstream of signaling pathways which lead to cellular proliferation. In vitro, palbociclib reduced cellular proliferation of estrogen receptor (ER)-positive breast cancer cell lines by blocking progression of the cell from G1 into S phase of the cell cycle." ([DailyMed: Ibrance (palbociclib) prescribing information, U.S. Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=89a142d5-7e61-48bf-9e77-e2cd124c4792), label version 2026-07-06; accessed 2026-11-19.) Palbociclib is a selective CDK4/6 inhibitor, a class used in hormone receptor-positive, HER2-negative breast cancer. Blocking CDK4/6 arrests the cell cycle at the G1-to-S transition.

For hyperthyroidism, **no mechanistic link has been identified**. No trials or publications support CDK4/6 inhibition in thyroid overactivity. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should not be treated as evidence of benefit.

By contrast, two other predictions have a plausible rationale:
- **Myeloid leukaemia (rank 6):** CDK6 is a key dependency in AML, particularly MLL- and NUP98-rearranged disease. Preclinical work shows synergy with venetoclax/azacitidine, menin inhibitors and LSD1 inhibition.
- **Rheumatoid arthritis (rank 2):** CDK6 drives synovial fibroblast hyperplasia in mouse arthritis models, and one case report describes RA improvement in a breast cancer patient on palbociclib.

## Clinical Trial Evidence

Currently no related clinical trials registered for hyperthyroidism.

For reference, trials registered for the better-supported prediction, myeloid leukaemia:

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02310243](https://clinicaltrials.gov/study/NCT02310243) | Phase 1/2 | Unknown | 50 | Palbociclib monotherapy in MLL-rearranged acute leukaemias; no results provided |
| [NCT03132454](https://clinicaltrials.gov/study/NCT03132454) | Phase 1 | Active, not recruiting | 32 | Palbociclib alone and with sorafenib, decitabine or dexamethasone in relapsed/refractory leukaemia |
| [NCT05627232](https://clinicaltrials.gov/study/NCT05627232) | Phase 1 | Recruiting | 24 | Palbociclib pre-treatment then CPX-351 in relapsed/refractory AML |
| [NCT03878524](https://clinicaltrials.gov/study/NCT03878524) | Phase 1 | Terminated | 2 | Precision-oncology platform trial; minimal informative value |

## Literature Evidence

Currently no related literature available for hyperthyroidism.

For reference, selected publications for the better-supported predictions:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33587021](https://pubmed.ncbi.nlm.nih.gov/33587021/) | 2021 | Case report | Mod Rheumatol Case Rep | RA improved in a breast cancer patient treated with palbociclib |
| [40504547](https://pubmed.ncbi.nlm.nih.gov/40504547/) | 2025 | Cohort | Oncologist | Immune-mediated diseases in breast cancer patients on CDK4/6 inhibitors plus endocrine therapy |
| [39940918](https://pubmed.ncbi.nlm.nih.gov/39940918/) | 2025 | Preclinical | Int J Mol Sci | CDK6-dependent synovial hyperplasia in arthritic mice |
| [36076608](https://pubmed.ncbi.nlm.nih.gov/36076608/) | 2022 | Preclinical | Biomed Pharmacother | Palbociclib enhances venetoclax plus azacitidine activity in AML |
| [38890447](https://pubmed.ncbi.nlm.nih.gov/38890447/) | 2024 | Preclinical | Leukemia | Menin plus kinase inhibitors effective in NUP98-rearranged leukaemia |
| [38430306](https://pubmed.ncbi.nlm.nih.gov/38430306/) | 2024 | Case report | Cancer Chemother Pharmacol | Palbociclib with venetoclax and azacitidine in refractory therapy-related AML |

<!-- review:begin au-lt-20261225-palbociclib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Palbociclib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02679755](https://clinicaltrials.gov/study/NCT02679755) | Palbociclib In Combination With Letrozole As Treatment Of Post-Menopausal Women With HR+, HER2- Advanced Breast Cancer | Phase 4 | Completed | 252 | Benjamin Carl Forster · Dr. Alexander Maxwell Menzies · HPS Pharmacies - North Sydney and 19 more site(s) | 2016-03-09 – 2019-07-25 |
| [NCT02513394](https://clinicaltrials.gov/study/NCT02513394) | PALbociclib CoLlaborative Adjuvant Study | Phase 3 | Active Not Recruiting | 5796 | Southern Highlands Cancer Centre · Coffs Harbour Health Campus - MNCCI · The Breast & Endocrine Centre and 17 more site(s) | 2015-08 – 2028-12 |
| [NCT01864746](https://clinicaltrials.gov/study/NCT01864746) | A Study of Palbociclib in Addition to Standard Endocrine Treatment in Hormone Receptor Positive Her2 Normal Patients With Residual Disease After Neoad… | Phase 3 | Completed | 1250 | Contact: Australia and New Zealand Breast Cancer Trials Group | 2013-10-30 – 2020-12-21 |
| [NCT07492641](https://clinicaltrials.gov/study/NCT07492641) | BGB-43395 Plus Letrozole Versus CDK4/6i Plus Letrozole for Patients With Advanced or Metastatic HR+/HER2- Breast Cancer Who Have Not Received Prior Tr… | Phase 3 | Recruiting | 1200 | Blacktown Cancer and Haematology Centre · Liverpool Hospital · Wollongong Hospital and 5 more site(s) | 2026-05-22 – 2035-01 |
| [NCT06757634](https://clinicaltrials.gov/study/NCT06757634) | Phase 3 Study of Gedatolisib as First-Line Treatment for Patients With HR-Positive, HER2-Negative Advanced Breast Cancer (VIKTORIA-2) | Phase 3 | Recruiting | 1180 | Sunshine Coast University Private Hospital-Coastal Cancer Care · Austin Health · GenesisCare - St Andrews and 5 more site(s) | 2025-07-24 – 2033-07-30 |
| [NCT04478266](https://clinicaltrials.gov/study/NCT04478266) | Amcenestrant (SAR439859) Plus Palbociclib as First Line Therapy for Patients With ER (+) HER2(-) Advanced Breast Cancer | Phase 3 | Terminated | 1068 | Investigational Site Number :0360004 · Investigational Site Number :0360005 · Investigational Site Number :0360003 and 2 more site(s) | 2020-10-14 – 2023-05-26 |
| [NCT06065748](https://clinicaltrials.gov/study/NCT06065748) | A Study to Evaluate Efficacy and Safety of Giredestrant Compared With Fulvestrant (Plus a CDK4/6 Inhibitor), in Participants With ER-Positive, HER2-Ne… | Phase 3 | Active Not Recruiting | 1050 | Northern Beaches Hospital · Nepean Hospital · Mater Hospital and 5 more site(s) | 2023-12-11 – 2029-02-12 |
| [NCT06760637](https://clinicaltrials.gov/study/NCT06760637) | Study of PF-07220060 With Letrozole in Adults With HR-positive HER2-negative Breast Cancer Who Have Not Received Anticancer Treatment for Advanced/Met… | Phase 3 | Active Not Recruiting | 1037 | Townsville University Hospital · Princess Alexandra Hospital · Rosebud Hospital and 3 more site(s) | 2025-01-06 – 2037-12-29 |
| [NCT04546009](https://clinicaltrials.gov/study/NCT04546009) | A Study Evaluating the Efficacy and Safety of Giredestrant Combined With Palbociclib Compared With Letrozole Combined With Palbociclib in Participants… | Phase 3 | Active Not Recruiting | 992 | Calvary Mater Newcastle · Mater Hospital Brisbane · Princess Alexandra Hospital and 3 more site(s) | 2020-10-09 – 2028-07-28 |
| [NCT04862663](https://clinicaltrials.gov/study/NCT04862663) | Capivasertib + CDK4/6i + Fulvestrant for Advanced/Metastatic HR+/HER2- Breast Cancer (CAPItello-292) | Phase 3 | Active Not Recruiting | 893 | Research Site | 2021-05-10 – 2029-08-14 |
| [NCT07174336](https://clinicaltrials.gov/study/NCT07174336) | A Study of Tersolisib (LY4064809/STX-478) With Other Anti-Cancer Treatments in Participants With Advanced Breast Cancer With a Genetic Change (PIK3CA) | Phase 3 | Recruiting | 800 | Ballarat Health Services · The Prince Charles Hospital · St Vincent's Hospital and 7 more site(s) | 2025-12-22 – 2033-05 |
| [NCT06380751](https://clinicaltrials.gov/study/NCT06380751) | Saruparib (AZD5305) Plus Camizestrant or Plus Endocrine Therapy, Compared With CDK4/6 Inhibitor Plus Endocrine Therapy or Plus Camizestrant in HR-Posi… | Phase 3 | Recruiting | 788 | Research Site | 2024-08-01 – 2031-12-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 43 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-palbociclib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 12818P | Ibrance | Palbociclib | Tablet 75 mg | Valid |
| 12819Q | Ibrance | Palbociclib | Tablet 100 mg | Valid |
| 12822W | Ibrance | Palbociclib | Tablet 125 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-palbociclib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Palbociclib the data hold 3 PBS item(s): 3 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 75 mg | 1 |
| Form and strength | Tablet 100 mg | 1 |
| Form and strength | Tablet 125 mg | 1 |
| Brand listed on the PBS | Ibrance | 3 |
| Ingredient(s) | Palbociclib | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 3 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-palbociclib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (CDK4/6 inhibitor) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions; neutropenia and bone marrow suppression are recognised effects of the class |
| Emetogenicity Classification | Please refer to the PI |
| Monitoring Items | Full blood count; please refer to the PI for further monitoring |
| Handling Protection | Please refer to the PI |

## Safety Considerations

- **Drug Interactions:** 100 interactions were identified (DDInter). Examples include:
  - **Major:** clarithromycin, cobicistat, deferiprone, samarium (153Sm) lexidronam
  - **Moderate:** aprepitant, dexamethasone, cimetidine, simvastatin, saxagliptin, cilostazol, among others
  - **Minor:** prucalopride
- **Class safety signals:** Pharmacovigilance analyses report thromboembolic events, interstitial lung disease and pulmonary toxicity with CDK4/6 inhibitors.

No warnings or contraindications were available from the label data. Please refer to the TGA-approved Product Information (PI) for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction, hyperthyroidism, rests on a model score alone, with no trials, no literature and no mechanistic link. Label-based safety data were also unavailable. Myeloid leukaemia (L3) and rheumatoid arthritis (L4) are more credible research questions than the top-ranked hyperthyroidism prediction.

**To proceed, the following is needed:**
- Retrieve the TGA Product Information (approved indication, warnings, contraindications)
- Obtain detailed mechanism-of-action data
- For hyperthyroidism: any mechanistic or experimental evidence before further consideration
- Consider re-prioritising the evaluation toward myeloid leukaemia (await results from the Phase 1/2 trials) and rheumatoid arthritis (needs prospective clinical data)
- Check Australian trial registrations (ANZCTR) for relevant studies

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ibrance (palbociclib) prescribing information, U.S. Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=89a142d5-7e61-48bf-9e77-e2cd124c4792) |
| 2026-12-25 | PBS listing facts for Australia (counted over 3 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

