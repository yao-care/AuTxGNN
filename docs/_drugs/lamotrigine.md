---
layout: default
title: Lamotrigine
parent: Model Prediction Only (L5)
nav_order: 409
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Lamotrigine: predicted new indication Trigeminal nerve neoplasm (evidence level L5). Approved use: Epilepsy (partial epilepsy, Lennox-Gastaut syndrome)"
monitor_inn: "Lamotrigine"
predicted_indications: ["trigeminal nerve neoplasm", "trigeminal neuralgia"]
---

# Lamotrigine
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

## Lamotrigine: From Epilepsy to Trigeminal Nerve Neoplasm
{: .text-alpha }

## One-Sentence Summary

Lamotrigine is an anticonvulsant originally used to treat epilepsy, including partial epilepsy and Lennox-Gastaut syndrome.
The TxGNN model's (deep learning) top-ranked prediction is **trigeminal nerve neoplasm**, but this score comes from the TxGNN model and may reflect similarities the model learned between related diseases, not biological evidence, with **0 clinical trials** and only **2 publications**, neither of which concerns neoplasm treatment.
The closely related prediction, **trigeminal neuralgia**, has far stronger support (**2 completed clinical trials** and **18 publications**), so it is the more credible repurposing direction and is discussed alongside the top-ranked item below.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Epilepsy (partial epilepsy, Lennox-Gastaut syndrome) |
| Predicted New Indication | Trigeminal nerve neoplasm (rank 1); trigeminal neuralgia (rank 2) is the better-supported alternative |
| TxGNN Prediction Score | 0.9997 (trigeminal nerve neoplasm); 0.9989 (trigeminal neuralgia) |
| Evidence Level | L5 (trigeminal nerve neoplasm); L2 (trigeminal neuralgia) |
| Australia Market Status | Listed on the PBS Schedule (20 of 20 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 20 (valid: 20) |
| Recommended Decision | Hold (trigeminal nerve neoplasm); Proceed with Guardrails (trigeminal neuralgia) |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for lamotrigine: "The precise mechanism(s) by which lamotrigine exerts its anticonvulsant action are unknown. In animal models designed to detect anticonvulsant activity, lamotrigine was effective in preventing seizure spread in the maximum electroshock (MES) and pentylenetetrazol (scMet) tests, and prevented seizures in the visually and electrically evoked after-discharge (EEAD) tests for antiepileptic activity." ([DailyMed: Lamotrigine Kit (lamotrigine) prescribing information, OWP Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=474fb321-575c-4b97-9dbe-080061652ee4), label version 2026-10-12; accessed 2026-11-19.) Based on known pharmacology, lamotrigine blocks voltage-gated sodium channels and reduces glutamate release, which underlies its effect in epilepsy.

**Trigeminal nerve neoplasm:** The very high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, such as trigeminal neuralgia, not biological evidence of a true anti-tumour effect. There is no evidence that lamotrigine acts on tumour biology. The two papers retrieved concern trigeminal neuralgia (a general treatment review and a Gamma Knife case report for a cavernous malformation), not neoplasm treatment.

**Trigeminal neuralgia:** The rationale here is much stronger. Trigeminal neuralgia involves focal demyelination and ectopic, hyperexcitable firing of trigeminal afferents. Sodium channel blockade dampens this firing, the same mechanism as carbamazepine and oxcarbazepine, the first-line agents. The European Academy of Neurology guideline (2019) lists lamotrigine as an add-on or second-line option. A practical constraint is the slow dose titration needed to limit rash risk (including Stevens-Johnson syndrome), which is awkward in a condition with severe acute pain.

---

## Clinical Trial Evidence

**Trigeminal nerve neoplasm:** Currently no related clinical trials registered.

**Trigeminal neuralgia:**

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00913107](https://clinicaltrials.gov/study/NCT00913107) | Phase 2/3 | Completed | 21 | Lamotrigine compared with carbamazepine for efficacy and safety in trigeminal neuralgia; small sample limits conclusions |
| [NCT00203229](https://clinicaltrials.gov/study/NCT00203229) | NA | Completed | 20 | Double-blind, placebo-controlled add-on study of lamotrigine in trigeminal neuralgia; underpowered |

No ANZCTR identifiers were identified in the data compiled for this report.

---

## Literature Evidence

**Trigeminal nerve neoplasm:**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17997704](https://pubmed.ncbi.nlm.nih.gov/17997704/) | 2007 | Review | Expert Rev Neurother | Overview of medical and surgical treatments for trigeminal neuralgia; not about neoplasm |
| [30650431](https://pubmed.ncbi.nlm.nih.gov/30650431/) | 2018 | Case report | Stereotact Funct Neurosurg | Gamma Knife radiosurgery for trigeminal neuralgia caused by a cavernous malformation |

**Trigeminal neuralgia (selected):**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [30860637](https://pubmed.ncbi.nlm.nih.gov/30860637/) | 2019 | Guideline | Eur J Neurol | European Academy of Neurology guideline on trigeminal neuralgia management |
| [37892981](https://pubmed.ncbi.nlm.nih.gov/37892981/) | 2023 | Systematic Review | Biomedicines | Umbrella review of drugs used for trigeminal neuralgia, their efficacy and side effects |
| [38870050](https://pubmed.ncbi.nlm.nih.gov/38870050/) | 2024 | Review | Expert Rev Neurother | Pharmacotherapy update: carbamazepine and oxcarbazepine are effective but limited by adverse effects; newer agents are possible adjuncts |
| [34108244](https://pubmed.ncbi.nlm.nih.gov/34108244/) | 2021 | Review | Pract Neurol | Practical guide to diagnosis and medical and surgical treatment |
| [31908187](https://pubmed.ncbi.nlm.nih.gov/31908187/) | 2020 | Review | Mol Pain | Pathophysiology and pharmacological treatments |
| [30178160](https://pubmed.ncbi.nlm.nih.gov/30178160/) | 2018 | Review | Drugs | Current and innovative pharmacological options for typical and atypical trigeminal neuralgia |
| [38246671](https://pubmed.ncbi.nlm.nih.gov/38246671/) | 2024 | Review | No Shinkei Geka | Notes lamotrigine is used off-label in Japan as an alternative to carbamazepine |
| [11903537](https://pubmed.ncbi.nlm.nih.gov/11903537/) | 2001 | Review | Headache | Antiepileptic drugs in cluster headache and trigeminal neuralgia |

---

<!-- review:begin au-lt-20261225-lamotrigine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Lamotrigine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00360126](https://clinicaltrials.gov/study/NCT00360126) | An Open-Label Extension Study Of Lamotrigine In Subjects With Bipolar Disorder | Phase 4 | Completed | 11 | GSK Investigational Site | 2005-10 – 2007-02 |
| [NCT06929273](https://clinicaltrials.gov/study/NCT06929273) | A Study to Assess the Long-term Safety of KarXT for the Treatment of Manic Episodes in Bipolar-I Disorder (BALSAM-3) | Phase 3 | Recruiting | 450 | Ramsay Clinic Northside · Ramsay Clinic New Farm | 2025-07-18 – 2028-06-13 |
| [NCT00044278](https://clinicaltrials.gov/study/NCT00044278) | Pediatric Epilepsy Study in Subjects 1-24 Months | Phase 2 | Completed | 197 | GSK Investigational Site | 2000-09 – 2006-06 |
| [NCT00043875](https://clinicaltrials.gov/study/NCT00043875) | Pediatric Epilepsy Trial in Subjects 1-24 Months | Phase 2 | Completed | 177 | GSK Investigational Site | 2000-05 – 2003-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 4 record(s) found; 4 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-lamotrigine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2848X | Lamictal | Lamotrigine | Tablet 25 mg | Valid |
| 2849Y | Lamictal | Lamotrigine | Tablet 50 mg | Valid |
| 2850B | Lamictal | Lamotrigine | Tablet 100 mg | Valid |
| 2851C | Lamictal | Lamotrigine | Tablet 200 mg | Valid |
| 8063J | Lamictal | Lamotrigine | Tablet 5 mg | Valid |
| 13842M | Lamictal | Lamotrigine | Tablet 25 mg | Valid |
| 13843N | Lamictal | Lamotrigine | Tablet 200 mg | Valid |
| 13975M | Lamictal | Lamotrigine | Tablet 50 mg | Valid |
| 14047H | Lamictal | Lamotrigine | Tablet 5 mg | Valid |
| 14052N | Lamictal | Lamotrigine | Tablet 100 mg | Valid |
| 15338G | Lamictal | Lamotrigine | Tablet 25 mg | Valid |
| 15339H | Lamictal | Lamotrigine | Tablet 5 mg | Valid |
| 15340J | Lamictal | Lamotrigine | Tablet 100 mg | Valid |
| 15341K | Lamictal | Lamotrigine | Tablet 5 mg | Valid |
| 15342L | Lamictal | Lamotrigine | Tablet 50 mg | Valid |
| 15343M | Lamictal | Lamotrigine | Tablet 100 mg | Valid |
| 15346Q | Lamictal | Lamotrigine | Tablet 25 mg | Valid |
| 15349W | Lamictal | Lamotrigine | Tablet 50 mg | Valid |
| 15350X | Lamictal | Lamotrigine | Tablet 200 mg | Valid |
| 15351Y | Lamictal | Lamotrigine | Tablet 200 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-lamotrigine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Lamotrigine the data hold 20 PBS item(s): 20 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 25 mg | 4 |
| Form and strength | Tablet 200 mg | 4 |
| Form and strength | Tablet 50 mg | 4 |
| Form and strength | Tablet 5 mg | 4 |
| Form and strength | Tablet 100 mg | 4 |
| Brand listed on the PBS | Lamictal | 20 |
| Ingredient(s) | Lamotrigine | 20 |

Source: PBS Schedule items as held in the data used for this report; counted over 20 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-lamotrigine-1 -->

## Safety Considerations

- **Key Warnings and Contraindications:** Label-based data were not available. Please refer to the TGA-approved Product Information (PI). Rash, including Stevens-Johnson syndrome, is a recognised risk with lamotrigine and drives the slow titration schedule.
- **Knowledge-graph contraindication signals (not label text):** liver disease, gallbladder disease, and haematological conditions (thrombocytopenia, neutropenia, agranulocytosis, anaemia, pancytopenia, aplastic anaemia), as well as non-infectious meningitis, anxiety disorder, neurotic disorder and dysthymic disorder. These should be checked against the PI.
- **Drug Interactions:** 100 interactions were identified in total. Moderate-level interactions include morphine (including liposomal), opium, dronabinol, nabilone, metoclopramide and orlistat. Metformin is listed as minor. Several others (e.g. omeprazole, pantoprazole, doxycycline, glimepiride) have an unknown severity level.

---

## Other Predicted Indications (Brief)

| Predicted Indication | Evidence Level | Key Point | Recommendation |
|------|------|------|------|
| Startle epilepsy | L3 | Two small case series report benefit (PMIDs [10512780](https://pubmed.ncbi.nlm.nih.gov/10512780/), [21896426](https://pubmed.ncbi.nlm.nih.gov/21896426/)); no registered trials | Research Question |
| Restless legs syndrome | L3 | One 2005 pilot trial ([15680305](https://pubmed.ncbi.nlm.nih.gov/15680305/)) and case reports; no registered trials; not an established therapy | Research Question |
| Audiogenic seizures | L4 | Animal-model evidence only | Research Question |
| Orgasm-induced, eating, thinking, micturition-induced and reading seizures | L4-L5 | No indication-specific lamotrigine data; likely inferred from the parent epilepsy classification | Hold |

---

## Conclusion and Next Steps

**Decision: Hold (trigeminal nerve neoplasm, the top-ranked prediction); Proceed with Guardrails (trigeminal neuralgia)**

**Rationale:**
- The top-ranked prediction, trigeminal nerve neoplasm, has no supporting trials and no evidence of anti-tumour activity; it is most likely a TxGNN model (deep learning) artefact. Trigeminal neuralgia is a plausible, guideline-recognised second-line use, supported by two small completed trials, but no adequately powered Phase 3 RCT is confirmed.

**To proceed, the following is needed:**
- Confirmation of the intended indication (neoplasm versus neuralgia) before any further work
- An adequately powered, controlled trial of lamotrigine in trigeminal neuralgia
- Detailed mechanism of action data
- The TGA-approved indication text and PI warnings and contraindications, including a rash and titration plan suited to acute pain
- Review of the haematological and hepatic signals and the drug interaction profile for the target population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lamotrigine Kit (lamotrigine) prescribing information, OWP Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=474fb321-575c-4b97-9dbe-080061652ee4) |
| 2026-12-25 | PBS listing facts for Australia (counted over 20 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

