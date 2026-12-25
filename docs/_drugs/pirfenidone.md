---
layout: default
title: Pirfenidone
parent: Model Prediction Only (L5)
nav_order: 578
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Pirfenidone"
predicted_indications: ["extracutaneous mastocytoma", "dermatofibrosarcoma protuberans", "aggressive systemic mastocytosis", "heart fibrosarcoma", "conventional fibrosarcoma", "autosomal recessive familial Mediterranean fever", "kidney fibrosarcoma", "hepatic infarction", "fibroblastic neoplasm", "low grade fibromyxoid sarcoma"]
description: "Pirfenidone: predicted new indication Extracutaneous mastocytoma (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Pirfenidone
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

## Pirfenidone: Extracutaneous mastocytoma
{: .text-alpha }

## One-Sentence Summary

Pirfenidone is an oral antifibrotic originally used to treat idiopathic pulmonary fibrosis and related interstitial pneumonias.
The TxGNN model predicts it may be effective for **extracutaneous mastocytoma** (score 0.9971), but **no clinical trials and no publications** currently support this prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Extracutaneous mastocytoma |
| TxGNN Prediction Score | 0.9971 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for pirfenidone: "The mechanism of action of pirfenidone in the treatment of IPF has not been established." ([DailyMed: Esbriet (pirfenidone) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2e8c3537-36d7-4de5-9b5c-7a624b9a9e6e), label version 2025-12-05; accessed 2026-11-19.) Pirfenidone is known to be an antifibrotic and anti-inflammatory agent that modulates TGF-β signalling. Its efficacy in idiopathic pulmonary fibrosis is established, but its link to a mast cell neoplasm is not.

Mast cell tumours are generally driven by KIT signalling. No established connection between pirfenidone's pharmacology and this disease was identified, so the high TxGNN score should be treated as a computational hypothesis only.

**Other top-ranked predictions** were also reviewed. All are L5 (prediction only) except fibroblastic neoplasm, which is L4:

