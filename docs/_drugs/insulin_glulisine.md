---
layout: default
title: Insulin Glulisine
parent: Model Prediction Only (L5)
nav_order: 382
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "Insulin glulisine"
predicted_indications: ["thiamine-responsive dysfunction syndrome", "opsismodysplasia", "focal stiff limb syndrome", "classic stiff person syndrome", "autoimmune oophoritis", "pancreatic agenesis", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy"]
description: "Insulin Glulisine: predicted new indication Thiamine-responsive dysfunction syndrome (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Insulin Glulisine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Insulin Glulisine: Thiamine-responsive dysfunction syndrome
{: .text-alpha }

## One-Sentence Summary

Insulin glulisine is a rapid-acting human insulin analogue, originally used to treat diabetes mellitus and diabetic ketoacidosis.
The TxGNN model predicts it may be effective for **thiamine-responsive dysfunction syndrome**, with **30 clinical trials** and **20 publications** compiled for this report.
Note that type 1 diabetes is already an established use of this drug, so this is confirmation of an existing indication rather than true repurposing.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Thiamine-responsive dysfunction syndrome |
| TxGNN Prediction Score | 0.9947 |
| Evidence Level | L5 (see note below) |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Proceed with Guardrails |

*Evidence level note:* The trial records compiled for this report include several Phase 3 studies, such as NCT00115570, NCT00290979, NCT00467376 and NCT04974528, all completed. At least two completed Phase 3 trials supports L1. Most of the Phase 3 studies are open-label and are comparisons against insulin lispro or aspart, or against premixed insulin.

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for insulin glulisine: "Regulation of glucose metabolism is the primary activity of insulins and insulin analogs, including insulin glulisine. Insulins lower blood glucose by stimulating peripheral glucose uptake by skeletal muscle and fat, and by inhibiting hepatic glucose production." ([DailyMed: Apidra (insulin glulisine) prescribing information, sanofi-aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e7af6a7a-8046-4fb4-9979-4ec4230b23aa), label version 2025-11-25; accessed 2026-11-19.) Based on established knowledge, insulin glulisine is a rapid-acting human insulin analogue. It binds the insulin receptor, promoting peripheral glucose uptake and suppressing hepatic glucose output. Its onset is faster and its duration shorter than regular human insulin.

Type 1 diabetes is characterised by absolute insulin deficiency, so mealtime insulin replacement is a core treatment. The original indication of diabetes mellitus already covers this condition, which explains the very high model score. The prediction is mechanistically coherent, but it does not represent a new therapeutic use.

---

## Clinical Trial Evidence

The compiled data contain 30 registered trials. The 10 most relevant are listed below (all completed). No ANZCTR identifiers were found in the data.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00115570](https://clinicaltrials.gov/study/NCT00115570) | Phase 3 | Completed | 572 | Glulisine vs lispro in children and adolescents with type 1 diabetes; 26-week safety and efficacy comparison |
| [NCT00290979](https://clinicaltrials.gov/study/NCT00290979) | Phase 3 | Completed | 250 | Glulisine vs lispro in type 1 diabetes; 28-week non-inferiority study of HbA1c change |
| [NCT00467376](https://clinicaltrials.gov/study/NCT00467376) | Phase 3 | Completed | 485 | Glulisine vs lispro with glargine in type 1 or 2 diabetes; efficacy, safety and hypoglycaemia frequency |
| [NCT07070752](https://clinicaltrials.gov/study/NCT07070752) | Phase 3 | Completed | 224 | Immunogenicity of biosimilar GP40321 vs Apidra SoloStar in type 1 diabetes |
| [NCT00135941](https://clinicaltrials.gov/study/NCT00135941) | Phase 3 | Completed | 582 | Glargine plus glulisine multiple daily injections vs premix insulin; patient-reported outcomes |
| [NCT01194245](https://clinicaltrials.gov/study/NCT01194245) | Phase 2 | Completed | 135 | Randomised double-blind crossover study of prandial insulins (lispro-PH20 or aspart-PH20) vs lispro in type 1 diabetes |
| [NCT01621776](https://clinicaltrials.gov/study/NCT01621776) | N/A | Completed | 107 | Glulisine vs lispro for post-prandial hyperglycaemia in a real-world setting |
| [NCT00607087](https://clinicaltrials.gov/study/NCT00607087) | Phase 4 | Completed | 289 | Glulisine vs aspart and lispro in pump therapy; unexplained hyperglycaemia and infusion set occlusion |
| [NCT00384085](https://clinicaltrials.gov/study/NCT00384085) | Phase 4 | Completed | 588 | Glargine with stepwise glulisine vs twice-daily premixed insulin in type 2 diabetes; 64 weeks |
| [NCT01204593](https://clinicaltrials.gov/study/NCT01204593) | Phase 4 | Completed | 206 | Glargine plus glulisine basal-bolus therapy in uncontrolled type 1 diabetes; HbA1c change over 24 weeks |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [16308840](https://pubmed.ncbi.nlm.nih.gov/16308840/) | 2005 | RCT | Horm Metab Res | Glulisine vs lispro in adults with type 1 diabetes (683 randomised); open-label, multinational efficacy and safety comparison |
| [19614947](https://pubmed.ncbi.nlm.nih.gov/19614947/) | 2009 | RCT | Diabetes Obes Metab | Glulisine vs lispro with glargine in Japanese patients with type 1 diabetes |
| [20150026](https://pubmed.ncbi.nlm.nih.gov/20150026/) | 2010 | Systematic Review | Endocr Pract | Rapid-acting analogues vs regular human insulin in basal-bolus regimens for type 1 diabetes |
| [23243636](https://pubmed.ncbi.nlm.nih.gov/23243636/) | 2012 | Systematic Review | Drugs Today | Insulin analogues for type 1 diabetes in children and adolescents |
| [35933650](https://pubmed.ncbi.nlm.nih.gov/35933650/) | 2022 | Comparative Study | Acta Diabetol | Glulisine vs lispro and aspart in pump treatment of type 1 diabetes; HbA1c, dose, and hypoglycaemia and ketoacidosis rates |
| [19496630](https://pubmed.ncbi.nlm.nih.gov/19496630/) | 2009 | Review | Drugs | Glulisine in diabetes management; similar glucose effects to lispro, faster onset than regular human insulin |
| [16706558](https://pubmed.ncbi.nlm.nih.gov/16706558/) | 2006 | Review | Drugs | Glulisine glycaemic control similar to regular human insulin in type 1 diabetes |
| [28544684](https://pubmed.ncbi.nlm.nih.gov/28544684/) | 2017 | Clinical study | Pediatr Int | Glulisine by CSII in 20 children with type 1 diabetes; post-meal glucose improved over 1 year |
| [18076215](https://pubmed.ncbi.nlm.nih.gov/18076215/) | 2008 | Pharmacology review | Clin Pharmacokinet | Pharmacokinetics and pharmacodynamics: faster absorption and shorter duration than regular insulin |
| [25865292](https://pubmed.ncbi.nlm.nih.gov/25865292/) | 2016 | Review | Diabetes Metab Res Rev | Continuous subcutaneous insulin infusion; glulisine among the rapid-acting analogues of choice |

---

<!-- review:begin au-lt-20261225-insulin_glulisine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Insulin Glulisine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00965549](https://clinicaltrials.gov/study/NCT00965549) | Comparison of a Basal Plus One Insulin Regimen With a Biphasic Insulin Regimen in Type 2 Diabetes Patients | Phase 4 | Completed | 463 | Investigational Site Number 204 · Investigational Site Number 205 · Investigational Site Number 201 and 11 more site(s) | 2009-07 – 2012-12 |
| [NCT00607087](https://clinicaltrials.gov/study/NCT00607087) | Effect of Insulin Glulisine Compared to Insulin Aspart and Insulin Lispro When Administered by Continuous Subcutaneous Insulin Infusion (CSII) on Spec… | Phase 4 | Completed | 289 | Sanofi-Aventis Administrative Office | 2008-01 – 2009-06 |
| [NCT00174668](https://clinicaltrials.gov/study/NCT00174668) | Insulin Glulisine in Diabetes Mellitus, Type 2 | Phase 3 | Completed | 311 | Sanofi-Aventis | 2004-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-insulin_glulisine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1921D | Apidra | Insulin glulisine | Injections (human analogue), cartridges, 100 units per mL, 3 mL, 5 | Valid |
| 12268Q | Apidra SoloStar | Insulin glulisine | Injections (human analogue), cartridges, 100 units per mL, 3 mL, 5 | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-insulin_glulisine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Insulin Glulisine the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Injections (human analogue), cartridges, 100 units per mL, 3 mL, 5 | 2 |
| Brand listed on the PBS | Apidra SoloStar | 1 |
| Brand listed on the PBS | Apidra | 1 |
| Ingredient(s) | Insulin glulisine | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-insulin_glulisine-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction query returned 100 records. Most of those displayed are Moderate. Main examples include:
  - Glucose-raising or glycaemic-effect agents: phenylephrine, pseudoephedrine, epinephrine, salbutamol, formoterol, hydrocortisone, ethinylestradiol, estradiol, hydrochlorothiazide, acetazolamide
  - Other glucose-lowering agents (additive hypoglycaemia risk): metformin, pioglitazone, alogliptin, albiglutide
  - Beta-blocker acebutolol (may mask hypoglycaemia symptoms)
  - Alcohol (ethanol), doxycycline and alpelisib
  - Minor: topical hydrocortisone and topical alclometasone

For warnings and contraindications, please refer to the TGA-approved Product Information (PI) for safety information.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Type 1 diabetes is an established use of insulin glulisine, supported by several completed Phase 3 trials and RCTs against other rapid-acting insulins. The other nine predicted indications (for example thiamine-responsive dysfunction syndrome, opsismodysplasia and the stiff person disorders) have no trials or literature and rest on model association only. Several, such as the localised lipodystrophies, may reflect insulin's known injection-site adverse effects. Pancreatic agenesis is mechanistically coherent for insulin replacement but is unsupported by data here.

**To proceed, the following is needed:**
- Confirm the approved indication text for Apidra SoloStar in the ARTG, which is blank in the compiled data
- Obtain the TGA Product Information to complete the warnings and contraindications review
- Obtain detailed mechanism of action data
- Review the interacting drugs, particularly other glucose-lowering agents and beta-blockers, in a local prescribing guardrail

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Apidra (insulin glulisine) prescribing information, sanofi-aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e7af6a7a-8046-4fb4-9979-4ec4230b23aa) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

