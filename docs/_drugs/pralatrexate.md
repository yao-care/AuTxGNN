---
layout: default
title: Pralatrexate
parent: Model Prediction Only (L5)
nav_order: 593
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Pralatrexate"
predicted_indications: ["pleural adenomatoid tumor", "relapsing-remitting multiple sclerosis", "pleural biphasic mesothelioma", "pleural epithelioid mesothelioma", "lymphohistiocytoid mesothelioma", "pericardium cancer", "pleural sarcomatoid mesothelioma", "malignant peritoneal mesothelioma", "well differentiated papillary mesothelioma", "pleural mesothelioma"]
description: "Pralatrexate: predicted new indication Pleural adenomatoid tumor (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Pralatrexate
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

## Pralatrexate: Pleural adenomatoid tumor
{: .text-alpha }

## One-Sentence Summary

Pralatrexate is an antifolate chemotherapy originally used for **peripheral T-cell lymphoma** and related T-cell and NK-cell lymphomas.
The TxGNN model's top-ranked new prediction is **pleural adenomatoid tumor**, but **no clinical trials or publications** support it.
The better-supported predictions are in the mesothelioma family, where one Phase II trial in pleural mesothelioma has been published.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pleural adenomatoid tumor |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Pralatrexate is an antifolate that inhibits dihydrofolate reductase (DHFR) and enters cells efficiently through the reduced folate carrier (RFC-1). This description is based on the drug's known class. According to the Mechanism of Action section of the US FDA-approved prescribing information for pralatrexate: "Pralatrexate is a folate analog metabolic inhibitor that competitively inhibits dihydrofolate reductase. It is also a competitive inhibitor for polyglutamylation by the enzyme folylpolyglutamyl synthetase. This inhibition results in the depletion of thymidine and other biological molecules the synthesis of which depends on single carbon transfer." ([DailyMed: Folotyn (pralatrexate) prescribing information, Acrotech Biopharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9f3d9c4d-9386-4451-b712-0fbdc5478d8f), label version 2026-09-16; accessed 2026-11-19.) Blocking folate metabolism stops tumour cells from making the building blocks for DNA, which is why antifolates work in rapidly dividing lymphoid cancers.

For the lead prediction, the mechanistic case is weak. Adenomatoid tumors are benign lesions arising from mesothelial cells and rarely need systemic treatment. A cytotoxic antifolate has little clinical rationale here. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The mesothelioma predictions are more credible. Pemetrexed, another antifolate, is an established treatment for pleural mesothelioma, and pralatrexate shares its DHFR inhibition and RFC-1 uptake. This is why the pleural epithelioid mesothelioma (rank 4) and pleural mesothelioma (rank 10) predictions were graded L3 rather than L5. The other mesothelioma-related predictions (biphasic, lymphohistiocytoid, sarcomatoid, peritoneal, well-differentiated papillary, and pericardial) have no supporting data.

The relapsing-remitting multiple sclerosis prediction (rank 2) has only a weak theoretical link through antimetabolite immunomodulation. Its toxicity profile and the many approved alternatives argue against it.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for pleural adenomatoid tumor. No registered trials were found for any of the other top-ten predictions either.

---

## Literature Evidence

Currently no related literature available for pleural adenomatoid tumor.

