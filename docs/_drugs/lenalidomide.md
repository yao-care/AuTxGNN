---
layout: default
title: Lenalidomide
parent: High Evidence (L1-L2)
nav_order: 418
evidence_level: L2
indication_count: 4
last_modified_at: 2026-11-24
description: "Lenalidomide: predicted new indication Myeloid leukaemia (evidence level L2). Approved use: Plasma cell myeloma, mantle cell lymphoma, B-cell neoplasm…"
monitor_inn: "Lenalidomide"
predicted_indications: ["myeloid leukemia", "refractory cytopenia of childhood", "aregenerative anemia", "severe congenital hypochromic anemia with ringed sideroblasts"]
---

# Lenalidomide
{: .fs-9 }

Evidence Level: **L2** | Predicted Indications: **4** 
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

## Lenalidomide: From Plasma Cell Myeloma to Myeloid Leukaemia
{: .text-alpha }

## One-Sentence Summary

Lenalidomide is an oral immunomodulatory drug, originally used for plasma cell myeloma, mantle cell lymphoma and myelodysplastic syndrome (MDS).
The TxGNN model predicts it may be effective for **myeloid leukaemia**,
with **44 registered clinical trials** and **19 publications** currently linked to this direction. Most of the trials are small, early-phase or single-arm studies.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Plasma cell myeloma, mantle cell lymphoma, B-cell neoplasm, lymphosarcoma, myelodysplastic syndrome (TxGNN knowledge graph; no approved indication text is recorded in the Australian licence data) |
| Predicted New Indication | Myeloid leukaemia |
| TxGNN Prediction Score | 0.9949 |
| Evidence Level | L2 |
| Australia Market Status | Listed on the PBS Schedule (at least 20 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | at least 20 |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for lenalidomide: "Lenalidomide is an analogue of thalidomide with immunomodulatory, antiangiogenic, and antineoplastic properties. Cellular activities of lenalidomide are mediated through its target cereblon, a component of a cullin ring E3 ubiquitin ligase enzyme complex." ([DailyMed: Revlimid (lenalidomide) prescribing information, Celgene Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5fa97bf5-28a2-48f1-8955-f56012d296be), label version 2023-03-24; accessed 2026-11-19.) Based on the mechanistic rationale compiled for this prediction, lenalidomide binds cereblon (CRBN) and redirects the CRL4-CRBN E3 ubiquitin ligase to degrade the transcription factors IKZF1 and IKZF3, as well as CK1alpha. Degradation of CK1alpha underlies its activity in del(5q) MDS. Lenalidomide also activates T cells and natural killer (NK) cells, which may support activity in AML and MDS.

Myeloid leukaemia is closely related to MDS, which is already a listed indication. MDS frequently progresses to acute myeloid leukaemia (AML). Several trials have enrolled MDS and AML patients together, especially those with chromosome 5 abnormalities.

The biological rationale is strong. However, the clinical benefit in AML without del(5q) appears modest and is mostly seen in small single-arm studies.

---

## Clinical Trial Evidence

Forty-four trials are linked to this prediction. The table shows the 10 most relevant, prioritising myeloid leukaemia-specific studies with larger enrolments. Only trials with an assessed relevance grade of A or B, or with a larger enrolment, are selected. No ANZCTR identifiers are included in the data compiled for this report.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00831766](https://clinicaltrials.gov/study/NCT00831766) | Phase 1/2 | Completed | 51 | Sequential idarubicin + cytarabine followed by lenalidomide in higher-risk MDS or untreated AML; largest assessed relevant dataset but early phase |
| [NCT00352001](https://clinicaltrials.gov/study/NCT00352001) | Phase 1/2 | Completed | 37 | Lenalidomide + azacitidine in advanced MDS; no randomised comparator |
| [NCT02126553](https://clinicaltrials.gov/study/NCT02126553) | Phase 2 | Completed | 29 | Lenalidomide maintenance in high-risk AML in remission; single-arm, small |
| [NCT00360672](https://clinicaltrials.gov/study/NCT00360672) | Phase 2 | Completed | 27 | Single-agent lenalidomide in relapsed/refractory AML or high-risk MDS with chromosome 5 abnormalities |
| [NCT01681537](https://clinicaltrials.gov/study/NCT01681537) | Phase 1 | Completed | 36 | Lenalidomide + MEC chemotherapy for AML re-induction; safety and dosing |
| [NCT01578954](https://clinicaltrials.gov/study/NCT01578954) | Phase 1 | Completed | 20 | Dose-finding of lenalidomide re-induction/consolidation and maintenance in adults aged 60 or over with AML |
| [NCT01522976](https://clinicaltrials.gov/study/NCT01522976) | Phase 2 (randomised phase II/III) | Active, not recruiting | 282 | Azacitidine alone vs with lenalidomide vs with vorinostat in higher-risk MDS or CMML; largest trial |
| [NCT01358734](https://clinicaltrials.gov/study/NCT01358734) | Phase 2 | Completed | 88 | Randomised: lenalidomide, azacitidine then lenalidomide, or azacitidine alone in older patients with newly diagnosed AML |
| [NCT01038635](https://clinicaltrials.gov/study/NCT01038635) | Phase 1/2 | Completed | 94 | Azacitidine + lenalidomide in high-risk MDS and AML |
| [NCT04490707](https://clinicaltrials.gov/study/NCT04490707) | Phase 3 | Unknown | 60 | Azacitidine + lenalidomide maintenance guided by MRD in elderly or unfit AML patients; status unverified |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [23316859](https://pubmed.ncbi.nlm.nih.gov/23316859/) | 2013 | Review | Expert Opin Investig Drugs | Lenalidomide as a novel treatment for AML; approved for del(5q) low-risk MDS, with trials in higher-risk MDS and AML |
| [32899586](https://pubmed.ncbi.nlm.nih.gov/32899586/) | 2020 | Review | Cancers | Role of immunomodulatory drugs, including lenalidomide, in AML treatment |
| [39881283](https://pubmed.ncbi.nlm.nih.gov/39881283/) | 2025 | Preclinical | Cell Mol Biol Lett | KDM5C stabilises cereblon and increases AML cell sensitivity to lenalidomide |
| [37288607](https://pubmed.ncbi.nlm.nih.gov/37288607/) | 2023 | Review | Am J Hematol | 2023 update on MDS diagnosis, risk stratification and management |
| [42400116](https://pubmed.ncbi.nlm.nih.gov/42400116/) | 2026 | Review | Am J Hematol | 2026 update on MDS diagnosis, risk stratification and management |
| [37874917](https://pubmed.ncbi.nlm.nih.gov/37874917/) | 2023 | Review | Blood | Clinical decision-making and treatment in MDS |
| [29795386](https://pubmed.ncbi.nlm.nih.gov/29795386/) | 2018 | Review | Blood Cancer J | Current MDS treatment algorithm |
| [41348013](https://pubmed.ncbi.nlm.nih.gov/41348013/) | 2025 | Review | Hematology ASH Educ Program | Updates in low/intermediate-risk MDS |
| [28799436](https://pubmed.ncbi.nlm.nih.gov/28799436/) | 2017 | Review | Expert Rev Hematol | Immunomodulatory approaches, including IMiDs, in myelofibrosis |
| [17488990](https://pubmed.ncbi.nlm.nih.gov/17488990/) | 2007 | Review | J Clin Oncol | AML and MDS in older patients |

No randomised controlled trial publications specific to lenalidomide in myeloid leukaemia were identified. The literature is mainly reviews, many of which cover MDS or are only indirectly relevant.

---

<!-- review:begin au-lt-20261225-lenalidomide-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Lenalidomide as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00689936](https://clinicaltrials.gov/study/NCT00689936) | Study to Determine Efficacy and Safety of Lenalidomide Plus Low-dose Dexamethasone Versus Melphalan, Prednisone, Thalidomide in Patients With Previous… | Phase 3 | Completed | 1623 | Royal Adelaide Hospital · Peter MacCallum Cancer Centre Divsion of Haematology Medical Oncology · Western Hospital and 14 more site(s) | 2008-08-21 – 2016-07-14 |
| [NCT05243797](https://clinicaltrials.gov/study/NCT05243797) | Phase 3 Study of Teclistamab in Combination With Lenalidomide and Teclistamab Alone Versus Lenalidomide Alone in Participants With Newly Diagnosed Mul… | Phase 3 | Active Not Recruiting | 1594 | Flinders Medical Centre · Sunshine Coast Health · Townsville University Hospital and 6 more site(s) | 2022-09-08 – 2032-04 |
| [NCT05552222](https://clinicaltrials.gov/study/NCT05552222) | A Study of Teclistamab in Combination With Daratumumab and Lenalidomide (Tec-DR) and Talquetamab in Combination With Daratumumab and Lenalidomide (Tal… | Phase 3 | Recruiting | 1590 | Royal Prince Alfred Hospital · Barwon Health - University Hospital Geelong · Liverpool Hospital and 4 more site(s) | 2022-10-25 – 2033-10-28 |
| [NCT01208766](https://clinicaltrials.gov/study/NCT01208766) | Study to Compare VMP With HDM Followed by VRD Consolidation and Lenalidomide Maintenance in Patients With Newly Diagnosed Multiple Myeloma | Phase 3 | Completed | 1503 | AU-Brisbane-PAH · AU-Canberra-CANBERRAHOSPITAL · AU-Melbourne-ALFRED and 4 more site(s) | 2011-01 – 2025-01 |
| [NCT05827016](https://clinicaltrials.gov/study/NCT05827016) | A Study to Compare Iberdomide Maintenance Versus Lenalidomide Maintenance Therapy Following Autologous Stem Cell Transplant in Participants With Newly… | Phase 3 | Active Not Recruiting | 1230 | Local Institution - 0088 · Local Institution - 0220 · Local Institution - 0078 and 1 more site(s) | 2023-06-22 – 2036-01-01 |
| [NCT06191744](https://clinicaltrials.gov/study/NCT06191744) | Study of Subcutaneous Epcoritamab in Combination With Intravenous Rituximab and Oral Lenalidomide (R2) to Assess Adverse Events and Change in Disease… | Phase 3 | Active Not Recruiting | 1095 | Royal Prince Alfred Hospital /ID# 259320 · Liverpool Hospital /ID# 259321 · Peter MacCallum Cancer Center /ID# 260431 and 7 more site(s) | 2024-02-05 – 2037-11 |
| [NCT05623020](https://clinicaltrials.gov/study/NCT05623020) | A Study to Learn About the Effects of the Combination of Elranatamab, Daratumumab and Lenalidomide Compared With Daratumumab, Bortezomib, Lenalidomide… | Phase 3 | Recruiting | 1060 | Royal Prince Alfred Hospital · Liverpool Hospital · Calvary Mater Newcastle and 5 more site(s) | 2022-11-10 – 2033-10-03 |
| [NCT00988208](https://clinicaltrials.gov/study/NCT00988208) | Study to Evaluate Safety and Effectiveness of Lenalidomide in Combination With Docetaxel and Prednisone for Patients With Castrate-Resistant Prostate… | Phase 3 | Completed | 1059 | Royal Adelaide Hospital · Royal Melbourne Hospital · Flinders Medical Centre and 10 more site(s) | 2009-11-11 – 2016-11-28 |
| [NCT01650701](https://clinicaltrials.gov/study/NCT01650701) | A Phase 3 Open Label Randomized Study to Compare the Efficacy and Safety of Rituximab Plus Lenalidomide (CC-5013) Versus Rituximab Plus Chemotherapy F… | Phase 3 | Completed | 1030 | Concord Repatriation General Hospital · Nepean Hospital · Wollongong Hospital | 2012-02 – 2024-04-30 |
| [NCT06932562](https://clinicaltrials.gov/study/NCT06932562) | A Study to Learn How Safe and How Well Linvoseltamab Works Compared to Standard Treatment in Adult Patients With Multiple Myeloma Who Are Not Eligible… | Phase 3 | Recruiting | 1000 | Flinders Medical Centre · Box Hill Hospital · Canberra Hospital and 5 more site(s) | 2025-12-23 – 2036-12 |
| [NCT07665450](https://clinicaltrials.gov/study/NCT07665450) | A Study of Ramantamig Plus Daratumumab Versus Daratumumab, Bortezomib, Lenalidomide, and Dexamethasone (DVRd) or Daratumumab, Lenalidomide, and Dexame… | Phase 3 | Recruiting | 1000 | St Vincent s Hospital Sydney · St Vincents Hospital Melbourne · Macquarie University Hospital and 2 more site(s) | 2026-09-09 – 2035-02-02 |
| [NCT07977190](https://clinicaltrials.gov/study/NCT07977190) | A Phase 3 Trial Comparing Ramantamig-D Versus DVRd + HDT + ASCT + DR in Participants With Newly Diagnosed Multiple Myeloma Who Are Transplant Eligible… | Phase 3 | Not Yet Recruiting | 1000 | Royal Adelaide Hospital · Austin Health · Fiona Stanley Hospital and 4 more site(s) | 2026-12-14 – 2037-01-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 79 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-lenalidomide-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11029L | Lenalidomide Dr.Reddy''s | Lenalidomide | Capsule 5 mg | Valid |
| 11036W | Lenalidomide Sandoz | Lenalidomide | Capsule 5 mg | Valid |
| 11041D | Lenalide | Lenalidomide | Capsule 25 mg | Valid |
| 11042E | Lenalide | Lenalidomide | Capsule 15 mg | Valid |
| 11055W | Lenalide | Lenalidomide | Capsule 25 mg | Valid |
| 11062F | Lenalide | Lenalidomide | Capsule 15 mg | Valid |
| 11063G | Lenalidomide Sandoz | Lenalidomide | Capsule 10 mg | Valid |
| 11064H | Lenalidomide Sandoz | Lenalidomide | Capsule 10 mg | Valid |
| 11964Q | Revlimid | Lenalidomide | Capsule 15 mg | Valid |
| 11965R | Revlimid | Lenalidomide | Capsule 15 mg | Valid |
| 11966T | Revlimid | Lenalidomide | Capsule 5 mg | Valid |
| 11967W | Revlimid | Lenalidomide | Capsule 5 mg | Valid |
| 11968X | Revlimid | Lenalidomide | Capsule 10 mg | Valid |
| 11969Y | Revlimid | Lenalidomide | Capsule 10 mg | Valid |
| 12004T | Revlimid | Lenalidomide | Capsule 10 mg | Valid |
| 12011E | Lenalide | Lenalidomide | Capsule 15 mg | Valid |
| 12012F | Revlimid | Lenalidomide | Capsule 15 mg | Valid |
| 12018M | Revlimid | Lenalidomide | Capsule 25 mg | Valid |
| 12019N | Revlimid | Lenalidomide | Capsule 25 mg | Valid |
| 12020P | Lenalide | Lenalidomide | Capsule 15 mg | Valid |

The table shows 20 of 98 PBS items for this ingredient in these data (items on the current PBS Schedule first).

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-lenalidomide-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Lenalidomide the data hold 20 PBS item(s): 20 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 15 mg | 7 |
| Form and strength | Capsule 10 mg | 5 |
| Form and strength | Capsule 5 mg | 4 |
| Form and strength | Capsule 25 mg | 4 |
| Brand listed on the PBS | Revlimid | 10 |
| Brand listed on the PBS | Lenalide | 6 |
| Brand listed on the PBS | Lenalidomide Sandoz | 3 |
| Brand listed on the PBS | Lenalidomide Dr.Reddy''s | 1 |
| Ingredient(s) | Lenalidomide | 20 |

Source: PBS Schedule items as held in the data used for this report; counted over 20 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-lenalidomide-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Immunomodulatory agent (thalidomide analogue) used in antineoplastic therapy; not a conventional cytotoxic |
| Myelosuppression Risk | Significant. Thrombocytopenia, neutropenia and agranulocytosis appear among the contraindication-related conditions recorded for this drug |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Full blood count (with differential and platelets), renal function, and thromboembolism surveillance |
| Handling Protection | Please refer to the Product Information (PI) warnings and precautions. Pregnancy exposure must be strictly avoided because lenalidomide is a thalidomide analogue |

---

## Safety Considerations

Label-based warnings and contraindications are not available in the data compiled for this report.

- **Disease-level contraindication signals (knowledge graph, not label text):** thrombocytopenia, neutropenia, agranulocytosis, pulmonary embolism, impaired renal function, cancer and embryoma.
- **Drug Interactions:** 100 interactions were identified. Major interactions are listed with **rosuvastatin** and **simvastatin**. Moderate interactions are listed with **eliglustat** and **naltrexone**. Many others have an unclassified severity, including metformin, morphine, prednisone, omeprazole and pantoprazole.
- **Secondary malignancy signal:** the linked literature reports lenalidomide-associated secondary B-cell acute lymphoblastic leukaemia and therapy-related myeloid neoplasms. This is relevant when considering use in haematological malignancy.

Please refer to the TGA-approved Product Information (PI) for full safety information.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
- Many phase 1 and 2 trials, including some randomised studies, examine lenalidomide in AML and MDS, and the biological rationale is strong. However, the studies are mostly small, single-arm and early-phase. Clinical benefit is modest outside del(5q) disease, and no completed phase 3 evidence is identified, so the evidence level is L2.

**To proceed, the following is needed:**
- TGA Product Information, including warnings, contraindications and approved indications for ARTG 11029L
- Mechanism of action data from DrugBank
- Review of randomised results (for example NCT01358734 and NCT01522976) and a restriction to settings with cytogenetic selection, such as del(5q)
- A monitoring plan covering myelosuppression, thromboembolism, renal function, secondary malignancy risk and pregnancy prevention
- Review of the interaction profile with statins and other co-medications

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data for the original indications is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Revlimid (lenalidomide) prescribing information, Celgene Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5fa97bf5-28a2-48f1-8955-f56012d296be) |
| 2026-12-25 | PBS listing facts for Australia (counted over 20 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

