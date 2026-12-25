---
layout: default
title: Duloxetine
parent: Model Prediction Only (L5)
nav_order: 234
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Duloxetine"
predicted_indications: ["benign paroxysmal torticollis of infancy", "agoraphobia", "obsessive-compulsive disorder", "schizotypal personality disorder", "paranoid personality disorder", "schizoid personality disorder", "histrionic personality disorder (disease)", "Ohdo syndrome and variants", "ligneous conjunctivitis", "blepharophimosis - intellectual disability syndrome, Ohdo type"]
description: "Duloxetine: predicted new indication Benign paroxysmal torticollis of infancy (evidence level L5). In Australia: 3 PBS items (3 currently listed)"
---

# Duloxetine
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

## Duloxetine: Benign paroxysmal torticollis of infancy
{: .text-alpha }

## One-Sentence Summary

Duloxetine is a serotonin-norepinephrine reuptake inhibitor (SNRI), originally used for major depressive disorder, anxiety disorders, fibromyalgia, myofascial pain and female stress incontinence.
The TxGNN model's top-ranked prediction is benign paroxysmal torticollis of infancy, but this has no supporting evidence. The best-supported prediction is **obsessive-compulsive disorder (OCD)**, backed by **3 registered clinical trials** and **19 publications**, mostly small studies, case reports and reviews.

