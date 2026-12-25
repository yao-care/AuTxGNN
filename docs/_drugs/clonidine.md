---
layout: default
title: Clonidine
parent: Model Prediction Only (L5)
nav_order: 175
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Clonidine: predicted new indication Tourette syndrome (evidence level L5). Approved use: Hypertension, open-angle glaucoma, ADHD"
monitor_inn: "Clonidine"
predicted_indications: ["faciodigitogenital syndrome", "specific developmental disorder", "chondromyxoid fibroma", "trichotillomania", "Tourette syndrome", "obesity disorder", "hypervitaminosis", "proximal 16p11.2 microdeletion syndrome", "migraine disorder", "manic bipolar affective disorder"]
---

# Clonidine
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

## Clonidine: From Hypertension to Tourette Syndrome
{: .text-alpha }

## One-Sentence Summary

Clonidine is a centrally acting alpha-2 adrenergic agonist, originally used to treat hypertension, open-angle glaucoma and attention deficit hyperactivity disorder (ADHD).
The TxGNN model's top-ranked prediction is faciodigitogenital syndrome, but that prediction has no supporting evidence. The best-supported prediction in the data compiled for this report is **Tourette syndrome**, with **2 clinical trials** and **18 publications**, including European guidelines and a network meta-analysis.
This report therefore focuses on Tourette syndrome, and the other predicted indications are summarised briefly below.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertension, open-angle glaucoma, ADHD (the Australian ARTG entry lists no approved indication text) |
| Predicted New Indication | Tourette syndrome (the highest-ranked prediction, faciodigitogenital syndrome, has no supporting evidence, so the best-supported prediction is evaluated instead) |
| TxGNN Prediction Score | 0.9998 (Tourette syndrome); 0.9999 for the top-ranked faciodigitogenital syndrome |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for clonidine: "Clonidine stimulates alpha-adrenoreceptors in the brain stem. This action results in reduced sympathetic outflow from the central nervous system and in decreases in peripheral resistance, renal vascular resistance, heart rate, and blood pressure." ([DailyMed: Qlonilik (clonidine hydrochloride) prescribing information, CMP Pharma, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=826de1dc-378e-4c90-86d1-e33f7a4248cd), label version 2026-08-12; accessed 2026-11-19.) Clonidine is a well-known alpha-2 adrenergic agonist. By stimulating alpha-2 receptors in the brain, it reduces noradrenergic activity, and this is thought to dampen tics, impulsivity and hyperactivity.

Tourette syndrome is a neurodevelopmental disorder that commonly occurs together with ADHD, one of clonidine's original indications. This overlap is the main reason the prediction is plausible. Clonidine has been used for tics since the late 1970s, and European clinical guidelines and a recent network meta-analysis include it as a treatment option, particularly when tics occur with ADHD.

