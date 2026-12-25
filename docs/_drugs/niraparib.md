---
layout: default
title: Niraparib
parent: Model Prediction Only (L5)
nav_order: 504
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Niraparib"
predicted_indications: ["epiglottis neoplasm", "cystic neoplasm", "benign neoplasm of hypopharynx", "benign neoplasm of tongue", "benign neoplasm of floor of mouth", "cervical neuroblastoma", "tumor of testis and paratestis", "inner ear neoplasm", "pre-malignant neoplasm", "schwannoma of jugular foramen"]
description: "Niraparib: predicted new indication Epiglottis neoplasm (evidence level L5). In Australia: 8 PBS items (8 currently listed)"
---

# Niraparib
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

## Niraparib: Epiglottis neoplasm
{: .text-alpha }

## One-Sentence Summary

Niraparib is a PARP inhibitor originally used for epithelial ovarian and primary peritoneal cancers.
The TxGNN model predicts it may be effective for **Cystic Neoplasm**, a broad label.
The supporting evidence is **3 clinical trials** (1 recruiting Phase 2, 1 terminated, 1 withdrawn) and **10 publications**, most of which are preclinical or biomarker studies focused on serous gynaecological carcinomas.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Epiglottis neoplasm |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 (as scored in the data; see note below) |
| Australia Market Status | Listed on the PBS Schedule (8 of 8 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 8 (valid: 8) |
| Recommended Decision | Hold |

**Note on evidence level:** The only Phase 2/3 trial (NCT04159155) was terminated after 11 participants, and the remaining evidence consists of a recruiting Phase 2 trial without results, preclinical work and a case report. On a strict reading of the evidence rules, no completed RCT supports this indication, so the evidence is weak and closer to L4 than to a true L2.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for niraparib: "Niraparib is an inhibitor of PARP enzymes, including PARP-1 and PARP-2, that play a role in DNA repair. In vitro studies have shown that niraparib-induced cytotoxicity may involve inhibition of PARP enzymatic activity and increased formation of PARP-DNA complexes resulting in DNA damage, apoptosis, and cell death." ([DailyMed: Zejula (niraparib) prescribing information, GlaxoSmithKline LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b7f675e2-159c-490c-b6f4-3f16d9492b7d), label version 2026-07-28; accessed 2026-11-19.) Based on general knowledge, niraparib is a PARP inhibitor. PARP inhibitors exploit synthetic lethality in tumours with homologous recombination deficiency (HRD), such as BRCA-mutated or HRD-positive high-grade serous carcinomas.

Ovarian and primary peritoneal serous carcinomas are often HRD-positive, which is the basis of niraparib's established use. The trials and publications retrieved cluster on closely related serous gynaecological cancers: endometrial/uterine serous carcinoma and high-grade serous ovarian carcinoma. These share molecular features with the original indications, including chromosomal instability and frequent HRD. This makes a mechanistic extension plausible.

However, "cystic neoplasm" is a broad and heterogeneous label. The evidence applies specifically to serous gynaecological carcinomas, not to cystic neoplasms in general, so the link is indirect.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04716686](https://clinicaltrials.gov/study/NCT04716686) | Phase 2 | Recruiting | 83 | Niraparib monotherapy as maintenance and recurrent treatment in endometrial serous carcinoma. The most direct evidence, but no results are available. |
| [NCT04159155](https://clinicaltrials.gov/study/NCT04159155) | Phase 2/3 | Terminated | 11 | Multi-arm randomised trial of front-line and maintenance treatment in serous or p53-mutant endometrial cancer. Terminated early; unlikely to give interpretable efficacy data. |
| [NCT05289648](https://clinicaltrials.gov/study/NCT05289648) | Early Phase 1 | Withdrawn | 0 | Preoperative niraparib in high-grade endometrial cancer. Withdrawn before enrolment; provides no evidence. |

No ANZCTR trial identifiers were found in the data compiled for this report.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [40473279](https://pubmed.ncbi.nlm.nih.gov/40473279/) | 2025 | Clinical trial protocol | BMJ Open | Phase 2 protocol for niraparib maintenance in stage III/IV or recurrent uterine serous carcinoma. |
| [31466953](https://pubmed.ncbi.nlm.nih.gov/31466953/) | 2019 | Case report | BMJ Case Reports | Niraparib maintenance in a patient with ovarian cancer and brain metastases. |
| [41323499](https://pubmed.ncbi.nlm.nih.gov/41323499/) | 2025 | Cohort/biomarker | Pathol Oncol Res | Comprehensive genomic profiling for HRD to guide PARP inhibitor recommendations in ovarian cancer. |
| [42442041](https://pubmed.ncbi.nlm.nih.gov/42442041/) | 2026 | Real-world cohort | Gynecol Oncol | Real-world HRD testing in BRCA1/2 wild-type high-grade serous carcinoma; MYC amplification explored as a surrogate marker. |
| [42157333](https://pubmed.ncbi.nlm.nih.gov/42157333/) | 2026 | Cohort/predictive model | Clin Epigenetics | HRR gene promoter methylation nomogram to predict PARP inhibitor efficacy and progression-free survival in HGSOC. |
| [41520277](https://pubmed.ncbi.nlm.nih.gov/41520277/) | 2026 | Preclinical | Cancer Biol Ther | Carboplatin plus PARP inhibitor combination tested in HGSC spheroids and organoids. |
| [34321239](https://pubmed.ncbi.nlm.nih.gov/34321239/) | 2021 | Preclinical | Cancer Res | Loss of RAD51C promoter methylation causes PARP inhibitor resistance in HGSC xenograft models. |
| [41465250](https://pubmed.ncbi.nlm.nih.gov/41465250/) | 2025 | Preclinical | Int J Mol Sci | Proteomic analysis of the poly-pharmacological effects of PARP inhibitors in HGSOC cells. |
| [41214101](https://pubmed.ncbi.nlm.nih.gov/41214101/) | 2025 | Preclinical | Sci Rep | Claudin-4 as a regulator of genome stability and immune evasion in HGSC. |
| [40702505](https://pubmed.ncbi.nlm.nih.gov/40702505/) | 2025 | Bioinformatic/preclinical | J Ovarian Res | Cancer stem cell-based subtypes and prognostic model in HGSOC. |

<!-- review:begin au-lt-20261225-niraparib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Niraparib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT03768063](https://clinicaltrials.gov/study/NCT03768063) | A Study in Patients Previously Enrolled in a Genentech and/or F. Hoffmann-La Roche Ltd Sponsored Atezolizumab Study | Phase 3 | Active Not Recruiting | 1000 | St Vincent'S Hospital | 2019-02-28 – 2028-07-05 |
| [NCT03748641](https://clinicaltrials.gov/study/NCT03748641) | A Study of Niraparib in Combination With Abiraterone Acetate and Prednisone Versus Abiraterone Acetate and Prednisone for Treatment of Participants Wi… | Phase 3 | Active Not Recruiting | 765 | Royal Adelaide Hospital · Pindara Private Hospital · Sunshine Coast University Hospital and 11 more site(s) | 2019-01-25 – 2027-12-31 |
| [NCT04497844](https://clinicaltrials.gov/study/NCT04497844) | A Study of Niraparib in Combination With Abiraterone Acetate and Prednisone Versus Abiraterone Acetate and Prednisone for the Treatment of Participant… | Phase 3 | Active Not Recruiting | 696 | Sunshine Coast University Hospital · St Vincent s Hospital Sydney · Cancer Care Services Clinical Research Unit and 8 more site(s) | 2020-09-23 – 2027-11-01 |
| [NCT04475939](https://clinicaltrials.gov/study/NCT04475939) | Placebo-controlled Study Comparing Niraparib Plus Pembrolizumab Versus Placebo Plus Pembrolizumab as Maintenance Therapy in Participants With Advanced… | Phase 3 | Completed | 666 | GSK Investigational Site | 2020-10-26 – 2026-03-23 |
| [NCT06388733](https://clinicaltrials.gov/study/NCT06388733) | A Study Comparing Niraparib With Temozolomide in Adult Participants With Newly-diagnosed, MGMT Unmethylated Glioblastoma | Phase 3 | Active Not Recruiting | 450 | St Vincent's Hospital Melbourne · Austin Health · Peter MacCallum Cancer Centre and 1 more site(s) | 2024-06-19 – 2028-03 |
| [NCT04915755](https://clinicaltrials.gov/study/NCT04915755) | Efficacy and Safety Comparison of Niraparib to Placebo in Participants With Human Epidermal Growth Factor 2 Negative (HER2-) Breast Cancer Susceptibil… | Phase 3 | Active Not Recruiting | 40 | GSK Investigational Site | 2021-06-28 – 2025-12-31 |
| [NCT02854436](https://clinicaltrials.gov/study/NCT02854436) | An Efficacy and Safety Study of Niraparib in Men With Metastatic Castration-Resistant Prostate Cancer and DNA-Repair Anomalies | Phase 2 | Completed | 289 | Camperdown · Darlinghurst · East Albury and 7 more site(s) | 2016-08-31 – 2023-08-16 |
| [NCT06433219](https://clinicaltrials.gov/study/NCT06433219) | Tuvusertib Combined With Niraparib or Lartesertib in Participants With Epithelial Ovarian Cancer (DDRiver EOC 302) | Phase 2 | Completed | 63 | Chris O'Brien Lifehouse · St George Private Hospital · Liverpool Hospital - PARENT | 2024-10-30 – 2026-08-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 8 record(s) found; 8 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-niraparib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 14172X | Zejula | Niraparib | Tablet 100 mg (as tosilate monohydrate) | Valid |
| 14173Y | Zejula | Niraparib | Tablet 100 mg (as tosilate monohydrate) | Valid |
| 14179G | Zejula | Niraparib | Tablet 100 mg (as tosilate monohydrate) | Valid |
| 14190W | Zejula | Niraparib | Tablet 100 mg (as tosilate monohydrate) | Valid |
| 14196E | Zejula | Niraparib | Tablet 100 mg (as tosilate monohydrate) | Valid |
| 14206Q | Zejula | Niraparib | Tablet 100 mg (as tosilate monohydrate) | Valid |
| 14207R | Zejula | Niraparib | Tablet 100 mg (as tosilate monohydrate) | Valid |
| 14212B | Zejula | Niraparib | Tablet 100 mg (as tosilate monohydrate) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-niraparib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Niraparib the data hold 8 PBS item(s): 8 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 100 mg (as tosilate monohydrate) | 8 |
| Brand listed on the PBS | Zejula | 8 |
| Ingredient(s) | Niraparib | 8 |

Source: PBS Schedule items as held in the data used for this report; counted over 8 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-niraparib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (PARP inhibitor) |
| Myelosuppression Risk | Medium to high. Haematological toxicity is a recognised concern for this drug class (for example anaemia, thrombocytopenia, neutropenia). |
| Emetogenicity Classification | Low to medium |
| Monitoring Items | FBC (with differential), blood pressure, and liver and renal function. Please refer to the Product Information (PI) for the monitoring schedule. |
| Handling Protection | Please refer to the Product Information (PI) warnings and precautions |

## Safety Considerations

Key warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for safety information.

**Drug interactions:** An interaction screen returned 100 potential interactions. The first 20 reviewed include the following.

- **Major:**
  - Deferiprone
  - Samarium (153Sm) lexidronam
- **Moderate, antithrombotic and antiplatelet agents (bleeding and haematological considerations):**
  - Acetylsalicylic acid
  - Abciximab
  - Alteplase
  - Antithrombin III human
  - Apixaban
  - Betrixaban
  - Bivalirudin
  - Cangrelor
  - Caplacizumab
  - Cilostazol
  - Dipyridamole
- **Moderate, radiopharmaceuticals and others:**
  - Iobenguane (I-131)
  - Ibritumomab tiuxetan
  - Tositumomab and Tositumomab (I-131)
  - Strontium chloride Sr-89
  - Palifermin
  - Rolapitant

The interacting drugs are largely myelosuppressive agents, radiopharmaceuticals and agents affecting haemostasis. The remaining interactions were not reviewed in detail.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for cystic neoplasm rests on indirect evidence from serous gynaecological carcinomas. The only directly relevant trial is a recruiting Phase 2 study without results, and the other trials were terminated or withdrawn. The broad "cystic neoplasm" label, the absence of mechanism data and the absence of label safety data mean there is not yet enough to support progression.

**To proceed, the following is needed:**
- A clearly defined target population (for example, HRD-positive serous carcinoma) in place of the broad "cystic neoplasm" label
- Results from NCT04716686 and other Phase 2/3 data in serous gynaecological cancers
- Mechanism of action data (MOA) and an HRD-based mechanistic rationale
- Warnings and contraindications from the TGA-approved PI, and the approved indication text for ARTG 14172X
- A haematological safety and monitoring plan, including management of interactions with antithrombotic agents

**Other predicted indications:** The other nine predictions (epiglottis neoplasm, benign neoplasms of the hypopharynx, tongue and floor of mouth, cervical neuroblastoma, tumour of testis and paratestis, inner ear neoplasm, pre-malignant neoplasm, and schwannoma of the jugular foramen) have no trials or literature (L5, prediction only) and are on **Hold**. For the benign lesions in particular, the risk-benefit balance of a PARP inhibitor with known haematological toxicity is unfavourable.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Zejula (niraparib) prescribing information, GlaxoSmithKline LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b7f675e2-159c-490c-b6f4-3f16d9492b7d) |
| 2026-12-25 | PBS listing facts for Australia (counted over 8 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 8 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

