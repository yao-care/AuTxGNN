---
layout: default
title: Fenfluramine
parent: Model Prediction Only (L5)
nav_order: 289
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Fenfluramine: predicted new indication Proximal 16p11.2 microdeletion syndrome (evidence level L5). Approved use: Obesity disorder"
monitor_inn: "Fenfluramine"
predicted_indications: ["proximal 16p11.2 microdeletion syndrome", "hypervitaminosis", "obsolete hypertelorism (disease)", "frontorhiny"]
---

# Fenfluramine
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

## Fenfluramine: From Obesity to Proximal 16p11.2 Microdeletion Syndrome
{: .text-alpha }

## One-Sentence Summary

Fenfluramine was originally used to treat obesity, including monogenic obesity, and now appears in the PBS data compiled for this report as an oral solution (Fintepla). The TxGNN model predicts it may be effective for **proximal 16p11.2 microdeletion syndrome**, but there are currently **0 clinical trials** and **0 publications** supporting this prediction, so it rests on the model score alone.

<!-- review:begin au-lic-20261201s-fenfluramine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Fenfluramine was originally used to treat obesity, including monogenic obesity, and is now marketed in Australia as an oral solution (Fintepla)." Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-fenfluramine-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Obesity disorder; monogenic obesity (from the knowledge graph, as no approved indication text is recorded for the ARTG entry) |
| Predicted New Indication | Proximal 16p11.2 microdeletion syndrome |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for fenfluramine: "The precise mechanism by which fenfluramine exerts its therapeutic effects in the treatment of seizures associated with Dravet syndrome and Lennox-Gastaut syndrome is unknown. Fenfluramine and the metabolite, norfenfluramine, exhibit agonist activity at serotonin 5-HT2 receptors." ([DailyMed: Fintepla (fenfluramine) prescribing information, UCB, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e88f360e-33ad-4cd6-b2de-5ef885857c5d), label version 2026-10-22; accessed 2026-11-19.) Based on general pharmacological knowledge, fenfluramine is a serotonin-releasing agent that also modulates 5-HT2 and sigma-1 receptors. It was first used as an appetite suppressant and is now approved in many markets for seizures in Dravet syndrome and Lennox-Gastaut syndrome.

The 16p11.2 deletion is associated with obesity, epilepsy and neurodevelopmental features. This gives a plausible, though indirect, link to both the original obesity indication and fenfluramine's antiseizure activity through serotonergic pathways.

No trial or published study in the compiled data tests this link. The very high score (0.9993) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should not be read as clinical evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for this predicted indication.

<!-- review:begin au-lt-20261225-fenfluramine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Fenfluramine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT03936777](https://clinicaltrials.gov/study/NCT03936777) | A Study to Investigate the Long-Term Safety of ZX008 (Fenfluramine Hydrochloride) Oral Solution in Children and Adults With Epileptic Encephalopathy I… | Phase 3 | Completed | 412 | Ep0215 301 · Ep0215 302 · Ep0215 303 | 2019-04-22 – 2025-05-08 |
| [NCT02823145](https://clinicaltrials.gov/study/NCT02823145) | An Open-Label Extension Trial to Assess the Long-Term Safety of ZX008 (Fenfluramine Hydrochloride HCl) Oral Solution in Children and Young Adults With… | Phase 3 | Completed | 375 | Melbourne Brain Centre Austin Hospital · Children's Health Queensland Hospital and Health Service at Lady Cilento Children's Hospital · The Children's Hospital Westmead Dept. of Neurology and Neurosurgery | 2016-06-08 – 2023-01-27 |
| [NCT02682927](https://clinicaltrials.gov/study/NCT02682927) | A Trial of Two Fixed Doses of ZX008 (Fenfluramine HCl) in Children and Young Adults With Dravet Syndrome | Phase 3 | Completed | 262 | Melbourne Brain Centre Austin Hospital · Children's Health Queensland Hospital and Health Service at Lady Cilento Children's Hospital · The Children's Hospital Westmead Dept. of Neurology and Neurosurgery | 2016-01-15 – 2020-07-29 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-fenfluramine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 14833Q | Fintepla | Fenfluramine | Oral solution 2.2 mg (as hydrochloride) per mL, 360 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-fenfluramine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Fenfluramine the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Oral solution 2.2 mg (as hydrochloride) per mL, 360 mL | 1 |
| Brand listed on the PBS | Fintepla | 1 |
| Ingredient(s) | Fenfluramine | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-fenfluramine-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (these come from drug-disease links in the TxGNN knowledge graph, not from approved label text): hypertension and hypertensive disorder, pulmonary hypertension, glaucoma, type 1 and type 2 diabetes mellitus, diabetic ketoacidosis, and substance abuse/dependence.
- **Drug Interactions**: The interaction query returned 100 records. Those listed in the compiled data include these **Major** interactions:
  - Fentanyl
  - Dextromethorphan
  - Tramadol
  - Alfentanil
  - Almotriptan

  Several **Moderate** interactions were also listed, including:
  - Abciximab
  - Abiraterone
  - Acalabrutinib
  - Acarbose
  - Codeine
  - Dihydrocodeine
  - Ibuprofen
  - Ketorolac
  - Salbutamol
  - Formoterol
  - Ethanol
  - Pioglitazone
  - Alogliptin
  - Albiglutide
  - Trastuzumab emtansine

Warnings and contraindications from the label were not available. Please refer to the TGA-approved Product Information (PI) for full safety information. Fenfluramine's historical withdrawal as an anti-obesity agent because of valvular heart disease and pulmonary hypertension is well documented, and it is relevant to any new use.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or literature (Evidence Level L5). The mechanistic link is plausible but unproven, and the known cardiac and pulmonary safety concerns call for caution.

**To proceed, the following is needed:**
- Mechanism of action data and a direct mechanistic analysis for 16p11.2 microdeletion syndrome
- A literature and trial search specific to fenfluramine in 16p11.2 deletion, including ANZCTR and international registries
- The TGA Product Information (warnings, contraindications and approved indications) for Fintepla
- A cardiac and pulmonary safety monitoring plan, such as echocardiography
- Review of the interactions with serotonergic and opioid drugs

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Fintepla (fenfluramine) prescribing information, UCB, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e88f360e-33ad-4cd6-b2de-5ef885857c5d) |
| 2026-12-01 | „Fenfluramine was originally used to treat obesity, including monogenic obesity, and is now…“ → „Fenfluramine was originally used to treat obesity, including monogenic obesity, and now ap…“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

