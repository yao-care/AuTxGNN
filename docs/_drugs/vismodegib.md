---
layout: default
title: Vismodegib
parent: Model Prediction Only (L5)
nav_order: 782
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
monitor_inn: "Vismodegib"
predicted_indications: ["medulloblastoma with extensive nodularity", "xeroderma pigmentosum", "annular epidermolytic ichthyosis", "epidermolysis bullosa simplex with mottled pigmentation", "Brenner tumor", "cutaneous adenocystic carcinoma", "prostate leiomyoma", "benign neoplasm of sweat gland"]
description: "Vismodegib: predicted new indication Medulloblastoma with extensive nodularity (evidence level L5). In Australia: 1 PBS item (1 currently listed)"
---

# Vismodegib
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Vismodegib: Medulloblastoma with extensive nodularity
{: .text-alpha }

## One-Sentence Summary

Vismodegib is an oral Hedgehog pathway (Smoothened) inhibitor, originally used for basal cell carcinoma and related skin cancers.
The TxGNN model's top-ranked prediction is **medulloblastoma with extensive nodularity**, but it has no supporting trials or literature. The best-supported prediction is **skin cancer** (rank 9), with **12 clinical trials** and **20 publications**. This largely overlaps with the existing basal cell carcinoma indication, so it is not a true repurposing opportunity.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Medulloblastoma with extensive nodularity |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 for medulloblastoma with extensive nodularity; L1 for skin cancer (to be confirmed, see below) |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Medulloblastoma with extensive nodularity: Hold. Skin cancer: Proceed with Guardrails (labelled settings only) |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for vismodegib: "Vismodegib is an inhibitor of the Hedgehog pathway. Vismodegib binds to and inhibits Smoothened, a transmembrane protein involved in Hedgehog signal transduction." ([DailyMed: Erivedge (vismodegib) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=eb368bb6-80e3-4df9-8a85-91df0a2ada6a), label version 2024-12-02; accessed 2026-11-19.) Vismodegib is, however, a known Smoothened (SMO) inhibitor. It blocks aberrant Hedgehog signalling, which drives basal cell carcinoma through PTCH1 loss of function.

**Top-ranked prediction (medulloblastoma with extensive nodularity):** This tumour is closely associated with the SHH medulloblastoma subgroup, in which Hedgehog activation (PTCH1/SUFU mutations) drives tumour growth. The mechanism is plausible, particularly for PTCH1-mutant tumours. SUFU-mutant tumours act downstream of SMO and would be expected to be resistant. No trials or literature were found for this entity, so support rests on the model prediction alone. Paediatric use also raises a concern about premature growth plate fusion.

**Xeroderma pigmentosum (rank 2):** Two case reports describe vismodegib clearing BCCs in patients with xeroderma pigmentosum, including an 8-year-old child. This is indirect evidence for BCC in the setting of XP, not for treating XP itself.

