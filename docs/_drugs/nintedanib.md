---
layout: default
title: Nintedanib
parent: Model Prediction Only (L5)
nav_order: 503
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
monitor_inn: "Nintedanib"
predicted_indications: ["dermatofibrosarcoma protuberans", "liposarcoma", "ovarian myxoid liposarcoma"]
description: "Nintedanib: predicted new indication Dermatofibrosarcoma protuberans (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Nintedanib
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Nintedanib: Dermatofibrosarcoma protuberans
{: .text-alpha }

## One-Sentence Summary

Nintedanib is an oral triple angiokinase inhibitor, originally used for idiopathic pulmonary fibrosis and non-small cell lung cancer.
The TxGNN model predicts it may be effective for **dermatofibrosarcoma protuberans (DFSP)**,
but currently there are **no registered clinical trials** and only **1 indirect review publication** supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Dermatofibrosarcoma protuberans |
| TxGNN Prediction Score | 0.9915 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for nintedanib: "Nintedanib is a small molecule that inhibits multiple receptor tyrosine kinases (RTKs) and non-receptor tyrosine kinases (nRTKs). Nintedanib inhibits the following RTKs: platelet-derived growth factor receptor (PDGFR) α and β, fibroblast growth factor receptor (FGFR) 1-3, vascular endothelial growth factor receptor (VEGFR) 1-3, colony stimulating factor 1 receptor (CSF1R), and Fms-like tyrosine kinase-3 (FLT-3)." ([DailyMed: Nintedanib Capsules, 100 Mg And 150 Mg (nintedanib) prescribing information, EXELAN PHARMACEUTICALS INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=60d8104e-cb6c-4f4f-8159-95ed57346ffa), label version 2026-04-21; accessed 2026-11-19.) Based on known pharmacology, nintedanib is a triple angiokinase inhibitor targeting PDGFR alpha/beta, FGFR 1-3 and VEGFR 1-3.

DFSP is driven by the COL1A1-PDGFB fusion, which causes constitutive PDGFR-beta signalling. Nintedanib inhibits this receptor family, so the prediction is mechanistically plausible. Its antifibrotic and antiproliferative effects on fibroblasts in pulmonary fibrosis also fit with DFSP, a fibroblast-derived tumour.

