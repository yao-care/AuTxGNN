---
layout: default
title: Modafinil
parent: Model Prediction Only (L5)
nav_order: 485
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "Modafinil"
predicted_indications: ["insomnia (disease)"]
description: "Modafinil: predicted new indication Insomnia (disease) (evidence level L5). In Australia: 1 PBS item (1 currently listed)"
---

# Modafinil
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

## Modafinil: Insomnia (disease)
{: .text-alpha }

## One-Sentence Summary

Modafinil is a wake-promoting agent that appears in the PBS data compiled for this report. The TxGNN model predicts it may be relevant to **insomnia**, but the supporting evidence is weak: 2 registered clinical trials and 19 retrieved publications, none of which shows a demonstrated benefit in insomnia. The evidence level is **L5** and the recommended decision is **Hold**.

<!-- review:begin au-lic-20261201s-modafinil-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Modafinil is a wake-promoting agent that is already marketed in Australia." Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-modafinil-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Insomnia (disease) |
| TxGNN Prediction Score | 0.9985 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for modafinil: "The mechanism(s) through which modafinil promotes wakefulness is unknown. Modafinil has wake-promoting actions similar to sympathomimetic agents including amphetamine and methylphenidate, although the pharmacologic profile is not identical to that of the sympathomimetic amines." ([DailyMed: Provigil (modafinil) prescribing information, Apotex Corp](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0391f182-1958-9fef-a944-53b229ce99e7), label version 2026-09-16; accessed 2026-11-19.) Modafinil is known as a wake-promoting agent that is pharmacologically different from classical stimulants.

The prediction is hard to justify mechanistically. A drug that promotes wakefulness would be expected to work against insomnia treatment, not for it. The retrieved literature describes modafinil mainly for daytime sleepiness and fatigue, including in neurological conditions such as Parkinson's disease. It does not describe use for insomnia itself.

The high TxGNN score (0.9985) is a model output reflecting how closely modafinil sits to sleep-related conditions in the model's data. It is not evidence of therapeutic benefit and should not be read as a clinical claim.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00124384](https://clinicaltrials.gov/study/NCT00124384) | Phase 4 | Completed | 40 | Examined modafinil alone or with cognitive behavioural therapy for insomnia (CBT-I) on daytime functioning and insomnia severity in primary insomnia. No results are available in the data compiled for this report. |
| [NCT00626210](https://clinicaltrials.gov/study/NCT00626210) | Phase 4 | Terminated | 2 | Modafinil for sleep/wake disturbances in older adults. Terminated after only 2 participants, so no usable efficacy data. |

No ANZCTR identifiers were found in the data compiled for this report.

---

## Literature Evidence

None of the publications below reports a controlled study of modafinil in insomnia. They concern daytime sleepiness, fatigue and sleep disturbance in other settings.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [24312590](https://pubmed.ncbi.nlm.nih.gov/24312590/) | 2013 | Systematic review/meta-analysis | PLoS One | Assessed safety and effects of modafinil on fatigue and excessive daytime sleepiness in neurological disorders. Earlier trials gave inconsistent results. |
| [18729534](https://pubmed.ncbi.nlm.nih.gov/18729534/) | 2008 | Review | Drugs | Evidence-based review of approved and investigational uses of modafinil, drawn from randomised, placebo-controlled trials. |
| [27010071](https://pubmed.ncbi.nlm.nih.gov/27010071/) | 2016 | Systematic review/meta-analysis | Parkinsonism & Related Disorders | Pharmacological interventions for daytime sleepiness and sleep disorders in Parkinson's disease. The authors note few clinical trials have been done. |
| [22021174](https://pubmed.ncbi.nlm.nih.gov/22021174/) | 2011 | Review | Movement Disorders | Evidence-based review of treatments for non-motor symptoms of Parkinson's disease. |
| [24272458](https://pubmed.ncbi.nlm.nih.gov/24272458/) | 2014 | Review | Neurotherapeutics | Treatment of sleep disorders in Parkinson's disease. Optimal treatments for insomnia in this population are yet to be determined. |
| [17060310](https://pubmed.ncbi.nlm.nih.gov/17060310/) | 2006 | Case series | Am J Hosp Palliat Care | Modafinil and fatigue in Charcot-Marie-Tooth disease type 1A. |

---

<!-- review:begin au-lt-20261225-modafinil-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Modafinil as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00917748](https://clinicaltrials.gov/study/NCT00917748) | Study With Modafinil in Patients Treated With Docetaxel-Based Chemotherapy for Metastatic Breast or Prostate Cancer (MOTIF) | Phase 3 | Completed | 84 | Sanofi-Aventis Administrative Office | 2009-06 – 2011-03 |
| [NCT00123370](https://clinicaltrials.gov/study/NCT00123370) | Trial of Modafinil for Methamphetamine Dependence | Phase 2 | Unknown | 87 | Alcohol and Drug Services, St Vincent's Hospital · Kirketon Road Centre | 2006-07 – 2007-09 |
| [NCT00123383](https://clinicaltrials.gov/study/NCT00123383) | Randomised Placebo-Controlled Trial of Modafinil for Cocaine Dependence | Phase 2 | Unknown | 10 | Alcohol & Drug Services, St Vincent's Hospital · Kirketon Road Centre, Sydney Hospital | 2005-07 – 2007-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-modafinil-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8816B | Modafin | Modafinil | Tablet 100 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-modafinil-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Modafinil the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 100 mg | 1 |
| Brand listed on the PBS | Modafin | 1 |
| Ingredient(s) | Modafinil | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-modafinil-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction screen returned 100 records (source: DDInter). Interactions classed as Moderate in the records reviewed include:
  - Rabeprazole
  - Omeprazole
  - Esomeprazole
  - Dexamethasone
  - Eliglustat
  - Linagliptin
  - Cisapride

  Many others are classed as Minor.

No label-based warnings or contraindications are available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only insomnia-specific trial of modafinil (NCT00124384) has no available results, and the other trial was terminated after 2 participants. The mechanism of a wake-promoting agent also runs counter to the proposed use. The evidence level is therefore L5, and the score alone does not justify progressing.

**To proceed, the following is needed:**
- Published results from NCT00124384, or new controlled trials of modafinil in insomnia
- A clear mechanistic rationale for how a wake-promoting agent could benefit insomnia
- Mechanism of action data
- Review of the TGA Product Information for warnings, contraindications and interaction management

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Provigil (modafinil) prescribing information, Apotex Corp](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0391f182-1958-9fef-a944-53b229ce99e7) |
| 2026-12-01 | „Modafinil is a wake-promoting agent that is already marketed in Australia.“ → „Modafinil is a wake-promoting agent that appears in the PBS data compiled for this report.“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

