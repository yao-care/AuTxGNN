---
layout: default
title: Selumetinib
parent: Model Prediction Only (L5)
nav_order: 667
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Selumetinib"
predicted_indications: ["familial generalized lentiginosis", "gastrocutaneous syndrome", "rhabdoid tumor", "congenital multiple café-au-lait macules-increased sister chromatid exchange syndrome", "acromelanosis", "Moynahan syndrome", "leukonychia totalis-acanthosis-nigricans-like lesions-abnormal hair syndrome", "osteopathia striata-pigmentary dermopathy-white forelock syndrome", "peripheral nerve schwannoma", "trigeminal schwannoma"]
description: "Selumetinib: predicted new indication Familial generalized lentiginosis (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Selumetinib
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

## Selumetinib: Familial generalized lentiginosis
{: .text-alpha }

## One-Sentence Summary

Selumetinib is an oral MEK inhibitor originally used to treat neurofibromatosis.
The TxGNN model ranks **familial generalized lentiginosis** as its top prediction, but there are currently **no clinical trials and no publications** supporting this specific indication.
The best-supported predicted indication in the data compiled for this report is **peripheral nerve schwannoma** (3 clinical trials, 6 publications), which is discussed below.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Familial generalized lentiginosis |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

Of the ten predicted indications, only two have any supporting evidence: peripheral nerve schwannoma (L3, 0.9995) and rhabdoid tumour (L4, 0.9996). The other eight are model predictions only (L5).

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for selumetinib: "Selumetinib is an inhibitor of mitogen-activated protein kinase kinases 1 and 2 (MEK1/2). MEK1/2 proteins are upstream regulators of the extracellular signal-related kinase (ERK) pathway. Both MEK and ERK are critical components of the RAS-regulated RAF-MEK-ERK pathway, which is often activated in different types of cancers." ([DailyMed: Koselugo (selumetinib) prescribing information, AstraZeneca Pharmaceuticals LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7d042c61-f28f-4ab5-ab10-d7558c0d49ff), label version 2026-05-26; accessed 2026-11-19.) Based on known information, selumetinib is a MEK inhibitor, and its efficacy in neurofibromatosis (NF1 plexiform neurofibromas) has been established. Mechanistically, it may be applicable to other conditions driven by RAS/MAPK pathway dysregulation.

For **familial generalized lentiginosis**, the prediction is not backed by trials or literature. Lentiginoses of this type are often linked to RAS/MAPK pathway dysregulation, which a MEK inhibitor could plausibly modulate. The similarity to the original indication has not yet been assessed. Several other top-ranked predictions (gastrocutaneous syndrome, café-au-lait macule syndromes, acromelanosis, Moynahan syndrome) come from the TxGNN model (deep learning), and their scores may reflect similarities the model learned between related diseases, not biological evidence.

The two predictions with real supporting data are more informative:
- **Peripheral nerve schwannoma:** Loss of NF2 and interactions between the NF1 and NF2 tumour suppressors drive Schwann cell tumours through RAS/MAPK signalling, making MEK inhibition plausible. Evidence is limited to early-phase trials and a case report.
- **Rhabdoid tumour:** Preclinical work in atypical teratoid rhabdoid tumours suggests dependence on the MAPK pathway.

## Clinical Trial Evidence

No clinical trials are registered for the top-ranked indication, familial generalized lentiginosis. The trials below relate to the better-supported predictions.

