---
layout: default
title: Ranibizumab
parent: Model Prediction Only (L5)
nav_order: 624
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "Ranibizumab"
predicted_indications: ["immature cataract", "craniostenosis cataract", "tetanic cataract", "diabetes mellitus type 2 associated cataract", "mature cataract", "cortical cataract", "nuclear senile cataract", "senile cataract", "hemorrhagic disease of newborn"]
description: "Ranibizumab: predicted new indication Immature cataract (evidence level L5). In Australia: 16 PBS items (16 currently listed)"
---

# Ranibizumab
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

## Ranibizumab: Immature cataract
{: .text-alpha }

## One-Sentence Summary

Ranibizumab is an anti-VEGF antibody fragment originally used for retinal diseases such as diabetic retinopathy, diabetic macular oedema and macular degeneration.
The TxGNN model predicts it may be effective for **immature cataract**,
with **no registered clinical trials** but **18 publications** (including post hoc analyses of Phase 3 RCTs and a recent randomised trial of a ranibizumab port delivery system) currently supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Immature cataract |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 (as graded in the data compiled for this report; see note below) |
| Australia Market Status | Listed on the PBS Schedule (16 of 16 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 16 (valid: 16) |
| Recommended Decision | Proceed with Guardrails |

*Note on evidence level:* No clinical trials were supplied for this indication. The L1 grade rests on literature titles, namely post hoc analyses of the RIDE/RISE Phase 3 RCTs and the PAVILION randomised trial. Abstracts and full texts were not reviewed, so the grade should be treated as provisional.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for ranibizumab: "Ranibizumab products bind to the receptor binding site of active forms of VEGF-A, including the biologically active, cleaved form of this molecule, VEGF110. VEGF-A has been shown to cause neovascularization and leakage in models of ocular angiogenesis and vascular occlusion and is thought to contribute to pathophysiology of neovascular AMD, mCNV, DR, DME and macular edema following RVO." ([DailyMed: Nufymco (ranibizumab-leyk) prescribing information, Zydus Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=05ed75bc-ae21-480b-9be4-cbc51689dd8a), label version 2026-11-05; accessed 2026-11-19.) Based on known information, ranibizumab is a VEGF-A inhibitor. VEGF drives retinal vascular permeability and neovascularisation in diabetic retinopathy. By neutralising VEGF-A, ranibizumab reduces vascular leakage and can regress retinopathy severity.

Diabetic retinopathy and diabetic macular oedema are already original indications for ranibizumab.

The literature supports this link. Post hoc analyses of the RIDE and RISE trials describe regression of diabetic retinopathy severity with ranibizumab. The PAVILION randomised trial tested a ranibizumab port delivery system in nonproliferative diabetic retinopathy without macular oedema.

## Clinical Trial Evidence

Currently no related clinical trials registered for this indication in the data compiled for this report.

The RIDE/RISE trials (NCT00473382 / NCT00473330) are referenced in the literature below, but were not supplied as registered trial records.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [40048178](https://pubmed.ncbi.nlm.nih.gov/40048178/) | 2025 | RCT | JAMA Ophthalmol | PAVILION: ranibizumab port delivery system vs monitoring in nonproliferative diabetic retinopathy without macular oedema |
| [36774994](https://pubmed.ncbi.nlm.nih.gov/36774994/) | 2023 | RCT (post hoc meta-analysis) | Ophthalmol Retina | Baseline retinopathy severity and time to macular oedema resolution with ranibizumab in Phase 3 trials |
| [32606578](https://pubmed.ncbi.nlm.nih.gov/32606578/) | 2020 | RCT (post hoc) | Clin Ophthalmol | Predictors of early retinopathy regression with ranibizumab in RIDE/RISE |
| [36161830](https://pubmed.ncbi.nlm.nih.gov/36161830/) | 2022 | RCT extension analysis | BMJ Open Ophthalmol | Retinopathy severity scale changes with less frequent ranibizumab after induction (RIDE/RISE extension) |
| [42219053](https://pubmed.ncbi.nlm.nih.gov/42219053/) | 2026 | Systematic review / meta-analysis | Eur J Pharmacol | Sustained ranibizumab port delivery for disease modification and durability in diabetic retinopathy and macular oedema |
| [40347224](https://pubmed.ncbi.nlm.nih.gov/40347224/) | 2025 | Systematic review | Health Technol Assess | Anti-VEGF drugs vs laser photocoagulation for diabetic retinopathy: economic analysis |
| [39673354](https://pubmed.ncbi.nlm.nih.gov/39673354/) | 2025 | Systematic review / meta-analysis | Health Technol Assess | Anti-VEGF drugs vs laser photocoagulation for diabetic retinopathy: clinical effectiveness |
| [33966556](https://pubmed.ncbi.nlm.nih.gov/33966556/) | 2021 | Review | Expert Opin Biol Ther | Overview of ranibizumab for diabetic retinopathy, including macular oedema |
| [40969370](https://pubmed.ncbi.nlm.nih.gov/40969370/) | 2025 | Cohort | Front Endocrinol | Nomogram predicting response to anti-VEGF plus laser in severe nonproliferative diabetic retinopathy |
| [30234859](https://pubmed.ncbi.nlm.nih.gov/30234859/) | 2018 | RCT secondary analysis | Retina | Five-year changes in retinopathy severity with ranibizumab in DRCR.net Protocol I |

<!-- review:begin au-lt-20261225-ranibizumab-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ranibizumab as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01972789](https://clinicaltrials.gov/study/NCT01972789) | Comparison of Treatment Regimens Using Ranibizumab: Intensive (Resolution of Intra- and Sub-retinal Fluid) vs Relaxed (Resolution of Intra-retinal Flu… | Phase 4 | Completed | 349 | Novartis Investigative Site | 2013-10-31 – 2017-02-28 |
| [NCT02130024](https://clinicaltrials.gov/study/NCT02130024) | A Comparison of Ranibizumab and Aflibercept for the Development of Geographic Atrophy in (Wet) AMD Patients | Phase 4 | Completed | 281 | Novartis Investigative Site | 2014-04-11 – 2017-11-15 |
| [NCT00504959](https://clinicaltrials.gov/study/NCT00504959) | Safety and Tolerability of Ranibizumab in Patients With Subfoveal Choroidal Neovascularization Secondary to Age-related Macular Degeneration | Phase 4 | Completed | 234 | Novartis Investigational Site | 2007-07 – 2010-01 |
| [NCT01628354](https://clinicaltrials.gov/study/NCT01628354) | Study to Investigate the Safety and Efficacy of Ranibizumab in Patients With Choroidal Neovascularisation Due to Causes Other Than Age Related Macular… | Phase 4 | Completed | 49 | Royal Victorian Eye and Ear Hospital | 2008-02 – 2010-04 |
| [NCT00637377](https://clinicaltrials.gov/study/NCT00637377) | Vascular Endothelial Growth Factor (VEGF) Trap-Eye: Investigation of Efficacy and Safety in Wet Age-Related Macular Degeneration (AMD) | Phase 3 | Completed | 1240 | Chatswood · Sydney · Westmead and 4 more site(s) | 2008-04 – 2011-08 |
| [NCT03683251](https://clinicaltrials.gov/study/NCT03683251) | Extension Study for the Port Delivery System With Ranibizumab (Portal) | Phase 3 | Recruiting | 1000 | Eyeclinic Albury Wodonga · Eye and Retina Consultants | 2018-09-20 – 2029-12-31 |
| [NCT04757610](https://clinicaltrials.gov/study/NCT04757610) | OPT-302 With Ranibizumab in Neovascular Age-related Macular Degeneration (nAMD) | Phase 3 | Terminated | 986 | ShORe Investigational Site | 2021-03-12 – 2025-03-31 |
| [NCT06571045](https://clinicaltrials.gov/study/NCT06571045) | A Study to Evaluate the Efficacy and Safety of 2 Doses of Remigromig (EYE103) Compared With Ranibizumab (0.5 mg) in Participants With DME | Phase 2/3 | Active Not Recruiting | 984 | Sydney Retina Clinic · Sydney, Australia · Albury, Australia and 1 more site(s) | 2024-08-07 – 2027-08-14 |
| [NCT02462486](https://clinicaltrials.gov/study/NCT02462486) | Safety and Efficacy of Abicipar Pegol in Participants With Neovascular Age-related Macular Degeneration | Phase 3 | Completed | 949 | Save Sight Institute, University of Sydney Eye Hospital · Sydney Retina Clinic and Day Surgery · Sydney West Retina and 3 more site(s) | 2015-06-25 – 2019-06-06 |
| [NCT01940900](https://clinicaltrials.gov/study/NCT01940900) | A Phase 3 Safety and Efficacy Study of Fovista® (E10030) Intravitreous Administration in Combination With Lucentis® Compared to Lucentis® Monotherapy | Phase 3 | Terminated | 627 | East Melbourne · Malvern · Nedlands and 3 more site(s) | 2013-08 – 2016-12 |
| [NCT01599650](https://clinicaltrials.gov/study/NCT01599650) | Efficacy and Safety of Ranibizumab With or Without Laser in Comparison to Laser in Branch Retinal Vein Occlusion | Phase 3 | Completed | 455 | Novartis Investigative Site | 2012-05 – 2015-05 |
| [NCT04657289](https://clinicaltrials.gov/study/NCT04657289) | A Study of the Efficacy, Safety, and Pharmacokinetics of a 36-Week Refill Regimen for the Port Delivery System With Ranibizumab in Patients With Neova… | Phase 3 | Active Not Recruiting | 451 | Eyeclinic Albury Wodonga · Eye and Retina Consultants · Retina Associates Liverpool and 7 more site(s) | 2021-07-14 – 2027-02-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 29 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-ranibizumab-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1382R | Lucentis | Ranibizumab | Solution for intravitreal injection 2.3 mg in 0.23 mL | Valid |
| 10138N | Lucentis | Ranibizumab | Solution for intravitreal injection 1.65 mg in 0.165 mL pre-filled syringe | Valid |
| 10373Y | Lucentis | Ranibizumab | Solution for intravitreal injection 2.3 mg in 0.23 mL | Valid |
| 10374B | Lucentis | Ranibizumab | Solution for intravitreal injection 1.65 mg in 0.165 mL pre-filled syringe | Valid |
| 11471R | Lucentis | Ranibizumab | Solution for intravitreal injection 2.3 mg in 0.23 mL | Valid |
| 11480F | Lucentis | Ranibizumab | Solution for intravitreal injection 1.65 mg in 0.165 mL pre-filled syringe | Valid |
| 11975G | Lucentis | Ranibizumab | Solution for intravitreal injection 1.65 mg in 0.165 mL pre-filled syringe | Valid |
| 11981N | Lucentis | Ranibizumab | Solution for intravitreal injection 2.3 mg in 0.23 mL | Valid |
| 13134G | Lucentis | Ranibizumab | Solution for intravitreal injection 1.65 mg in 0.165 mL pre-filled syringe | Valid |
| 13137K | Lucentis | Ranibizumab | Solution for intravitreal injection 2.3 mg in 0.23 mL | Valid |
| 13143R | Lucentis | Ranibizumab | Solution for intravitreal injection 1.65 mg in 0.165 mL pre-filled syringe | Valid |
| 13149C | Lucentis | Ranibizumab | Solution for intravitreal injection 2.3 mg in 0.23 mL | Valid |
| 13156K | Lucentis | Ranibizumab | Solution for intravitreal injection 2.3 mg in 0.23 mL | Valid |
| 13157L | Lucentis | Ranibizumab | Solution for intravitreal injection 1.65 mg in 0.165 mL pre-filled syringe | Valid |
| 13165X | Lucentis | Ranibizumab | Solution for intravitreal injection 2.3 mg in 0.23 mL | Valid |
| 13166Y | Lucentis | Ranibizumab | Solution for intravitreal injection 1.65 mg in 0.165 mL pre-filled syringe | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-ranibizumab-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Ranibizumab the data hold 16 PBS item(s): 16 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Solution for intravitreal injection 1.65 mg in 0.165 mL pre-filled syringe | 8 |
| Form and strength | Solution for intravitreal injection 2.3 mg in 0.23 mL | 8 |
| Brand listed on the PBS | Lucentis | 16 |
| Ingredient(s) | Ranibizumab | 16 |

Source: PBS Schedule items as held in the data used for this report; counted over 16 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-ranibizumab-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (not label text): eye infectious disease and conjunctivitis.
- **Drug Interactions**: No interactions were found in the data queried.

Please refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Severe nonproliferative diabetic retinopathy lies within the established retinal disease spectrum for ranibizumab. The literature includes Phase 3 post hoc analyses and a randomised trial in nonproliferative disease. However, no registered trials were supplied and the evidence grade rests on titles rather than reviewed full texts.

**To proceed, the following is needed:**
- Review of abstracts and full texts to confirm the evidence grade, and registered trial records (RIDE/RISE, PAVILION)
- Approved indication wording from the ARTG entry and the TGA Product Information, including warnings and contraindications
- Mechanism of action data (for example from DrugBank)
- Confirmation of the route and dosing regimen for this stage of disease (the intravitreal syringe is the only registered form; the port delivery system is not in the ARTG data supplied)
- Assessment of whether other predicted indications warrant follow-up. The cataract-related predictions and hemorrhagic disease of newborn have no supporting mechanism or evidence and should remain on Hold. The withdrawn trial in hereditary haemorrhagic telangiectasia (NCT01406639) could be considered separately as its own indication.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Nufymco (ranibizumab-leyk) prescribing information, Zydus Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=05ed75bc-ae21-480b-9be4-cbc51689dd8a) |
| 2026-12-25 | PBS listing facts for Australia (counted over 16 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

