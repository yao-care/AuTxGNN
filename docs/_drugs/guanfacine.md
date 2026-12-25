---
layout: default
title: Guanfacine
parent: Model Prediction Only (L5)
nav_order: 347
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-24
monitor_inn: "Guanfacine"
predicted_indications: ["faciodigitogenital syndrome", "specific developmental disorder", "chondromyxoid fibroma", "trichotillomania", "manic bipolar affective disorder", "restless legs syndrome", "Tourette syndrome"]
description: "Guanfacine: predicted new indication Faciodigitogenital syndrome (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Guanfacine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Guanfacine: Faciodigitogenital syndrome
{: .text-alpha }

## One-Sentence Summary

Guanfacine is an alpha-2A adrenergic agonist, originally used to treat hypertension and attention deficit hyperactivity disorder (ADHD).
The TxGNN model predicts it may be effective for **Tourette syndrome**, the highest-evidence candidate among the ten predictions reviewed (the model's top-ranked prediction, faciodigitogenital syndrome, has no supporting evidence).
Currently, **2 clinical trials** (one Phase 3 randomised controlled trial, one Phase 4 study) and **19 publications** support this direction. Both trials are small.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Faciodigitogenital syndrome |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 (see note under Clinical Trial Evidence) |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for guanfacine: "Guanfacine is a central alpha 2A -adrenergic receptor agonist. Guanfacine is not a central nervous system (CNS) stimulant. The mechanism of action of guanfacine in ADHD is not known." ([DailyMed: Guanfacine Extended-Release (guanfacine) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3ec4fed6-cafc-49a0-9540-8d70ac435769), label version 2026-10-15; accessed 2026-11-19.) Guanfacine is known to be a selective alpha-2A adrenergic agonist. It strengthens prefrontal cortical network signalling and reduces noradrenergic tone. It is already used for ADHD.

Tics in Tourette syndrome involve prefrontal-striatal circuits and noradrenergic modulation. About half of children with Tourette syndrome also have ADHD. Stimulants, the usual ADHD treatment, can worsen tics, so an alpha-2 agonist that treats both conditions is clinically attractive. Guanfacine already appears in pharmacological management reviews and guidelines for tic disorders, including the European clinical guidelines (PMID 34757514).

The other nine predictions are much weaker. Most have no trials or publications. "Specific developmental disorder" largely overlaps with the existing ADHD indication, so it is closer to a label extension than a new use. Migraine has only indirect support (commentary and hypothesis papers). For manic bipolar affective disorder, the guanfacine-specific literature reports secondary mania in children, which is a potential harm signal.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00004376](https://clinicaltrials.gov/study/NCT00004376) | Phase 3 | Completed | 35 | Randomised, double-blind, placebo-controlled trial of guanfacine for safety and efficacy in children and adolescents with Tourette syndrome or chronic tic disorder and ADHD (1994–2000) |
| [NCT01547000](https://clinicaltrials.gov/study/NCT01547000) | Phase 4 | Completed | 34 | Multi-site pilot study of extended-release guanfacine (Intuniv) for tolerability and efficacy in children with Tourette syndrome (2012–2016) |

**Note on evidence level:** The L1 grading follows the data compiled for this report. Strictly, L1 requires two or more completed Phase 3 RCTs, and only one Phase 3 trial (n=35) is listed. A conservative reading would be L2. No ANZCTR trials were identified in the data.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [34757514](https://pubmed.ncbi.nlm.nih.gov/34757514/) | 2022 | Clinical guideline | Eur Child Adolesc Psychiatry | European guidelines (v2.0) on pharmacological treatment of Tourette syndrome and tic disorders |
| [27132945](https://pubmed.ncbi.nlm.nih.gov/27132945/) | 2016 | Systematic review | J Child Psychol Psychiatry | Treatments for Tourette syndrome in children and young people |
| [34286606](https://pubmed.ncbi.nlm.nih.gov/34286606/) | 2021 | Systematic review | J Psychopharmacol | Quality of evidence for pharmacological treatment of Tourette syndrome is limited |
| [31061209](https://pubmed.ncbi.nlm.nih.gov/31061209/) | 2019 | Systematic review | Neurology | Comprehensive review of tic treatments in Tourette syndrome and chronic tic disorders |
| [12469007](https://pubmed.ncbi.nlm.nih.gov/12469007/) | 2002 | Double-blind placebo-controlled pilot | Clin Neuropharmacol | Four-week study of guanfacine in 24 children with mild Tourette syndrome |
| [19625978](https://pubmed.ncbi.nlm.nih.gov/19625978/) | 2009 | Meta-analysis | J Am Acad Child Adolesc Psychiatry | Treatment of ADHD in children with comorbid tic disorders |
| [7559307](https://pubmed.ncbi.nlm.nih.gov/7559307/) | 1995 | Clinical experience | J Am Acad Child Adolesc Psychiatry | Preliminary experience with guanfacine in comorbid ADHD and Tourette syndrome |
| [37378108](https://pubmed.ncbi.nlm.nih.gov/37378108/) | 2023 | Case series | Cureus | Guanfacine plus aripiprazole improved tics in three patients |
| [16229000](https://pubmed.ncbi.nlm.nih.gov/16229000/) | 2006 | Case series (safety) | Mov Disord | Syncope in four children with Tourette syndrome treated with guanfacine, probably from hypotension or bradycardia |
| [23473832](https://pubmed.ncbi.nlm.nih.gov/23473832/) | 2013 | Review | Eur J Paediatr Neurol | Pharmacological options for Tourette syndrome with comorbid ADHD |

---

<!-- review:begin au-lt-20261225-guanfacine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Guanfacine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00389779](https://clinicaltrials.gov/study/NCT00389779) | DORADO-AC - Optimized Doses of Darusentan as Compared to an Active Control in Resistant Hypertension | Phase 3 | Completed | 849 | Flinders Medical Centre · Royal Brisbane & Women's Hospital · Alfred Hospital and 1 more site(s) | 2006-09 – 2009-08 |
| [NCT00389675](https://clinicaltrials.gov/study/NCT00389675) | DORADO-AC-EX - A Long-Term Safety Extension Study to the Phase 3 DORADOC-AC Study (Protocol DAR-312) of Darusentan in Resistant Hypertension | Phase 3 | Terminated | 661 | Flinders Medical Centre · Royal Perth Hospital | 2007-05 – 2010-05 |
| [NCT05957848](https://clinicaltrials.gov/study/NCT05957848) | Guanfacine Extended-release for Adolescents With Cannabis Use | Phase 2 | Recruiting | 100 | Orygen | 2023-07-27 – 2026-06-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-guanfacine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11440D | Intuniv | Guanfacine | Tablet 3 mg (as hydrochloride) | Valid |
| 11441E | Intuniv | Guanfacine | Tablet 4 mg (as hydrochloride) | Valid |
| 11451Q | Intuniv | Guanfacine | Tablet 2 mg (as hydrochloride) | Valid |
| 11452R | Intuniv | Guanfacine | Tablet 1 mg (as hydrochloride) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-guanfacine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Guanfacine the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 3 mg (as hydrochloride) | 1 |
| Form and strength | Tablet 4 mg (as hydrochloride) | 1 |
| Form and strength | Tablet 2 mg (as hydrochloride) | 1 |
| Form and strength | Tablet 1 mg (as hydrochloride) | 1 |
| Brand listed on the PBS | Intuniv | 4 |
| Ingredient(s) | Guanfacine | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-guanfacine-1 -->

## Safety Considerations

**Contraindications and conditions of concern** (from knowledge graph drug-disease links, not product label text): orthostatic hypotension and other hypotensive disorders, multiple system atrophy, postural orthostatic tachycardia syndrome, atrioventricular block and heart block, myocardial infarction, coronary artery disease, cerebrovascular disorder, chronic kidney disease and end-stage renal failure, liver disease, gallbladder disease, anxiety and neurotic disorders, dysthymic disorder, constipation, and haemoglobinopathy.

**Drug interactions** (100 interactions recorded; the main ones listed):
- **Major:** aprepitant, dexamethasone, clarithromycin
- **Moderate (examples):** corticosteroids (hydrocortisone, prednisone, prednisolone, budesonide, betamethasone, triamcinolone), metformin, SGLT2 inhibitors (canagliflozin, dapagliflozin, empagliflozin, ertugliflozin), cimetidine, miconazole, cannabinoids (dronabinol, nabilone)

**Safety signals in the literature:**
- Syncope in children with Tourette syndrome treated with guanfacine (PMID 16229000)
- Secondary mania in children (PMID 10467976, 9730081, 27228067), relevant to patients with mood disorder risk
- Sinus pause in a combined olanzapine and guanfacine overdose (PMID 31447925)

Please refer to the TGA-approved Product Information (PI) for official warnings and contraindications, as label text was not available.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Tourette syndrome has a completed Phase 3 placebo-controlled trial and a Phase 4 study, and guanfacine is referenced in guideline-level literature. However, both trials are small (n=35 and n=34), and systematic reviews note limited overall evidence quality for tic drugs. The other nine predictions (including the top-scoring faciodigitogenital syndrome, chondromyxoid fibroma, and variably protease-sensitive prionopathy) lack evidence and should remain on Hold. Migraine and "specific developmental disorder" are research questions only.

**To proceed, the following is needed:**
- The TGA Product Information, to confirm warnings, contraindications and the approved indications for Intuniv (the licence record is blank), which also resolves a blocking safety data gap
- Mechanism of action data from DrugBank
- Confirmation of effect sizes from larger, adequately powered controlled trials in Tourette syndrome
- A monitoring plan covering blood pressure, heart rate, sedation and syncope, with a caution against abrupt discontinuation
- Screening for cardiac conduction disorders, hypotension and mood disorder history, and review of interacting medicines (particularly CYP3A4 inhibitors such as clarithromycin)
- Confirmation of whether any ANZCTR-registered trials exist

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Guanfacine Extended-Release (guanfacine) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3ec4fed6-cafc-49a0-9540-8d70ac435769) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

