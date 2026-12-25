---
layout: default
title: Simvastatin
parent: Model Prediction Only (L5)
nav_order: 675
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
description: "Simvastatin: predicted new indication brain stem infarction (evidence level L5). Approved use: Hyperlipidaemia, including homozygous familial hypercholesterolaemia…"
monitor_inn: "Simvastatin"
predicted_indications: ["brain stem infarction", "cholesterol-ester transfer protein deficiency", "HIV infectious disease", "ABri amyloidosis", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
---

# Simvastatin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Simvastatin: From Hyperlipidaemia and Cerebrovascular Disease to brain stem infarction
{: .text-alpha }

## One-Sentence Summary

Simvastatin is a statin originally used to treat hyperlipidaemia (including homozygous familial hypercholesterolaemia), atherosclerosis and stroke-related disorders.
The TxGNN model predicts it may be effective for **familial hypercholesterolaemia**, with **9 clinical trials** and **19 publications** currently supporting this direction.
Note that this is effectively an on-label or near-label use rather than true repurposing, because homozygous familial hypercholesterolaemia is already a listed original indication.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hyperlipidaemia, including homozygous familial hypercholesterolaemia, atherosclerosis and stroke-related disorders (the ARTG entry in the data compiled for this report has no indication text) |
| Predicted New Indication | Familial hypercholesterolaemia |
| TxGNN Prediction Score | 0.9941 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (18 of 18 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 18 (valid: 18) |
| Recommended Decision | Proceed with Guardrails |

*Evidence level note: the L1 rating comes from the data compiled for this report. Strictly, the completed Phase 3 trials are mostly combination or background-therapy studies (see below), so the direct evidence for simvastatin alone is weaker than L1 suggests.*

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for simvastatin: "Simvastatin is a prodrug and is hydrolyzed to its active β-hydroxyacid form, simvastatin acid, after administration. Simvastatin acid and its metabolites are inhibitors of HMG-CoA reductase, the rate-limiting enzyme that converts HMG-CoA to mevalonate, a precursor of cholesterol." ([DailyMed: Zocor (simvastatin) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8f55d5de-5a4f-4a39-8c84-c53976dd6af9), label version 2025-03-28; accessed 2026-11-19.) Based on well-established pharmacology, simvastatin inhibits HMG-CoA reductase. This lowers cholesterol synthesis in the liver and upregulates LDL receptors, which increases clearance of LDL cholesterol from the blood.

Familial hypercholesterolaemia is an inherited condition in which LDL clearance is impaired. Simvastatin's mechanism directly targets this problem. Homozygous familial hypercholesterolaemia is already among its original indications, so extending to familial hypercholesterolaemia generally (including heterozygous forms) is a small step. Its efficacy depends on some residual LDL receptor function.

## Clinical Trial Evidence

Many of the trials below test another drug (ezetimibe, alirocumab or an investigational agent) with simvastatin as part of the regimen or as background therapy.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00552097](https://clinicaltrials.gov/study/NCT00552097) | Phase 3 | Completed | 720 | ENHANCE: ezetimibe plus high-dose simvastatin vs simvastatin alone on carotid atherosclerosis progression in heterozygous FH |
| [NCT00129402](https://clinicaltrials.gov/study/NCT00129402) | Phase 3 | Completed | 248 | Ezetimibe coadministered with simvastatin vs simvastatin alone in adolescents (10-17 years) with heterozygous FH |
| [NCT03884452](https://clinicaltrials.gov/study/NCT03884452) | Phase 3 | Completed | 50 | Ezetimibe added to atorvastatin or simvastatin in homozygous FH (efficacy and safety) |
| [NCT03885921](https://clinicaltrials.gov/study/NCT03885921) | Phase 3 | Completed | 44 | 24-month open-label extension of ezetimibe with atorvastatin or simvastatin in homozygous FH (long-term safety) |
| [NCT00654446](https://clinicaltrials.gov/study/NCT00654446) | Phase 3 | Completed | 442 | Renal effects of rosuvastatin vs simvastatin in Type IIa/IIb dyslipidaemia, including heterozygous FH (relevance limited) |
| [NCT01709500](https://clinicaltrials.gov/study/NCT01709500) | Phase 3 | Completed | 249 | Alirocumab vs placebo in heterozygous FH not controlled on lipid-modifying therapy (simvastatin likely background) |
| [NCT03510884](https://clinicaltrials.gov/study/NCT03510884) | Phase 3 | Completed | 153 | Alirocumab vs placebo in children and adolescents with heterozygous FH (indirect evidence) |
| [NCT03510715](https://clinicaltrials.gov/study/NCT03510715) | Phase 3 | Completed | 18 | Open-label alirocumab in children and adolescents with homozygous FH (simvastatin at most background) |
| [NCT01890967](https://clinicaltrials.gov/study/NCT01890967) | Phase 2 | Completed | 527 | Dose-ranging study of LY3015014 in primary hypercholesterolaemia (simvastatin at most background) |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [41824590](https://pubmed.ncbi.nlm.nih.gov/41824590/) | 2026 | Guideline | J Am Coll Cardiol | 2026 ACC/AHA dyslipidaemia management guideline, replacing the 2018 cholesterol guideline |
| [41824552](https://pubmed.ncbi.nlm.nih.gov/41824552/) | 2026 | Guideline | Circulation | Same 2026 ACC/AHA dyslipidaemia guideline (joint publication) |
| [18376000](https://pubmed.ncbi.nlm.nih.gov/18376000/) | 2008 | Clinical trial (ENHANCE) | N Engl J Med | Simvastatin with or without ezetimibe in FH, assessing progression of atherosclerosis |
| [31696945](https://pubmed.ncbi.nlm.nih.gov/31696945/) | 2019 | Systematic review | Cochrane Database Syst Rev | Statins for children with familial hypercholesterolaemia |
| [28685504](https://pubmed.ncbi.nlm.nih.gov/28685504/) | 2017 | Systematic review | Cochrane Database Syst Rev | Statins for children with familial hypercholesterolaemia (earlier update) |
| [12908847](https://pubmed.ncbi.nlm.nih.gov/12908847/) | 2003 | Review | Drug Saf | Benefits and risks of simvastatin in familial hypercholesterolaemia |
| [15794711](https://pubmed.ncbi.nlm.nih.gov/15794711/) | 2005 | Review | Expert Opin Drug Saf | Benefits and risks assessment of simvastatin in familial hypercholesterolaemia |
| [18940534](https://pubmed.ncbi.nlm.nih.gov/18940534/) | 2008 | Clinical study | J Am Coll Cardiol | Efficacy and safety of ezetimibe plus simvastatin in adolescents with heterozygous FH |
| [21173733](https://pubmed.ncbi.nlm.nih.gov/21173733/) | 2010 | Clinical study | Int Angiol | Long-term ezetimibe/simvastatin treatment in FH |
| [2679083](https://pubmed.ncbi.nlm.nih.gov/2679083/) | 1989 | Clinical study | Am J Med | Simvastatin 20 mg lowered LDL cholesterol by 38% at 8 weeks, and 40 mg by 42% after a further 16 weeks, in FH |

<!-- review:begin au-lt-20261225-simvastatin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Simvastatin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02735707](https://clinicaltrials.gov/study/NCT02735707) | Randomized, Embedded, Multifactorial Adaptive Platform Trial for Community- Acquired Pneumonia | Phase 3 | Recruiting | 20000 | Canberra Hospital · Bankstown-Lidcombe Hospital · Blacktown Hospital and 56 more site(s) | 2016-04-11 – 2029-02 |
| [NCT01763866](https://clinicaltrials.gov/study/NCT01763866) | LDL-C Assessment With PCSK9 Monoclonal Antibody Inhibition Combined With Statin Therapy-2 | Phase 3 | Completed | 2067 | Research Site | 2013-01-15 – 2013-12-04 |
| [NCT00352183](https://clinicaltrials.gov/study/NCT00352183) | Comparison of the Combination of Fenofibrate and 40 mg Simvastatin Versus 40 mg Simvastatin Monotherapy | Phase 3 | Completed | 450 | Site 204 · Site 214 · Site 203 and 22 more site(s) | 2006-01 – 2008-08 |
| [NCT03127631](https://clinicaltrials.gov/study/NCT03127631) | A Study for Cardiovascular and Lifestyle Risk Factors in Prostate Cancer Patients | N/A | Active Not Recruiting | 5000 | Westmead Hospital · Royal Adelaide Hospital · Flinders Medical Center | 2015-10-21 – 2026-12-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-simvastatin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2011W | Simvar 10 | Simvastatin | Tablet 10 mg | Valid |
| 2012X | Simvar 20 | Simvastatin | Tablet 20 mg | Valid |
| 2013Y | Zimstat | Simvastatin | Tablet 5 mg | Valid |
| 8173E | Lipex 40 | Simvastatin | Tablet 40 mg | Valid |
| 8313M | Simvar 80 | Simvastatin | Tablet 80 mg | Valid |
| 8881K | APO-Ezetimibe/Simvastatin 10/40 | Ezetimibe + simvastatin | Tablet 10 mg-40 mg | Valid |
| 8882L | APO-Ezetimibe/Simvastatin 10/80 | Ezetimibe + simvastatin | Tablet 10 mg-80 mg | Valid |
| 9483D | APO-Ezetimibe/Simvastatin 10/10 | Ezetimibe + simvastatin | Tablet 10 mg-10 mg | Valid |
| 9484E | APO-Ezetimibe/Simvastatin 10/20 | Ezetimibe + simvastatin | Tablet 10 mg-20 mg | Valid |
| 13373W | Simvar 20 | Simvastatin | Tablet 20 mg | Valid |
| 13385L | APO-Ezetimibe/Simvastatin 10/10 | Ezetimibe + simvastatin | Tablet 10 mg-10 mg | Valid |
| 13442L | APO-Ezetimibe/Simvastatin 10/20 | Ezetimibe + simvastatin | Tablet 10 mg-20 mg | Valid |
| 13471B | Lipex 40 | Simvastatin | Tablet 40 mg | Valid |
| 13498K | Simvar 80 | Simvastatin | Tablet 80 mg | Valid |
| 13528B | Simvar 10 | Simvastatin | Tablet 10 mg | Valid |
| 13535J | APO-Ezetimibe/Simvastatin 10/40 | Ezetimibe + simvastatin | Tablet 10 mg-40 mg | Valid |
| 13559P | Zimstat | Simvastatin | Tablet 5 mg | Valid |
| 13595M | APO-Ezetimibe/Simvastatin 10/80 | Ezetimibe + simvastatin | Tablet 10 mg-80 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-simvastatin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Simvastatin the data hold 18 PBS item(s): 18 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 20 mg | 2 |
| Form and strength | Tablet 40 mg | 2 |
| Form and strength | Tablet 80 mg | 2 |
| Form and strength | Tablet 10 mg | 2 |
| Form and strength | Tablet 5 mg | 2 |
| Form and strength | Tablet 10 mg-10 mg | 2 |
| Form and strength | 3 further value(s) | 6 |
| Brand listed on the PBS | Simvar 20 | 2 |
| Brand listed on the PBS | Lipex 40 | 2 |
| Brand listed on the PBS | Simvar 80 | 2 |
| Brand listed on the PBS | Simvar 10 | 2 |
| Brand listed on the PBS | Zimstat | 2 |
| Brand listed on the PBS | APO-Ezetimibe/Simvastatin 10/10 | 2 |
| Brand listed on the PBS | 3 further value(s) | 6 |
| Ingredient(s) | Simvastatin | 10 |
| Ingredient(s) | Ezetimibe + simvastatin | 8 |

Source: PBS Schedule items as held in the data used for this report; counted over 18 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-simvastatin-1 -->

## Safety Considerations

- **Contraindication-related conditions (from the knowledge graph, not product label text):** pancreatitis, liver disease, gallbladder disease, thrombocytopenia, hyperglycaemia, peptic ulcer disease, myopathy and other muscle diseases, rhabdomyolysis, diabetes mellitus, diabetic ketoacidosis, gout, blood coagulation disease, acute coronary syndrome, coronary artery disease and myocardial infarction, among others. These are model-derived associations and need verification against the label.
- **Drug interactions (100 recorded; examples):**
  - **Major:** amiodarone, amlodipine, fenofibrate.
  - **Moderate:** zidovudine, paclitaxel, nifedipine, omeprazole, aprepitant, apalutamide, alpelisib, ethanol, among others.
  - Strong CYP3A4 inhibitors raise simvastatin exposure and the risk of myopathy and rhabdomyolysis.
- **Paediatric use:** dosing and monitoring need particular care in adolescents.

Please refer to the TGA-approved Product Information (PI) for the full warnings, contraindications and dose limits.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
The mechanism is well established, and several completed Phase 3 trials, plus guidelines and Cochrane reviews, support simvastatin in familial hypercholesterolaemia. Most trial evidence is for combination therapy or background use, and the indication substantially overlaps with an existing one, so this is not a novel repurposing.

**To proceed, the following is needed:**
- The approved indication text and PI warnings and contraindications for the Australian product (ARTG 13373W)
- Confirmation of the mechanism of action from a primary source such as DrugBank
- A monitoring plan for myopathy, liver function and CYP3A4 interactions
- Paediatric dosing and monitoring guidance if adolescents are included

## Other Predicted Indications (Brief Note)

| Predicted Indication | Evidence Level | Decision | Comment |
|------|------|------|------|
| Hypercholesterolaemia, autosomal dominant | L1 | Proceed with Guardrails | Overlaps with familial hypercholesterolaemia; same trials and reviews apply |
| HIV infection | L3 | Research Question | Trials are pharmacokinetic interaction studies only; any use would be for HIV-associated dyslipidaemia, and simvastatin is generally avoided with boosted antiretrovirals |
| Brain stem infarction | L5 | Hold | Only preclinical literature, with simvastatin not the focus |
| Simian immunodeficiency virus infection | L4 | Hold | Only a non-human primate study, with no human indication |
| CETP deficiency, CYP7A1-deficiency hypercholesterolaemia, ABri amyloidosis, a rare neurodevelopmental disorder, fibroma of prostate | L5 | Hold | Model prediction only; no trials or literature |

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Zocor (simvastatin) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8f55d5de-5a4f-4a39-8c84-c53976dd6af9) |
| 2026-12-25 | PBS listing facts for Australia (counted over 18 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

