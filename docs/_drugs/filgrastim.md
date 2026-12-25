---
layout: default
title: Filgrastim
parent: Model Prediction Only (L5)
nav_order: 297
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Filgrastim: predicted new indication Primary release disorder of platelets (evidence level L5). Approved use: Constitutional neutropenia, severe congenital neutropenia…"
monitor_inn: "Filgrastim"
predicted_indications: ["primary release disorder of platelets", "pseudo-von Willebrand disease", "Glanzmann thrombasthenia", "Scott syndrome", "hemorrhagic disorder due to a constitutional thrombocytopenia", "bleeding diathesis due to a collagen receptor defect", "C1 inhibitor deficiency", "serpinopathy with toxic serpin polymerization", "fetal and neonatal alloimmune thrombocytopenia", "platelet-type bleeding disorder"]
---

# Filgrastim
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

## Filgrastim: From Severe Congenital Neutropenia to Primary Release Disorder of Platelets
{: .text-alpha }

## One-Sentence Summary

Filgrastim (G-CSF) was originally used to treat neutrophil disorders such as constitutional neutropenia, severe congenital neutropenia, cyclic haematopoiesis and chronic familial neutropenia.
The TxGNN model predicts it may be effective for **primary release disorder of platelets**, but **no clinical trials and no publications** currently support this prediction. It is a computational prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Constitutional neutropenia, severe congenital neutropenia, cyclic haematopoiesis, chronic familial neutropenia (the ARTG entry carries no indication text) |
| Predicted New Indication | Primary release disorder of platelets |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (10 of 10 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 10 (valid: 10) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for filgrastim: "Colony-stimulating factors are glycoproteins which act on hematopoietic cells by binding to specific cell surface receptors and stimulating proliferation‚ differentiation commitment‚ and some end-cell functional activation. Endogenous G-CSF is a lineage-specific colony-stimulating factor that is produced by monocytes‚ fibroblasts, and endothelial cells." ([DailyMed: Releuko (filgrastim) prescribing information, Amneal Pharmaceuticals LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=74e1ec6e-1630-4654-895c-2bd355f939e7), label version 2026-11-10; accessed 2026-11-19.) Based on known information, filgrastim is a granulocyte colony-stimulating factor (G-CSF) that acts on the neutrophil lineage through G-CSF receptor signalling. Its efficacy in neutrophil disorders is established.

A primary release disorder of platelets is an intrinsic defect in platelet granule release, a different cell lineage and a different pathway. No established mechanism connects G-CSF to this condition. The high TxGNN score reflects a computational association only and is not supported by trials or literature.

The same pattern applies to the other top-ranked predictions (pseudo-von Willebrand disease, Glanzmann thrombasthenia, Scott syndrome, collagen receptor defects and others). They are intrinsic platelet or protein-regulation defects that G-CSF is not known to correct.

The only plausible indirect role is supportive use in haematopoietic stem cell transplantation, which can be curative for some inherited platelet disorders. In that setting filgrastim mobilises stem cells and speeds neutrophil engraftment. It would not act on the platelet defect itself.

## Clinical Trial Evidence

No trials were registered for the top-ranked prediction. The trials below were matched to a lower-ranked prediction, "platelet-type bleeding disorder" (rank 10), and are included for context. All are transplant studies in which filgrastim is likely a supportive component, and none tests filgrastim for a bleeding disorder.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00296023](https://clinicaltrials.gov/study/NCT00296023) | NA | Completed | 25 | Low-dose allogeneic peripheral blood stem cell transplant for high-risk low-grade haematologic malignancies |
| [NCT00004232](https://clinicaltrials.gov/study/NCT00004232) | Phase 1 | Completed | Not reported | CD34-enriched peripheral blood stem cells to augment bone marrow in allogeneic transplant for haematologic cancer |
| [NCT00054236](https://clinicaltrials.gov/study/NCT00054236) | Phase 1 | Completed | 55 | Multiple cord blood unit transplant after non-myeloablative conditioning (haematologic cancer or severe aplastic anaemia) |
| [NCT00301912](https://clinicaltrials.gov/study/NCT00301912) | Phase 2 | Withdrawn | 0 | Busulfan and fludarabine conditioning before matched unrelated donor transplant; no data generated |
| [NCT00295997](https://clinicaltrials.gov/study/NCT00295997) | NA | Unknown | 35 | Non-myeloablative matched unrelated donor transplant for haematologic malignancies, renal cell carcinoma and aplastic anaemia |
| [NCT00080925](https://clinicaltrials.gov/study/NCT00080925) | Phase 1 | Completed | 20 | T-cell depleted, reduced-intensity haploidentical transplant for haematologic malignancies |
| [NCT00004904](https://clinicaltrials.gov/study/NCT00004904) | Phase 1 | Completed | Not reported | T-cell depleted partially matched related donor transplant with CD34 "veto" cells |

<!-- review:begin au-lt-20261225-filgrastim-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Filgrastim as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00002611](https://clinicaltrials.gov/study/NCT00002611) | Combination Chemotherapy Alone or With Radiation Therapy in Treating Children With Kidney Cancer | Phase 3 | Completed | 3031 | Sydney Children's Hospital · Children's Hospital at Westmead · Royal Children's Hospital and 2 more site(s) | 1995-07 – 2003-08 |
| [NCT00025259](https://clinicaltrials.gov/study/NCT00025259) | Chemotherapy With or Without Additional Chemotherapy and/or Radiation Therapy in Treating Children With Newly Diagnosed Hodgkin's Disease | Phase 3 | Completed | 1734 | Royal Brisbane and Women's Hospital · Women's and Children's Hospital-Adelaide · Princess Margaret Hospital for Children | 2002-09 |
| [NCT03036488](https://clinicaltrials.gov/study/NCT03036488) | Study of Pembrolizumab (MK-3475) Plus Chemotherapy vs Placebo Plus Chemotherapy as Neoadjuvant Therapy and Pembrolizumab vs Placebo as Adjuvant Therap… | Phase 3 | Completed | 1174 | Royal North Shore Hospital ( Site 2000) · Westmead Hospital ( Site 2002) · Royal Adelaide Hospital ( Site 2008) and 4 more site(s) | 2017-03-07 – 2025-10-14 |
| [NCT00003119](https://clinicaltrials.gov/study/NCT00003119) | Surgery in Treating Children With Neuroblastoma | Phase 3 | Completed | 968 | Sydney Children's Hospital · Children's Hospital at Westmead · Royal Children's Hospital and 2 more site(s) | 1998-03 – 2006-03 |
| [NCT00567567](https://clinicaltrials.gov/study/NCT00567567) | Comparing Two Different Myeloablation Therapies in Treating Young Patients Who Are Undergoing a Stem Cell Transplant for High-Risk Neuroblastoma | Phase 3 | Completed | 665 | The Children's Hospital at Westmead · Westmead Hospital · Royal Brisbane and Women's Hospital and 2 more site(s) | 2007-11-05 – 2022-03-31 |
| [NCT00006734](https://clinicaltrials.gov/study/NCT00006734) | Comparison of Combination Chemotherapy Regimens in Treating Patients With Ewing's Sarcoma or Neuroectodermal Tumor | Phase 3 | Completed | 587 | Sydney Children's Hospital · Children's Hospital at Westmead · Royal Children's Hospital and 2 more site(s) | 2001-05 – 2023-06-30 |
| [NCT00003093](https://clinicaltrials.gov/study/NCT00003093) | Combination Chemotherapy in Treating Children With Neuroblastoma | Phase 3 | Completed | 573 | Sydney Children's Hospital · Children's Hospital at Westmead · Royal Children's Hospital and 2 more site(s) | 1988-03 – 2011-01 |
| [NCT00049595](https://clinicaltrials.gov/study/NCT00049595) | Comparison of Two Combination Chemotherapy Regimens in Treating Patients With Stage III or Stage IV Hodgkin's Lymphoma | Phase 3 | Completed | 552 | Canberra Hospital · Nepean Cancer Care Centre at Nepean Hospital · Westmead Institute for Cancer Research at Westmead Hospital and 4 more site(s) | 2002-08 |
| [NCT02582697](https://clinicaltrials.gov/study/NCT02582697) | Accelerated v's Standard BEP Chemotherapy for Patients With Intermediate and Poor-risk Metastatic Germ Cell Tumours | Phase 3 | Recruiting | 500 | Calvary Mater Newcastle · Royal North Shore Hospital · Prince of Wales Hospital and 17 more site(s) | 2014-02 – 2029-12-31 |
| [NCT00002995](https://clinicaltrials.gov/study/NCT00002995) | Combination Chemotherapy With or Without Radiation Therapy in Treating Patients With Newly Diagnosed Rhabdomyosarcoma | Phase 3 | Completed | 483 | Sydney Children's Hospital · Children's Hospital at Westmead · Royal Children's Hospital and 2 more site(s) | 1997-08 – 2011-01 |
| [NCT01096368](https://clinicaltrials.gov/study/NCT01096368) | Maintenance Chemotherapy or Observation Following Induction Chemotherapy and Radiation Therapy in Treating Patients With Newly Diagnosed Ependymoma | Phase 3 | Completed | 479 | John Hunter Children's Hospital · Sydney Children's Hospital · The Children's Hospital at Westmead and 8 more site(s) | 2010-05-07 – 2026-03-31 |
| [NCT00499616](https://clinicaltrials.gov/study/NCT00499616) | Combination Chemotherapy and Surgery With or Without Isotretinoin in Treating Young Patients With Neuroblastoma | Phase 3 | Completed | 464 | Children's Hospital at Westmead · Royal Children's Hospital · Women's and Children's Hospital and 1 more site(s) | 2007-10-08 – 2021-06-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 75 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-filgrastim-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2733W | Zarzio | Filgrastim | Injection 480 micrograms in 0.5 mL single-use pre-filled syringe | Valid |
| 2747N | Zarzio | Filgrastim | Injection 300 micrograms in 0.5 mL single-use pre-filled syringe | Valid |
| 2758E | Zarzio | Filgrastim | Injection 300 micrograms in 0.5 mL single-use pre-filled syringe | Valid |
| 2783L | Zarzio | Filgrastim | Injection 480 micrograms in 0.5 mL single-use pre-filled syringe | Valid |
| 5742F | Nivestim | Filgrastim | Injection 300 micrograms in 0.5 mL single-use pre-filled syringe | Valid |
| 5744H | Nivestim | Filgrastim | Injection 480 micrograms in 0.5 mL single-use pre-filled syringe | Valid |
| 5829T | Nivestim | Filgrastim | Injection 120 micrograms in 0.2 mL single-use pre-filled syringe | Valid |
| 5830W | Nivestim | Filgrastim | Injection 120 micrograms in 0.2 mL single-use pre-filled syringe | Valid |
| 6291D | Nivestim | Filgrastim | Injection 300 micrograms in 0.5 mL single-use pre-filled syringe | Valid |
| 6292E | Nivestim | Filgrastim | Injection 480 micrograms in 0.5 mL single-use pre-filled syringe | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-filgrastim-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Filgrastim the data hold 10 PBS item(s): 10 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Injection 480 micrograms in 0.5 mL single-use pre-filled syringe | 4 |
| Form and strength | Injection 300 micrograms in 0.5 mL single-use pre-filled syringe | 4 |
| Form and strength | Injection 120 micrograms in 0.2 mL single-use pre-filled syringe | 2 |
| Brand listed on the PBS | Nivestim | 6 |
| Brand listed on the PBS | Zarzio | 4 |
| Ingredient(s) | Filgrastim | 10 |

Source: PBS Schedule items as held in the data used for this report; counted over 10 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-filgrastim-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction screen returned 100 potential interactions, and the first 20 are all rated Moderate. The main ones are:
  - Radiopharmaceuticals and radioimmunotherapies: iobenguane (I-131), fludeoxyglucose (18F), ibritumomab tiuxetan, tositumomab and tositumomab (I-131).
  - Cytotoxic and antineoplastic agents: paclitaxel, mercaptopurine, trimetrexate, azacitidine, bendamustine, altretamine, arsenic trioxide, asparaginase *Escherichia coli* and abemaciclib.
  - Other agents: levamisole, acalabrutinib, aldesleukin, alemtuzumab, avapritinib and belantamab mafodotin.

Warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for these.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score (L5). No trials or publications address filgrastim for primary release disorder of platelets, and there is no plausible mechanistic link between G-CSF and this platelet function defect. The only trials found concern transplant conditioning and do not test filgrastim for the condition.

**To proceed, the following is needed:**
- Detailed mechanism of action data, to assess any biological link to platelet function
- Targeted literature review and preclinical data on G-CSF in platelet granule release disorders
- The TGA-approved PI, including approved indications, warnings and contraindications for Zarzio
- Assessment of whether any role is limited to supportive use in stem cell transplantation, rather than direct treatment of the platelet disorder
- Route compatibility assessment for the predicted indication, which has not yet been done

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Releuko (filgrastim) prescribing information, Amneal Pharmaceuticals LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=74e1ec6e-1630-4654-895c-2bd355f939e7) |
| 2026-12-25 | PBS listing facts for Australia (counted over 10 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

