---
layout: default
title: Etoposide
parent: Model Prediction Only (L5)
nav_order: 277
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Etoposide"
predicted_indications: ["well-differentiated fetal adenocarcinoma of the lung", "primary pulmonary lymphoma", "pulmonary blastoma", "Ewing sarcoma", "botryoid-type embryonal rhabdomyosarcoma of the vagina", "rhabdomyosarcoma (disease)", "embryonal extrahepatic bile duct rhabdomyosarcoma", "parameningeal embryonal rhabdomyosarcoma", "extrahepatic bile duct rhabdomyosarcoma", "prostate embryonal rhabdomyosarcoma"]
description: "Etoposide: predicted new indication Well-differentiated fetal adenocarcinoma of the lung (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Etoposide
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

## Etoposide: Well-differentiated fetal adenocarcinoma of the lung
{: .text-alpha }

## One-Sentence Summary

Etoposide is a topoisomerase II inhibitor chemotherapy originally used for small cell lung carcinoma and testicular germ cell tumours (including seminoma, teratoma and yolk sac tumour).
The TxGNN model predicts it may be effective for **Ewing sarcoma**, with **34 registered clinical trials** and **20 publications** linked to this prediction, including several randomised phase 3 trials.
Etoposide with ifosfamide is already part of standard Ewing sarcoma regimens internationally, so this prediction largely validates existing practice rather than identifying a new use.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Well-differentiated fetal adenocarcinoma of the lung |
| TxGNN Prediction Score | 0.9994 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for etoposide: "Etoposide causes the induction of DNA strand breaks by an interaction with DNA-topoisomerase II or the formation of free radicals, leading to cell cycle arrest, primarily at the G2 stage of the cell cycle, and cell death." ([DailyMed: Avopef (etoposide) prescribing information, AVYXA Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=acc1e443-ef7b-486f-a638-710a20e81059), label version 2026-10-07; accessed 2026-11-19.) Etoposide is well known as a topoisomerase II inhibitor, which causes DNA strand breaks and cell death in rapidly dividing cells. This is consistent with its established activity in small cell lung carcinoma and germ cell tumours.

Ewing sarcoma is an aggressive bone and soft tissue cancer of children, adolescents and young adults. Published work notes that it is highly sensitive to genotoxic agents such as etoposide. Ifosfamide plus etoposide is a long-established part of Ewing sarcoma chemotherapy, typically alternating with vincristine, doxorubicin and cyclophosphamide (VDC/IE). A randomised trial in the *New England Journal of Medicine* (2003) showed that adding ifosfamide and etoposide to standard chemotherapy improved outcomes in newly diagnosed disease.

Other lower-ranked predictions in the data (for example pulmonary blastoma and various rhabdomyosarcoma subtypes) are also plausible but rest on far weaker evidence. Rhabdomyosarcoma (rank 6) also has an L1 evidence label, but etoposide's contribution cannot be separated from combination regimens. This report focuses on the top-evidence candidate, Ewing sarcoma.

---

## Clinical Trial Evidence

