---
layout: default
title: Eribulin
parent: Model Prediction Only (L5)
nav_order: 264
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Eribulin: predicted new indication Autosomal recessive familial Mediterranean fever (evidence level L5). Approved use: Liposarcoma"
monitor_inn: "Eribulin"
predicted_indications: ["autosomal recessive familial Mediterranean fever", "dermatofibrosarcoma protuberans", "pleural mesothelioma", "malignant peritoneal mesothelioma", "pleural adenomatoid tumor", "pleural biphasic mesothelioma", "fibroblastic neoplasm", "pleural epithelioid mesothelioma", "heart fibrosarcoma"]
---

# Eribulin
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

## Eribulin: From Liposarcoma to Autosomal Recessive Familial Mediterranean Fever
{: .text-alpha }

## One-Sentence Summary

Eribulin is a microtubule dynamics inhibitor, originally used to treat advanced liposarcoma.
The TxGNN model's top-ranked prediction is **autosomal recessive familial Mediterranean fever**, but this has **no clinical trials and no publications** supporting it, so it rests on the model score alone.
The best-supported prediction in the data compiled for this report is **fibroblastic neoplasm** (rank 8), with **1 completed Phase 2 trial** and **8 publications** (mostly preclinical or review).

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Liposarcoma (from the knowledge graph; no approved indication text is recorded in the ARTG data) |
| Predicted New Indication | Autosomal recessive familial Mediterranean fever (rank 1) |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

> **Note:** The rank 1 prediction has no supporting studies. Among the ten predictions, fibroblastic neoplasm (score 0.9936) has the strongest evidence (L2, a completed Phase 2 trial) and is the most useful direction to pursue. It is summarised in the sections below.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for eribulin: "Eribulin inhibits the growth phase of microtubules without affecting the shortening phase and sequesters tubulin into nonproductive aggregates. Eribulin exerts its effects via a tubulin-based antimitotic mechanism leading to G 2 /M cell-cycle block, disruption of mitotic spindles, and, ultimately, apoptotic cell death after prolonged mitotic blockage." ([DailyMed: Halaven (eribulin mesylate) prescribing information, Eisai Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=31ce4750-ded5-4a0b-95e9-f229fa6bc822), label version 2025-11-07; accessed 2026-11-19.) Based on known pharmacology, eribulin is a microtubule dynamics inhibitor and a cytotoxic oncology drug. Its efficacy in liposarcoma is established, and mechanistically it may be applicable to other soft tissue sarcomas.

**Familial Mediterranean fever (FMF, rank 1).** No mechanistic link is supported by the data. FMF is an autoinflammatory disease driven by pyrin inflammasome dysregulation. Colchicine, another microtubule-targeting agent, is standard FMF therapy, which gives only a loose class-level rationale. Eribulin's cytotoxic toxicity profile is very different, so the high score (0.9982) should be treated as a computational signal only.

**Other predictions:**
- **Fibroblastic neoplasm (rank 8):** Soft tissue sarcomas are biologically adjacent to liposarcoma. A completed Phase 2 trial in solitary fibrous tumour and preclinical fibrosarcoma data provide supportive context.
- **Dermatofibrosarcoma protuberans (rank 2):** Plausible as a soft tissue sarcoma, but it is driven by the COL1A1-PDGFB fusion and is usually managed with surgery and imatinib. The only literature is a general review.
- **Ovarian myxoid liposarcoma (rank 5):** A liposarcoma subtype, so extrapolation from the approved indication is reasonable, but there is no site-specific evidence.
- **Mesotheliomas (pleural, peritoneal, biphasic, epithelioid) and cardiac fibrosarcoma:** Plausible antimitotic rationale, but prediction only.
- **Pleural adenomatoid tumour (rank 6):** Generally a benign tumour treated surgically, and likely a spurious association.

## Clinical Trial Evidence

