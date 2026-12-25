---
layout: default
title: Fusidic Acid
parent: Model Prediction Only (L5)
nav_order: 324
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Fusidic acid"
predicted_indications: ["exposure keratitis", "non-human animal disease", "otitis externa", "postinfectious vasculitis", "post-bacterial disorder", "post-infectious syndrome", "infective urethral stricture", "Chagas cardiomyopathy", "infection-related hemolytic uremic syndrome", "parasitic eyelid infestation"]
description: "Fusidic Acid: predicted new indication Exposure keratitis (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Fusidic Acid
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

## Fusidic Acid: Exposure keratitis
{: .text-alpha }

## One-Sentence Summary

Fusidic acid is an antibiotic used mainly against Gram-positive bacterial infections, particularly Staphylococcus, and its original indications include skin, respiratory and urinary tract infections.
The TxGNN model predicts it may be effective for **exposure keratitis**, with **0 clinical trials** and **1 publication** (a case series on ocular Tsukamurella infections) linked to this prediction.
The evidence is indirect, and the high model score is not backed by clinical data.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Exposure keratitis |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Fusidic acid inhibits bacterial elongation factor G, which blocks protein synthesis. It is active mainly against Gram-positive organisms such as Staphylococcus. This description reflects the drug's generally known pharmacology. ChEMBL (EMBL-EBI) records the mechanism of action of fusidic acid as: Elongation factor G inhibitor ([ChEMBL CHEMBL374975 (fusidic acid): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL374975), CC BY-SA 3.0; accessed 2026-11-19.)

Exposure keratitis is a surface injury of the cornea caused by incomplete eyelid closure and drying. It can become secondarily infected. A Gram-positive antibacterial could in theory help in that secondary infection, but it would not treat the underlying exposure injury.

The only linked publication is a case series on ophthalmic Tsukamurella infections. This is an indirect and anecdotal connection. The very high TxGNN score is therefore not supported by clinical data, and the prediction should be treated as a hypothesis only.

**Other predictions.** The model's other top-ranked predictions are weaker still. Most are non-specific categories (for example, non-human animal disease, post-infectious syndrome, post-bacterial disorder) or conditions where an antibacterial has no clear role (for example, Chagas cardiomyopathy, parasitic eyelid infestation, postinfectious vasculitis, infective urethral stricture and infection-related haemolytic uraemic syndrome). The one biologically plausible alternative is **otitis externa**, where Staphylococcus aureus (including MRSA) is a common pathogen. It is classed as a research question, with only microbiology and resistance surveys (mostly in dogs) and two human discharging-ear bacteriology studies behind it.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31246677](https://pubmed.ncbi.nlm.nih.gov/31246677/) | 2019 | Case series | Cornea | Largest case series of Tsukamurella-associated ophthalmic infections, including the first report of ocular implant infection after enucleation. It describes clinical spectrum, risk factors, treatment and outcome, but does not show efficacy of fusidic acid for exposure keratitis. |

---

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2312Q | Fucidin | Fusidate | Tablet containing sodium fusidate 250 mg | Valid |
| 10782L | Fucidin | Fusidate | Tablet containing sodium fusidate 250 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-fusidic_acid-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Fusidic Acid the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing sodium fusidate 250 mg | 2 |
| Brand listed on the PBS | Fucidin | 2 |
| Ingredient(s) | Fusidate | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-fusidic_acid-1 -->

## Safety Considerations

The data compiled for this report did not include label warnings, contraindications or drug interaction information (the drug interaction query returned no results).

The knowledge graph links fusidic acid with a number of conditions as possible contraindications. These are not label text and should be verified. Examples include:

- **Hepatic and renal:** liver failure, liver disease, kidney disease, gallbladder disease
- **Metabolic:** diabetes mellitus, diabetic ketoacidosis, potassium deficiency, hypercalcaemia, nephrocalcinosis, phosphorus metabolism disorders
- **Cardiac:** atrial fibrillation, atrioventricular block, Adams-Stokes syndrome, Wolff-Parkinson-White syndrome
- **Neuromuscular and respiratory:** myasthenia gravis, neuromuscular junction disease, respiratory failure
- **Gastrointestinal:** *Clostridium difficile* colitis, colitis, necrotising enterocolitis
- **Ocular:** glaucoma, ocular hypertension, herpes simplex keratitis, conjunctivitis, eye infections

Several of these ocular entries are relevant to the predicted eye indication and need careful review. Please refer to the TGA-approved Product Information (PI) for authoritative safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone, supported by a single indirect case series and no registered trials. The mechanism may plausibly help with secondary Gram-positive infection, but not with exposure keratitis itself. The Australian product is an oral tablet, which does not match the topical route normally needed for corneal conditions.

**To proceed, the following is needed:**
- The TGA-approved Product Information, including warnings, contraindications and approved indications, to complete the safety screen
- Confirmed mechanism of action data from DrugBank
- Evidence that fusidic acid benefits exposure keratitis or its secondary infection, such as a case-control study or an early-phase trial
- Assessment of route compatibility, since an ophthalmic formulation would be required and none is listed in the data
- If pursuing otitis externa instead, local Staphylococcus resistance data and human clinical studies

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-20 | "Detailed mechanism of action data was not available in the data compiled for this report, so this description reflects the drug's generally known pharmacology" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [ChEMBL CHEMBL374975 (fusidic acid): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL374975) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

