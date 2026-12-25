---
layout: default
title: Imatinib
parent: Model Prediction Only (L5)
nav_order: 369
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Imatinib"
predicted_indications: ["heart fibrosarcoma", "fibroblastic neoplasm", "conventional fibrosarcoma", "kidney fibrosarcoma", "low grade fibromyxoid sarcoma", "liposarcoma", "liver fibrosarcoma", "autosomal recessive familial Mediterranean fever", "ovarian myxoid liposarcoma", "familial rhabdoid tumor"]
description: "Imatinib: predicted new indication Heart fibrosarcoma (evidence level L5). In Australia: at least 20 PBS items"
---

# Imatinib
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

## Imatinib: Heart fibrosarcoma
{: .text-alpha }

## One-Sentence Summary

Imatinib is a tyrosine kinase inhibitor originally used for BCR-ABL1-positive chronic myelogenous leukaemia, gastrointestinal stromal tumour (GIST), dermatofibrosarcoma protuberans and related disorders.
The TxGNN model's top-ranked prediction is **heart fibrosarcoma**, but this is supported by **no clinical trials** and only **1 publication**, a general commentary that itself describes the evidence as not robust.
Of the ten predictions reviewed, the better-supported ones are fibroblastic neoplasm (mostly DFSP literature) and liposarcoma (three Phase 1/2 or Phase 2 sarcoma trials).

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Heart fibrosarcoma |
| TxGNN Prediction Score | 0.9994 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (at least 20 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | at least 20 |
| Recommended Decision | Hold |

**Other predictions reviewed**

| Rank | Predicted Indication | Score | Evidence Level | Decision |
|---|---|---|---|---|
| 2 | Fibroblastic neoplasm | 0.9994 | L5 | Proceed with Guardrails |
| 3 | Conventional fibrosarcoma | 0.9993 | L5 | Hold |
| 4 | Kidney fibrosarcoma | 0.9993 | L5 | Hold |
| 5 | Low grade fibromyxoid sarcoma | 0.9993 | L5 | Hold |
| 6 | Liposarcoma | 0.9988 | L2 | Research question |
| 7 | Liver fibrosarcoma | 0.9986 | L5 | Hold |
| 8 | Familial Mediterranean fever (autosomal recessive) | 0.9986 | L5 | Hold |
| 9 | Ovarian myxoid liposarcoma | 0.9985 | L5 | Hold |
| 10 | Familial rhabdoid tumour | 0.9983 | L5 | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for imatinib: "Imatinib mesylate is a protein-tyrosine kinase inhibitor that inhibits the BCR-ABL tyrosine kinase, the constitutive abnormal tyrosine kinase created by the Philadelphia chromosome abnormality in CML. Imatinib inhibits proliferation and induces apoptosis in BCR-ABL positive cell lines as well as fresh leukemic cells from Philadelphia chromosome positive chronic myeloid leukemia." ([DailyMed: Gleevec (imatinib mesylate) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=211ef2da-2868-4a77-8055-1cb2cd78e24b), label version 2026-07-13; accessed 2026-11-19.) Imatinib is known to be a small-molecule tyrosine kinase inhibitor that blocks BCR-ABL, KIT and PDGFR kinases. Its efficacy in its original indications is established, and the literature in this report describes this inhibition as the basis for its activity in KIT/PDGFRA-driven GIST and PDGFB-driven dermatofibrosarcoma protuberans (DFSP).

**Heart fibrosarcoma (rank 1):** No heart-specific data were found. The only literature item is a 2008 general commentary on new imatinib indications. Any link would be indirect, through PDGFRB inhibition in COL1A1-PDGFB-driven fibroblastic tumours, and this has not been established for cardiac fibrosarcoma.

**Fibroblastic neoplasm (rank 2):** This has the strongest rationale. Most of the literature concerns DFSP, in which the COL1A1-PDGFB fusion drives constitutive PDGFRB activation that imatinib inhibits. However, this applies to the DFSP subset rather than to fibroblastic neoplasms generally. Imatinib-resistant cases (for example, CDKN2A loss with CDK4 dependence) show that benefit is not universal, so any extension to other tumours needs molecular confirmation.

**Other predictions:** For conventional fibrosarcoma, the evidence is extrapolated from DFSP and a preclinical liposome study. Liposarcoma is mainly driven by MDM2/CDK4 amplification, so the KIT/PDGFR rationale is weak. Low grade fibromyxoid sarcoma, myxoid liposarcoma and rhabdoid tumours are driven by other alterations (FUS-CREB3L2, FUS-DDIT3 and SMARCB1 loss respectively). Familial Mediterranean fever is an inflammasome disorder for which colchicine and IL-1 blockade are standard. These predictions are computational only.

---

## Clinical Trial Evidence

No trials are registered against the top-ranked prediction (heart fibrosarcoma). The trials below were linked to the lower-ranked predictions of liposarcoma and kidney fibrosarcoma. None gives indication-specific results in the data provided.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00031915](https://clinicaltrials.gov/study/NCT00031915) | Phase 2 | Completed | Not reported | Imatinib in metastatic or unresectable soft tissue and bone sarcoma. Likely includes liposarcoma, but subtype results are not available |
| [NCT00154388](https://clinicaltrials.gov/study/NCT00154388) | Phase 2 | Completed | 185 | Exploratory basket study of imatinib in life-threatening rare malignancies. Not specific to liposarcoma or kidney fibrosarcoma |
| [NCT00006357](https://clinicaltrials.gov/study/NCT00006357) | Phase 1/2 | Completed | 91 | Dose-finding and efficacy study in recurrent or refractory soft tissue sarcoma. Gives safety and dosing information, with no liposarcoma-specific efficacy |

No ANZCTR trial identifiers were found in the data compiled for this report.

---

## Literature Evidence

**Heart fibrosarcoma (top-ranked prediction)**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [18623899](https://pubmed.ncbi.nlm.nih.gov/18623899/) | 2008 | Review | Prescrire International | Commentary on new imatinib indications, concluding that the evidence is not robust. No heart-specific data |

**Most relevant publications for the better-supported predictions**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [39904126](https://pubmed.ncbi.nlm.nih.gov/39904126/) | 2025 | Guideline | Eur J Cancer | European interdisciplinary guideline update on DFSP diagnosis and treatment |
| [19451433](https://pubmed.ncbi.nlm.nih.gov/19451433/) | 2009 | Phase 2 trial | J Clin Oncol | Multicentre Phase II trial of imatinib across 10 sarcoma subtypes, using a Bayesian hierarchical model |
| [42062942](https://pubmed.ncbi.nlm.nih.gov/42062942/) | 2026 | Cohort | BMC Cancer | 153 Chinese DFSP patients: COL1A1::PDGFB fusion prevalence and outcomes of Mohs surgery with postoperative imatinib |
| [25852058](https://pubmed.ncbi.nlm.nih.gov/25852058/) | 2015 | Preclinical | Mol Cancer Ther | CDKN2A/p16 loss implicates CDK4 as a target in imatinib-resistant DFSP |
| [40558511](https://pubmed.ncbi.nlm.nih.gov/40558511/) | 2025 | Preclinical | Cells | Patient-derived cell line profiling predicts imatinib sensitivity in DFSP |
| [30901500](https://pubmed.ncbi.nlm.nih.gov/30901500/) | 2019 | Preclinical | Drug Dev Res | Imatinib plus dexketoprofen liposomes against fibrosarcoma in a preclinical model |
| [36999599](https://pubmed.ncbi.nlm.nih.gov/36999599/) | 2023 | Review | J Surg Oncol | Surgical management of DFSP. Imatinib can be used in advanced or unresectable disease |
| [15794712](https://pubmed.ncbi.nlm.nih.gov/15794712/) | 2005 | Review | Expert Opin Drug Saf | Development and application of imatinib |
| [12702540](https://pubmed.ncbi.nlm.nih.gov/12702540/) | 2003 | Report | Ann Oncol | Potential use of imatinib in ocular melanoma and liposarcoma expressing c-KIT |
| [30096127](https://pubmed.ncbi.nlm.nih.gov/30096127/) | 2018 | Case report | Anti-Cancer Drugs | Imatinib-induced DRESS in a DFSP patient, managed with desensitisation |

The literature is dominated by DFSP, which is already an approved indication, rather than by the predicted new diseases.

---

<!-- review:begin au-lt-20261225-imatinib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Imatinib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02735707](https://clinicaltrials.gov/study/NCT02735707) | Randomized, Embedded, Multifactorial Adaptive Platform Trial for Community- Acquired Pneumonia | Phase 3 | Recruiting | 20000 | Canberra Hospital · Bankstown-Lidcombe Hospital · Blacktown Hospital and 56 more site(s) | 2016-04-11 – 2029-02 |
| [NCT00333840](https://clinicaltrials.gov/study/NCT00333840) | Safety and Efficacy of Imatinib Versus Interferon-α Plus Cytarabine in Patients With Newly Diagnosed Philadelphia Chromosome Positive Chronic Myelogen… | Phase 3 | Completed | 1106 | Novartis Investigative Site | 2000-06 – 2012-03 |
| [NCT00103168](https://clinicaltrials.gov/study/NCT00103168) | Imatinib Mesylate or Observation Only in Treating Patients Who Have Undergone Surgery for Localized Gastrointestinal Stromal Tumor | Phase 3 | Completed | 908 | Flinders Medical Centre | 2004-12 – 2017-09 |
| [NCT07585266](https://clinicaltrials.gov/study/NCT07585266) | A Study to Investigate Velzatinib Compared With Imatinib in Adult Participants With Previously Untreated Metastatic and/or Unresectable Gastrointestin… | Phase 3 | Recruiting | 800 | GSK Investigational Site | 2026-07-27 – 2032-09-28 |
| [NCT00481247](https://clinicaltrials.gov/study/NCT00481247) | A Phase III Study of Dasatinib vs Imatinib in Patients With Newly Diagnosed Chronic Phase Chronic Myeloid Leukemia | Phase 3 | Completed | 547 | Local Institution | 2007-09 – 2015-12 |
| [NCT02130557](https://clinicaltrials.gov/study/NCT02130557) | A Multicenter Phase 3, Open-Label Study of Bosutinib Versus Imatinib in Adult Patients With Newly Diagnosed Chronic Phase Chronic Myelogenous Leukemia | Phase 3 | Completed | 536 | St George Hospital - Hematology Department · Eastern Clinical Research Unit, Level 2 | 2014-07-15 – 2020-04-17 |
| [NCT00124748](https://clinicaltrials.gov/study/NCT00124748) | Efficacy of 400 Mg Versus 800 Mg Imatinib in Chronic Myeloid Leukemia in Chronic Phase Patients - TOPS (Tyrosine Kinase Inhibitor Optimization and Sel… | Phase 3 | Terminated | 476 | Novartis Investigative Site | 2005-06 – 2010-11 |
| [NCT04971226](https://clinicaltrials.gov/study/NCT04971226) | A Study of Oral Asciminib Versus Other TKIs in Adult Patients With Newly Diagnosed Ph+ CML-CP | Phase 3 | Active Not Recruiting | 405 | Novartis Investigative Site | 2021-10-06 – 2031-01-18 |
| [NCT03007147](https://clinicaltrials.gov/study/NCT03007147) | Imatinib Mesylate and Combination Chemotherapy in Treating Patients With Newly Diagnosed Philadelphia Chromosome Positive Acute Lymphoblastic Leukemia | Phase 3 | Active Not Recruiting | 352 | John Hunter Children's Hospital · Sydney Children's Hospital · The Children's Hospital at Westmead and 3 more site(s) | 2017-08-08 – 2034-09-30 |
| [NCT03112603](https://clinicaltrials.gov/study/NCT03112603) | A Study of Ruxolitinib vs Best Available Therapy (BAT) in Patients With Steroid-refractory Chronic Graft vs. Host Disease (GvHD) After Bone Marrow Tra… | Phase 3 | Completed | 330 | Novartis Investigative Site | 2017-06-29 – 2022-12-15 |
| [NCT01650805](https://clinicaltrials.gov/study/NCT01650805) | Ponatinib in Newly Diagnosed Chronic Myeloid Leukemia (CML) (EPIC) | Phase 3 | Terminated | 307 | Canberra Hospital, Site #971 · Royal North Shore Hospital, Site #941 · Royal Adelaide Hospital, Site #951 and 3 more site(s) | 2012-06 – 2013-10 |
| [NCT00471328](https://clinicaltrials.gov/study/NCT00471328) | Efficacy and Safety of Nilotinib (AMN107) Compared With Current Treatment Options in Patients With GIST Who Have Failed Both Imatinib and Sunitinib | Phase 3 | Completed | 248 | Novartis Investigative Site | 2007-03 – 2011-06 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 29 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-imatinib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10915L | IMATINIB-DRLA | Imatinib | Capsule 100 mg (as mesilate) | Valid |
| 10916M | IMATINIB-DRLA | Imatinib | Capsule 400 mg (as mesilate) | Valid |
| 10917N | IMATINIB-DRLA | Imatinib | Capsule 400 mg (as mesilate) | Valid |
| 10918P | IMATINIB-DRLA | Imatinib | Capsule 100 mg (as mesilate) | Valid |
| 10920R | IMATINIB-DRLA | Imatinib | Capsule 100 mg (as mesilate) | Valid |
| 10921T | IMATINIB-DRLA | Imatinib | Capsule 400 mg (as mesilate) | Valid |
| 10924Y | IMATINIB-DRLA | Imatinib | Capsule 100 mg (as mesilate) | Valid |
| 10925B | IMATINIB-DRLA | Imatinib | Capsule 400 mg (as mesilate) | Valid |
| 10933K | IMATINIB-DRLA | Imatinib | Capsule 400 mg (as mesilate) | Valid |
| 10935M | IMATINIB-DRLA | Imatinib | Capsule 400 mg (as mesilate) | Valid |
| 10939R | IMATINIB-DRLA | Imatinib | Capsule 400 mg (as mesilate) | Valid |
| 10940T | IMATINIB-DRLA | Imatinib | Capsule 100 mg (as mesilate) | Valid |
| 10941W | IMATINIB-DRLA | Imatinib | Capsule 100 mg (as mesilate) | Valid |
| 10942X | IMATINIB-DRLA | Imatinib | Capsule 100 mg (as mesilate) | Valid |
| 11752M | Glivec | Imatinib | Tablet 400 mg (as mesilate) | Valid |
| 11753N | Glivec | Imatinib | Tablet 100 mg (as mesilate) | Valid |
| 11756R | IMATINIB-DRLA | Imatinib | Capsule 400 mg (as mesilate) | Valid |
| 11757T | IMATINIB-DRLA | Imatinib | Capsule 100 mg (as mesilate) | Valid |
| 11758W | Glivec | Imatinib | Tablet 400 mg (as mesilate) | Valid |
| 11762C | Glivec | Imatinib | Tablet 100 mg (as mesilate) | Valid |

The table shows 20 of 82 PBS items for this ingredient in these data (items on the current PBS Schedule first).

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items shown in the table above are single-ingredient oral products; the Quick Overview and the table show their current PBS Schedule status. Oral administration is the only route available. The licence number is given as it appears in the data and is not in a standard ARTG format, so check it against the ARTG before relying on it.

<!-- review:begin au-lic-20261117-imatinib-1 -->

> **Review correction (2026-12-01)**: Originally stated: "This is the only licence listed (one single-ingredient product, valid). The oral capsule is the only route available." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-imatinib-1 -->

---

<!-- review:begin au-lf-20261225-imatinib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Imatinib the data hold 20 PBS item(s): 20 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 100 mg (as mesilate) | 8 |
| Form and strength | Capsule 400 mg (as mesilate) | 8 |
| Form and strength | Tablet 400 mg (as mesilate) | 2 |
| Form and strength | Tablet 100 mg (as mesilate) | 2 |
| Brand listed on the PBS | IMATINIB-DRLA | 16 |
| Brand listed on the PBS | Glivec | 4 |
| Ingredient(s) | Imatinib | 20 |

Source: PBS Schedule items as held in the data used for this report; counted over 20 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-imatinib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions. The knowledge graph lists neutropenia, thrombocytopenia, anaemia and agranulocytosis as contraindicated conditions |
| Emetogenicity Classification | Please refer to the Product Information (PI) |
| Monitoring Items | Full blood count, liver and renal function, and fluid status. Confirm in the PI |
| Handling Protection | Please refer to the PI and local cytotoxic handling policy |

---

## Safety Considerations

The product-label warnings and contraindications were not available for this report, so the items below come from other sources.

- **Knowledge graph contraindication associations** (not label text): hypertension, liver failure and liver disease, kidney disease, congestive and other heart failure, coronary artery disease, heart valve disease, congenital heart disease, pericardial effusion, pulmonary oedema, brain oedema, thrombocytopenia, neutropenia, agranulocytosis, anaemia, diabetes mellitus, diabetic ketoacidosis, hyperbilirubinaemia (including Gilbert syndrome), active peptic ulcer disease, gallbladder disease, obesity, hypophosphataemia and pyoureter. These should be verified against the PI.
- **Drug interactions:** the interaction search returned 100 records, and the main ones are:
  - **Major:** eliglustat and naloxegol.
  - **Moderate:** corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide), clarithromycin, cimetidine, aprepitant, lansoprazole and dexlansoprazole, glimepiride, pioglitazone and saxagliptin, morphine, naltrexone and naldemedine, and metreleptin.
- **Case report:** imatinib-induced drug reaction with eosinophilia and systemic symptoms (DRESS) has been reported in a DFSP patient.

Please refer to the TGA-approved Product Information (PI) for the full safety information.

---

## Conclusion and Next Steps

**Decision: Hold** (for the top-ranked prediction, heart fibrosarcoma)

**Rationale:**
- There are no trials and only one non-specific commentary for heart fibrosarcoma. The high TxGNN score (0.9994) is not backed by clinical data. Most other predictions are also on Hold, apart from fibroblastic neoplasm (Proceed with Guardrails, but largely DFSP, which is already approved) and liposarcoma (a research question).

**To proceed, the following is needed:**
- Product label warnings, contraindications and approved indication text, which are missing for the Australian product
- Detailed mechanism of action data
- Molecular confirmation of PDGFB rearrangement or KIT/PDGFR activation in any target tumour before extending use beyond DFSP
- Subtype-specific efficacy data from the soft tissue sarcoma trials, particularly for liposarcoma
- A clinical review of cardiac safety, because heart failure and pericardial effusion appear among the contraindication associations and the top-ranked indication is a cardiac tumour

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Gleevec (imatinib mesylate) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=211ef2da-2868-4a77-8055-1cb2cd78e24b) |
| 2026-12-25 | PBS listing facts for Australia (counted over 20 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

