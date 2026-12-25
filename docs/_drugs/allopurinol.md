---
layout: default
title: Allopurinol
parent: Model Prediction Only (L5)
nav_order: 34
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Allopurinol: predicted new indication Hepatic porphyria (evidence level L5). Approved use: Gout, hyperuricaemia, acute urate nephropathy"
monitor_inn: "Allopurinol"
predicted_indications: ["hepatic porphyria", "hepatopulmonary syndrome", "early-onset familial noncirrhotic portal hypertension", "idiopathic copper-associated cirrhosis", "primitive portal vein thrombosis", "hepatoportal sclerosis", "disorder of phenylalanine metabolism", "immune-mediated necrotizing myopathy", "antisynthetase syndrome", "idiopathic eosinophilic myositis"]
---

# Allopurinol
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

## Allopurinol: From Gout to Hepatic Porphyria
{: .text-alpha }

## One-Sentence Summary

Allopurinol is a xanthine oxidase inhibitor, originally used to treat gout, hyperuricaemia and acute urate nephropathy.
The TxGNN model predicts it may be effective for **hepatic porphyria**, but there are **0 clinical trials** and only **2 loosely related publications** (a hypothesis paper and a rat study, neither of which tests allopurinol), so this remains a model prediction with very little support.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Gout, hyperuricaemia, acute urate nephropathy (the ARTG entry in the data compiled for this report has no indication text) |
| Predicted New Indication | Hepatic porphyria |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for allopurinol: "Allopurinol is a structural analogue of the natural purine base, hypoxanthine. Allopurinol and its oxypurinol metabolite inhibitor xanthine oxidase, the enzyme responsible for the conversion of hypoxanthine to xanthine and of xanthine to uric acid, the end product of purine metabolism in humans." ([DailyMed: Aloprim (allopurinol) prescribing information, Mylan Institutional LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=10cc918f-aa44-415b-932d-2404695ac449), label version 2022-02-18; accessed 2026-11-19.) Allopurinol is generally known as a xanthine oxidase inhibitor that lowers uric acid production, and its efficacy in gout is well established. A mechanistic link to hepatic porphyria is not demonstrated.

The two publications retrieved are indirect. One is a hypothesis paper on targeting 5-aminolevulinate synthase (the rate-limiting enzyme of haem synthesis) through tryptophan and haem-utilisation pathways. The other is a rat study of carbamazepine and hepatic haem metabolism. Neither studies allopurinol as a treatment for porphyria.

