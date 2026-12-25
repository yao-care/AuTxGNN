---
layout: default
title: Ipilimumab
parent: Model Prediction Only (L5)
nav_order: 387
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "Ipilimumab"
predicted_indications: ["choroideremia"]
description: "Ipilimumab: predicted new indication Choroideremia (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Ipilimumab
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

## Ipilimumab: Choroideremia
{: .text-alpha }

## One-Sentence Summary

Ipilimumab is a CTLA-4 checkpoint-blocking antibody, originally used to treat metastatic melanoma.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Choroideremia |
| TxGNN Prediction Score | 0.9906 |
| Evidence Level | L5 as assigned by the automated scoring; a manual reading suggests L2 (see below) |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Proceed with Guardrails |

**Note on the top-ranked prediction:** The highest-scoring prediction is choroideremia (0.9906). It has no supporting trials or literature, and no plausible link to CTLA-4 blockade. It is a monogenic retinal degeneration, and immune activation could be harmful. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for ipilimumab: "CTLA-4 is a negative regulator of T-cell activity. Ipilimumab is a monoclonal antibody that binds to CTLA-4 and blocks the interaction of CTLA-4 with its ligands, CD80/CD86. Blockade of CTLA-4 has been shown to augment T-cell activation and proliferation, including the activation and proliferation of tumor infiltrating T-effector cells." ([DailyMed: Yervoy (ipilimumab) prescribing information, E.R. Squibb & Sons, L.L.C.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2265ef30-253e-11df-8a39-0800200c9a66), label version 2026-08-20; accessed 2026-11-19.) Based on known information, ipilimumab blocks CTLA-4, a negative regulator of T-cell activation. Blocking it enhances T-cell priming and anti-tumour immunity, which underlies its efficacy in cutaneous metastatic melanoma.

Non-cutaneous melanomas (mucosal, uveal and conjunctival) share a melanocytic origin with cutaneous melanoma, so CTLA-4 blockade is mechanistically plausible. These subtypes generally have a lower tumour mutational burden and typically lower response rates, so benefit may be more modest.

The Phase 3 trial labelled in the data (NCT02278887) does not test ipilimumab as the investigational agent. It compares tumour-infiltrating lymphocyte (TIL) cell therapy against ipilimumab. The L1 rating is therefore generous and should be confirmed manually. Direct support comes mainly from a completed Phase 2 trial of nivolumab plus ipilimumab in uveal melanoma (NCT02626962) and retrospective ipilimumab series, including an Australian one.

## Clinical Trial Evidence

