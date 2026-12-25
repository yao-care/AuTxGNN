---
layout: default
title: Romiplostim
parent: Model Prediction Only (L5)
nav_order: 647
evidence_level: L5
indication_count: 10
monitor_inn: "Romiplostim"
predicted_indications: ["primary release disorder of platelets", "pseudo-von Willebrand disease", "Glanzmann thrombasthenia", "fetal and neonatal alloimmune thrombocytopenia", "Scott syndrome", "hemorrhagic disorder due to a constitutional thrombocytopenia", "bleeding diathesis due to a collagen receptor defect", "platelet-type bleeding disorder", "autosomal dominant macrothrombocytopenia", "Ehlers-Danlos syndrome, fibronectinemic type"]
last_modified_at: 2026-11-24
description: "Romiplostim: predicted new indication Primary release disorder of platelets (evidence level L5). Approved use: Relations recorded in the knowledge graph: idiopathic aplastic anaemi…"
---

# Romiplostim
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

## Romiplostim: From Immune Thrombocytopenia to Primary Release Disorder of Platelets
{: .text-alpha }

## One-Sentence Summary

Romiplostim (Nplate) is a thrombopoietin receptor agonist whose recorded uses in the knowledge graph include aplastic anaemia and autoimmune thrombocytopenia. The TxGNN model predicts it may be effective for **primary release disorder of platelets**, but **no clinical trials** and only **1 mechanistic publication** (on immune thrombocytopenia, a different disease) are available. This prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Relations recorded in the knowledge graph: idiopathic aplastic anaemia, aplastic anaemia, autoimmune thrombocytopenia (the local ARTG record contains no indication text) |
| Predicted New Indication | Primary release disorder of platelets |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for romiplostim: "Nplate increases platelet production through binding and activation of the TPO receptor, a mechanism analogous to endogenous TPO." ([DailyMed: Nplate (romiplostim) prescribing information, Amgen, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c45f9a58-37c1-4f76-8e36-97d38c577037), label version 2026-06-23; accessed 2026-11-19.) From the pharmacology record, romiplostim is a peptide agonist of the thrombopoietin receptor (MPL), which stimulates megakaryocyte maturation and platelet production.

Primary release disorder of platelets is a qualitative defect in platelet function. Raising the platelet count would not be expected to correct a defect in how platelets function, so the mechanistic link is weak. The only linked paper (PMID 25682608) describes autoantibodies inhibiting proplatelet formation in immune thrombocytopenia, which is a different disease mechanism. The very high model score is not backed by clinical evidence.

Other predicted conditions follow a similar pattern. Pseudo-von Willebrand disease, Glanzmann thrombasthenia, Scott syndrome, collagen receptor defects and platelet-type bleeding disorders are mostly function defects, where a platelet-count-raising drug has no clear rationale. Fetal and neonatal alloimmune thrombocytopenia (rank 4) is the most plausible hypothesis, because it is an immune-mediated thrombocytopenia related to the immune thrombocytopenia setting. The evidence for it is indirect, however (see below).

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