There is also a safety concern. Allopurinol has been reported to affect hepatic haem turnover in animal models and may be porphyrinogenic in some settings, so the direction of effect is uncertain and could be harmful. The very high TxGNN score is a model output and is not backed by clinical data. Several other predictions share near-identical scores, which suggests a shared TxGNN model (deep learning) artefact rather than disease-specific signal.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31443750](https://pubmed.ncbi.nlm.nih.gov/31443750/) | 2019 | Hypothesis/Review | Medical Hypotheses | Proposes metabolic targeting of liver 5-ALAS, via tryptophan or inhibition of haem use by tryptophan 2,3-dioxygenase, as therapy for acute hepatic porphyrias. Does not test allopurinol. |
| [1567472](https://pubmed.ncbi.nlm.nih.gov/1567472/) | 1992 | Preclinical (rat) | Biochemical Pharmacology | Low-dose carbamazepine worsened loss of haem in rat liver, relevant to how drugs exacerbate porphyria. Does not involve allopurinol. |

<!-- review:begin au-lt-20261225-allopurinol-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Allopurinol as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01391325](https://clinicaltrials.gov/study/NCT01391325) | Allopurinol Outcome Study | Phase 4 | Completed | 1735 | Camperdown · Wollongong · Birsbane and 8 more site(s) | 2011-07 – 2013-03 |
| [NCT05586971](https://clinicaltrials.gov/study/NCT05586971) | Tigulixostat, Phase 3 Study, Allopurinol Controlled in Gout Patients | Phase 3 | Completed | 2202 | Emeritus Research (Melbourne) · Holdsworth House Medical Practice · Griffith University Clinical Trial Unit and 2 more site(s) | 2023-03-30 – 2025-05-06 |
| [NCT01493531](https://clinicaltrials.gov/study/NCT01493531) | Combining Lesinurad With Allopurinol in Inadequate Responders | Phase 3 | Completed | 610 | Camperdown · Wollongong · Bisbane and 6 more site(s) | 2011-12 – 2014-07 |
| [NCT05818085](https://clinicaltrials.gov/study/NCT05818085) | Phase 2b/3 Study to Assess ABP-671 a Novel URAT1 Inhibitor in Participants With Gout | Phase 2/3 | Completed | 300 | Paratus Clinical Research Western Sydney · Emeritus Research Sydney · Paratus Clinical Research Central Coast and 3 more site(s) | 2023-08-11 – 2025-03-30 |
| [NCT06276556](https://clinicaltrials.gov/study/NCT06276556) | Extension Study of ABP-671 in Participants With Gout | Phase 2/3 | Terminated | 43 | Paratus Clinical Research Western Sydney · Emeritus Research Sydney · Paratus Clinical Research Central Coast and 3 more site(s) | 2024-04-22 – 2024-09-05 |
| [NCT02953509](https://clinicaltrials.gov/study/NCT02953509) | Trial of Magrolimab (Hu5F9-G4) in Combination With Rituximab or Rituximab + Chemotherapy in Participants With Relapsed/Refractory B-cell Non-Hodgkin's… | Phase 1/2 | Terminated | 178 | Princess Alexandra Hospital · St. Vincent's Hospital Melbourne · Linear Clinical Research Ltd | 2016-11-21 – 2024-03-25 |
| [NCT04327024](https://clinicaltrials.gov/study/NCT04327024) | Study of Verinurad in Heart Failure With Preserved Ejection Fraction | Phase 2 | Completed | 159 | Research Site | 2020-05-19 – 2022-04-29 |
| [NCT04347005](https://clinicaltrials.gov/study/NCT04347005) | The Study is Designed to Evaluate Single Ascending Doses of AR882 in Healthy Adult Males | Phase 1 | Completed | 64 | Nucleus Network Pty, Ltd. | 2019-01-22 – 2019-07-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 8 record(s) found; 8 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-allopurinol-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2600W | Zyloprim | Allopurinol | Tablet 100 mg | Valid |
| 2604C | Zyloprim | Allopurinol | Tablet 300 mg | Valid |
| 13358C | Zyloprim | Allopurinol | Tablet 100 mg | Valid |
| 13575L | Zyloprim | Allopurinol | Tablet 300 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-allopurinol-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Allopurinol the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 100 mg | 2 |
| Form and strength | Tablet 300 mg | 2 |
| Brand listed on the PBS | Zyloprim | 4 |
| Ingredient(s) | Allopurinol | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-allopurinol-1 -->

## Safety Considerations

- **Disease contraindications flagged in the knowledge graph** (these come from the TxGNN knowledge graph, not product label text): liver disease, gallbladder disease, impaired renal function, hypersensitivity vasculitis, cutaneous leukocytoclastic angiitis, allergic cutaneous vasculitis, and anti-glomerular basement membrane disease.
- **Drug interactions** (100 recorded; examples below):
  - *Moderate*: aluminium hydroxide, attapulgite, kaolin, magaldrate, sucralfate
  - *Minor*: amoxicillin, chlorpropamide
  - *Unknown severity*: calcitriol, vitamin A, pantoprazole, omeprazole, glimepiride, metformin, acarbose, rosiglitazone, mesalazine, doxycycline, clotrimazole, morphine, palonosetron

Please refer to the TGA-approved Product Information (PI) for full warnings and contraindications, as label-based safety data was not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by indirect literature and no clinical trials, and the available information suggests the effect on porphyria could be neutral or harmful. A high model score alone is not sufficient to justify progression.

**To proceed, the following is needed:**
- A review of whether allopurinol is porphyrinogenic, including the TGA PI and porphyria drug-safety databases
- Mechanism of action data and a specific mechanistic rationale linking xanthine oxidase inhibition to haem biosynthesis
- Preclinical studies directly testing allopurinol in porphyria models
- Retrieval of PI warnings and contraindications to complete safety screening
- Confirmation of the approved indication text for the ARTG entry

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Aloprim (allopurinol) prescribing information, Mylan Institutional LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=10cc918f-aa44-415b-932d-2404695ac449) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 8 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

