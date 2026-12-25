---
layout: default
title: Sonidegib
parent: Model Prediction Only (L5)
nav_order: 684
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "Sonidegib"
predicted_indications: ["medulloblastoma with extensive nodularity", "xeroderma pigmentosum", "annular epidermolytic ichthyosis", "epidermolysis bullosa simplex with mottled pigmentation", "trichothiodystrophy photosensitive", "cutaneous adenocystic carcinoma", "benign neoplasm of sweat gland", "eccrine carcinoma", "obsolete cataract, microcephaly, failure to thrive, kyphoscoliosis syndrome"]
description: "Sonidegib: predicted new indication Medulloblastoma with extensive nodularity (evidence level L5). In Australia: 1 PBS item (1 currently listed)"
---

# Sonidegib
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

## Sonidegib: Medulloblastoma with extensive nodularity
{: .text-alpha }

## One-Sentence Summary

Sonidegib is an oral Hedgehog pathway inhibitor, originally used to treat basal cell carcinoma and related skin cancers.
The TxGNN model predicts it may be effective for **medulloblastoma with extensive nodularity**, with **6 clinical trials** and **20 publications** currently supporting this direction.
Most of this evidence relates to basal cell carcinoma (BCC), which overlaps with the approved use, so this is a narrow extension rather than a true repurposing.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Medulloblastoma with extensive nodularity |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 by the strict trial-phase definition (one completed randomised Phase 2 trial, no Phase 3 RCT). The data compiled for this report labels it L1 only if regulatory approval is treated as confirmatory evidence |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Proceed with Guardrails (restricted to BCC) |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for sonidegib: "Sonidegib is an inhibitor of the Hh pathway. Sonidegib binds to and inhibits Smoothened, a transmembrane protein involved in Hh signal transduction." ([DailyMed: Odomzo (sonidegib) prescribing information, Sun Pharmaceutical Industries, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=028312dc-d155-4fd5-8abd-6bb9f011d3cc), label version 2024-12-31; accessed 2026-11-19.) Based on known information, sonidegib is a Smoothened (SMO) receptor antagonist. It blocks the Hedgehog signalling pathway, which is aberrantly activated in the majority of basal cell carcinomas.

Other predictions were also generated. Only two have any supporting evidence:
- **Xeroderma pigmentosum**: a single 2026 case report of sonidegib for multiple BCCs in an XP patient. The benefit is indirect, through treating BCC rather than the underlying DNA repair defect.
- **Medulloblastoma with extensive nodularity**: biologically plausible, because SHH-subgroup medulloblastoma is driven by Hedgehog signalling. However, no trials or literature were found. Concerns include resistance from downstream mutations and growth-plate effects in children.