The 22 trials returned for this indication are mostly early-phase or combination studies. The most relevant are listed below.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02626962](https://clinicaltrials.gov/study/NCT02626962) | Phase 2 | Completed | 52 | Single-arm nivolumab plus ipilimumab in previously untreated metastatic uveal melanoma; most directly relevant trial |
| [NCT02278887](https://clinicaltrials.gov/study/NCT02278887) | Phase 3 | Completed | 168 | TIL cell therapy with lymphodepletion and IL-2 versus ipilimumab in stage IV melanoma; ipilimumab is the comparator |
| [NCT02506153](https://clinicaltrials.gov/study/NCT02506153) | Phase 3 | Active, not recruiting | 1301 | Pembrolizumab versus high-dose interferon or ipilimumab in high-risk resected melanoma |
| [NCT05598853](https://clinicaltrials.gov/study/NCT05598853) | Phase 1 | Active, not recruiting | 26 | Intrathecal plus systemic anti-PD1/anti-CTLA-4 in leptomeningeal metastases from NSCLC or melanoma |
| [NCT02983045](https://clinicaltrials.gov/study/NCT02983045) | Phase 1/2 | Completed | 557 | NKTR-214 with nivolumab, including a triplet with ipilimumab, in solid tumours |
| [NCT03241173](https://clinicaltrials.gov/study/NCT03241173) | Phase 1/2 | Completed | 52 | INCAGN01949 combined with immune therapies in advanced malignancies |
| [NCT03235245](https://clinicaltrials.gov/study/NCT03235245) | Phase 2 | Active, not recruiting | 271 | Encorafenib/binimetinib followed by ipilimumab/nivolumab versus immunotherapy alone in BRAF V600 melanoma |
| [NCT04250246](https://clinicaltrials.gov/study/NCT04250246) | Phase 2 | Unknown | 184 | Nivolumab plus ipilimumab with or without guadecitabine in anti-PD-1-resistant melanoma and NSCLC |
| [NCT04940299](https://clinicaltrials.gov/study/NCT04940299) | Phase 2 | Active, not recruiting | 35 | Tocilizumab with ipilimumab and nivolumab in advanced melanoma, NSCLC or urothelial carcinoma |
| [NCT01769222](https://clinicaltrials.gov/study/NCT01769222) | Phase 1 | Terminated | 3 | Intratumoral ipilimumab with local radiation; terminated, little data |

Several other listed trials (for example NCT06047379 and NCT04136470) are only loosely related to ipilimumab. No ANZCTR identifiers were available in the data compiled for this report.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37887546](https://pubmed.ncbi.nlm.nih.gov/37887546/) | 2023 | Cohort | Curr Oncol | Real-world comparison of anti-PD-1 alone versus with ipilimumab in younger versus older adults with advanced melanoma |
| [24999899](https://pubmed.ncbi.nlm.nih.gov/24999899/) | 2014 | Cohort | Med J Aust | Australian experience of ipilimumab in pretreated cutaneous, uveal and mucosal melanoma; efficacy and immune-related adverse events |
| [28183255](https://pubmed.ncbi.nlm.nih.gov/28183255/) | 2018 | Review | Curr Cancer Drug Targets | Systematic review of adjuvant treatment of melanoma, noting that non-cutaneous melanoma is only about 5% of cases |
| [29466692](https://pubmed.ncbi.nlm.nih.gov/29466692/) | 2018 | Review | Discov Med | Update on anti-PD-1 antibodies, alone or with ipilimumab, as frontline therapy in advanced melanoma |
| [42178946](https://pubmed.ncbi.nlm.nih.gov/42178946/) | 2026 | Cohort | Pigment Cell Melanoma Res | Poliosis as a side effect of immunotherapy in cutaneous and non-cutaneous melanoma |
| [40236344](https://pubmed.ncbi.nlm.nih.gov/40236344/) | 2025 | Case report | Cureus | Rare melanoma metastasis to the transverse colon; notes the risk of gastrointestinal perforation with immunotherapy |

For related subtypes, the mucosal melanoma literature includes a dedicated ipilimumab 3 mg/kg expanded access analysis ([24100024](https://pubmed.ncbi.nlm.nih.gov/24100024/)) and a pooled nivolumab with or without ipilimumab analysis ([28056206](https://pubmed.ncbi.nlm.nih.gov/28056206/)).

<!-- review:begin au-lt-20261225-ipilimumab-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ipilimumab as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02477826](https://clinicaltrials.gov/study/NCT02477826) | An Investigational Immuno-therapy Trial of Nivolumab, or Nivolumab Plus Ipilimumab, or Nivolumab Plus Platinum-doublet Chemotherapy, Compared to Plati… | Phase 3 | Completed | 2747 | Local Institution - 0182 · Local Institution - 0301 · Local Institution - 0300 and 7 more site(s) | 2015-08-05 – 2024-10-25 |
| [NCT02872116](https://clinicaltrials.gov/study/NCT02872116) | Efficacy Study of Nivolumab Plus Ipilimumab or Nivolumab Plus Chemotherapy Against Chemotherapy in Stomach Cancer or Stomach/Esophagus Junction Cancer | Phase 3 | Completed | 2031 | Local Institution - 0202 · Local Institution - 0100 · Local Institution - 0190 and 5 more site(s) | 2016-10-12 – 2024-06-06 |
| [NCT03068455](https://clinicaltrials.gov/study/NCT03068455) | An Investigational Immuno-therapy Study of Nivolumab Combined With Ipilimumab Compared to Nivolumab by Itself After Complete Surgical Removal of Stage… | Phase 3 | Completed | 1844 | Local Institution | 2017-04-11 – 2021-02-02 |
| [NCT03138512](https://clinicaltrials.gov/study/NCT03138512) | A Study Comparing Nivolumab, Nivolumab in Combination With Ipilimumab and Placebo in Participants With Localized Kidney Cancer Who Underwent Surgery t… | Phase 3 | Completed | 1641 | Local Institution - 0215 · Local Institution - 0032 · Local Institution - 0036 and 7 more site(s) | 2017-07-07 – 2024-02-01 |
| [NCT01450761](https://clinicaltrials.gov/study/NCT01450761) | Trial in Extensive-Disease Small Cell Lung Cancer (ED-SCLC) Subjects Comparing Ipilimumab Plus Etoposide and Platinum Therapy to Etoposide and Platinu… | Phase 3 | Completed | 1351 | Local Institution | 2011-12-13 – 2017-05-17 |
| [NCT03036098](https://clinicaltrials.gov/study/NCT03036098) | Study of Nivolumab in Combination With Ipilimumab or Standard of Care Chemotherapy Compared to the Standard of Care Chemotherapy Alone in Treatment of… | Phase 3 | Completed | 1314 | Local Institution - 0096 · Local Institution - 0099 · Local Institution - 0188 and 3 more site(s) | 2017-03-24 – 2026-10-20 |
| [NCT01285609](https://clinicaltrials.gov/study/NCT01285609) | Phase 3 Trial in Squamous Non Small Cell Lung Cancer Subjects Comparing Ipilimumab Versus Placebo in Addition to Paclitaxel and Carboplatin | Phase 3 | Completed | 1289 | Local Institution | 2011-01-16 – 2017-08-22 |
| [NCT00636168](https://clinicaltrials.gov/study/NCT00636168) | Efficacy Study of Ipilimumab Versus Placebo to Prevent Recurrence After Complete Resection of High Risk Stage III Melanoma | Phase 3 | Completed | 1211 | Local Institution | 2008-06-30 – 2018-11-26 |
| [NCT02231749](https://clinicaltrials.gov/study/NCT02231749) | Nivolumab Combined With Ipilimumab Versus Sunitinib in Previously Untreated Advanced or Metastatic Renal Cell Carcinoma (CheckMate 214) | Phase 3 | Completed | 1096 | Local Institution - 0073 · Local Institution - 0070 · Local Institution - 0076 and 6 more site(s) | 2014-10-16 – 2025-03-21 |
| [NCT00861614](https://clinicaltrials.gov/study/NCT00861614) | Study of Immunotherapy to Treat Advanced Prostate Cancer | Phase 3 | Completed | 988 | Local Institution | 2009-05 – 2015-08 |
| [NCT03143153](https://clinicaltrials.gov/study/NCT03143153) | A Study to Evaluate Efficacy in Subjects With Esophageal Cancer Treated With Nivolumab and Ipilimumab or Nivolumab Combined With Fluorouracil Plus Cis… | Phase 3 | Completed | 970 | Local Institution - 0232 · Local Institution - 0011 · Local Institution - 0010 | 2017-06-29 – 2025-01-13 |
| [NCT02741570](https://clinicaltrials.gov/study/NCT02741570) | Study of Nivolumab in Combination With Ipilimumab Compared to the Standard of Care (Extreme Regimen) as First Line Treatment in Patients With Recurren… | Phase 3 | Completed | 947 | Local Institution - 0142 · Local Institution - 0127 · Local Institution - 0128 and 7 more site(s) | 2016-10-05 – 2022-09-22 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 88 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-ipilimumab-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2638W | Yervoy | Ipilimumab | Injection concentrate for I.V. infusion 200 mg in 40 mL | Valid |
| 2641B | Yervoy | Ipilimumab | Injection concentrate for I.V. infusion 200 mg in 40 mL | Valid |
| 15230N | Yervoy | Ipilimumab | Injection concentrate for I.V. infusion 200 mg in 40 mL | Valid |
| 15237Y | Yervoy | Ipilimumab | Injection concentrate for I.V. infusion 200 mg in 40 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-ipilimumab-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Ipilimumab the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Injection concentrate for I.V. infusion 200 mg in 40 mL | 4 |
| Brand listed on the PBS | Yervoy | 4 |
| Ingredient(s) | Ipilimumab | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-ipilimumab-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Immunotherapy (anti-CTLA-4 monoclonal antibody), not a conventional cytotoxic |
| Myelosuppression Risk | Not a typical feature; please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the PI warnings and precautions |
| Monitoring Items | Immune-related adverse events: liver function, thyroid function, and bowel, skin and endocrine symptoms. Confirm against the PI |
| Handling Protection | Please refer to the PI and local institutional policy |

## Safety Considerations

Label warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for these.

- **Drug Interactions:** 100 interactions were identified. Examples include:
  - **Major:** anticoagulants (apixaban, edoxaban, betrixaban, dalteparin, argatroban, bivalirudin, desirudin, danaparoid)
  - **Moderate:** corticosteroids (hydrocortisone, prednisone, prednisolone, dexamethasone, betamethasone, budesonide, triamcinolone), metronidazole, tinidazole, naltrexone, rosuvastatin, simvastatin
  - Corticosteroids are also used to manage immune-related adverse events, so their use should be planned deliberately.
- **Safety signals in the retrieved literature:** Case reports describe fatal myocarditis with rhabdomyolysis, encephalitis, colitis and pneumonitis with ipilimumab-containing regimens.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Ipilimumab is already marketed in Australia for melanoma. CTLA-4 blockade is mechanistically plausible in non-cutaneous melanoma, and there is a completed Phase 2 trial in uveal melanoma plus retrospective mucosal melanoma data. However, the automated L1 rating is not well supported, because the Phase 3 trial does not test ipilimumab directly. A manual rating of about L2 is more defensible. Response rates are expected to be lower than in cutaneous melanoma.

**To proceed, the following is needed:**
- Manual confirmation of the evidence level, and review of the published results of NCT02626962
- ARTG approved indication text and TGA Product Information, including warnings and contraindications
- Mechanism of action data from DrugBank
- A safety monitoring plan for immune-related adverse events, including cardiac, neurological and gastrointestinal events
- A review of interactions with anticoagulants and corticosteroids
- Subtype-specific efficacy data for mucosal, uveal and conjunctival melanoma, ideally including Australian data

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Yervoy (ipilimumab) prescribing information, E.R. Squibb & Sons, L.L.C.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2265ef30-253e-11df-8a39-0800200c9a66) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

