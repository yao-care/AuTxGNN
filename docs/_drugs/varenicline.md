---
layout: default
title: Varenicline
parent: Model Prediction Only (L5)
nav_order: 770
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Varenicline: predicted new indication Migraine disorder (evidence level L5). Approved use: Not stated in the data compiled for this report (varenicline is known…"
monitor_inn: "Varenicline"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "congenital hypotrichosis milia", "hypotrichosis simplex of the scalp", "diffuse alopecia areata", "alopecia", "open-angle glaucoma", "primary hereditary glaucoma", "headache disorder", "pulmonary hypertension"]
---

# Varenicline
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

## Varenicline: From Smoking Cessation to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Varenicline is a nicotinic receptor partial agonist, marketed in Australia as VARENAPIX 1 mg tablets. The TxGNN model predicts it may be effective for **migraine disorder**, but this is a computational prediction only. There are **no registered clinical trials** and **no publications** showing efficacy in migraine.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report (varenicline is known as a smoking cessation aid) |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (3 of 3 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 3 (valid: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for varenicline: "Varenicline binds with high affinity and selectivity at α4β2 neuronal nicotinic acetylcholine receptors. The efficacy of CHANTIX in smoking cessation is believed to be the result of varenicline's activity at α4β2 sub-type of the nicotinic receptor where its binding produces agonist activity, while simultaneously preventing nicotine binding to these receptors." ([DailyMed: Chantix (varenicline tartrate) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f0ff4f27-5185-4881-a749-c6b7a0ca5696), label version 2026-01-23; accessed 2026-11-19.) Based on known pharmacology, varenicline is a partial agonist of alpha4beta2 nicotinic acetylcholine receptors and a full agonist of alpha7 receptors. Its established use is smoking cessation, where it reduces cravings and withdrawal symptoms.

Nicotinic and cholinergic signalling has been loosely linked to pain modulation and cortical spreading depression. However, no established mechanism connects varenicline to migraine treatment. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should not be read as clinical support.

