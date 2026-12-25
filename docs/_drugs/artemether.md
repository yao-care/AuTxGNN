---
layout: default
title: Artemether
parent: Model Prediction Only (L5)
nav_order: 61
evidence_level: L5
indication_count: 8
monitor_inn: "artemether"
predicted_indications: ["acquired angioedema", "angioedema", "hereditary angioedema", "nephrogenic syndrome of inappropriate antidiuresis", "acute contagious conjunctivitis", "scleroderma (disease)", "conjunctivitis", "renin-angiotensin-aldosterone system-blocker-induced angioedema"]
last_modified_at: 2026-11-24
description: "Artemether: predicted new indication acquired angioedema (evidence level L5). In Australia: 1 PBS item (1 currently listed)"
---

# Artemether
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Artemether: Artemisinin-class antimalarial → acquired angioedema
{: .text-alpha }

## One-Sentence Summary

Artemether is an artemisinin-class antimalarial. The TxGNN model predicts it may be relevant to **acquired angioedema**, but the data compiled for this report contain **0 clinical trials** and **0 publications** supporting this prediction, so it is a computational prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | acquired angioedema |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of artemether as: Ferriprotoporphyrin IX inhibitor ([ChEMBL CHEMBL566534 (artemether): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL566534), CC BY-SA 3.0; accessed 2026-11-19.) Artemether belongs to the artemisinin class, whose activity is generally linked to activation of an endoperoxide bridge by haem or iron.

Acquired angioedema is mainly driven by bradykinin or mast-cell pathways. No established mechanistic link between artemether and these pathways is documented. Some indirect speculation exists about anti-inflammatory or immunomodulatory effects of artemisinins, but this has not been tested for angioedema. The high score reflects a computational prediction and cannot be cross-checked against the original mechanism of action, which is unavailable.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin au-lt-20261225-artemether-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Artemether as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT06294912](https://clinicaltrials.gov/study/NCT06294912) | A Study to Evaluate Antimalarial Activity and Safety of MK-7602 in Healthy Adults (MK-7602-003) | Phase 1 | Completed | 16 | USC Clinical Trials Brisbane (South Bank) ( Site 0001) | 2024-04-18 – 2025-01-06 |
| [NCT02223871](https://clinicaltrials.gov/study/NCT02223871) | Effect of ACT-451840 Against Early Plasmodium Falciparum Blood Stage Infection in Healthy Subjects | Phase 1 | Completed | 8 | Q-Pharm Clinics | 2014-06 – 2014-07 |
| [NCT04456634](https://clinicaltrials.gov/study/NCT04456634) | Assess Safety, Tolerability, Pharmacokinetic and Pharmacodynamic Profile of Ruxolitinib With Artemether-lumefantrine | Phase 1 | Completed | 8 | Nucleus Network Brisbane | 2020-09-10 – 2020-11-17 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-artemether-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 9498X | Riamet | Artemether + lumefantrine | Tablet 20 mg-120 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-artemether-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Artemether the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 20 mg-120 mg | 1 |
| Brand listed on the PBS | Riamet | 1 |
| Ingredient(s) | Artemether + lumefantrine | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-artemether-1 -->

## Cytotoxicity

Artemether is an antimalarial, not an antineoplastic agent, so this section does not apply.

## Safety Considerations

- **Contraindication-related conditions flagged in the data compiled for this report:** long QT syndrome, familial long QT syndrome, torsades de pointes and potassium deficiency disease. These are not taken from label text and should be verified against the Product Information (PI).
- **Drug Interactions:** 95 interactions were recorded. Major-level examples include clarithromycin, cobicistat, amprenavir, apalutamide, atazanavir and boceprevir. Moderate-level examples include dexamethasone, miconazole, troglitazone, deferasirox, bexarotene and bosentan.

Please also refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or publications and no plausible mechanistic link to bradykinin- or mast-cell-driven angioedema. Evidence is at L5 (model prediction only). The cardiac (QT) and interaction profile adds further caution.

**To proceed, the following is needed:**
- Mechanism of action data for artemether
- Preclinical or mechanistic studies linking artemether to angioedema pathways
- Any clinical or observational evidence directly studying angioedema
- Review of TGA Product Information warnings and contraindications, particularly QT-related risks

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL566534 (artemether): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL566534) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