**Other predictions (ranks 3 to 8 and 10):** These include annular epidermolytic ichthyosis, epidermolysis bullosa simplex with mottled pigmentation, prostate cancer/brain cancer susceptibility, Brenner tumour, cutaneous adenocystic carcinoma, prostate leiomyoma and benign neoplasm of sweat gland. None has trials or literature, and several have no plausible Hedgehog link. All are Hold.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT01835626](https://clinicaltrials.gov/study/NCT01835626) | Phase 2 | Completed | 24 | Safety and tolerability of radiotherapy plus vismodegib in locally advanced head and neck BCC |
| [NCT05463757](https://clinicaltrials.gov/study/NCT05463757) | N/A (registry) | Recruiting | 80 | Dutch real-world registry of vismodegib and sonidegib in advanced and multiple BCC |
| [NCT05651828](https://clinicaltrials.gov/study/NCT05651828) | Early Phase 1 | Recruiting | 34 | Four dosing schedules (personalised intermittent, fixed intermittent, continuous) in advanced BCC |
| [NCT01631331](https://clinicaltrials.gov/study/NCT01631331) | Early Phase 1 | Completed | 15 | Pilot of off-label vismodegib as an adjuvant to surgery for sporadic BCC |
| [NCT01543581](https://clinicaltrials.gov/study/NCT01543581) | Phase 2 | Completed | 3 | Placebo-controlled study before Mohs surgery; enrolment too small for conclusions |
| [NCT02690948](https://clinicaltrials.gov/study/NCT02690948) | Phase 1/2 | Completed | 16 | Pembrolizumab with or without vismodegib in unresectable or metastatic BCC |
| [NCT02694224](https://clinicaltrials.gov/study/NCT02694224) | Phase 2 | Unknown | 40 | Vismodegib added to neoadjuvant chemotherapy in triple-negative breast cancer (not skin cancer) |
| [NCT06357988](https://clinicaltrials.gov/study/NCT06357988) | Phase 2 | Active, not recruiting | 34 | NCI-MATCH subprotocol T: vismodegib in non-BCC tumours with SMO or PTCH1 mutations |
| [NCT02465060](https://clinicaltrials.gov/study/NCT02465060) | Phase 2 | Active, not recruiting | 6452 | NCI-MATCH master protocol; vismodegib is one of many arms |
| [NCT01071564](https://clinicaltrials.gov/study/NCT01071564) | Phase 1 | Terminated | 13 | Vismodegib plus a Notch inhibitor in advanced breast cancer (not skin cancer) |

No ANZCTR identifiers were found in the data compiled for this report. Two further trials (NCT03878524 and NCT05238831) are precision-oncology platform studies that were terminated or withdrawn and are uninformative.

---

## Literature Evidence

Up to 10 publications are shown; guidelines and reviews are prioritised, with the xeroderma pigmentosum case reports included. No RCTs were supplied.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37604067](https://pubmed.ncbi.nlm.nih.gov/37604067/) | 2023 | Guideline | Eur J Cancer | Updated European interdisciplinary BCC guideline; categorises BCC as "easy-to-treat" or "difficult-to-treat" |
| [31288208](https://pubmed.ncbi.nlm.nih.gov/31288208/) | 2019 | Guideline | Eur J Cancer | European consensus guideline on BCC diagnosis and treatment |
| [26919418](https://pubmed.ncbi.nlm.nih.gov/26919418/) | 2016 | Review | Cell | Hedgehog inhibition; vismodegib and sonidegib approved for locally advanced BCC, vismodegib also for metastatic BCC |
| [22679179](https://pubmed.ncbi.nlm.nih.gov/22679179/) | 2012 | Review | Clin Cancer Res | FDA approval based mainly on a non-randomised parallel-cohort Phase 2 study |
| [22653209](https://pubmed.ncbi.nlm.nih.gov/22653209/) | 2012 | Review | Nat Rev Drug Discov | Vismodegib as an oral Hedgehog inhibitor for advanced BCC |
| [24756807](https://pubmed.ncbi.nlm.nih.gov/24756807/) | 2014 | Review | Recent Results Cancer Res | Vismodegib binds SMO; Hedgehog dysregulation also seen in medulloblastoma and other cancers |
| [23719880](https://pubmed.ncbi.nlm.nih.gov/23719880/) | 2013 | Review | Am J Health Syst Pharm | Pharmacology, efficacy, adverse effects, cost and place in therapy |
| [32759706](https://pubmed.ncbi.nlm.nih.gov/32759706/) | 2020 | Review | Int J Mol Sci | Comprehensive review of BCC biology and resistance to systemic treatments |
| [28297142](https://pubmed.ncbi.nlm.nih.gov/28297142/) | 2017 | Case report | Pediatr Dermatol | Vismodegib 150 mg/day cleared a nasal-tip BCC in an 8-year-old with xeroderma pigmentosum |
| [30178564](https://pubmed.ncbi.nlm.nih.gov/30178564/) | 2018 | Case report | Pediatr Dermatol | Multiple BCCs in XP: 61% reduction in lesion diameter at 16.5 months; one lesion later progressed |

---

<!-- review:begin au-lt-20261225-vismodegib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Vismodegib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01367665](https://clinicaltrials.gov/study/NCT01367665) | STEVIE: A Study of Vismodegib in Patients With Locally Advanced or Metastatic Basal Cell Carcinoma | Phase 2 | Completed | 1232 | Premier Specialists · Skin and Cancer Foundation Australia · CMAX A division of IDT Australia Limited and 1 more site(s) | 2011-07-01 – 2017-06-14 |
| [NCT01878617](https://clinicaltrials.gov/study/NCT01878617) | A Clinical and Molecular Risk-Directed Therapy for Newly Diagnosed Medulloblastoma | Phase 2 | Active Not Recruiting | 660 | Sydney Children's Hospital · Children's Hospital at Westmead · Queensland Children's Hospital and 2 more site(s) | 2013-06-23 – 2031-10-13 |
| [NCT03498521](https://clinicaltrials.gov/study/NCT03498521) | A Phase II Randomized Study Comparing the Efficacy and Safety of Targeted Therapy or Cancer Immunotherapy Versus Platinum-Based Chemotherapy in Patien… | Phase 2 | Completed | 529 | Blacktown Hospital · GenesisCare North Shore · Icon Cancer Foundation | 2018-07-10 – 2024-11-07 |
| [NCT00833417](https://clinicaltrials.gov/study/NCT00833417) | A Study Evaluating the Efficacy and Safety of Vismodegib (GDC-0449, Hedgehog Pathway Inhibitor) in Patients With Advanced Basal Cell Carcinoma | Phase 2 | Completed | 104 | St George Hospital · Princess AleXandra Hospital; Department of Medical Oncology · Peter Maccallum Cancer Centre | 2009-02-10 – 2014-04-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-vismodegib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11070P | Erivedge | Vismodegib | Capsule 150 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-vismodegib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Vismodegib the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 150 mg | 1 |
| Brand listed on the PBS | Erivedge | 1 |
| Ingredient(s) | Vismodegib | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-vismodegib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (Hedgehog pathway / Smoothened inhibitor), not a conventional cytotoxic |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Please refer to the PI. Given the teratogenic risk, pregnancy status and contraception are key monitoring points |
| Handling Protection | Please refer to the PI and local handling requirements |

---

## Safety Considerations

Product Information warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for full safety information.

- **Known concerns noted in the evidence review:** embryo-fetal toxicity (teratogenicity); common adverse events including muscle spasms, alopecia, dysgeusia and weight loss; and a possible risk of premature growth plate fusion in children.
- **Drug interactions:** 56 interactions were identified. One is rated **Moderate**: clarithromycin. The rest are rated Minor and are mainly acid-suppressing agents and antacids, including H2 blockers (famotidine, ranitidine, cimetidine, nizatidine), proton pump inhibitors (omeprazole, esomeprazole, pantoprazole, lansoprazole, rabeprazole, dexlansoprazole) and antacids (aluminium, magnesium and calcium salts, sodium bicarbonate, sodium citrate).

---

## Conclusion and Next Steps

**Decision: Hold for medulloblastoma with extensive nodularity (top-ranked); Proceed with Guardrails for skin cancer (labelled settings only)**

**Rationale:**
- The top-ranked prediction has a plausible mechanism (SHH-subgroup tumours) but no trials or literature, so it rests on model prediction alone (L5).

**To proceed, the following is needed:**
- Australian Product Information, including approved indication text, warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data
- For medulloblastoma: evidence of activity in PTCH1-mutant versus SUFU-mutant tumours, plus a paediatric risk assessment (growth plate fusion)
- Confirmation of the registration-trial evidence behind the L1 grade
- Embryo-fetal toxicity risk management for any new-setting use

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Erivedge (vismodegib) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=eb368bb6-80e3-4df9-8a85-91df0a2ada6a) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

