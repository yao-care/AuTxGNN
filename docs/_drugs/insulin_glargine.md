---
layout: default
title: Insulin Glargine
parent: Model Prediction Only (L5)
nav_order: 381
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Insulin glargine"
predicted_indications: ["autoimmune oophoritis", "thiamine-responsive dysfunction syndrome", "classic stiff person syndrome", "focal stiff limb syndrome", "opsismodysplasia", "pancreatic agenesis", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy", "idiopathic localized lipodystrophy"]
description: "Insulin Glargine: predicted new indication Autoimmune oophoritis (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Insulin Glargine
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

## Insulin Glargine: Autoimmune oophoritis
{: .text-alpha }

## One-Sentence Summary

Insulin glargine is a long-acting basal insulin analogue, originally used to treat type 1 and type 2 diabetes mellitus (including diabetic ketoacidosis).
The TxGNN model predicts it may be effective for **autoimmune oophoritis**, but there are currently **0 clinical trials** and **0 publications** supporting this prediction.
This is a model-only signal and should not be treated as a therapeutic lead without further evidence.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Autoimmune oophoritis |
| TxGNN Prediction Score | 0.9988 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for insulin glargine: "The primary activity of insulin, including insulin glargine products, is regulation of glucose metabolism. Insulin and its analogs lower blood glucose by stimulating peripheral glucose uptake, especially by skeletal muscle and fat, and by inhibiting hepatic glucose production." ([DailyMed: Langlara (insulin glargine-aldy) prescribing information, Lanexa Biologics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5328761e-59d3-ca7a-e063-6394a90ae810), label version 2026-10-15; accessed 2026-11-19.) Based on known information, insulin glargine is a long-acting insulin analogue whose efficacy in diabetes mellitus is well established. There is no evidence that it acts on ovarian autoimmunity.

The only plausible link is indirect. Autoimmune oophoritis can occur alongside polyglandular autoimmune syndromes, which may include type 1 diabetes. In that setting, insulin would treat the coexisting diabetes, not the ovarian condition. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence or a therapeutic mechanism.

Other top-ranked predictions show similar patterns:
- **Stiff person syndrome and focal stiff limb syndrome:** anti-GAD65 autoimmunity commonly co-occurs with type 1 diabetes.
- **Thiamine-responsive dysfunction syndrome and pancreatic agenesis:** insulin treats the associated diabetes. This is standard care, not true repurposing.
- **Localized lipodystrophies:** injected insulin is itself a known cause of injection-site lipodystrophy, so these predictions may reflect an adverse-effect association.
- **Opsismodysplasia:** a speculative link through INPPL1 (SHIP2), a regulator of insulin signalling, with no evidence that insulin alters the skeletal phenotype.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for autoimmune oophoritis.

For context, the only literature retrieved among the top 10 predictions relates to pancreatic agenesis (rank 6). None of these papers is a controlled study of insulin glargine in that condition:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [12150359](https://pubmed.ncbi.nlm.nih.gov/12150359/) | 2002 | Review | J Am Pharm Assoc | Practical aspects of starting insulin therapy in type 2 diabetes |
| [19322513](https://pubmed.ncbi.nlm.nih.gov/19322513/) | 2009 | Review | Acta Diabetol | Secondary diabetes associated with endocrine disorders and new treatments |
| [32871938](https://pubmed.ncbi.nlm.nih.gov/32871938/) | 2020 | Case report | Medicine | MODY5 case treated with a GLP-1 receptor agonist |
| [25818213](https://pubmed.ncbi.nlm.nih.gov/25818213/) | 2015 | Cohort (veterinary) | J Vet Intern Med | Pancreatic enzymes and ultrasound findings in diabetic cats |

<!-- review:begin au-lt-20261225-insulin_glargine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Insulin Glargine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00279201](https://clinicaltrials.gov/study/NCT00279201) | The DURABLE Trial: Evaluating the Durability of Starter Insulin Regimens in Patients With Type 2 Diabetes (IOOV) | Phase 4 | Completed | 2091 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2005-12 – 2009-11 |
| [NCT00405418](https://clinicaltrials.gov/study/NCT00405418) | Lantus Versus Levemir Treat-To-Target | Phase 4 | Completed | 973 | Sanofi-Aventis | 2006-11 |
| [NCT00377858](https://clinicaltrials.gov/study/NCT00377858) | Comparison of Two Approaches to Insulin Therapy in Patients With Type 2 Diabetes (IOOX) | Phase 4 | Completed | 484 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2006-08 – 2008-09 |
| [NCT00965549](https://clinicaltrials.gov/study/NCT00965549) | Comparison of a Basal Plus One Insulin Regimen With a Biphasic Insulin Regimen in Type 2 Diabetes Patients | Phase 4 | Completed | 463 | Investigational Site Number 204 · Investigational Site Number 205 · Investigational Site Number 201 and 11 more site(s) | 2009-07 – 2012-12 |
| [NCT00548808](https://clinicaltrials.gov/study/NCT00548808) | A Study for Type 2 Diabetic Patients | Phase 4 | Completed | 426 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2007-11 – 2009-08 |
| [NCT02453685](https://clinicaltrials.gov/study/NCT02453685) | A Study to Compare Insulin Intensification of Biphasic Insulin Aspart 30 and Insulin Analogues (Insulin Glargine and Insulin Aspart) in Insulin naïve… | Phase 4 | Completed | 335 | Novo Nordisk Investigational Site | 2015-08-31 – 2016-09-20 |
| [NCT00191464](https://clinicaltrials.gov/study/NCT00191464) | Long-Term Effects of Insulin Plus Metformin Regimens on the Overall and Postprandial Glycemic Control of Patients With Type 2 Diabetes | Phase 4 | Completed | 320 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon-Fri from 9AM to 5PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2003-12 – 2005-09 |
| [NCT00950534](https://clinicaltrials.gov/study/NCT00950534) | Effectiveness and Safety of Two Approaches to the Management of Type 2 Diabetes Mellitus in Australian Primary Care | Phase 4 | Terminated | 25 | Sanofi-Aventis Administrative Office | 2009-07 – 2010-08 |
| [NCT00069784](https://clinicaltrials.gov/study/NCT00069784) | The ORIGIN Trial (Outcome Reduction With Initial Glargine Intervention) | Phase 3 | Completed | 12537 | Sanofi-Aventis Administrative Office | 2003-08 – 2011-12 |
| [NCT03730662](https://clinicaltrials.gov/study/NCT03730662) | A Study of Tirzepatide (LY3298176) Once a Week Versus Insulin Glargine Once a Day in Participants With Type 2 Diabetes and Increased Cardiovascular Ri… | Phase 3 | Completed | 2002 | Paratus Clinical Blacktown Clinic · Campbelltown Medical & Dental Centre · Paratus Clinical Kanwal Clinic and 12 more site(s) | 2018-11-20 – 2021-04-22 |
| [NCT01435616](https://clinicaltrials.gov/study/NCT01435616) | A Study in Patients With Type 2 Diabetes Mellitus | Phase 3 | Completed | 1538 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2011-11 – 2014-01 |
| [NCT03214367](https://clinicaltrials.gov/study/NCT03214367) | A Study of LY900014 in Participants With Type 1 Diabetes | Phase 3 | Completed | 1392 | For additional information regarding investigative sites for this trial, contact 1-888-545-5972 Mon - Fri, 9 AM to 4 PM or 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri, 9 AM to 5 PM Eastern Time or speak with your personal physician. | 2017-07-17 – 2019-08-22 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 30 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-insulin_glargine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 9039R | Optisulin | Insulin glargine | Injections (human analogue), cartridges, 100 units per mL, 3 mL, 5 | Valid |
| 11302W | Toujeo Solostar | Insulin glargine | Injections (human analogue), cartridges, 300 units per mL, 1.5 mL, 5 | Valid |
| 11308E | Toujeo Solostar | Insulin glargine | Injections (human analogue), cartridge, 300 units per mL, 1.5 mL, 3 | Valid |
| 11815W | Optisulin SoloStar | Insulin glargine | Injections (human analogue), cartridges, 100 units per mL, 3 mL, 5 | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-insulin_glargine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Insulin Glargine the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Injections (human analogue), cartridges, 100 units per mL, 3 mL, 5 | 2 |
| Form and strength | Injections (human analogue), cartridges, 300 units per mL, 1.5 mL, 5 | 1 |
| Form and strength | Injections (human analogue), cartridge, 300 units per mL, 1.5 mL, 3 | 1 |
| Brand listed on the PBS | Toujeo Solostar | 2 |
| Brand listed on the PBS | Optisulin SoloStar | 1 |
| Brand listed on the PBS | Optisulin | 1 |
| Ingredient(s) | Insulin glargine | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-insulin_glargine-1 -->

## Safety Considerations

Product Information warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for safety information.

**Drug Interactions:** 100 interactions were identified. Most of those listed are Moderate severity, and a few are Minor. Examples include:
- **Glucose-lowering agents (additive hypoglycaemia risk or altered glycaemic control):** metformin, pioglitazone, alogliptin, albiglutide
- **Sympathomimetics and bronchodilators (may blunt glycaemic control or mask hypoglycaemia):** epinephrine, salbutamol, formoterol, pseudoephedrine, phenylephrine
- **Beta-blocker:** acebutolol
- **Corticosteroids:** hydrocortisone (Moderate); topical hydrocortisone and alclometasone (Minor)
- **Others:** ethanol, hydrochlorothiazide, acetazolamide, doxycycline, ethinylestradiol, estradiol, alpelisib

A further consideration is that injected insulin can itself cause injection-site lipodystrophy.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for autoimmune oophoritis rests solely on a model score, with no trials or literature, and no known therapeutic mechanism for insulin glargine in this condition. The other top-ranked predictions are either standard diabetes care or possible adverse-effect associations, not novel repurposing opportunities.

**To proceed, the following is needed:**
- Mechanism of action data for insulin glargine, and a mechanistic rationale for ovarian autoimmunity
- A systematic literature search for insulin or glucose-lowering therapy in autoimmune oophoritis and polyglandular autoimmune syndromes
- Safety information (warnings and contraindications) from the TGA-approved Product Information
- Confirmation of the approved indication and route compatibility for the ARTG entry
- If the aim is a clinically useful direction, re-ranking predictions to exclude those explained by diabetes comorbidity or insulin adverse effects

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Langlara (insulin glargine-aldy) prescribing information, Lanexa Biologics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5328761e-59d3-ca7a-e063-6394a90ae810) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

