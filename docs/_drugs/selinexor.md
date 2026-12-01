---
layout: default
title: Selinexor
parent: Model Prediction Only (L5)
nav_order: 665
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Selinexor: predicted new indication Drug-induced osteoporosis (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Selinexor"
predicted_indications: ["drug-induced osteoporosis"]
---

# Selinexor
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

## Selinexor: From an Unspecified Original Indication to Drug-Induced Osteoporosis
{: .text-alpha }

## One-Sentence Summary

Selinexor (Xpovio) is an oral inhibitor of exportin-1 (XPO1) that is marketed in Australia. The approved indication text was not available in the data compiled for this report.
The TxGNN model ranks **drug-induced osteoporosis** as its top prediction, but **no clinical trials and no publications** support it.
The evidence is model prediction only, so the recommendation is **Hold**.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report |
| Predicted New Indication | Drug-induced osteoporosis |
| TxGNN Prediction Score | 0.9922 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (6 of 6 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 6 (valid: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for selinexor: "In nonclinical studies, selinexor reversibly inhibits nuclear export of tumor suppressor proteins (TSPs), growth regulators, and mRNAs of oncogenic proteins by blocking exportin 1 (XPO1). XPO1 inhibition by selinexor leads to accumulation of TSPs in the nucleus and reductions in several oncoproteins, such as c-myc and cyclin D1, cell cycle arrest, and apoptosis of cancer cells." ([DailyMed: Xpovio (selinexor) prescribing information, Karyopharm Therapeutics Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f6dd2682-75a6-4863-90a8-a3197f6f78a8), label version 2026-05-12; accessed 2026-11-19.) Selinexor is known as an XPO1 (exportin-1, also called CRM1) inhibitor. It blocks nuclear export of tumour-suppressor proteins and has been developed as an anticancer agent, mainly in haematological malignancies.

No established mechanistic link between XPO1 inhibition and bone metabolism or drug-induced osteoporosis is supported by the data. The high TxGNN score (0.9922) is not corroborated by any trial or publication. It should be treated as a hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered for drug-induced osteoporosis.

## Literature Evidence

Currently no related literature available for drug-induced osteoporosis.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 13085Q | Xpovio | Selinexor | Tablet 20 mg | Valid |
| 13086R | Xpovio | Selinexor | Tablet 20 mg | Valid |
| 13099K | Xpovio | Selinexor | Tablet 20 mg | Valid |
| 13103P | Xpovio | Selinexor | Tablet 20 mg | Valid |
| 13104Q | Xpovio | Selinexor | Tablet 20 mg | Valid |
| 13105R | Xpovio | Selinexor | Tablet 20 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the table above are single-ingredient selinexor tablets (Xpovio); the table shows the current PBS Schedule status of each. Note that the licence number was supplied in this format and could not be verified against the register.

<!-- review:begin au-lic-20261201s-selinexor-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The licence is a valid single-ingredient product." Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-selinexor-1 -->

## Cytotoxicity

Selinexor is an anticancer agent, but the compiled data contain no cytotoxicity details. Please refer to the Product Information (PI) warnings and precautions. Selinexor is an XPO1 inhibitor (targeted therapy), not a conventional cytotoxic, so handling and monitoring requirements should be confirmed in the PI.

## Safety Considerations

No label warnings or contraindications were available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for safety information.

**Drug interactions:** 81 interactions were identified in the DDInter database. Examples of those flagged **Major** include:
- Deferiprone
- Samarium (153Sm) lexidronam
- Adalimumab
- Baricitinib
- Certolizumab pegol
- Cladribine
- Clozapine

Examples flagged **Moderate** include strontium chloride Sr-89, roflumilast, chloramphenicol, zidovudine, azathioprine, anakinra and several vaccines. Many of the listed agents are immunosuppressive or myelosuppressive, so concurrent use needs careful review. Only 20 of the 81 interactions were visible in the data.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model score alone. There are no trials or publications for drug-induced osteoporosis, and no plausible mechanistic link to bone metabolism is supported by the data. A key safety data gap (label warnings and contraindications) also remains unresolved.

**To proceed, the following is needed:**
- The approved indication text and Product Information (warnings and contraindications) for Xpovio, from the TGA/PBS sources
- Mechanism of action data (e.g. from DrugBank)
- Preclinical or mechanistic evidence linking XPO1 inhibition to bone metabolism
- A targeted literature search for selinexor and bone effects or osteoporosis
- A benefit-risk review given the drug's toxicity profile and the large number of interactions
- Consideration of better-supported alternative indications (for example, further evaluation of the lung carcinoma trial data) before investing in this prediction

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Xpovio (selinexor) prescribing information, Karyopharm Therapeutics Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f6dd2682-75a6-4863-90a8-a3197f6f78a8) |
| 2026-12-01 | „The licence is a valid single-ingredient product.“ → „The PBS items in the table above are single-ingredient selinexor tablets (Xpovio); the tab…“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

