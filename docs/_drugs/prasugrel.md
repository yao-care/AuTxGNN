---
layout: default
title: Prasugrel
parent: Model Prediction Only (L5)
nav_order: 595
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Prasugrel: predicted new indication Pulmonary hypertension (evidence level L5). Approved use: Acute coronary syndrome"
monitor_inn: "Prasugrel"
predicted_indications: ["pulmonary hypertension", "migraine disorder", "migraine with brainstem aura", "kyphoscoliotic heart disease", "rheumatoid arthritis", "homozygous familial hypercholesterolemia", "hypoalphalipoproteinemia", "brachydactyly-syndactyly syndrome", "leprosy"]
---

# Prasugrel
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

## Prasugrel: From Acute Coronary Syndrome to Pulmonary Hypertension
{: .text-alpha }

## One-Sentence Summary

Prasugrel is an oral antiplatelet (P2Y12 inhibitor) originally used for acute coronary syndrome.
The TxGNN model predicts it may be effective for **pulmonary hypertension**, but this is a model prediction only, with **no clinical trials** and **2 loosely related publications**, neither of which studies prasugrel in this condition.
The data compiled for this report show a more credible direction in **migraine disorder** (with patent foramen ovale), supported by **2 clinical trials** and **2 class-level publications**, and this is discussed below.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Acute coronary syndrome (the ARTG entry carries no indication text) |
| Predicted New Indication | Pulmonary hypertension |
| TxGNN Prediction Score | 0.9988 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

*Note: for the alternative candidate, migraine disorder (TxGNN score 0.9988), the evidence level is L3 and the recommendation is a research question rather than a clinical decision.*

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for prasugrel: "Prasugrel is an inhibitor of platelet activation and aggregation through the irreversible binding of its active metabolite to the P2Y 12 class of ADP receptors on platelets." ([DailyMed: Effient (prasugrel hydrochloride) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69ea2d58-5353-4222-b61f-cab976fa7e5e), label version 2022-09-07; accessed 2026-11-19.) Prasugrel is known to be a P2Y12 receptor antagonist that inhibits platelet activation and aggregation. Its efficacy in acute coronary syndrome is established.

**Pulmonary hypertension:** Platelet activation and thrombosis are thought to contribute to pulmonary vascular remodelling, so a mechanistic link is conceivable. However, this link is theoretical only. The two papers retrieved concern clopidogrel adherence after ACS and background therapy before COVID-19 infection. Neither evaluates prasugrel in pulmonary hypertension. The high score reflects a model prediction, not demonstrated benefit.

**Migraine disorder (a more plausible alternative):** Some migraine patients have a patent foramen ovale (PFO). One hypothesis is that platelet-derived vasoactive substances (such as serotonin) or small emboli bypass pulmonary filtration. P2Y12 inhibitors may reduce platelet activation. Retrospective data on thienopyridines (clopidogrel and prasugrel) and an open-label ticagrelor pilot suggest possible benefit. This evidence is class-level, not specific to prasugrel, and no randomised prasugrel data exist.

**Other predictions:** Migraine with brainstem aura and migraine susceptibility are subtypes or overlaps of the migraine entry, supported only indirectly. A 2026 preclinical mouse study of prasugrel in seizure kindling suggests possible central nervous system activity, but it is not migraine-specific and is not clinical evidence. Kyphoscoliotic heart disease, rheumatoid arthritis, homozygous familial hypercholesterolaemia, hypoalphalipoproteinaemia, brachydactyly-syndactyly syndrome and leprosy have no supporting trials or literature and no credible mechanistic rationale, so they should be treated as model artefacts at this stage.

---

## Clinical Trial Evidence

**Pulmonary hypertension:** Currently no related clinical trials registered.

