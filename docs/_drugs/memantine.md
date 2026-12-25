---
layout: default
title: Memantine
parent: Model Prediction Only (L5)
nav_order: 457
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "Memantine"
predicted_indications: ["pulmonary hypertension", "migraine disorder", "kyphoscoliotic heart disease", "migraine with brainstem aura"]
description: "Memantine: predicted new indication Pulmonary hypertension (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Memantine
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

## Memantine: Pulmonary hypertension
{: .text-alpha }

*Note: The data compiled for this report did not include an approved indication for memantine. The original indication is therefore not stated in the Australian licence data. Memantine is widely known as an NMDA receptor antagonist used for moderate to severe Alzheimer's disease, but this should be confirmed against the TGA-approved Product Information.*

## One-Sentence Summary

Memantine is an oral NMDA receptor antagonist marketed in Australia. The TxGNN model ranks **pulmonary hypertension** first by score, but the best-supported prediction is **migraine disorder** (rank 2), backed by **1 completed Phase 3 trial** and **about 19 publications**, including meta-analyses and a placebo-controlled RCT in related migraine entries. The evidence is promising but limited by small studies, and reviews describe it as "big promise but little evidence".

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pulmonary hypertension |
| TxGNN Prediction Score | 0.9954 |
| Evidence Level | L5 (migraine disorder) |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Proceed with Guardrails (migraine disorder); Hold for pulmonary hypertension and the other predictions |

**Overview of all 10 predictions**

| Rank | Predicted Indication | Score | Evidence Level | Decision |
|---|---|---|---|---|
| 1 | Pulmonary hypertension | 0.9954 | L5 | Hold |
| 2 | Migraine disorder | 0.9952 | L1 | Proceed with Guardrails |
| 3 | Kyphoscoliotic heart disease | 0.9943 | L5 | Hold |
| 4 | Migraine with brainstem aura | 0.9941 | L5 | Research Question |

The sections below focus on migraine disorder, the best-supported prediction.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for memantine: "Persistent activation of central nervous system N-methyl-D-aspartate (NMDA) receptors by the excitatory amino acid glutamate has been hypothesized to contribute to the symptomatology of Alzheimer’s disease. Memantine is postulated to exert its therapeutic effect through its action as a low to moderate affinity uncompetitive (open-channel) NMDA receptor antagonist which binds preferentially to the NMDA receptor-operated cation channels." ([DailyMed: memantine hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0e6977ef-6a0a-4bd9-b500-6ceb15abbd5e), label version 2026-11-11; accessed 2026-11-19.) Memantine is known to be an uncompetitive NMDA receptor antagonist, and this is the basis of the mechanistic rationale below.

Glutamate and NMDA receptors contribute to cortical spreading depression, trigeminovascular sensitisation and central sensitisation in migraine. Higher glutamate levels have been reported in migraine patients, particularly during attacks, and genes involved in glutamate signalling have been implicated in the condition. Blocking NMDA receptors could therefore plausibly reduce attack frequency.

Clinical evidence is limited. One small Phase 3 trial compares memantine with sodium valproate, and a double-blind placebo-controlled RCT exists in migraine without aura (PMID 26638119). Reviews describe the overall evidence as promising but thin.

