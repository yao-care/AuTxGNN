---
layout: default
title: Abacavir
parent: Model Prediction Only (L5)
nav_order: 11
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
description: "Abacavir: predicted new indication Simian immunodeficiency virus infection (evidence level L5). Approved use: HIV infectious disease"
monitor_inn: "Abacavir"
predicted_indications: ["simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
---

# Abacavir
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Abacavir: From HIV Infection to Simian Immunodeficiency Virus Infection
{: .text-alpha }

## One-Sentence Summary

Abacavir is a nucleoside reverse transcriptase inhibitor originally used to treat HIV infection and AIDS.
The TxGNN model predicts it may be effective for **simian immunodeficiency virus infection**, but the support is limited to **0 clinical trials** and **1 in vitro susceptibility review** (2004).
This is an animal-virus model rather than a true human repurposing opportunity, so the evidence is weak.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV infectious disease; AIDS (the ARTG entry has no approved indication text) |
| Predicted New Indication | Simian immunodeficiency virus infection |
| TxGNN Prediction Score | 0.9979 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of abacavir as: Human immunodeficiency virus type 1 reverse transcriptase inhibitor ([ChEMBL CHEMBL4303288 (abacavir sulfate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL4303288), CC BY-SA 3.0; accessed 2026-12-01.) Based on known information, abacavir is a nucleoside reverse transcriptase inhibitor (NRTI) with proven activity against HIV-1. Simian immunodeficiency virus (SIV) is a closely related lentivirus with a similar reverse transcriptase, so activity is biologically plausible.

The only supporting evidence is a 2004 in vitro review of the susceptibility of HIV-2, SIV and SHIV to anti-HIV-1 compounds. SIV infection occurs in non-human primates and has no human clinical use case. It is therefore not a true repurposing indication for patients.

For context, the model's other predictions with some evidence are mostly extensions of the existing HIV indication. These include congenital HIV (a Phase 3 trial of antiretroviral strategies in infants, with abacavir's role to be verified) and AIDS related complex (an early symptomatic stage of HIV disease). They are not novel repurposing targets. The prediction for a rare neurodevelopmental disorder comes from the TxGNN model (deep learning) alone and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered for simian immunodeficiency virus infection.

For reference, trials linked to the related HIV-spectrum predictions are:

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00102960](https://clinicaltrials.gov/study/NCT00102960) | Phase 3 | Completed | 377 | Compared antiretroviral courses of different lengths in infants infected with HIV at birth. Abacavir's role needs verification. |
| [NCT00002364](https://clinicaltrials.gov/study/NCT00002364) | Phase 2 | Completed | 40 | Exploratory study of abacavir (1592U89) activity combined with other NRTIs in NRTI-experienced patients. |
| [NCT04340388](https://clinicaltrials.gov/study/NCT04340388) | Phase 4 | Completed | 10 | Dolutegravir and obesity/cardiovascular outcomes. It does not address abacavir efficacy. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [15040537](https://pubmed.ncbi.nlm.nih.gov/15040537/) | 2004 | In vitro review | Antiviral Therapy | Activity of 16 approved antiretrovirals and one experimental drug against HIV-2, SIV and SHIV strains. |
| [11684314](https://pubmed.ncbi.nlm.nih.gov/11684314/) | 2002 | Animal study | Antiviral Research | Zidovudine, lamivudine and abacavir combination suppressed feline immunodeficiency virus replication in vitro. This is a veterinary setting, and abacavir's effect cannot be separated from the combination. |

<!-- review:begin au-lt-20261225-abacavir-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Abacavir as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00340080](https://clinicaltrials.gov/study/NCT00340080) | Clinical Utility Of Genetic Screening For HLA-B*5701, On Susceptibility To Abacavir Hypersensitivity | Phase 4 | Completed | 1806 | GSK Investigational Site | 2006-04 |
| [NCT00192634](https://clinicaltrials.gov/study/NCT00192634) | A Randomised, Open-label Trial to Assess the Safety and Efficacy of Switching to Tenofovir-emtricitabine or Abacavir-lamivudine: The STEAL Study | Phase 4 | Completed | 357 | Holdsworth House General Practice - Byron Bay · Lismore Sexual Health Clinic - Northen Rivers Area Health Service · John Hunter Hospital and 28 more site(s) | 2005-12 – 2008-08 |
| [NCT00192660](https://clinicaltrials.gov/study/NCT00192660) | HIV Infection And Metabolic Abnormalities Protocol 1 (HAMA001) | Phase 4 | Completed | 80 | St. Vincent's Hospital | 2003-02 – 2007-12 |
| [NCT01886638](https://clinicaltrials.gov/study/NCT01886638) | Determining the Effect of Abacavir on Platelet Activation | Phase 4 | Completed | 23 | Alfred Health | 2013-08 – 2014-10 |
| [NCT01263015](https://clinicaltrials.gov/study/NCT01263015) | A Trial Comparing GSK1349572 50mg Plus Abacavir/Lamivudine Once Daily to Atripla (Also Called The SINGLE Trial) | Phase 3 | Completed | 844 | GSK Investigational Site | 2011-02-01 – 2015-12-03 |
| [NCT05193994](https://clinicaltrials.gov/study/NCT05193994) | Triumeq in Amyotrophic Lateral Sclerosis | Phase 3 | Terminated | 419 | MQ Health Neurology · Neuroscience Research Australia (NeuRA) · Sunshine Coast University Hospital and 5 more site(s) | 2022-02-24 – 2025-06-30 |
| [NCT06658977](https://clinicaltrials.gov/study/NCT06658977) | RolloverTreatment With Triumeq for People With ALS Following the Lighthouse II Trial | Phase 3 | Terminated | 12 | Macquarie University, Neurology · Neuroscience Research Australia (NeuRA) · Royal Brisbane and Womens Hospital and 4 more site(s) | 2024-11-15 – 2025-06-03 |
| [NCT00001119](https://clinicaltrials.gov/study/NCT00001119) | Effects on the Immune System of Anti-HIV Drugs in Patients Recently Infected With HIV | N/A | Completed | 288 | Saint Vincent's Hosp Med Centre | 1999-10 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 8 record(s) found; 8 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-abacavir-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10294T | Ziagen | Abacavir | Tablet 300 mg (as sulfate) | Valid |
| 10345L | Triumeq | Dolutegravir + abacavir + lamivudine | Tablet containing dolutegravir 50 mg with abacavir 600 mg and lamivudine 300 mg | Valid |
| 10356C | Ziagen | Abacavir | Oral solution 20 mg (as sulfate) per mL, 240 mL | Valid |
| 10357D | Abacavir/Lamivudine Viatris | Abacavir + lamivudine | Tablet containing abacavir 600 mg (as sulfate) with lamivudine 300 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-abacavir-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Abacavir the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 300 mg (as sulfate) | 1 |
| Form and strength | Oral solution 20 mg (as sulfate) per mL, 240 mL | 1 |
| Form and strength | Tablet containing abacavir 600 mg (as sulfate) with lamivudine 300 mg | 1 |
| Form and strength | Tablet containing dolutegravir 50 mg with abacavir 600 mg and lamivudine 300 mg | 1 |
| Brand listed on the PBS | Ziagen | 2 |
| Brand listed on the PBS | Abacavir/Lamivudine Viatris | 1 |
| Brand listed on the PBS | Triumeq | 1 |
| Ingredient(s) | Abacavir | 2 |
| Ingredient(s) | Abacavir + lamivudine | 1 |
| Ingredient(s) | Dolutegravir + abacavir + lamivudine | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-abacavir-1 -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph (not label text):** liver failure, liver disease, fatty liver disease, non-alcoholic steatohepatitis, kidney disease, pancreatitis, gallbladder disease, lactic acidosis, neutropenia, agranulocytosis, anaemia, hypertriglyceridaemia, obesity disorders, and muscle disorders (myopathy, myositis, dermatomyositis, familial periodic paralysis).
- **Drug interactions:** 93 interactions were identified. Moderate-level interactions include naltrexone and orlistat. Many others (for example metformin, morphine, omeprazole, pantoprazole, prednisone and vancomycin) have no severity grade assigned.
- **Related literature signals:** HLA-B*57:01-associated hypersensitivity, cardiovascular and heart failure risk signals in HIV cohorts, adverse pregnancy outcomes, and a paediatric myositis case report.

Please refer to the TGA-approved Product Information (PI) for official warnings and contraindications, as label data were not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a single 2004 in vitro review in an animal virus model, with no trials and no human use case. It is not a meaningful repurposing opportunity. The model's more credible HIV-related predictions (congenital HIV, AIDS related complex) are extensions of the existing indication rather than new uses.

**To proceed, the following is needed:**
- Confirmation of whether any human-relevant indication warrants pursuit (for example, safety and dosing in pregnancy and paediatrics for congenital HIV, with HLA-B*57:01 screening)
- Mechanism of action data (MOA)
- TGA Product Information warnings and contraindications, and ARTG approved indication text
- Verification of abacavir's role in NCT00102960

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-12-01; earlier version kept in the record) | [ChEMBL CHEMBL4303288 (abacavir sulfate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL4303288) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 8 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

