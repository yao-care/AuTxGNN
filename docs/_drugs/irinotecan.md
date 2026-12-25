---
layout: default
title: Irinotecan
parent: Model Prediction Only (L5)
nav_order: 390
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "Irinotecan"
predicted_indications: ["female breast carcinoma"]
description: "Irinotecan: predicted new indication Female breast carcinoma (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Irinotecan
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

## Irinotecan: Female breast carcinoma
{: .text-alpha }

## One-Sentence Summary

Irinotecan is a topoisomerase I inhibitor, originally used for metastatic colon cancer and pancreatic adenocarcinoma.
The TxGNN model predicts it may be effective for **female breast carcinoma**, but the supporting evidence is mostly early-phase or indirect:
**9 clinical trials** (only one directly tests irinotecan in breast cancer, a Phase 1 study with 12 patients) and **20 publications** were compiled.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Female breast carcinoma |
| TxGNN Prediction Score | 0.9908 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for irinotecan: "Irinotecan is a derivative of camptothecin. Camptothecins interact specifically with the enzyme topoisomerase I, which relieves torsional strain in DNA by inducing reversible single-strand breaks. Irinotecan and its active metabolite SN-38 bind to the topoisomerase I-DNA complex and prevent religation of these single-strand breaks." ([DailyMed: Camptosar (irinotecan hydrochloride) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e518dfc6-7e93-4fee-a66c-51e1ab71c056), label version 2026-05-12; accessed 2026-11-19.) Based on known pharmacology, irinotecan is a topoisomerase I inhibitor. Its active metabolite, SN-38, causes DNA damage in rapidly dividing tumour cells.

Breast carcinoma has an indirect link to this mechanism. Sacituzumab govitecan, a Trop-2-directed antibody-drug conjugate that carries SN-38, is clinically validated in breast cancer, including HR+/HER2- metastatic disease. This shows topoisomerase I inhibition is a pharmacologically valid approach in breast cancer. It is not direct evidence for irinotecan itself.

