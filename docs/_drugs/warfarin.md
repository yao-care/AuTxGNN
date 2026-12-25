---
layout: default
title: Warfarin
parent: Model Prediction Only (L5)
nav_order: 787
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-24
description: "Warfarin: predicted new indication Heparin cofactor 2 deficiency (evidence level L5). Approved use: Pulmonary embolism, thrombotic disease, intracranial embolism"
monitor_inn: "Warfarin"
predicted_indications: ["heparin cofactor 2 deficiency", "factor 5 excess with spontaneous thrombosis", "antithrombin deficiency type 2", "thrombophilia", "rheumatoid arthritis", "breast fibrocystic disease", "benign mammary dysplasia"]
---

# Warfarin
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

## Warfarin: From Thrombotic Disease to heparin cofactor 2 deficiency
{: .text-alpha }

## One-Sentence Summary

Warfarin is an oral vitamin K antagonist anticoagulant, originally used for pulmonary embolism, thrombotic disease and intracranial embolism.
The TxGNN model predicts it may be useful for **heparin cofactor II deficiency**, an inherited thrombophilia.
Support is limited to **3 case reports** and **no registered clinical trials**, and the prediction is largely an extension of its existing thrombotic indication rather than true repurposing.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Pulmonary embolism, thrombotic disease, intracranial embolism (the ARTG entry in the data compiled for this report has no approved indication text) |
| Predicted New Indication | Heparin cofactor 2 deficiency |
| TxGNN Prediction Score | 0.9987 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for warfarin: "Warfarin acts by inhibiting the synthesis of vitamin K-dependent clotting factors, which include Factors II, VII, IX, and X, and the anticoagulant proteins C and S. Vitamin K is an essential cofactor for the post ribosomal synthesis of the vitamin K-dependent clotting factors. Vitamin K promotes the biosynthesis of γ-carboxyglutamic acid residues in the proteins that are essential for biological activity." ([DailyMed: Jantoven (warfarin sodium) prescribing information, Upsher-Smith Laboratories, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=19a69a72-ac5d-45d5-a94d-a5aaecbe4730), label version 2026-10-28; accessed 2026-11-19.) Based on known pharmacology, warfarin is a vitamin K antagonist that reduces synthesis of clotting factors II, VII, IX and X. Its efficacy in venous thromboembolism is well established.

Heparin cofactor II deficiency is an inherited thrombophilia, so patients are prone to venous thrombosis. Long-term oral anticoagulation is a plausible management option, and the case reports describe patients with thrombosis treated with warfarin. This is essentially an extension of the existing thrombotic-disease indication to a specific at-risk population, not a new mechanism of action.

Other high-scoring predictions have weaker support. Antithrombin deficiency type 2 (rank 3) and thrombophilia (rank 4) are also close to the original use. Rheumatoid arthritis, the breast conditions and migraine are explained mainly by drug-interaction studies or anecdotal reports, not by a therapeutic mechanism.

## Clinical Trial Evidence

Currently no related clinical trials registered for heparin cofactor II deficiency.

