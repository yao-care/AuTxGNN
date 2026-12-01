---
layout: default
title: Chlorambucil
parent: Model Prediction Only (L5)
nav_order: 151
evidence_level: L5
indication_count: 5
monitor_inn: "Chlorambucil"
predicted_indications: ["ALK-positive large B-cell lymphoma", "primary pulmonary lymphoma", "well-differentiated fetal adenocarcinoma of the lung", "pulmonary blastoma", "small cell lung carcinoma"]
last_modified_at: 2026-11-24
description: "Chlorambucil: predicted new indication ALK-positive large B-cell lymphoma (evidence level L5). In Australia: 1 PBS item (1 currently listed)"
---

# Chlorambucil
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Chlorambucil: ALK-positive large B-cell lymphoma
{: .text-alpha }

## One-Sentence Summary

Chlorambucil is an oral alkylating agent that appears in the PBS data compiled for this report as a 2 mg tablet (Leukeran).
There are **no registered clinical trials** and **1 publication** (a 2003 review) for this exact subtype, so support is indirect only.

<!-- review:begin au-lic-20261201s-chlorambucil-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Chlorambucil is an oral alkylating agent that is marketed in Australia as a 2 mg tablet." Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-chlorambucil-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | ALK-positive large B-cell lymphoma |
| TxGNN Prediction Score | 0.9961 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for chlorambucil: "Chlorambucil, an aromatic nitrogen mustard derivative, is an alkylating agent. Chlorambucil interferes with DNA replication and induces cellular apoptosis via the accumulation of cytosolic p53 and subsequent activation of Bax, an apoptosis promoter." ([DailyMed: Leukeran (chlorambucil) prescribing information, Waylis Therapeutics LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=58a3c995-5ad6-465d-8437-5970c9088213), label version 2025-01-08; accessed 2026-11-19.) Chlorambucil is a nitrogen mustard-type alkylating agent, a class that damages DNA in dividing cells, and this class has long been used in B-cell lymphoproliferative disorders.

The predicted disease is a molecular subtype (unmutated immunoglobulin gene, pre-germinal centre type) of chronic lymphocytic leukemia/small lymphocytic lymphoma (CLL/SLL). Mechanistically, a drug active in CLL/SLL would be expected to act on this subtype too. The very high score probably reflects closeness to the parent disease rather than subtype-specific evidence. The prediction is therefore better viewed as a subtype of an established disease family than as a true repurposing candidate.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [12577769](https://pubmed.ncbi.nlm.nih.gov/12577769/) | 2003 | Review | Nederlands tijdschrift voor geneeskunde | Describes two CLL subtypes (pre-germinal centre type with unmutated immunoglobulin genes) and argues for a risk-adapted approach. It does not test chlorambucil in this subtype. |

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1163F | Leukeran | Chlorambucil | Tablet 2 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (alkylating agent, nitrogen mustard class) |
| Myelosuppression Risk | High (bone marrow suppression is a recognised dose-related effect) |
| Emetogenicity Classification | Low |
| Monitoring Items | Full blood count with differential, liver and renal function |
| Handling Protection | Must follow cytotoxic drug handling regulations |

Please also refer to the Product Information (PI) warnings and precautions.

## Safety Considerations

- **Drug Interactions** (100 interactions were recorded; selected examples by severity):
  - Major: deferiprone, samarium (153Sm) lexidronam
  - Moderate: amphotericin B (including lipid complex, cholesteryl sulfate and liposomal forms), palifermin, strontium chloride Sr-89, mercaptopurine, roflumilast, chloramphenicol
  - Minor: levofloxacin
- **Conditions flagged for caution in the data compiled for this report** (not taken from label text): epilepsy, cytopenias (thrombocytopenia, neutropenia, leukopenia, lymphopenia, anaemia, agranulocytosis), nephrotic syndrome, interstitial lung disease and pulmonary fibrosis, drug-induced liver injury, and acute leukaemia.

Please refer to the TGA-approved Product Information (PI) for the authoritative warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No cited study directly tests chlorambucil in this subtype, so the evidence level is L5 (model prediction only). The single publication is a general review. The subtype sits inside a disease family where chlorambucil is already used, so the question is more one of clinical positioning than of new repurposing.

**To proceed, the following is needed:**
- Subtype-specific clinical data (for example, outcomes by immunoglobulin gene mutation status in patients treated with chlorambucil)
- Comparison with current standard CLL/SLL therapies, since newer targeted agents have largely replaced chlorambucil in many settings
- Mechanism of action data
- Warnings and contraindications from the TGA Product Information, followed by a safety review

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Leukeran (chlorambucil) prescribing information, Waylis Therapeutics LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=58a3c995-5ad6-465d-8437-5970c9088213) |
| 2026-12-01 | „Chlorambucil is an oral alkylating agent that is marketed in Australia as a 2 mg tablet.“ → „Chlorambucil is an oral alkylating agent that appears in the PBS data compiled for this re…“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

