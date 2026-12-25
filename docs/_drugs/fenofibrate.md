---
layout: default
title: Fenofibrate
parent: Model Prediction Only (L5)
nav_order: 290
evidence_level: L5
indication_count: 1
monitor_inn: "Fenofibrate"
predicted_indications: ["cholesterol-ester transfer protein deficiency"]
last_modified_at: 2026-11-24
description: "Fenofibrate: predicted new indication Cholesterol-ester transfer protein deficiency (evidence level L5). Approved use: Hypertriglyceridaemia, hyperlipidaemia, familial hyperlipidaemia…"
---

# Fenofibrate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Fenofibrate: From Hypertriglyceridaemia to Cholesterol-Ester Transfer Protein Deficiency
{: .text-alpha }

## One-Sentence Summary

Fenofibrate is a lipid-lowering drug, recorded in the knowledge graph for hypertriglyceridaemia and several familial and combined hyperlipidaemias.
The TxGNN model predicts it may be relevant to **cholesterol-ester transfer protein (CETP) deficiency**, but there are **no registered clinical trials** and only **3 preclinical or mechanistic publications**, none of which studies the disease directly.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertriglyceridaemia, hyperlipidaemia, familial hyperlipidaemia, familial combined hyperlipidaemia, hypoalphalipoproteinaemia (relations recorded in the knowledge graph; the Australian licence record contains no approved indication text) |
| Predicted New Indication | Cholesterol-ester transfer protein deficiency |
| TxGNN Prediction Score | 0.9961 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for fenofibrate: "The active moiety of Antara is fenofibric acid. The pharmacological effects of fenofibric acid in both animals and humans have been studied through oral administration of fenofibrate. The lipid-modifying effects of fenofibric acid seen in clinical practice have been explained in vivo in transgenic mice and in vitro in human hepatocyte cultures by the activation of PPAR alpha receptor." ([DailyMed: Antara (fenofibrate) prescribing information, Lupin Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=24790a18-0291-4b88-a724-acac43b616ce), label version 2025-10-01; accessed 2026-11-19.) From general pharmacology, fenofibrate is a PPAR-alpha agonist. It lowers triglycerides and tends to raise HDL cholesterol, through effects on lipoprotein lipase, apoA-I/apoA-II and apoC-III expression. This is background knowledge, not drawn from the compiled data.

The link to CETP deficiency is indirect and weak:

- A 2010 mouse study combined a CETP inhibitor with a PPAR-alpha agonist (fenofibrate). It reported additive HDL-C increases and LDL-C reductions, but it did not involve a CETP-deficient population.
- A 2001 mouse study linked fenofibrate-induced PLTP gene expression to HDL enlargement. This is a mechanism that may overlap with the HDL remodelling seen in CETP deficiency.
- A 2018 study found that plasma HDL levels did not correlate with faecal cholesterol excretion or cholesterol efflux capacity. This undermines the assumption that raising HDL is a useful goal.

