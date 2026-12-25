---
layout: default
title: Melphalan
parent: Model Prediction Only (L5)
nav_order: 456
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
monitor_inn: "Melphalan"
predicted_indications: ["female breast carcinoma", "rectum mucinous adenocarcinoma", "colon mucinous adenocarcinoma", "gallbladder mucinous adenocarcinoma", "cervical mucinous adenocarcinoma", "endometrial mucinous adenocarcinoma"]
description: "Melphalan: predicted new indication Female breast carcinoma (evidence level L5). In Australia: 1 PBS item (1 currently listed)"
---

# Melphalan
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Melphalan: Female breast carcinoma
{: .text-alpha }

## One-Sentence Summary

Melphalan is an oral alkylating chemotherapy agent, originally used for ovarian cancer and related ovarian tumours.
The TxGNN model predicts it may be effective for **gonadal germ cell tumour**,
with **7 clinical trials** (most of them small, early-phase or mixed-population studies) and **1 publication** (a 1964 pharmacology study of limited relevance) currently linked to this prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Female breast carcinoma |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 (see note below) |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

*Note on evidence level:* The compiled data assign L2, based on one completed Phase 2 trial (NCT00936936, n=64). That trial tests a multi-drug high-dose regimen, and the data compiled for this report do not confirm how much melphalan contributes. It is a single-arm-style investigational study, not a randomised controlled trial, so the evidence is weaker than L2 would normally imply.

## Why is This Prediction Reasonable?

Melphalan is a bifunctional nitrogen mustard alkylating agent. It forms DNA interstrand crosslinks and induces apoptosis in dividing cells. This description reflects the drug's general pharmacology. According to the Mechanism of Action section of the US FDA-approved prescribing information for melphalan: "Melphalan is an alkylating agent of the bischloroethylamine type. As a result, its cytotoxicity appears to be related to the extent of its interstrand cross-linking with DNA, probably by binding at the N 7 position of guanine." ([DailyMed: Evomela (melphalan) prescribing information, Acrotech Biopharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69f55869-dc11-408e-8fc7-47634269a52c), label version 2026-09-15; accessed 2026-11-19.)

Ovarian cancer and gonadal germ cell tumours both arise in the gonads, and germ cell tumours are generally highly sensitive to DNA-damaging chemotherapy. High-dose melphalan with autologous stem cell rescue is a rational salvage strategy for relapsed or poor-prognosis disease. The very high TxGNN score is consistent with this mechanism.

