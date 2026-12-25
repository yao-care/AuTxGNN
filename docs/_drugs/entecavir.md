---
layout: default
title: Entecavir
parent: Moderate Evidence (L3-L4)
nav_order: 254
evidence_level: L4
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "Entecavir"
predicted_indications: ["chronic hepatitis C virus infection", "HIV infectious disease", "hepatitis C virus infection", "feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "hepatitis, viral, animal", "hepatitis E virus infection", "hepatitis A virus infection"]
description: "Entecavir: predicted new indication Chronic hepatitis C virus infection (evidence level L4). In Australia: 2 PBS items (2 currently listed)"
---

# Entecavir
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **9** 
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

## Entecavir: Chronic hepatitis C virus infection
{: .text-alpha }

## One-Sentence Summary

Entecavir is a nucleoside analogue originally used to treat chronic hepatitis B virus infection.
The TxGNN model ranks **chronic hepatitis C virus infection** as its top predicted new indication, but the data compiled for this report show **no trial evidence of anti-HCV activity** (2 trials, both judged not directly relevant) and only indirect literature on HBV/HCV co-infection.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Chronic hepatitis C virus infection |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L4 (L5 would apply if only the model prediction is counted; no HCV efficacy studies were found) |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for entecavir: "Entecavir is an antiviral drug against hepatitis B virus. […] Entecavir, a deoxyguanosine nucleoside analogue with activity against HBV reverse transcriptase (rt), is efficiently phosphorylated to the active triphosphate form, which has an intracellular half-life of 15 hours. By competing with the natural substrate deoxyguanosine triphosphate, entecavir triphosphate functionally inhibits all three activities of the HBV reverse transcriptase: base priming, reverse transcription of the negative strand from the pregenomic messenger RNA, and synthesis of the positive strand of HBV DNA." ([DailyMed: Baraclude (entecavir) prescribing information, E.R. Squibb & Sons, L.L.C.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=046e61c9-9298-4b2e-b76e-b26b81fecd20), label version 2019-11-06; accessed 2026-11-19.) Based on known pharmacology, entecavir is a guanosine nucleoside analogue. Once phosphorylated to its triphosphate form, it competes with dGTP and inhibits all three activities of the HBV polymerase (priming, reverse transcription and DNA synthesis).

The prediction is **not mechanistically convincing**. HCV is an RNA virus replicated by the NS5B RNA-dependent RNA polymerase, and entecavir has no known activity against it. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases (HBV and HCV are both hepatotropic viral hepatitis), not biological evidence. HBV/HCV co-infection is also frequent in practice. In co-infected patients entecavir is used to manage HBV, for example to prevent HBV reactivation during direct-acting antiviral (DAA) therapy for HCV. HCV itself is treated by the DAAs.

Other predictions for this drug are also weak. The predictions (HIV, feline and simian immunodeficiency, hepatitis A and E, a neurodevelopmental disorder) have no supporting evidence of anti-pathogen activity.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02555943](https://clinicaltrials.gov/study/NCT02555943) | Phase 2/3 | Completed | 23 | DAAs in HCV/HBV co-infection; studies HBV reactivation during anti-HCV treatment. Not evidence of anti-HCV activity by entecavir. |
| [NCT04405011](https://clinicaltrials.gov/study/NCT04405011) | N/A | Unknown | 60 | Nucleoside analogue prophylaxis (12 vs 24 weeks) against HBV reactivation in HCV/HBV co-infected patients on DAAs. The endpoint is HBV reactivation, not HCV clearance. |

Both trials were graded as not directly relevant to entecavir treating HCV. No ANZCTR-registered trials appear in the data compiled for this report.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [34864158](https://pubmed.ncbi.nlm.nih.gov/34864158/) | 2022 | Randomised trial | Clin Gastroenterol Hepatol | Entecavir prevents HBV reactivation during DAA therapy in HCV/HBV dual infection (an HBV outcome, not HCV treatment) |
| [36146665](https://pubmed.ncbi.nlm.nih.gov/36146665/) | 2022 | Cohort | Viruses | HCV reactivation and viral load in anti-HCV-positive chronic hepatitis B patients on nucleos(t)ide analogues |
| [28230928](https://pubmed.ncbi.nlm.nih.gov/28230928/) | 2017 | Observational | J Gastroenterol Hepatol | HBV reactivation risk in chronic hepatitis C patients with HBV infection treated with DAAs |
| [35108715](https://pubmed.ncbi.nlm.nih.gov/35108715/) | 2022 | Observational | Dig Dis | Incidence and course of HBV reactivation in patients receiving DAAs for HCV |
| [24773464](https://pubmed.ncbi.nlm.nih.gov/24773464/) | 2014 | Review | Expert Opin Pharmacother | Advances in treating HBV/HCV coinfection |
| [25027705](https://pubmed.ncbi.nlm.nih.gov/25027705/) | 2014 | Review | Minerva Gastroenterol Dietol | Antivirals for hepatitis B and C and their effects on kidney function |
| [16937041](https://pubmed.ncbi.nlm.nih.gov/16937041/) | 2006 | Review | Wien Med Wochenschr | Current treatment and future prospects in chronic hepatitis B and C |

The literature concerns HBV/HCV co-infection management. None of it shows entecavir treating HCV.

<!-- review:begin au-lt-20261225-entecavir-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Entecavir as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00410072](https://clinicaltrials.gov/study/NCT00410072) | Entecavir Plus Tenofovir Combination Therapy Versus Entecavir Monotherapy in Naive Subjects With Chronic Hepatitis B | Phase 3 | Completed | 669 | Local Institution | 2007-04 – 2010-10 |
| [NCT00410202](https://clinicaltrials.gov/study/NCT00410202) | Entecavir Plus Adefovir Combination Therapy Versus Entecavir Monotherapy vs Therapy With Adefovir Plus Lamivudine for Chronic Hepatitis B Infected Sub… | Phase 3 | Completed | 629 | Local Institution | 2008-03 – 2012-07 |
| [NCT00395018](https://clinicaltrials.gov/study/NCT00395018) | Antiviral Activity of Entecavir in Patients Receiving Liver Transplant Due to Chronic Hepatitis B Virus Infection | Phase 3 | Completed | 109 | Local Institution | 2007-04 – 2011-03 |
| [NCT02263079](https://clinicaltrials.gov/study/NCT02263079) | A Study of Pegylated Interferon Alfa-2A in Combination With Lamivudine or Entecavir Compared With Untreated Control Group in Children With Hepatitis B… | Phase 3 | Completed | 62 | Womens and Childrens Hospital; Department of Gastroenterology | 2014-06-16 – 2020-01-29 |
| [NCT01204762](https://clinicaltrials.gov/study/NCT01204762) | Dose Ranging Study of Pegylated Interferon Lambda in Patients With Hepatitis B and Positive for the Hepatitis B e Antigen | Phase 2 | Completed | 197 | Local Institution | 2010-11 – 2013-12 |
| [NCT04398134](https://clinicaltrials.gov/study/NCT04398134) | A Study of ABI-H2158-containing Regimens in Participants With Chronic Hepatitis B Virus Infection | Phase 2 | Terminated | 88 | Royal Prince Alfred Hospital · St. Vincent's Hospital · John Hunter Hospital and 3 more site(s) | 2020-08-28 – 2021-12-28 |
| [NCT02577029](https://clinicaltrials.gov/study/NCT02577029) | Study of ARC-520 With or Without Other Drugs Used in the Treatment of Chronic Chronic Hepatitis B Virus (HBV) | Phase 2 | Terminated | 79 | Research Site 3 · Research Site 8 · Research Site 5 and 6 more site(s) | 2015-12 – 2016-12 |
| [NCT04535544](https://clinicaltrials.gov/study/NCT04535544) | A Study of JNJ-73763989 + Nucleos(t)Ide Analog in Participants Co-Infected With Hepatitis B and Hepatitis D Virus | Phase 2 | Completed | 52 | Royal Prince Alfred Hospital · Western Health · Westmead Hospital | 2020-09-17 – 2025-03-05 |
| [NCT03109730](https://clinicaltrials.gov/study/NCT03109730) | Phase 1b/2a Study of ABI-H0731 in Patients With Chronic Hepatitis B | Phase 1/2 | Completed | 38 | Monash University · St. Vincent's Hospital · The Alfred Hospital and 1 more site(s) | 2017-06-15 – 2018-06-12 |
| [NCT04465916](https://clinicaltrials.gov/study/NCT04465916) | Study of EYP001a to Assess Its Safety and Anti-viral Effect in CHB Patients in Combination With NA (ETV or TD) | Phase 2 | Terminated | 26 | ENYO PHARMA Investigative site AU02 · ENYO PHARMA Investigative site AU01 · ENYO PHARMA Investigative site AU03 and 1 more site(s) | 2020-05-12 – 2021-11-25 |
| [NCT04536337](https://clinicaltrials.gov/study/NCT04536337) | A Study of ALG-000184 Drug to Evaluate Safety, Tolerability, Pharmacokinetics and Pharmacodynamics After Single and Multiple Doses in Healthy Voluntee… | Phase 1 | Completed | 165 | Saint Vincent's Hospital Melbourne · Western Health | 2020-10-22 – 2025-06-16 |
| [NCT03272009](https://clinicaltrials.gov/study/NCT03272009) | Evaluation of the Safety and Pharmacology of EYP001 in HBV Subjects | Phase 1 | Completed | 73 | Scientia Clinical Research Limited · Linear Clinical Research Limited | 2017-09-21 – 2018-07-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 15 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-entecavir-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10279B | ENTECAVIR RBX | Entecavir | Tablet 0.5 mg (as monohydrate) | Valid |
| 10353X | ENTECAVIR RBX | Entecavir | Tablet 1 mg (as monohydrate) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the table above are single-ingredient oral products; the table shows the current PBS Schedule status of each.

<!-- review:begin au-lic-20261117-entecavir-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The one entry is a valid, single-ingredient, oral product." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-entecavir-1 -->

<!-- review:begin au-lf-20261225-entecavir-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Entecavir the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 0.5 mg (as monohydrate) | 1 |
| Form and strength | Tablet 1 mg (as monohydrate) | 1 |
| Brand listed on the PBS | ENTECAVIR RBX | 2 |
| Ingredient(s) | Entecavir | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-entecavir-1 -->

## Safety Considerations

Specific warnings and contraindications from the product label were not available. Please refer to the TGA-approved Product Information (PI) for safety information.

- **Knowledge graph contraindication signals** (not label text): impaired renal function, fatty liver disease, non-alcoholic steatohepatitis and lactic acidosis.
- **Drug interactions:** 44 interactions were identified, and the 20 listed in the data are all rated Moderate. Many involve agents that may affect renal function or are renally cleared: amphotericin B (including lipid, cholesteryl sulfate and liposomal forms), vancomycin, kanamycin, neomycin, polymyxin B, levofloxacin and amoxicillin. Others include metformin, the H2 blockers famotidine, ranitidine (including ranitidine bismuth citrate) and cimetidine, aminosalicylates (mesalazine, balsalazide, olsalazine, sulfasalazine) and orlistat.
- **Literature signals:** a case report describes entecavir-associated thrombocytopenia (PMID 34823407). A review notes class effects of oral nucleos(t)ide analogues, including myopathy, neuropathy and lactic acidosis (PMID 28261380).

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is high (0.9998), but there is no plausible direct antiviral mechanism against HCV and no trial showing HCV efficacy. The related trials and papers address HBV reactivation in co-infected patients, which is a use within entecavir's existing HBV role. Current HCV treatment relies on DAAs.

**To proceed, the following is needed:**
- In vitro evidence of anti-HCV activity, or a mechanistic rationale beyond network proximity
- Detailed mechanism of action data (MOA)
- TGA Product Information warnings and contraindications (the label review is currently a blocking gap)
- Clarification of the approved indication wording on the ARTG entry
- For HBV/HCV co-infected patients, a separate evaluation as an HBV reactivation prophylaxis use, which is better supported by the trial and literature data

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Baraclude (entecavir) prescribing information, E.R. Squibb & Sons, L.L.C.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=046e61c9-9298-4b2e-b76e-b26b81fecd20) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

