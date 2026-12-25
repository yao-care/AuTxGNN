---
layout: default
title: Mirtazapine
parent: Model Prediction Only (L5)
nav_order: 482
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
monitor_inn: "Mirtazapine"
predicted_indications: ["Ohdo syndrome and variants", "blepharophimosis - intellectual disability syndrome, Ohdo type", "benign paroxysmal torticollis of infancy"]
description: "Mirtazapine: predicted new indication Ohdo syndrome and variants (evidence level L5). In Australia: 12 PBS items (12 currently listed)"
---

# Mirtazapine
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

## Mirtazapine: Ohdo syndrome and variants
{: .text-alpha }

## One-Sentence Summary

Mirtazapine is an antidepressant originally used for major depressive disorder and anxiety disorders.
The TxGNN model predicts it may be effective for **Dysthymic Disorder** (persistent depressive disorder), with **1 registered clinical trial (indirect relevance only)** and **10 publications** currently supporting this direction.
Many of the other top-ranked predictions have no supporting evidence at all, so this report focuses on the best-supported prediction.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Ohdo syndrome and variants |
| TxGNN Prediction Score | 0.9942 |
| Evidence Level | L5 (observational and open-label data plus a class-level meta-analysis; no mirtazapine-specific Phase 3 RCT. The data compiled for this report assigned L2, but that is not supported by the trial data.) |
| Australia Market Status | Listed on the PBS Schedule (12 of 12 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 12 (valid: 12) |
| Recommended Decision | Proceed with Guardrails |

**Note on the top-ranked predictions:** The highest-scoring predictions (Ohdo syndrome and variants, 0.9942; blepharophimosis-intellectual disability syndrome, Ohdo type, 0.9911; benign paroxysmal torticollis of infancy, 0.9911) have no trials or publications and no identifiable mechanistic link. They are Level L5 and should be put on **Hold**.

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for mirtazapine: "The mechanism of action of mirtazapine for the treatment of major depressive disorder, is unclear. However, its efficacy could be mediated through its activity as an antagonist at central presynaptic α 2 -adrenergic inhibitory autoreceptors and heteroreceptors and enhancing central noradrenergic and serotonergic activity." ([DailyMed: Remeronsoltab (mirtazapine) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98ad1917-a094-44f5-a28f-a64a8cfcd887), label version 2025-08-06; accessed 2026-11-19.) Based on known information, mirtazapine is a noradrenergic and specific serotonergic antidepressant (alpha-2 antagonism, 5-HT2/5-HT3 blockade, H1 antagonism). Its efficacy in major depressive disorder is established, and mechanistically it may be applicable to dysthymia.

Dysthymic disorder is a chronic, lower-grade form of depression on the same clinical spectrum as major depression. The pharmacology that treats major depression is therefore directly relevant. The literature includes a dedicated mirtazapine-in-dysthymia study, a placebo-controlled meta-analysis of antidepressants in dysthymia, and treatment algorithms for chronic depression.

An important caveat: the meta-analysis covers the antidepressant class rather than mirtazapine specifically. The mirtazapine-specific dysthymia study is a small open-label series of 15 patients.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00080158](https://clinicaltrials.gov/study/NCT00080158) | Phase 2/3 | Completed | 120 | Compared three treatments for depressed teenagers who had attempted suicide (TASA). The population and endpoint (suicidality) differ from dysthymia, and mirtazapine is not clearly tested, so relevance is indirect. |

No ANZCTR trials were identified in the data compiled for this report.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [21527126](https://pubmed.ncbi.nlm.nih.gov/21527126/) | 2011 | Meta-analysis | J Clin Psychiatry | Efficacy of antidepressants in dysthymia from placebo-controlled randomised trials (class-level, not mirtazapine-specific) |
| [36999619](https://pubmed.ncbi.nlm.nih.gov/36999619/) | 2023 | Systematic review | Cochrane Database Syst Rev | Antidepressants for depression in people with cancer |
| [10569129](https://pubmed.ncbi.nlm.nih.gov/10569129/) | 1999 | Open-label case series | Depress Anxiety | Mirtazapine 15 to 45 mg in patients with dysthymic disorder |
| [11310816](https://pubmed.ncbi.nlm.nih.gov/11310816/) | 2001 | Review/algorithm | J Clin Psychiatry | Treatment algorithm for chronic depression, including dysthymia |
| [10446741](https://pubmed.ncbi.nlm.nih.gov/10446741/) | 1999 | Review | J Clin Psychiatry | Mirtazapine in indications beyond depression |
| [18833439](https://pubmed.ncbi.nlm.nih.gov/18833439/) | 2008 | Case report | Rev Bras Psiquiatr | Venlafaxine plus mirtazapine for "double depression" (major depression with dysthymia) |
| [9671349](https://pubmed.ncbi.nlm.nih.gov/9671349/) | 1998 | Case report | J Clin Psychiatry | Hypomania with mirtazapine augmentation of sertraline (safety signal) |
| [21057250](https://pubmed.ncbi.nlm.nih.gov/21057250/) | 2010 | Case report | J Clin Psychopharmacol | Delayed-onset mirtazapine-related leukopenia and rechallenge (safety signal) |

---

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8513C | Avanza | Mirtazapine | Tablet 30 mg | Valid |
| 8855C | MIRTANZA ODT | Mirtazapine | Tablet 15 mg (orally disintegrating) | Valid |
| 8856D | MIRTANZA ODT | Mirtazapine | Tablet 30 mg (orally disintegrating) | Valid |
| 8857E | MIRTANZA ODT | Mirtazapine | Tablet 45 mg (orally disintegrating) | Valid |
| 8883M | Mirtazapine Sandoz | Mirtazapine | Tablet 45 mg | Valid |
| 9365X | Axit 15 | Mirtazapine | Tablet 15 mg | Valid |
| 14369G | MIRTANZA ODT | Mirtazapine | Tablet 15 mg (orally disintegrating) | Valid |
| 14370H | MIRTANZA ODT | Mirtazapine | Tablet 30 mg (orally disintegrating) | Valid |
| 14473R | Avanza | Mirtazapine | Tablet 30 mg | Valid |
| 14475W | MIRTANZA ODT | Mirtazapine | Tablet 45 mg (orally disintegrating) | Valid |
| 14507M | Axit 15 | Mirtazapine | Tablet 15 mg | Valid |
| 14561J | Mirtazapine Sandoz | Mirtazapine | Tablet 45 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-mirtazapine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Mirtazapine the data hold 12 PBS item(s): 12 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 15 mg (orally disintegrating) | 2 |
| Form and strength | Tablet 30 mg (orally disintegrating) | 2 |
| Form and strength | Tablet 30 mg | 2 |
| Form and strength | Tablet 45 mg (orally disintegrating) | 2 |
| Form and strength | Tablet 15 mg | 2 |
| Form and strength | Tablet 45 mg | 2 |
| Brand listed on the PBS | MIRTANZA ODT | 6 |
| Brand listed on the PBS | Avanza | 2 |
| Brand listed on the PBS | Axit 15 | 2 |
| Brand listed on the PBS | Mirtazapine Sandoz | 2 |
| Ingredient(s) | Mirtazapine | 12 |

Source: PBS Schedule items as held in the data used for this report; counted over 12 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-mirtazapine-1 -->

## Safety Considerations

Safety label text (warnings and contraindications) was not available. Please refer to the TGA-approved Product Information (PI) for safety information.

Supplementary information from the data compiled for this report:

- **Knowledge-graph contraindication signals** (not label text): epilepsy, manic bipolar affective disorder, liver disease, impaired renal function, neutropenia, agranulocytosis, hypotension and orthostatic hypotension, serotonin syndrome, drug-induced akathisia, cerebrovascular disease and stroke, myocardial infarction, and obesity-related conditions. These should be verified against the PI.
- **Drug interactions:** 100 interactions were identified. Those classified as **Major** among the 20 listed are bupropion, lorcaserin, dolasetron and palonosetron. Moderate interactions include cimetidine, clarithromycin, morphine, dexamethasone, levofloxacin and aprepitant, among others.
- **Literature safety signals:** reports of leukopenia, hypomania with augmentation, pancreatitis and arthralgia.
- **Paediatric use:** antidepressants carry suicidality warnings in young people, which is relevant given that the only listed trial involves adolescents.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Dysthymia sits on the same spectrum as mirtazapine's established indication, and there is dedicated literature, though it is small-scale and mostly open-label or class-level. There is no mirtazapine-specific Phase 3 RCT, so the evidence is moderate rather than confirmatory.

**To proceed, the following is needed:**
- A randomised, placebo-controlled trial of mirtazapine specifically in dysthymia or persistent depressive disorder
- Mechanism of action data and the ARTG indication text and PI safety information (the compiled data has gaps here)
- A safety monitoring plan covering haematological monitoring (leukopenia and agranulocytosis), hypomania or mania screening, and the major drug interactions
- Clarification of whether this use is already covered by the existing depression indication, since related predictions (melancholia, neurotic depression) are essentially on-label and are not true repurposing opportunities

**Other predictions in this dataset:**
- Treat as a research question.
- Treat as a research question.
- Melancholia and neurotic depression: effectively on-label. Hold.
- Ohdo syndrome (both entries), benign paroxysmal torticollis of infancy, ligneous conjunctivitis and childhood apraxia of speech: no evidence or mechanistic link. Hold.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Remeronsoltab (mirtazapine) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98ad1917-a094-44f5-a28f-a64a8cfcd887) |
| 2026-12-25 | PBS listing facts for Australia (counted over 12 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

