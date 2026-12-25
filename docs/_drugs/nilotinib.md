---
layout: default
title: Nilotinib
parent: Model Prediction Only (L5)
nav_order: 502
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Nilotinib: predicted new indication Dermatofibrosarcoma protuberans (evidence level L5). Approved use: Chronic myelogenous leukaemia, BCR-ABL1 positive"
monitor_inn: "Nilotinib"
predicted_indications: ["dermatofibrosarcoma protuberans"]
---

# Nilotinib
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

## Nilotinib: From Chronic Myelogenous Leukaemia (BCR-ABL1 Positive) to Dermatofibrosarcoma Protuberans
{: .text-alpha }

## One-Sentence Summary

Nilotinib is a kinase inhibitor originally used to treat BCR-ABL1-positive chronic myelogenous leukaemia.
The TxGNN model predicts it may be effective for **dermatofibrosarcoma protuberans (DFSP)**,
but currently only **1 review article** supports this direction, with **no registered clinical trials** for this specific disease.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Chronic myelogenous leukaemia, BCR-ABL1 positive |
| Predicted New Indication | Dermatofibrosarcoma protuberans |
| TxGNN Prediction Score | 0.9931 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (7 of 7 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 7 (valid: 7) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for nilotinib: "Nilotinib is an inhibitor of the BCR-ABL kinase. Nilotinib binds to and stabilizes the inactive conformation of the kinase domain of ABL protein. In vitro, nilotinib inhibited BCR-ABL mediated proliferation of murine leukemic cell lines and human cell lines derived from patients with Ph+ CML." ([DailyMed: Cavhanza (nilotinib) prescribing information, Cycle Pharmaceuticals Ltd](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98b197ea-bca4-427e-8737-97f70a3262bc), label version 2026-07-20; accessed 2026-11-19.) Based on the known pharmacology of nilotinib, it inhibits BCR-ABL and also inhibits platelet-derived growth factor receptors (PDGFR).

DFSP is driven by the COL1A1-PDGFB gene fusion, which causes autocrine activation of PDGFRB. Because nilotinib inhibits PDGFR in addition to BCR-ABL, there is a plausible mechanistic link between its action in leukaemia and in DFSP.

However, the only supporting item is a 2018 review of small-molecule PDGFR inhibitors. Clinical evidence in DFSP relates mainly to imatinib, and no nilotinib-specific trial is listed. The prediction is therefore mechanistically reasonable but clinically unproven.

## Clinical Trial Evidence

Currently no related clinical trials registered for dermatofibrosarcoma protuberans.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02587169](https://clinicaltrials.gov/study/NCT02587169) | Phase 1/2 | Unknown | 40 | Nilotinib plus doxorubicin as neoadjuvant treatment in retroperitoneal liposarcoma and leiomyosarcoma (GEIS-27); not specific to DFSP |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29408302](https://pubmed.ncbi.nlm.nih.gov/29408302/) | 2018 | Review | Pharmacological Research | Reviews small-molecule PDGFR inhibitors in neoplastic disorders, supporting the PDGFR-targeting rationale |

<!-- review:begin au-lt-20261225-nilotinib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Nilotinib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01254188](https://clinicaltrials.gov/study/NCT01254188) | Safety and Efficacy of Nilotinib in Newly Diagnosed Chronic Myeloid Leukemia Patients | Phase 3 | Completed | 421 | Novartis Investigative Site | 2011-04 – 2014-11 |
| [NCT04971226](https://clinicaltrials.gov/study/NCT04971226) | A Study of Oral Asciminib Versus Other TKIs in Adult Patients With Newly Diagnosed Ph+ CML-CP | Phase 3 | Active Not Recruiting | 405 | Novartis Investigative Site | 2021-10-06 – 2031-01-18 |
| [NCT00471328](https://clinicaltrials.gov/study/NCT00471328) | Efficacy and Safety of Nilotinib (AMN107) Compared With Current Treatment Options in Patients With GIST Who Have Failed Both Imatinib and Sunitinib | Phase 3 | Completed | 248 | Novartis Investigative Site | 2007-03 – 2011-06 |
| [NCT00760877](https://clinicaltrials.gov/study/NCT00760877) | Nilotinib Versus Standard Imatinib (400/600 mg Every Day (QD)) Comparing the Kinetics of Complete Molecular Response for Chronic Myelogenous Leukemia… | Phase 3 | Completed | 207 | Novartis Investigative Site | 2009-06 – 2015-07 |
| [NCT02108951](https://clinicaltrials.gov/study/NCT02108951) | Study to Assess Efficacy and Safety of Nilotinib 300mg Twice Daily in Patients With Philadelphia Positive Chronic Myeloid Leukaemia (CML) in Chronic P… | Phase 3 | Terminated | 20 | Novartis Investigative Site | 2014-07-07 – 2016-08-10 |
| [NCT00519090](https://clinicaltrials.gov/study/NCT00519090) | Nilotinib vs Imatinib in Adult Patients With Philadelphia (Ph+) Chronic Myelogenous Leukemia in Chronic Phase (CML-CP) | Phase 3 | Terminated | 6 | Novartis Investigative Site | 2007-10 – 2008-10 |
| [NCT00109707](https://clinicaltrials.gov/study/NCT00109707) | A Study of Oral AMN107 in Adults With Chronic Myelogenous Leukemia (CML) or Other Hematologic Malignancies | Phase 1/2 | Completed | 507 | Novartis Investigative Site | 2005-04 – 2012-09 |
| [NCT01698905](https://clinicaltrials.gov/study/NCT01698905) | Treatment-free Remission After Achieving Sustained MR4.5 on Nilotinib (ENESTop) | Phase 2 | Completed | 163 | Novartis Investigative Site | 2012-12-20 – 2025-01-29 |
| [NCT02001818](https://clinicaltrials.gov/study/NCT02001818) | Pegylated Interferon Alfa-2b and Nilotinib for Augmentation of Complete Molecular Response in Chronic Myeloid Leukaemia | Phase 2 | Completed | 60 | Royal Adelaide Hospital | 2014-04-11 – 2022-01-07 |
| [NCT01028222](https://clinicaltrials.gov/study/NCT01028222) | A Study of AMNN107 in the Treatment of Metastatic and/or Inoperable Melanoma Harboring a c-Kit Mutation | Phase 2 | Completed | 55 | Novartis Investigative Site | 2010-06 – 2014-12 |
| [NCT02081378](https://clinicaltrials.gov/study/NCT02081378) | A Phase I Study of Oral Asciminib (ABL001) in Patients With CML or Ph+ ALL | Phase 1 | Completed | 326 | Novartis Investigative Site | 2014-04-24 – 2023-03-14 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 11 record(s) found; 11 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-nilotinib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1309X | MSN-NILOTINIB | Nilotinib | Capsule 150 mg (as hydrochloride) | Valid |
| 9171Q | MSN-NILOTINIB | Nilotinib | Capsule 200 mg (as hydrochloride) | Valid |
| 12858R | Tasigna | Nilotinib | Capsule 200 mg (as hydrochloride monohydrate) | Valid |
| 12867F | Tasigna | Nilotinib | Capsule 200 mg (as hydrochloride) | Valid |
| 12868G | MSN-NILOTINIB | Nilotinib | Capsule 150 mg (as hydrochloride) | Valid |
| 12885E | Tasigna | Nilotinib | Capsule 200 mg (as hydrochloride) | Valid |
| 12887G | Tasigna | Nilotinib | Capsule 200 mg (as hydrochloride) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-nilotinib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Nilotinib the data hold 7 PBS item(s): 7 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 200 mg (as hydrochloride) | 4 |
| Form and strength | Capsule 150 mg (as hydrochloride) | 2 |
| Form and strength | Capsule 200 mg (as hydrochloride monohydrate) | 1 |
| Brand listed on the PBS | Tasigna | 4 |
| Brand listed on the PBS | MSN-NILOTINIB | 3 |
| Ingredient(s) | Nilotinib | 7 |

Source: PBS Schedule items as held in the data used for this report; counted over 7 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-nilotinib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (tyrosine kinase inhibitor) |
| Myelosuppression Risk | Medium (neutropenia, thrombocytopenia and anaemia are listed as contraindication-related conditions in the knowledge graph) |
| Emetogenicity Classification | Low |
| Monitoring Items | FBC, liver function, electrolytes (potassium, magnesium, calcium, phosphate), blood glucose, ECG (QT interval) |
| Handling Protection | Please refer to the Product Information (PI) warnings and precautions |

## Safety Considerations

- **Conditions flagged in the knowledge graph (not label text):** hypertension, long QT syndrome and torsades de pointes, liver disease, gallbladder disease, pancreatitis, thrombocytopenia, neutropenia, anaemia, hyperglycaemia and diabetes, hypokalaemia, hypercalcaemia, hypophosphataemia, and hyperbilirubinaemia (including Gilbert syndrome).
- **Drug Interactions:** 100 interactions were identified. Major interactions include:
  - Dexamethasone
  - Clarithromycin
  - Picosulfuric acid
  - Polyethylene glycol (3350 with electrolytes)

  Moderate interactions include acid-suppressing drugs (famotidine, ranitidine, cimetidine, omeprazole, rabeprazole), other corticosteroids (hydrocortisone, betamethasone, budesonide, triamcinolone), pioglitazone, loperamide, bupropion, aprepitant, bisacodyl and saxagliptin.
- **Literature safety signal:** A case report describes pancreatic carcinoma developing after nilotinib therapy for CML. This is a single case and does not establish causation.

Please refer to the TGA-approved Product Information (PI) for authoritative warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The mechanistic rationale (PDGFRB activation in DFSP) is strong, but the evidence consists only of a general review, with no nilotinib-specific trials in DFSP. Clinical support for PDGFR inhibition in DFSP comes from imatinib, so nilotinib's role remains a research question.

**To proceed, the following is needed:**
- Nilotinib-specific clinical data in DFSP (case series or trials), and comparison with imatinib
- Detailed mechanism of action data
- TGA Product Information warnings and contraindications, including the approved indication text for ARTG 12858R
- A cardiac safety plan (QT monitoring and interaction management) for any oncology use outside CML

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Cavhanza (nilotinib) prescribing information, Cycle Pharmaceuticals Ltd](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98b197ea-bca4-427e-8737-97f70a3262bc) |
| 2026-12-25 | PBS listing facts for Australia (counted over 7 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 11 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

