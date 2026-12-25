---
layout: default
title: Hydromorphone
parent: Model Prediction Only (L5)
nav_order: 355
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
monitor_inn: "Hydromorphone"
predicted_indications: ["pharyngitis", "allergic urticaria", "nasal cavity disease", "acute laryngopharyngitis", "headache disorder", "trigeminal autonomic cephalalgia"]
description: "Hydromorphone: predicted new indication Pharyngitis (evidence level L5). In Australia: at least 20 PBS items"
---

# Hydromorphone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Hydromorphone: Pharyngitis
{: .text-alpha }

## One-Sentence Summary

Hydromorphone is a mu-opioid analgesic. In the knowledge graph used by the TxGNN model, its recorded original indications are the **common cold** and **nasopharyngitis**.
TxGNN predicts it may be useful for **pharyngitis**, but the **3 clinical trials** found are all about post-tonsillectomy pain rather than pharyngitis, and **no publications** were found for this indication.
This prediction is best read as a symptom-relief (pain) association, not as evidence of disease-modifying benefit.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pharyngitis |
| TxGNN Prediction Score | 0.9981 |
| Evidence Level | L5 (indirect evidence only; see note below) |
| Australia Market Status | Listed on the PBS Schedule (at least 20 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | at least 20 |
| Recommended Decision | Hold |

*Note: The evidence level of L4 reflects the assessment compiled for this indication. The trials found do not test hydromorphone for pharyngitis, so in practice the evidence is close to prediction-only.*

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for hydromorphone: "Hydromorphone is a full opioid agonist and is relatively selective for the mu-opioid receptor, although it can bind to other opioid receptors at higher doses. The principal therapeutic action of hydromorphone is analgesia." ([DailyMed: Dilaudid (hydromorphone hydrochloride) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9eebd88a-5632-460f-b7b6-26c8a180540d), label version 2026-07-15; accessed 2026-11-19.) Hydromorphone is, however, a well-known mu-opioid receptor agonist used for moderate to severe pain.

The link to pharyngitis is most plausibly symptomatic. An opioid could reduce the pain of a sore throat, and opioids can suppress cough. Hydromorphone has no antimicrobial, antiviral or anti-inflammatory action against the cause of pharyngitis. The very high TxGNN score (0.9981) probably reflects network proximity to the original indications (common cold, nasopharyngitis) through shared pain and symptom links, and should not be taken as evidence of efficacy.

Other predictions for this drug are weaker still. Allergic urticaria, cold urticaria and papillary conjunctivitis are mechanistically implausible, since opioids can trigger histamine release. Faucial diphtheria, nasal cavity disease, acute laryngopharyngitis, trigeminal autonomic cephalalgia and cervical disc degenerative disorder have no supporting trials or literature. The one exception is headache disorder, which has direct emergency department migraine studies, but these show hydromorphone as a comparator rather than a preferred therapy.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04230681](https://clinicaltrials.gov/study/NCT04230681) | Early Phase 1 | Completed | 189 | Hydromorphone vs fentanyl for pain control in children after tonsillectomy or adenotonsillectomy. Indirect, surgical pain setting. |
| [NCT05244226](https://clinicaltrials.gov/study/NCT05244226) | Phase 2 | Completed | 66 | Short-acting opioids (fentanyl/hydromorphone) vs methadone for pain after paediatric tonsillectomy. Study drug is methadone. |
| [NCT06576830](https://clinicaltrials.gov/study/NCT06576830) | Phase 4 | Recruiting | 440 | Intraoperative methadone vs short-acting opioids (fentanyl/hydromorphone) in paediatric tonsillectomy. Study drug is methadone. |

None of these trials studied pharyngitis. All three are in post-tonsillectomy analgesia, and no ANZCTR identifiers were found in the data compiled for this report.

## Literature Evidence

Currently no related literature available for pharyngitis.

<!-- review:begin au-lt-20261225-hydromorphone-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Hydromorphone as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00992576](https://clinicaltrials.gov/study/NCT00992576) | Optimisation of Hydromorphone - Naloxone Ratio for the Treatment of Pain | Phase 2/3 | Completed | 600 | Hunter New England Area Health Service | 2010-01 – 2012-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-hydromorphone-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 5115F | Dilaudid | Hydromorphone | Tablet containing hydromorphone hydrochloride 2 mg | Valid |
| 5116G | Dilaudid | Hydromorphone | Tablet containing hydromorphone hydrochloride 4 mg | Valid |
| 5117H | Dilaudid | Hydromorphone | Tablet containing hydromorphone hydrochloride 8 mg | Valid |
| 12010D | Dilaudid | Hydromorphone | Tablet containing hydromorphone hydrochloride 8 mg | Valid |
| 12016K | Dilaudid | Hydromorphone | Tablet containing hydromorphone hydrochloride 8 mg | Valid |
| 12032G | Dilaudid | Hydromorphone | Tablet containing hydromorphone hydrochloride 4 mg | Valid |
| 12045Y | Dilaudid | Hydromorphone | Tablet containing hydromorphone hydrochloride 2 mg | Valid |
| 12046B | Dilaudid | Hydromorphone | Tablet containing hydromorphone hydrochloride 4 mg | Valid |
| 12047C | Dilaudid | Hydromorphone | Tablet containing hydromorphone hydrochloride 2 mg | Valid |
| 12484C | Dilaudid | Hydromorphone | Tablet containing hydromorphone hydrochloride 4 mg | Valid |
| 12493M | Dilaudid | Hydromorphone | Injection containing hydromorphone hydrochloride 2 mg in 1 mL | Valid |
| 12497R | Dilaudid | Hydromorphone | Tablet containing hydromorphone hydrochloride 2 mg | Valid |
| 12515Q | Dilaudid | Hydromorphone | Tablet containing hydromorphone hydrochloride 8 mg | Valid |
| 12531M | Dilaudid-HP | Hydromorphone | Injection containing hydromorphone hydrochloride 10 mg in 1 mL | Valid |
| 12559B | Hikma | Hydromorphone | Oral solution containing hydromorphone hydrochloride 1 mg per mL, 1 mL | Valid |
| 12565H | Hikma | Hydromorphone | Oral solution containing hydromorphone hydrochloride 1 mg per mL, 1 mL | Valid |
| 12582F | Hikma | Hydromorphone | Oral solution containing hydromorphone hydrochloride 1 mg per mL, 1 mL | Valid |
| 13796D | Hydromorphone hydrochloride oral solution, USP (Medsurge) | Hydromorphone | Oral solution containing hydromorphone hydrochloride 1 mg per mL, 1 mL (S19A) | Valid |
| 13799G | Hydromorphone hydrochloride oral solution, USP (Medsurge) | Hydromorphone | Oral solution containing hydromorphone hydrochloride 1 mg per mL, 1 mL (S19A) | Valid |
| 13806P | Hydromorphone hydrochloride oral solution, USP (Medsurge) | Hydromorphone | Oral solution containing hydromorphone hydrochloride 1 mg per mL, 1 mL (S19A) | Valid |

The table shows 20 of 25 PBS items for this ingredient in these data (items on the current PBS Schedule first).

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items shown in the table above are single-ingredient oral tablets, oral liquids and injections; the Quick Overview and the table show their current PBS Schedule status. The listed number is as recorded in the data and should be checked against the ARTG.

<!-- review:begin au-lic-20261117-hydromorphone-1 -->

> **Review correction (2026-12-01)**: Originally stated: "This is the only registered entry, and it is an oral single-ingredient product." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-hydromorphone-1 -->

<!-- review:begin au-lf-20261225-hydromorphone-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Hydromorphone the data hold 20 PBS item(s): 20 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing hydromorphone hydrochloride 8 mg | 4 |
| Form and strength | Tablet containing hydromorphone hydrochloride 4 mg | 4 |
| Form and strength | Tablet containing hydromorphone hydrochloride 2 mg | 4 |
| Form and strength | Oral solution containing hydromorphone hydrochloride 1 mg per mL, 1 mL | 3 |
| Form and strength | Oral solution containing hydromorphone hydrochloride 1 mg per mL, 1 mL (S19A) | 3 |
| Form and strength | Injection containing hydromorphone hydrochloride 2 mg in 1 mL | 1 |
| Form and strength | 1 further value(s) | 1 |
| Brand listed on the PBS | Dilaudid | 13 |
| Brand listed on the PBS | Hikma | 3 |
| Brand listed on the PBS | Hydromorphone hydrochloride oral solution, USP (Medsurge) | 3 |
| Brand listed on the PBS | Dilaudid-HP | 1 |
| Ingredient(s) | Hydromorphone | 20 |

Source: PBS Schedule items as held in the data used for this report; counted over 20 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-hydromorphone-1 -->

## Safety Considerations

- **Contraindications and warnings (TxGNN model associations, not label text):** The TxGNN model (deep learning) links hydromorphone with contraindication or caution for several conditions. These associations may reflect similarities the model learned between related diseases, not biological evidence, and include:
  - Respiratory failure
  - Liver failure and liver disease
  - Kidney disease
  - Epilepsy
  - Adrenal insufficiency (including Addison disease and congenital adrenal hyperplasia)
  - Hypothyroidism and myxedema
  - Inflammatory bowel disease and ulcerative colitis
  - Constipation
  - Benign prostatic hyperplasia
  - Hypotension
  - Sudden cardiac arrest and heart conduction disease
  - Gallbladder disease
  - Substance-related disorders and drug dependence
- **Drug Interactions:** The interaction database returned 100 records. The Major-level interactions in the listed entries are:
  - Alvimopan
  - Bupropion
  - Morphine
  - Naltrexone

  Moderate-level interactions include:
  - Anticholinergics (atropine, hyoscyamine, glycopyrronium, dicyclomine, trospium)
  - Loperamide
  - Naloxone
  - Cimetidine
  - Antiemetics (dolasetron, palonosetron)
  - Cannabinoids (dronabinol, nabilone)
  - Eluxadoline
  - Bowel preparations

Product-specific warnings and contraindications from the TGA-approved Product Information (PI) were not available. Please refer to the PI for authoritative safety information. As an opioid, hydromorphone carries recognised risks of respiratory depression, dependence and misuse, which weigh heavily against use for a self-limiting condition such as pharyngitis.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The pharyngitis prediction rests on a high model score but no direct evidence. The only trials are post-tonsillectomy pain studies, there is no literature, and the mechanism is symptomatic at best. Opioid risks outweigh any plausible benefit in a usually self-limiting condition.

**To proceed, the following is needed:**
- Product Information (warnings, contraindications and approved indications) for the Australian product
- Mechanism of action data
- Direct clinical evidence in pharyngitis, or a clear justification for symptomatic opioid use compared with standard analgesics
- If any indication is pursued, headache disorder is the only prediction with direct trial and guideline evidence, and it should be framed as a research question given that opioids are not recommended as first-line therapy for migraine

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Dilaudid (hydromorphone hydrochloride) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9eebd88a-5632-460f-b7b6-26c8a180540d) |
| 2026-12-25 | PBS listing facts for Australia (counted over 20 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