The second-ranked prediction, migraine with brainstem aura, is a subtype of migraine and has no independent evidence. Lower-ranked predictions (hair disorders such as alopecia, glaucoma, headache disorder and pulmonary hypertension) also lack supporting evidence. The retrieved literature for headache disorder and pulmonary hypertension concerns smoking cessation and adverse events, not treatment of those conditions.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No publications show varenicline efficacy in migraine. The only publication retrieved for this prediction is a case report of an adverse event.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [19585710](https://pubmed.ncbi.nlm.nih.gov/19585710/) | 2009 | Case report | Therapie | Cardiac arrest reported in a patient taking varenicline; not relevant to migraine efficacy |

For the related prediction of headache disorder, the retrieved papers (for example the EAGLES randomised trial, PMID [27116918](https://pubmed.ncbi.nlm.nih.gov/27116918/), and a report of bath-related headache induced by varenicline, PMID [23175211](https://pubmed.ncbi.nlm.nih.gov/23175211/)) cover smoking cessation and safety. Headache appears as an adverse event, not a treatment target.

<!-- review:begin au-lt-20261225-varenicline-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Varenicline as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01456936](https://clinicaltrials.gov/study/NCT01456936) | Study Evaluating The Safety And Efficacy Of Varenicline and Bupropion For Smoking Cessation In Subjects With And Without A History Of Psychiatric Diso… | Phase 4 | Completed | 8144 | Royal Brisbane & Women's Hospital · Monash Alfred Psychiatry Research Centre | 2011-11 – 2015-01 |
| [NCT01574703](https://clinicaltrials.gov/study/NCT01574703) | Study To Evaluate Cardiac Assessments Following Different Treatments Of Smoking Cessation Medications In Subjects With And Without Psychiatric Disorde… | Phase 4 | Completed | 4595 | Monash Alfred Psychiatry Research Centre | 2012-05 – 2015-07 |
| [NCT01370356](https://clinicaltrials.gov/study/NCT01370356) | A Study To Evaluate The Efficacy And Safety Of Varenicline Compared To Placebo For Smoking Cessation Through Reduction | Phase 4 | Completed | 1510 | Australian Clinical Research Network · Brisbane South Clinical Research Centre · Royal Brisbane and Women's Hospital and 1 more site(s) | 2011-07 – 2013-07 |
| [NCT01244061](https://clinicaltrials.gov/study/NCT01244061) | A Multi-National Study To Assess How Effective And Safe The Smoking Cessation Medicine Varenicline Is In Smokers Who Have Already Tried Varenicline In… | Phase 4 | Completed | 498 | Australian Clinical Research Network · Royal Brisbane and Women's Hospital · AusTrials Australia and 1 more site(s) | 2010-12 – 2012-11 |
| [NCT00282984](https://clinicaltrials.gov/study/NCT00282984) | Efficacy and Safety of Varenicline in Smokers With Cardiovascular Disease Who Wish to Quit Smoking | Phase 3 | Completed | 714 | Pfizer Investigational Site | 2006-02 – 2008-08 |
| [NCT01141855](https://clinicaltrials.gov/study/NCT01141855) | Smoking Termination Opportunity for inPatients | Phase 2/3 | Completed | 392 | Royal Adelaide Hospital · The Queen Elizabeth Hospital · Lyell McEwin Health Service | 2008-05 – 2011-12 |
| [NCT00143299](https://clinicaltrials.gov/study/NCT00143299) | A 52-Week Placebo-Controlled Study Evaluating the Safety of Varenicline | Phase 3 | Completed | 375 | Pfizer Investigational Site | 2003-10 – 2005-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 7 record(s) found; 7 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-varenicline-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 5469W | VARENAPIX | Varenicline | Tablet 1 mg | Valid |
| 9128K | PHARMACOR VARENICLINE | Varenicline | Box containing 11 tablets 0.5 mg and 42 tablets 1 mg | Valid |
| 9129L | VARENAPIX | Varenicline | Tablet 1 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-varenicline-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Varenicline the data hold 3 PBS item(s): 3 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 1 mg | 2 |
| Form and strength | Box containing 11 tablets 0.5 mg and 42 tablets 1 mg | 1 |
| Brand listed on the PBS | VARENAPIX | 2 |
| Brand listed on the PBS | PHARMACOR VARENICLINE | 1 |
| Ingredient(s) | Varenicline | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 3 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-varenicline-1 -->

## Safety Considerations

- **Disease-related cautions (knowledge graph, not label text)**: The TxGNN knowledge graph links varenicline to contraindication edges for anxiety disorder, neurotic disorder, dysthymic disorder, bipolar disorder, major affective disorder, substance abuse/dependence, schizophrenia, acute coronary syndrome, peripheral vascular disease, intermittent vascular claudication and peripheral arterial disease. These must be verified against the approved label.
- **Drug Interactions**: 100 interactions were identified in the DDI database. Cimetidine is the only one graded (Minor). Others, such as metformin, glimepiride, rosiglitazone, omeprazole, pantoprazole, lansoprazole, morphine, simvastatin, prednisone, doxycycline and epinephrine, are of unknown severity.
- **Reported adverse events in the literature**: headache (including bath-related headache), cardiac arrest (case report), and diffuse exanthema (case report).

Please refer to the TGA-approved Product Information (PI) for formal warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (L5), with no trials, no efficacy literature and no plausible established mechanism. Headache is a known adverse effect of varenicline, which argues against a migraine benefit.

**To proceed, the following is needed:**
- Mechanism of action data and a credible mechanistic link between nicotinic receptor activity and migraine
- Preclinical or pilot clinical evidence of benefit in migraine
- The TGA PI warnings and contraindications, and the approved indication for ARTG 5469W
- Review of the psychiatric and cardiovascular cautions in a migraine population
- Severity grading for the unclassified drug interactions

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Chantix (varenicline tartrate) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f0ff4f27-5185-4881-a749-c6b7a0ca5696) |
| 2026-12-25 | PBS listing facts for Australia (counted over 3 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 7 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