**Migraine disorder (alternative candidate):**

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT07629635](https://clinicaltrials.gov/study/NCT07629635) | Phase 3 | Recruiting | 32 | PFO-directed therapy for migraine (COMFORT-PFO). Prasugrel is mentioned in the background, but is not confirmed as the study intervention. Indirect evidence. |
| [NCT04100135](https://clinicaltrials.gov/study/NCT04100135) | N/A | Terminated | 7 | Septal occluder device for migraine. Does not test prasugrel. Terminated with very few participants. |

No ANZCTR trial identifiers were available in the data compiled for this report.

---

## Literature Evidence

**Pulmonary hypertension:**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [21241206](https://pubmed.ncbi.nlm.nih.gov/21241206/) | 2011 | Cohort | Curr Med Res Opin | Factors associated with clopidogrel use and adherence after PCI in ACS. Does not address pulmonary hypertension or prasugrel. |
| [34713782](https://pubmed.ncbi.nlm.nih.gov/34713782/) | 2021 | Cohort (registry) | Kardiologiia | Effect of pre-infection background therapy on COVID-19 outcomes. Not relevant to prasugrel in pulmonary hypertension. |

**Migraine disorder (alternative candidate):**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [30478066](https://pubmed.ncbi.nlm.nih.gov/30478066/) | 2018 | Retrospective review | Neurology | Off-label thienopyridine use (including prasugrel) in migraineurs with PFO. |
| [30478067](https://pubmed.ncbi.nlm.nih.gov/30478067/) | 2018 | Open-label pilot | Neurology | Ticagrelor (same class) for refractory migraine with PFO. Notes that clopidogrel and prasugrel reduced migraine symptoms in some patients. |
| [42722054](https://pubmed.ncbi.nlm.nih.gov/42722054/) | 2026 | Preclinical (mouse) | Eur J Pharmacol | Prasugrel showed neuroprotective effects in a seizure kindling model. Not migraine-specific. |

---

<!-- review:begin au-lt-20261225-prasugrel-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Prasugrel as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00977938](https://clinicaltrials.gov/study/NCT00977938) | The Dual Antiplatelet Therapy Study (DAPT Study) | Phase 4 | Completed | 25682 | St. Vincents Hospital Sydney · Prince of Wales Eastern Heart · Royal Adelaide Hospital and 6 more site(s) | 2009-10 – 2014-06 |
| [NCT00699998](https://clinicaltrials.gov/study/NCT00699998) | A Comparison of Prasugrel and Clopidogrel in Acute Coronary Syndrome Subjects | Phase 3 | Completed | 9326 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2008-06 – 2012-04 |
| [NCT01830543](https://clinicaltrials.gov/study/NCT01830543) | A Study Exploring Two Strategies of Rivaroxaban (JNJ39039039; BAY-59-7939) and One of Oral Vitamin K Antagonist in Patients With Atrial Fibrillation W… | Phase 3 | Completed | 2124 | Chermside · Epping · Hobart and 4 more site(s) | 2013-05-10 – 2016-07-28 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-prasugrel-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 14796R | Prasugrel Lupin | Prasugrel | Tablet 10 mg | Valid |
| 14818X | Prasugrel Lupin | Prasugrel | Tablet 5 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-prasugrel-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Prasugrel the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 10 mg | 1 |
| Form and strength | Tablet 5 mg | 1 |
| Brand listed on the PBS | Prasugrel Lupin | 2 |
| Ingredient(s) | Prasugrel | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-prasugrel-1 -->

## Safety Considerations

**Contraindication signals from the knowledge graph** (these are model-derived drug-disease links, not product label text): liver failure, hypotensive disorder, blood coagulation disease, stroke disorder, cerebrovascular disorder, cerebral infarction, transient ischaemic attack, intracranial haemorrhage, thrombocytopenic purpura, vertebrobasilar insufficiency, and injury. Of particular relevance to any new use, a history of stroke or TIA and active bleeding risk are central concerns for a potent antiplatelet.

**Drug interactions** (100 recorded interactions; examples shown):
- **Major:** deferasirox, ibritumomab tiuxetan
- **Moderate:** acetylsalicylic acid (aspirin), morphine, opium, fenfluramine, dexfenfluramine, sibutramine
- **Minor:** proton pump inhibitors and H2 blockers (e.g. omeprazole, pantoprazole, famotidine, ranitidine), bupropion

Please also refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
For pulmonary hypertension, the high TxGNN score is not backed by any trials or relevant literature, and the mechanistic link is theoretical (L5). The migraine-with-PFO direction (L3) has more support, but it rests on retrospective and class-level data and a small, ongoing trial that does not clearly test prasugrel. It is best framed as a research question rather than a treatment recommendation. Prasugrel's bleeding risk and the knowledge-graph contraindication signals for cerebrovascular disease add caution.

**To proceed, the following is needed:**
- Mechanism of action data to support the mechanistic-link analysis
- The TGA Product Information for warnings and contraindications (a blocking gap for safety screening)
- For migraine: confirmation of whether prasugrel is an intervention in NCT07629635, and prasugrel-specific controlled data
- For pulmonary hypertension: any preclinical or clinical evidence of prasugrel effect in this condition
- A bleeding-risk assessment for non-cardiac populations

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Effient (prasugrel hydrochloride) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=69ea2d58-5353-4222-b61f-cab976fa7e5e) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