The evidence level is capped at L3 because the supplied trials are small Phase 4 studies, not confirmatory Phase 3 RCTs. Guideline support is strong, and the level could be upgraded after review of the primary RCT literature.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00152750](https://clinicaltrials.gov/study/NCT00152750) | Phase 4 | Unknown | 32 | Tests whether treating night-time sleep with clonidine improves day-time aggression in children with Tourette syndrome and ADHD |
| [NCT00370838](https://clinicaltrials.gov/study/NCT00370838) | Phase 4 | Completed | 12 | Double-blind crossover comparison of levetiracetam (Keppra) and clonidine for tics in children with Tourette syndrome |

No ANZCTR identifiers were included in the data compiled for this report.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [34757514](https://pubmed.ncbi.nlm.nih.gov/34757514/) | 2022 | Guideline | Eur Child Adolesc Psychiatry | European (ESSTS) guideline update on pharmacological treatment of Tourette syndrome and tic disorders |
| [36528030](https://pubmed.ncbi.nlm.nih.gov/36528030/) | 2023 | Network meta-analysis | Lancet Child Adolesc Health | Compares efficacy, tolerability and acceptability of drug treatments in children, adolescents and young adults with Tourette syndrome |
| [38695046](https://pubmed.ncbi.nlm.nih.gov/38695046/) | 2024 | Clinical study | Psychiatry Investigation | Efficacy and safety of the clonidine patch in Tourette syndrome with comorbid ADHD |
| [27132945](https://pubmed.ncbi.nlm.nih.gov/27132945/) | 2016 | Systematic review | J Child Psychol Psychiatry | Systematic review of treatments for Tourette syndrome in children and young people |
| [34286606](https://pubmed.ncbi.nlm.nih.gov/34286606/) | 2021 | Systematic review | J Psychopharmacol | Assesses the quality of evidence for drug treatment of Tourette syndrome |
| [23473832](https://pubmed.ncbi.nlm.nih.gov/23473832/) | 2013 | Review | Eur J Paediatr Neurol | Pharmacological options for Tourette syndrome with comorbid ADHD |
| [89558](https://pubmed.ncbi.nlm.nih.gov/89558/) | 1979 | Clinical study | Lancet | Early report that small doses of clonidine improved some children unresponsive to haloperidol |
| [6109915](https://pubmed.ncbi.nlm.nih.gov/6109915/) | 1981 | Clinical study | Lancet | Early report of clonidine in Tourette syndrome |

---

## Other Predicted Indications

The data compiled for this report also cover nine other predictions. None has stronger evidence than Tourette syndrome.

| Predicted Indication | Evidence Level | Summary |
|------|------|------|
| Faciodigitogenital syndrome | L5 | Highest TxGNN rank, but no trials, no literature and no plausible mechanistic link |
| Specific developmental disorder | L5 | Indirect support from narrative reviews and one animal study; the category is broad and no trials are listed |
| Chondromyxoid fibroma | L5 | No evidence or mechanistic link |
| Trichotillomania | L5 | Only a mouse study suggesting a noradrenergic link; no human evidence |
| Obesity disorder | L3 | Two small mechanistic trials (one terminated Phase 2, one recruiting Phase 1) in obesity-related hypertension and inflammation; not weight-loss trials |
| Hypervitaminosis | L5 | No evidence or mechanistic link |
| Proximal 16p11.2 microdeletion syndrome | L5 | No direct evidence; the link to neurodevelopmental features is speculative |
| Migraine disorder | L4 | Historical studies from the 1970s and 1980s with inconsistent results; current guidelines do not generally favour clonidine |
| Manic bipolar affective disorder | L3 | A 2023 systematic review and a 2022 double-blind placebo-controlled trial of adjuvant clonidine offer limited support; the one listed trial ([NCT03065933](https://clinicaltrials.gov/study/NCT03065933)) was terminated with 5 participants |

---

<!-- review:begin au-lt-20261225-clonidine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Clonidine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01082874](https://clinicaltrials.gov/study/NCT01082874) | PeriOperative ISchemic Evaluation-2 Trial | Phase 3 | Completed | 10010 | National Coordination Office Australia and New Zealand | 2010-07 – 2015-01 |
| [NCT05091242](https://clinicaltrials.gov/study/NCT05091242) | The PREVENT AGITATION Trial II - Children ≤1 Year | Phase 2/3 | Recruiting | 336 | Perth Children's Hospital, Department of Anaesthesia and Pain Medicine | 2021-10-25 – 2028-01-31 |
| [NCT00226096](https://clinicaltrials.gov/study/NCT00226096) | Intensive Blood Pressure Reduction in Acute Cerebral Haemorrhage | N/A | Completed | 404 | Concord Hospital · Gosford Hospital · St George Hospital and 11 more site(s) | 2005-11 – 2007-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-clonidine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 3141H | Catapres | Clonidine | Tablet containing clonidine hydrochloride 150 micrograms | Valid |
| 3145M | APO-Clonidine | Clonidine | Tablet containing clonidine hydrochloride 100 micrograms | Valid |
| 13548C | Catapres | Clonidine | Tablet containing clonidine hydrochloride 150 micrograms | Valid |
| 13578P | APO-Clonidine | Clonidine | Tablet containing clonidine hydrochloride 100 micrograms | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-clonidine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Clonidine the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing clonidine hydrochloride 150 micrograms | 2 |
| Form and strength | Tablet containing clonidine hydrochloride 100 micrograms | 2 |
| Brand listed on the PBS | Catapres | 2 |
| Brand listed on the PBS | APO-Clonidine | 2 |
| Ingredient(s) | Clonidine | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-clonidine-1 -->

## Safety Considerations

**Contraindication signals from the knowledge graph** (these come from drug-disease contraindication links in the TxGNN knowledge graph, not from approved label text). They include:
- Cardiovascular: hypotensive disorder, myocardial infarction, myocardial ischaemia, coronary thrombosis, sudden cardiac arrest, heart conduction disease
- Metabolic: type 1 and type 2 diabetes mellitus, diabetic ketoacidosis, gout, potassium deficiency, hypercalcaemia
- Other: liver failure, anuria, pancreatitis, systemic lupus erythematosus, respiratory failure, anxiety and neurotic disorders

**Drug interactions:** 100 interactions were recorded, and the 20 reviewed here were all rated Moderate. They include:
- Corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone)
- Antidiabetic agents (insulins, sulfonylureas such as glimepiride, glipizide and glyburide, and SGLT2 inhibitors such as canagliflozin, dapagliflozin and empagliflozin)
- Bupropion, morphine and dronabinol

Please refer to the TGA-approved Product Information (PI) for official warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails** (Tourette syndrome only)

**Rationale:**
- Clonidine has a plausible mechanism, two small Phase 4 trials, and guideline and network meta-analysis support for Tourette syndrome, especially with comorbid ADHD. The trials are small and not confirmatory.
- The other predictions are not ready to progress. Faciodigitogenital syndrome, chondromyxoid fibroma, hypervitaminosis and 16p11.2 microdeletion syndrome should be held. Obesity, migraine, mania and specific developmental disorder remain research questions.

**To proceed, the following is needed:**
- Review of the primary RCT literature to confirm whether the evidence level can be upgraded
- Mechanism of action data from DrugBank
- Warnings and contraindications from the TGA Product Information, since this safety data was missing from the data compiled for this report
- The approved indication text for the Catapres ARTG entry
- A safety monitoring plan for paediatric use, covering low blood pressure, sedation and cardiovascular risk

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Qlonilik (clonidine hydrochloride) prescribing information, CMP Pharma, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=826de1dc-378e-4c90-86d1-e33f7a4248cd) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

