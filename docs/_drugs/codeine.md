---
layout: default
title: Codeine
parent: Model Prediction Only (L5)
nav_order: 182
evidence_level: L5
indication_count: 3
monitor_inn: "Codeine"
predicted_indications: ["nasal cavity disease", "trigeminal autonomic cephalalgia", "allergic urticaria"]
last_modified_at: 2026-11-24
description: "Codeine: predicted new indication nasal cavity disease (evidence level L5). In Australia: 12 PBS items (12 currently listed)"
---

# Codeine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Codeine: opioid analgesic and antitussive → nasal cavity disease
{: .text-alpha }

## One-Sentence Summary

Codeine is an opioid medicine marketed in Australia as a single-ingredient tablet. The TxGNN model predicts it may be relevant to **nasal cavity disease**, but the data compiled for this report contain **no clinical trials** and only **1 publication**, which is a case report describing a drug-related complication rather than a benefit.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | nasal cavity disease |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (12 of 12 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 12 (valid: 12) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for codeine: "Codeine sulfate is an opioid agonist relatively selective for the mu-opioid receptor, but with a much weaker affinity than morphine. The analgesic properties of codeine have been speculated to come from its conversion to morphine, although the exact mechanism of analgesic action remains unknown." ([DailyMed: codeine sulfate prescribing information, Lannett Company, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5819bdf7-300e-45b8-8f3a-447b53656293), label version 2026-01-16; accessed 2026-11-19.) Codeine is a well-known opioid, and the mechanistic link to nasal cavity disease cannot be established from the available information.

The only publication is a case report of a rhinolith (a stone in the nose) that formed around a hardened mixture of codeine and opium in an impacted foreign body. This describes a complication linked to the drug, not a therapeutic effect. The high TxGNN score most likely reflects the model's pattern-based proximity to related upper-airway conditions rather than a plausible new mechanism. The prediction should be treated as a hypothesis only.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17315836](https://pubmed.ncbi.nlm.nih.gov/17315836/) | 2007 | Case report | Ear, Nose & Throat Journal | A 21-year-old man with long-standing nasal obstruction and foul-smelling discharge had a rhinolith formed around an impacted foreign body, a hardened codeine and opium mixture. This is a complication, not a treatment effect. |

This publication does not study codeine as a treatment for nasal cavity disease, so it does not provide direct supporting evidence for the predicted use.

<!-- review:begin au-lt-20261225-codeine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Codeine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00147355](https://clinicaltrials.gov/study/NCT00147355) | Toxicity Substudy of Evaluation of Subcutaneous Proleukin in a Randomised International Trial (ESPRIT): TOXIL-2 Substudy | Phase 3 | Terminated | 28 | St. Vincent's Hospital · AIDS Medical Unit · Cairns Base Hospital and 4 more site(s) | 2005-11 – 2008-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-codeine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 191C | – | Codeine Phosphate (may only be prescribed in linctuses, mixtures or mixtures for children) | – | Valid |
| 1214X | Aspen Pharmacare Australia Pty Ltd | Codeine | Tablet containing codeine phosphate hemihydrate 30 mg | Valid |
| 1215Y | Paracetamol/Codeine GH 500/30 | Paracetamol + codeine | Tablet containing codeine phosphate hemihydrate 30 mg with paracetamol 500 mg | Valid |
| 3316M | Paracetamol/Codeine GH 500/30 | Paracetamol + codeine | Tablet containing codeine phosphate hemihydrate 30 mg with paracetamol 500 mg | Valid |
| 4275B | Panamax Co. 40 | Paracetamol + codeine | Tablet containing codeine phosphate hemihydrate 8 mg with paracetamol 500 mg | Valid |
| 4286N | Aspalgin 40 | Aspirin + codeine | Tablet containing codeine phosphate hemihydrate 8 mg with aspirin 300 mg | Valid |
| 5063L | Aspen Pharmacare Australia Pty Ltd | Codeine | Tablet containing codeine phosphate hemihydrate 30 mg | Valid |
| 7530H | – | Codeine | – | Valid |
| 12022R | Paracetamol/Codeine GH 500/30 | Paracetamol + codeine | Tablet containing codeine phosphate hemihydrate 30 mg with paracetamol 500 mg | Valid |
| 12054K | Aspen Pharmacare Australia Pty Ltd | Codeine | Tablet containing codeine phosphate hemihydrate 30 mg | Valid |
| 12065B | Aspen Pharmacare Australia Pty Ltd | Codeine | Tablet containing codeine phosphate hemihydrate 30 mg | Valid |
| 12066C | Paracetamol/Codeine GH 500/30 | Paracetamol + codeine | Tablet containing codeine phosphate hemihydrate 30 mg with paracetamol 500 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The codeine PBS items in the data compiled for this report are single-ingredient codeine items and combinations (paracetamol with codeine, aspirin with codeine); the table above shows the current PBS Schedule status of each.

<!-- review:begin au-lic-20261117-codeine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Both licences are single-ingredient and currently valid." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-codeine-1 -->

<!-- review:begin au-lf-20261225-codeine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Codeine the data hold 12 PBS item(s): 12 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing codeine phosphate hemihydrate 30 mg | 4 |
| Form and strength | Tablet containing codeine phosphate hemihydrate 30 mg with paracetamol 500 mg | 4 |
| Form and strength | Tablet containing codeine phosphate hemihydrate 8 mg with paracetamol 500 mg | 1 |
| Form and strength | Tablet containing codeine phosphate hemihydrate 8 mg with aspirin 300 mg | 1 |
| Brand listed on the PBS | Aspen Pharmacare Australia Pty Ltd | 4 |
| Brand listed on the PBS | Paracetamol/Codeine GH 500/30 | 4 |
| Brand listed on the PBS | Panamax Co. 40 | 1 |
| Brand listed on the PBS | Aspalgin 40 | 1 |
| Ingredient(s) | Codeine | 5 |
| Ingredient(s) | Paracetamol + codeine | 5 |
| Ingredient(s) | Codeine Phosphate (may only be prescribed in linctuses, mixtures or mixtures for children) | 1 |
| Ingredient(s) | Aspirin + codeine | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 12 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-codeine-1 -->

## Safety Considerations

- **Drug Interactions**: Interaction screening returned 100 records. Major-level interactions in the listed sample include **alvimopan** and **bupropion**. Moderate-level interactions include atropine, cimetidine, dexamethasone, dronabinol, eluxadoline, fenfluramine, granisetron, loperamide and several anticholinergic agents (clidinium, dicyclomine, glycopyrronium, hyoscyamine).

For warnings, contraindications and other safety information, please refer to the TGA-approved Product Information (PI).

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- The only supporting publication reports a complication involving codeine, not a benefit. There are no clinical trials. The high model score is therefore not backed by any direct study of the predicted disease, and the evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data to assess whether any plausible therapeutic link to nasal cavity disease exists
- Studies that directly evaluate codeine for nasal cavity disease, if a clinical rationale can be identified
- Review of the TGA Product Information for warnings and contraindications
- Confirmation of the approved indication text for the Australian licences

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data are not available for codeine in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: codeine sulfate prescribing information, Lannett Company, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5819bdf7-300e-45b8-8f3a-447b53656293) |
| 2026-12-25 | PBS listing facts for Australia (counted over 12 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

