---
layout: default
title: Dutasteride
parent: Model Prediction Only (L5)
nav_order: 237
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Dutasteride: predicted new indication Ambras type hypertrichosis universalis congenita (evidence level L5). Approved use: Benign prostatic hyperplasia"
monitor_inn: "Dutasteride"
predicted_indications: ["Ambras type hypertrichosis universalis congenita", "hypertrichosis (disease)", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "hypotrichosis simplex of the scalp", "congenital hypotrichosis milia", "diffuse alopecia areata", "migraine with brainstem aura", "familial isolated trichomegaly"]
---

# Dutasteride
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Dutasteride: From Benign Prostatic Hyperplasia to Ambras Type Hypertrichosis Universalis Congenita
{: .text-alpha }

## One-Sentence Summary

Dutasteride is a 5-alpha reductase inhibitor originally used to treat benign prostatic hyperplasia (BPH).
The TxGNN model predicts it may be effective for **Ambras type hypertrichosis universalis congenita**,
but there are currently **0 clinical trials** and **0 publications** directly supporting this prediction, so the evidence rests on the model score alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Benign prostatic hyperplasia (source: TxGNN knowledge graph; no approved indication text is recorded in the ARTG data compiled for this report) |
| Predicted New Indication | Ambras type hypertrichosis universalis congenita |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (8 of 8 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 8 (valid: 8) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for dutasteride: "Dutasteride inhibits the conversion of testosterone to DHT. DHT is the androgen primarily responsible for the initial development and subsequent enlargement of the prostate gland. Testosterone is converted to DHT by the enzyme 5 alpha-reductase, which exists as 2 isoforms, type 1 and type 2." ([DailyMed: dutasteride prescribing information, Strides Pharma Science Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c78d18cf-05df-4154-b2f9-39cc374ca9e3), label version 2026-08-27; accessed 2026-11-19.) Dutasteride is generally known as a dual inhibitor of 5-alpha reductase types 1 and 2, which lowers dihydrotestosterone (DHT). Its efficacy in BPH is established, and its effect on hair follicles through DHT reduction is the only plausible bridge to hair-related conditions.

The link to the predicted indication is weak. Ambras syndrome is a rare congenital hypertrichosis caused by genomic rearrangements affecting *TRPS1* expression, and it is not clearly androgen-driven. The prediction therefore appears to rest on a very high model score and a general anti-androgen effect on hair follicles, not on direct pharmacological or clinical evidence.

Other top-ranked predictions show a similar pattern:

- **Hair-related conditions** (hypertrichosis, isolated genetic hair shaft abnormality, hypotrichosis simplex of the scalp, congenital hypotrichosis milia, familial isolated trichomegaly): mechanistically plausible only via hair-follicle biology. Most are not clearly DHT-dependent, and the direction of effect is uncertain. For generalised hypertrichosis, dutasteride could even be counterproductive.
- **Hypotrichosis simplex of the scalp** is phenotypically similar to androgenetic alopecia, for which dutasteride has an off-label evidence base, but its genetic cause is not clearly DHT-dependent.
- **Diffuse alopecia areata** is autoimmune (T-cell-mediated, JAK-STAT pathway) and not DHT-driven.
- **Structural or neurological conditions** (malformation syndrome with odontal/periodontal component, Dandy-Walker malformation syndrome, migraine with brainstem aura): no plausible mechanistic link was identified, and these scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

No literature was retrieved for the top-ranked prediction (Ambras type hypertrichosis universalis congenita).

For context, one paper was retrieved for a lower-ranked prediction (diffuse alopecia areata). It concerns a different condition and is not evidence for dutasteride in alopecia areata:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [41714473](https://pubmed.ncbi.nlm.nih.gov/41714473/) | 2026 | Review | American Journal of Clinical Dermatology | Narrative review of androgenetic alopecia in women, covering pathophysiology, clinical evaluation and treatments. It affects nearly 50% of women in their lifetime and is often underdiagnosed and undertreated. |

---

<!-- review:begin au-lt-20261225-dutasteride-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Dutasteride as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01777269](https://clinicaltrials.gov/study/NCT01777269) | Prospective Sexual Function Study for BPH Subjects | Phase 4 | Completed | 489 | GSK Investigational Site | 2013-02-18 – 2016-04-05 |
| [NCT00056407](https://clinicaltrials.gov/study/NCT00056407) | "REDUCE" - A Clinical Research Study To Reduce The Incidence Of Prostate Cancer In Men Who Are At Increased Risk | Phase 3 | Completed | 8231 | GSK Investigational Site | 2003-03 – 2009-04 |
| [NCT01254071](https://clinicaltrials.gov/study/NCT01254071) | A Study to Determine the Bioavailability of a Fixed Dose Combination Product of Dutasteride (0.5mg) and Tamsulosin Hydrochloride (0.2mg) Relative to C… | Phase 1 | Completed | 86 | GSK Investigational Site | 2010-09-10 – 2010-12-21 |
| [NCT01495026](https://clinicaltrials.gov/study/NCT01495026) | A Study Assessing a Range of Formulations of the Fixed Dose Combination Product Containing Dutasteride (0.5mg) and Tamsulosin Hydrochloride (0.2mg) to… | Phase 1 | Completed | 63 | GSK Investigational Site | 2011-11-06 – 2012-04-03 |
| [NCT01929330](https://clinicaltrials.gov/study/NCT01929330) | Bioequivalence Study of Dutasteride Five 0.1 mg and One 0.5 mg Soft Gelatin Capsules in Healthy Male Volunteers | Phase 1 | Completed | 36 | GSK Investigational Site | 2013-09-23 – 2014-01-09 |
| [NCT01471678](https://clinicaltrials.gov/study/NCT01471678) | Bioavailability of Two Combination Products of Dutasteride (0.5mg) and Tamsulosin Hydrochloride (0.2mg) in Asian Males. | Phase 1 | Completed | 27 | GSK Investigational Site | 2011-06-30 – 2011-09-07 |
| [NCT04677855](https://clinicaltrials.gov/study/NCT04677855) | Study of PCUR-101 in Combination With ADT in Patients With mCRPC | Phase 1 | Terminated | 7 | St. George Private Hospital · Southern Oncology Clinical Research | 2021-03-30 – 2023-11-20 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 7 record(s) found; 7 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-dutasteride-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 5468T | APO-Dutasteride | Dutasteride | Capsule 500 micrograms | Valid |
| 5490Y | Doubluts | Dutasteride + tamsulosin | Capsule containing dutasteride 500 micrograms with tamsulosin hydrochloride 400 micrograms | Valid |
| 10095H | APO-Dutasteride | Dutasteride | Capsule 500 micrograms | Valid |
| 10102Q | Dutasteride/Tamsulosin Lupin 500/400 | Dutasteride + tamsulosin | Capsule containing dutasteride 500 micrograms with tamsulosin hydrochloride 400 micrograms | Valid |
| 13900N | APO-Dutasteride | Dutasteride | Capsule 500 micrograms | Valid |
| 13929D | Doubluts | Dutasteride + tamsulosin | Capsule containing dutasteride 500 micrograms with tamsulosin hydrochloride 400 micrograms | Valid |
| 14184M | Dutasteride/Tamsulosin Lupin 500/400 | Dutasteride + tamsulosin | Capsule containing dutasteride 500 micrograms with tamsulosin hydrochloride 400 micrograms | Valid |
| 14210X | APO-Dutasteride | Dutasteride | Capsule 500 micrograms | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-dutasteride-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Dutasteride the data hold 8 PBS item(s): 8 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 500 micrograms | 4 |
| Form and strength | Capsule containing dutasteride 500 micrograms with tamsulosin hydrochloride 400 micrograms | 4 |
| Brand listed on the PBS | APO-Dutasteride | 4 |
| Brand listed on the PBS | Dutasteride/Tamsulosin Lupin 500/400 | 2 |
| Brand listed on the PBS | Doubluts | 2 |
| Ingredient(s) | Dutasteride | 4 |
| Ingredient(s) | Dutasteride + tamsulosin | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 8 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-dutasteride-1 -->

## Safety Considerations

- **Contraindications and disease associations (knowledge-graph derived, not label text)**: multiple system atrophy, postural orthostatic tachycardia syndrome, orthostatic hypotension, liver disease, gallbladder disease, priapism, intraoperative floppy iris syndrome.
- **Reproductive safety**: dutasteride is teratogenic in male fetuses, as it interferes with external genitalia development. This argues against use in congenital or paediatric settings.
- **Drug Interactions**: 100 interactions were identified in total. The main ones rated Moderate are:
  - Aprepitant
  - Cimetidine
  - Clarithromycin
  - Clotrimazole
  - Miconazole

  Others, such as pantoprazole, omeprazole, metformin, simvastatin and prednisone, have an unknown severity rating.

Please also refer to the TGA-approved Product Information (PI) for full warnings and precautions.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score but no supporting clinical trials or literature (Evidence Level L5). The mechanistic link is speculative, because Ambras syndrome is not clearly androgen-driven. The drug is also teratogenic in male fetuses, which complicates use in a congenital condition.

**To proceed, the following is needed:**
- Mechanism of action data confirming a rationale for *TRPS1*-related hypertrichosis
- Preclinical or case-level evidence of any effect on hair growth in this condition
- Review of the TGA Product Information for warnings and contraindications
- A safety assessment for the relevant (likely paediatric) population
- Consideration of better-supported hair-related targets, such as androgen-dependent conditions, before investing in this indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: dutasteride prescribing information, Strides Pharma Science Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c78d18cf-05df-4154-b2f9-39cc374ca9e3) |
| 2026-12-25 | PBS listing facts for Australia (counted over 8 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 7 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