The following publications relate to the better-supported mesothelioma predictions:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17409804](https://pubmed.ncbi.nlm.nih.gov/17409804/) | 2007 | Phase II trial (single-arm, per title) | J Thorac Oncol | Pralatrexate in unresectable malignant pleural mesothelioma. The abstract notes that mesothelioma responds to antifolates, that pralatrexate's toxicity is mainly stomatitis, and that it was active in mesothelioma cell lines and xenografts. Full results were not reviewed. |
| [21301589](https://pubmed.ncbi.nlm.nih.gov/21301589/) | 2010 | Review | Cancer Manag Res | Overview of antifolate chemotherapy targeting folic acid synthesis. It supports the mechanism but is not clinical evidence. |

---

<!-- review:begin au-lt-20261225-pralatrexate-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Pralatrexate as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01482962](https://clinicaltrials.gov/study/NCT01482962) | Alisertib (MLN8237) or Investigator's Choice in Patients With Relapsed/Refractory Peripheral T-Cell Lymphoma | Phase 3 | Completed | 271 | Adelaide · Concord · Gosford and 2 more site(s) | 2012-06-11 – 2017-12-18 |
| [NCT06561048](https://clinicaltrials.gov/study/NCT06561048) | Soquelitinib vs Standard of Care in Participants With Relapsed/Refractory Peripheral T-cell Lymphoma Not Otherwise Specified, Follicular Helper T-cell… | Phase 3 | Recruiting | 150 | St Vincent's Hospital Sydney · St George Hospital · ICON Cancer Centre and 7 more site(s) | 2024-10-02 – 2028-12 |
| [NCT01420679](https://clinicaltrials.gov/study/NCT01420679) | Pralatrexate vs Observation Following CHOP-based Chemotherapy in Undiagnosed Peripheral T-cell Lymphoma Patients | Phase 3 | Terminated | 21 | Royal Adelaide Hospital · Flinders Medical Center · Royal Hobart Hospital and 5 more site(s) | 2011-08 – 2017-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-pralatrexate-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11271F | Folotyn | Pralatrexate | Solution for I.V. infusion 20 mg in 1 mL | Valid |
| 11272G | Folotyn | Pralatrexate | Solution for I.V. infusion 20 mg in 1 mL | Valid |
| 11278N | Folotyn | Pralatrexate | Solution for I.V. infusion 20 mg in 1 mL | Valid |
| 11293J | Folotyn | Pralatrexate | Solution for I.V. infusion 20 mg in 1 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

Pralatrexate is available in Australia only as an intravenous injection.

---

<!-- review:begin au-lf-20261225-pralatrexate-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Pralatrexate the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Solution for I.V. infusion 20 mg in 1 mL | 4 |
| Brand listed on the PBS | Folotyn | 4 |
| Ingredient(s) | Pralatrexate | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-pralatrexate-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (antifolate antimetabolite) |
| Emetogenicity Classification | Low (general class knowledge; confirm in the Product Information) |
| Monitoring Items | FBC with differential, renal and liver function, and oral mucosa assessment for stomatitis |
| Handling Protection | Must follow cytotoxic drug handling regulations |

---

## Safety Considerations

- **Key Warnings and Contraindications**: Label-based warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI).
- **Knowledge-graph contraindication signals** (not label text): thrombocytopenia, neutropenia, agranulocytosis, anaemia (including macrocytic anaemia), impaired renal function, and stomatitis.
- **Drug Interactions**: The interaction screen returned 100 interactions in total, and the data compiled for this report list 20 of them.
  - **Major**: deferiprone and samarium (153Sm) lexidronam, both likely additive with the drug's myelosuppression.
  - **Moderate**: NSAIDs and salicylates (aspirin, ibuprofen, flurbiprofen, diclofenac, ketorolac, sodium salicylate), glucarpidase, palifermin, pyrimethamine, chloramphenicol, zidovudine, roflumilast, naltrexone, sapropterin, strontium-89 chloride, and tetanus toxoid vaccine.
  - Concomitant NSAID use deserves particular attention because of the renal-function signal.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The lead prediction, pleural adenomatoid tumor, rests on model output alone (L5). It is a benign, rarely treated lesion, so cytotoxic therapy is hard to justify. The mesothelioma-family predictions are more promising, with a single-arm Phase II trial and a shared mechanism with pemetrexed. They still fall short of the evidence needed for a Go decision.

**To proceed, the following is needed:**
- A full-text review of the Phase II mesothelioma trial (PMID 17409804), covering response rate, survival, toxicity and comparison with pemetrexed.
- A decision to redirect the repurposing question to pleural or epithelioid mesothelioma, where the evidence is stronger.
- Mechanism-of-action data for pralatrexate (for example from DrugBank).
- The TGA Product Information, including the approved indication, warnings and contraindications.
- A safety and monitoring plan for myelosuppression, mucositis and renal impairment, and a review of the interacting medicines.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-20 | "Detailed mechanism-of-action data were not available in the data compiled for this report, so this description is based on the drug's known class" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Folotyn (pralatrexate) prescribing information, Acrotech Biopharma Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9f3d9c4d-9386-4451-b712-0fbdc5478d8f) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

