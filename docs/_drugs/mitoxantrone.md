---
layout: default
title: Mitoxantrone
parent: Model Prediction Only (L5)
nav_order: 483
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-24
description: "Mitoxantrone: predicted new indication Upper aerodigestive tract neoplasm (evidence level L5). Approved use: Acute myeloid leukaemia and related myeloid leukaemias"
monitor_inn: "mitoxantrone"
predicted_indications: ["upper aerodigestive tract neoplasm", "small cell lung carcinoma", "primary pulmonary lymphoma", "well-differentiated fetal adenocarcinoma of the lung", "pulmonary blastoma", "head and neck cancer", "bladder exstrophy-epispadias-cloacal exstrophy complex"]
---

# Mitoxantrone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Mitoxantrone: From Acute Myeloid Leukaemia to Upper Aerodigestive Tract Neoplasm
{: .text-alpha }

## One-Sentence Summary

Mitoxantrone is a cytotoxic anthracenedione chemotherapy, originally used for acute myeloid leukaemia (AML) and related myeloid leukaemias.
The TxGNN model predicts it may be effective for **upper aerodigestive tract neoplasm** (top-ranked prediction), but the best-supported related prediction in the data compiled for this report is **head and neck cancer**, which has **6 registered clinical trials** and **20 publications**, mostly phase II or earlier, with a phase III trial registered but not yet recruiting.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Acute myeloid leukaemia and related myeloid leukaemias (the ARTG entry does not list indication text) |
| Predicted New Indication | Upper aerodigestive tract neoplasm (rank 1); head and neck cancer (rank 7) is the best-evidenced prediction and is used for the evidence sections below |
| TxGNN Prediction Score | 0.9978 (upper aerodigestive tract neoplasm); 0.9931 (head and neck cancer) |
| Evidence Level | L5 (upper aerodigestive tract neoplasm); L1 (head and neck cancer, as scored in the data compiled for this report) |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Proceed with Guardrails (head and neck cancer); Hold for other predictions |

Note: the L1 grade for head and neck cancer is generous. It rests on a completed phase Ib study and older phase II studies, not on completed phase 3 RCTs as the standard L1 definition requires. I would treat it as closer to L2-L3 in practice.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for mitoxantrone: "Mitoxantrone, a DNA-reactive agent that intercalates into deoxyribonucleic acid (DNA) through hydrogen bonding, causes crosslinks and strand breaks. Mitoxantrone also interferes with ribonucleic acid (RNA) and is a potent inhibitor of topoisomerase II, an enzyme responsible for uncoiling and repairing damaged DNA." ([DailyMed: mitoxantrone prescribing information, Meitheal Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1634528a-30c5-4309-acc8-4c0293ae14ae), label version 2026-09-01; accessed 2026-11-19.) Based on known information, mitoxantrone is a topoisomerase II inhibitor and DNA intercalator, structurally similar to the anthracyclines. It is established in AML and other haematological malignancies, and its cytotoxic mechanism could plausibly apply to rapidly dividing squamous and glandular tumour cells.

Older single-agent phase II trials in head and neck squamous cell carcinoma showed modest or minimal activity (for example, one partial response among 22 evaluable patients in a Southwest Oncology Group study). More recent work focuses on a liposomal formulation of mitoxantrone, particularly in nasopharyngeal carcinoma, where several trials are underway.

The model's other predictions have weaker support. Small cell lung carcinoma has only indirect or preclinical evidence. Primary pulmonary lymphoma has small retrospective data, which is plausible because mitoxantrone is used in lymphoma regimens. BCR-ABL positive chronic myeloid leukaemia is plausible only for blast crisis, since TKIs have largely replaced chemotherapy in chronic phase. Well-differentiated fetal adenocarcinoma of the lung and pulmonary blastoma have no trials or literature. The bladder exstrophy-epispadias-cloacal exstrophy complex is a congenital malformation with no plausible mechanistic link, and the score is likely a prediction artefact.

## Clinical Trial Evidence

