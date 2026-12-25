---
layout: default
title: Tiotropium
parent: Model Prediction Only (L5)
nav_order: 728
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "Tiotropium"
predicted_indications: ["respiratory malformation", "Rienhoff syndrome", "hyperlucent lung", "tracheal stenosis"]
description: "Tiotropium: predicted new indication Respiratory malformation (evidence level L5). In Australia: 14 PBS items (14 currently listed)"
---

# Tiotropium
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Tiotropium: Respiratory malformation
{: .text-alpha }

## One-Sentence Summary

Tiotropium is a long-acting inhaled anticholinergic bronchodilator marketed in Australia as Spiriva Respimat.
The TxGNN model predicts it may be useful for **respiratory malformation**, but no study in the data compiled for this report directly examines that condition.
The report lists **3 clinical trials** (all in cystic fibrosis) and **2 publications** that are only indirectly related.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Respiratory malformation |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (14 of 14 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 14 (valid: 14) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for tiotropium: "Tiotropium is a long-acting, antimuscarinic agent, which is often referred to as an anticholinergic. It has similar affinity to the subtypes of muscarinic receptors, M 1 to M 5. In the airways, it exhibits pharmacological effects through inhibition of M 3 -receptors at the smooth muscle leading to bronchodilation." ([DailyMed: Spiriva Handihaler (tiotropium bromide) prescribing information, Boehringer Ingelheim Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=820839ef-e53d-47e8-a3b9-d911ff92e6a9), label version 2025-11-10; accessed 2026-11-19.) Tiotropium belongs to the long-acting anticholinergic (muscarinic antagonist) class of inhaled bronchodilators. These drugs relax airway smooth muscle and may reduce airflow limitation.

The TxGNN score likely reflects the model's association between tiotropium and airway disease in general, not a specific mechanism for structural malformations. Bronchodilation could theoretically help secondary airflow limitation in some people with a malformed airway or lung. It would not correct the structural defect itself, and no study has tested this in a malformation population.

The score is a model output only and does not show that the drug works for this condition.

## Clinical Trial Evidence

The three trials below tested tiotropium via the Respimat inhaler in people with cystic fibrosis. None enrolled people with respiratory malformation, so they provide only indirect, contextual support on inhaled safety and lung function.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT01179347](https://clinicaltrials.gov/study/NCT01179347) | Phase 3 | Completed | 464 | Placebo-controlled trial of tiotropium 5 mcg once daily via Respimat for 12 weeks in cystic fibrosis, assessing efficacy and safety |
| [NCT00737100](https://clinicaltrials.gov/study/NCT00737100) | Phase 2 | Completed | 510 | Placebo-controlled dose-finding study of tiotropium 2.5 mcg and 5 mcg once daily for 12 weeks in cystic fibrosis, assessing lung function, safety and pharmacokinetics |
| [NCT02172534](https://clinicaltrials.gov/study/NCT02172534) | Phase 1 | Completed | 113 | Safety, tolerability and pharmacokinetics of single and multiple doses (28 days) in children and adults with cystic fibrosis |

## Literature Evidence

Only two of the retrieved publications touch on malformation or airway physiology. Neither studies tiotropium for respiratory malformation.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33787023](https://pubmed.ncbi.nlm.nih.gov/33787023/) | 2021 | Case report | Rev Fac Cien Med Univ Nac Cordoba | COVID-19 in a young patient with pectus excavatum (a chest wall deformity), noting that altered lung function raised the risk of severe illness; no tiotropium data |
| [40850565](https://pubmed.ncbi.nlm.nih.gov/40850565/) | 2025 | Preclinical | Chem Biol Interact | Mouse study of cholinergic mechanisms behind ventilatory dysfunction after nerve agent exposure; supports a general role for cholinergic signalling in breathing, not a malformation |

<!-- review:begin au-lt-20261225-tiotropium-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Tiotropium as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00975195](https://clinicaltrials.gov/study/NCT00975195) | Inhaled Corticosteroid Withdrawal in Patients With Chronic Obstructive Pulmonary Disease | Phase 4 | Completed | 2488 | 352.2046.61006 Boehringer Ingelheim Investigational Site · 352.2046.61001 Boehringer Ingelheim Investigational Site · 352.2046.61002 Boehringer Ingelheim Investigational Site and 3 more site(s) | 2009-02 – 2013-07 |
| [NCT00496470](https://clinicaltrials.gov/study/NCT00496470) | Evaluation of Efficacy and Safety of Symbicort® as an add-on Treatment to Spiriva® in Patients With Severe COPD. | Phase 4 | Completed | 660 | Research Site | 2007-05 – 2008-06 |
| [NCT01126437](https://clinicaltrials.gov/study/NCT01126437) | Comparison of Tiotropium in the HandiHaler Versus the Respimat in Chronic Obstructive Pulmonary Disease | Phase 3 | Completed | 17183 | 205.452.61006 Boehringer Ingelheim Investigational Site · 205.452.61002 Boehringer Ingelheim Investigational Site · 205.452.61004 Boehringer Ingelheim Investigational Site and 3 more site(s) | 2010-05 – 2013-05 |
| [NCT02296138](https://clinicaltrials.gov/study/NCT02296138) | Comparing the Efficacy of Tiotropium + Olodaterol (5/5 µg) Fixed Dose Combination (FDC) Over Tiotropium 5µg in Reducing Moderate to Severe Exacerbatio… | Phase 3 | Completed | 7903 | 1237.19.61012 Boehringer Ingelheim Investigational Site · 1237.19.61011 Boehringer Ingelheim Investigational Site · 1237.19.61008 Boehringer Ingelheim Investigational Site and 9 more site(s) | 2015-01-13 – 2017-03-29 |
| [NCT00144339](https://clinicaltrials.gov/study/NCT00144339) | Evaluation of the Long- Term Effects of Spiriva on Lung Function in COPD Patients | Phase 3 | Completed | 5993 | 205.235.0205 Boehringer Ingelheim Investigational Site · 205.235.0202 Boehringer Ingelheim Investigational Site · 205.235.0209 Boehringer Ingelheim Investigational Site and 5 more site(s) | 2002-12 |
| [NCT00387088](https://clinicaltrials.gov/study/NCT00387088) | Tiotropium / Respimat One Year Study in COPD. | Phase 3 | Completed | 3991 | 205.372.61002 Woolcock Institute of Medical Research · 205.372.61009 Thoracic & General Physician · 205.372.61005 Redcliffe Hospital and 7 more site(s) | 2006-09 |
| [NCT00845728](https://clinicaltrials.gov/study/NCT00845728) | Exacerbation Study | Phase 3 | Completed | 3439 | Novartis Investigative Site | 2009-03 – 2012-07 |
| [NCT01431274](https://clinicaltrials.gov/study/NCT01431274) | Tiotropium+Olodaterol Fixed Dose Combination (FDC) Versus Tiotropium and Olodaterol in Chronic Obstructive Pulmonary Disease (COPD) | Phase 3 | Completed | 2624 | 1237.5.61001 Boehringer Ingelheim Investigational Site · 1237.5.61002 Boehringer Ingelheim Investigational Site · 1237.5.61004 Boehringer Ingelheim Investigational Site | 2011-09 – 2013-09 |
| [NCT01202188](https://clinicaltrials.gov/study/NCT01202188) | A Study to Assess the Efficacy, Safety and Tolerability of Once-daily (q.d.) QVA149 in Patients With Moderate to Severe Chronic Obstructive Pulmonary… | Phase 3 | Completed | 2144 | Novartis Investigative Site | 2010-09 – 2012-03 |
| [NCT01854645](https://clinicaltrials.gov/study/NCT01854645) | Efficacy and Safety of PT003, PT005, and PT001 in Subjects With Moderate to Very Severe Chronic Obstructive Pulmonary Disease (COPD); (PINNACLE 1) | Phase 3 | Completed | 2103 | Pearl Investigative Site | 2013-05 – 2015-02 |
| [NCT00846586](https://clinicaltrials.gov/study/NCT00846586) | Efficacy and Safety of Indacaterol Plus Tiotropium Versus Tiotropium Alone in Patients With Chronic Obstructive Pulmonary Disease | Phase 3 | Completed | 1134 | Novartis Investigator Site | 2009-03 – 2010-03 |
| [NCT00168831](https://clinicaltrials.gov/study/NCT00168831) | Tiotropium / Respimat One-Year Study | Phase 3 | Completed | 1007 | Boehringer Ingelheim Investigational Site | 2003-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 28 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-tiotropium-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8626B | Spiriva | Tiotropium | Capsule containing powder for oral inhalation 18 micrograms (as bromide monohydrate) (for use in HandiHaler) | Valid |
| 10509D | Spiriva Respimat | Tiotropium | Solution for oral inhalation 2.5 micrograms (as bromide monohydrate) per actuation (60 actuations) | Valid |
| 10557P | Spiolto Respimat | Tiotropium + olodaterol | Solution for oral inhalation containing tiotropium 2.5 micrograms (as bromide monohydrate) with olodaterol 2.5 microgra… | Valid |
| 11043F | Spiriva Respimat | Tiotropium | Solution for oral inhalation 2.5 micrograms (as bromide monohydrate) per actuation (60 actuations) | Valid |
| 11629C | Spiriva Respimat | Tiotropium | Solution for oral inhalation 2.5 micrograms (as bromide monohydrate) per actuation (60 actuations) | Valid |
| 11892X | Braltus | Tiotropium | Capsule containing powder for oral inhalation 13 micrograms (as bromide) (for use in Zonda device) | Valid |
| 14361W | Spiriva | Tiotropium | Capsule containing powder for oral inhalation 18 micrograms (as bromide monohydrate) (for use in HandiHaler) | Valid |
| 14555C | Braltus | Tiotropium | Capsule containing powder for oral inhalation 13 micrograms (as bromide) (for use in Zonda device) | Valid |
| 14574C | Tiotropium Lupin | Tiotropium | Capsule containing powder for oral inhalation 18 micrograms (as bromide monohydrate) (for use in LupinHaler) | Valid |
| 14576E | Tiotropium Lupin | Tiotropium | Capsule containing powder for oral inhalation 18 micrograms (as bromide monohydrate) (for use in LupinHaler) | Valid |
| 14839B | Spiriva Respimat | Tiotropium | Solution for oral inhalation 2.5 micrograms (as bromide monohydrate) per actuation (60 actuations), pack of 2 | Valid |
| 14842E | Spiriva Respimat | Tiotropium | Solution for oral inhalation 2.5 micrograms (as bromide monohydrate) per actuation (60 actuations), pack of 2 | Valid |
| 14845H | Spiriva Respimat | Tiotropium | Solution for oral inhalation 2.5 micrograms (as bromide monohydrate) per actuation (60 actuations), pack of 2 | Valid |
| 14849M | Spiolto Respimat | tiotropium + olodaterol | Solution for oral inhalation containing tiotropium 2.5 micrograms (as bromide monohydrate) with olodaterol 2.5 microgra… | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-tiotropium-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Tiotropium the data hold 14 PBS item(s): 14 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Solution for oral inhalation 2.5 micrograms (as bromide monohydrate) per actuation (60 actuations) | 3 |
| Form and strength | Solution for oral inhalation 2.5 micrograms (as bromide monohydrate) per actuation (60 actuations), pack of 2 | 3 |
| Form and strength | Capsule containing powder for oral inhalation 13 micrograms (as bromide) (for use in Zonda device) | 2 |
| Form and strength | Capsule containing powder for oral inhalation 18 micrograms (as bromide monohydrate) (for use in HandiHaler) | 2 |
| Form and strength | Capsule containing powder for oral inhalation 18 micrograms (as bromide monohydrate) (for use in LupinHaler) | 2 |
| Form and strength | Solution for oral inhalation containing tiotropium 2.5 micrograms (as bromide monohydrate) with olodaterol 2.5 micrograms (as hydrochloride) per dose, 60 doses | 1 |
| Form and strength | 1 further value(s) | 1 |
| Brand listed on the PBS | Spiriva Respimat | 6 |
| Brand listed on the PBS | Braltus | 2 |
| Brand listed on the PBS | Spiriva | 2 |
| Brand listed on the PBS | Tiotropium Lupin | 2 |
| Brand listed on the PBS | Spiolto Respimat | 2 |
| Ingredient(s) | Tiotropium | 12 |
| Ingredient(s) | Tiotropium + olodaterol | 1 |
| Ingredient(s) | tiotropium + olodaterol | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 14 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-tiotropium-1 -->

## Safety Considerations

**Drug Interactions**: The interaction screen returned 100 records. The main ones are other anticholinergic agents, rated Moderate, because additive anticholinergic effects are possible:
- Hyoscyamine, atropine, scopolamine
- Glycopyrronium (including topical), clidinium, dicyclomine
- Mepenzolate, methscopolamine, propantheline, trospium
- Eluxadoline, prucalopride and inhaled rapid-acting human insulin (Moderate)
- Cimetidine (Minor)

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications, which were not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone. No trial or publication directly studies tiotropium in respiratory malformation, and the trials found were in cystic fibrosis. A fixed structural defect is also unlikely to respond to bronchodilation, so the evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data for tiotropium
- Clinical or observational studies in people with respiratory malformation
- A clear definition of which malformation types, if any, have a reversible airflow component
- Review of PI warnings and contraindications for the target population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Spiriva Handihaler (tiotropium bromide) prescribing information, Boehringer Ingelheim Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=820839ef-e53d-47e8-a3b9-d911ff92e6a9) |
| 2026-12-25 | PBS listing facts for Australia (counted over 14 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

