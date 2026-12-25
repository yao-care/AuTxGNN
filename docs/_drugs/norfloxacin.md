---
layout: default
title: Norfloxacin
parent: Model Prediction Only (L5)
nav_order: 511
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Norfloxacin"
predicted_indications: ["hyperamylasemia", "polyclonal hyperviscosity syndrome", "congenital analbuminemia", "blood group incompatibility", "punctate epithelial keratoconjunctivitis", "premalignant hematological system disease", "diffuse scleroderma", "monoclonal gammopathy", "hematological disease associated with an acquired peripheral neuropathy", "septicemic plague"]
description: "Norfloxacin: predicted new indication Hyperamylasemia (evidence level L5). In Australia: 1 PBS item (1 currently listed)"
---

# Norfloxacin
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

## Norfloxacin: Hyperamylasemia
{: .text-alpha }

## One-Sentence Summary

Norfloxacin is a fluoroquinolone antibiotic originally used for urinary tract infections and other bacterial infections, including gastrointestinal infections such as dysentery and diarrhoeal disease.
The TxGNN model predicts it may be effective for **hyperamylasemia** with a very high score, but **no clinical trials and no publications** support this prediction.
It is a model-generated signal only: the score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hyperamylasemia |
| TxGNN Prediction Score | 0.9970 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of norfloxacin as: Topoisomerase IV inhibitor; Bacterial DNA gyrase inhibitor ([ChEMBL CHEMBL9 (norfloxacin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL9), CC BY-SA 3.0; accessed 2026-11-19.) From general pharmacology, norfloxacin is a fluoroquinolone antibacterial that inhibits bacterial DNA gyrase and topoisomerase IV. Its efficacy in urinary tract and gastrointestinal bacterial infections is established.

Hyperamylasemia is a laboratory finding with varied causes (pancreatic, salivary and renal). No antibacterial mechanism plausibly treats it, and no link to norfloxacin's original indications could be identified. The high TxGNN score (0.9970) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

For context, the other predicted indications reviewed were also weak. Most had no supporting data at all. The only biologically plausible candidate was **septicaemic plague** (rank 10), where *Yersinia pestis* is susceptible to fluoroquinolones. However, support is limited to animal and in vitro studies, and better-established agents exist.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for hyperamylasemia.

---

<!-- review:begin au-lt-20261225-norfloxacin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Norfloxacin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00163982](https://clinicaltrials.gov/study/NCT00163982) | Vasoactive Peptides in Portal Pressure | N/A | Unknown | – | Alfred Hospital | – |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-norfloxacin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 3010K | APO-Norfloxacin | Norfloxacin | Tablet 400 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-norfloxacin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Norfloxacin the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 400 mg | 1 |
| Brand listed on the PBS | APO-Norfloxacin | 1 |
| Ingredient(s) | Norfloxacin | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-norfloxacin-1 -->

## Safety Considerations

**Contraindication-related disease associations (knowledge graph, not label text):**
The knowledge graph links norfloxacin to contraindications or cautions in the following groups of conditions:
- **Cardiac rhythm:** long QT syndrome, familial long QT syndrome, torsades de pointes
- **Hepatic and renal:** liver failure, liver disease, cirrhosis, gallbladder disease, kidney disease
- **Neurological and psychiatric:** epilepsy, peripheral neuropathy, peripheral nervous system disease, anxiety disorder, psychotic and schizoaffective disorders, mental disorder
- **Musculoskeletal:** tendinitis, periarthritis, rhabdomyolysis
- **Metabolic and haematological:** diabetes mellitus, diabetic ketoacidosis, potassium deficiency, thrombocytopenia, anaemia

**Drug interactions:** 100 interactions were identified. Examples of **Major** interactions:
- Corticosteroids: hydrocortisone, dexamethasone, betamethasone, triamcinolone (tendon injury risk)
- Bupropion
- Chlorpropamide (blood glucose disturbance)

Examples of **Moderate** interactions:
- Antidiabetic agents: metformin, pioglitazone, acarbose, alogliptin, canagliflozin, albiglutide
- Calcium-containing products: calcium acetate, calcium phosphate
- Others: famotidine, loperamide, acetylsalicylic acid, balsalazide, bisacodyl, potassium citrate

Please refer to the TGA-approved Product Information (PI) for official warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no clinical, literature or mechanistic support, and the score appears to be a model artefact. Norfloxacin also carries notable safety concerns (QT prolongation, tendon, neurological and glucose effects) that make speculative use unattractive.

**To proceed, the following is needed:**
- A plausible mechanistic hypothesis linking norfloxacin to hyperamylasemia, which currently does not exist
- Mechanism of action data and the TGA Product Information for APO-Norfloxacin
- If a repurposing direction is still wanted, consider re-evaluating **septicaemic plague**, where the antibacterial rationale is biologically plausible. This would need norfloxacin-specific data compared against better-established agents.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL9 (norfloxacin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL9) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

