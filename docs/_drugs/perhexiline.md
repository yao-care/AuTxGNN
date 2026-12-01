---
layout: default
title: Perhexiline
parent: Model Prediction Only (L5)
nav_order: 560
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Perhexiline: predicted new indication Migraine disorder (evidence level L5). Approved use: Not recorded in the Australian licence data (historically used as an…"
monitor_inn: "Perhexiline"
predicted_indications: ["migraine disorder"]
---

# Perhexiline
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

## Perhexiline: From Cardiovascular Use (Original Indication Not Recorded) to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Perhexiline is an oral metabolic agent historically used as an antianginal. The Australian licence data compiled for this report do not record an approved indication.
The TxGNN model predicts it may be effective for **migraine disorder**, but there are currently **0 clinical trials** and **0 publications** supporting this direction. The prediction is based on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the Australian licence data (historically used as an antianginal agent) |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9904 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of perhexiline as: Carnitine O-palmitoyltransferase 1, muscle isoform inhibitor; Carnitine palmitoyltransferase 2 inhibitor; Serine/threonine-protein kinase mTOR inhibitor ([ChEMBL CHEMBL1334033 (perhexiline maleate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1334033), CC BY-SA 3.0; accessed 2026-12-01.) From general pharmacological knowledge, perhexiline inhibits carnitine palmitoyltransferase (CPT-1/CPT-2). This shifts myocardial energy metabolism from fatty acids towards glucose, which is why it was used for angina.

A link between this mechanism and migraine is speculative. Possible angles include altered neuronal energy metabolism or calcium-channel-related effects, but the data compiled for this report do not substantiate either. The high TxGNN score (0.9904) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1822X | Pexsig | Perhexiline | Tablet containing perhexiline maleate 100 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

## Safety Considerations

Please refer to the TGA-approved Product Information (PI) for safety information.

Perhexiline has a narrow therapeutic index, and hepatotoxicity and neuropathy are recognised risks. These are general pharmacological considerations that were not supplied in the compiled data, and they would weigh heavily in any repurposing decision. No drug interaction records were found in the data compiled.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The migraine prediction rests solely on a model score (L5), with no supporting trials, literature or established mechanistic link. Combined with perhexiline's narrow therapeutic index and toxicity concerns, there is currently no basis to advance.

**To proceed, the following is needed:**
- Mechanistic evidence linking CPT inhibition or metabolic modulation to migraine pathophysiology
- Preclinical or early-phase clinical data in migraine
- The approved indication and full safety information (warnings, contraindications, interactions) from the TGA Product Information
- A risk-benefit assessment, including therapeutic drug monitoring requirements, for a non-cardiac indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1334033 (perhexiline maleate): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1334033) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

