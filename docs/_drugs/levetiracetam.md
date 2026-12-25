---
layout: default
title: Levetiracetam
parent: Model Prediction Only (L5)
nav_order: 422
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "Levetiracetam"
predicted_indications: ["beta-ketothiolase deficiency"]
description: "Levetiracetam: predicted new indication Beta-ketothiolase deficiency (evidence level L5). In Australia: 8 PBS items (8 currently listed)"
---

# Levetiracetam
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

## Levetiracetam: Beta-ketothiolase deficiency
{: .text-alpha }

## One-Sentence Summary

Levetiracetam is an antiseizure medication originally used to treat partial (focal) epilepsy.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Beta-ketothiolase deficiency |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 (for visual epilepsy; L1 for the related prediction, status epilepticus) |
| Australia Market Status | Listed on the PBS Schedule (8 of 8 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 8 (valid: 8) |
| Recommended Decision | Hold (for visual epilepsy); Proceed with Guardrails for status epilepticus |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for levetiracetam: "The precise mechanism(s) by which levetiracetam exerts its antiepileptic effect is unknown. A saturable and stereoselective neuronal binding site in rat brain tissue has been described for levetiracetam. Experimental data indicate that this binding site is the synaptic vesicle protein SV2A, thought to be involved in the regulation of vesicle exocytosis." ([DailyMed: Keppra (levetiracetam) prescribing information, UCB, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c6d5784d-abf9-45fe-ac5a-d5c53bd50f7e), label version 2026-11-11; accessed 2026-11-19.) Based on known information, levetiracetam binds to synaptic vesicle protein 2A (SV2A) and modulates neurotransmitter release. This plausibly reduces the cortical hyperexcitability seen in photosensitive or visually triggered seizures.

The beta-ketothiolase deficiency prediction has no evident mechanistic link. Its score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT01960075](https://clinicaltrials.gov/study/NCT01960075) | Phase 3 | Completed | 478 | ESETT: fosphenytoin vs valproic acid vs levetiracetam in benzodiazepine-refractory status epilepticus; comparable efficacy |
| [NCT01150331](https://clinicaltrials.gov/study/NCT01150331) | Phase 3 | Completed | 203 | IV levetiracetam plus clonazepam vs clonazepam alone in prehospital generalised tonic-clonic status epilepticus |
| [NCT02920060](https://clinicaltrials.gov/study/NCT02920060) | Phase 2 | Completed | 80 | Levetiracetam vs sodium valproate in children with refractory generalised convulsive status epilepticus |
| [NCT04926844](https://clinicaltrials.gov/study/NCT04926844) | Phase 2 | Completed | 144 | Levetiracetam plus midazolam in paediatric generalised convulsive status epilepticus |
| [NCT06403150](https://clinicaltrials.gov/study/NCT06403150) | Phase 4 | Completed | 62 | Open-label levetiracetam vs fosphenytoin in convulsive status epilepticus |
| [NCT04176887](https://clinicaltrials.gov/study/NCT04176887) | Phase 4 | Unknown | 60 | Levetiracetam vs phenytoin in paediatric status epilepticus |
| [NCT07046611](https://clinicaltrials.gov/study/NCT07046611) | Phase 2/3 | Recruiting | 124 | Ketamine plus levetiracetam vs levetiracetam alone in children with benzodiazepine-refractory convulsive status epilepticus |
| [NCT06907173](https://clinicaltrials.gov/study/NCT06907173) | Phase 3 | Recruiting | 770 | KESETT: ketamine plus levetiracetam vs levetiracetam alone in established status epilepticus |
| [NCT00362141](https://clinicaltrials.gov/study/NCT00362141) | Phase 2 | Unknown | 12 | Safety and tolerability of add-on levetiracetam in status epilepticus |
| [NCT07052136](https://clinicaltrials.gov/study/NCT07052136) | Not specified | Completed | 138 | Levetiracetam vs valproic acid in paediatric status epilepticus |

No ANZCTR identifiers were included in the data compiled for this report.

---

## Literature Evidence

For visual epilepsy, the retrieved literature is general to seizures and not disease-specific. Selected items:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [32385134](https://pubmed.ncbi.nlm.nih.gov/32385134/) | 2020 | RCT | Pediatrics | Levetiracetam vs phenobarbital for neonatal seizures |
| [35963261](https://pubmed.ncbi.nlm.nih.gov/35963261/) | 2022 | RCT (Phase 3) | Lancet Neurol | PEACH: prophylactic levetiracetam for seizure prevention in acute intracerebral haemorrhage |
| [34286461](https://pubmed.ncbi.nlm.nih.gov/34286461/) | 2022 | Meta-analysis | Neurocrit Care | Levetiracetam for seizure prophylaxis in neurocritical care |
| [39808752](https://pubmed.ncbi.nlm.nih.gov/39808752/) | 2025 | Network meta-analysis | Neurology | Antiseizure medications in poststroke seizures |
| [40450767](https://pubmed.ncbi.nlm.nih.gov/40450767/) | 2025 | Meta-analysis | Epilepsy Behav | Levetiracetam for myoclonic seizures in idiopathic generalised epilepsy |
| [38678766](https://pubmed.ncbi.nlm.nih.gov/38678766/) | 2024 | RCT | Seizure | Phenytoin vs levetiracetam for acute symptomatic seizures in children with encephalitis |
| [21936590](https://pubmed.ncbi.nlm.nih.gov/21936590/) | 2011 | Review | CNS Drugs | Overview of levetiracetam in epilepsy |

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31774955](https://pubmed.ncbi.nlm.nih.gov/31774955/) | 2019 | RCT | N Engl J Med | Three anticonvulsants (including levetiracetam) in benzodiazepine-refractory status epilepticus |
| [32203691](https://pubmed.ncbi.nlm.nih.gov/32203691/) | 2020 | RCT | Lancet | ESETT by age group: levetiracetam, fosphenytoin and valproate |
| [33190679](https://pubmed.ncbi.nlm.nih.gov/33190679/) | 2020 | RCT | Health Technol Assess | EcLiPSE: levetiracetam as an alternative to phenytoin in children |

---

<!-- review:begin au-lt-20261225-levetiracetam-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Levetiracetam as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00175903](https://clinicaltrials.gov/study/NCT00175903) | Levetiracetam Versus Standard Antiepileptic Drugs (Carbamazepine and Valproate) Used as Monotherapy in Patients With Newly Diagnosed Epilepsy | Phase 3 | Completed | 1701 | Adelaide · Bedford Park · Brisbane and 9 more site(s) | 2005-02 – 2007-10 |
| [NCT02201251](https://clinicaltrials.gov/study/NCT02201251) | A Study to Investigate the Safety of the Drugs Topiramate and Levetiracetam in Treating Children Recently Diagnosed With Epilepsy | Phase 3 | Completed | 63 | Queensland | 2014-10-06 – 2020-04-30 |
| [NCT04643327](https://clinicaltrials.gov/study/NCT04643327) | Uncovering a Novel Therapeutic Target to Reduce Dementia Risk in Parkinson's Disease | Phase 2 | Completed | 28 | University of Queensland Centre for Clinical Research | 2021-02-09 – 2025-04-15 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-levetiracetam-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8654L | Levactam | Levetiracetam | Tablet 250 mg | Valid |
| 8655M | Levactam | Levetiracetam | Tablet 500 mg | Valid |
| 8656N | Levactam | Levetiracetam | Tablet 1 g | Valid |
| 9169N | Levetiracetam-AFT | Levetiracetam | Oral solution 100 mg per mL, 300 mL | Valid |
| 13937M | Levactam | Levetiracetam | Tablet 1 g | Valid |
| 13992K | Levactam | Levetiracetam | Tablet 250 mg | Valid |
| 13993L | Levetiracetam-AFT | Levetiracetam | Oral solution 100 mg per mL, 300 mL | Valid |
| 14034P | Levactam | Levetiracetam | Tablet 500 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-levetiracetam-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Levetiracetam the data hold 8 PBS item(s): 8 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 1 g | 2 |
| Form and strength | Tablet 250 mg | 2 |
| Form and strength | Oral solution 100 mg per mL, 300 mL | 2 |
| Form and strength | Tablet 500 mg | 2 |
| Brand listed on the PBS | Levactam | 6 |
| Brand listed on the PBS | Levetiracetam-AFT | 2 |
| Ingredient(s) | Levetiracetam | 8 |

Source: PBS Schedule items as held in the data used for this report; counted over 8 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-levetiracetam-1 -->

## Safety Considerations

Contraindication and warning text from the product label was not available. The knowledge graph links levetiracetam to the following conditions through drug-disease contraindication edges (these are not label text and need verification against the PI):

- **Psychiatric:** anxiety disorder, neurotic disorder, dysthymic disorder, psychotic disorder, schizophreniform disorder, schizoaffective disorder, mental disorder, depersonalisation disorder
- **Haematological:** neutropenia, agranulocytosis, leukopenia, pancytopenia
- **Organ disease:** kidney disease, liver disease, gallbladder disease, pyoureter

**Drug interactions:** The interaction query returned 100 records. Those rated Moderate include morphine (including liposomal), dronabinol, metoclopramide, nabilone, opium and sibutramine. Other entries have an unknown severity rating.

The retrieved literature also reports adverse effects including hyponatraemia and gingival hyperplasia (case reports), and renal dose adjustment is relevant given the pharmacokinetic studies in haemodialysis and haemofiltration.

Please refer to the TGA-approved Product Information (PI) for full safety information.

---

## Conclusion and Next Steps

**Decision: Hold** (visual epilepsy)

**Rationale:**

**To proceed, the following is needed:**
- Disease-specific clinical data for visual or photosensitive epilepsy (for example, a photoparoxysmal response study, noting the related SV2A ligand seletracetam has a Phase 2 trial in this setting)
- Mechanism of action data to be confirmed from DrugBank
- TGA Product Information, including the approved indication text, warnings and contraindications, which were missing from the data compiled for this report
- Clarification of whether the status epilepticus use is already covered by the current ARTG indication, and which formulations (IV) are available in Australia, since the listed PBS items are oral tablets and an oral solution
- For any reflex-epilepsy extension, a safety monitoring plan covering behavioural and psychiatric effects, haematological effects and renal dose adjustment

<!-- review:begin au-lic-20261124b-levetiracetam-1 -->

> **Review correction (2026-11-24)**: Originally stated: "since the single ARTG entry is an oral 1 g tablet" Corrected: the earlier wording described the dosage forms and strengths of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms and strengths (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-levetiracetam-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Keppra (levetiracetam) prescribing information, UCB, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c6d5784d-abf9-45fe-ac5a-d5c53bd50f7e) |
| 2026-11-24 | Corrected: dosage forms and strengths updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 8 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

