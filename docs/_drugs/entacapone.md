---
layout: default
title: Entacapone
parent: Model Prediction Only (L5)
nav_order: 253
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Entacapone: predicted new indication PLA2G6-associated neurodegeneration (evidence level L5). Approved use: Parkinson disease and related parkinsonian syndromes"
monitor_inn: "Entacapone"
predicted_indications: ["PLA2G6-associated neurodegeneration", "Rasmussen subacute encephalitis", "myelitis", "paralysis agitans, juvenile, of Hunt", "transaldolase deficiency", "lethal infantile mitochondrial myopathy", "Lewy body dementia", "fructose-1,6-bisphosphatase deficiency", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "progressive supranuclear palsy-corticobasal syndrome"]
---

# Entacapone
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

## Entacapone: From Parkinson Disease to PLA2G6-Associated Neurodegeneration
{: .text-alpha }

## One-Sentence Summary

Entacapone is a peripheral COMT inhibitor, originally used as an adjunct to levodopa in Parkinson disease and related parkinsonian syndromes.
The TxGNN model predicts it may be effective for **PLA2G6-associated neurodegeneration** (score 0.9976), but **no clinical trials and no publications** currently support this prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Parkinson disease and related parkinsonian syndromes (per the knowledge graph; no approved indication text is recorded for the Australian entry) |
| Predicted New Indication | PLA2G6-associated neurodegeneration |
| TxGNN Prediction Score | 0.9976 |
| Evidence Level | L5 (model prediction only) |
| Australia Market Status | Listed on the PBS Schedule (14 of 14 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 14 (valid: 14) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for entacapone: "Entacapone is a selective and reversible inhibitor of COMT. In mammals, COMT is distributed throughout various organs with the highest activities in the liver and kidney. COMT also occurs in the heart, lung, smooth and skeletal muscles, intestinal tract, reproductive organs, various glands, adipose tissue, skin, blood cells, and neuronal tissues, especially in glial cells." ([DailyMed: entacapone prescribing information, Rising Pharma Holdings, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ee02a04a-4b42-4cfa-8d9d-b1459c0ee9fd), label version 2026-02-16; accessed 2026-11-19.) Based on known pharmacology, entacapone is a peripheral COMT inhibitor. It prolongs the action of levodopa, and its efficacy as an adjunct in Parkinson disease is established.

PLA2G6-associated neurodegeneration includes infantile neuroaxonal dystrophy and PLA2G6-related dystonia-parkinsonism. A plausible link therefore exists only for the parkinsonian and dopaminergic features. Entacapone would not address the underlying lipid metabolism and neuroaxonal pathology of the condition.

The TxGNN score is high, but it is a computational association. No trial or publication supports use of entacapone in this disease.

### Other Predicted Indications (Top 10)

| Rank | Predicted Indication | Score | Evidence Level | Comment |
|---|---|---|---|---|
| 1 | PLA2G6-associated neurodegeneration | 0.9976 | L5 | Plausible only for parkinsonian features |
| 2 | Rasmussen subacute encephalitis | 0.9973 | L5 | No clear mechanistic link |
| 3 | Myelitis | 0.9963 | L5 | No established role for COMT inhibition |
| 4 | Paralysis agitans, juvenile, of Hunt | 0.9960 | L5 | Largely duplicates the existing Parkinson disease indication |
| 5 | Transaldolase deficiency | 0.9943 | L5 | No mechanistic link |
| 6 | Lethal infantile mitochondrial myopathy | 0.9928 | L5 | Theoretical mitochondrial concern, so caution is warranted |
| 7 | Lewy body dementia | 0.9925 | L5 | Shared alpha-synuclein pathology; indirect, preclinical support only |
| 8 | Fructose-1,6-bisphosphatase deficiency | 0.9922 | L5 | No mechanistic link |
| 9 | Polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis | 0.9906 | L5 | Structural developmental disorder; no plausible role |
| 10 | Progressive supranuclear palsy-corticobasal syndrome | 0.9904 | L5 | Indirect rationale; often poor levodopa response |

Of these, Lewy body dementia and progressive supranuclear palsy-corticobasal syndrome are the most biologically coherent research questions. Juvenile parkinsonism is largely a duplicate of the approved use.

## Clinical Trial Evidence

Currently no related clinical trials are registered for the top-ranked prediction (PLA2G6-associated neurodegeneration).

Trials found for other predicted indications are tangential and do not test entacapone as a treatment:

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04246437](https://clinicaltrials.gov/study/NCT04246437) | Phase 1 | Recruiting | 40 | [18F]F-DOPA PET imaging in autonomic failure (relevant to Lewy body dementia). A diagnostic imaging study, not a therapeutic trial of entacapone |
| [NCT02994719](https://clinicaltrials.gov/study/NCT02994719) | N/A | Active, not recruiting | 120 | Non-interventional gait analysis in neurological disease, including parkinsonian disorders (relevant to PSP-corticobasal syndrome). It does not evaluate entacapone |

## Literature Evidence

Currently no related literature is available for the top-ranked prediction.

Literature found for Lewy body dementia is preclinical only:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [23913715](https://pubmed.ncbi.nlm.nih.gov/23913715/) | 2013 | In vitro study | J Neurosci Res | Examined the effects of antiparkinsonian agents on β-amyloid and α-synuclein oligomer formation |
| [39259788](https://pubmed.ncbi.nlm.nih.gov/39259788/) | 2024 | Preclinical (iPSC organoid) | Sci Adv | Modelled Lewy body disease with SNCA triplication cortical organoids and identified candidate therapeutic drugs |

<!-- review:begin au-lt-20261225-entacapone-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Entacapone as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00143026](https://clinicaltrials.gov/study/NCT00143026) | Study to Compare the Effect of Treatment With Carbidopa/Levodopa/Entacapone on the Quality of Life of Patients With Parkinson's Disease. This Study is… | Phase 4 | Completed | 184 | Royal Adelaide Hospital · Watkins Medical Center · Central Coast Neuroscience Research and 6 more site(s) | 2005-07 – 2006-06 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-entacapone-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8367J | Comtan | Entacapone | Tablet 200 mg | Valid |
| 8797B | Lecteva | Levodopa + carbidopa + entacapone | Tablet 50 mg-12.5 mg (as monohydrate)-200 mg | Valid |
| 8798C | Lecteva | Levodopa + carbidopa + entacapone | Tablet 100 mg-25 mg (as monohydrate)-200 mg | Valid |
| 8799D | Lecteva | Levodopa + carbidopa + entacapone | Tablet 150 mg-37.5 mg (as monohydrate)-200 mg | Valid |
| 9292C | Lecteva | Levodopa + carbidopa + entacapone | Tablet 200 mg-50 mg (as monohydrate)-200 mg | Valid |
| 9344T | Lecteva | Levodopa + carbidopa + entacapone | Tablet 75 mg-18.75 mg (as monohydrate)-200 mg | Valid |
| 9345W | Lecteva | Levodopa + carbidopa + entacapone | Tablet 125 mg-31.25 mg (as monohydrate)-200 mg | Valid |
| 14357P | Lecteva | Levodopa + carbidopa + entacapone | Tablet 150 mg-37.5 mg (as monohydrate)-200 mg | Valid |
| 14456W | Lecteva | Levodopa + carbidopa + entacapone | Tablet 50 mg-12.5 mg (as monohydrate)-200 mg | Valid |
| 14457X | Lecteva | Levodopa + carbidopa + entacapone | Tablet 200 mg-50 mg (as monohydrate)-200 mg | Valid |
| 14498C | Lecteva | Levodopa + carbidopa + entacapone | Tablet 75 mg-18.75 mg (as monohydrate)-200 mg | Valid |
| 14527N | Lecteva | Levodopa + carbidopa + entacapone | Tablet 125 mg-31.25 mg (as monohydrate)-200 mg | Valid |
| 14542J | Comtan | Entacapone | Tablet 200 mg | Valid |
| 14554B | Lecteva | Levodopa + carbidopa + entacapone | Tablet 100 mg-25 mg (as monohydrate)-200 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-entacapone-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Entacapone the data hold 14 PBS item(s): 14 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 200 mg | 2 |
| Form and strength | Tablet 150 mg-37.5 mg (as monohydrate)-200 mg | 2 |
| Form and strength | Tablet 50 mg-12.5 mg (as monohydrate)-200 mg | 2 |
| Form and strength | Tablet 200 mg-50 mg (as monohydrate)-200 mg | 2 |
| Form and strength | Tablet 75 mg-18.75 mg (as monohydrate)-200 mg | 2 |
| Form and strength | Tablet 125 mg-31.25 mg (as monohydrate)-200 mg | 2 |
| Form and strength | 1 further value(s) | 2 |
| Brand listed on the PBS | Lecteva | 12 |
| Brand listed on the PBS | Comtan | 2 |
| Ingredient(s) | Levodopa + carbidopa + entacapone | 12 |
| Ingredient(s) | Entacapone | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 14 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-entacapone-1 -->

## Safety Considerations

- **Contraindications flagged in the knowledge graph** (these are computational associations, not label text): multiple system atrophy, orthostatic hypotension, postural orthostatic tachycardia syndrome, drug-induced dyskinesia, epilepsy, psychotic and other mental disorders, liver disease, kidney disease, gallbladder disease, peptic and gastric ulcer, open-angle and angle-closure glaucoma, diabetes mellitus, diabetic ketoacidosis, myocardial infarction, coronary thrombosis, heart conduction disease, sudden cardiac arrest, melanoma, hemoglobinopathy and diarrhoeal disease.
- **Drug interactions:** 82 interactions were identified. The main moderate-level interactions are with epinephrine (including ophthalmic and topical forms), morphine (including liposomal), dronabinol, opium, nabilone, metoclopramide and iron. Others are of unknown severity, including pantoprazole, omeprazole, lansoprazole, doxycycline, metformin, atropine, lactulose, prednisone, simvastatin and potassium chloride.
- **Theoretical concern:** entacapone has been associated with mitochondrial uncoupling in vitro, which argues for caution in mitochondrial disorders.

Please refer to the TGA-approved Product Information (PI) for authoritative warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction is supported only by a model score, with no trials or literature. Entacapone would not address the underlying pathology of PLA2G6-associated neurodegeneration. Lewy body dementia and PSP-corticobasal syndrome are better candidates for further research, but their evidence is indirect or preclinical.

**To proceed, the following is needed:**
- Product Information warnings and contraindications for the Australian entry (ARTG 14542J)
- Detailed mechanism of action data
- Targeted literature review of COMT inhibitors in PLA2G6-related dystonia-parkinsonism
- Preclinical or case-series evidence in Lewy body dementia or PSP-corticobasal syndrome before any trial planning
- Confirmation of route compatibility (oral tablet) with the target populations

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: entacapone prescribing information, Rising Pharma Holdings, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ee02a04a-4b42-4cfa-8d9d-b1459c0ee9fd) |
| 2026-12-25 | PBS listing facts for Australia (counted over 14 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

