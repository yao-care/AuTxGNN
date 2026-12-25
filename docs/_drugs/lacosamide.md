---
layout: default
title: Lacosamide
parent: Model Prediction Only (L5)
nav_order: 405
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Lacosamide"
predicted_indications: ["manic bipolar affective disorder", "Tourette syndrome", "trichotillomania", "nephrogenic syndrome of inappropriate antidiuresis", "migraine disorder", "insomnia (disease)", "migraine with brainstem aura", "myofascial pain syndrome", "obsessive-compulsive disorder", "papillary conjunctivitis"]
description: "Lacosamide: predicted new indication Manic bipolar affective disorder (evidence level L5). In Australia: at least 20 PBS items"
---

# Lacosamide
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

## Lacosamide: Manic bipolar affective disorder
{: .text-alpha }

*Note: the data compiled for this report contain no approved-indication text for the Australian listing. The original indication is therefore not confirmed from the registry. Lacosamide is a recognised antiseizure medicine, but this is general knowledge, not a data-supported statement.*

## One-Sentence Summary

Lacosamide is an antiseizure medicine with one Australian listing, although the listing carries no indication text.
The TxGNN model predicts it may be effective for **migraine disorder** (the top-ranked prediction, manic bipolar affective disorder, has weaker evidence).
Migraine currently has **4 registered clinical trials** (3 Phase 3, 1 Phase 2) and **a published randomised double-blind trial (2026)** supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Manic bipolar affective disorder |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 (migraine disorder), by the compiled assessment. Strict application of the rules would give a lower level, since the Phase 3 trials are active-comparator or pilot designs and outcome data are unverified |
| Australia Market Status | Listed on the PBS Schedule (at least 20 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | at least 20 |
| Recommended Decision | Proceed with Guardrails (migraine disorder) |

**Candidate overview.** Ten indications were predicted. Only migraine disorder has substantial clinical evidence.

| Rank | Predicted Indication | TxGNN Score | Evidence Level | Recommendation |
|---|---|---|---|---|
| 1 | Manic bipolar affective disorder | 0.9996 | L5 | Research Question |
| 2 | Tourette syndrome | 0.9995 | L5 | Hold |
| 3 | Trichotillomania | 0.9992 | L5 | Hold |
| 4 | Nephrogenic syndrome of inappropriate antidiuresis | 0.9991 | L5 | Hold |
| 5 | **Migraine disorder** | 0.9987 | L1 | Proceed with Guardrails |
| 6 | Insomnia | 0.9983 | L5 | Hold |
| 7 | Migraine with brainstem aura | 0.9982 | L5 | Research Question |
| 8 | Myofascial pain syndrome | 0.9981 | L5 | Research Question |
| 9 | Obsessive-compulsive disorder | 0.9978 | L5 | Hold |
| 10 | Papillary conjunctivitis | 0.9972 | L5 | Hold |

The sections below focus on migraine disorder. Bipolar disorder is discussed briefly.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for lacosamide: "The precise mechanism by which Lacosamide oral solution exerts its antiepileptic effects in humans remains to be fully elucidated. In vitro electrophysiological studies have shown that lacosamide selectively enhances slow inactivation of voltage-gated sodium channels, resulting in stabilization of hyperexcitable neuronal membranes and inhibition of repetitive neuronal firing." ([DailyMed: Lacosamide Oral Solution (lacosamide) prescribing information, AvKARE](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5b10986e-0809-b6d1-e063-6394a90a5738), label version 2026-09-09; accessed 2026-11-19.) Based on the literature, lacosamide enhances slow inactivation of voltage-gated sodium channels and may modulate collapsin response mediator protein 2 (CRMP2).

Migraine involves neuronal hyperexcitability and release of calcitonin gene-related peptide (CGRP) in the trigeminal system. Sodium channel blockade is plausibly relevant. In mice, lacosamide affected cortical spreading depolarisation, a standard model of migraine aura. Preclinical work also suggests it inhibits CGRP release via CRMP2. Other antiseizure medicines (such as topiramate) are already used for migraine prevention, which supports the biological reasonableness of the prediction.

For bipolar disorder, the same sodium channel mechanism is shared with mood-stabilising antiseizure drugs such as lamotrigine and carbamazepine. Clinical support is thin: a retrospective 30-day comparison, a 12-week open-label pilot in bipolar depression, and case reports. One case report describes lacosamide-precipitated neutropenia in a patient with bipolar disorder.

## Clinical Trial Evidence

Migraine disorder:

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT05851781](https://clinicaltrials.gov/study/NCT05851781) | Phase 3 | Completed | 600 | Lacosamide vs propranolol in migraine; primary outcome is reduction in monthly migraine days and ≥50% responder rate |
| [NCT06243692](https://clinicaltrials.gov/study/NCT06243692) | Phase 3 | Unknown | 600 | Lacosamide vs topiramate in migraine, with the same outcome measures; no results confirmed |
| [NCT05632133](https://clinicaltrials.gov/study/NCT05632133) | Phase 3 (labelled) | Completed | 200 | Randomised pilot of lacosamide 50 mg twice daily plus ibuprofen vs ibuprofen alone; serum CGRP measured (biomarker-focused) |
| [NCT00440518](https://clinicaltrials.gov/study/NCT00440518) | Phase 2 | Completed | 218 | Double-blind, placebo-controlled trial of lacosamide 100 and 300 mg/day for migraine prophylaxis; results not provided |

Other predicted indications:

| Indication | Trial | Phase | Status | Enrolment | Relevance |
|---|---|---|---|---|---|
| Myofascial pain syndrome | [NCT00401830](https://clinicaltrials.gov/study/NCT00401830) | Phase 2 | Completed | 159 | Placebo-controlled trial of 400 mg/day in fibromyalgia syndrome; outcomes not provided, so the indication match is uncertain |
| Obsessive-compulsive disorder | [NCT03271528](https://clinicaltrials.gov/study/NCT03271528) | Phase 1 | Completed | 66 | Alcohol craving in heavy drinkers; **not relevant to OCD** |

No Australian (ANZCTR) trial identifiers were available in the data compiled for this report. No clinical trials are registered for bipolar disorder.

## Literature Evidence

Migraine disorder:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [41863672](https://pubmed.ncbi.nlm.nih.gov/41863672/) | 2026 | RCT | Molecular Neurobiology | Lacosamide vs propranolol in episodic migraine; randomised double-blind trial of efficacy and safety as an alternative for patients who cannot tolerate propranolol |
| [38502425](https://pubmed.ncbi.nlm.nih.gov/38502425/) | 2024 | RCT | Acta Neurologica Belgica | Effect of lacosamide on serum CGRP levels in episodic migraine |
| [22779776](https://pubmed.ncbi.nlm.nih.gov/22779776/) | 2013 | Systematic review / meta-analysis | Epilepsia | Adverse event profile of lacosamide across randomised trials (epilepsy populations) |
| [40670944](https://pubmed.ncbi.nlm.nih.gov/40670944/) | 2025 | Preclinical (mouse) | J Headache Pain | Effect of lacosamide on cortical spreading depolarisation |
| [27917413](https://pubmed.ncbi.nlm.nih.gov/27917413/) | 2016 | Preclinical | Pain Reports | (S)-Lacosamide in preclinical models of cephalic pain via CRMP2 and CGRP release |
| [22862686](https://pubmed.ncbi.nlm.nih.gov/22862686/) | 2012 | Review | Expert Opin Emerg Drugs | Emerging treatments for chronic and refractory chronic migraine |

Bipolar disorder (for context):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [30251375](https://pubmed.ncbi.nlm.nih.gov/30251375/) | 2018 | Retrospective cohort | Psychiatry Clin Neurosci | 30-day comparison of lacosamide with other antiepileptics in bipolar disorder without epilepsy |
| [33666402](https://pubmed.ncbi.nlm.nih.gov/33666402/) | 2021 | Open-label pilot trial | J Clin Psychopharmacol | 12-week trial of lacosamide in bipolar depression |
| [29253680](https://pubmed.ncbi.nlm.nih.gov/29253680/) | 2018 | Prospective cohort | Epilepsy Behav | Lacosamide effect on depression and anxiety symptoms in focal refractory epilepsy |
| [30275630](https://pubmed.ncbi.nlm.nih.gov/30275630/) | 2018 | Case report | Indian J Psychol Med | Lacosamide-precipitated neutropenia in a patient with bipolar disorder and epilepsy |

For Tourette syndrome, the only relevant literature is a review of tics induced by antiepileptic drugs ([32804278](https://pubmed.ncbi.nlm.nih.gov/32804278/)), which points to a possible adverse effect rather than benefit.

<!-- review:begin au-lt-20261225-lacosamide-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Lacosamide as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01243177](https://clinicaltrials.gov/study/NCT01243177) | Trial Comparing the Efficacy and Safety of Lacosamide (LCM) to Carbamazepine Controlled-Release (CBZ-CR); Initial Monotherapy in Epilepsy; Subjects Ag… | Phase 3 | Completed | 888 | 106 · 109 · 102 and 6 more site(s) | 2011-04 – 2015-08 |
| [NCT01465997](https://clinicaltrials.gov/study/NCT01465997) | Evaluating Long Term Safety of Lacosamide (LCM) to Carbamazepine Controlled-release (CBZ-CR); Initial Monotherapy in Epilepsy Subjects 16 Years and Ol… | Phase 3 | Completed | 551 | 104 · 105 · 106 and 4 more site(s) | 2012-05 – 2017-01 |
| [NCT01964560](https://clinicaltrials.gov/study/NCT01964560) | A Clinical Study to Investigate the Efficacy and Safety of Lacosamide as an Add on Therapy in Children With Epilepsy With Partial-onset Seizures | Phase 3 | Completed | 540 | Ep0034 200 · Ep0034 203 · Ep0034 205 | 2014-08-13 – 2022-04-13 |
| [NCT00520741](https://clinicaltrials.gov/study/NCT00520741) | Trial to Demonstrate the Efficacy and Safety of Conversion to Lacosamide Monotherapy for Partial-onset Seizures | Phase 3 | Completed | 426 | 421 · 425 · 423 and 4 more site(s) | 2007-08 – 2012-12 |
| [NCT01921205](https://clinicaltrials.gov/study/NCT01921205) | Study to Investigate Lacosamide as Add-on Therapy in Subjects ≥4 Years to <17 Years of Age With Partial Onset Seizures | Phase 3 | Completed | 404 | 200 · 203 · 205 | 2013-08-29 – 2017-01-24 |
| [NCT00515619](https://clinicaltrials.gov/study/NCT00515619) | Assess Safety and Efficacy of Lacosamide in Patients With Partial Seizures | Phase 3 | Completed | 376 | Randwick · Maroochydore · Woodville and 4 more site(s) | 2004-12 – 2010-08 |
| [NCT00530855](https://clinicaltrials.gov/study/NCT00530855) | Trial to Assess Long-term Lacosamide (LCM) Monotherapy Use and Safety of LCM Monotherapy and Adjunctive Therapy for Partial-onset Seizures | Phase 3 | Completed | 322 | 421 · 425 · 423 and 2 more site(s) | 2008-02 – 2014-12 |
| [NCT02408523](https://clinicaltrials.gov/study/NCT02408523) | A Study to Assess the Safety and Efficacy of Lacosamide Versus Placebo (a Pill Without Active Medication) in Patients With Idiopathic Generalised Epil… | Phase 3 | Completed | 242 | Sp0982 981 · Sp0982 980 · Sp0982 985 and 1 more site(s) | 2015-04 – 2019-06 |
| [NCT02408549](https://clinicaltrials.gov/study/NCT02408549) | Safety and Efficacy of Lacosamide as Additional Therapy in Patients Suffering From Epileptic Tonic-Clonic Seizures | Phase 3 | Completed | 239 | Ep0012 980 · Ep0012 985 · Ep0012 986 and 1 more site(s) | 2015-08-03 – 2023-03-30 |
| [NCT01484977](https://clinicaltrials.gov/study/NCT01484977) | eValuation of the Efficacy and toleRability of Vimpat When Added to lEvetiracetam | Phase 3 | Completed | 120 | 075 · 079 | 2011-12 – 2013-12 |
| [NCT04519645](https://clinicaltrials.gov/study/NCT04519645) | A Study to Evaluate the Efficacy, Safety, and Pharmacokinetics of Lacosamide in Neonates With Repeated Electroencephalographic Neonatal Seizures | Phase 2 | Terminated | 29 | Sp0968 302 · Sp0968 301 | 2021-03-31 – 2024-10-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 11 record(s) found; 11 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-lacosamide-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 9333F | Lacosamide ARX | Lacosamide | Tablet 50 mg | Valid |
| 10293R | Lacosamide ARX | Lacosamide | Tablet 50 mg | Valid |
| 11694L | Vimpat | Lacosamide | Oral solution 10 mg per mL, 200 mL | Valid |
| 12626M | Lacosamide ARX | Lacosamide | Tablet 50 mg | Valid |
| 12627N | Lacosamide ARX | Lacosamide | Tablet 150 mg | Valid |
| 12628P | Vimpat | Lacosamide | Oral solution 10 mg per mL, 200 mL | Valid |
| 12633X | Lacosamide Sandoz | Lacosamide | Tablet 100 mg | Valid |
| 12634Y | Lacosamide ARX | Lacosamide | Tablet 100 mg | Valid |
| 12649R | Vimcosa | Lacosamide | Tablet 150 mg | Valid |
| 12658F | Lacosamide ARX | Lacosamide | Tablet 200 mg | Valid |
| 13838H | Lacosamide ARX | Lacosamide | Tablet 150 mg | Valid |
| 13839J | Lacosamide ARX | Lacosamide | Tablet 100 mg | Valid |
| 13867W | Lacosamide ARX | Lacosamide | Tablet 100 mg | Valid |
| 13949E | Lacosamide ARX | Lacosamide | Tablet 200 mg | Valid |
| 13951G | Lacosamide ARX | Lacosamide | Tablet 200 mg | Valid |
| 14011K | Lacosamide ARX | Lacosamide | Tablet 50 mg | Valid |
| 14013M | Vimpat | Lacosamide | Oral solution 10 mg per mL, 200 mL | Valid |
| 14048J | Vimpat | Lacosamide | Oral solution 10 mg per mL, 200 mL | Valid |
| 14049K | Lacosamide ARX | Lacosamide | Tablet 50 mg | Valid |
| 14053P | Lacosamide ARX | Lacosamide | Tablet 150 mg | Valid |

The table shows 20 of 25 PBS items for this ingredient in these data (items on the current PBS Schedule first).

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items shown in the table above are single-ingredient oral products, including 50 mg, 100 mg and 150 mg tablets and an oral solution; the Quick Overview and the table show their current PBS Schedule status.

<!-- review:begin au-lic-20261117-lacosamide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Only one single-ingredient, valid listing was identified. Other strengths and formulations were not found in the data compiled for this report." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-lacosamide-1 -->

<!-- review:begin au-lf-20261225-lacosamide-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Lacosamide the data hold 20 PBS item(s): 20 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 50 mg | 5 |
| Form and strength | Oral solution 10 mg per mL, 200 mL | 4 |
| Form and strength | Tablet 150 mg | 4 |
| Form and strength | Tablet 100 mg | 4 |
| Form and strength | Tablet 200 mg | 3 |
| Brand listed on the PBS | Lacosamide ARX | 14 |
| Brand listed on the PBS | Vimpat | 4 |
| Brand listed on the PBS | Lacosamide Sandoz | 1 |
| Brand listed on the PBS | Vimcosa | 1 |
| Ingredient(s) | Lacosamide | 20 |

Source: PBS Schedule items as held in the data used for this report; counted over 20 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-lacosamide-1 -->

## Safety Considerations

Warnings and contraindication text from the Australian Product Information were not available. Please refer to the TGA-approved Product Information (PI) for these.

- **Knowledge-graph contraindication signals** (from drug-disease links, not label text): multiple system atrophy, postural orthostatic tachycardia syndrome, orthostatic hypotension, liver disease, gallbladder disease, atrial fibrillation, atrial flutter, coronary artery disease, myocardial ischaemia, atrioventricular block, sick sinus syndrome and familial sick sinus syndrome. These indicate cardiac conduction and rhythm concerns that should be checked against the PI.
- **Drug interactions:** 25 interactions were recorded; 20 are listed in the data compiled for this report. **Major:** dolasetron, ceritinib, siponimod. **Moderate (examples):** clarithromycin, ethanol, cobicistat, chloroquine, hydroxychloroquine, mefloquine, lidocaine, ketoconazole, pasireotide, alectinib, brigatinib, crizotinib, fingolimod, idelalisib, imatinib, ozanimod, sunitinib. Many involve additive effects on cardiac conduction (such as PR or QT prolongation), which is consistent with the cardiac signals above.
- **Literature signal:** a case report of neutropenia in a patient with bipolar disorder.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails (migraine disorder). Hold for the other predicted indications without clinical support.**

**Rationale:**
- Migraine has a plausible mechanism, preclinical support, one completed Phase 2 placebo-controlled trial and a published 2026 randomised trial against propranolol. However, the Phase 3 trials are active-comparator or pilot designs, one has unknown status, and placebo-controlled results are unverified. Bipolar disorder remains a research question, and the remaining indications lack supporting evidence.

**To proceed, the following is needed:**
- Results of the Phase 2 placebo-controlled migraine trial (NCT00440518), and confirmation of outcomes and data provenance for the Phase 3 trials, given that several similar registrations with matching enrolment sizes exist
- The status of NCT06243692, and full-text review of PMID 41863672
- The Australian PI warnings and contraindications and the approved indication text, with a focus on cardiac conduction risk
- A cardiac screening and interaction-management plan, including ECG review for patients with conduction disease or on interacting drugs
- Mechanism of action data from DrugBank
- A decision on whether an Australian trial registration (ANZCTR) or PBS review would be needed for a migraine indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lacosamide Oral Solution (lacosamide) prescribing information, AvKARE](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5b10986e-0809-b6d1-e063-6394a90a5738) |
| 2026-12-25 | PBS listing facts for Australia (counted over 20 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 11 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

