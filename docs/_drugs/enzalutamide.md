---
layout: default
title: Enzalutamide
parent: Model Prediction Only (L5)
nav_order: 256
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
monitor_inn: "Enzalutamide"
predicted_indications: ["prostate leiomyoma", "Brenner tumor", "fibroma of prostate", "benign reproductive system neoplasm", "benign prostate phyllodes tumor"]
description: "Enzalutamide: predicted new indication Prostate leiomyoma (evidence level L5). In Australia: 3 PBS items (3 currently listed)"
---

# Enzalutamide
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

## Enzalutamide: Prostate leiomyoma
{: .text-alpha }

## One-Sentence Summary

Enzalutamide is an androgen receptor inhibitor originally used to treat prostate cancer.
The TxGNN model's top-ranked prediction with substantive evidence is **Prostate leiomyoma** (score 0.9957), with **36 clinical trials** and **20 publications** supporting this direction.
This is effectively an on-label use rather than true repurposing, so it validates the model rather than revealing a new indication.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Prostate leiomyoma |
| TxGNN Prediction Score | 0.9957 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (3 of 3 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 3 (valid: 3) |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for enzalutamide: "Enzalutamide is an androgen receptor inhibitor that acts on different steps in the androgen receptor signaling pathway. Enzalutamide has been shown to competitively inhibit androgen binding to androgen receptors; and consequently, inhibits nuclear translocation of androgen receptors and their interaction with DNA." ([DailyMed: Xtandi (enzalutamide) prescribing information, Astellas Pharma US, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b129fdc9-1d8e-425c-a5a9-8a2ed36dfbdf), label version 2026-07-28; accessed 2026-11-19.) From the trial and literature records, enzalutamide is a second-generation androgen receptor (AR) antagonist. It blocks androgen binding to the receptor, prevents nuclear translocation of the receptor, and blocks receptor binding to DNA.

"Prostate neoplasm" is the broader category that contains prostate cancer, the drug's established indication. The high prediction score therefore reflects ontology proximity to the approved use. Phase 3 trials support enzalutamide across the prostate cancer disease spectrum: metastatic hormone-sensitive disease (ARCHES), non-metastatic castration-resistant disease (PROSPER), post-chemotherapy metastatic castration-resistant disease (AFFIRM) and biochemically recurrent disease (EMBARK).

Several other high-scoring predictions are rare or benign prostate tumours (fibroma of prostate, benign prostate phyllodes tumour) or unrelated conditions (Brenner tumour). These have no trial or literature evidence, and no androgen receptor dependency has been shown. Their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, so they should not be pursued without new evidence.

---

## Clinical Trial Evidence

Trials registered for prostate neoplasm (up to 10 most relevant shown; the full set contains 36 trials):

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02446405](https://clinicaltrials.gov/study/NCT02446405) (ENZAMET) | Phase 3 | Active, not recruiting | 1125 | Enzalutamide vs conventional non-steroidal antiandrogen with first-line ADT in metastatic prostate cancer. Led in part by Australian investigators. |
| [NCT06551324](https://clinicaltrials.gov/study/NCT06551324) (MEVPRO-1) | Phase 3 | Active, not recruiting | 600 | Mevrometostat plus enzalutamide vs enzalutamide or docetaxel in mCRPC after abiraterone |
| [NCT02987543](https://clinicaltrials.gov/study/NCT02987543) (PROfound) | Phase 3 | Completed | 387 | Olaparib vs enzalutamide or abiraterone in mCRPC with HRR gene mutations |
| [NCT03834493](https://clinicaltrials.gov/study/NCT03834493) (KEYNOTE-641) | Phase 3 | Terminated | 1244 | Pembrolizumab plus enzalutamide vs placebo plus enzalutamide in mCRPC |
| [NCT06136624](https://clinicaltrials.gov/study/NCT06136624) (OMAHA-003) | Phase 3 | Recruiting | 1310 | Opevesostat vs abiraterone or enzalutamide in mCRPC after prior NHA and taxane |
| [NCT06496581](https://clinicaltrials.gov/study/NCT06496581) (PEACE-6) | Phase 3 | Recruiting | 500 | Standard of care with or without 177Lu-PSMA-617 in de novo mHSPC. Enzalutamide is background therapy. |
| [NCT05393791](https://clinicaltrials.gov/study/NCT05393791) (ANZadapt) | Phase 2 | Recruiting | 168 | Adaptive vs continuous abiraterone or enzalutamide in mCRPC (Australia and New Zealand) |
| [NCT07512076](https://clinicaltrials.gov/study/NCT07512076) | Phase 2 | Not yet recruiting | 26 | Enzalutamide dose optimisation in elderly patients with advanced prostate cancer |
| [NCT03641560](https://clinicaltrials.gov/study/NCT03641560) | Phase 4 | Completed | 52 | Safety and efficacy of enzalutamide in Indian patients with post-docetaxel mCRPC |
| [NCT07751133](https://clinicaltrials.gov/study/NCT07751133) | Phase 3 | Recruiting | 1500 | Reduced-dose vs standard-dose ARPI in metastatic prostate cancer (overall survival non-inferiority) |

No ANZCTR identifiers were included in the data compiled for this report. ENZAMET and ANZadapt have Australian involvement, so ANZCTR cross-registration should be checked.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31329516](https://pubmed.ncbi.nlm.nih.gov/31329516/) | 2019 | RCT | J Clin Oncol | ARCHES: enzalutamide plus ADT in metastatic hormone-sensitive prostate cancer |
| [29949494](https://pubmed.ncbi.nlm.nih.gov/29949494/) | 2018 | RCT | N Engl J Med | Enzalutamide delayed metastasis in non-metastatic castration-resistant prostate cancer |
| [22894553](https://pubmed.ncbi.nlm.nih.gov/22894553/) | 2012 | RCT | N Engl J Med | AFFIRM: increased survival with enzalutamide after chemotherapy |
| [41124201](https://pubmed.ncbi.nlm.nih.gov/41124201/) | 2026 | RCT | N Engl J Med | EMBARK: improved survival with enzalutamide in biochemically recurrent prostate cancer |
| [42223064](https://pubmed.ncbi.nlm.nih.gov/42223064/) | 2026 | RCT | N Engl J Med | PARP inhibitor plus androgen-signalling inhibition plus ADT in metastatic prostate cancer |
| [41633900](https://pubmed.ncbi.nlm.nih.gov/41633900/) | 2026 | Post hoc analysis | Eur Urol | ARCHES 5-year survival with enzalutamide plus ADT |
| [40439959](https://pubmed.ncbi.nlm.nih.gov/40439959/) | 2025 | Comparative analysis | Adv Ther | Overall survival with apalutamide vs enzalutamide in mCSPC |
| [32534790](https://pubmed.ncbi.nlm.nih.gov/32534790/) | 2020 | Review | Trends Cancer | Treatment advances in advanced prostate cancer |
| [39275993](https://pubmed.ncbi.nlm.nih.gov/39275993/) | 2024 | Review | Expert Rev Anticancer Ther | Current uses and resistance mechanisms of enzalutamide |
| [38859590](https://pubmed.ncbi.nlm.nih.gov/38859590/) | 2024 | Preclinical | Adv Sci | Enzalutamide sensitises CRPC cells to copper-mediated cell death |

---

<!-- review:begin au-lt-20261225-enzalutamide-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Enzalutamide as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01995513](https://clinicaltrials.gov/study/NCT01995513) | Safety Study of Continued Enzalutamide Treatment In Prostate Cancer Patients | Phase 4 | Completed | 509 | Border Medical Oncology Research Unit · Ramsay Health Care Australia Pty Ltd · Regional Imaging Border and 31 more site(s) | 2013-10-22 – 2022-08-31 |
| [NCT01977651](https://clinicaltrials.gov/study/NCT01977651) | A Study to Evaluate the Potential Increased Risk of Seizures Among Metastatic Castration-Resistant Prostate Cancer (mCRPC) Patients Treated With Enzal… | Phase 4 | Completed | 424 | Site AU61012 · Site AU61005 · Site AU61011 and 4 more site(s) | 2013-09-25 – 2019-01-11 |
| [NCT06120491](https://clinicaltrials.gov/study/NCT06120491) | Saruparib (AZD5305) vs Placebo in Men With Metastatic Castration-Sensitive Prostate Cancer Receiving Physician's Choice New Hormonal Agents | Phase 3 | Active Not Recruiting | 1898 | Research Site | 2023-11-21 – 2031-04-30 |
| [NCT01212991](https://clinicaltrials.gov/study/NCT01212991) | A Safety and Efficacy Study of Oral MDV3100 in Chemotherapy-Naive Patients With Progressive Metastatic Prostate Cancer | Phase 3 | Completed | 1717 | Concord Repatriation General Hospital · St George Private Hospital · Lismore Base Hospital, Lismore Cancer Care and Haematology Unit and 38 more site(s) | 2010-09-16 – 2019-02-14 |
| [NCT02003924](https://clinicaltrials.gov/study/NCT02003924) | Safety and Efficacy Study of Enzalutamide in Patients With Nonmetastatic Castration-Resistant Prostate Cancer | Phase 3 | Completed | 1401 | The Canberra Hospital · Border Medical Oncology Research Unit · The Border Cancer Hospital Dispensary and 35 more site(s) | 2013-10-31 – 2025-11-28 |
| [NCT06136650](https://clinicaltrials.gov/study/NCT06136650) | A Study of Opevesostat (MK-5684) Versus Alternative Next-generation Hormonal Agent (NHA) in Metastatic Castration-resistant Prostate Cancer (mCRPC) Po… | Phase 3 | Recruiting | 1314 | Macquarie University-MQ Health Clinical Trials Unit ( Site 0214) · Westmead Hospital ( Site 0212) · Royal Brisbane and Women's Hospital-Medical Oncology Clinical Trials Unit, Cancer Care Services ( Site 0211) and 2 more site(s) | 2023-12-18 – 2030-12-02 |
| [NCT06136624](https://clinicaltrials.gov/study/NCT06136624) | Study of Opevesostat (MK-5684) Versus Alternative NHA in mCRPC (MK-5684-003) | Phase 3 | Recruiting | 1310 | Dubbo Hospital ( Site 0235) · Macquarie University-MQ Health Clinical Trials Unit ( Site 0234) · Westmead Hospital ( Site 0232) and 2 more site(s) | 2023-12-31 – 2030-03-29 |
| [NCT04191096](https://clinicaltrials.gov/study/NCT04191096) | Efficacy and Safety of Pembrolizumab (MK-3475) Plus Enzalutamide Plus Androgen Deprivation Therapy (ADT) Versus Placebo Plus Enzalutamide Plus ADT in… | Phase 3 | Terminated | 1251 | Chris OBrien Lifehouse ( Site 0300) · Port Macquarie Base Hospital ( Site 0301) · Riverina Cancer Care Center ( Site 0302) and 6 more site(s) | 2020-02-12 – 2026-04-08 |
| [NCT03834493](https://clinicaltrials.gov/study/NCT03834493) | Study of Pembrolizumab (MK-3475) Plus Enzalutamide Versus Placebo Plus Enzalutamide in Participants With Metastatic Castration-resistant Prostate Canc… | Phase 3 | Terminated | 1244 | St. Vincent's Hospital ( Site 0158) · St George Hospital ( Site 0157) · Macquarie University ( Site 0151) and 7 more site(s) | 2019-07-28 – 2026-06-08 |
| [NCT00974311](https://clinicaltrials.gov/study/NCT00974311) | Safety and Efficacy Study of MDV3100 in Patients With Castration-Resistant Prostate Cancer Who Have Been Previously Treated With Docetaxel-based Chemo… | Phase 3 | Completed | 1199 | North Coast Cancer Institute · Sydney Cancer Centre · Mid North Coast Diagnostic Imaging and 26 more site(s) | 2009-09-30 – 2017-11-02 |
| [NCT02677896](https://clinicaltrials.gov/study/NCT02677896) | A Study of Enzalutamide Plus Androgen Deprivation Therapy (ADT) Versus Placebo Plus ADT in Patients With Metastatic Hormone Sensitive Prostate Cancer… | Phase 3 | Completed | 1150 | Site AU61016 · Site AU61007 · Site AU61006 and 7 more site(s) | 2016-03-09 – 2024-07-31 |
| [NCT02446405](https://clinicaltrials.gov/study/NCT02446405) | Enzalutamide in First Line Androgen Deprivation Therapy for Metastatic Prostate Cancer | Phase 3 | Active Not Recruiting | 1125 | Chris O'Brien Lifehouse · Coffs Harbour Health Campus · Concord Cancer Centre - Concord Repatriation General Hospital and 35 more site(s) | 2014-03 – 2027-06-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 54 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-enzalutamide-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10174L | Xtandi | Enzalutamide | Capsule 40 mg | Valid |
| 13118K | Xtandi | Enzalutamide | Capsule 40 mg | Valid |
| 13353T | Xtandi | Enzalutamide | Capsule 40 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-enzalutamide-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Enzalutamide the data hold 3 PBS item(s): 3 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 40 mg | 3 |
| Brand listed on the PBS | Xtandi | 3 |
| Ingredient(s) | Enzalutamide | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 3 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-enzalutamide-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted hormonal therapy (androgen receptor inhibitor), not a conventional cytotoxic |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Please refer to the PI. Seizure risk, falls and fatigue should be considered clinically. |
| Handling Protection | Please refer to the PI and local handling policies |

---

## Safety Considerations

Label warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for these.

- **Drug Interactions**: 100 interactions were listed, mainly moderate. The major-level interactions identified were:
  - Bupropion
  - Dolasetron
  - Eliglustat

  Moderate interactions include famotidine, rabeprazole, omeprazole, hydrocortisone, dexamethasone, clarithromycin, aprepitant, loperamide, saxagliptin, linagliptin and empagliflozin. Enzalutamide is known to be a strong CYP3A4 inducer and also affects CYP2C8, so a full medication review is needed before use.
- **Clinical considerations from the evidence review**: seizure risk, falls and fatigue, and caution in elderly patients. For the benign prostate neoplasm prediction, sexual dysfunction would also need assessment, as safety in that population has not been evaluated.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails** (for prostate neoplasm, as on-label prostate cancer use). **Hold** for all other predicted indications (susceptibility label, prostate leiomyoma, Brenner tumour, prostate fibroma, benign and malignant phyllodes tumours).

**Rationale:**
- Multiple large Phase 3 RCTs support enzalutamide across prostate cancer disease states, and it is already marketed in Australia as Xtandi. The prediction confirms existing use rather than identifying a new indication.
- The novel predictions have no clinical or literature evidence, and a mechanistic link is not established.

**To proceed, the following is needed:**
- Mechanism of action data to be retrieved (DrugBank)
- Product Information warnings and contraindications to be retrieved from the TGA, since the safety screening could not be completed
- The approved indication text for ARTG 10174L, for comparison with the predicted indication
- Confirmation of the ARTG entry count (the PBS data list several Xtandi items and do not show ARTG registration status)
- A safety monitoring plan for elderly patients and those on interacting medicines
- For any novel indication (such as benign prostate neoplasms), preclinical or early-phase evidence of androgen receptor dependency and a benefit-risk assessment

<!-- review:begin au-lic-20261124b-enzalutamide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Confirmation of the ARTG entry count, as only one entry was found" Corrected: the data compiled for this report list more than one PBS item for this ingredient; see the PBS item table in the Australia Market Information section. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-enzalutamide-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data was not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Xtandi (enzalutamide) prescribing information, Astellas Pharma US, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b129fdc9-1d8e-425c-a5a9-8a2ed36dfbdf) |
| 2026-11-24 | Corrected: removed the assumption that only one entry was found | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 3 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