CETP deficiency already features markedly elevated HDL-C, so the case for giving an HDL-raising drug is weak, and the therapeutic target is unclear. The high TxGNN score is a model output and is not supported by clinical data.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [20332533](https://pubmed.ncbi.nlm.nih.gov/20332533/) | 2010 | Preclinical (transgenic mice) | J Cardiovasc Pharmacol Ther | CETP inhibition (torcetrapib) plus PPAR-alpha agonism (fenofibrate) raised HDL-C and lowered LDL-C in human ApoB100/CETP transgenic mice |
| [11342537](https://pubmed.ncbi.nlm.nih.gov/11342537/) | 2001 | Preclinical (mice) | J Biol Chem | Fenofibrate induced the PLTP gene, accounting for HDL enlargement in treated mice |
| [30271349](https://pubmed.ncbi.nlm.nih.gov/30271349/) | 2018 | Preclinical/mechanistic | Front Physiol | Plasma HDL did not correlate with faecal cholesterol or cholesterol efflux capacity, so HDL function matters more than HDL-C level; not specific to fenofibrate in CETP deficiency |

---

<!-- review:begin au-lt-20261225-fenofibrate-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Fenofibrate as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02642159](https://clinicaltrials.gov/study/NCT02642159) | Efficacy and Safety of Alirocumab Versus Usual Care on Top of Maximally Tolerated Statin Therapy in Patients With Type 2 Diabetes and Mixed Dyslipidem… | Phase 4 | Completed | 413 | Investigational Site Number 036102 · Investigational Site Number 036104 · Investigational Site Number 036101 | 2016-03-15 – 2017-05-15 |
| [NCT00809068](https://clinicaltrials.gov/study/NCT00809068) | High-density Lipoprotein (HDL) Cholesterol in Women Taking Tibolone | Phase 4 | Completed | 20 | Keogh Institute for Medical Research, 'A' Block 3rd Floor, QE II Medical Centre, Nedlands | 2005-08 – 2009-10 |
| [NCT00352183](https://clinicaltrials.gov/study/NCT00352183) | Comparison of the Combination of Fenofibrate and 40 mg Simvastatin Versus 40 mg Simvastatin Monotherapy | Phase 3 | Completed | 450 | Site 204 · Site 214 · Site 203 and 22 more site(s) | 2006-01 – 2008-08 |
| [NCT01320345](https://clinicaltrials.gov/study/NCT01320345) | The Fenofibrate And Microvascular Events in Type 1 Diabetes Eye. | Phase 3 | Active Not Recruiting | 412 | Canberra Hospital · Royal Prince Alfred Hospital · Concord Repatriation General Hospital and 17 more site(s) | 2016-11-03 – 2026-12 |
| [NCT00703482](https://clinicaltrials.gov/study/NCT00703482) | A Randomised, Double-Blind, Placebo-Controlled Study Assessing the Effect of Fenofibrate, Coenzyme Q10 and Their co-Administration on Ventricular Dias… | Phase 2 | Completed | 278 | Site 002 · Site 003 · Site 001 | 2003-05 – 2004-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-fenofibrate-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 9022W | FENOFIBRATE RBX | Fenofibrate | Tablet 48 mg | Valid |
| 9023X | FENOFIBRATE RBX | Fenofibrate | Tablet 145 mg | Valid |
| 13469X | FENOFIBRATE RBX | Fenofibrate | Tablet 48 mg | Valid |
| 13587D | FENOFIBRATE RBX | Fenofibrate | Tablet 145 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the table above are single-ingredient items, and the list is complete; the table shows the current PBS Schedule status of each.

<!-- review:begin au-lic-20261117-fenofibrate-1 -->

> **Review correction (2026-12-01)**: Originally stated: "This is a single-ingredient product with a valid licence. The list is complete." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-fenofibrate-1 -->

---

<!-- review:begin au-lf-20261225-fenofibrate-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Fenofibrate the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 48 mg | 2 |
| Form and strength | Tablet 145 mg | 2 |
| Brand listed on the PBS | FENOFIBRATE RBX | 4 |
| Ingredient(s) | Fenofibrate | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-fenofibrate-1 -->

## Safety Considerations

**Contraindication relations recorded in the knowledge graph** (not label text) include:
- Liver failure and liver disease
- Pancreatitis
- Gallbladder disease, cholelithiasis and cholecystolithiasis
- Myopathy, muscular disease, rhabdomyolysis and familial periodic paralysis
- Impaired renal function
- Haematological conditions: thrombocytopenia, anaemia, leukopenia, agranulocytosis and neutropenia (including congenital forms)

**Drug interactions:** The interaction screen returned 100 records. The 20 shown are all rated Moderate, and the main groups are:
- Sulfonylureas: acetohexamide, chlorpropamide, glimepiride, glipizide and glyburide
- Many insulin products, including human, aspart, degludec, detemir, glargine, glulisine and lispro
- Chenodeoxycholic acid
- Esomeprazole

Please refer to the TGA-approved Product Information (PI) for authoritative warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trial or publication directly studies fenofibrate in CETP deficiency, so the evidence level is L5. The available preclinical work is only indirect. Because CETP deficiency already raises HDL-C, the clinical rationale for fenofibrate is unclear despite the high model score.

**To proceed, the following is needed:**
- A clear statement of the clinical benefit sought in CETP deficiency (the target is currently unclear)
- Direct clinical or mechanistic studies in CETP-deficient patients
- Mechanism of action data for fenofibrate
- Approved indication text and safety sections from the TGA Product Information for ARTG 13469X
- A safety review of the contraindication relations and interactions listed above

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Antara (fenofibrate) prescribing information, Lupin Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=24790a18-0291-4b88-a724-acac43b616ce) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