Many registered trials include etoposide-containing regimens. The most relevant are listed below. In nearly all of them, etoposide is one component of a multi-drug regimen, so its individual contribution cannot be isolated.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00020566](https://clinicaltrials.gov/study/NCT00020566) | Phase 3 | Unknown | 1200 | EURO-E.W.I.N.G.99: randomised chemotherapy, radiotherapy and stem cell transplant strategies in Ewing sarcoma |
| [NCT00006734](https://clinicaltrials.gov/study/NCT00006734) | Phase 3 | Completed | 587 | Chemotherapy intensification through interval compression in Ewing sarcoma and related tumours |
| [NCT01231906](https://clinicaltrials.gov/study/NCT01231906) | Phase 3 | Completed | 642 | Adding vincristine-topotecan-cyclophosphamide to standard five-drug chemotherapy (including etoposide) in non-metastatic disease |
| [NCT02306161](https://clinicaltrials.gov/study/NCT02306161) | Phase 3 | Active, not recruiting | 312 | Ganitumab added to multi-agent chemotherapy (including etoposide) in metastatic Ewing sarcoma |
| [NCT02063022](https://clinicaltrials.gov/study/NCT02063022) | Phase 3 | Completed | 278 | Dose intensification versus standard treatment in non-metastatic Ewing sarcoma |
| [NCT00002516](https://clinicaltrials.gov/study/NCT00002516) | Phase 3 | Unknown | Not reported | EICESS 92: randomised comparison of combination chemotherapy regimens plus surgery and radiotherapy |
| [NCT02727387](https://clinicaltrials.gov/study/NCT02727387) | Phase 2 | Completed | 155 | High-dose chemotherapy, radiotherapy and consolidation in metastatic Ewing sarcoma |
| [NCT01864109](https://clinicaltrials.gov/study/NCT01864109) | Phase 2 | Active, not recruiting | 83 | Irinotecan and temozolomide added to high-dose alkylator-based therapy in newly diagnosed Ewing sarcoma |
| [NCT00002466](https://clinicaltrials.gov/study/NCT00002466) | Phase 2 | Completed | Not reported | Cyclophosphamide, doxorubicin, vincristine, etoposide and ifosfamide followed by resection and radiotherapy |
| [NCT00014313](https://clinicaltrials.gov/study/NCT00014313) | Phase 2 | Terminated | 3 | Weekly cisplatin with oral etoposide in metastatic Ewing sarcoma/PNET; terminated early |

Trial counts and details are drawn from the data compiled for this report; several additional smaller or terminated trials are not listed here.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [12594313](https://pubmed.ncbi.nlm.nih.gov/12594313/) | 2003 | RCT | N Engl J Med | Adding ifosfamide and etoposide to standard chemotherapy in newly diagnosed Ewing sarcoma/PNET of bone |
| [36522207](https://pubmed.ncbi.nlm.nih.gov/36522207/) | 2022 | RCT (Phase 3) | Lancet | EE2012: comparison of two chemotherapy regimens in newly diagnosed Ewing sarcoma |
| [23091096](https://pubmed.ncbi.nlm.nih.gov/23091096/) | 2012 | RCT | J Clin Oncol | Interval-compressed chemotherapy (alternating VDC and ifosfamide-etoposide) in localised Ewing sarcoma |
| [36669140](https://pubmed.ncbi.nlm.nih.gov/36669140/) | 2023 | RCT (Phase 3) | J Clin Oncol | Ganitumab with interval-compressed chemotherapy in metastatic Ewing sarcoma |
| [31952545](https://pubmed.ncbi.nlm.nih.gov/31952545/) | 2020 | RCT protocol | Trials | Euro Ewing 2012 international randomised trial protocol |
| [37403815](https://pubmed.ncbi.nlm.nih.gov/37403815/) | 2023 | Consensus guideline | Cancer | National Ewing Sarcoma Tumor Board consensus recommendations |
| [39713774](https://pubmed.ncbi.nlm.nih.gov/39713774/) | 2024 | Retrospective analysis | Sarcoma | Oral etoposide in 33 adolescent and adult patients with relapsed or refractory Ewing sarcoma at Peter MacCallum Cancer Centre (Australia) |
| [26304893](https://pubmed.ncbi.nlm.nih.gov/26304893/) | 2015 | Review | J Clin Oncol | Current management of Ewing sarcoma and future collaborative approaches |
| [20152770](https://pubmed.ncbi.nlm.nih.gov/20152770/) | 2010 | Review | Lancet Oncol | Overview of Ewing sarcoma treatment and outcomes |
| [29513652](https://pubmed.ncbi.nlm.nih.gov/29513652/) | 2018 | Preclinical | Nature | EWS-FLI1 causes R-loops and blocks BRCA1 repair, helping explain Ewing sarcoma's sensitivity to etoposide |

---

<!-- review:begin au-lt-20261225-etoposide-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Etoposide as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01117441](https://clinicaltrials.gov/study/NCT01117441) | International Collaborative Treatment Protocol For Children And Adolescents With Acute Lymphoblastic Leukemia | Phase 3 | Completed | 6136 | The Sydney Children's Hospital, Centre for Children's Cancer and Blood Disorders · The Children's Hospital at Westmead, Department of Oncology | 2010-06 – 2021-12-31 |
| [NCT02883049](https://clinicaltrials.gov/study/NCT02883049) | Combination Chemotherapy in Treating Young Patients With Newly Diagnosed High-Risk B Acute Lymphoblastic Leukemia and Ph-Like TKI Sensitive Mutations | Phase 3 | Completed | 5949 | John Hunter Children's Hospital · Royal Brisbane and Women's Hospital · Royal Children's Hospital-Brisbane and 6 more site(s) | 2012-02-29 – 2026-03-31 |
| [NCT03643276](https://clinicaltrials.gov/study/NCT03643276) | Treatment Protocol for Children and Adolescents With Acute Lymphoblastic Leukemia - AIEOP-BFM ALL 2017 | Phase 3 | Recruiting | 5000 | Sydney Children's Hospital · The Children's Hospital at Westmead | 2018-07-15 – 2028-07-14 |
| [NCT01704716](https://clinicaltrials.gov/study/NCT01704716) | High Risk Neuroblastoma Study 1 of SIOP-Europe (SIOPEN) | Phase 3 | Completed | 3569 | The John Hunter Children's Hospital · Sydney Children's Hospital | 2002-02-01 – 2025-01-30 |
| [NCT00002823](https://clinicaltrials.gov/study/NCT00002823) | Combination Chemotherapy Compared With No Treatment Following Surgery in Treating Patients With Non-small Cell Lung Cancer | Phase 3 | Completed | 3300 | South Eastern Sydney Area Health Service · Royal Adelaide Hospital · Peter MacCallum Cancer Institute and 3 more site(s) | 1995-02 |
| [NCT00002611](https://clinicaltrials.gov/study/NCT00002611) | Combination Chemotherapy Alone or With Radiation Therapy in Treating Children With Kidney Cancer | Phase 3 | Completed | 3031 | Sydney Children's Hospital · Children's Hospital at Westmead · Royal Children's Hospital and 2 more site(s) | 1995-07 – 2003-08 |
| [NCT01949129](https://clinicaltrials.gov/study/NCT01949129) | Allogeneic Stem Cell Transplantation for Children and Adolescents With Acute Lymphoblastic Leukaemia | Phase 2/3 | Active Not Recruiting | 1800 | Children's Cancer Centre The Royal Children's Hospital · Princess Margaret Hospital for Children · Sydney Children's Hospital and 2 more site(s) | 2013-04 – 2030-06-01 |
| [NCT03067181](https://clinicaltrials.gov/study/NCT03067181) | Active Surveillance, Bleomycin, Etoposide, Carboplatin or Cisplatin in Treating Pediatric and Adult Patients With Germ Cell Tumors | Phase 3 | Recruiting | 1780 | John Hunter Children's Hospital · Sydney Children's Hospital · The Children's Hospital at Westmead and 5 more site(s) | 2017-05-25 – 2027-06-30 |
| [NCT00025259](https://clinicaltrials.gov/study/NCT00025259) | Chemotherapy With or Without Additional Chemotherapy and/or Radiation Therapy in Treating Children With Newly Diagnosed Hodgkin's Disease | Phase 3 | Completed | 1734 | Royal Brisbane and Women's Hospital · Women's and Children's Hospital-Adelaide · Princess Margaret Hospital for Children | 2002-09 |
| [NCT06401330](https://clinicaltrials.gov/study/NCT06401330) | A Study Using Risk Factors to Determine Treatment for Children With Favorable Histology Wilms Tumors (FHWT) | Phase 3 | Recruiting | 1656 | Queensland Children's Hospital | 2025-04-15 – 2031-02-13 |
| [NCT01371981](https://clinicaltrials.gov/study/NCT01371981) | Bortezomib and Sorafenib Tosylate in Treating Patients With Newly Diagnosed Acute Myeloid Leukemia | Phase 3 | Completed | 1645 | John Hunter Children's Hospital · Sydney Children's Hospital · The Children's Hospital at Westmead and 5 more site(s) | 2011-07-06 – 2026-03-31 |
| [NCT04293562](https://clinicaltrials.gov/study/NCT04293562) | A Study to Compare Standard Chemotherapy to Therapy With CPX-351 and/or Gilteritinib for Patients With Newly Diagnosed AML With or Without FLT3 Mutati… | Phase 3 | Active Not Recruiting | 1400 | Sydney Children's Hospital · The Children's Hospital at Westmead · Queensland Children's Hospital and 1 more site(s) | 2020-07-21 – 2029-03-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 140 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-etoposide-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1389D | Vepesid | Etoposide | Capsule 100 mg | Valid |
| 1396L | Vepesid | Etoposide | Capsule 50 mg | Valid |
| 4428C | Etoposide Ebewe | Etoposide | Solution for I.V. infusion 100 mg in 5 mL | Valid |
| 7237X | Etoposide Ebewe | Etoposide | Solution for I.V. infusion 100 mg in 5 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the table above are oral capsules and injections; the table shows the current PBS Schedule status of each.

<!-- review:begin au-lic-20261117-etoposide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Only one ARTG entry (oral capsule) was identified. Intravenous etoposide products were not captured in the data, so availability of other formulations should be checked against the ARTG." Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-etoposide-1 -->

---

<!-- review:begin au-lf-20261225-etoposide-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Etoposide the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Solution for I.V. infusion 100 mg in 5 mL | 2 |
| Form and strength | Capsule 100 mg | 1 |
| Form and strength | Capsule 50 mg | 1 |
| Brand listed on the PBS | Vepesid | 2 |
| Brand listed on the PBS | Etoposide Ebewe | 2 |
| Ingredient(s) | Etoposide | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-etoposide-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (topoisomerase II inhibitor, epipodophyllotoxin class) |
| Myelosuppression Risk | High. Neutropenia, leukopenia, thrombocytopenia and anaemia are listed as contraindicated or high-risk conditions in the knowledge graph |
| Emetogenicity Classification | Low to moderate (oral and intravenous administration may differ; check the Product Information) |
| Monitoring Items | Full blood count with differential, liver and renal function, electrolytes |
| Handling Protection | Must follow cytotoxic drug handling regulations |

Please refer to the Product Information (PI) warnings and precautions for definitive guidance.

---

## Safety Considerations

No label-based warnings or contraindications were available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for formal safety information.

- **Knowledge-graph contraindication signals** (not label text): thrombocytopenia, neutropenia, agranulocytosis, anaemia, leukopenia, interstitial lung disease, pulmonary fibrosis, impaired renal function, acidosis and metabolic acidosis, and drug-induced liver injury.
- **Secondary malignancy**: the evidence compiled notes a risk of secondary leukaemia with epipodophyllotoxins.
- **Drug interactions**: 100 interactions were identified. Those rated Moderate include aprepitant, rolapitant, metronidazole, tinidazole, eliglustat, rosuvastatin and simvastatin. Levofloxacin is rated Minor. Others (for example cimetidine, doxycycline, amphotericin B, morphine and pantoprazole) have no assigned severity. The full list should be reviewed for each patient.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Multiple randomised phase 3 trials and publications support etoposide-containing regimens (with ifosfamide) in Ewing sarcoma, and this use is already recognised in consensus guidelines. It is better viewed as validation of existing practice than as a novel repurposing. Etoposide's effect cannot be isolated from the combination regimens, and it carries significant myelosuppression and secondary malignancy risks.

**To proceed, the following is needed:**
- Confirmation of the Australian approved indications, as the ARTG indication text for Vepesid was not available and the Ewing sarcoma use may be off-label
- Review of intravenous etoposide products on the ARTG (the PBS data list oral capsules and an intravenous infusion solution)
- Mechanism of action data and Product Information warnings and contraindications (both are data gaps)
- A myelosuppression and secondary malignancy monitoring plan, plus interaction management
- Review against local paediatric and adolescent/young adult sarcoma protocols and Australian practice data, such as the Peter MacCallum oral etoposide series

<!-- review:begin au-lic-20261124b-etoposide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "on the ARTG, since only an oral capsule was identified" Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-etoposide-1 -->

**Other predictions:** All other predicted indications in the data (pulmonary blastoma, primary pulmonary lymphoma, and rhabdomyosarcoma subtypes) should be treated as **Hold** or research questions. Evidence for them is limited to case reports, indirect literature or model scores alone. Rhabdomyosarcoma overall has trial support but is also confounded by combination regimens.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: dosage forms updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Avopef (etoposide) prescribing information, AVYXA Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=acc1e443-ef7b-486f-a638-710a20e81059) |
| 2026-11-24 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

