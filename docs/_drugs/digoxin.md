---
layout: default
title: Digoxin
parent: Model Prediction Only (L5)
nav_order: 216
evidence_level: L5
indication_count: 5
monitor_inn: "Digoxin"
predicted_indications: ["Prinzmetal angina", "duodenal obstruction", "duodenal ulcer (disease)", "duodenogastric reflux", "hypoalphalipoproteinemia"]
last_modified_at: 2026-11-24
description: "Digoxin: predicted new indication Prinzmetal angina (evidence level L5). In Australia: 3 PBS items (3 currently listed)"
---

# Digoxin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Digoxin: Cardiac glycoside (Na+/K+-ATPase inhibitor) → Prinzmetal angina (Prinzmetal angina)
{: .text-alpha }

## One-Sentence Summary

Digoxin is a cardiac glycoside available in Australia as an oral tablet. The TxGNN model predicts it may be relevant to **Prinzmetal angina**, but **no clinical trials** and only **1 loosely related publication** were found, so the prediction is not supported by direct evidence.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Prinzmetal angina |
| TxGNN Prediction Score | 0.9981 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (3 of 3 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 3 (valid: 3) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for digoxin: "All of digoxin’s actions are mediated through its effects on Na-K ATPase. This enzyme, the “sodium pump,” is responsible for maintaining the intracellular milieu throughout the body by moving sodium ions out of and potassium ions into cells." ([DailyMed: Lanoxin (digoxin) prescribing information, Covis Pharma US, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9ec84cac-6ecc-43dc-8006-6ccc029e2707), label version 2025-10-17; accessed 2026-11-19.) Digoxin is generally understood to inhibit the Na+/K+-ATPase pump, which raises intracellular calcium in cardiac muscle.

For Prinzmetal angina, which is caused by coronary vasospasm, this mechanism does not offer a clear link. In theory, increased intracellular calcium could raise vascular tone, and cardiac glycosides are generally not favoured in vasospastic angina. The high TxGNN score is a model-based prediction only and is not backed by mechanistic or clinical evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [10736610](https://pubmed.ncbi.nlm.nih.gov/10736610/) | 1999 | Review | Acta Physiol Pharmacol Bulg | General review of chronopharmacology and antihypertensive treatment; it does not address digoxin in Prinzmetal angina |

---

<!-- review:begin au-lt-20261225-digoxin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Digoxin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02624765](https://clinicaltrials.gov/study/NCT02624765) | Prospective Randomized Clinical Trial of Fetal Atrial Flutter & Supraventricular Tachycardia Therapy (FAST RCT) | Phase 3 | Completed | 105 | The Royal Women's Hospital | 2016-02 – 2024-03-31 |
| [NCT05614739](https://clinicaltrials.gov/study/NCT05614739) | FORAGER-1: A Study of Vepugratinib (LY3866288; LOXO-435) in Participants With Cancer With a Change in a Gene Called FGFR3 | Phase 1 | Recruiting | 677 | St Vincent's Hospital · Calvary Mater Newcastle · GenesisCare North Shore and 1 more site(s) | 2023-01-12 – 2027-06 |
| [NCT06981299](https://clinicaltrials.gov/study/NCT06981299) | A Phase 1 Study of PROT-001. | Phase 1 | Completed | 102 | Nucleus Network Pty Ltd | 2025-05-29 – 2025-12-23 |
| [NCT04972396](https://clinicaltrials.gov/study/NCT04972396) | Pemvidutide (ALT-801) DDI Study in Healthy Volunteers | Phase 1 | Completed | 40 | CMAX Clinical Research · Nucleus Network | 2021-09-15 – 2022-05-15 |
| [NCT01398371](https://clinicaltrials.gov/study/NCT01398371) | Digoxin Withdrawal in Stable Heart Failure | N/A | Completed | 16 | Clinical Pharmacology, Alfred Hospital | 2011-08 – 2015-06 |
| [NCT05828303](https://clinicaltrials.gov/study/NCT05828303) | A Phase 1 Study to Evaluate the Potential Drug Interactions Between Repotrectinib and Metformin, Digoxin, and Rosuvastatin in Patients With Advanced S… | Phase 1 | Withdrawn | 0 | Local Institution - 2119 | 2024-11-15 – 2025-11-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 6 record(s) found; 6 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-digoxin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1322N | Lanoxin | Digoxin | Tablet 250 micrograms | Valid |
| 2605D | Lanoxin-PG | Digoxin | Tablet 62.5 micrograms | Valid |
| 3164M | Lanoxin | Digoxin | Paediatric oral solution 50 micrograms per mL, 60 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-digoxin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Digoxin the data hold 3 PBS item(s): 3 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 250 micrograms | 1 |
| Form and strength | Tablet 62.5 micrograms | 1 |
| Form and strength | Paediatric oral solution 50 micrograms per mL, 60 mL | 1 |
| Brand listed on the PBS | Lanoxin | 2 |
| Brand listed on the PBS | Lanoxin-PG | 1 |
| Ingredient(s) | Digoxin | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 3 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-digoxin-1 -->

## Safety Considerations

Warning and contraindication text is not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for safety information.

**Drug Interactions:** An interaction screen returned 100 interacting drugs. Examples flagged as moderate include:
- Acarbose, rabeprazole, doxycycline, tetracycline, metformin
- Epinephrine, bupropion, acetylsalicylic acid, cholecalciferol, calcium phosphate
- Amphotericin B (including lipid complex)
- Corticosteroids: hydrocortisone, triamcinolone, dexamethasone, betamethasone

Minor interactions include albiglutide, hyoscyamine, atropine and glycopyrronium.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trial or publication directly studies digoxin in Prinzmetal angina, so the evidence level is L5. The high model score is not supported by a plausible mechanism, and cardiac glycosides are generally not favoured in vasospastic angina.

**To proceed, the following is needed:**
- Mechanistic evidence supporting a role in coronary vasospasm
- Direct clinical or preclinical studies in Prinzmetal angina
- Review of TGA Product Information warnings and contraindications
- A safety assessment covering digoxin's narrow therapeutic window and the interactions listed above

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lanoxin (digoxin) prescribing information, Covis Pharma US, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9ec84cac-6ecc-43dc-8006-6ccc029e2707) |
| 2026-12-25 | PBS listing facts for Australia (counted over 3 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 6 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