The one retrieved paper is a general review of PDGFR inhibitors in neoplastic disorders, which is indirect evidence. Imatinib is the established PDGFR-targeted therapy for DFSP, and no nintedanib-specific clinical data were available.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29408302](https://pubmed.ncbi.nlm.nih.gov/29408302/) | 2018 | Review | Pharmacological Research | Reviews small-molecule PDGFR inhibitors in neoplastic disorders. It is indirect evidence and does not report nintedanib-specific data in DFSP. |

<!-- review:begin au-lt-20261225-nintedanib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Nintedanib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02788474](https://clinicaltrials.gov/study/NCT02788474) | Effect of Nintedanib on Biomarkers of Extracellular Matrix Turnover in Patients With Idiopathic Pulmonary Fibrosis and Limited Forced Vital Capacity I… | Phase 4 | Completed | 347 | Royal Prince Alfred Hospital · Concord General Repatriation Hospital -Ambulatory Care Unit · Royal Adelaide Hospital and 1 more site(s) | 2016-06-09 – 2018-06-08 |
| [NCT01015118](https://clinicaltrials.gov/study/NCT01015118) | LUME-Ovar 1: Nintedanib (BIBF 1120) or Placebo in Combination With Paclitaxel and Carboplatin in First Line Treatment of Ovarian Cancer | Phase 3 | Completed | 1366 | 1199.15.61006 Boehringer Ingelheim Investigational Site · 1199.15.61001 Boehringer Ingelheim Investigational Site · 1199.15.61004 Boehringer Ingelheim Investigational Site and 4 more site(s) | 2009-11-17 – 2016-09-15 |
| [NCT02149108](https://clinicaltrials.gov/study/NCT02149108) | Nintedanib (BIBF 1120) vs Placebo in Refractory Metastatic Colorectal Cancer (LUME-Colon 1) | Phase 3 | Completed | 768 | 1199.52.6102 Boehringer Ingelheim Investigational Site · 1199.52.6103 Boehringer Ingelheim Investigational Site · 1199.52.6101 Boehringer Ingelheim Investigational Site and 3 more site(s) | 2014-09-25 – 2016-08-25 |
| [NCT01619085](https://clinicaltrials.gov/study/NCT01619085) | Extension Trial of the Long Term Safety of BIBF 1120 in Patients With Idiopathic Pulmonary Fibrosis | Phase 3 | Completed | 752 | Royal Prince Alfred Hospital · Repatriation General Hospital · Frankston Hospital and 1 more site(s) | 2012-06-06 – 2021-02-01 |
| [NCT00806819](https://clinicaltrials.gov/study/NCT00806819) | Lume Lung 2 : BIBF 1120 Plus Pemetrexed Compared to Placebo Plus Pemetrexed in 2nd Line Nonsquamous NSCLC | Phase 3 | Completed | 718 | Boehringer Ingelheim Investigational Site | 2008-12 – 2015-12 |
| [NCT02597933](https://clinicaltrials.gov/study/NCT02597933) | A Trial to Compare Nintedanib With Placebo for Patients With Scleroderma Related Lung Fibrosis | Phase 3 | Completed | 580 | Royal Prince Alfred Hospital · Liverpool Hospital · Royal Adelaide Hospital and 1 more site(s) | 2015-11-12 – 2018-11-28 |
| [NCT01907100](https://clinicaltrials.gov/study/NCT01907100) | Nintedanib (BIBF 1120) in Mesothelioma | Phase 2/3 | Terminated | 545 | Northern Cancer Institute · Calvary Mater Newcastle Hospital · The Prince Charles Hospital and 7 more site(s) | 2013-09-19 – 2018-08-31 |
| [NCT03313180](https://clinicaltrials.gov/study/NCT03313180) | A Trial to Evaluate the Safety of Long Term Treatment With Nintedanib in Patients With Scleroderma Related Lung Fibrosis | Phase 3 | Completed | 444 | Royal Prince Alfred Hospital · Liverpool Hospital · Royal Adelaide Hospital and 1 more site(s) | 2017-11-27 – 2023-01-25 |
| [NCT02802345](https://clinicaltrials.gov/study/NCT02802345) | Efficacy and Safety of Nintedanib Co-administered With Sildenafil in Idiopathic Pulmonary Fibrosis Patients With Advanced Lung Function Impairment | Phase 3 | Completed | 274 | Royal Prince Alfred Hospital · Royal Adelaide Hospital · The Alfred Hospital | 2016-06-30 – 2018-04-13 |
| [NCT04093024](https://clinicaltrials.gov/study/NCT04093024) | A Study to Find Out How Nintedanib is Taken up in the Body and How Well it is Tolerated in Children and Adolescents With Interstitial Lung Disease (IL… | Phase 3 | Completed | 39 | Women's and Children's Hospital | 2019-12-03 – 2022-05-24 |
| [NCT01890265](https://clinicaltrials.gov/study/NCT01890265) | Evaluate the Safety and Efficacy of FG-3019 (Pamrevlumab) in Participants With Idiopathic Pulmonary Fibrosis (IPF) | Phase 2 | Completed | 160 | Concord Repatriation · Daw Park Repatriation | 2013-07-30 – 2017-11-16 |
| [NCT04161014](https://clinicaltrials.gov/study/NCT04161014) | The Nintedanib in Progressive Pneumoconiosis Study (NiPPS): a Collaborative NSW Treatment Trial | Phase 2 | Unknown | 100 | Holdsworth House Medical Practice | 2020-10-09 – 2025-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 15 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-nintedanib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11100F | Ofev | Nintedanib | Capsule 100 mg | Valid |
| 11106M | Ofev | Nintedanib | Capsule 150 mg | Valid |
| 12953R | Ofev | Nintedanib | Capsule 150 mg | Valid |
| 12967L | Ofev | Nintedanib | Capsule 100 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-nintedanib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Nintedanib the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 100 mg | 2 |
| Form and strength | Capsule 150 mg | 2 |
| Brand listed on the PBS | Ofev | 4 |
| Ingredient(s) | Nintedanib | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-nintedanib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (multi-target tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Please refer to the PI; liver function and FBC monitoring are generally relevant for kinase inhibitors |
| Handling Protection | Please refer to the PI and local cytotoxic drug handling policies |

## Safety Considerations

- **Drug Interactions**: 100 interactions were identified in the DDI screen, and the first 20 returned are summarised here.
  - **Major**: Dexamethasone.
  - **Moderate, bleeding risk (anticoagulants, antiplatelets, thrombolytics)**: acetylsalicylic acid, abciximab, alteplase, antithrombin III human, apixaban, betrixaban, bivalirudin, cangrelor, caplacizumab, cilostazol, clopidogrel, dalteparin, defibrotide, desirudin, dipyridamole.
  - **Moderate, other**: clarithromycin, cobicistat, naltrexone, rolapitant.

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications, as these were not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is high (0.9915) and the PDGFR-driven mechanism is plausible, but there are no clinical trials and only one indirect review. Imatinib is already the established targeted therapy for DFSP, so a nintedanib case would need to show added value.

**To proceed, the following is needed:**
- Nintedanib-specific preclinical data (for example DFSP cell lines or xenograft models with the COL1A1-PDGFB fusion)
- Case series or early-phase trial data in DFSP, ideally imatinib-resistant disease
- Detailed mechanism of action data
- TGA Product Information warnings and contraindications for a safety review
- Review of bleeding risk with anticoagulant and antiplatelet co-medications

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data was not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Nintedanib Capsules, 100 Mg And 150 Mg (nintedanib) prescribing information, EXELAN PHARMACEUTICALS INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=60d8104e-cb6c-4f4f-8159-95ed57346ffa) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

