---
layout: default
title: Temozolomide
parent: Model Prediction Only (L5)
nav_order: 705
evidence_level: L5
indication_count: 1
monitor_inn: "Temozolomide"
predicted_indications: ["cauda equina neoplasm"]
last_modified_at: 2026-11-24
description: "Temozolomide: predicted new indication Cauda equina neoplasm (evidence level L5). Approved use: Anaplastic astrocytoma…"
---

# Temozolomide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Temozolomide: From Glioma (Astrocytoma and Glioblastoma) to Cauda Equina Neoplasm
{: .text-alpha }

## One-Sentence Summary

Temozolomide is an oral alkylating chemotherapy drug. The knowledge graph records it for anaplastic astrocytoma, astrocytoma (excluding glioblastoma) and brain glioblastoma.
The TxGNN model predicts it may be useful for **cauda equina neoplasm**, but there are **no registered clinical trials** and only **3 publications** (all case reports, with just one directly relevant), so the evidence is very limited.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Anaplastic astrocytoma, astrocytoma (excluding glioblastoma) and brain glioblastoma (relations recorded in the knowledge graph; the Australian licence record contains no approved indication text) |
| Predicted New Indication | Cauda equina neoplasm |
| TxGNN Prediction Score | 0.9930 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (11 of 11 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 11 (valid: 11) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for temozolomide: "Temozolomide is not directly active but undergoes rapid nonenzymatic conversion at physiologic pH to the reactive compound 5-(3-methyltriazen-1-yl)-imidazole-4-carboxamide (MTIC). The cytotoxicity of MTIC is thought to be primarily due to DNA alkylation, mainly at the O 6 and N 7 positions of guanine, which causes DNA double strand breaks and results in programmed cell death." ([DailyMed: Temodar (temozolomide) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=046a9011-3911-4d3f-a15f-fbb56d5aad56), label version 2026-02-20; accessed 2026-11-19.) In general, temozolomide is an oral alkylating agent that methylates DNA (notably at O6-guanine), causing cytotoxic lesions and cell death. It is generally more active in tumours with low MGMT expression (for example, MGMT promoter methylation). This description comes from general pharmacological knowledge, not from the supplied record.

The TxGNN model (deep learning) gives cauda equina neoplasm a score of 0.9930. This score comes from the model and may reflect similarities the model learned between related diseases, not biological evidence.

The TxGNN score is a computational prediction only and does not replace clinical evidence. No MGMT status data for these tumours were available.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29270703](https://pubmed.ncbi.nlm.nih.gov/29270703/) | 2018 | Case report | Eur Spine J | Temozolomide showed remarkable efficacy in a relapsed spinal myxopapillary ependymoma with multiple recurrences and cerebrospinal dissemination |
| [42760727](https://pubmed.ncbi.nlm.nih.gov/42760727/) | 2026 | Case report | Medicine | Nasal NUT carcinoma managed with multimodal treatment including radiotherapy; not specific to cauda equina tumours |
| [18706663](https://pubmed.ncbi.nlm.nih.gov/18706663/) | 2009 | Case report | Neuro-Chirurgie | Neuromeningeal cryptococcosis in a child treated for pontine glioma; not relevant to cauda equina tumours |

Note: The first case report concerns a spinal myxopapillary ependymoma, a tumour type that arises in the cauda equina region. It is a single case and does not directly study cauda equina neoplasm as a defined disease. The other two reports do not address this condition. For this reason the evidence level is capped at L5.

<!-- review:begin au-lt-20261225-temozolomide-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Temozolomide as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT03970447](https://clinicaltrials.gov/study/NCT03970447) | A Trial to Evaluate Multiple Regimens in Newly Diagnosed and Recurrent Glioblastoma | Phase 2/3 | Recruiting | 2250 | Northern Sydney Cancer Centre/Royal North Shore Hospital · Calvary Mater Newcastle · Royal Brisbane and Women's Hospital and 3 more site(s) | 2019-07-30 – 2030-06 |
| [NCT00943826](https://clinicaltrials.gov/study/NCT00943826) | A Study of Bevacizumab (Avastin®) in Combination With Temozolomide and Radiotherapy in Participants With Newly Diagnosed Glioblastoma | Phase 3 | Completed | 921 | Prince of Wales Hospital; Department of Medical Oncology · North Shore Private Hospital; Northern Specialist Centre · Royal North Shore Hospital; Department of Medical Oncology and 4 more site(s) | 2009-06-29 – 2015-09-09 |
| [NCT04221035](https://clinicaltrials.gov/study/NCT04221035) | High-Risk Neuroblastoma Study 2 of SIOP-Europa-Neuroblastoma (SIOPEN) | Phase 3 | Recruiting | 800 | Sydney children Hospital · Children's Cancer Centre, Monash Children's Hospital · Oncology/Haematology Department, Perth Children's Hospital and 3 more site(s) | 2019-11-05 – 2032-11 |
| [NCT00626990](https://clinicaltrials.gov/study/NCT00626990) | Phase III Trial of Anaplastic Glioma Without 1p/19q Loss of Heterozygosity (LOH) | Phase 3 | Active Not Recruiting | 751 | Royal North Shore Hospital · Royal Prince Alfred Hospital · Princess Alexandra Hospital and 7 more site(s) | 2007-12 – 2029-12 |
| [NCT01480479](https://clinicaltrials.gov/study/NCT01480479) | Phase III Study of Rindopepimut/GM-CSF in Patients With Newly Diagnosed Glioblastoma | Phase 3 | Completed | 745 | Prince of Wales Hospital · Royal North Shore Hospital · The Crown Princess Mary Cancer Centre, Westmead Hospital and 11 more site(s) | 2011-11 – 2016-11 |
| [NCT02667587](https://clinicaltrials.gov/study/NCT02667587) | An Investigational Immuno-therapy Study of Temozolomide Plus Radiation Therapy With Nivolumab or Placebo, for Newly Diagnosed Patients With Glioblasto… | Phase 3 | Completed | 716 | Local Institution - 0049 · Local Institution - 0052 · Local Institution - 0050 and 2 more site(s) | 2016-05-09 – 2024-04-09 |
| [NCT00182819](https://clinicaltrials.gov/study/NCT00182819) | Radiation Therapy or Temozolomide in Treating Patients With Gliomas | Phase 3 | Completed | 709 | Prince of Wales Private Hospital · Royal North Shore Hospital · Sydney Cancer Centre at Royal Prince Alfred Hospital and 9 more site(s) | 2005-07 – 2014-05 |
| [NCT02573324](https://clinicaltrials.gov/study/NCT02573324) | A Study of ABT-414 in Participants With Newly Diagnosed Glioblastoma (GBM) With Epidermal Growth Factor Receptor (EGFR) Amplification | Phase 3 | Completed | 691 | Liverpool Hospital /ID# 144392 · Duplicate_The Prince of Wales Hospital /ID# 144882 · Royal North Shore Hospital /ID# 143870 and 8 more site(s) | 2015-01-04 – 2022-04-04 |
| [NCT00257205](https://clinicaltrials.gov/study/NCT00257205) | CP-675,206 Versus Either Dacarbazine Or Temozolomide In Patients Without Prior Therapy | Phase 3 | Completed | 655 | Research Site | 2006-03 – 2010-08 |
| [NCT02617589](https://clinicaltrials.gov/study/NCT02617589) | An Investigational Immuno-therapy Study of Nivolumab Compared to Temozolomide, Each Given With Radiation Therapy, for Newly-diagnosed Patients With Gl… | Phase 3 | Completed | 560 | Royal North Shore Hospital · Local Institution - 0003 · Local Institution - 0004 and 2 more site(s) | 2016-03-01 – 2022-03-04 |
| [NCT06172296](https://clinicaltrials.gov/study/NCT06172296) | Dinutuximab With Chemotherapy, Surgery and Stem Cell Transplantation for the Treatment of Children With Newly Diagnosed High Risk Neuroblastoma | Phase 3 | Recruiting | 478 | Sydney Children's Hospital · The Children's Hospital at Westmead · Queensland Children's Hospital and 2 more site(s) | 2024-04-19 – 2029-12-31 |
| [NCT06388733](https://clinicaltrials.gov/study/NCT06388733) | A Study Comparing Niraparib With Temozolomide in Adult Participants With Newly-diagnosed, MGMT Unmethylated Glioblastoma | Phase 3 | Active Not Recruiting | 450 | St Vincent's Hospital Melbourne · Austin Health · Peter MacCallum Cancer Centre and 1 more site(s) | 2024-06-19 – 2028-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 51 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-temozolomide-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2438H | APO-Temozolomide | Temozolomide | Capsule 180 mg | Valid |
| 8378Y | Temizole 5 | Temozolomide | Capsule 5 mg | Valid |
| 8379B | Temizole 20 | Temozolomide | Capsule 20 mg | Valid |
| 8380C | Temizole 100 | Temozolomide | Capsule 100 mg | Valid |
| 8381D | Temizole 250 | Temozolomide | Capsule 250 mg | Valid |
| 8819E | Temizole 5 | Temozolomide | Capsule 5 mg | Valid |
| 8820F | Temizole 20 | Temozolomide | Capsule 20 mg | Valid |
| 8821G | Temizole 100 | Temozolomide | Capsule 100 mg | Valid |
| 9361Q | Temizole 140 | Temozolomide | Capsule 140 mg | Valid |
| 9362R | Temizole 140 | Temozolomide | Capsule 140 mg | Valid |
| 10062N | APO-Temozolomide | Temozolomide | Capsule 180 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the data compiled for this report are single-ingredient oral capsules (APO-Temozolomide and Temizole, 5 mg to 250 mg); the table above shows the current PBS Schedule status of each.

<!-- review:begin au-lic-20261117-temozolomide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The listing is a single-ingredient oral product (1 valid entry)." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-temozolomide-1 -->

<!-- review:begin au-lf-20261225-temozolomide-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Temozolomide the data hold 11 PBS item(s): 11 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 180 mg | 2 |
| Form and strength | Capsule 5 mg | 2 |
| Form and strength | Capsule 20 mg | 2 |
| Form and strength | Capsule 100 mg | 2 |
| Form and strength | Capsule 140 mg | 2 |
| Form and strength | Capsule 250 mg | 1 |
| Brand listed on the PBS | APO-Temozolomide | 2 |
| Brand listed on the PBS | Temizole 5 | 2 |
| Brand listed on the PBS | Temizole 20 | 2 |
| Brand listed on the PBS | Temizole 100 | 2 |
| Brand listed on the PBS | Temizole 140 | 2 |
| Brand listed on the PBS | Temizole 250 | 1 |
| Ingredient(s) | Temozolomide | 11 |

Source: PBS Schedule items as held in the data used for this report; counted over 11 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-temozolomide-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (alkylating agent) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions. The knowledge graph lists blood-related conditions among its contraindication relations (see below). |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Haematological parameters (FBC with differential), liver function; confirm details in the PI |
| Handling Protection | Follow local cytotoxic drug handling requirements |

## Safety Considerations

- **Contraindication relations recorded in the knowledge graph** (not label text): liver failure, thrombocytopenia, neutropenia, agranulocytosis, anaemia, macrocytic anaemia, pneumocystosis, pancytopenia, lymphopenia, myelodysplastic syndrome, idiopathic aplastic anaemia and aplastic anaemia.
- **Drug Interactions**: 100 interactions were found in the DDI database. The ones listed are mostly of unknown severity. The graded ones are naltrexone (Moderate) and levofloxacin (Minor). Others listed include pantoprazole, omeprazole, lansoprazole, metformin, morphine, prednisone, hydrocortisone and amphotericin B.

Please refer to the TGA-approved Product Information (PI) for authoritative warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a computational score and a single case report in a related tumour type. There are no registered trials, and no cited study directly addresses cauda equina neoplasm as a disease, so the evidence level is L5. The safety profile also cannot be assessed here because label warnings are unavailable.

**To proceed, the following is needed:**
- Review of the TGA Product Information for warnings, contraindications and approved indications
- Mechanism of action data and, ideally, MGMT status data for cauda equina tumours
- Systematic literature review or case series of temozolomide in myxopapillary ependymoma and other cauda equina tumours
- A defined plan for blood count monitoring and for cytotoxic drug handling
- Registration of a prospective study or an expert-panel review before any clinical consideration

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Temodar (temozolomide) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=046a9011-3911-4d3f-a15f-fbb56d5aad56) |
| 2026-12-25 | PBS listing facts for Australia (counted over 11 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

