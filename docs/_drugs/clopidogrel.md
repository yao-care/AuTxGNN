---
layout: default
title: Clopidogrel
parent: Model Prediction Only (L5)
nav_order: 176
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-24
description: "Clopidogrel: predicted new indication Migraine disorder (evidence level L5). Approved use: Acute coronary syndrome, intracranial embolism…"
monitor_inn: "Clopidogrel"
predicted_indications: ["migraine with brainstem aura", "migraine disorder", "osteoarthritis", "tendinitis", "myositis fibrosa", "idiopathic granulomatous myositis", "rheumatoid arthritis"]
---

# Clopidogrel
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

## Clopidogrel: From Acute Coronary Syndrome to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Clopidogrel is an antiplatelet drug originally used for acute coronary syndrome, intracranial embolism and ST-elevation myocardial infarction.
The TxGNN model's top-ranked prediction is migraine with brainstem aura. The better-supported prediction is **migraine disorder** (rank 2), particularly migraine in patients with a patent foramen ovale (PFO), with **6 registered clinical trials** (3 directly testing clopidogrel or related antithrombotic therapy) and **20 publications** supporting this direction.

The report evaluates **migraine disorder** as the lead indication. The rank 1 entry, migraine with brainstem aura, has no registered trials and relies on extrapolation from PFO-associated migraine with aura. The remaining predictions (osteoarthritis, tendinitis, myositis fibrosa, idiopathic granulomatous myositis, rheumatoid arthritis, osteoarthritis susceptibility, pseudoachondroplasia, fibromyalgia) have no meaningful supporting evidence and are summarised at the end.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Acute coronary syndrome, intracranial embolism, ST-elevation myocardial infarction (from the knowledge graph; the ARTG entry has no indication text recorded) |
| Predicted New Indication | Migraine disorder (lead candidate; rank 1 was migraine with brainstem aura) |
| TxGNN Prediction Score | 0.9944 (migraine disorder); 0.9944 (migraine with brainstem aura) |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (6 of 6 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 6 (valid: 6) |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for clopidogrel: "Clopidogrel is an inhibitor of platelet activation and aggregation through the irreversible binding of its active metabolite to the P2Y 12 class of ADP receptors on platelets." ([DailyMed: Plavix (clopidogrel) prescribing information, Sanofi-Aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de8b0b67-eb25-4684-83b5-7ad785314227), label version 2025-05-30; accessed 2026-11-19.) Clopidogrel is an oral antiplatelet agent that is well known to act through P2Y12 receptor antagonism. Its efficacy in acute coronary syndrome and thrombotic events is established.

The proposed link to migraine runs through platelet activation. Migraine with aura is associated with PFO and other right-to-left shunts. Platelet activation and paradoxical microembolism, or release of vasoactive mediators such as serotonin across the shunt, are proposed triggers. Blocking platelet P2Y12 may therefore reduce attacks in this subgroup. Clinical reports also describe new-onset migraine after transcatheter closure of atrial septal defects, and clopidogrel has been associated with improvement in these patients.

The applicability appears limited to a PFO or aura subpopulation. For migraine with brainstem aura specifically, the evidence is extrapolated from migraine with aura generally. P2Y12 receptors have also been implicated in animal models of migraine (microglial activation, nitroglycerin-induced model), but these are preclinical findings only.

---

## Clinical Trial Evidence

Trials for migraine disorder (the rank 1 prediction has no registered trials):

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT05546320](https://clinicaltrials.gov/study/NCT05546320) (COMPETE) | Phase 2 | Completed | 1000 | Anticoagulation vs antiplatelet therapy (including clopidogrel) vs migraine therapy in migraine with PFO; results published in 2026 (PMID 42526943) |
| [NCT00799045](https://clinicaltrials.gov/study/NCT00799045) (CANOA) | Phase 4 | Completed | 220 | Clopidogrel added to aspirin to prevent new-onset migraine after transcatheter ASD closure |
| [NCT02938182](https://clinicaltrials.gov/study/NCT02938182) | Phase 4 | Unknown | 50 | Prophylactic effectiveness of clopidogrel in migraine with right-to-left shunt; small, status unverified |
| [NCT04946734](https://clinicaltrials.gov/study/NCT04946734) (SPRING) | Phase 3 | Active, not recruiting | 440 | PFO closure vs medicine for migraine; device trial, medicine is the comparator (context only) |
| [NCT00562289](https://clinicaltrials.gov/study/NCT00562289) (CLOSE) | Phase 3 | Completed | 664 | PFO closure vs anticoagulants vs antiplatelets for stroke recurrence; migraine not the primary outcome |
| [NCT04100135](https://clinicaltrials.gov/study/NCT04100135) | Not applicable | Terminated | 7 | GORE septal occluder device study; not drug evidence |

No ANZCTR identifiers were included in the data compiled for this report.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42526943](https://pubmed.ncbi.nlm.nih.gov/42526943/) | 2026 | RCT (multicentre, open label) | BMJ | Efficacy and safety of antithrombotic treatment for migraine prevention in patients with PFO (COMPETE) |
| [26551304](https://pubmed.ncbi.nlm.nih.gov/26551304/) | 2015 | RCT | JAMA | CANOA: clopidogrel plus aspirin vs aspirin alone for migraine after ASD closure |
| [32965476](https://pubmed.ncbi.nlm.nih.gov/32965476/) | 2021 | RCT (1-year follow-up) | JAMA Cardiol | CANOA one-year results after clopidogrel cessation at 3 months |
| [24836213](https://pubmed.ncbi.nlm.nih.gov/24836213/) | 2014 | RCT (pilot) | Cephalalgia | Pilot randomised study of clopidogrel as migraine prophylaxis |
| [39989443](https://pubmed.ncbi.nlm.nih.gov/39989443/) | 2025 | Systematic review | Headache | Role of antithrombotic drugs in migraine prevention |
| [40144614](https://pubmed.ncbi.nlm.nih.gov/40144614/) | 2025 | Systematic review | Indian J Thorac Cardiovasc Surg | Incidence and management of new-onset headache after transcatheter ASD closure |
| [32848048](https://pubmed.ncbi.nlm.nih.gov/32848048/) | 2020 | Cohort/case series | J Investig Med | Clopidogrel 75 mg/day as add-on prophylaxis in drug-refractory migraine with PFO |
| [30478066](https://pubmed.ncbi.nlm.nih.gov/30478066/) | 2018 | Retrospective review | Neurology | Off-label thienopyridine therapy in migraineurs with PFO |
| [24770421](https://pubmed.ncbi.nlm.nih.gov/24770421/) | 2014 | Retrospective review | Cephalalgia | Clopidogrel as primary therapy for migraineurs with right-to-left shunt |
| [16103551](https://pubmed.ncbi.nlm.nih.gov/16103551/) | 2005 | Cohort | Heart | Clopidogrel reduced migraine with aura after closure of PFO and ASD |

Related but non-clopidogrel evidence includes a ticagrelor open-label pilot (PMID 30478067) and the PRIMA trial of PFO closure (PMID 26908949), which tested a device rather than a drug.

---

<!-- review:begin au-lt-20261225-clopidogrel-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Clopidogrel as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00977938](https://clinicaltrials.gov/study/NCT00977938) | The Dual Antiplatelet Therapy Study (DAPT Study) | Phase 4 | Completed | 25682 | St. Vincents Hospital Sydney · Prince of Wales Eastern Heart · Royal Adelaide Hospital and 6 more site(s) | 2009-10 – 2014-06 |
| [NCT00153062](https://clinicaltrials.gov/study/NCT00153062) | PRoFESS - Prevention Regimen For Effectively Avoiding Second Strokes | Phase 4 | Completed | 20332 | 9.159.2444 Boehringer Ingelheim Investigational Site · 9.159.2449 Boehringer Ingelheim Investigational Site · 9.159.2448 Boehringer Ingelheim Investigational Site and 7 more site(s) | 2003-08 |
| [NCT02777580](https://clinicaltrials.gov/study/NCT02777580) | STrategic Reperfusion in Elderly Patients Early After Myocardial Infarction | Phase 4 | Completed | 609 | Liverpool Hospital - Cardiology Department | 2017-08-01 – 2023-09-30 |
| [NCT00335452](https://clinicaltrials.gov/study/NCT00335452) | Clopidogrel Optimal Loading Dose Usage to Reduce Recurrent EveNTs/Optimal Antiplatelet Strategy for InterventionS | Phase 3 | Completed | 25086 | sanofi-aventis Australia & New Zealand administrative office | 2006-06 – 2009-09 |
| [NCT06352632](https://clinicaltrials.gov/study/NCT06352632) | ACT-GLOBAL Adaptive Platform Trial for Stroke | Phase 3 | Recruiting | 20000 | The George Institute for Global Health | 2024-09-26 – 2034-09 |
| [NCT00391872](https://clinicaltrials.gov/study/NCT00391872) | A Comparison of Ticagrelor (AZD6140) and Clopidogrel in Patients With Acute Coronary Syndrome | Phase 3 | Completed | 18624 | Research Site | 2006-10 – 2009-03 |
| [NCT01813435](https://clinicaltrials.gov/study/NCT01813435) | GLOBAL LEADERS: A Clinical Study Comparing Two Forms of Anti-platelet Therapy After Stent Implantation | Phase 3 | Completed | 15991 | Research centre Brisbane, 6101 · Research centre Melbourne, 6104 · Research centre Melbourne, 6105 | 2013-07-01 – 2018-04-26 |
| [NCT00050817](https://clinicaltrials.gov/study/NCT00050817) | Clopidogrel for High Atherothrombotic Risk and Ischemic Stabilization, Management and Avoidance (CHARISMA) | Phase 3 | Completed | 15603 | Sanofi-aventis Administrative Office | 2002-10 – 2005-08 |
| [NCT00699998](https://clinicaltrials.gov/study/NCT00699998) | A Comparison of Prasugrel and Clopidogrel in Acute Coronary Syndrome Subjects | Phase 3 | Completed | 9326 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2008-06 – 2012-04 |
| [NCT00249873](https://clinicaltrials.gov/study/NCT00249873) | Atrial Fibrillation Clopidogrel Trial With Irbesartan for Prevention of Vascular Events (ACTIVE A) | Phase 3 | Completed | 7554 | Sanofi-Aventis Administrative Office | 2003-06 – 2009-03 |
| [NCT00243178](https://clinicaltrials.gov/study/NCT00243178) | Atrial Fibrillation Clopidogrel Trial With Irbesartan for Prevention of Vascular Events (ACTIVE W) | Phase 3 | Terminated | 6706 | Sanofi-Aventis Administrative Office | 2003-07 – 2005-09 |
| [NCT00557921](https://clinicaltrials.gov/study/NCT00557921) | Clopidogrel and the Optimization of Gastrointestinal Events (COGENT-1) | Phase 3 | Terminated | 5000 | The Canberra Hospital · Coffs Harbour Cardiology · Cardiac Research Institute and 9 more site(s) | 2007-12 – 2009-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 21 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-clopidogrel-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8358X | Iscover | Clopidogrel | Tablet 75 mg (as hydrogen sulfate) | Valid |
| 9296G | DuoPlidogrel | clopidogrel + aspirin | Tablet 75 mg (as hydrogen sulfate)-100 mg | Valid |
| 9354H | Clovix 75 | Clopidogrel | Tablet 75 mg (as besilate) | Valid |
| 13365K | Clovix 75 | Clopidogrel | Tablet 75 mg (as besilate) | Valid |
| 13399F | Iscover | Clopidogrel | Tablet 75 mg (as hydrogen sulfate) | Valid |
| 13427Q | DuoPlidogrel | clopidogrel + aspirin | Tablet 75 mg (as hydrogen sulfate)-100 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the table above are oral tablets: single-ingredient clopidogrel and clopidogrel with aspirin; the table shows the current PBS Schedule status of each. Migraine is not an approved indication.

<!-- review:begin au-lic-20261117-clopidogrel-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Only one oral single-ingredient product is listed." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-clopidogrel-1 -->

---

<!-- review:begin au-lf-20261225-clopidogrel-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Clopidogrel the data hold 6 PBS item(s): 6 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 75 mg (as besilate) | 2 |
| Form and strength | Tablet 75 mg (as hydrogen sulfate) | 2 |
| Form and strength | Tablet 75 mg (as hydrogen sulfate)-100 mg | 2 |
| Brand listed on the PBS | Clovix 75 | 2 |
| Brand listed on the PBS | Iscover | 2 |
| Brand listed on the PBS | DuoPlidogrel | 2 |
| Ingredient(s) | Clopidogrel | 4 |
| Ingredient(s) | clopidogrel + aspirin | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 6 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-clopidogrel-1 -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph** (these are not label text): acute liver failure, hepatitis, blood coagulation disease, injury, thrombocytopenic purpura, active peptic ulcer disease and intracranial haemorrhage.
- **Drug interactions:** 100 interactions were identified. Major interactions include:
  - Proton pump inhibitors: rabeprazole, omeprazole, esomeprazole
  - Pioglitazone
  - Loperamide
  - Repaglinide
  - Moderate interactions include acetylsalicylic acid, morphine, bupropion, cimetidine, clarithromycin, lansoprazole and pantoprazole.
- **Bleeding risk:** the literature includes reports of intracerebral haemorrhage with celecoxib co-administration and spontaneous haemarthrosis with clopidogrel plus aspirin. This is relevant to a migraine population, which commonly uses NSAIDs.

Please refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Migraine disorder has the strongest support among the predictions (L2). A completed Phase 4 RCT (CANOA), a pilot RCT and a large Phase 2 randomised trial (COMPETE, published in BMJ in 2026) provide clinical signals. However, no Phase 3 RCT directly tests clopidogrel for migraine, the benefit appears confined to PFO or aura subpopulations, and bleeding and drug interaction burdens are significant.

**To proceed, the following is needed:**
- Detailed review of the COMPETE and CANOA results, including bleeding outcomes and effect size in patients with and without PFO
- Phase 3 evidence or a confirmatory trial in a PFO-associated migraine population
- Patient selection criteria (PFO or right-to-left shunt confirmation, refractory migraine) and a bleeding-risk and DDI management plan, especially for PPIs and NSAIDs
- Mechanism of action data and TGA Product Information warnings and contraindications
- Evidence specific to migraine with brainstem aura before any subtype-specific use

**Other predictions (all Hold):**
- **Rheumatoid arthritis and osteoarthritis:** the literature suggests possible harm (clopidogrel-associated inflammatory arthritis) or lower osteoarthritis risk with ticagrelor than with clopidogrel, not clopidogrel benefit.
- **Tendinitis, fibromyalgia and osteoarthritis susceptibility:** the retrieved papers are irrelevant to clopidogrel efficacy.
- **Myositis fibrosa, idiopathic granulomatous myositis and pseudoachondroplasia:** prediction only, with no trials, literature or plausible mechanism.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Plavix (clopidogrel) prescribing information, Sanofi-Aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de8b0b67-eb25-4684-83b5-7ad785314227) |
| 2026-12-25 | PBS listing facts for Australia (counted over 6 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