The remaining predictions (for example ichthyosis, epidermolysis bullosa simplex and benign sweat gland neoplasm) have no apparent mechanistic link and likely reflect network proximity to other skin conditions.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT01327053](https://clinicaltrials.gov/study/NCT01327053) | Phase 2 | Completed | 230 | Randomised, double-blind comparison of two sonidegib (LDE225) doses in locally advanced or metastatic BCC; efficacy and safety |
| [NCT05463757](https://clinicaltrials.gov/study/NCT05463757) | N/A | Recruiting | 80 | Dutch prospective registry of vismodegib and sonidegib in advanced and multiple BCC; real-world data |
| [NCT03534947](https://clinicaltrials.gov/study/NCT03534947) | Phase 2 | Completed | 16 | Pilot of 12 weeks of neoadjuvant sonidegib before surgery or imiquimod for BCC in cosmetically sensitive sites |
| [NCT02303041](https://clinicaltrials.gov/study/NCT02303041) | Phase 2 | Terminated | 10 | Pilot of sonidegib plus buparlisib in advanced BCC; terminated early, limited interpretability |
| [NCT04007744](https://clinicaltrials.gov/study/NCT04007744) | Phase 1 | Active, not recruiting | 36 | Sonidegib plus pembrolizumab in advanced solid tumours; dose-finding, not skin-cancer specific |
| [NCT01757327](https://clinicaltrials.gov/study/NCT01757327) | Phase 2 | Withdrawn | 0 | Sonidegib on disseminated tumour cells in early breast cancer; never enrolled, provides no evidence |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37604067](https://pubmed.ncbi.nlm.nih.gov/37604067/) | 2023 | Guideline | Eur J Cancer | Updated European consensus guideline on BCC diagnosis and treatment, classifying BCC as "easy-to-treat" or "difficult-to-treat" |
| [31288208](https://pubmed.ncbi.nlm.nih.gov/31288208/) | 2019 | Guideline | Eur J Cancer | Earlier European interdisciplinary BCC guideline |
| [26919418](https://pubmed.ncbi.nlm.nih.gov/26919418/) | 2016 | Review | Cell | Hedgehog pathway is aberrantly activated in most BCC; vismodegib and sonidegib are SMO inhibitors approved for locally advanced BCC |
| [26323341](https://pubmed.ncbi.nlm.nih.gov/26323341/) | 2015 | Review | Drugs | Sonidegib (Odomzo) first global approval profile; oral SMO antagonist |
| [33194718](https://pubmed.ncbi.nlm.nih.gov/33194718/) | 2020 | Review | Front Oncol | Sonidegib for advanced BCC |
| [33888008](https://pubmed.ncbi.nlm.nih.gov/33888008/) | 2021 | Review | Expert Opin Drug Saf | Expert opinion on sonidegib efficacy, safety and tolerability |
| [32759706](https://pubmed.ncbi.nlm.nih.gov/32759706/) | 2020 | Review | Int J Mol Sci | Comprehensive BCC review covering molecular features and resistance to systemic treatment |
| [39062023](https://pubmed.ncbi.nlm.nih.gov/39062023/) | 2024 | Review | Biomedicines | Advanced and metastatic non-melanoma skin cancer: risk factors and treatment options |
| [33725197](https://pubmed.ncbi.nlm.nih.gov/33725197/) | 2021 | Review | Curr Treat Options Oncol | Neoadjuvant approaches in non-melanoma skin cancer; Hedgehog inhibitors are very effective in locally advanced or multiple BCC |
| [41862093](https://pubmed.ncbi.nlm.nih.gov/41862093/) | 2026 | Case report | Actas Dermosifiliogr | Sonidegib for multiple BCCs in a patient with xeroderma pigmentosum (relevant to the rank 2 prediction) |

---

<!-- review:begin au-lt-20261225-sonidegib-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Sonidegib as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01327053](https://clinicaltrials.gov/study/NCT01327053) | A Phase II Study of Efficacy and Safety in Patients With Locally Advanced or Metastatic Basal Cell Carcinoma | Phase 2 | Completed | 230 | Novartis Investigative Site | 2011-06-29 – 2018-06-29 |
| [NCT01125800](https://clinicaltrials.gov/study/NCT01125800) | A Phase I Dose Finding and Safety Study of Oral LDE225 in Children and a Phase II Portion to Assess Preliminary Efficacy in Recurrent or Refractory MB | Phase 1/2 | Completed | 76 | Novartis Investigative Site | 2011-02 – 2014-10 |
| [NCT04402073](https://clinicaltrials.gov/study/NCT04402073) | Personalized Risk-Adapted Therapy in Post-Pubertal Patients With Newly-Diagnosed Medulloblastoma | Phase 2 | Terminated | 20 | Royal Adelaide Hospital · Princess Alexandra Hospital - University Of Queensland · Austin Health - Austin hospital and 7 more site(s) | 2022-11-11 – 2025-09-10 |
| [NCT03534947](https://clinicaltrials.gov/study/NCT03534947) | A Study to Evaluate Neoadjuvant Sonidegib Followed by Surgery or Imiquimod in the Management of Basal Cell Carcinoma | Phase 2 | Completed | 16 | Melanoma Institute Australia | 2019-07-23 – 2025-03-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-sonidegib-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11304Y | Odomzo | Sonidegib | Capsule 200 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-sonidegib-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Sonidegib the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 200 mg | 1 |
| Brand listed on the PBS | Odomzo | 1 |
| Ingredient(s) | Sonidegib | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-sonidegib-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (Hedgehog pathway / SMO inhibitor), not a conventional cytotoxic |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Creatine kinase (CK) and musculoskeletal symptoms (per the guardrails noted in the data compiled for this report); otherwise refer to the PI |
| Handling Protection | Please refer to the PI and local institutional policy for handling of oral anticancer agents |

---

## Safety Considerations

- **Drug Interactions**: 100 interactions were identified in the DDI screen. The first 20 reviewed include:
  - **Major**: aprepitant, dexamethasone, clarithromycin, clotrimazole, cobicistat
  - **Moderate**: cimetidine, metreleptin, miconazole, troglitazone, deferasirox
  - **Minor**: acid-suppressing agents (famotidine, ranitidine, nizatidine and the proton pump inhibitors omeprazole, esomeprazole, lansoprazole, dexlansoprazole, pantoprazole, rabeprazole)
- **Guardrails noted in the data compiled for this report**: monitor for musculoskeletal toxicity (CK elevation) and avoid use in pregnancy because of embryo-fetal toxicity. Irreversible growth-plate effects are a concern in paediatric patients.

Label warnings and contraindications were not available. Please refer to the TGA-approved Product Information (PI) for full safety information.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
A randomised, double-blind Phase 2 trial (n=230) and consensus guidelines support sonidegib in advanced BCC, and the drug appears in the PBS data compiled for this report (Odomzo capsules). This is a confirmation of an existing use rather than a new indication. It does not support use in non-BCC skin cancers, and the other predicted indications remain at Hold or research-question level.

<!-- review:begin au-lic-20261201s-sonidegib-1 -->

> **Review correction (2026-12-01)**: Originally stated: "and the drug is already marketed in Australia" Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-sonidegib-1 -->

**To proceed, the following is needed:**
- TGA Product Information warnings and contraindications (a blocking gap for safety screening)
- Detailed mechanism of action data
- The approved indication wording for ARTG 11304Y, to confirm the extent of overlap with BCC
- A restriction to BCC, with CK and musculoskeletal monitoring and pregnancy avoidance
- Prospective data before considering xeroderma pigmentosum or medulloblastoma. Both currently rest on a single case report or on no clinical evidence.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Odomzo (sonidegib) prescribing information, Sun Pharmaceutical Industries, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=028312dc-d155-4fd5-8abd-6bb9f011d3cc) |
| 2026-12-01 | „and the drug is already marketed in Australia“ → „and the drug appears in the PBS data compiled for this report (Odomzo capsules)“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