Other predictions in the same list (for example mucinous adenocarcinomas of the rectum, colon, gallbladder, cervix and endometrium) appear to be driven by shared histology rather than mechanism. They have no clinical or literature support and are not recommended for further pursuit at this stage.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00936936](https://clinicaltrials.gov/study/NCT00936936) | Phase 2 | Completed | 64 | Two cycles of high-dose chemotherapy (gemcitabine, docetaxel, melphalan, carboplatin, then ifosfamide, carboplatin, etoposide) in poor-prognosis relapsed germ-cell tumours; no outcome results in the compiled data |
| [NCT00003425](https://clinicaltrials.gov/study/NCT00003425) | Phase 1/2 | Completed | 25 | Escalating-dose melphalan with autologous stem cell support and amifostine cytoprotection in cancer patients |
| [NCT00060255](https://clinicaltrials.gov/study/NCT00060255) | Phase 2 | Completed | 451 | Eight high-dose chemotherapy regimens with autologous transplant in haematological malignancy and selected solid tumours; germ cell tumours are only a subset |
| [NCT00638898](https://clinicaltrials.gov/study/NCT00638898) | Phase 1 | Completed | 25 | Busulfan, melphalan and topotecan with autologous transplant in advanced and recurrent tumours; melphalan's individual contribution cannot be isolated |
| [NCT00536601](https://clinicaltrials.gov/study/NCT00536601) | N/A | Completed | 174 | High-dose chemotherapy regimens with or without total-body irradiation before autologous transplant in mixed haematological and solid tumours; low specificity |
| [NCT00002750](https://clinicaltrials.gov/study/NCT00002750) | Phase 1 | Completed | 6 | Intrathecal melphalan for neoplastic meningitis; different route and setting |
| [NCT00003926](https://clinicaltrials.gov/study/NCT00003926) | Phase 1 | Terminated | 13 | Amifostine as a chemoprotectant with autologous transplant in paediatric solid tumours; supportive-care focus, not melphalan efficacy |

No ANZCTR trial identifiers were available in the compiled data.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [14151951](https://pubmed.ncbi.nlm.nih.gov/14151951/) | 1964 | Pharmacology study | Acta Unio Int Contra Cancrum | Early work on hormonal and alkylating drug effects on pituitary follicle-stimulating function; no abstract available and little relevance to current clinical use |

For the related prediction of ovarian primitive germ cell tumour, the only publication is a single case report (PMID [9251739](https://pubmed.ncbi.nlm.nih.gov/9251739/), 1997) describing successful mega-dose chemotherapy with stem cell rescue in a 13-year-old with a metastatic ovarian primitive neuroectodermal tumour.

<!-- review:begin au-lt-20261225-melphalan-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Melphalan as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01704716](https://clinicaltrials.gov/study/NCT01704716) | High Risk Neuroblastoma Study 1 of SIOP-Europe (SIOPEN) | Phase 3 | Completed | 3569 | The John Hunter Children's Hospital · Sydney Children's Hospital | 2002-02-01 – 2025-01-30 |
| [NCT00689936](https://clinicaltrials.gov/study/NCT00689936) | Study to Determine Efficacy and Safety of Lenalidomide Plus Low-dose Dexamethasone Versus Melphalan, Prednisone, Thalidomide in Patients With Previous… | Phase 3 | Completed | 1623 | Royal Adelaide Hospital · Peter MacCallum Cancer Centre Divsion of Haematology Medical Oncology · Western Hospital and 14 more site(s) | 2008-08-21 – 2016-07-14 |
| [NCT01208766](https://clinicaltrials.gov/study/NCT01208766) | Study to Compare VMP With HDM Followed by VRD Consolidation and Lenalidomide Maintenance in Patients With Newly Diagnosed Multiple Myeloma | Phase 3 | Completed | 1503 | AU-Brisbane-PAH · AU-Canberra-CANBERRAHOSPITAL · AU-Melbourne-ALFRED and 4 more site(s) | 2011-01 – 2025-01 |
| [NCT00020566](https://clinicaltrials.gov/study/NCT00020566) | Combination Chemotherapy With or Without Peripheral Stem Cell Transplantation, Radiation Therapy, and/or Surgery in Treating Patients With Ewing's Sar… | Phase 3 | Unknown | 1200 | Children's Hospital at Westmead · Royal Children's Hospital · Women's and Children's Hospital and 1 more site(s) | 2001-02 |
| [NCT01818752](https://clinicaltrials.gov/study/NCT01818752) | Phase 3 Study of Carfilzomib, Melphalan, Prednisone vs Bortezomib, Melphalan, Prednisone in Newly Diagnosed Multiple Myeloma | Phase 3 | Completed | 955 | Royal Prince Alfred Hospital · St. Vincent's Hospital Sydney · Central Coast Local Health District and 7 more site(s) | 2013-07-08 – 2016-11-04 |
| [NCT04221035](https://clinicaltrials.gov/study/NCT04221035) | High-Risk Neuroblastoma Study 2 of SIOP-Europa-Neuroblastoma (SIOPEN) | Phase 3 | Recruiting | 800 | Sydney children Hospital · Children's Cancer Centre, Monash Children's Hospital · Oncology/Haematology Department, Perth Children's Hospital and 3 more site(s) | 2019-11-05 – 2032-11 |
| [NCT07735637](https://clinicaltrials.gov/study/NCT07735637) | A Phase III, Multicentre Study to Evaluate Consolidation Treatment With AZD0120 Compared With ASCT, in Participants With Newly Diagnosed Multiple Myel… | Phase 3 | Recruiting | 750 | Research Site | 2026-09-24 – 2039-11-17 |
| [NCT02195479](https://clinicaltrials.gov/study/NCT02195479) | A Study of Combination of Daratumumab and Velcade (Bortezomib) Melphalan-Prednisone (DVMP) Compared to Velcade Melphalan-Prednisone (VMP) in Participa… | Phase 3 | Completed | 706 | Adelaide · Bendigo · Camperdown and 6 more site(s) | 2014-12-09 – 2024-08-07 |
| [NCT00567567](https://clinicaltrials.gov/study/NCT00567567) | Comparing Two Different Myeloablation Therapies in Treating Young Patients Who Are Undergoing a Stem Cell Transplant for High-Risk Neuroblastoma | Phase 3 | Completed | 665 | The Children's Hospital at Westmead · Westmead Hospital · Royal Brisbane and Women's Hospital and 2 more site(s) | 2007-11-05 – 2022-03-31 |
| [NCT00137995](https://clinicaltrials.gov/study/NCT00137995) | R-ICE Versus R-DHAP in Patients Aged 18-65 With Relapse Diffuse Large B-cell Lymphoma | Phase 3 | Completed | 481 | Australian leukemia and lymphoma group | 2003-06 – 2008-10 |
| [NCT06172296](https://clinicaltrials.gov/study/NCT06172296) | Dinutuximab With Chemotherapy, Surgery and Stem Cell Transplantation for the Treatment of Children With Newly Diagnosed High Risk Neuroblastoma | Phase 3 | Recruiting | 478 | Sydney Children's Hospital · The Children's Hospital at Westmead · Queensland Children's Hospital and 2 more site(s) | 2024-04-19 – 2029-12-31 |
| [NCT00005589](https://clinicaltrials.gov/study/NCT00005589) | Combination Chemotherapy Plus Peripheral Stem Cell Transplantation With or Without Rituximab in Treating Patients With Relapsed Non-Hodgkin's Lymphoma | Phase 3 | Completed | 460 | Sydney Cancer Centre at Royal Prince Alfred Hospital · Westmead Institute for Cancer Research at Westmead Hospital · Royal Brisbane and Women's Hospital and 5 more site(s) | 1999-10 – 2013-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 24 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-melphalan-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2547C | Alkeran | Melphalan | Tablet 2 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

Only an oral tablet is registered. High-dose melphalan regimens with stem cell rescue, as used in the trials above, are typically given intravenously, so route compatibility with the registered product has not been established.

<!-- review:begin au-lf-20261225-melphalan-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Melphalan the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 2 mg | 1 |
| Brand listed on the PBS | Alkeran | 1 |
| Ingredient(s) | Melphalan | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-melphalan-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (alkylating agent, nitrogen mustard class) |
| Emetogenicity Classification | Please refer to the Product Information (PI) |
| Monitoring Items | Full blood count with differential, renal function, liver function |
| Handling Protection | Must follow cytotoxic drug handling regulations |

## Safety Considerations

- **Disease-level contraindication signals (knowledge graph, not label text):** The knowledge graph links melphalan with kidney disease, thrombocytopenia, anaemia (including macrocytic and haemolytic anaemia), leukopenia, neutropenia (including congenital forms), agranulocytosis, interstitial lung disease, pulmonary fibrosis, drug-induced liver injury and vasculitis. These come from graph edges and should be verified against the PI.
- **Drug Interactions (100 recorded; main examples):**
  - Moderate: amphotericin B (conventional, lipid complex, cholesteryl sulfate and liposomal formulations)
  - Minor: cimetidine, levofloxacin, zinc sulfate, zinc gluconate
  - Unknown severity: lansoprazole, omeprazole, pantoprazole, famotidine, dolasetron, granisetron, aspirin, morphine, metformin, vancomycin, prednisone, simvastatin

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications, as label-based safety data were not available.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The mechanistic rationale is plausible and the prediction score is high, but the supporting evidence is thin. The key Phase 2 trial uses a multi-drug regimen with no results available in the compiled data, the other trials are small or mixed-population, and the single publication is a 1964 pharmacology study. Melphalan carries significant myelosuppression risk, and the registered Australian product is an oral tablet whereas the supporting studies used high-dose regimens with stem cell rescue. This is best treated as a research question rather than a candidate ready for clinical adoption.

**To proceed, the following is needed:**
- Published results from NCT00936936, and clarification of melphalan's specific contribution within that regimen
- Retrospective or registry data on melphalan in relapsed germ cell tumours, with efficacy and toxicity outcomes
- Mechanism of action data from DrugBank
- TGA Product Information warnings and contraindications (a blocking data gap for safety screening), including the approved indication text for ARTG 2547C
- Assessment of route and formulation compatibility (oral tablet versus intravenous high-dose use)
- A safety monitoring plan covering myelosuppression, renal impairment and pulmonary toxicity, and confirmation of stem cell rescue capability if high-dose use is considered

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-20 | "Detailed mechanism of action data were not available in the compiled data, so this description reflects the drug's general pharmacology" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Evomela (melphalan) prescribing information, Acrotech Biopharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69f55869-dc11-408e-8fc7-47634269a52c) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