| Rank | Predicted Indication | Score | Evidence Level | Comment |
|---|---|---|---|---|
| 2 | Dermatofibrosarcoma protuberans | 0.9941 | L5 | Loose rationale via fibroblast biology; the PDGFB driver is already targeted by imatinib |
| 3 | Aggressive systemic mastocytosis | 0.9933 | L5 | KIT-driven; no documented link |
| 4 | Heart fibrosarcoma | 0.9929 | L5 | Anti-fibrotic effects are in non-malignant cardiac fibrosis only |
| 5 | Conventional fibrosarcoma | 0.9926 | L5 | Plausible but unsupported |
| 6 | Autosomal recessive familial Mediterranean fever | 0.9925 | L5 | Anti-inflammatory effects are conceptually relevant, but colchicine and IL-1 inhibitors are established |
| 7 | Kidney fibrosarcoma | 0.9924 | L5 | Renal anti-fibrotic data do not extend to malignancy |
| 8 | Hepatic infarction | 0.9924 | L5 | Ischaemic event; no clear link |
| 9 | Fibroblastic neoplasm | 0.9923 | L5 | Preclinical fibroblast data; one safety signal (see below) |
| 10 | Low grade fibromyxoid sarcoma | 0.9919 | L5 | No documented link |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No publications were retrieved for extracutaneous mastocytoma. The only literature identified relates to the rank 9 prediction, fibroblastic neoplasm, and is shown here for context:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [12907346](https://pubmed.ncbi.nlm.nih.gov/12907346/) | 2003 | Pilot clinical study | Am J Gastroenterol | Pilot project evaluating pirfenidone for desmoid tumours in familial adenomatous polyposis; outcome details not available in the data compiled |
| [27835939](https://pubmed.ncbi.nlm.nih.gov/27835939/) | 2016 | In vitro | BMC Musculoskelet Disord | Pirfenidone inhibited TGF-β1-mediated activity in Dupuytren's disease-derived fibroblasts |
| [30927912](https://pubmed.ncbi.nlm.nih.gov/30927912/) | 2019 | In vitro | BMC Musculoskelet Disord | Investigated pirfenidone effects on TGF-β1-stimulated non-SMAD signalling in Dupuytren's fibroblasts |
| [35129055](https://pubmed.ncbi.nlm.nih.gov/35129055/) | 2022 | Preclinical | Pharm Dev Technol | Explored pirfenidone as a locally injectable antifibrotic for Dupuytren's disease |
| [29702057](https://pubmed.ncbi.nlm.nih.gov/29702057/) | 2018 | Case report | Perm J | Undifferentiated pleomorphic sarcoma reported after pirfenidone use (safety signal) |
| [32572469](https://pubmed.ncbi.nlm.nih.gov/32572469/) | 2020 | Case report | Rheumatology (Oxford) | Multiple eruptive dermatofibromas aggravated by mycophenolate mofetil and pirfenidone in a patient with systemic sclerosis |

<!-- review:begin au-lt-20261225-pirfenidone-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Pirfenidone as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01872689](https://clinicaltrials.gov/study/NCT01872689) | A Study of Lebrikizumab in Participants With Idiopathic Pulmonary Fibrosis (IPF) | Phase 2 | Completed | 505 | Royal Prince Alfred Hospital; Department of Respiratory Medicine · ST VINCENT'S HOSPITAL; Thoracic Medicine · Box Hill Hospital; Eastern Clinical Research Unit and 2 more site(s) | 2013-10-13 – 2017-11-06 |
| [NCT03099187](https://clinicaltrials.gov/study/NCT03099187) | A Study of Pirfenidone in Patients With Unclassifiable Progressive Fibrosing Interstitial Lung Disease | Phase 2 | Completed | 253 | Royal Prince Alfred Hospital · John Hunter Hospital; Respiratory Department; Respiratory Department · Lung Research Queensland and 5 more site(s) | 2017-05-15 – 2020-01-10 |
| [NCT01890265](https://clinicaltrials.gov/study/NCT01890265) | Evaluate the Safety and Efficacy of FG-3019 (Pamrevlumab) in Participants With Idiopathic Pulmonary Fibrosis (IPF) | Phase 2 | Completed | 160 | Concord Repatriation · Daw Park Repatriation | 2013-07-30 – 2017-11-16 |
| [NCT02808871](https://clinicaltrials.gov/study/NCT02808871) | Phase ll Study of Pirfenidone in Patients With RAILD (TRAIL1) | Phase 2 | Completed | 123 | Royal Brompton · Royal Prince Alfred Hospital · Melbourne Alfred Hospital and 1 more site(s) | 2017-04-07 – 2021-04-07 |
| [NCT07454291](https://clinicaltrials.gov/study/NCT07454291) | A Study to Evaluate Pharmacokinetics and Drug-drug Interactions of ENV-101 (Taladegib) in Healthy Participants | Phase 1 | Recruiting | 57 | Research Site | 2026-04-28 – 2026-10 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-pirfenidone-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11406H | Pirfenidone Sandoz | Pirfenidone | Tablet 267 mg | Valid |
| 11410M | Pirfenidone Sandoz | Pirfenidone | Tablet 801 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-pirfenidone-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Pirfenidone the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 267 mg | 1 |
| Form and strength | Tablet 801 mg | 1 |
| Brand listed on the PBS | Pirfenidone Sandoz | 2 |
| Ingredient(s) | Pirfenidone | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-pirfenidone-1 -->

## Safety Considerations

- **Drug Interactions**: 100 interactions were identified in total. The 20 listed in the data compiled are all rated Moderate. They include bupropion, omeprazole, esomeprazole, lansoprazole, cimetidine, eliglustat, obeticholic acid, oxandrolone, naltrexone, miconazole, nitisinone, glycerol phenylbutyrate, rolapitant, deferasirox, ticlopidine, lumefantrine, disulfiram, primaquine, thiabendazole and ivacaftor.
- **Emerging signal**: Published case reports describe a sarcoma and eruptive dermatofibromas arising or worsening during pirfenidone use. These are low-level evidence, but they run counter to a therapeutic hypothesis in fibroblastic tumours.

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications, as these were not available in the data compiled.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model output alone (L5). There are no trials or publications for extracutaneous mastocytoma, and no biological link to pirfenidone's antifibrotic mechanism has been documented. Mast cell neoplasms are KIT-driven, and this prediction is not a sensible candidate for repurposing without further support.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) to allow a proper mechanistic cross-check
- The TGA Product Information, including approved indication, warnings and contraindications
- Preclinical evidence (for example mast cell line or KIT-driven models) showing a plausible effect
- Review of the sarcoma and dermatofibroma case reports before any fibroblastic-tumour hypothesis is pursued
- Consideration of fibroblastic neoplasm (L4) as a research question only, given its preclinical support but conflicting safety signal

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Esbriet (pirfenidone) prescribing information, Genentech, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2e8c3537-36d7-4de5-9b5c-7a624b9a9e6e) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

