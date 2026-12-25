---
layout: default
title: Enfortumab Vedotin
parent: Model Prediction Only (L5)
nav_order: 251
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Enfortumab Vedotin: predicted new indication Leprosy (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Enfortumab vedotin"
predicted_indications: ["leprosy", "multiple endocrine neoplasia", "cytomegalovirus infection", "candidiasis", "cerebral infarction", "HIV infectious disease", "homozygous familial hypercholesterolemia", "malignant catarrh", "infectious bovine rhinotracheitis"]
---

# Enfortumab Vedotin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Enfortumab Vedotin: From Its Registered Use to Leprosy (Top TxGNN Prediction)
{: .text-alpha }

## One-Sentence Summary

Enfortumab vedotin (Padcev) is a Nectin-4-directed antibody-drug conjugate (ADC) with an MMAE cytotoxic payload, and it is registered in Australia as a single-ingredient intravenous product. The TxGNN model's top-ranked prediction is **leprosy**, but there are **0 clinical trials** and **0 publications** supporting it. The prediction is model-derived only and has no plausible mechanistic basis. Of the ten predictions reviewed, only **HER2-positive breast carcinoma** (rank 10) has any supporting evidence (one Phase 2 multicohort trial and class-level literature), and it is discussed below as the most credible research question.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (the ARTG entry has no indication text) |
| Predicted New Indication | Leprosy (rank 1); most evidence-supported alternative: HER2-positive breast carcinoma (rank 10) |
| TxGNN Prediction Score | 0.9953 (leprosy) |
| Evidence Level | L5 (leprosy); L3 (HER2-positive breast carcinoma) |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold (leprosy); the HER2-positive breast carcinoma question is a research question only |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for enfortumab vedotin: "Enfortumab vedotin-ejfv is an ADC. The antibody is a human IgG1 kappa directed against Nectin-4, an adhesion protein located on the surface of cells. The small molecule, MMAE, is a microtubule-disrupting agent, attached to the antibody via a protease-cleavable linker." ([DailyMed: Padcev Ejfv (enfortumab vedotin) prescribing information, SEAGEN INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b5631d3e-4604-4363-8f20-11dfc5a4a8ed), label version 2026-08-04; accessed 2026-11-19.) Based on known information, enfortumab vedotin is an antibody-drug conjugate that targets Nectin-4, a cell-surface protein, and delivers the cytotoxic payload MMAE to cells expressing it. The literature compiled here describes its use in metastatic urothelial carcinoma, including in combination with pembrolizumab.

**Leprosy (rank 1):** No reasonable mechanistic link was identified. Leprosy is a bacterial infection, and a cytotoxic ADC directed at a tumour antigen is not a plausible treatment. The high score (0.9953) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Several other top-ranked predictions, such as cerebral infarction, homozygous familial hypercholesterolemia, HIV infection, and two veterinary herpesvirus diseases (malignant catarrhal fever and infectious bovine rhinotracheitis), show the same lack of plausibility. The two veterinary diseases share an identical score, which suggests an ontology-mapping artefact.

**Infection-related predictions with literature (CMV and candidiasis):** The only publications attached to these are a case report of severe ulcerative oesophagitis after enfortumab vedotin plus pembrolizumab, and a pharmacovigilance (FAERS) study of ADC risk signals in bladder cancer. Both describe adverse events, not therapeutic benefit. They are safety signals, not efficacy evidence.

**HER2-positive breast carcinoma (rank 10):** This is the only prediction with a plausible rationale. Nectin-4 is expressed in a subset of breast cancers, notably triple-negative and some HER2-positive tumours, which provides a possible target for MMAE delivery. However, efficacy in HER2-positive disease has not been confirmed.

---

## Clinical Trial Evidence

**Leprosy:** Currently no related clinical trials registered.

**HER2-positive breast carcinoma** (the only prediction with a registered trial):

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04225117](https://clinicaltrials.gov/study/NCT04225117) (EV-202) | Phase 2 | Active, not recruiting | 329 | Open-label, multicohort study of enfortumab vedotin in locally advanced or metastatic solid tumours; primary endpoint is objective response rate (RECIST v1.1). Breast cancer is among the cohorts, but results were not available and the study is not specific to HER2-positive disease. |

No ANZCTR identifiers were available in the data compiled for this report.

---

## Literature Evidence

**Leprosy:** Currently no related literature available.

**HER2-positive breast carcinoma** (class-level and indirect evidence only; none directly tests enfortumab vedotin in this disease):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42480966](https://pubmed.ncbi.nlm.nih.gov/42480966/) | 2026 | Review | Cancer Letters | ADCs against multidrug-resistant cancers: biomarker-guided patient selection, payload engineering, linker chemistry and bystander effects. |
| [41654096](https://pubmed.ncbi.nlm.nih.gov/41654096/) | 2026 | Review | Crit Rev Oncol Hematol | Narrative synthesis of real-world evidence for 10 recently approved oncology drugs. |
| [41384708](https://pubmed.ncbi.nlm.nih.gov/41384708/) | 2026 | Review | Histopathology | Molecular pathology of bladder cancer. |
| [32315240](https://pubmed.ncbi.nlm.nih.gov/32315240/) | 2020 | Review | ASCO Educational Book | Overview of ADCs, including novel targets and payloads. |
| [40614854](https://pubmed.ncbi.nlm.nih.gov/40614854/) | 2025 | Preclinical | Cancer Letters | Persister polyploid giant cancer cells mediate resistance to HER2-directed ADCs; only indirectly relevant. |

**Safety-related publications attached to other predictions:**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42647281](https://pubmed.ncbi.nlm.nih.gov/42647281/) | 2026 | Case report | Reports (MDPI) | Severe diffuse ulcerative oesophagitis in a 72-year-old man with metastatic urothelial carcinoma treated with enfortumab vedotin plus pembrolizumab. |
| [41341429](https://pubmed.ncbi.nlm.nih.gov/41341429/) | 2025 | Pharmacovigilance (FAERS) | Clinical Epidemiology | Real-world risk signals of ADCs in bladder cancer. |

---

<!-- review:begin au-lt-20261225-enfortumab_vedotin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Enfortumab Vedotin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT07720284](https://clinicaltrials.gov/study/NCT07720284) | An Open-label Study to Investigate the Efficacy and Safety of Dato-DXd + Rilvegostomig vs SoC in Adult Participants With High-risk MIUC | Phase 3 | Recruiting | 915 | Research Site | 2026-07-16 – 2032-11-23 |
| [NCT04223856](https://clinicaltrials.gov/study/NCT04223856) | Enfortumab Vedotin and Pembrolizumab vs. Chemotherapy Alone in Untreated Locally Advanced or Metastatic Urothelial Cancer | Phase 3 | Active Not Recruiting | 886 | Site AU61003 · Site AUS61001 · Site AUS61004 and 3 more site(s) | 2020-03-30 – 2028-03-01 |
| [NCT04700124](https://clinicaltrials.gov/study/NCT04700124) | Perioperative Enfortumab Vedotin (EV) Plus Pembrolizumab (MK-3475) Versus Neoadjuvant Chemotherapy for Cisplatin-Eligible Muscle Invasive Bladder Canc… | Phase 3 | Active Not Recruiting | 808 | Macquarie University-MQ Health Clinical Trials Unit ( Site 1259) · Mater Hospital Brisbane ( Site 1257) · Lyell McEwin Hospital ( Site 1252) and 1 more site(s) | 2021-04-21 – 2028-05-18 |
| [NCT03474107](https://clinicaltrials.gov/study/NCT03474107) | A Study to Evaluate Enfortumab Vedotin Versus (vs) Chemotherapy in Subjects With Previously Treated Locally Advanced or Metastatic Urothelial Cancer (… | Phase 3 | Completed | 608 | Site AU61006 · Site AU61001 · Site AU61004 and 1 more site(s) | 2018-06-27 – 2025-11-27 |
| [NCT03924895](https://clinicaltrials.gov/study/NCT03924895) | Perioperative Pembrolizumab (MK-3475) Plus Cystectomy or Perioperative Pembrolizumab Plus Enfortumab Vedotin Plus Cystectomy Versus Cystectomy Alone i… | Phase 3 | Active Not Recruiting | 595 | Western Sydney Local Health District ( Site 1259) · Macquarie University ( Site 1251) · Cairns Base Hospital ( Site 1257) and 3 more site(s) | 2019-07-24 – 2027-12-15 |
| [NCT07475806](https://clinicaltrials.gov/study/NCT07475806) | A Study to Find Out if Enfortumab Vedotin Given With Pembrolizumab Helps People With Muscle-invasive Bladder Cancer Keep Their Bladder | Phase 2 | Recruiting | 240 | Site AU61004 · Site AU61005 · Site AU61007 and 4 more site(s) | 2026-03-12 – 2031-04-30 |
| [NCT06305767](https://clinicaltrials.gov/study/NCT06305767) | A Clinical Study of Intismeran Autogene (V940) Treatment and Pembrolizumab in People With Bladder Cancer (V940-005/INTerpath-005) | Phase 1/2 | Active Not Recruiting | 230 | Macquarie University-MQ Health Clinical Trials Unit ( Site 1803) · Westmead Hospital ( Site 1802) · Mater Misericordiae Limited ( Site 1808) and 1 more site(s) | 2024-03-28 – 2031-10-20 |
| [NCT07421700](https://clinicaltrials.gov/study/NCT07421700) | Symbiotic-GU-06: A Study to Learn About PF-08634404 Alone or In Combination With Enfortumab Vedotin in Urothelial Cancer | Phase 1/2 | Recruiting | 132 | Macquarie University · Icon Cancer Centre Wesley · Monash Health | 2026-03-11 – 2028-09-25 |
| [NCT05614739](https://clinicaltrials.gov/study/NCT05614739) | FORAGER-1: A Study of Vepugratinib (LY3866288; LOXO-435) in Participants With Cancer With a Change in a Gene Called FGFR3 | Phase 1 | Recruiting | 677 | St Vincent's Hospital · Calvary Mater Newcastle · GenesisCare North Shore and 1 more site(s) | 2023-01-12 – 2027-06 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 9 record(s) found; 9 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-enfortumab_vedotin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 13634N | Padcev | Enfortumab vedotin | Powder for I.V. infusion 20 mg | Valid |
| 13648H | Padcev | Enfortumab vedotin | Powder for I.V. infusion 20 mg | Valid |
| 15513L | Padcev | Enfortumab vedotin | Powder for I.V. infusion 20 mg | Valid |
| 15522Y | Padcev | Enfortumab vedotin | Powder for I.V. infusion 20 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-enfortumab_vedotin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Enfortumab Vedotin the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Powder for I.V. infusion 20 mg | 4 |
| Brand listed on the PBS | Padcev | 4 |
| Ingredient(s) | Enfortumab vedotin | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-enfortumab_vedotin-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (antibody-drug conjugate with a cytotoxic MMAE payload) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Please refer to the PI; haematological parameters (FBC) and liver and renal function are generally relevant for cytotoxic payloads |
| Handling Protection | Contains a cytotoxic payload; follow local cytotoxic drug handling requirements and the PI |

---

## Safety Considerations

Label-based warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for safety information.

**Drug Interactions:** The interaction screen returned 100 interacting drugs in total (20 shown in the data compiled for this report). Most are rated Moderate, and the list is dominated by antidiabetic agents.
- **Major:** Clarithromycin
- **Moderate (examples):** Aprepitant; antidiabetic agents including metformin, pioglitazone, acarbose, glimepiride, glipizide, glyburide, chlorpropamide, acetohexamide, and the DPP-4 inhibitors (alogliptin, linagliptin, saxagliptin), SGLT2 inhibitors (canagliflozin, dapagliflozin, empagliflozin, ertugliflozin) and GLP-1 agonists (albiglutide, dulaglutide, exenatide)

**Safety signals from the literature:** Severe ulcerative oesophagitis has been reported with enfortumab vedotin plus pembrolizumab (single case report), and a FAERS study has characterised real-world ADC risk signals in bladder cancer.

---

## Conclusion and Next Steps

**Decision: Hold** (for leprosy and the other computational predictions). HER2-positive breast carcinoma may be considered a research question only.

**Rationale:**
- The top-ranked prediction, leprosy, has no clinical, literature or mechanistic support, and a cytotoxic oncology ADC is not a plausible treatment for a bacterial infection. All ten predictions sit at evidence level L5 except HER2-positive breast carcinoma (L3), which rests on one Phase 2 multicohort trial without available results and on indirect, class-level literature.

**To proceed, the following is needed:**
- Retrieve the TGA-approved Product Information, including approved indications, warnings and contraindications (a blocking gap for safety screening)
- Obtain detailed mechanism of action data
- Obtain results from EV-202 (NCT04225117), particularly the breast cancer cohort, and Nectin-4 expression data in HER2-positive breast cancer
- Check whether any cohort-level data separate HER2-positive from triple-negative disease
- Review the clinical significance of the interaction signals (especially clarithromycin) against the PI

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Padcev Ejfv (enfortumab vedotin) prescribing information, SEAGEN INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b5631d3e-4604-4363-8f20-11dfc5a4a8ed) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 9 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

