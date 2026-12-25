---
layout: default
title: Venetoclax
parent: Model Prediction Only (L5)
nav_order: 774
evidence_level: L5
indication_count: 6
last_modified_at: 2026-12-07
monitor_inn: "Venetoclax"
predicted_indications: ["Hodgkins lymphoma", "chronic myelogenous leukemia, BCR-ABL1 positive", "Ewing sarcoma", "follicular lymphoma", "metastatic neoplasm", "malignant spiradenoma"]
description: "Venetoclax: predicted new indication Hodgkins lymphoma (evidence level L5). In Australia: 17 PBS items (15 currently listed)"
---

# Venetoclax
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Venetoclax: Hodgkins lymphoma
{: .text-alpha }

## One-Sentence Summary

The TxGNN model predicts it may be effective for **myeloid leukaemia** (the most evidence-supported prediction in the data compiled for this report), with **37 clinical trials** and **20 publications** linked to this prediction.
Venetoclax-azacitidine in AML is already a labelled use elsewhere, so this is better described as an extension or confirmation than as novel repurposing.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hodgkins lymphoma |
| TxGNN Prediction Score | 0.9951 |
| Evidence Level | L5 (rank 1 prediction); L1 for myeloid leukaemia |
| Australia Market Status | Listed on the PBS Schedule (15 of 17 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 17 (valid: 15) |
| Recommended Decision | Hold for the rank 1 prediction; Proceed with Guardrails for myeloid leukaemia |

**Note on the rank 1 prediction:** it has no linked trials and no relevant literature. It is a molecular subtype of CLL/SLL, which is already an approved venetoclax indication, so it is not true repurposing. Because it is rank 1 it is shown in the overview, but the detailed evidence below focuses on myeloid leukaemia, the best-supported prediction in the data.

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for venetoclax: "Venetoclax is a selective and orally bioavailable small-molecule inhibitor of BCL-2, an anti-apoptotic protein. Overexpression of BCL-2 has been demonstrated in CLL and AML cells where it mediates tumor cell survival and has been associated with resistance to chemotherapeutics." ([DailyMed: Venclexta (venetoclax) prescribing information, AbbVie Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b118a40d-6b56-cee3-10f6-ded821a97018), label version 2026-05-20; accessed 2026-11-19.) Venetoclax is, however, a selective BCL-2 inhibitor, and this is supported by the linked literature. It restores apoptosis in malignant cells that depend on BCL-2 for survival.

AML cells and leukaemic stem cells depend on BCL-2 and on mitochondrial apoptotic priming. Venetoclax combined with a hypomethylating agent (azacitidine or decitabine) is an established regimen for older or unfit patients with newly diagnosed AML. This is supported by a large body of Phase 1b to Phase 3 work and by review articles. Acute lymphoblastic leukaemia and AML are both blood cancers with BCL-2 dependence, so the mechanism plausibly carries across.

Other predictions share the BCL-2 rationale, with varying support:
- **Chronic myelogenous leukaemia, BCR-ABL1 positive (rank 5):** Phase 2 work combining venetoclax with BCR-ABL inhibitors, strongest in advanced-phase disease.
- **Follicular lymphoma (rank 7):** a strong rationale because of t(14;18) and BCL-2 overexpression, with several Phase 2 trials.
- **Hodgkin lymphoma (rank 3):** indirect evidence only. Most linked trials are in B-cell non-Hodgkin lymphoma, and classical Hodgkin lymphoma shows limited BCL-2 dependence.
- **Ewing sarcoma, metastatic neoplasm, malignant spiradenoma:** preclinical or very weak evidence. "Metastatic neoplasm" is a non-specific category that should be split into specific tumour types.

---

## Clinical Trial Evidence

Selected trials linked to the myeloid leukaemia prediction (the full set includes 37 registered trials):

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT06852222](https://clinicaltrials.gov/study/NCT06852222) | Phase 3 | Recruiting | 600 | Bleximenib vs placebo added to venetoclax + azacitidine in newly diagnosed AML with KMT2A or NPM1 alterations. Venetoclax is in the backbone, so this tests the added agent. |
| [NCT05177731](https://clinicaltrials.gov/study/NCT05177731) | Phase 3 | Active, not recruiting | 188 | Venetoclax + decitabine vs conventional "7+3" induction in young adults with AML |
| [NCT07132684](https://clinicaltrials.gov/study/NCT07132684) | Phase 3 | Recruiting | 240 | Venetoclax + azacitidine vs daunorubicin/idarubicin + cytarabine induction in fit older AML patients |
| [NCT04708054](https://clinicaltrials.gov/study/NCT04708054) | Phase 2/3 | Recruiting | 324 | Venetoclax added to fractionated busulfan conditioning in high-risk AML/MDS |
| [NCT02250937](https://clinicaltrials.gov/study/NCT02250937) | Phase 2 | Active, not recruiting | 116 | Venetoclax with busulfan, cladribine and fludarabine conditioning before transplant in AML/MDS |
| [NCT03471260](https://clinicaltrials.gov/study/NCT03471260) | Phase 1b/2 | Recruiting | 96 | Ivosidenib + venetoclax ± azacitidine in IDH1-mutated myeloid disease |
| [NCT06696183](https://clinicaltrials.gov/study/NCT06696183) | Phase 2 | Recruiting | 60 | Gilteritinib with venetoclax and azacitidine in newly diagnosed FLT3-mutated AML |
| [NCT06429098](https://clinicaltrials.gov/study/NCT06429098) | Phase 2 | Active, not recruiting | 40 | Venetoclax-based, anthracycline-free regimen in CBFB::MYH11-positive AML |
| [NCT07228273](https://clinicaltrials.gov/study/NCT07228273) | Phase 2 | Recruiting | 102 | Venetoclax with FLAG-IDA vs standard induction in newly diagnosed AML |
| [NCT05144243](https://clinicaltrials.gov/study/NCT05144243) | Phase 4 | Active, not recruiting | 44 | Venetoclax + azacitidine in AML patients ineligible for intensive chemotherapy, in China |

No ANZCTR identifiers were available in the data compiled for this report.

**Important caveat:** the only Phase 3 trial with a venetoclax backbone (NCT06852222) tests an add-on drug rather than venetoclax itself, and it is still recruiting. Evidence level L1 is therefore based on the volume of trials, and the data do not include completed Phase 3 results for venetoclax.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29339097](https://pubmed.ncbi.nlm.nih.gov/29339097/) | 2018 | Phase 1b | Lancet Oncol | Venetoclax with decitabine or azacitidine in elderly patients with untreated AML: safety and preliminary efficacy |
| [35046058](https://pubmed.ncbi.nlm.nih.gov/35046058/) | 2022 | Clinical analysis | Clin Cancer Res | Venetoclax + azacitidine in treatment-naïve AML with IDH1/2 mutations |
| [40913104](https://pubmed.ncbi.nlm.nih.gov/40913104/) | 2025 | Post hoc analysis | Leukemia | VIALE-A and M14-358: venetoclax + azacitidine vs azacitidine alone, stratified by age and AML composite model |
| [41075807](https://pubmed.ncbi.nlm.nih.gov/41075807/) | 2025 | Phase 1b/2 | Lancet Haematol | Enasidenib + venetoclax in IDH2-mutated relapsed/refractory AML or MDS |
| [42035228](https://pubmed.ncbi.nlm.nih.gov/42035228/) | 2026 | Phase 2 | Am J Hematol | Cladribine, low-dose cytarabine and venetoclax alternating with azacitidine + venetoclax in 190 older or unfit AML patients |
| [37925935](https://pubmed.ncbi.nlm.nih.gov/37925935/) | 2023 | Review | Biomed Pharmacother | Venetoclax in adult AML |
| [38866760](https://pubmed.ncbi.nlm.nih.gov/38866760/) | 2024 | Review | Cell Death Dis | Venetoclax therapy and emerging resistance mechanisms in AML |
| [28161120](https://pubmed.ncbi.nlm.nih.gov/28161120/) | 2017 | DDI evaluation | Clin Ther | Venetoclax-posaconazole interaction in AML: dose adjustments |
| [40266036](https://pubmed.ncbi.nlm.nih.gov/40266036/) | 2025 | Clinical study | Pediatr Blood Cancer | Venetoclax alone or with chemotherapy in paediatric and young adult relapsed/refractory AML |
| [31048321](https://pubmed.ncbi.nlm.nih.gov/31048321/) | 2019 | Preclinical | Cancer Discov | Targeting mitochondrial structure sensitises AML to venetoclax |

---

<!-- review:begin au-lt-20261225-venetoclax-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Venetoclax as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT07007312](https://clinicaltrials.gov/study/NCT07007312) | Studies to Assess Ziftomenib in Combination With Ven+Aza or 7+3 in Patients With Untreated NPM1-m or KMT2A-r AML | Phase 3 | Recruiting | 1300 | Canberra Region Cancer Center · Calvary Mater Newcastle · Gold Coast Hospital and Health Service and 5 more site(s) | 2025-09-26 – 2031-11 |
| [NCT03768063](https://clinicaltrials.gov/study/NCT03768063) | A Study in Patients Previously Enrolled in a Genentech and/or F. Hoffmann-La Roche Ltd Sponsored Atezolizumab Study | Phase 3 | Active Not Recruiting | 1000 | St Vincent'S Hospital | 2019-02-28 – 2028-07-05 |
| [NCT03836261](https://clinicaltrials.gov/study/NCT03836261) | Study of Acalabrutinib (ACP-196) in Combination With Venetoclax (ABT-199), With and Without Obinutuzumab (GA101) Versus Chemoimmunotherapy for Previou… | Phase 3 | Active Not Recruiting | 984 | Research Site | 2019-02-25 – 2027-04-30 |
| [NCT05947851](https://clinicaltrials.gov/study/NCT05947851) | A Study of Nemtabrutinib Plus Venetoclax vs Venetoclax + Rituximab (VR) in Second-line (2L) + Relapsed/Refractory (R/R) Chronic Lymphocytic Leukemia/S… | Phase 3 | Recruiting | 735 | Royal Adelaide Hospital ( Site 1104) · Box Hill Hospital ( Site 1106) · Western Health-Sunshine & Footscray Hospitals-Cancer Services-Cancer Research ( Site 1103) | 2023-08-08 – 2035-07-01 |
| [NCT06073821](https://clinicaltrials.gov/study/NCT06073821) | Study of Sonrotoclax (BGB-11417) Plus Zanubrutinib (BGB-3111) Compared With Venetoclax Plus Obinutuzumab in Participants With Chronic Lymphocytic Leuk… | Phase 3 | Active Not Recruiting | 652 | Concord Repatriation General Hospital · Genesiscare North Shore · Pindara Private Hospital and 9 more site(s) | 2023-11-11 – 2032-12 |
| [NCT06943872](https://clinicaltrials.gov/study/NCT06943872) | A Study to Investigate Progression-Free Survival With Sonrotoclax Plus Obinutuzumab Or Sonrotoclax Plus Rituximab Compared With Venetoclax Plus Rituxi… | Phase 3 | Recruiting | 630 | Blacktown Cancer and Haematology Centre · St George Hospital · Northern Nsw Health District and 10 more site(s) | 2025-06-11 – 2031-12 |
| [NCT05057494](https://clinicaltrials.gov/study/NCT05057494) | A Study of Acalabrutinib Plus Venetoclax Versus Venetoclax Plus Obinutuzumab in Previously Untreated Chronic Lymphocytic Leukemia or Small Lymphocytic… | Phase 3 | Active Not Recruiting | 607 | Research Site | 2022-09-12 – 2029-04-10 |
| [NCT04965493](https://clinicaltrials.gov/study/NCT04965493) | A Trial of Pirtobrutinib (LOXO-305) Plus Venetoclax and Rituximab (PVR) Versus Venetoclax and Rituximab (VR) in Previously Treated Chronic Lymphocytic… | Phase 3 | Active Not Recruiting | 600 | Royal Adelaide Hospital · Peninsula Private Hospital · Royal Hobart Hospital and 3 more site(s) | 2021-09-20 – 2027-10 |
| [NCT06852222](https://clinicaltrials.gov/study/NCT06852222) | A Study of Bleximenib, Venetoclax and Azacitidine For Treatment of Participants With Newly Diagnosed Acute Myeloid Leukemia (AML) | Phase 3 | Recruiting | 600 | Flinders Medical Centre · Royal Prince Alfred Hospital · St Vincents Hospital Melbourne and 3 more site(s) | 2025-06-04 – 2029-08-15 |
| [NCT03336333](https://clinicaltrials.gov/study/NCT03336333) | A Study Comparing Zanubrutinib With Bendamustine Plus Rituximab in Participants With Previously Untreated CLL or SLL | Phase 3 | Active Not Recruiting | 590 | Concord Repatriation General Hospital · The Tweed Valley Hospital · Calvary Mater Newcastle and 13 more site(s) | 2017-10-31 – 2027-10-31 |
| [NCT04401748](https://clinicaltrials.gov/study/NCT04401748) | Study Of Venetoclax Tablet With Intravenous or Subcutaneous Azacitidine to Assess Change in Disease Activity In Adult Participants With Newly Diagnose… | Phase 3 | Active Not Recruiting | 531 | Duplicate_Blacktown Hospital /ID# 234079 · St George Hospital /ID# 221810 · Port Macquarie Base Hospital /ID# 234078 and 4 more site(s) | 2020-09-10 – 2027-07 |
| [NCT07277231](https://clinicaltrials.gov/study/NCT07277231) | A Study to Investigate Sonrotoclax (BGB-11417) Plus Zanubrutinib (BGB-3111) Compared With Venetoclax Plus Acalabrutinib in Adults With Previously Untr… | Phase 3 | Recruiting | 500 | Blacktown Cancer and Haematology Centre · Concord Repatriation General Hospital · Princess Alexandra Hospital and 4 more site(s) | 2026-01-22 – 2031-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 88 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-venetoclax-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11630D | Venclexta | Venetoclax | Pack containing 14 tablets venetoclax 10 mg and 7 tablets venetoclax 50 mg and 7 tablets venetoclax 100 mg and 14 table… | Valid |
| 11639N | Venclexta | Venetoclax | Tablet 100 mg | Valid |
| 11648C | Venclexta | Venetoclax | Tablet 50 mg | Valid |
| 12188L | Venclexta | Venetoclax | Pack containing 14 tablets venetoclax 10 mg and 7 tablets venetoclax 50 mg and 7 tablets venetoclax 100 mg and 14 table… | Valid |
| 12199C | Venclexta | Venetoclax | Tablet 100 mg | Valid |
| 12205J | Venclexta | Venetoclax | Tablet 100 mg | Valid |
| 12773G | Venclexta | Venetoclax | Tablet 50 mg | Valid |
| 12803W | Venclexta | Venetoclax | Tablet 100 mg | Valid |
| 12999E | Venclexta | Venetoclax | Tablet 10 mg | Valid |
| 14584N | Venclexta | Venetoclax | Pack containing 14 tablets venetoclax 10 mg and 7 tablets venetoclax 50 mg and 7 tablets venetoclax 100 mg and 14 table… | Valid |
| 14585P | Venclexta | Venetoclax | Tablet 100 mg | Valid |
| 14595E | Venclexta | Venetoclax | Tablet 100 mg | Valid |
| 15357G | Venclexta | Venetoclax | Tablet 100 mg | Valid |
| 15358H | Venclexta | Venetoclax | Tablet 100 mg | Valid |
| 15361L | Venclexta | Venetoclax | Pack containing 14 tablets venetoclax 10 mg and 7 tablets venetoclax 50 mg and 7 tablets venetoclax 100 mg and 14 table… | Valid |
| 14581K | Venclexta | Venetoclax | Tablet 100 mg | No longer listed on the PBS Schedule |
| 14599J | Venclexta | Venetoclax | Pack containing 14 tablets venetoclax 10 mg and 7 tablets venetoclax 50 mg and 7 tablets venetoclax 100 mg and 14 table… | No longer listed on the PBS Schedule |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-venetoclax-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Venetoclax the data hold 17 PBS item(s): 15 currently listed and 2 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 100 mg | 8 |
| Form and strength | Pack containing 14 tablets venetoclax 10 mg and 7 tablets venetoclax 50 mg and 7 tablets venetoclax 100 mg and 14 tablets venetoclax 100 mg | 4 |
| Form and strength | Tablet 50 mg | 2 |
| Form and strength | Tablet 10 mg | 1 |
| Brand listed on the PBS | Venclexta | 15 |
| Ingredient(s) | Venetoclax | 15 |

Source: PBS Schedule items as held in the data used for this report; counted over 15 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-venetoclax-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (BCL-2 inhibitor, BH3-mimetic) |
| Myelosuppression Risk | Medium to high. Myelosuppression and tumour lysis syndrome are the most commonly encountered toxicities (PMID 35659041), and rise further in combination with hypomethylating agents or chemotherapy. |
| Emetogenicity Classification | Please refer to the Product Information (PI) |
| Monitoring Items | FBC with differential, electrolytes, uric acid, renal and liver function, particularly during dose ramp-up for tumour lysis syndrome risk |
| Handling Protection | Please refer to the Product Information (PI) warnings and precautions |

---

## Safety Considerations

- **Drug Interactions:** 100 interactions were identified (20 shown in the data compiled for this report). Major interactions include:
  - aprepitant, dexamethasone, clarithromycin, eliglustat, rolapitant, fidaxomicin, cobicistat, deferiprone and samarium (153Sm) lexidronam.
  - Moderate interactions include alvimopan, loperamide, cimetidine, miconazole, rifaximin, clotrimazole, deferasirox and others.
  - The literature adds that strong CYP3A inhibitors such as posaconazole raise venetoclax exposure and require dose adjustment (PMID 28161120).

Warnings and contraindications from the product label were not available. Please refer to the TGA-approved Product Information (PI) for full safety information.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails (myeloid leukaemia); Hold (rank 1 CLL/SLL subtype)**

**Rationale:**
- Myeloid leukaemia has a strong mechanistic rationale and many Phase 1 to Phase 3 trials plus clinical literature. However, venetoclax-azacitidine in AML is already an established use, and the sole Phase 3 with a venetoclax backbone is still recruiting and tests an add-on agent.
- The rank 1 CLL/SLL subtype has no trials or literature in the data and is a subtype of an already approved indication, so it warrants no action beyond review of the existing label.

**To proceed, the following is needed:**
- TGA Product Information, to confirm the current ARTG approved indications and the safety warnings and contraindications (the label data were a blocking gap).
- Mechanism of action data from DrugBank.
- A guardrail plan covering CYP3A inhibitor interactions, myelosuppression and tumour lysis syndrome monitoring.
- Review of PBS listing and reimbursement criteria for AML.
- Subtype-specific data before considering the t(8;21) AML prediction.
- For Hodgkin lymphoma, Ewing sarcoma and metastatic neoplasm: no action until specific clinical evidence emerges. Metastatic neoplasm should be split into specific tumour types.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data for venetoclax are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Venclexta (venetoclax) prescribing information, AbbVie Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b118a40d-6b56-cee3-10f6-ded821a97018) |
| 2026-12-25 | PBS listing facts for Australia (counted over 15 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