For context, the broader thrombophilia prediction (rank 4) has one trial:

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00895505](https://clinicaltrials.gov/study/NCT00895505) | Phase 3 | Unknown | 300 | D-dimer-guided duration of oral anticoagulant secondary prophylaxis after unprovoked DVT. It tests a duration strategy, not warfarin efficacy itself. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2214444](https://pubmed.ncbi.nlm.nih.gov/2214444/) | 1990 | Case report | Kyobu Geka | Adolescent with familial heparin cofactor II deficiency and a right ventricular thrombus mimicking a myxoma; the thrombus was surgically removed. |
| [2033902](https://pubmed.ncbi.nlm.nih.gov/2033902/) | 1991 | Case report | Nihon Kyobu Shikkan Gakkai Zasshi | Woman with congenital antithrombin deficiency and repeated thrombosis, treated with warfarin for 7 years. This is a related antithrombin deficiency report, not heparin cofactor II deficiency. |
| [11570053](https://pubmed.ncbi.nlm.nih.gov/11570053/) | 2001 | Case report (family) | J UOEH | Family with multiple thromboses, including infant onset; one child developed recurrent DVT despite warfarin. Known hereditary thrombophilias were excluded. |

<!-- review:begin au-lt-20261225-warfarin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Warfarin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00182104](https://clinicaltrials.gov/study/NCT00182104) | International Multi Centre Randomized Clinical Trial Of Anticoagulation In Children Following Fontan Procedures | Phase 4 | Completed | 111 | Royal Children's Hospital | 1998-08 – 2005-07 |
| [NCT00781391](https://clinicaltrials.gov/study/NCT00781391) | Global Study to Assess the Safety and Effectiveness of Edoxaban (DU-176b) vs Standard Practice of Dosing With Warfarin in Patients With Atrial Fibrill… | Phase 3 | Completed | 21105 | Broken Hill · East Gosford · Carina Heights and 10 more site(s) | 2008-11 – 2013-05 |
| [NCT00412984](https://clinicaltrials.gov/study/NCT00412984) | Apixaban for the Prevention of Stroke in Subjects With Atrial Fibrillation | Phase 3 | Completed | 20976 | Local Institution | 2006-12-31 – 2011-05-25 |
| [NCT00262600](https://clinicaltrials.gov/study/NCT00262600) | Randomized Evaluation of Long Term Anticoagulant Therapy (RE-LY) With Dabigatran Etexilate | Phase 3 | Completed | 18113 | 1160.26.0508 Boehringer Ingelheim Investigational Site · 1160.26.0510 Boehringer Ingelheim Investigational Site · 1160.26.0505 Boehringer Ingelheim Investigational Site and 7 more site(s) | 2005-12 |
| [NCT00403767](https://clinicaltrials.gov/study/NCT00403767) | An Efficacy and Safety Study of Rivaroxaban With Warfarin for the Prevention of Stroke and Non-Central Nervous System Systemic Embolism in Patients Wi… | Phase 3 | Completed | 14269 | Adelaide · Auchenflower · Bedford Park and 27 more site(s) | 2006-12 – 2010-09 |
| [NCT00986154](https://clinicaltrials.gov/study/NCT00986154) | Comparative Investigation of Low Molecular Weight (LMW) Heparin/Edoxaban Tosylate (DU176b) Versus (LMW) Heparin/Warfarin in the Treatment of Symptomat… | Phase 3 | Completed | 8292 | Investigational Site 4205 · Investigational Site 4209 · Investigational Site 4210 and 9 more site(s) | 2009-10 – 2013-04 |
| [NCT00643201](https://clinicaltrials.gov/study/NCT00643201) | Efficacy and Safety Study of Apixaban for the Treatment of Deep Vein Thrombosis or Pulmonary Embolism | Phase 3 | Completed | 5614 | Local Institution | 2008-07 – 2013-03 |
| [NCT00070655](https://clinicaltrials.gov/study/NCT00070655) | Evaluating the Use of SR34006 Compared to Warfarin or Acenocoumarol in Patients With Atrial Fibrillation (AMADEUS) | Phase 3 | Completed | 4673 | Bondi Junction, Cairns, Camperdown, Miranda, Perth · Concord Repartiation General Hospital · South Australia, Tasmania, Victoria | 2003-09 – 2006-03 |
| [NCT00580216](https://clinicaltrials.gov/study/NCT00580216) | Evaluation of Weekly Idrabiotaparinux Sodium Versus Oral Adjusted-dose Warfarin to Prevent Stroke and Systemic Thromboembolic Events in Patients With… | Phase 3 | Terminated | 3773 | Sanofi-Aventis Investigational Site Number 036006 · Sanofi-Aventis Investigational Site Number 036003 · Sanofi-Aventis Investigational Site Number 036008 and 5 more site(s) | 2007-12 – 2010-10 |
| [NCT00345618](https://clinicaltrials.gov/study/NCT00345618) | Clinical Study Assessing Idrabiotaparinux Sodium Injections Once-weekly in Pulmonary Embolism Therapeutic Approach | Phase 3 | Completed | 3202 | sanofi-aventis Australia & New Zealand administrative office | 2006-06 – 2010-10 |
| [NCT00329238](https://clinicaltrials.gov/study/NCT00329238) | Secondary Prevention of Venous Thrombo Embolism (VTE). | Phase 3 | Completed | 2867 | 1160.47.61002 Princess Alexandra Hospital · 1160.47.61004 Boehringer Ingelheim Investigational Site · 1160.47.61003 Boehringer Ingelheim Investigational Site and 3 more site(s) | 2006-05 |
| [NCT02164864](https://clinicaltrials.gov/study/NCT02164864) | Evaluation of Dual Therapy With Dabigatran vs. Triple Therapy With Warfarin in Patients With AF That Undergo a PCI With Stenting (REDUAL-PCI) | Phase 3 | Completed | 2725 | Pendlebury Research · Gosford Hospital · Royal North Shore Hospital and 5 more site(s) | 2014-07-22 – 2017-06-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 23 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-warfarin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2209G | Coumadin | Warfarin | Tablet containing warfarin sodium 2 mg | Valid |
| 2211J | Coumadin | Warfarin | Tablet containing warfarin sodium 5 mg | Valid |
| 2843P | Coumadin | Warfarin | Tablet containing warfarin sodium 1 mg | Valid |
| 2844Q | Marevan | Warfarin | Tablet containing warfarin sodium 3 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-warfarin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Warfarin the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing warfarin sodium 2 mg | 1 |
| Form and strength | Tablet containing warfarin sodium 5 mg | 1 |
| Form and strength | Tablet containing warfarin sodium 1 mg | 1 |
| Form and strength | Tablet containing warfarin sodium 3 mg | 1 |
| Brand listed on the PBS | Coumadin | 3 |
| Brand listed on the PBS | Marevan | 1 |
| Ingredient(s) | Warfarin | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-warfarin-1 -->

## Cytotoxicity

Not applicable. Warfarin is an anticoagulant, not an antineoplastic drug.

## Safety Considerations

- **Contraindications flagged by the knowledge graph (not label text):** Warfarin has drug-disease contraindication links to conditions including liver failure and liver disease, impaired renal function, blood coagulation disease, hypertension, congestive heart failure, anaemia, cholestasis, hypothyroidism, nephrotic syndrome, psychotic and mental disorders, substance abuse/dependence, and chronic diarrhoeal disease. These must be checked against the TGA-approved Product Information (PI).
- **Drug interactions:** The compiled data shows 100 interactions, of which the first 20 were retrieved. Major interactions include **acetylsalicylic acid** and **metronidazole**. Moderate interactions include ranitidine, rabeprazole, doxycycline, amoxicillin, metformin, bupropion, aprepitant, mesalazine and several corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide). Minor interactions include acarbose, albiglutide and ascorbic acid.
- **Reported safety issue:** Warfarin-induced skin necrosis is a rare complication (0.01–0.1%), noted in the thrombophilia literature.

Please also refer to the TGA-approved Product Information (PI) for official warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Support for heparin cofactor II deficiency is limited to a few case reports, with no trials. The predicted use largely overlaps with warfarin's existing thrombotic-disease indication, so this is a population refinement rather than a new repurposing opportunity. Warfarin's bleeding risk and heavy interaction burden also call for caution.

**To proceed, the following is needed:**
- The TGA Product Information (warnings, contraindications and approved indications), since the label data is missing from the compiled data
- Mechanism of action data (for example, from DrugBank)
- Controlled or cohort data on warfarin in inherited thrombophilias, including heparin cofactor II deficiency
- Comparison with direct oral anticoagulants (DOACs), which are now first-line for secondary VTE prevention, although evidence in severe thrombophilia is limited (ISTH 2024 communication)
- A pharmacovigilance and INR monitoring plan, including interaction management

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Jantoven (warfarin sodium) prescribing information, Upsher-Smith Laboratories, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=19a69a72-ac5d-45d5-a94d-a5aaecbe4730) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