This report covers OCD as the lead evidence-supported candidate. The other nine predictions have little or no supporting evidence (see the note below the Quick Overview).

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Benign paroxysmal torticollis of infancy |
| TxGNN Prediction Score | 0.9985 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (3 of 3 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 3 (valid: 3) |
| Recommended Decision | Proceed with Guardrails (research use only) |

**Note on the other predictions:**
- The top-ranked prediction, benign paroxysmal torticollis of infancy (score 0.9985), has no clinical trials or literature (L5, Hold). It is a rare infantile disorder with no plausible link to duloxetine, and duloxetine is not appropriate for routine use in infants.
- Agoraphobia (0.9984, L3) has only open-label and case-level evidence in panic disorder, not agoraphobia itself. It is a research question.
- Schizotypal, paranoid, schizoid and histrionic personality disorders, Ohdo syndrome and variants, ligneous conjunctivitis, and Ohdo-type blepharophimosis-intellectual disability syndrome all have no trials or literature (L5, Hold). Their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for duloxetine: "Although the exact mechanisms of the antidepressant, central pain inhibitory and anxiolytic actions of duloxetine in humans are unknown, these actions are believed to be related to its potentiation of serotonergic and noradrenergic activity in the CNS." ([DailyMed: Duloxetine Delayed-Release (duloxetine hydrochloride) prescribing information, Golden State Medical Supply, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=00628e5e-4c5b-2573-e063-6294a90a0e3b), label version 2026-08-20; accessed 2026-11-19.) Based on known pharmacology, duloxetine inhibits the reuptake of both serotonin and norepinephrine. Serotonergic reuptake inhibition is the core mechanism of drug treatment for OCD, and duloxetine has potent serotonin reuptake inhibition in addition to its noradrenergic effect.

Duloxetine is already used for depression and anxiety disorders, which frequently co-occur with OCD and share serotonergic treatment targets. Small studies, including a double-blind controlled augmentation trial in resistant OCD and open-label studies, suggest benefit.

Reviews note that SNRIs are less well established than SSRIs for OCD. The evidence base is small, with only a Phase 4 trial of 20 participants and no Phase 3 RCT. Larger controlled trials are needed before use can be recommended.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00464698](https://clinicaltrials.gov/study/NCT00464698) | Phase 4 | Completed | 20 | Directly tests duloxetine efficacy in OCD. The small sample limits conclusions. No results summary is available in the data compiled. |
| [NCT01404871](https://clinicaltrials.gov/study/NCT01404871) | N/A | Completed | 26 | Studies predictors of medication response in OCD. Participants are randomised to clomipramine or escitalopram, and those who have previously tried these may take duloxetine instead. Not a direct efficacy test. |
| [NCT02476136](https://clinicaltrials.gov/study/NCT02476136) | N/A | Unknown | 8,800 | Individual patient data meta-analysis of initial severity and antidepressant efficacy in anxiety disorders. Not specific to duloxetine in OCD. |

No ANZCTR trial identifiers were found in the data compiled for this report.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [27811556](https://pubmed.ncbi.nlm.nih.gov/27811556/) | 2016 | RCT (double-blind) | J Clin Psychopharmacol | Evaluates duloxetine augmentation in resistant OCD. |
| [25637377](https://pubmed.ncbi.nlm.nih.gov/25637377/) | 2015 | Open-label study | Int J Neuropsychopharmacol | Investigates duloxetine efficacy for DSM-IV OCD. |
| [31749717](https://pubmed.ncbi.nlm.nih.gov/31749717/) | 2019 | Systematic review | Front Psychiatry | Reviews duloxetine in psychiatric disorders beyond major depression and generalised anxiety disorder. |
| [16669725](https://pubmed.ncbi.nlm.nih.gov/16669725/) | 2006 | Review | J Clin Psychiatry | Critical review of the antiobsessional properties of SNRIs (venlafaxine, clomipramine) as an alternative to SSRIs. |
| [24766145](https://pubmed.ncbi.nlm.nih.gov/24766145/) | 2014 | Review | Expert Opin Pharmacother | Reviews double-blind studies of serotonergic antidepressants in OCD. |
| [28477500](https://pubmed.ncbi.nlm.nih.gov/28477500/) | 2017 | Meta-analysis | J Affect Disord | OCD shows a reduced placebo and antidepressant response compared with other anxiety disorders. |
| [18208931](https://pubmed.ncbi.nlm.nih.gov/18208931/) | 2008 | Case series | J Psychopharmacol | Switching from serotonin reuptake inhibitors to duloxetine in resistant OCD. |
| [39735048](https://pubmed.ncbi.nlm.nih.gov/39735048/) | 2024 | Case report | Cureus | Supratherapeutic duloxetine plus cognitive-behavioural therapy in severe treatment-resistant OCD with comorbid depression. |
| [19483491](https://pubmed.ncbi.nlm.nih.gov/19483491/) | 2009 | Case report | Clin Neuropharmacol | High-dose duloxetine in treatment-resistant OCD with sustained full remission. |
| [22567604](https://pubmed.ncbi.nlm.nih.gov/22567604/) | 2012 | Case report | Innov Clin Neurosci | Suprathreshold duloxetine in treatment-resistant depression, anorexia nervosa and OCD. |

---

<!-- review:begin au-lt-20261225-duloxetine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Duloxetine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00985504](https://clinicaltrials.gov/study/NCT00985504) | A Study of Patients With Major Depressive Disorder and Residual Apathy | Phase 4 | Completed | 483 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2009-09 – 2010-12 |
| [NCT01089556](https://clinicaltrials.gov/study/NCT01089556) | A Study in Painful Diabetic Neuropathy | Phase 3 | Completed | 811 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2010-03 – 2011-11 |
| [NCT02497287](https://clinicaltrials.gov/study/NCT02497287) | A Long-term, Safety and Efficacy Study of Intranasal Esketamine in Treatment-resistant Depression | Phase 3 | Completed | 802 | Adelaide · Caulfield · Frankston and 1 more site(s) | 2015-09-30 – 2017-10-28 |
| [NCT00122837](https://clinicaltrials.gov/study/NCT00122837) | A Comparison of Duloxetine Hydrochloride, Marketed Comparator, and Placebo in the Treatment of Generalized Anxiety Disorder | Phase 3 | Completed | 560 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. test | 2005-04 – 2007-01 |
| [NCT00351910](https://clinicaltrials.gov/study/NCT00351910) | Efficacy of Seroquel SR in Combination With an Antidepressant in Treatment of Major Depressive Disorder | Phase 3 | Completed | 494 | Research Site | 2006-05 – 2007-04 |
| [NCT00125892](https://clinicaltrials.gov/study/NCT00125892) | A Study of Duloxetine in the Treatment of Fibromyalgia | Phase 3 | Completed | 320 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Monday - Friday from 9:00 AM to 5:00PM Eastern Time (UTC/GMT - 5 hours , EST) or speak with your personal physician | 2005-07 – 2007-03 |
| [NCT00191685](https://clinicaltrials.gov/study/NCT00191685) | Duloxetine in the Treatment of Melancholic Depression | Phase 3 | Completed | 200 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri 9 am - 5 pm Eastern Time(UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2004-05 – 2005-09 |
| [NCT01369095](https://clinicaltrials.gov/study/NCT01369095) | Efficacy and Safety of Fixed Doses of BMS 820836 in the Treatment of Patients With Treatment Resistant Major Depression | Phase 2 | Completed | 976 | Local Institution | 2011-07 – 2013-05 |
| [NCT00599911](https://clinicaltrials.gov/study/NCT00599911) | Dose-finding Study With Lu AA24530 in Major Depressive Disorder | Phase 2 | Completed | 652 | AU002 · AU001 · AU003 and 2 more site(s) | 2007-10 – 2009-04 |
| [NCT00475696](https://clinicaltrials.gov/study/NCT00475696) | Urge Incontinence Bladder Overactivity Study | Phase 2 | Completed | 300 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2002-11 – 2005-03 |
| [NCT02174822](https://clinicaltrials.gov/study/NCT02174822) | A Phase 1, Drug Interaction Study Between AVP-786 and Paroxetine and Between AVP-786 and Duloxetine in Healthy Subjects | Phase 1 | Completed | 56 | Nucleus Network | 2014-01 – 2014-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 11 record(s) found; 11 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-duloxetine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 9155W | APO-Duloxetine | Duloxetine | Capsule 30 mg (as hydrochloride) | Valid |
| 9156X | APO-Duloxetine | Duloxetine | Capsule 60 mg (as hydrochloride) | Valid |
| 14712H | APO-Duloxetine | Duloxetine | Capsule 60 mg (as hydrochloride) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-duloxetine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Duloxetine the data hold 3 PBS item(s): 3 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 60 mg (as hydrochloride) | 2 |
| Form and strength | Capsule 30 mg (as hydrochloride) | 1 |
| Brand listed on the PBS | APO-Duloxetine | 3 |
| Ingredient(s) | Duloxetine | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 3 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-duloxetine-1 -->

## Safety Considerations

Warnings and contraindications from the product label were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for these.

**Conditions linked to duloxetine contraindications or cautions (from a knowledge graph, not label text):**
- Cardiovascular: hypertension, orthostatic hypotension, postural orthostatic tachycardia syndrome, multiple system atrophy
- Neurological and psychiatric: epilepsy, bipolar disorder, major affective disorder, substance abuse/dependence, neuroleptic malignant syndrome, serotonin syndrome
- Hepatic: liver disease, cirrhosis, fatty liver disease, hepatitis, gallbladder disease
- Other: hyperglycaemia, blood coagulation disease, angle-closure glaucoma, inappropriate ADH syndrome (including nephrogenic form)

**Drug interactions:** The interaction screen returned 100 entries. The examples below are from the first 20 reviewed.
- **Major:** bupropion, lorcaserin, diethylpropion, dolasetron, dexfenfluramine
- **Moderate:** epinephrine, morphine, acetylsalicylic acid (aspirin), cimetidine, picosulfuric acid, polyethylene glycol with electrolytes, difenoxin, diphenoxylate, dronabinol
- **Minor:** famotidine, ranitidine, rabeprazole, dexlansoprazole, aluminium hydroxide, calcium carbonate

The remaining 80 entries were not reviewed here. Review the full interaction list before any clinical use.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails (research use only)**

**Rationale:**
OCD is the only prediction with direct duloxetine studies, including one small double-blind augmentation RCT, open-label studies and a completed Phase 4 trial (N=20). The evidence is small and has no Phase 3 confirmation, and SNRIs are considered less established than SSRIs in OCD, so this supports further research rather than clinical adoption. The other nine predictions should be on Hold or treated as research questions only (agoraphobia).

**To proceed, the following is needed:**
- Larger, adequately powered controlled trials of duloxetine in OCD, with a comparison against first-line SSRIs
- Mechanism of action data for duloxetine
- The approved indications and the label warnings and contraindications from the TGA Product Information
- A review of the full drug interaction list, especially for serotonergic combinations
- A safety monitoring plan, including for comorbid bipolar disorder, hepatic disease and cardiovascular risk

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not currently available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Duloxetine Delayed-Release (duloxetine hydrochloride) prescribing information, Golden State Medical Supply, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=00628e5e-4c5b-2573-e063-6294a90a0e3b) |
| 2026-12-25 | PBS listing facts for Australia (counted over 3 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 11 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

