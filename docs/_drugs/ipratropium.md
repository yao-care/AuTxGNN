---
layout: default
title: Ipratropium
parent: Model Prediction Only (L5)
nav_order: 388
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "Ipratropium"
predicted_indications: ["nasal cavity disease", "pharyngitis", "acute laryngopharyngitis", "respiratory malformation", "papillary conjunctivitis", "Rienhoff syndrome", "tracheal disease", "anaphylaxis", "food-dependent exercise-induced anaphylaxis"]
description: "Ipratropium: predicted new indication Nasal cavity disease (evidence level L5). In Australia: 3 PBS items (3 currently listed)"
---

# Ipratropium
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

## Ipratropium: Nasal cavity disease
{: .text-alpha }

## One-Sentence Summary

Ipratropium is an inhaled anticholinergic bronchodilator, originally used for chronic obstructive pulmonary disease (COPD), bronchitis, emphysema and rhinitis.
The TxGNN model predicts it may be effective for **nasal cavity disease**, with **25 clinical trials** and **20 publications** retrieved for this prediction.
This prediction largely confirms existing on-label use rather than representing a true new indication.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Nasal cavity disease |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (3 of 3 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 3 (valid: 3) |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for ipratropium: "Ipratropium bromide is an anticholinergic (parasympatholytic) agent which, based on animal studies, appears to inhibit vagally-mediated reflexes by antagonizing the action of acetylcholine, the transmitter agent released at the neuromuscular junctions in the lung. Anticholinergics prevent the increases in intracellular concentration of Ca++ which is caused by interaction of acetylcholine with the muscarinic receptors on bronchial smooth muscle." ([DailyMed: Atrovent Hfa (ipratropium bromide) prescribing information, Boehringer Ingelheim Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=170e98ef-5560-4068-be7d-e649068eb884), label version 2025-11-05; accessed 2026-11-19.) From the literature, ipratropium bromide is a non-selective muscarinic antagonist. It blocks acetylcholine-mediated (vagal) bronchoconstriction in airway smooth muscle, which produces bronchodilation.

The other predicted indications (ranks 2 to 10) are far weaker. Nasal cavity disease is consistent with the approved rhinitis use but has no trials. Pharyngitis, tracheal disease and anaphylaxis have only indirect or preclinical evidence. Acute laryngopharyngitis, papillary conjunctivitis, Rienhoff syndrome and food-dependent exercise-induced anaphylaxis are model predictions only. Respiratory malformation rests on a very small, loosely matched study.

## Clinical Trial Evidence

The 10 most relevant trials are listed below. No ANZCTR identifiers were available in the data compiled for this report.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02177253](https://clinicaltrials.gov/study/NCT02177253) | Phase 3 | Completed | 1118 | 12-week double-blind comparison of ipratropium/salbutamol via Respimat with COMBIVENT aerosol, ipratropium alone and placebo in COPD |
| [NCT02172469](https://clinicaltrials.gov/study/NCT02172469) | Phase 3 | Completed | 215 | Tiotropium 18 µg once daily vs Atrovent MDI in COPD (bronchodilator efficacy and safety) |
| [NCT00239434](https://clinicaltrials.gov/study/NCT00239434) | Phase 3 | Completed | 200 | Tiotropium once daily vs Atrovent MDI four times daily in COPD |
| [NCT01136421](https://clinicaltrials.gov/study/NCT01136421) | Phase 3 | Completed | 124 | Magnesium sulfate vs ipratropium, each added to short-acting β2 agonist, in acute exacerbation of COPD |
| [NCT01415518](https://clinicaltrials.gov/study/NCT01415518) | Phase 4 | Completed | 581 | Symbicort added to Atrovent plus theophylline in severe COPD |
| [NCT00371527](https://clinicaltrials.gov/study/NCT00371527) | N/A | Completed | 200 | Randomised, double-blind, placebo-controlled trial of ipratropium for acute bronchitis without underlying lung disease |
| [NCT02172404](https://clinicaltrials.gov/study/NCT02172404) | Phase 3 | Completed | 160 | HandiHaler vs MDI administration technique in COPD (device-focused, not efficacy) |
| [NCT02686086](https://clinicaltrials.gov/study/NCT02686086) | N/A | Completed | 60 | Vibrating mesh vs jet nebuliser bronchodilator delivery in COPD (pilot) |
| [NCT01691482](https://clinicaltrials.gov/study/NCT01691482) | Phase 4 | Completed | 56 | 4-week crossover study of daily lung function with albuterol and ipratropium, alone and combined, in COPD |
| [NCT06918418](https://clinicaltrials.gov/study/NCT06918418) | Phase 4 | Completed | 60 | Salbutamol alone vs salbutamol plus ipratropium in children with acute asthma |

Several other registered trials were withdrawn (0 enrolled) or terminated with very few participants (for example NCT04446637, NCT02235428 and NCT02458482) and provide no usable evidence.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26391969](https://pubmed.ncbi.nlm.nih.gov/26391969/) | 2015 | Systematic review (Cochrane) | Cochrane Database Syst Rev | Tiotropium vs ipratropium bromide in stable COPD |
| [24043433](https://pubmed.ncbi.nlm.nih.gov/24043433/) | 2013 | Systematic review (Cochrane) | Cochrane Database Syst Rev | Earlier version of the tiotropium vs ipratropium comparison in COPD |
| [35616126](https://pubmed.ncbi.nlm.nih.gov/35616126/) | 2022 | Systematic review (Cochrane) | Cochrane Database Syst Rev | Magnesium sulfate as adjunct treatment in COPD exacerbations (ipratropium is a comparator context) |
| [20163324](https://pubmed.ncbi.nlm.nih.gov/20163324/) | 2010 | Review | Expert Opin Drug Metab Toxicol | Mechanism, efficacy and safety of albuterol, ipratropium and their combination in COPD |
| [23170031](https://pubmed.ncbi.nlm.nih.gov/23170031/) | 2012 | Review | Ann Pharmacother | Efficacy and safety of ipratropium combined with tiotropium in COPD |
| [2977109](https://pubmed.ncbi.nlm.nih.gov/2977109/) | 1988 | Review | Clin Pharm | Chemistry, pharmacology, efficacy, adverse effects and dosage of ipratropium in obstructive lung disease |
| [10565879](https://pubmed.ncbi.nlm.nih.gov/10565879/) | 1999 | Review | Respir Care Clin N Am | Antimuscarinic bronchodilators in COPD; ipratropium effective alone and with albuterol |
| [15987237](https://pubmed.ncbi.nlm.nih.gov/15987237/) | 2005 | Review | Treat Respir Med | Ipratropium HFA formulation approved in the US for maintenance treatment of bronchospasm |
| [38457591](https://pubmed.ncbi.nlm.nih.gov/38457591/) | 2024 | Retrospective study | Medicine | Probiotics added to budesonide and ipratropium in COPD (118 patients), assessing lung function and gut microbiota |
| [25515181](https://pubmed.ncbi.nlm.nih.gov/25515181/) | 2015 | Guideline | Basic Clin Pharmacol Toxicol | Finnish guideline on diagnosis and pharmacotherapy of stable COPD |

<!-- review:begin au-lt-20261225-ipratropium-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ipratropium as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00117182](https://clinicaltrials.gov/study/NCT00117182) | Aridol Challenge as a Tool to Predict Treatment Response to Inhaled Corticosteroids in COPD | Phase 2 | Completed | 140 | Respiratory Clinic · Peninsula Medical Centre · Wesley Medical Centre and 10 more site(s) | 2005-07 – 2006-08 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-ipratropium-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1542E | Atrovent | Ipratropium | Nebuliser solution containing ipratropium bromide 250 micrograms (as monohydrate) in 1 mL single dose units, 30 | Valid |
| 8238N | Atrovent Adult | Ipratropium | Nebuliser solution containing ipratropium bromide 500 micrograms (as monohydrate) in 1 mL single dose units, 30 | Valid |
| 8671J | Cipla Ipratropium | Ipratropium | Pressurised inhalation containing ipratropium bromide monohydrate 21 micrograms per dose, 200 doses (CFC-free formulati… | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-ipratropium-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Ipratropium the data hold 3 PBS item(s): 3 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Nebuliser solution containing ipratropium bromide 250 micrograms (as monohydrate) in 1 mL single dose units, 30 | 1 |
| Form and strength | Nebuliser solution containing ipratropium bromide 500 micrograms (as monohydrate) in 1 mL single dose units, 30 | 1 |
| Form and strength | Pressurised inhalation containing ipratropium bromide monohydrate 21 micrograms per dose, 200 doses (CFC-free formulation) | 1 |
| Brand listed on the PBS | Atrovent | 1 |
| Brand listed on the PBS | Atrovent Adult | 1 |
| Brand listed on the PBS | Cipla Ipratropium | 1 |
| Ingredient(s) | Ipratropium | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 3 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-ipratropium-1 -->

## Safety Considerations

The data compiled for this report do not include label warnings or contraindications. Please refer to the TGA-approved Product Information (PI) for these.

- **Disease contraindications flagged in the knowledge graph** (not taken from label text, so they should be verified against the PI): angle-closure glaucoma, benign prostatic hyperplasia and bladder neck obstruction, long QT syndrome, hypertension, coronary artery disease and myocardial ischaemia, hyperthyroidism, diabetes mellitus and diabetic ketoacidosis, metabolic acidosis, epilepsy, potassium deficiency and sudden cardiac arrest.
- **Drug interactions**: 100 interactions were found. All 19 listed in the compiled data are rated Moderate and mostly involve additive anticholinergic effects. Examples are atropine, hyoscyamine, glycopyrronium, scopolamine, trospium, promethazine and chlorpheniramine. Others include inhaled insulin, prucalopride, eluxadoline and aclidinium.
- **Case reports in the literature**: unilateral mydriasis after inhalation in an infant, and one case of severe anaphylaxis after inhaled ipratropium.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Multiple completed Phase 3 trials (including one with 1118 participants) and reviews support ipratropium in obstructive airway disease. The indication text for the Australian ARTG entry and the safety data are also missing. The predicted indications are rated L3 to L5 and should be held or treated as a research question.

**To proceed, the following is needed:**
- The TGA-approved Product Information (PI), to confirm the approved indications, warnings and contraindications (a blocking data gap)
- Mechanism of action data from DrugBank
- A check of whether obstructive lung disease is already covered by the existing ARTG indication, which would make a new submission unnecessary
- A review of the knowledge graph contraindications (glaucoma, urinary retention, cardiac conditions) against the PI, along with a plan for monitoring anticholinergic interactions
- For rhinitis-related predictions (nasal cavity disease), direct clinical evidence, as no trials were found

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Atrovent Hfa (ipratropium bromide) prescribing information, Boehringer Ingelheim Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=170e98ef-5560-4068-be7d-e649068eb884) |
| 2026-12-25 | PBS listing facts for Australia (counted over 3 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