Related migraine entries share this rationale but have only indirect evidence. These are migraine with brainstem aura and migraine susceptibility. The pulmonary hypertension prediction has a high score but only a distant mechanistic link, through NMDA signalling in the pulmonary vasculature, and no direct evidence for memantine.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04698525](https://clinicaltrials.gov/study/NCT04698525) | Phase 3 | Completed | 33 | Memantine vs sodium valproate for prophylaxis of episodic migraine. Head-to-head comparison with an active comparator; small sample limits inference |

No registered trials were found for the other predicted indications.

## Literature Evidence

Migraine disorder (most relevant publications):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33961371](https://pubmed.ncbi.nlm.nih.gov/33961371/) | 2021 | Meta-analysis of RCTs | Clin Neuropharmacol | Memantine vs placebo in migraine; efficacy described as controversial |
| [35467554](https://pubmed.ncbi.nlm.nih.gov/35467554/) | 2022 | Meta-analysis of RCTs | Clin Neuropharmacol | Effectiveness and safety of memantine vs placebo for headache |
| [34352118](https://pubmed.ncbi.nlm.nih.gov/34352118/) | 2021 | Systematic review | Headache | Efficacy and safety of memantine for prophylaxis of episodic migraine |
| [25159002](https://pubmed.ncbi.nlm.nih.gov/25159002/) | 2014 | Systematic review | Ann Pharmacother | Efficacy and safety of memantine for prevention of primary headache disorders |
| [40978493](https://pubmed.ncbi.nlm.nih.gov/40978493/) | 2025 | Network meta-analysis | Front Pharmacol | Comparative efficacy and safety of oral preventive medications for migraine in adults |
| [26638119](https://pubmed.ncbi.nlm.nih.gov/26638119/) | 2016 | RCT | Headache | Double-blind, placebo-controlled study of memantine for prophylaxis of migraine without aura |
| [36869904](https://pubmed.ncbi.nlm.nih.gov/36869904/) | 2023 | Review | Naunyn-Schmiedebergs Arch Pharmacol | Memantine and ketamine as potential anti-migraine agents |
| [34510445](https://pubmed.ncbi.nlm.nih.gov/34510445/) | 2021 | Commentary | Headache | "Big promise but little evidence" |
| [17901918](https://pubmed.ncbi.nlm.nih.gov/17901918/) | 2007 | Retrospective study | J Headache Pain | Retrospective study of memantine for migraine prevention in 60 patients |
| [39467289](https://pubmed.ncbi.nlm.nih.gov/39467289/) | 2024 | Clinical practice guideline | Ann Intern Med | 2023 VA/DoD headache guideline covering treatment and prevention of migraine |

Other predictions have little supporting literature. For pulmonary hypertension, there is only a preclinical NMDA receptor study (PMID 33500723). A nitrate derivative of memantine (MN-08) is in development for pulmonary arterial hypertension (PMID 41739394), but this is a different compound.

<!-- review:begin au-lt-20261225-memantine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Memantine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00469456](https://clinicaltrials.gov/study/NCT00469456) | Effect of Memantine on Functional Communication in Patients With Alzheimer's Disease | Phase 4 | Completed | 265 | Forest Investigative Site | 2007-04 – 2008-11 |
| [NCT01592786](https://clinicaltrials.gov/study/NCT01592786) | An Open-Label Safety Study of Memantine in Pediatric Patients With Autism, Asperger's Disorder, or Pervasive Developmental Disorder Not Otherwise Spec… | Phase 2 | Completed | 906 | Forest Investigative Site 177 | 2012-06 – 2013-08 |
| [NCT01677754](https://clinicaltrials.gov/study/NCT01677754) | A Study of RO4602522 in Participants With Moderate Severity Alzheimer Disease on Background Alzheimer Disease Therapy | Phase 2 | Completed | 542 | St Vincent's Hospital Sydney · Central Coast Neurosciences Research · Southern Neurology and 6 more site(s) | 2012-10-24 – 2015-06-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-memantine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1956Y | Memantine generichealth | Memantine | Tablet containing memantine hydrochloride 10 mg | Valid |
| 2492E | Memantine generichealth | Memantine | Tablet containing memantine hydrochloride 10 mg | Valid |
| 2513G | APO-Memantine | Memantine | Tablet containing memantine hydrochloride 20 mg | Valid |
| 9306T | APO-Memantine | Memantine | Tablet containing memantine hydrochloride 20 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-memantine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Memantine the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing memantine hydrochloride 10 mg | 2 |
| Form and strength | Tablet containing memantine hydrochloride 20 mg | 2 |
| Brand listed on the PBS | Memantine generichealth | 2 |
| Brand listed on the PBS | APO-Memantine | 2 |
| Ingredient(s) | Memantine | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-memantine-1 -->

## Safety Considerations

**Knowledge-graph contraindication signals** (from drug-disease links, not label text): liver disease, gallbladder disease and impaired renal function.

**Drug interactions** (100 interactions identified; the first 20 retrieved are summarised):
- **Moderate:** anticholinergic and antimuscarinic agents, including hyoscyamine, atropine, glycopyrronium, clidinium, dicyclomine, methscopolamine, propantheline, scopolamine, trospium and mepenzolate.
- **Minor:** ranitidine, metformin, cimetidine and potassium citrate.
- **Unknown severity:** glimepiride, doxycycline, lansoprazole, loperamide, famotidine and acetylsalicylic acid.

For migraine, the supporting material highlights monitoring tolerability, especially dizziness, headache and interactions. Please refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails (migraine disorder)**

**Rationale:**
- A completed Phase 3 trial, several meta-analyses and a placebo-controlled RCT support a plausible NMDA-mediated mechanism in migraine prophylaxis. However, the trial is small (n=33), and the authors of reviews describe the evidence as limited. The remaining predictions (pulmonary hypertension, rheumatoid arthritis and the rare disorders) should stay on **Hold**, while the migraine subtypes (brainstem aura, susceptibility) are **Research Questions** relying on extrapolated evidence.

**To proceed, the following is needed:**
- Larger, adequately powered placebo-controlled RCTs in migraine
- The approved indication, warnings and contraindications from the TGA Product Information, which were missing from the data compiled for this report
- Mechanism of action data confirmed from DrugBank
- A tolerability and interaction monitoring plan, particularly for anticholinergic co-medication, and for patients with renal or hepatic impairment
- Direct evidence for memantine before any further consideration of pulmonary hypertension

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: memantine hydrochloride prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0e6977ef-6a0a-4bd9-b500-6ceb15abbd5e) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

