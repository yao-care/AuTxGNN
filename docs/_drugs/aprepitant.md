---
layout: default
title: Aprepitant
parent: Model Prediction Only (L5)
nav_order: 57
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Aprepitant: predicted new indication Nephrogenic syndrome of inappropriate antidiuresis (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Aprepitant"
predicted_indications: ["nephrogenic syndrome of inappropriate antidiuresis", "hypertrichosis (disease)", "pulmonary hypertension", "leprosy", "Ambras type hypertrichosis universalis congenita", "malformation syndrome with odontal and/or periodontal component", "kyphoscoliotic heart disease", "syndrome with a Dandy-Walker malformation as major feature", "subarachnoid hemorrhage (disease)", "isolated genetic hair shaft abnormality"]
---

# Aprepitant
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

## Aprepitant: From Its Approved Use to Nephrogenic Syndrome of Inappropriate Antidiuresis
{: .text-alpha }

## One-Sentence Summary

Aprepitant is a substance P/neurokinin-1 (NK1) receptor antagonist marketed in Australia as a 165 mg oral capsule. The approved indication text was not available in the data compiled for this report.
The TxGNN model predicts it may be effective for **nephrogenic syndrome of inappropriate antidiuresis (NSIAD)**, but there are currently **0 clinical trials** and **0 relevant publications** supporting this direction. This is a model prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (the ARTG entry has no indication text) |
| Predicted New Indication | Nephrogenic syndrome of inappropriate antidiuresis |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Aprepitant is an NK1 receptor antagonist. This description reflects general pharmacological knowledge of the drug class. According to the Mechanism of Action section of the US FDA-approved prescribing information for aprepitant: "Aprepitant is a selective high-affinity antagonist of human substance P/neurokinin 1 (NK 1 ) receptors. Aprepitant has little or no affinity for serotonin (5-HT 3 ), dopamine, and corticosteroid receptors. Aprepitant has been shown in animal models to inhibit emesis induced by cytotoxic chemotherapeutic agents, such as cisplatin, via central actions." ([DailyMed: Cinvanti (aprepitant) prescribing information, Heron Therapeutics, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4c218d3a-a508-4abc-9ed8-a6e8e191d1b4), label version 2026-04-01; accessed 2026-11-19.)

NSIAD is caused by gain-of-function variants in the vasopressin V2 receptor, which lead to water retention and low blood sodium. There is no established mechanistic link between NK1 antagonism and this pathway. Substance P/NK1 signalling has been loosely discussed in relation to water balance, but this is speculative. The very high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It is not backed by any clinical or literature data.

**Other predicted indications (all L5, all Hold):**

| Rank | Predicted Indication | Score | Comment |
|------|------|------|------|
| 2 | Hypertrichosis | 0.9991 | No plausible mechanistic link to NK1 antagonism |
| 3 | Pulmonary hypertension | 0.9990 | Indirect preclinical association only; the one linked paper is not relevant (see below) |
| 4 | Leprosy | 0.9990 | Theoretical neuroimmune role of substance P only |
| 5 | Ambras-type hypertrichosis universalis congenita | 0.9987 | Rare genetic disorder; score from the TxGNN model (deep learning), may reflect similarities learned between related diseases, not biological evidence |
| 6 | Malformation syndrome with odontal/periodontal component | 0.9986 | Genetic developmental condition; no rationale |
| 7 | Kyphoscoliotic heart disease | 0.9986 | No mechanistic link |
| 8 | Syndrome with Dandy-Walker malformation | 0.9986 | Structural congenital defect; no rationale |
| 9 | Subarachnoid haemorrhage | 0.9985 | Weak, indirect preclinical hypothesis (substance P in blood-brain barrier disruption and cerebral oedema); the most biologically plausible of the list, but still hypothesis-level |
| 10 | Isolated genetic hair shaft abnormality | 0.9985 | No recognised connection |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the top-ranked indication.

For the third-ranked prediction (pulmonary hypertension), one publication was linked (PMID [28261651](https://pubmed.ncbi.nlm.nih.gov/28261651/)). It is a Phase I dose-escalation study of pazopanib plus cisplatin in advanced solid tumours. It does not involve aprepitant or pulmonary hypertension and is **not valid supporting evidence**.

<!-- review:begin au-lt-20261225-aprepitant-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Aprepitant as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01074697](https://clinicaltrials.gov/study/NCT01074697) | Efficacy of Two Antiemetic Regimens in Patients Receiving Radiotherapy and Concomitant Weekly Cisplatin | Phase 3 | Completed | 246 | RAH Cancer Centre, Royal Adelaide Hospital | 2010-04 – 2015-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-aprepitant-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2518M | Aprepitant APOTEX | Aprepitant | Capsule 165 mg | Valid |
| 2550F | Aprepitant APOTEX | Aprepitant | Capsule 165 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-aprepitant-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Aprepitant the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 165 mg | 2 |
| Brand listed on the PBS | Aprepitant APOTEX | 2 |
| Ingredient(s) | Aprepitant | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-aprepitant-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signal**: liver failure (from the TxGNN knowledge graph, not from product label text).
- **Drug interactions**: 100 interactions were found in the DDInter database. Examples by severity:
  - **Major**: fentanyl, alfentanil, acalabrutinib
  - **Moderate**: paclitaxel, abemaciclib, lidocaine, dihydrocodeine, rabeprazole, nifedipine, ibuprofen, levonorgestrel, hydrocortisone, albendazole, fluvoxamine, fosamprenavir, fosphenytoin, fostamatinib, gefitinib, abametapir (topical)
  - **Minor**: dolutegravir

Warnings and contraindications from the label were not available. Please refer to the TGA-approved Product Information (PI) for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests solely on a model score. There are no clinical trials or relevant publications, and no plausible mechanistic link between NK1 antagonism and the V2 receptor gain-of-function that underlies NSIAD. Label safety data was also missing, which blocks safety screening.

**To proceed, the following is needed:**
- Obtain the TGA Product Information (approved indications, warnings and contraindications) to complete safety screening
- Obtain mechanism of action data (for example, from DrugBank)
- Conduct a targeted literature search for aprepitant/NK1 antagonism in NSIAD and water-balance disorders
- Establish a mechanistic rationale, with preclinical evidence, before any clinical consideration
- Consider re-prioritising subarachnoid haemorrhage, which has the most plausible (though still hypothetical) biology among the predicted indications, for a focused evidence review

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-20 | "Detailed mechanism of action data was not available in the data compiled for this report, so this description reflects general pharmacological knowledge of the drug class" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Cinvanti (aprepitant) prescribing information, Heron Therapeutics, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4c218d3a-a508-4abc-9ed8-a6e8e191d1b4) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