No trials are registered for the rank 1 indication (familial Mediterranean fever). The only trial in the top ten predictions is for **fibroblastic neoplasm** (rank 8):

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT03840772](https://clinicaltrials.gov/study/NCT03840772) | Phase 2 | Completed | 16 | ERASING study: eribulin in advanced solitary fibrous tumour (Italian Sarcoma Group). No outcome data were available, so efficacy is unknown. |

## Literature Evidence

No literature is available for the rank 1 indication. The following publications relate to **fibroblastic neoplasm** (rank 8). Soft tissue sarcoma chemotherapy review (PMID 27434055) relates to dermatofibrosarcoma protuberans (rank 2) and is listed last.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38136399](https://pubmed.ncbi.nlm.nih.gov/38136399/) | 2023 | Review | Cancers | Diagnosis and treatment of extrameningeal solitary fibrous tumours, a rare mesenchymal neoplasm. |
| [28284173](https://pubmed.ncbi.nlm.nih.gov/28284173/) | 2017 | Preclinical (xenograft) | Eur J Cancer | Patient-derived solitary fibrous tumour xenografts showed high sensitivity to doxorubicin/dacarbazine and suggested potential effectiveness of trabectedin or eribulin. |
| [38423656](https://pubmed.ncbi.nlm.nih.gov/38423656/) | 2024 | Preclinical (in vitro) | Anticancer Res | Recombinant methioninase and eribulin showed synergy against fibrosarcoma cells but not normal fibroblasts. |
| [39197933](https://pubmed.ncbi.nlm.nih.gov/39197933/) | 2024 | Preclinical (in vitro) | Anticancer Res | Recombinant methioninase increased eribulin efficacy 16-fold in highly eribulin-resistant fibrosarcoma cells. |
| [40295012](https://pubmed.ncbi.nlm.nih.gov/40295012/) | 2025 | Preclinical (in vitro/in vivo) | In Vivo | Eribulin-resistant fibrosarcoma cells became more malignant but were arrested by combining eribulin with methionine restriction in nude mice. |
| [35906852](https://pubmed.ncbi.nlm.nih.gov/35906852/) | 2023 | Case report | Genes Chromosomes Cancer | Response to entrectinib in an NTRK3-fusion peripheral nerve sheath tumour; limited relevance to eribulin. |
| [39625530](https://pubmed.ncbi.nlm.nih.gov/39625530/) | 2024 | Preclinical (cell line) | Human Cell | Establishment of a myxofibrosarcoma cell line; no direct eribulin evidence. |
| [34383271](https://pubmed.ncbi.nlm.nih.gov/34383271/) | 2021 | Preclinical (cell line) | Human Cell | Establishment of another myxofibrosarcoma cell line; no direct eribulin evidence. |
| [27434055](https://pubmed.ncbi.nlm.nih.gov/27434055/) | 2016 | Review | Cancer | General review of soft tissue sarcoma chemotherapy (dermatofibrosarcoma protuberans, rank 2); indirect support only. |

<!-- review:begin au-lt-20261225-eribulin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Eribulin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00337103](https://clinicaltrials.gov/study/NCT00337103) | E7389 Versus Capecitabine in Patients With Locally Advanced or Metastatic Breast Cancer Previously Treated With Anthracyclines and Taxanes | Phase 3 | Completed | 1276 | Bankstown Hospital, Oncology Trials Unit · Hornsby · Liverpool Hospital, Cancer Therapy Centre and 7 more site(s) | 2006-09-20 – 2017-12-11 |
| [NCT07173751](https://clinicaltrials.gov/study/NCT07173751) | ROSETTA Breast-01: The Effects and Safety of Pumitamig in Patients With Triple-Negative Breast Cancer | Phase 3 | Recruiting | 558 | St Vincent's Hospital - The Kinghorn Cancer Centre · GenesisCare St Andrew's Precinct · Peninsula & South Eastern Hematology and Oncology Group and 3 more site(s) | 2025-10-30 – 2030-09 |
| [NCT06435429](https://clinicaltrials.gov/study/NCT06435429) | A Study Comparing the Efficacy and Safety of Zanidatamab to Trastuzumab, Each in Combination With Physician's Choice Chemotherapy, for the Treatment o… | Phase 3 | Recruiting | 550 | Sunshine Coast University Private Hospital · Box Hill Hospital · Peninsula and South Eastern Haematology and Oncology Group and 3 more site(s) | 2024-08-13 – 2030-10-18 |
| [NCT01454934](https://clinicaltrials.gov/study/NCT01454934) | A Randomized, Open-label, Multicenter, Phase 3 Study to Compare the Efficacy and Safety of Eribulin With Treatment of Physician's Choice in Subjects W… | Phase 3 | Completed | 540 | Herston · Frankston | 2011-12-09 – 2016-05-02 |
| [NCT01327885](https://clinicaltrials.gov/study/NCT01327885) | Phase 3 Study to Compare the Efficacy and Safety of Eribulin With Dacarbazine in Subjects With Soft Tissue Sarcoma | Phase 3 | Completed | 452 | Camperdown · St Leonards · Woolloongabba and 2 more site(s) | 2011-03-10 – 2016-08-10 |
| [NCT02915744](https://clinicaltrials.gov/study/NCT02915744) | A Study of Etirinotecan Pegol (NKTR-102) Versus Treatment of Physician's Choice (TPC) in Patients With Metastatic Breast Cancer Who Have Stable Brain… | Phase 3 | Completed | 178 | Investigatory Site - Albury · Investigator Site - Darlinghurst · Investigator Site - Wollongong and 3 more site(s) | 2016-11 – 2020-07 |
| [NCT03424005](https://clinicaltrials.gov/study/NCT03424005) | A Study Evaluating the Efficacy and Safety of Multiple Treatment Combinations in Patients With Metastatic or Locally Advanced Breast Cancer | Phase 1/2 | Recruiting | 1132 | Peter MacCallum Cancer Centre-East Melbourne · Fiona Stanley Hospital - Medical Oncology | 2018-03-30 – 2030-09-30 |
| [NCT06449222](https://clinicaltrials.gov/study/NCT06449222) | Safety and Preliminary Effectiveness of BNT327, an Investigational Therapy for Breast Cancer, When Given in Combination With Chemotherapy | Phase 2 | Active Not Recruiting | 83 | Peninsula Oncology Centre · Peter MacCallum Cancer Centre | 2024-08-26 – 2029-06 |
| [NCT05619913](https://clinicaltrials.gov/study/NCT05619913) | EPOCH: Eribulin and Pembrolizumab in Ovarian/Uterine Carcinosarcoma | Phase 2 | Completed | 13 | Prince of Wales Hospital · Royal Brisbane and Women's Hospital · Monash Health and 1 more site(s) | 2023-05-22 – 2026-05-15 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 9 record(s) found; 9 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-eribulin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10140Q | Halaven | Eribulin | Solution for I.V. injection containing eribulin mesilate 1 mg in 2 mL | Valid |
| 10144X | Halaven | Eribulin | Solution for I.V. injection containing eribulin mesilate 1 mg in 2 mL | Valid |
| 11199K | Halaven | Eribulin | Solution for I.V. injection containing eribulin mesilate 1 mg in 2 mL | Valid |
| 11212D | Halaven | Eribulin | Solution for I.V. injection containing eribulin mesilate 1 mg in 2 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-eribulin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Eribulin the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Solution for I.V. injection containing eribulin mesilate 1 mg in 2 mL | 4 |
| Brand listed on the PBS | Halaven | 4 |
| Ingredient(s) | Eribulin | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-eribulin-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (microtubule dynamics inhibitor) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions. The knowledge graph lists neutropenia, agranulocytosis and thrombocytopenia as contraindication-related conditions. |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Full blood count (with differential), electrolytes (including potassium), ECG for QT prolongation, and neurological assessment for peripheral neuropathy |
| Handling Protection | Follow cytotoxic drug handling requirements |

## Safety Considerations

- **Disease-level contraindication signals (knowledge graph, not label text):** long QT syndrome (including familial), thrombocytopenia, potassium deficiency, neutropenia, agranulocytosis, peripheral nervous system disease, peripheral neuropathy and constipation disorder.
- **Drug Interactions:** 100 interactions were identified. Examples shown include:
  - **Major:** dolasetron and cisapride (consistent with QT-prolongation concerns).
  - **Moderate:** clarithromycin, levofloxacin, ondansetron, palonosetron, metronidazole, tinidazole, famotidine, loperamide, simvastatin, rosuvastatin, and several laxatives and bowel-preparation products (bisacodyl, lactulose, lactitol, polyethylene glycol, sodium sulfate, picosulfuric acid, castor oil).

Please refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction (familial Mediterranean fever) has no trials or literature, and its mechanistic rationale is weak, so it cannot be supported beyond the model score. The strongest signal is fibroblastic neoplasm (completed Phase 2 trial in solitary fibrous tumour, n=16, no results available), which warrants further investigation as a research question rather than a treatment recommendation.

**To proceed, the following is needed:**
- Published results from the ERASING trial (NCT03840772), including response rate and survival outcomes
- Mechanism of action data (MOA) from DrugBank
- TGA Product Information with approved indication, warnings and contraindications, which is currently missing
- Disease-specific evidence for any other predicted indication before it is considered
- A safety plan covering QT prolongation, myelosuppression, peripheral neuropathy and the interactions listed above

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Halaven (eribulin mesylate) prescribing information, Eisai Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=31ce4750-ded5-4a0b-95e9-f229fa6bc822) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 9 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

