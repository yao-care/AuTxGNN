---
layout: default
title: Phenobarbital
parent: Model Prediction Only (L5)
nav_order: 566
evidence_level: L5
indication_count: 3
last_modified_at: 2026-12-07
monitor_inn: "Phenobarbital"
predicted_indications: ["trigeminal nerve neoplasm", "trigeminal neuralgia", "beta-ketothiolase deficiency"]
description: "Phenobarbital: predicted new indication Trigeminal nerve neoplasm (evidence level L5). In Australia: 3 PBS items (2 currently listed)"
---

# Phenobarbital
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

## Phenobarbital: Trigeminal nerve neoplasm
{: .text-alpha }

## One-Sentence Summary

Phenobarbital is a long-established barbiturate anticonvulsant, originally used for epilepsy (including generalised tonic-clonic and partial seizures) and some headache disorders.
The TxGNN model predicts it may be effective for **trigeminal nerve neoplasm**, but there are **no registered clinical trials** and only **1 publication** (an unrelated case series), so the top prediction is effectively unsupported.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Trigeminal nerve neoplasm |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 (model prediction only) |
| Australia Market Status | Listed on the PBS Schedule (2 of 3 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 3 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for phenobarbital: "The precise mechanism of action for phenobarbital for the treatment of neonatal seizures is not fully understood, but it is thought to involve potentiation of synaptic inhibition through an action on the GABA A receptor." ([DailyMed: Sezaby (phenobarbital sodium) prescribing information, Sun Pharmaceutical Industries, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8c7d0402-4977-4c25-bc4b-11db91339e9a), label version 2026-10-23; accessed 2026-11-19.) Based on established pharmacology, phenobarbital enhances GABA-A receptor-mediated inhibition, and its efficacy in epilepsy is well established.

**For the top-ranked prediction (trigeminal nerve neoplasm), the rationale is weak.** The only retrieved paper is a case series on Sturge-Weber syndrome, a neurocutaneous disorder with seizures, not a trigeminal nerve tumour. Phenobarbital has no known antineoplastic activity. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

**The more credible predictions are seizure-related.** Thinking, audiogenic, eating, orgasm-induced, startle, micturition-induced and reading seizures are all rare reflex epilepsies. Phenobarbital's GABAergic anticonvulsant action makes these plausible, but this is largely an extension of its existing epilepsy indication. Trigeminal neuralgia (rank 9) has a theoretical rationale through anticonvulsant therapy, but carbamazepine is the standard agent and no direct phenobarbital efficacy data were retrieved. Beta-ketothiolase deficiency (rank 10) has no credible mechanistic link.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for the top-ranked prediction, or for any of the other nine predicted indications.

---

## Literature Evidence

Evidence for the top-ranked prediction (trigeminal nerve neoplasm):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [9157801](https://pubmed.ncbi.nlm.nih.gov/9157801/) | 1997 | Case series | Anales espanoles de pediatria | Review of 14 Sturge-Weber syndrome cases (clinical features, course, treatment response); not about trigeminal nerve tumours |

Selected supporting literature for the more plausible seizure-related predictions (indirect evidence):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [32385134](https://pubmed.ncbi.nlm.nih.gov/32385134/) | 2020 | RCT | Pediatrics | Levetiracetam vs phenobarbital for neonatal seizures; general seizure evidence, not reflex-seizure specific |
| [37873971](https://pubmed.ncbi.nlm.nih.gov/37873971/) | 2023 | Systematic review | Cochrane Database Syst Rev | Anti-seizure medications in neonates |
| [37655702](https://pubmed.ncbi.nlm.nih.gov/37655702/) | 2023 | Guideline | Epilepsia | ILAE recommendations on treating neonatal seizures |
| [23515971](https://pubmed.ncbi.nlm.nih.gov/23515971/) | 2013 | Systematic review | CNS Drugs | Pharmacotherapy of focal epilepsy in children |
| [26690830](https://pubmed.ncbi.nlm.nih.gov/26690830/) | 2017 | RCT (veterinary) | J Feline Med Surg | Levetiracetam vs phenobarbital in feline audiogenic reflex seizures |
| [27057183](https://pubmed.ncbi.nlm.nih.gov/27057183/) | 2016 | RCT | Iran J Child Neurol | Intermittent diazepam vs continuous phenobarbital to prevent febrile seizure recurrence |
| [24726506](https://pubmed.ncbi.nlm.nih.gov/24726506/) | 2014 | Case report | Seizure | Neonatal eating epilepsy, 50-year follow-up |
| [7259585](https://pubmed.ncbi.nlm.nih.gov/7259585/) | 1981 | Case report | Arq Neuropsiquiatr | Food-induced seizures; best response to valproate, clonazepam and phenobarbital combined |
| [42022979](https://pubmed.ncbi.nlm.nih.gov/42022979/) | 2026 | Case report | Clin Case Rep | Infant with sound-triggered events: reflex epilepsy vs exaggerated startle |
| [10416094](https://pubmed.ncbi.nlm.nih.gov/10416094/) | 1999 | Cohort | Clin Pediatr | Lowered IQ persisted after early phenobarbital treatment for febrile seizures |

No literature was retrieved for orgasm-induced seizures or beta-ketothiolase deficiency.

---

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1850J | Phenobarb | Phenobarbital | Tablet 30 mg | Valid |
| 2138M | Phenobarbitone Injection (Aspen Pharmacare Australia Pty Ltd) | Phenobarbital | Injection 200 mg (as sodium) in 1 mL | Valid |
| 15415H | Phenobarbital Tablets, USP 30 mg (Rising Pharmaceuticals, USA) | Phenobarbital | Tablet 30 mg (s19A) | No longer listed on the PBS Schedule |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-phenobarbital-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Phenobarbital the data hold 3 PBS item(s): 2 currently listed and 1 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 30 mg | 1 |
| Form and strength | Injection 200 mg (as sodium) in 1 mL | 1 |
| Brand listed on the PBS | Phenobarb | 1 |
| Brand listed on the PBS | Phenobarbitone Injection (Aspen Pharmacare Australia Pty Ltd) | 1 |
| Ingredient(s) | Phenobarbital | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-phenobarbital-1 -->

## Safety Considerations

**Contraindications / conditions of concern (from drug-disease relationships in the knowledge graph, not label text):** liver failure and liver disease, kidney disease, porphyria (including inherited porphyria), chronic obstructive pulmonary disease, hypothyroidism, thrombocytopenia, hyperglycaemia, peptic/gastric ulcer and gastritis, systemic lupus erythematosus, anxiety, dysthymic and other psychotic or mental disorders, hypertension, and gallbladder disease.

**Drug Interactions:** 100 interactions were identified. Major interactions include morphine (including liposomal), eliglustat, naldemedine, naloxegol and rolapitant. Moderate interactions include corticosteroids (dexamethasone, hydrocortisone, prednisolone, prednisone, betamethasone, triamcinolone), doxycycline, metronidazole, pioglitazone, bupropion, aprepitant, dronabinol, cholecalciferol and pyridoxine.

**Additional safety signals from the retrieved literature:**
- Early-life exposure was linked to neuronal apoptosis and long-term cognitive and behavioural effects in animal studies, and to lowered IQ in children treated for febrile seizures.
- Antiepileptic drug exposure in utero is associated with congenital malformations and adverse cognitive outcomes.
- Anticonvulsant hypersensitivity syndrome and enzyme induction (affecting carbamazepine and other drugs) are recognised concerns.

Please refer to the TGA-approved Product Information (PI) for authoritative warnings and contraindications, as label data were not available for this report.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- The top-ranked prediction (trigeminal nerve neoplasm) has no clinical trials, a single irrelevant publication and no plausible antineoplastic mechanism. Its score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) to support mechanistic analysis
- TGA Product Information warnings and contraindications for the ARTG-listed product, and its approved indication text (currently blocking safety screening)
- If pursuing a seizure-related indication, targeted evidence in the specific reflex epilepsy (case series or controlled data), with a review of how this differs from the existing epilepsy indication
- For trigeminal neuralgia, comparative evidence against carbamazepine and a plan for managing enzyme-induction interactions
- No further work is recommended for trigeminal nerve neoplasm, orgasm-induced seizures or beta-ketothiolase deficiency unless new supporting evidence emerges

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Sezaby (phenobarbital sodium) prescribing information, Sun Pharmaceutical Industries, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8c7d0402-4977-4c25-bc4b-11db91339e9a) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

