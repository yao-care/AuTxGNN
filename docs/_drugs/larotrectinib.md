---
layout: default
title: Larotrectinib
parent: Model Prediction Only (L5)
nav_order: 415
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Larotrectinib: predicted new indication Multiple endocrine neoplasia (evidence level L5). Approved use: Not available in the compiled data"
monitor_inn: "Larotrectinib"
predicted_indications: ["multiple endocrine neoplasia", "HER2 positive breast carcinoma"]
---

# Larotrectinib
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Larotrectinib: From NTRK Fusion-Positive Solid Tumours to Multiple Endocrine Neoplasia
{: .text-alpha }

## One-Sentence Summary

Larotrectinib (Vitrakvi) is a selective TRK inhibitor registered in Australia, with an approved indication text that is not available in the data compiled for this report.
The TxGNN model predicts it may be effective for **multiple endocrine neoplasia (MEN)**, but support is indirect: **1 clinical trial** (a large precision-oncology basket study) and **2 publications** (a review and a mechanistic case report), none specific to MEN.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the compiled data (the ARTG indication text is blank) |
| Predicted New Indication | Multiple endocrine neoplasia |
| TxGNN Prediction Score | 0.9924 |
| Evidence Level | L5 (indirect; no MEN-specific studies) |
| Australia Market Status | Listed on the PBS Schedule (12 of 12 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 12 (valid: 12) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for larotrectinib: "Larotrectinib is an inhibitor of the tropomyosin receptor kinases (TRK), TRKA, TRKB, and TRKC. In a broad panel of purified enzyme assays, larotrectinib inhibited TRKA, TRKB, and TRKC with IC 50 values between 5-11 nM. One other kinase TNK2 was inhibited at approximately 100-fold higher concentration." ([DailyMed: Vitrakvi (larotrectinib) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0c8ca614-58b2-4aa4-83d3-0387a8f782fd), label version 2026-05-22; accessed 2026-11-19.) Based on known information, larotrectinib is a selective TRK inhibitor used on a tumour-agnostic basis for NTRK fusion-positive solid tumours. Its efficacy is confined to tumours driven by NTRK fusions, and mechanistically it may be applicable to a new indication only where such a driver is present.

MEN is driven mainly by RET alterations (MEN2) or MEN1 alterations, not NTRK fusions, so the direct mechanistic link is weak. The only plausible connections are:

- NTRK-fusion-positive tumours that arise in endocrine tissue, such as thyroid.
- The RET-pathway literature on kinase inhibitor resistance, which is relevant to the wider field but does not involve larotrectinib.

The high TxGNN score should therefore be read as a computational signal, not as evidence of clinical benefit in MEN.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02465060](https://clinicaltrials.gov/study/NCT02465060) | Phase 2 | Active, not recruiting | 6,452 | NCI-MATCH: genetically directed treatment in advanced, refractory solid tumours, lymphomas and myeloma. Larotrectinib's relevance depends on an NTRK fusion, not on a MEN diagnosis, so this is indirect support only. |

No ANZCTR trials were identified in the compiled data.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31322645](https://pubmed.ncbi.nlm.nih.gov/31322645/) | 2019 | Review | Endocrine Reviews | Kinase inhibitors for advanced thyroid cancer, including mutation-specific approvals. |
| [38438731](https://pubmed.ncbi.nlm.nih.gov/38438731/) | 2024 | Preclinical/Mechanistic | NPJ Precision Oncology | Off-target resistance to selective RET inhibition in a patient with medullary thyroid carcinoma. Not about larotrectinib. |

---

<!-- review:begin au-lt-20261225-larotrectinib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Larotrectinib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT03155620](https://clinicaltrials.gov/study/NCT03155620) | Targeted Therapy Directed by Genetic Testing in Treating Pediatric Patients With Relapsed or Refractory Advanced Solid Tumors, Non-Hodgkin Lymphomas,… | Phase 2 | Active Not Recruiting | 1377 | Perth Children's Hospital | 2017-07-31 – 2027-01-06 |
| [NCT02576431](https://clinicaltrials.gov/study/NCT02576431) | A Study to Test the Effect of the Drug Larotrectinib in Adults and Children With NTRK-fusion Positive Solid Tumors | Phase 2 | Completed | 215 | Macquarie University Hospital · Royal Darwin Hospital · St John of God Healthcare | 2015-09-30 – 2025-09-29 |
| [NCT02637687](https://clinicaltrials.gov/study/NCT02637687) | A Study to Test the Safety and Efficacy of the Drug Larotrectinib for the Treatment of Tumors With NTRK-fusion in Children | Phase 1/2 | Active Not Recruiting | 154 | Sydney Children's Hospital · Women's and Children's Hospital · Royal Children's Hospital Melbourne | 2015-12-16 – 2026-09-30 |
| [NCT04655404](https://clinicaltrials.gov/study/NCT04655404) | A Pilot Study of Larotrectinib for Newly-Diagnosed High-Grade Glioma With NTRK Fusion | Early Phase 1 | Active Not Recruiting | 15 | Sydney Children's Hospital · Queensland Children's Hospital · Perth Children's Hospital | 2021-04-08 – 2036-12-01 |
| [NCT07908147](https://clinicaltrials.gov/study/NCT07908147) | Biomarker-guided RAdiation-deferring Treatment in Younger GBM Patients - Pilot Study | Early Phase 1 | Not Yet Recruiting | 12 | Austin Hospital | 2027-03 – 2028-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-larotrectinib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 13027P | Vitrakvi | Larotrectinib | Capsule 25 mg (as sulfate) | Valid |
| 13029R | Vitrakvi | Larotrectinib | Capsule 25 mg (as sulfate) | Valid |
| 13031W | Vitrakvi | Larotrectinib | Capsule 100 mg (as sulfate) | Valid |
| 13043L | Vitrakvi | Larotrectinib | Capsule 100 mg (as sulfate) | Valid |
| 13281B | Vitrakvi | Larotrectinib | Oral solution 20 mg per mL (as sulfate), 50 mL, 2 | Valid |
| 13289K | Vitrakvi | Larotrectinib | Oral solution 20 mg per mL (as sulfate), 50 mL, 2 | Valid |
| 14230Y | Vitrakvi | Larotrectinib | Oral solution 20 mg per mL (as sulfate), 50 mL, 2 | Valid |
| 14256H | Vitrakvi | Larotrectinib | Oral solution 20 mg per mL (as sulfate), 50 mL, 2 | Valid |
| 14257J | Vitrakvi | Larotrectinib | Capsule 25 mg (as sulfate) | Valid |
| 14258K | Vitrakvi | Larotrectinib | Capsule 25 mg (as sulfate) | Valid |
| 14282Q | Vitrakvi | Larotrectinib | Capsule 100 mg (as sulfate) | Valid |
| 14300P | Vitrakvi | Larotrectinib | Capsule 100 mg (as sulfate) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-larotrectinib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Larotrectinib the data hold 12 PBS item(s): 12 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 25 mg (as sulfate) | 4 |
| Form and strength | Capsule 100 mg (as sulfate) | 4 |
| Form and strength | Oral solution 20 mg per mL (as sulfate), 50 mL, 2 | 4 |
| Brand listed on the PBS | Vitrakvi | 12 |
| Ingredient(s) | Larotrectinib | 12 |

Source: PBS Schedule items as held in the data used for this report; counted over 12 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-larotrectinib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (TRK kinase inhibitor) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the PI warnings and precautions |
| Monitoring Items | Please refer to the PI warnings and precautions |
| Handling Protection | Please refer to the PI and local cytotoxic drug handling policies |

---

## Safety Considerations

Label-based warnings and contraindications were not available in the compiled data. Please refer to the TGA-approved Product Information (PI) for safety information.

**Drug Interactions:** The interaction screen returned 100 interacting drugs; the first 20 returned are summarised here. Larotrectinib is primarily metabolised via CYP3A4, which is consistent with several of these interactions.

- **Major:** Clarithromycin
- **Moderate:** Hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide (including nasal), pioglitazone, saxagliptin, aprepitant, omeprazole, cimetidine, dolasetron, dronabinol, eliglustat, naldemedine, naltrexone, cisapride, clotrimazole
- **Minor:** Naloxegol

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a computational score and indirect evidence: a basket trial that does not test MEN specifically, and literature on thyroid cancer and RET inhibitors. There is no clear mechanistic link between TRK inhibition and the main drivers of MEN. Larotrectinib's established activity is limited to NTRK fusion-positive tumours.

**To proceed, the following is needed:**
- Evidence of NTRK fusions in MEN-associated tumours, to define whether a biomarker-selected subgroup exists
- Case series or trial data on larotrectinib in endocrine tumours
- The approved indication text and the safety sections of the PI (warnings, contraindications)
- Detailed mechanism of action data
- A review of the CYP3A4-related interactions, particularly with clarithromycin, if a clinical pathway is considered

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Vitrakvi (larotrectinib) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0c8ca614-58b2-4aa4-83d3-0387a8f782fd) |
| 2026-12-25 | PBS listing facts for Australia (counted over 12 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

