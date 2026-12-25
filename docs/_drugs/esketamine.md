---
layout: default
title: Esketamine
parent: Model Prediction Only (L5)
nav_order: 268
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "Esketamine"
predicted_indications: ["agoraphobia", "benign paroxysmal torticollis of infancy"]
description: "Esketamine: predicted new indication Agoraphobia (evidence level L5). In Australia: 18 PBS items (18 currently listed)"
---

# Esketamine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Esketamine: Agoraphobia
{: .text-alpha }

## One-Sentence Summary

The TxGNN model's top-ranked prediction is **Agoraphobia**, but this prediction has **no clinical trials and no publications** behind it.
The best-supported candidate in the data compiled for this report is **Neurotic Depression** (a relabelling of depression, for which esketamine is already used in treatment-resistant depression), with **20 publications** including several RCTs.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Agoraphobia |
| TxGNN Prediction Score | 0.9957 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (18 of 18 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 18 (valid: 18) |
| Recommended Decision | Hold |

**Other predicted indications reviewed:**

| Rank | Predicted Indication | Score | Evidence Level | Decision |
|------|------|------|------|------|

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for esketamine: "Esketamine, the S-enantiomer of racemic ketamine, is a non-selective, non-competitive antagonist of the N -methyl- D -aspartate (NMDA) receptor, an ionotropic glutamate receptor. The mechanism by which esketamine exerts its antidepressant effect is unknown." ([DailyMed: Spravato (esketamine hydrochloride) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d81a6a79-a74a-44b7-822c-0dfa3036eaed), label version 2026-09-22; accessed 2026-11-19.) From the literature, esketamine is an NMDA receptor antagonist that acts through glutamatergic modulation, AMPA receptor activation and downstream synaptic plasticity (BDNF/mTOR pathways), producing rapid antidepressant effects.

However, no trial or publication directly supports this use. The high score probably reflects network proximity to anxiety and depression nodes rather than specific evidence, so it should be treated as a hypothesis only.

**Neurotic depression and melancholia (ranks 3-4):** These sit within the depressive disorder spectrum, where esketamine nasal spray is already approved in other jurisdictions for treatment-resistant depression (TRD) and for major depression with acute suicidal ideation. This is largely a relabelling of an existing indication rather than true repurposing. Evidence is not specific to the melancholic subtype, so subtype efficacy is an inference.

Evidence so far is limited to reviews, case reports and small case series.

**Insomnia (rank 8):** Esketamine may improve sleep indirectly through antidepressant, analgesic and anxiolytic effects. The trials were in perioperative settings, not primary insomnia.

**Ranks 2, 5, 7, 9 and 10:** These are rare genetic or paediatric conditions (CACNA1A-related paroxysmal disorder, cobalamin metabolism disorder, KCNJ6-related syndrome, congenital endocrine deficiency, hereditary neuropathy phenotype) with no plausible link to NMDA antagonism. Use of an NMDA antagonist in infants would also raise safety concerns.

---

## Clinical Trial Evidence

There are no registered trials for agoraphobia. The trials below relate to the other predicted indications.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04480918](https://clinicaltrials.gov/study/NCT04480918) | N/A | Recruiting | 1000 | Observational patient registry of interventional psychiatry treatments (ECT, TMS, ketamine, intranasal esketamine) for TRD and OCD; not an OCD-specific efficacy trial |

**Insomnia and sleep quality**

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT05718024](https://clinicaltrials.gov/study/NCT05718024) | Phase 4 | Completed | 174 | Night-time dexmedetomidine-esketamine infusion and sleep in ventilated ICU patients |
| [NCT05950646](https://clinicaltrials.gov/study/NCT05950646) | Phase 4 | Completed | 154 | Mini-dose dexmedetomidine-esketamine on sleep in older patients having knee or hip replacement |
| [NCT05732064](https://clinicaltrials.gov/study/NCT05732064) | Phase 4 | Completed | 180 | Nasal dexmedetomidine-esketamine at night for perioperative sleep in breast cancer patients |
| [NCT05715671](https://clinicaltrials.gov/study/NCT05715671) | N/A | Completed | 138 | Subanaesthetic esketamine alone on sleep quality and gut recovery after laparoscopic uterine surgery |
| [NCT06773143](https://clinicaltrials.gov/study/NCT06773143) | N/A | Recruiting | 184 | Subanaesthetic esketamine alone on sleep quality in breast cancer patients after chemotherapy |
| [NCT06566482](https://clinicaltrials.gov/study/NCT06566482) | Phase 4 | Completed | 100 | Mini-dose dexmedetomidine-esketamine analgesia for postoperative sleep in patients at high risk of obstructive sleep apnoea |
| [NCT06414941](https://clinicaltrials.gov/study/NCT06414941) | N/A | Unknown | 105 | Dexmedetomidine plus esketamine on sleep quality after mastectomy |
| [NCT06300944](https://clinicaltrials.gov/study/NCT06300944) | N/A | Completed | 100 | Low-dose ketamine for postoperative pain and sleep after laparoscopic uterine surgery (indirect) |
| [NCT07610343](https://clinicaltrials.gov/study/NCT07610343) | Phase 4 | Not yet recruiting | 60 | Intranasal dexmedetomidine-esketamine on sleep and cognition in older adults with cognitive impairment |

No ANZCTR trial identifiers were available in the data compiled for this report. No trials were registered for neurotic depression or melancholia in the data compiled.

---

## Literature Evidence

**Neurotic depression / melancholia (treatment-resistant depression evidence)**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31109201](https://pubmed.ncbi.nlm.nih.gov/31109201/) | 2019 | RCT | Am J Psychiatry | Flexibly dosed esketamine nasal spray plus a new oral antidepressant vs active comparator in TRD |
| [31166571](https://pubmed.ncbi.nlm.nih.gov/31166571/) | 2019 | RCT | JAMA Psychiatry | Esketamine plus oral antidepressant for relapse prevention in TRD |
| [40601310](https://pubmed.ncbi.nlm.nih.gov/40601310/) | 2025 | RCT | JAMA Psychiatry | Esketamine monotherapy in adults with TRD |
| [39876682](https://pubmed.ncbi.nlm.nih.gov/39876682/) | 2025 | Systematic review/meta-analysis | Am J Psychiatry | Efficacy against depression and suicidality, and side effects |
| [33022440](https://pubmed.ncbi.nlm.nih.gov/33022440/) | 2021 | Systematic review/meta-analysis | J Affect Disord | Comparative efficacy of racemic ketamine and esketamine |
| [33726522](https://pubmed.ncbi.nlm.nih.gov/33726522/) | 2021 | Systematic review | Am J Psychiatry | International expert synthesis of evidence for ketamine and esketamine in TRD |
| [35416105](https://pubmed.ncbi.nlm.nih.gov/35416105/) | 2022 | Review | Expert Opin Drug Saf | Long-term safety of ketamine and esketamine |
| [40319349](https://pubmed.ncbi.nlm.nih.gov/40319349/) | 2025 | Long-term extension study | Int J Neuropsychopharmacol | Long-term safety and efficacy of esketamine in TRD |

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37213965](https://pubmed.ncbi.nlm.nih.gov/37213965/) | 2023 | Systematic review | Cureus | Clinical effectiveness of NMDA antagonists in adult OCD |
| [42075883](https://pubmed.ncbi.nlm.nih.gov/42075883/) | 2026 | Scoping review | Pharmaceuticals | Clinical and mechanistic evidence for ketamine and esketamine in OCD |
| [42036648](https://pubmed.ncbi.nlm.nih.gov/42036648/) | 2026 | Case series | BMC Psychiatry | Repeated intranasal esketamine in treatment-resistant OCD with comorbid MDD (8 cases) |
| [38194244](https://pubmed.ncbi.nlm.nih.gov/38194244/) | 2024 | Retrospective chart review | Clin Neuropharmacol | Esketamine augmentation in treatment-resistant OCD |

**Insomnia / sleep disturbance**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [36454569](https://pubmed.ncbi.nlm.nih.gov/36454569/) | 2022 | RCT | JAMA Netw Open | Intraoperative esketamine and postoperative sleep disturbance after gynaecological laparoscopy |
| [40523523](https://pubmed.ncbi.nlm.nih.gov/40523523/) | 2025 | RCT | Anaesth Crit Care Pain Med | Sub-anaesthetic esketamine on sleep disturbance and pain after lumbar fusion |
| [41285735](https://pubmed.ncbi.nlm.nih.gov/41285735/) | 2025 | RCT | Transl Psychiatry | Esketamine prevents postoperative sleep disturbance in patients with preoperative sleep disorders |
| [40732353](https://pubmed.ncbi.nlm.nih.gov/40732353/) | 2025 | Pilot cohort study | Pharmaceuticals | Insomnia outcomes with esketamine add-on in TRD |

No publications were found for agoraphobia.

---

<!-- review:begin au-lt-20261225-esketamine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Esketamine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT06103760](https://clinicaltrials.gov/study/NCT06103760) | Positioning of Esketamine Treatment in the Real-world Management of Depression | Phase 4 | Recruiting | 162 | Royal North Shore Hospital | 2023-10-31 – 2028-08-15 |
| [NCT06278779](https://clinicaltrials.gov/study/NCT06278779) | Comparative Effectiveness Study of Two Forms of Ketamine for Treatment-resistant Depression | Phase 4 | Active Not Recruiting | 162 | Royal Prince Alfred Hospital · Black Dog Institute · Ramsay Clinic Northside and 4 more site(s) | 2024-06-03 – 2028-01 |
| [NCT02782104](https://clinicaltrials.gov/study/NCT02782104) | A Long-term Safety Study of Esketamine Nasal Spray in Treatment-resistant Depression | Phase 3 | Completed | 1148 | Caulfield · Elizabeth Vale · Frankston | 2016-06-09 – 2022-12-30 |
| [NCT02497287](https://clinicaltrials.gov/study/NCT02497287) | A Long-term, Safety and Efficacy Study of Intranasal Esketamine in Treatment-resistant Depression | Phase 3 | Completed | 802 | Adelaide · Caulfield · Frankston and 1 more site(s) | 2015-09-30 – 2017-10-28 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-esketamine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 14786F | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14787G | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14794P | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14798W | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14811M | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14812N | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14813P | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14814Q | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14815R | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14816T | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14821C | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14822D | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14823E | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14830M | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14831N | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14835T | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14836W | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |
| 14837X | Spravato | Esketamine | Nasal spray device 28 mg in 2 actuations | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-esketamine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Esketamine the data hold 18 PBS item(s): 18 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Nasal spray device 28 mg in 2 actuations | 18 |
| Brand listed on the PBS | Spravato | 18 |
| Ingredient(s) | Esketamine | 18 |

Source: PBS Schedule items as held in the data used for this report; counted over 18 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-esketamine-1 -->

## Safety Considerations

- **Contraindications (from the knowledge graph, not label text):** vascular disease; arteriovenous haemangioma/malformation.
- **Drug Interactions:** 70 interactions were identified. Major interactions include **diethylpropion, phentermine, fenfluramine, mazindol and caffeine** (sympathomimetic/stimulant agents). Moderate interactions include opioids (morphine, opium, loperamide, diphenoxylate, difenoxin), cannabinoids (dronabinol, nabilone), metoclopramide, scopolamine, and several nasal corticosteroids and decongestants (beclomethasone, budesonide, triamcinolone, dexamethasone, ephedrine).
- **Guardrails suggested for the depressive indications:** supervised administration, monitoring for dissociation and blood pressure elevation, abuse potential assessment and long-term safety monitoring.

Please refer to the TGA-approved Product Information (PI) for formal warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold** (for the top-ranked prediction, agoraphobia)

**Rationale:**
- Agoraphobia has no trials or literature, so the 0.9957 score rests on model prediction alone.
- Neurotic depression and melancholia merit **Proceed with Guardrails**, but they are largely relabellings of the TRD/MDD use rather than new repurposing. OCD and insomnia are research questions pending controlled trials.

**To proceed, the following is needed:**
- Full TGA Product Information (warnings, contraindications and the approved indication text for Spravato)
- Detailed mechanism of action data
- For agoraphobia: any direct preclinical or clinical evidence, ideally a controlled pilot trial
- For OCD: randomised controlled trials of esketamine
- For insomnia: a trial in primary insomnia, not perioperative settings
- A safety monitoring plan covering dissociation, blood pressure, abuse risk and the interactions above

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Spravato (esketamine hydrochloride) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d81a6a79-a74a-44b7-822c-0dfa3036eaed) |
| 2026-12-25 | PBS listing facts for Australia (counted over 18 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

