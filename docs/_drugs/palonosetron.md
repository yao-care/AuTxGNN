---
layout: default
title: Palonosetron
parent: Model Prediction Only (L5)
nav_order: 544
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Palonosetron: predicted new indication Migraine disorder (evidence level L5). Approved use: Not recorded in the data compiled for this report (the registered Aus…"
monitor_inn: "Palonosetron"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "atrophoderma vermiculata", "ulerythema ophryogenesis"]
---

# Palonosetron
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Palonosetron: From Chemotherapy-Induced Nausea and Vomiting to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Palonosetron is a 5-HT3 receptor antagonist, a class of antiemetic used to prevent nausea and vomiting, and it is marketed in Australia as an injection.
The TxGNN model predicts it may be effective for **migraine disorder**, but **no clinical trials** and only **1 case report** (describing palonosetron *causing* migraine-type headache) are linked to this prediction.
The evidence is model prediction only and does not currently support therapeutic use.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the data compiled for this report (the registered Australian entry has no indication text). Literature identifies the established use as prevention of chemotherapy-induced nausea and vomiting (CINV) |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9974 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (6 of 6 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 6 (valid: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for palonosetron: "Palonosetron is a 5-HT 3 receptor antagonist with a strong binding affinity for this receptor and little or no affinity for other receptors. Cancer chemotherapy may be associated with a high incidence of nausea and vomiting, particularly when certain agents, such as cisplatin, are used." ([DailyMed: Posfrea (palonosetron) prescribing information, Avyxa Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=13a201ba-c86d-48c5-a0e1-a3e0b4e6a2a7), label version 2025-04-29; accessed 2026-11-19.) Based on known information, palonosetron is a second-generation 5-HT3 receptor antagonist. Its efficacy in preventing chemotherapy-induced nausea and vomiting has been shown in phase 3 trials, and mechanistically it may be applicable to migraine, which involves serotonin signalling and prominent nausea.

The TxGNN score is very high (0.9974), but this should be read cautiously. The only linked publication reports palonosetron *inducing* migraine-type headache, which is a safety signal in the opposite direction to benefit. 5-HT3 antagonists have a plausible but unproven role in migraine and nausea pathways, and no clinical evidence supports palonosetron for migraine treatment or prevention.

Other predictions from the model (for example migraine with brainstem aura, trigeminal autonomic cephalalgia, headache disorder, glaucoma, sciatic neuropathy, and rare skin disorders) also have no supporting trials. Most appear to be TxGNN model (deep learning) artefacts, likely driven by proximity to the migraine node.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [21132477](https://pubmed.ncbi.nlm.nih.gov/21132477/) | 2011 | Case report | Can J Anaesth | Palonosetron-induced migraine-type headache (an adverse effect, not a benefit) |

For the broader headache-related prediction, the linked publications are CINV studies in which headache was reported as an adverse event, not studies of headache treatment. They are not evidence of efficacy in migraine.

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 5295Q | Palonosetron Dr.Reddy''s | Palonosetron | Injection 250 micrograms (as hydrochloride) in 5 mL | Valid |
| 5853C | Palonosetron Dr.Reddy's | Palonosetron | Injection 250 micrograms (as hydrochloride) in 5 mL | Valid |
| 10714X | Akynzeo | Netupitant + palonosetron | Capsule containing netupitant 300 mg with palonosetron 500 microgram (as hydrochloride) | Valid |
| 10731T | Akynzeo | Netupitant + palonosetron | Capsule containing netupitant 300 mg with palonosetron 500 microgram (as hydrochloride) | Valid |
| 13640X | Akynzeo IV | Fosnetupitant + palonosetron | Solution concentrate for I.V. infusion containing fosnetupitant 235 mg (as chloride hydrochloride) and palonosetron 250… | Valid |
| 13650K | Akynzeo IV | Fosnetupitant + palonosetron | Solution concentrate for I.V. infusion containing fosnetupitant 235 mg (as chloride hydrochloride) and palonosetron 250… | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-palonosetron-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Palonosetron the data hold 6 PBS item(s): 6 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Injection 250 micrograms (as hydrochloride) in 5 mL | 2 |
| Form and strength | Capsule containing netupitant 300 mg with palonosetron 500 microgram (as hydrochloride) | 2 |
| Form and strength | Solution concentrate for I.V. infusion containing fosnetupitant 235 mg (as chloride hydrochloride) and palonosetron 250 microgram (as hydrochloride) | 2 |
| Brand listed on the PBS | Akynzeo | 2 |
| Brand listed on the PBS | Akynzeo IV | 2 |
| Brand listed on the PBS | Palonosetron Dr.Reddy''s | 1 |
| Brand listed on the PBS | Palonosetron Dr.Reddy's | 1 |
| Ingredient(s) | Palonosetron | 2 |
| Ingredient(s) | Netupitant + palonosetron | 2 |
| Ingredient(s) | Fosnetupitant + palonosetron | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 6 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-palonosetron-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction screen returned 100 interacting drugs (the first 20 were reviewed). Major-level interactions include:
  - Opioids and related analgesics: fentanyl, alfentanil, tramadol, dextromethorphan
  - Triptans: sumatriptan, almotriptan
  - QT-prolonging or cardiac drugs: amiodarone, amisulpride, amitriptyline, anagrelide
  - Moderate-level interactions include abiraterone, dihydrocodeine, codeine, famotidine, formoterol, adenosine, salbutamol, alfuzosin, propofol and loperamide.
- **Relevant to this prediction**: Triptans, the standard acute migraine treatments, appear among the major interactions, which would matter in any migraine use. A 2026 review also highlights QT prolongation as a class concern for antiemetics (PMID 42748473).

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on a model score alone (evidence level L5). The only linked literature describes palonosetron causing migraine-type headache, which argues against benefit. There are no trials, and no mechanistic data are available.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) and a clear mechanistic rationale for migraine
- The TGA Product Information, to complete warnings, contraindications and the approved indication
- Preclinical or early clinical evidence of efficacy in migraine that addresses the reported headache signal
- A review of interaction risk with triptans and QT-prolonging drugs

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Posfrea (palonosetron) prescribing information, Avyxa Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=13a201ba-c86d-48c5-a0e1-a3e0b4e6a2a7) |
| 2026-12-25 | PBS listing facts for Australia (counted over 6 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

