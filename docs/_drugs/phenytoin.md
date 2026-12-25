---
layout: default
title: Phenytoin
parent: Model Prediction Only (L5)
nav_order: 572
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
monitor_inn: "Phenytoin"
predicted_indications: ["trigeminal nerve neoplasm", "trigeminal neuralgia", "beta-ketothiolase deficiency"]
description: "Phenytoin: predicted new indication Trigeminal nerve neoplasm (evidence level L5). In Australia: 8 PBS items (8 currently listed)"
---

# Phenytoin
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

## Phenytoin: Trigeminal nerve neoplasm
{: .text-alpha }

## One-Sentence Summary

Phenytoin is a long-established antiseizure medicine, originally used for epilepsy, including generalised tonic-clonic seizures, partial seizures and status epilepticus.
The TxGNN model's top-ranked prediction is **trigeminal nerve neoplasm**, but there are **no clinical trials** and **no literature that actually addresses a neoplasm** to support it. The two retrieved papers concern trigeminal neuralgia and Sturge-Weber syndrome.
The more credible signals in the ranked list are for **trigeminal neuralgia** (supported by guidelines, reviews and retrospective clinical studies) and for reflex-seizure subtypes of epilepsy.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Trigeminal nerve neoplasm |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 (model prediction only) |
| Australia Market Status | Listed on the PBS Schedule (8 of 8 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 8 (valid: 8) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for phenytoin: "The precise mechanism by which phenytoin exerts its therapeutic effect has not been established but is thought to involve the voltage-dependent blockade of membrane sodium channels resulting in a reduction in sustained high-frequency neuronal discharges." ([DailyMed: Extended Phenytoin Sodium (phenytoin sodium) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=363cd347-d25e-42b9-9ce7-30642f3cb353), label version 2026-06-25; accessed 2026-11-19.) Phenytoin is generally understood to block voltage-gated sodium channels and limit repetitive neuronal firing, which underpins its efficacy in epilepsy.

For the top-ranked prediction, **trigeminal nerve neoplasm**, this mechanism offers no established antitumour rationale. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases (such as trigeminal nerve pain and seizure phenotypes), not biological evidence. The retrieved papers (a review of trigeminal neuralgia and a case series on Sturge-Weber syndrome) do not study a neoplasm.

Several other predictions are more plausible mechanistically:

- **Trigeminal neuralgia (rank 9):** Sodium channel blockade reduces ectopic firing in trigeminal afferents, the same principle behind carbamazepine's efficacy. Phenytoin is regarded as a second-line or limited-evidence option, and carbamazepine and oxcarbazepine remain first-line.
- **Reflex and stimulus-triggered seizures (startle, thinking, orgasm-induced, eating, audiogenic, micturition-induced and reading seizures):** These are subtypes of epilepsy, which is already an approved indication, so they are not true repurposing. Evidence is limited to case reports and animal models.
- **Beta-ketothiolase deficiency (rank 10):** This is a metabolic disorder with no mechanistic link to phenytoin, and the score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered, for the top-ranked indication or for any of the ten predicted indications.

---

## Literature Evidence

**Top-ranked prediction (trigeminal nerve neoplasm):** no literature addresses a neoplasm.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17997704](https://pubmed.ncbi.nlm.nih.gov/17997704/) | 2007 | Review | Expert Rev Neurother | Overview of medical and surgical treatments for trigeminal neuralgia; not about a neoplasm |
| [9157801](https://pubmed.ncbi.nlm.nih.gov/9157801/) | 1997 | Case series | An Esp Pediatr | 14 cases of Sturge-Weber syndrome; not about a neoplasm |

**Most relevant literature for the more plausible predictions:**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [30860637](https://pubmed.ncbi.nlm.nih.gov/30860637/) | 2019 | Guideline | Eur J Neurol | European Academy of Neurology guideline on trigeminal neuralgia management |
| [35469475](https://pubmed.ncbi.nlm.nih.gov/35469475/) | 2022 | Clinical study | Cephalalgia | Retrospective analysis of 144 cases of IV lacosamide and phenytoin for acute trigeminal neuralgia exacerbations |
| [32981076](https://pubmed.ncbi.nlm.nih.gov/32981076/) | 2020 | Retrospective cohort | Headache | IV phenytoin as acute rescue treatment for trigeminal neuralgia crisis |
| [28761370](https://pubmed.ncbi.nlm.nih.gov/28761370/) | 2017 | Review | J Pain Res | Contrasts phenytoin and carbamazepine in trigeminal neuralgia as marketing-based versus evidence-based treatment |
| [22592741](https://pubmed.ncbi.nlm.nih.gov/22592741/) | 2012 | Cochrane review | Cochrane Database Syst Rev | Phenytoin for neuropathic pain and fibromyalgia in adults |
| [21561835](https://pubmed.ncbi.nlm.nih.gov/21561835/) | 2011 | Case report | Epileptic Disord | Reflex seizures induced by micturition and defecation, successfully treated with clobazam and phenytoin |
| [38678766](https://pubmed.ncbi.nlm.nih.gov/38678766/) | 2024 | Open-label RCT | Seizure | Phenytoin versus levetiracetam for acute symptomatic seizures in children with acute encephalitis syndrome |
| [10719079](https://pubmed.ncbi.nlm.nih.gov/10719079/) | 2000 | Preclinical | Brain Res | Phenytoin effects on brainstem neuronal firing in audiogenic seizures in rats |

---

<!-- review:begin au-lt-20261225-phenytoin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Phenytoin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT07590102](https://clinicaltrials.gov/study/NCT07590102) | A Study to Investigate the Effect of the CYP3A Inducer Phenytoin and the CYP3A Inhibitor Itraconazole on the Pharmacokinetics of BGB-58067 in Healthy… | Phase 1 | Recruiting | 30 | Cmax Clinical Research | 2026-06-04 – 2027-03-21 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-phenytoin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1249R | Dilantin Infatabs | Phenytoin | Tablet 50 mg | Valid |
| 1873N | Dilantin Sodium | Phenytoin | Capsule containing phenytoin sodium 30 mg | Valid |
| 1874P | Dilantin Sodium | Phenytoin | Capsule containing phenytoin sodium 100 mg | Valid |
| 2692Q | Dilantin | Phenytoin | Oral suspension 30 mg per 5 mL, 500 mL | Valid |
| 13841L | Dilantin | Phenytoin | Oral suspension 30 mg per 5 mL, 500 mL | Valid |
| 13894G | Dilantin Infatabs | Phenytoin | Tablet 50 mg | Valid |
| 13972J | Dilantin Sodium | Phenytoin | Capsule containing phenytoin sodium 100 mg | Valid |
| 14015P | Dilantin Sodium | Phenytoin | Capsule containing phenytoin sodium 30 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-phenytoin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Phenytoin the data hold 8 PBS item(s): 8 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 50 mg | 2 |
| Form and strength | Oral suspension 30 mg per 5 mL, 500 mL | 2 |
| Form and strength | Capsule containing phenytoin sodium 100 mg | 2 |
| Form and strength | Capsule containing phenytoin sodium 30 mg | 2 |
| Brand listed on the PBS | Dilantin Sodium | 4 |
| Brand listed on the PBS | Dilantin Infatabs | 2 |
| Brand listed on the PBS | Dilantin | 2 |
| Ingredient(s) | Phenytoin | 8 |

Source: PBS Schedule items as held in the data used for this report; counted over 8 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-phenytoin-1 -->

## Safety Considerations

Product Information warnings and contraindications were not available in the data compiled for this report, so please refer to the TGA-approved Product Information (PI) for label safety information.

**Contraindication-related conditions flagged in the knowledge graph** (these are not label text and should be verified against the PI):
- Cardiac: long QT syndrome (including familial), torsades de pointes, hypotensive disorder
- Hepatic: liver failure, liver disease, gallbladder disease, hepatic coma and encephalopathy
- Haematological: thrombocytopenia, neutropenia, agranulocytosis
- Metabolic: hyperglycaemia, diabetes mellitus, diabetic ketoacidosis, porphyria and other porphyrin metabolism disorders
- Other: kidney disease, systemic lupus erythematosus, anxiety and neurotic disorders, dysthymic disorder, substance abuse/dependence, sleep apnoea syndromes, congenital central hypoventilation syndrome

**Drug interactions:** The interaction screen returned 100 interactions. Those listed were mostly moderate in severity, including:
- Antidiabetic agents: acarbose, metformin, pioglitazone, alogliptin, albiglutide
- Acid suppressants: famotidine, ranitidine, omeprazole
- Corticosteroids: hydrocortisone, dexamethasone, betamethasone, triamcinolone
- Others: doxycycline, metronidazole, bupropion, aprepitant, morphine, cholecalciferol, calcifediol

Acetylsalicylic acid was the one minor interaction listed.

**Safety signals in the retrieved literature** include phenytoin-induced thrombocytopenia, hyperglycaemia and diabetic ketoacidosis, peripheral neuropathy, ophthalmoplegia at high serum levels, gingival hyperplasia, EMPACT syndrome (erythema multiforme with cranial radiation), bone health effects, and the exacerbation of acute porphyria.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction, trigeminal nerve neoplasm, has no clinical trials, no supporting literature on a neoplasm and no plausible antitumour mechanism, so it is prediction-only (L5). The score looks like a TxGNN model (deep learning) artefact linked to trigeminal pain and seizure phenotypes. Trigeminal neuralgia (L3, with guideline-level and retrospective support) is the most credible new direction, but phenytoin remains a second-line option behind carbamazepine and oxcarbazepine, and no Phase 3 RCT was identified. The seizure subtypes largely fall under the existing epilepsy indication.

**To proceed, the following is needed:**
- Re-evaluate the candidate with trigeminal neuralgia as the lead indication, and check whether the original prediction is a labelling or mapping error
- Detailed mechanism of action data (MOA) from DrugBank
- TGA Product Information with warnings, contraindications and the approved indication text for ARTG 1249R
- A prospective or controlled evidence review for phenytoin in trigeminal neuralgia, including the oral formulation (the evidence found is mainly for IV use, whereas the listed products are oral tablets, capsules and an oral suspension)
- A safety plan covering the flagged cardiac, hepatic, haematological and metabolic risks and the high number of drug interactions

<!-- review:begin au-lic-20261124b-phenytoin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "whereas the registered product is an oral tablet)" Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-phenytoin-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Extended Phenytoin Sodium (phenytoin sodium) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=363cd347-d25e-42b9-9ce7-30642f3cb353) |
| 2026-11-24 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 8 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