Trials below are for head and neck cancer (the best-supported prediction). The top-ranked upper aerodigestive tract neoplasm prediction has no registered trials.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04902027](https://clinicaltrials.gov/study/NCT04902027) | Phase 1b | Completed | 45 | Single-arm study of mitoxantrone liposome injection in recurrent/metastatic head and neck cancer; safety and preliminary efficacy |
| [NCT05717764](https://clinicaltrials.gov/study/NCT05717764) | Phase 3 | Not yet recruiting | 500 | Randomised trial of liposomal mitoxantrone plus capecitabine vs capecitabine alone in platinum-refractory recurrent/metastatic nasopharyngeal carcinoma |
| [NCT06472713](https://clinicaltrials.gov/study/NCT06472713) | Phase 2 | Recruiting | 32 | Single-arm study of liposomal mitoxantrone plus PD-1 blockade in previously treated nasopharyngeal carcinoma |
| [NCT06892431](https://clinicaltrials.gov/study/NCT06892431) | Phase 2 | Not yet recruiting | 150 | JMT101 plus liposomal mitoxantrone in nasopharyngeal cancer after at least two prior lines |
| [NCT07070479](https://clinicaltrials.gov/study/NCT07070479) | Phase 2 | Recruiting | 208 | Bayesian adaptive trial of four regimens in PD-1-resistant nasopharyngeal carcinoma, including liposomal mitoxantrone plus anti-PD-1 (mitoxantrone is one arm of several) |
| [NCT07354698](https://clinicaltrials.gov/study/NCT07354698) | Phase 4 | Not yet recruiting | 114 | Mitoxantrone used for lymphatic tracing in transoral robotic thyroid cancer surgery (imaging use, not antitumour therapy) |

No ANZCTR identifiers were found in the data compiled for this report.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [39952083](https://pubmed.ncbi.nlm.nih.gov/39952083/) | 2025 | Phase 1b | Oral Oncology | Liposomal mitoxantrone in recurrent/metastatic head and neck squamous cell carcinoma |
| [8922205](https://pubmed.ncbi.nlm.nih.gov/8922205/) | 1996 | Phase II | Ann Oncol | EORTC phase II study of mitoxantrone in adenoid cystic carcinoma of the head and neck |
| [11290867](https://pubmed.ncbi.nlm.nih.gov/11290867/) | 2001 | Phase II | Anti-Cancer Drugs | Ifosfamide plus mitoxantrone in recurrent/metastatic squamous cell carcinoma of the head and neck (22 patients) |
| [12045460](https://pubmed.ncbi.nlm.nih.gov/12045460/) | 2002 | Phase II | Anti-Cancer Drugs | Mitoxantrone plus cisplatin in salivary gland malignancies (14 patients) |
| [1650529](https://pubmed.ncbi.nlm.nih.gov/1650529/) | 1991 | Phase II | Am J Clin Oncol | Single-agent mitoxantrone in 19 patients with head and neck carcinoma |
| [6511239](https://pubmed.ncbi.nlm.nih.gov/6511239/) | 1984 | Phase II | Invest New Drugs | Phase II trial of mitoxantrone in advanced head and neck cancer |
| [6511243](https://pubmed.ncbi.nlm.nih.gov/6511243/) | 1984 | Phase II | Invest New Drugs | Southwest Oncology Group study: one partial response in 22 evaluable patients; no significant activity; leukopenia and thrombocytopenia were the main toxicities |
| [8418245](https://pubmed.ncbi.nlm.nih.gov/8418245/) | 1993 | Phase II | J Clin Oncol | Multicentre phase II trial in advanced nasopharyngeal carcinoma in Southeast Asia |
| [34659878](https://pubmed.ncbi.nlm.nih.gov/34659878/) | 2021 | Review | Am J Cancer Res | Systemic therapies for salivary gland adenoid cystic carcinoma |
| [31324333](https://pubmed.ncbi.nlm.nih.gov/31324333/) | 2019 | Systematic review | Bull Cancer | Systemic treatments for recurrent/metastatic adenoid cystic carcinoma of the head and neck |

<!-- review:begin au-lt-20261225-mitoxantrone-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Mitoxantrone as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01371981](https://clinicaltrials.gov/study/NCT01371981) | Bortezomib and Sorafenib Tosylate in Treating Patients With Newly Diagnosed Acute Myeloid Leukemia | Phase 3 | Completed | 1645 | John Hunter Children's Hospital · Sydney Children's Hospital · The Children's Hospital at Westmead and 5 more site(s) | 2011-07-06 – 2026-03-31 |
| [NCT04293562](https://clinicaltrials.gov/study/NCT04293562) | A Study to Compare Standard Chemotherapy to Therapy With CPX-351 and/or Gilteritinib for Patients With Newly Diagnosed AML With or Without FLT3 Mutati… | Phase 3 | Active Not Recruiting | 1400 | Sydney Children's Hospital · The Children's Hospital at Westmead · Queensland Children's Hospital and 1 more site(s) | 2020-07-21 – 2029-03-31 |
| [NCT00372593](https://clinicaltrials.gov/study/NCT00372593) | Combination Chemotherapy With or Without Gemtuzumab in Treating Young Patients With Newly Diagnosed Acute Myeloid Leukemia | Phase 3 | Completed | 1070 | Westmead Institute for Cancer Research at Westmead Hospital · Royal Children's Hospital · Women's and Children's Hospital and 1 more site(s) | 2006-08 – 2020-09-30 |
| [NCT02724163](https://clinicaltrials.gov/study/NCT02724163) | International Randomised Phase III Clinical Trial in Children With Acute Myeloid Leukaemia | Phase 3 | Active Not Recruiting | 700 | Women and Children's Hospital Adelaide · Queensland Children's Hospital · Monash Children's Hospital and 5 more site(s) | 2016-04 – 2032-12 |
| [NCT02101853](https://clinicaltrials.gov/study/NCT02101853) | Blinatumomab in Treating Younger Patients With Relapsed B-cell Acute Lymphoblastic Leukemia | Phase 3 | Active Not Recruiting | 669 | Princess Margaret Hospital for Children · Perth Children's Hospital | 2014-12-17 – 2027-09-16 |
| [NCT00967057](https://clinicaltrials.gov/study/NCT00967057) | Combination Chemotherapy in Treating Young Patients With Relapsed or Refractory Acute Lymphoblastic Leukemia | Phase 3 | Completed | 470 | Women's and Children's Hospital | 2002-10 – 2011-12 |
| [NCT01564784](https://clinicaltrials.gov/study/NCT01564784) | A Study Of Inotuzumab Ozogamicin Versus Investigator's Choice Of Chemotherapy In Patients With Relapsed Or Refractory Acute Lymphoblastic Leukemia | Phase 3 | Completed | 326 | Royal Adelaide Hospital · Eastern Clinical Research Unit, Box Hill Hospital | 2012-08-02 – 2017-01-04 |
| [NCT02521493](https://clinicaltrials.gov/study/NCT02521493) | Response-Based Chemotherapy in Treating Newly Diagnosed Acute Myeloid Leukemia or Myelodysplastic Syndrome in Younger Patients With Down Syndrome | Phase 3 | Active Not Recruiting | 280 | John Hunter Children's Hospital · Sydney Children's Hospital · The Children's Hospital at Westmead and 3 more site(s) | 2015-12-23 – 2027-06-30 |
| [NCT03504410](https://clinicaltrials.gov/study/NCT03504410) | Efficacy/Safety of CPI-613 in Combination With HD Cyt. and Mito. vs HD Cyt. and Mito. in Older Patients With R/R AML | Phase 3 | Terminated | 200 | Border Medical Oncology Research Unit · Gosford Hospital · Calvary Mater Newcastle Hospital and 1 more site(s) | 2018-11-12 – 2022-01-19 |
| [NCT02339740](https://clinicaltrials.gov/study/NCT02339740) | Tretinoin and Arsenic Trioxide in Treating Patients With Untreated Acute Promyelocytic Leukemia | Phase 3 | Active Not Recruiting | 158 | John Hunter Children's Hospital · Sydney Children's Hospital · The Children's Hospital at Westmead and 5 more site(s) | 2015-07-21 – 2029-06-30 |
| [NCT01522443](https://clinicaltrials.gov/study/NCT01522443) | Study of Cabozantinib (XL184) Versus Mitoxantrone Plus Prednisone in Men With Previously Treated Symptomatic Castration-resistant Prostate Cancer | Phase 3 | Terminated | 119 | Concord · Darlinghurst · Kogarah and 9 more site(s) | 2012-03 – 2015-01-13 |
| [NCT00070174](https://clinicaltrials.gov/study/NCT00070174) | Gemtuzumab Ozogamicin in Treating Young Patients With Newly Diagnosed Acute Myeloid Leukemia Undergoing Remission Induction and Intensification Therap… | Phase 2 | Completed | 350 | Westmead Hospital · Office of S. David Lang · Princess Margaret Hospital for Children | 2003-12 – 2013-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 20 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-mitoxantrone-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 4514N | Mitozantrone Ebewe | Mitozantrone | Injection 20 mg (as hydrochloride) in 10 mL | Valid |
| 7252Q | Mitozantrone Ebewe | Mitozantrone | Injection 20 mg (as hydrochloride) in 10 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The available product is the conventional (non-liposomal) injection. The recent head and neck trials use a liposomal formulation, which is not among the ARTG entries listed here.

<!-- review:begin au-lf-20261225-mitoxantrone-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Mitoxantrone the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Injection 20 mg (as hydrochloride) in 10 mL | 2 |
| Brand listed on the PBS | Mitozantrone Ebewe | 2 |
| Ingredient(s) | Mitozantrone | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-mitoxantrone-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (anthracenedione, topoisomerase II inhibitor) |
| Myelosuppression Risk | High (leukopenia and thrombocytopenia were the main toxicities in the head and neck phase II studies) |
| Emetogenicity Classification | Low to moderate |
| Monitoring Items | Full blood count with differential, liver function, cardiac function (cardiotoxicity is a recognised risk), and other parameters per the Product Information |
| Handling Protection | Must follow cytotoxic drug handling regulations |

Please refer to the Product Information (PI) warnings and precautions for definitive guidance.

## Safety Considerations

- **Contraindication-related conditions (not label text):** liver failure, liver disease, gallbladder disease, epilepsy, heart failure, thrombocytopenia, neutropenia, agranulocytosis, leukopenia, anaemia (including macrocytic anaemia), infectious disease, fungal infectious disease and dermatophytosis. Several reflect the drug's myelosuppressive effect.
- **Drug Interactions:** 355 interactions were identified. Main ones:
  - Major: dolasetron
  - Moderate: clarithromycin, eliglustat, rolapitant
  - Minor: levofloxacin
  - Many others, such as metformin, amphotericin B and omeprazole, are of unknown severity.
- **Cardiotoxicity:** noted in the literature compiled for this report and should be managed with monitoring.

Please refer to the TGA-approved Product Information (PI) for full warnings and contraindications, as label-based safety data were not available for this report.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails** (head and neck cancer only; Hold for the other predictions)

**Rationale:**
- Head and neck cancer, particularly nasopharyngeal carcinoma, has an active liposomal mitoxantrone programme with a completed phase Ib study and a registered phase III trial. However, the phase III has not started recruiting, historical single-agent phase II results were modest, and the product available in Australia is the conventional formulation. Evidence is promising but not yet confirmatory.
- Small cell lung carcinoma, well-differentiated fetal adenocarcinoma of the lung, pulmonary blastoma and bladder exstrophy complex should be held. Primary pulmonary lymphoma and BCR-ABL positive CML are better treated as research questions.

**To proceed, the following is needed:**
- Results from the NCT05717764 phase III and the ongoing phase II studies
- Clarity on whether a liposomal formulation is available or registrable in Australia, since the current ARTG entry is the conventional injection
- Detailed mechanism of action data
- Label-based warnings and contraindications from the TGA Product Information
- A cardiac and haematological monitoring plan
- Registration of any Australian trial on ANZCTR if local studies are planned

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: mitoxantrone prescribing information, Meitheal Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1634528a-30c5-4309-acc8-4c0293ae14ae) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