The one publication linked to the top-ranked prediction:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [25682608](https://pubmed.ncbi.nlm.nih.gov/25682608/) | 2015 | Basic/mechanistic research | Haematologica | Antiplatelet autoantibodies from immune thrombocytopenia patients inhibited proplatelet formation by megakaryocytes in vitro. This concerns a different disease. |

For the fourth-ranked prediction (fetal and neonatal alloimmune thrombocytopenia), only indirect literature exists and no study addresses that disease directly:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31239245](https://pubmed.ncbi.nlm.nih.gov/31239245/) | 2019 | Review | Blood Advances | Romiplostim in paediatric immune thrombocytopenia: drug development and current practice |
| [34711622](https://pubmed.ncbi.nlm.nih.gov/34711622/) | 2021 | Case report | BMJ Case Reports | Management of refractory immune thrombocytopenia in pregnancy |
| [23822831](https://pubmed.ncbi.nlm.nih.gov/23822831/) | 2013 | Case report | Eur J Haematol | Complete remission of refractory immune thrombocytopenia after a short course of romiplostim |
| [20410910](https://pubmed.ncbi.nlm.nih.gov/20410910/) | 2010 | Review/commentary | J Perinatol | Whether novel thrombopoietic agents should be introduced in neonatal care |
| [27605856](https://pubmed.ncbi.nlm.nih.gov/27605856/) | 2016 | Case report | Asian J Transfus Sci | Refractory immune thrombocytopenia in pregnancy managed with eltrombopag (not romiplostim) |
| [23257464](https://pubmed.ncbi.nlm.nih.gov/23257464/) | 2012 | Review | Zhongguo Shi Yan Xue Ye Xue Za Zhi | Advances in thrombopoietic drugs for childhood immune thrombocytopenia |

<!-- review:begin au-lt-20261225-romiplostim-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Romiplostim as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02279173](https://clinicaltrials.gov/study/NCT02279173) | Long-term Study of Romiplostim in Thrombocytopenic Pediatric Patients With Immune Thrombocytopenia (ITP) | Phase 3 | Completed | 203 | Research Site | 2014-12-10 – 2019-08-08 |
| [NCT01071954](https://clinicaltrials.gov/study/NCT01071954) | A Study Evaluating the Safety and Efficacy of Long-term Dosing of Romiplostim in Thrombocytopenic Pediatric Patients With Immune (Idiopathic) Thromboc… | Phase 3 | Completed | 66 | Research Site | 2009-12-30 – 2017-01-12 |
| [NCT01444417](https://clinicaltrials.gov/study/NCT01444417) | Safety and Efficacy Study of Romiplostim to Treat Immune Thrombocytopenia (ITP) in Pediatric Patients | Phase 3 | Completed | 62 | Research Site | 2012-01 – 2015-02 |
| [NCT01143038](https://clinicaltrials.gov/study/NCT01143038) | Interventional Study in Adults With Immune Thrombocytopenia Purpura (ITP) Receiving Romiplostim | Phase 2 | Completed | 75 | Research Site | 2010-11-30 – 2013-12-26 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-romiplostim-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 9696H | Nplate | Romiplostim | Powder for injection 375 micrograms | Valid |
| 9697J | Nplate | Romiplostim | Powder for injection 375 micrograms | Valid |
| 9698K | Nplate | Romiplostim | Powder for injection 625 micrograms | Valid |
| 9699L | Nplate | Romiplostim | Powder for injection 625 micrograms | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-romiplostim-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Romiplostim the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Powder for injection 375 micrograms | 2 |
| Form and strength | Powder for injection 625 micrograms | 2 |
| Brand listed on the PBS | Nplate | 4 |
| Ingredient(s) | Romiplostim | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-romiplostim-1 -->

## Safety Considerations

- **Drug Interactions**:
  - Carfilzomib: Major interaction (DDInter).
  - Thrombopoietin receptor (MPL): the pharmacological target of romiplostim, listed in the pharmacology record rather than as a clinical interaction.

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications. Placental transfer and fetal or neonatal safety remain unresolved for the alloimmune thrombocytopenia hypothesis.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trial or publication directly studies primary release disorder of platelets, so the evidence level is L5. The mechanism (raising platelet count) does not match a qualitative platelet function defect. The model score alone is not enough to justify progression.

**To proceed, the following is needed:**
- Mechanism of action data and TGA PI warnings and contraindications (currently missing)
- Direct clinical or mechanistic evidence in the predicted disease
- For the more plausible fetal and neonatal alloimmune thrombocytopenia hypothesis: disease-specific studies and a dedicated safety assessment covering placental transfer and neonatal platelet response
- For inherited thrombocytopenias: subtype-specific evidence, since the category is too heterogeneous to assess

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Nplate (romiplostim) prescribing information, Amgen, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c45f9a58-37c1-4f76-8e36-97d38c577037) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