**Peripheral nerve schwannoma**

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT03095248](https://clinicaltrials.gov/study/NCT03095248) | Phase 2 | Terminated | 10 | Selumetinib in NF2-related tumours, assessing tumour growth and hearing changes. Terminated early and underpowered, but the most direct evidence. |
| [NCT07707947](https://clinicaltrials.gov/study/NCT07707947) | Phase 2 | Not yet recruiting | 20 | Single-arm study of a MEK1/2 inhibitor (selumetinib) in NF2-related schwannomatosis, in adults and children with inoperable or progressive tumours. No results yet. |
| [NCT07713745](https://clinicaltrials.gov/study/NCT07713745) (PRIME-NF2) | Phase 2 | Not yet recruiting | 200 | Adaptive platform-basket trial in NF2-related schwannomatosis across four tumour types. Selumetinib's inclusion as an arm is not confirmed. |

**Rhabdoid tumour**

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT03155620](https://clinicaltrials.gov/study/NCT03155620) | Phase 2 | Active, not recruiting | 1377 | NCI-COG Pediatric MATCH screening protocol assigning targeted therapy by genetic testing. Selumetinib is one arm for MAPK-pathway alterations, and no rhabdoid-specific efficacy data are shown. |

## Literature Evidence

No publications are available for familial generalized lentiginosis. The publications below relate to the better-supported predictions.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37906356](https://pubmed.ncbi.nlm.nih.gov/37906356/) | 2023 | Review | Current Oncology Reports | Management of nervous system tumours in neurofibromatosis and schwannomatosis. MEK inhibitors have shown promise. |
| [37046591](https://pubmed.ncbi.nlm.nih.gov/37046591/) | 2023 | Review / expert recommendations | Cancers | EURACAN recommendations on peripheral and cranial nerve tumours. Evidence is low because of rarity. |
| [38058737](https://pubmed.ncbi.nlm.nih.gov/38058737/) | 2023 | Case report | Mol Ther Methods Clin Dev | Partial response to selumetinib in a patient with an NF2-associated ependymoma. |
| [38216572](https://pubmed.ncbi.nlm.nih.gov/38216572/) | 2024 | Preclinical | Nature Communications | NF1 and NF2 tumour suppressors interact to drive Schwann cell tumour de-differentiation and treatment resistance. |
| [25638158](https://pubmed.ncbi.nlm.nih.gov/25638158/) | 2015 | Preclinical | Oncotarget | In atypical teratoid rhabdoid tumours, LIN28 disruption reveals the MAPK pathway as a therapeutic target. |
| [33835000](https://pubmed.ncbi.nlm.nih.gov/33835000/) | 2020 | Case report | Acta Dermatovenerol Croat | Plexiform neurofibroma without NF1. |
| [40861330](https://pubmed.ncbi.nlm.nih.gov/40861330/) | 2025 | Case report | Surgical Case Reports | Surgical management of a giant mediastinal schwannoma in NF1. Not related to selumetinib therapy. |

<!-- review:begin au-lt-20261225-selumetinib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Selumetinib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01933932](https://clinicaltrials.gov/study/NCT01933932) | Assess Efficacy & Safety of Selumetinib in Combination With Docetaxel in Patients Receiving 2nd Line Treatment for v-Ki-ras2 Kirsten Rat Sarcoma Viral… | Phase 3 | Active Not Recruiting | 510 | Research Site | 2013-09-25 – 2026-12-31 |
| [NCT04924608](https://clinicaltrials.gov/study/NCT04924608) | Efficacy and Safety of Selumetinib in Adults With NF1 Who Have Symptomatic, Inoperable Plexiform Neurofibromas | Phase 3 | Active Not Recruiting | 145 | Research Site | 2021-11-19 – 2029-02-15 |
| [NCT03155620](https://clinicaltrials.gov/study/NCT03155620) | Targeted Therapy Directed by Genetic Testing in Treating Pediatric Patients With Relapsed or Refractory Advanced Solid Tumors, Non-Hodgkin Lymphomas,… | Phase 2 | Active Not Recruiting | 1377 | Perth Children's Hospital | 2017-07-31 – 2027-01-06 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-selumetinib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 14236G | Koselugo | Selumetinib | Capsule 10 mg | Valid |
| 14287Y | Koselugo | Selumetinib | Capsule 25 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-selumetinib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Selumetinib the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 10 mg | 1 |
| Form and strength | Capsule 25 mg | 1 |
| Brand listed on the PBS | Koselugo | 2 |
| Ingredient(s) | Selumetinib | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-selumetinib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (MEK inhibitor) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Please refer to the Product Information (PI) warnings and precautions |
| Handling Protection | Please refer to the Product Information (PI) warnings and precautions |

## Safety Considerations

Warning and contraindication data were not available for this report. Please refer to the TGA-approved Product Information (PI) for safety information.

**Drug Interactions:** 84 interactions were identified. Those with **Major** severity in the listed data:
- Aprepitant
- Dexamethasone
- Clarithromycin
- Cobicistat

Examples with **Moderate** severity include acetylsalicylic acid, cimetidine, clotrimazole, deferasirox, and a group of anticoagulants and antiplatelets (apixaban, betrixaban, bivalirudin, cangrelor, caplacizumab, cilostazol, dipyridamole, abciximab, antithrombin III). Only 20 of the 84 interactions were available for review, so the full list should be checked.

## Conclusion and Next Steps

**Decision: Hold** (for familial generalized lentiginosis)

**Rationale:**
The top-ranked prediction is based on the model score alone, with no trials or literature. Selumetinib is already marketed in Australia, but the safety data needed for screening are missing. Peripheral nerve schwannoma (NF2-related) is the most promising candidate. It has L3 evidence and one directly relevant Phase 2 trial, which was terminated with only 10 patients, so it is best treated as a research question rather than a Go decision.

**To proceed, the following is needed:**
- Product Information warnings and contraindications for Koselugo from the TGA or PBS
- Detailed mechanism of action data
- The approved indication text for ARTG 14236G
- For familial generalized lentiginosis: any mechanistic, preclinical or case-level evidence
- For NF2-related schwannoma: results from NCT03095248 and the outcomes of the not-yet-recruiting NCT07707947 and NCT07713745, including confirmation of whether selumetinib is an arm in PRIME-NF2
- A review of the full list of 84 drug interactions, particularly with CYP3A4 inhibitors and anticoagulants

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available for selumetinib in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Koselugo (selumetinib) prescribing information, AstraZeneca Pharmaceuticals LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7d042c61-f28f-4ab5-ab10-d7558c0d49ff) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