Direct evidence for irinotecan is limited. One older review described irinotecan and mitomycin as having only marginal activity in advanced breast cancer, although preclinical work suggested synergy. A recent Phase 2 study (PHENOMENAL, 2026) of liposomal irinotecan in HER2-negative breast cancer with brain metastases is the most relevant newer signal. Its abstract in the compiled data did not include results, and liposomal irinotecan is a different formulation from the product registered in Australia.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00083148](https://clinicaltrials.gov/study/NCT00083148) | Phase 1 | Completed | 12 | Irinotecan followed by capecitabine in advanced breast carcinoma. Directly relevant but small and early phase |
| [NCT00031681](https://clinicaltrials.gov/study/NCT00031681) | Phase 1 | Completed | 41 | UCN-01 plus irinotecan in resistant solid tumours, with a triple-negative breast cancer part |
| [NCT00004095](https://clinicaltrials.gov/study/NCT00004095) | Phase 1 | Completed | 38 | Irinotecan plus gemcitabine in unresectable or metastatic solid tumours. Not breast-specific |
| [NCT05453825](https://clinicaltrials.gov/study/NCT05453825) | Phase 2 | Unknown | 180 | Navicixizumab alone or with paclitaxel or irinotecan in advanced solid tumours, including a triple-negative breast cancer cohort |
| [NCT03678883](https://clinicaltrials.gov/study/NCT03678883) | Phase 1/2 | Active, not recruiting | 350 | GSK-3β inhibitor 9-ING-41 alone or with chemotherapy. Irinotecan is a possible partner |
| [NCT02419495](https://clinicaltrials.gov/study/NCT02419495) | Phase 1 | Terminated | 221 | Selinexor with several standard chemotherapies, irinotecan among them |
| [NCT06840886](https://clinicaltrials.gov/study/NCT06840886) | Phase 1 | Recruiting | 426 | PHST001 in advanced solid tumours. Irinotecan involvement is unclear |
| [NCT06769425](https://clinicaltrials.gov/study/NCT06769425) | Phase 1 | Recruiting | 157 | PARP1 inhibitor HS-10502 combinations. Irinotecan relevance is indirect |
| [NCT05238831](https://clinicaltrials.gov/study/NCT05238831) | Early Phase 1 | Withdrawn | 0 | Precision-medicine adaptive study. No participants enrolled, so no usable evidence |

No ANZCTR trials were identified in the data compiled for this report.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [41371050](https://pubmed.ncbi.nlm.nih.gov/41371050/) | 2026 | Phase 2 study | Eur J Cancer | PHENOMENAL: liposomal irinotecan in HER2-negative breast cancer with brain metastases. Liposomal irinotecan is reported to cross the blood-brain barrier |
| [32223649](https://pubmed.ncbi.nlm.nih.gov/32223649/) | 2020 | Phase III protocol | Future Oncol | TROPiCS-02: sacituzumab govitecan (SN-38 conjugate) in HR+/HER2- metastatic breast cancer |
| [25944802](https://pubmed.ncbi.nlm.nih.gov/25944802/) | 2015 | Phase 1/2 | Clin Cancer Res | First-in-human trial of sacituzumab govitecan in diverse metastatic solid tumours |
| [12800602](https://pubmed.ncbi.nlm.nih.gov/12800602/) | 2003 | Review | Oncology (Williston Park) | Rationale for mitomycin and irinotecan in advanced breast cancer. Both have marginal single-agent activity, with preclinical synergy |
| [9726101](https://pubmed.ncbi.nlm.nih.gov/9726101/) | 1998 | Review | Oncology (Williston Park) | Irinotecan activity across lymphoma, leukaemia and breast, pancreatic, ovarian and lung cancers |
| [28558150](https://pubmed.ncbi.nlm.nih.gov/28558150/) | 2017 | Safety/PK report | Cancer | Safety and pharmacokinetics of sacituzumab govitecan in advanced epithelial cancers |
| [26101915](https://pubmed.ncbi.nlm.nih.gov/26101915/) | 2015 | Preclinical | Oncotarget | Trop-2 as a target for the SN-38 antibody-drug conjugate |
| [19059062](https://pubmed.ncbi.nlm.nih.gov/19059062/) | 2008 | Review | Clin Lab Med | Pharmacogenomics of tamoxifen and irinotecan, including UGT1A1-linked irinotecan toxicity |
| [40749148](https://pubmed.ncbi.nlm.nih.gov/40749148/) | 2025 | Early-phase trial | J Clin Oncol | Dendrimer-nanoparticle SN38 in advanced solid tumours |
| [40818326](https://pubmed.ncbi.nlm.nih.gov/40818326/) | 2026 | Preclinical | Biomaterials | Copper-irinotecan nanodrug-bacteria hybrid in breast cancer models |

Much of this literature concerns SN-38 conjugates or novel formulations, not irinotecan itself.

---

<!-- review:begin au-lt-20261225-irinotecan-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Irinotecan as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT05203172](https://clinicaltrials.gov/study/NCT05203172) | The FLOTILLA Study: Providing Continued Access to The Study Medicines Encorafenib and Binimetinib for Participants in Prior Clinical Trials | Phase 4 | Recruiting | 210 | Peter MacCallum Cancer Centre | 2022-07-05 – 2032-06-30 |
| [NCT01588990](https://clinicaltrials.gov/study/NCT01588990) | A Translational Study of Bevacizumab in Participants With Metastatic Colorectal Cancer | Phase 4 | Completed | 128 | Canberra Hospital · Macarthur Cancer Therapy Centre · Chris O'Brien Lifehouse and 14 more site(s) | 2012-06-26 – 2016-09-30 |
| [NCT06401330](https://clinicaltrials.gov/study/NCT06401330) | A Study Using Risk Factors to Determine Treatment for Children With Favorable Histology Wilms Tumors (FHWT) | Phase 3 | Recruiting | 1656 | Queensland Children's Hospital | 2025-04-15 – 2031-02-13 |
| [NCT00063141](https://clinicaltrials.gov/study/NCT00063141) | Study of Irinotecan and Cetuximab Versus Irinotecan as Second-Line Treatment in Patients With Metastatic, EGFR-Positive Colorectal Cancer | Phase 3 | Completed | 1302 | ImClone Investigational Site | 2003-04 – 2007-10 |
| [NCT02753127](https://clinicaltrials.gov/study/NCT02753127) | A Study of Napabucasin (BBI-608) in Combination With FOLFIRI in Adult Patients With Previously Treated Metastatic Colorectal Cancer | Phase 3 | Completed | 1253 | Bankstown-Lidcombe Hospital · St Vincent's Hospital · St Vincent's hospital Melbourne and 12 more site(s) | 2016-06 – 2021-05-12 |
| [NCT00561470](https://clinicaltrials.gov/study/NCT00561470) | Aflibercept Versus Placebo in Combination With Irinotecan and 5-FU in the Treatment of Patients With Metastatic Colorectal Cancer After Failure of an… | Phase 3 | Completed | 1226 | Sanofi-Aventis Investigational Site Number 036004 · Sanofi-Aventis Investigational Site Number 036001 · Sanofi-Aventis Investigational Site Number 036002 and 4 more site(s) | 2007-11 – 2012-06 |
| [NCT00154102](https://clinicaltrials.gov/study/NCT00154102) | Cetuximab Combined With Irinotecan in First-line Therapy for Metastatic Colorectal Cancer (CRYSTAL) | Phase 3 | Completed | 1221 | Research Site | 2004-05 – 2011-03 |
| [NCT01183780](https://clinicaltrials.gov/study/NCT01183780) | A Study in Second Line Metastatic Colorectal Cancer | Phase 3 | Completed | 1072 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2010-12-02 – 2016-06-20 |
| [NCT07490301](https://clinicaltrials.gov/study/NCT07490301) | A Study to Assess Intravenous (IV) Telisotuzumab Adizutecan in Combination With Fluorouracil, Folinic Acid, and Oxaliplatin (FOLFOX) Compared to Stand… | Phase 2/3 | Recruiting | 900 | Austin Hospital /ID# 280283 | 2026-04-30 – 2031-06 |
| [NCT04607421](https://clinicaltrials.gov/study/NCT04607421) | A Study of Encorafenib Plus Cetuximab With or Without Chemotherapy in People With Previously Untreated Metastatic Colorectal Cancer | Phase 3 | Active Not Recruiting | 841 | Chris O'Brien Lifehouse · Liverpool Hospital · GenesisCare - North Shore and 9 more site(s) | 2020-12-21 – 2027-07-29 |
| [NCT04008030](https://clinicaltrials.gov/study/NCT04008030) | A Study of Nivolumab, Nivolumab Plus Ipilimumab, or Investigator's Choice Chemotherapy for the Treatment of Participants With Deficient Mismatch Repai… | Phase 3 | Active Not Recruiting | 839 | Local Institution - 0019 · Local Institution - 0053 · Local Institution - 0018 and 2 more site(s) | 2019-08-05 – 2027-03-23 |
| [NCT04221035](https://clinicaltrials.gov/study/NCT04221035) | High-Risk Neuroblastoma Study 2 of SIOP-Europa-Neuroblastoma (SIOPEN) | Phase 3 | Recruiting | 800 | Sydney children Hospital · Children's Cancer Centre, Monash Children's Hospital · Oncology/Haematology Department, Perth Children's Hospital and 3 more site(s) | 2019-11-05 – 2032-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 65 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-irinotecan-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 4451G | Irinotecan Accord | Irinotecan | I.V. injection containing irinotecan hydrochloride trihydrate 500 mg in 25 mL | Valid |
| 7249M | Irinotecan Accord | Irinotecan | I.V. injection containing irinotecan hydrochloride trihydrate 500 mg in 25 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-irinotecan-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Irinotecan the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | I.V. injection containing irinotecan hydrochloride trihydrate 500 mg in 25 mL | 2 |
| Brand listed on the PBS | Irinotecan Accord | 2 |
| Ingredient(s) | Irinotecan | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-irinotecan-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (topoisomerase I inhibitor) |
| Myelosuppression Risk | Please refer to the Product Information (PI). The knowledge graph links irinotecan to neutropenia, thrombocytopenia and anaemia as contraindication-related conditions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Full blood count with differential, liver function (including bilirubin) and renal function, per the PI |
| Handling Protection | Must follow local cytotoxic drug handling requirements |

---

## Safety Considerations

- **Knowledge-graph contraindication signals** (these come from the TxGNN knowledge graph, not from TGA label text, and must be confirmed against the PI): kidney disease, liver disease, gallbladder disease, pancreatitis, hyperbilirubinaemia (including Gilbert syndrome), thrombocytopenia, neutropenia, agranulocytosis, anaemia, ileus, intestinal obstruction, interstitial lung disease and diarrhoeal disease.
- **Drug interactions** (100 recorded; main ones listed):
  - **Major:** clarithromycin.
  - **Moderate:** aprepitant, dexamethasone, cimetidine, miconazole, eluxadoline, metreleptin, and many laxatives and osmotic agents (bisacodyl, picosulfuric acid, magnesium salts, lactulose, lactitol, castor oil, glycerin, mannitol, mineral oil, phenolphthalein).
  - **Minor:** levofloxacin.

Label warnings and contraindications were not available. Please refer to the TGA-approved Product Information (PI) for full safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The mechanism is plausible and the TxGNN score is high, but direct evidence for irinotecan in breast cancer is limited to one small Phase 1 trial and older reviews. Most supporting data concern SN-38 antibody-drug conjugates or liposomal and experimental formulations, which cannot be extrapolated to the registered product. Label safety data are also missing.

**To proceed, the following is needed:**
- Phase 2 or larger efficacy data for irinotecan itself in breast cancer, including results from the liposomal irinotecan PHENOMENAL study
- A clear comparison of the benefit of conventional irinotecan against established breast cancer options, including sacituzumab govitecan
- The TGA Product Information to confirm indications, warnings and contraindications
- Detailed mechanism of action data
- A plan for UGT1A1 genotype-guided dosing and monitoring for neutropenia and diarrhoea

---

### Other Predicted Indications (Brief Note)

Several other predictions are pancreatic cancer subtypes, which overlap with the original pancreatic indication and are mostly supported by retrospective or case-level reports. They are therefore not distinct repurposing opportunities. Lower-ranked predictions with no supporting trials or literature (osteoclastic giant cell tumour of the pancreas, mixed ductal-endocrine carcinoma) should stay on Hold.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Camptosar (irinotecan hydrochloride) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e518dfc6-7e93-4fee-a66c-51e1ab71c056) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

