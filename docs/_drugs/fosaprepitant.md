---
layout: default
title: Fosaprepitant
parent: Model Prediction Only (L5)
nav_order: 318
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Fosaprepitant: predicted new indication Nephrogenic syndrome of inappropriate antidiuresis (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Fosaprepitant"
predicted_indications: ["nephrogenic syndrome of inappropriate antidiuresis", "pneumocystosis", "leprosy", "Cryptococcal meningitis", "multiple endocrine neoplasia", "intracranial abscess", "retinitis", "Plasmodium falciparum malaria", "echinococcus granulosus infectious disease", "hyperargininemia"]
---

# Fosaprepitant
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

## Fosaprepitant: From Chemotherapy-Related Nausea and Vomiting to Nephrogenic Syndrome of Inappropriate Antidiuresis
{: .text-alpha }

## One-Sentence Summary

Fosaprepitant is an intravenous prodrug of aprepitant, a substance P/NK1 receptor antagonist. It is marketed in Australia as Emend IV, although the data compiled for this report do not include its approved indication text.
The TxGNN model predicts it may be effective for **nephrogenic syndrome of inappropriate antidiuresis (NSIAD)**, but there are currently **0 clinical trials** and **0 publications** supporting this prediction. This is a model-only prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (the ARTG entry has no indication text) |
| Predicted New Indication | Nephrogenic syndrome of inappropriate antidiuresis |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for fosaprepitant: "Fosaprepitant is a prodrug of aprepitant and accordingly, its antiemetic effects are attributable to aprepitant. Aprepitant is a selective high-affinity antagonist of human substance P/neurokinin 1 (NK-1) receptors. Aprepitant has little or no affinity for serotonin (5-HT 3 ), dopamine, and corticosteroid receptors, the targets of existing therapies for chemotherapy-induced nausea and vomiting (CINV)." ([DailyMed: Navitrux (fosaprepitant) prescribing information, AVYXA Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a41b7c3a-1376-43a7-b5b9-6ba2eba1e169), label version 2026-07-29; accessed 2026-11-19.) Based on known information, fosaprepitant is a prodrug of aprepitant, which blocks NK1 receptors (the receptors for substance P).

NSIAD is caused by gain-of-function variants of the vasopressin V2 receptor, which lead to water retention and low blood sodium. No established link connects NK1 receptor antagonism to this mechanism. Any connection, for example indirect modulation of water balance through neuropeptide signalling, is speculative.

The high TxGNN score therefore comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should be treated as a hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for NSIAD.

<!-- review:begin au-lt-20261225-fosaprepitant-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Fosaprepitant as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01074697](https://clinicaltrials.gov/study/NCT01074697) | Efficacy of Two Antiemetic Regimens in Patients Receiving Radiotherapy and Concomitant Weekly Cisplatin | Phase 3 | Completed | 246 | RAH Cancer Centre, Royal Adelaide Hospital | 2010-04 – 2015-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-fosaprepitant-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11103J | Emend IV | Fosaprepitant | Powder for I.V. infusion 150 mg | Valid |
| 11107N | FOSAPREPITANT-AFT | Fosaprepitant | Powder for I.V. infusion 150 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-fosaprepitant-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Fosaprepitant the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Powder for I.V. infusion 150 mg | 2 |
| Brand listed on the PBS | Emend IV | 1 |
| Brand listed on the PBS | FOSAPREPITANT-AFT | 1 |
| Ingredient(s) | Fosaprepitant | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-fosaprepitant-1 -->

## Cytotoxicity

Fosaprepitant is a supportive-care antiemetic, not an antineoplastic agent, so no cytotoxicity assessment applies.

## Safety Considerations

- **Contraindications (model signal, not label text)**: The TxGNN model (deep learning) flags a possible contraindication with **liver failure**. This is not derived from the product label and may reflect similarities the model learned between related diseases, not biological evidence. It should be verified against the TGA-approved Product Information (PI).
- **Drug Interactions**: 100 interactions were identified in total. The following are examples from the DDInter source.
  - **Major**: eliglustat, naloxegol
  - **Moderate**: corticosteroids (dexamethasone, hydrocortisone, betamethasone, budesonide, triamcinolone), clarithromycin, cimetidine, proton pump inhibitors (rabeprazole, lansoprazole), miconazole, pioglitazone, glimepiride, nateglinide, saxagliptin, alosetron, dronabinol, naldemedine

Please refer to the TGA-approved Product Information (PI) for the full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone (L5). There are no trials or publications, and no plausible mechanistic link between NK1 antagonism and the V2 receptor gain-of-function that causes NSIAD.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) and a testable mechanistic hypothesis for NSIAD
- The approved indication text and the TGA Product Information, including warnings and contraindications, to allow safety screening
- Preclinical or case-level evidence of an effect on water balance or vasopressin signalling
- Review of the liver failure contraindication signal and the CYP3A4-related interaction burden for the target population

## Other Predicted Indications (Context)

The other top-ranked predictions are also model-only (L5) with no supporting trials or literature, and all carry a Hold recommendation. They are pneumocystosis, leprosy, cryptococcal meningitis, multiple endocrine neoplasia, intracranial abscess, *Plasmodium falciparum* malaria, echinococcosis and hyperargininemia. The exception is **retinitis** (rank 7, score 0.9968), which has L4 preclinical support from one mouse study (PMID [32058829](https://pubmed.ncbi.nlm.nih.gov/32058829/), 2021, *Ocular Immunology and Inflammation*). That study showed fosaprepitant blocked UVR-B-induced NK1R expression in ocular tissues. It used a UV-induced injury model and not clinical retinitis, so its translational relevance is uncertain. It is classed as a research question and not a development candidate.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Navitrux (fosaprepitant) prescribing information, AVYXA Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a41b7c3a-1376-43a7-b5b9-6ba2eba1e169) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

