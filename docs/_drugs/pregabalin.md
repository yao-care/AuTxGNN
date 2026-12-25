---
layout: default
title: Pregabalin
parent: Model Prediction Only (L5)
nav_order: 602
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
monitor_inn: "Pregabalin"
predicted_indications: ["tendinitis", "myositis fibrosa", "idiopathic granulomatous myositis", "inclusion body myositis", "migraine disorder", "migraine with brainstem aura"]
description: "Pregabalin: predicted new indication Tendinitis (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Pregabalin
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

## Pregabalin: Tendinitis (top-ranked); osteoarthritis has the strongest supporting evidence (tendinitis)
{: .text-alpha }

## One-Sentence Summary

Pregabalin is a gabapentinoid originally used for anxiety disorder, fibromyalgia, myofascial pain syndrome and postherpetic neuralgia.
The TxGNN model's top-ranked prediction is **tendinitis**, but it has **no registered clinical trials** and only **indirect literature**. Better-supported predicted directions are **osteoarthritis** (9 relevant trials, 1 meta-analysis), **headache disorder** and **migraine disorder**.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Tendinitis (top-ranked); osteoarthritis has the strongest supporting evidence (tendinitis) |
| TxGNN Prediction Score | 0.9971 |
| Evidence Level | L5 for tendinitis (L1 for osteoarthritis and headache disorder; L2 for migraine disorder) |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold for tendinitis; Proceed with Guardrails is worth considering for osteoarthritis pain |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for pregabalin: "Pregabalin binds with high affinity to the alpha 2 ‑delta site (an auxiliary subunit of voltage‑gated calcium channels) in central nervous system tissues. Although the mechanism of action of pregabalin has not been fully elucidated, results with genetically modified mice and with compounds structurally related to pregabalin (such as gabapentin) suggest that binding to the alpha 2 ‑delta subunit may be involved in pregabalin’s anti‑nociceptive and antiseizure effects in animals." ([DailyMed: Lyrica Cr (pregabalin) prescribing information, Viatris Specialty LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f280bbd8-2af2-444a-bd96-e409337ca6dd), label version 2026-03-12; accessed 2026-11-19.) Pregabalin is generally understood to bind the alpha2-delta subunit of voltage-gated calcium channels. This reduces excitatory neurotransmitter release and dampens neuropathic and central-sensitisation pain signalling. This is consistent with its established use in postherpetic neuralgia and fibromyalgia.

For **tendinitis**, the link is indirect. Tendinitis is mainly inflammatory and mechanical, so pregabalin could plausibly help only with neuropathic pain components, such as nerve impingement. The very high TxGNN score is not supported by direct clinical data. The retrieved literature consists of a fluoroquinolone-associated disability report, an editorial on piriformis syndrome, a case report of nerve impingement after a marathon and two perioperative rotator cuff repair studies (one RCT, one retrospective cohort). None test pregabalin as a treatment for tendinitis itself.

The other predictions are more plausible:

- This would be symptom control, not disease modification.
- **Migraine and headache disorders:** Preclinical work shows pregabalin raises the threshold for cortical spreading depression, a plausible basis for migraine prophylaxis.
- **Myositis fibrosa, idiopathic granulomatous myositis, inclusion body myositis, osteoarthritis susceptibility and atrophoderma vermiculata:** These are prediction-only, with no supportive evidence. Any role would be limited to symptomatic pain relief at most.

## Clinical Trial Evidence

There are **no registered clinical trials** for tendinitis. Findings are summarised from registry descriptions only, and results have not been verified.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00442546](https://clinicaltrials.gov/study/NCT00442546) | Phase 3 | Completed | 307 | Multicentre, double-blind, placebo-controlled study of pregabalin for post-operative pain after total knee arthroplasty |
| [NCT04532684](https://clinicaltrials.gov/study/NCT04532684) | Phase 4 | Completed | 66 | Duloxetine vs pregabalin in knee osteoarthritis with mixed-type pain |
| [NCT00581685](https://clinicaltrials.gov/study/NCT00581685) | Phase 3 | Completed | 31 | Pregabalin plus celecoxib around total hip arthroplasty; small perioperative study |
| [NCT05447364](https://clinicaltrials.gov/study/NCT05447364) | Phase 4 | Completed | 82 | 75 mg vs 150 mg pregabalin for pain after total knee arthroplasty |
| [NCT03604354](https://clinicaltrials.gov/study/NCT03604354) | Phase 4 | Completed | 95 | Tapentadol vs pregabalin for post-operative pain after knee arthroplasty |
| [NCT05322681](https://clinicaltrials.gov/study/NCT05322681) | NA | Unknown | 90 | Pregabalin for neuropathic pain after knee arthroplasty in patients without central sensitisation |
| [NCT05254652](https://clinicaltrials.gov/study/NCT05254652) | NA | Unknown | 90 | Pregabalin in centrally sensitised patients treated with duloxetine after knee arthroplasty |
| [NCT06328062](https://clinicaltrials.gov/study/NCT06328062) | NA | Recruiting | 80 | Mirogabalin vs pregabalin after knee arthroplasty |
| [NCT07598474](https://clinicaltrials.gov/study/NCT07598474) | NA | Recruiting | 35 | Pregabalin hydrogel phonophoresis with calf muscle technique in Grade III knee OA |

Other predicted indications with trials:

  - [NCT06271486](https://clinicaltrials.gov/study/NCT06271486): Phase 3, completed, n=75. Pregabalin as an alternative to epidural blood patch for postdural puncture headache.
  - [NCT03910088](https://clinicaltrials.gov/study/NCT03910088): Phase 4, completed, n=30. Pregabalin vs hydrocortisone for postdural puncture headache.
- **Migraine disorder:** [NCT00447369](https://clinicaltrials.gov/study/NCT00447369) (Phase 3, n=70, pregabalin vs sodium valproate) was **withdrawn**, so it yields no efficacy data.

## Literature Evidence

No literature directly addresses pregabalin for tendinitis. The most relevant publications for the better-supported indications are listed below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42481863](https://pubmed.ncbi.nlm.nih.gov/42481863/) | 2026 | Systematic review/Meta-analysis | Inflammopharmacology | Effect of pregabalin on pain and function in knee osteoarthritis (RCT meta-analysis) |
| [23918578](https://pubmed.ncbi.nlm.nih.gov/23918578/) | 2013 | RCT | Yonsei Med J | Meloxicam plus pregabalin for knee osteoarthritis pain |
| [35442367](https://pubmed.ncbi.nlm.nih.gov/35442367/) | 2022 | Comparative clinical study | Rev Assoc Med Bras | Duloxetine vs pregabalin on pain and function in knee osteoarthritis |
| [29066930](https://pubmed.ncbi.nlm.nih.gov/29066930/) | 2017 | Randomised clinical study | J Pain Res | Pregabalin or duloxetine vs placebo for hand osteoarthritis pain |
| [39388181](https://pubmed.ncbi.nlm.nih.gov/39388181/) | 2024 | Network meta-analysis | JAMA Netw Open | Preventive medications in paediatric migraine |
| [37637787](https://pubmed.ncbi.nlm.nih.gov/37637787/) | 2023 | RCT | Iran J Child Neurol | Pregabalin vs sodium valproate in paediatric migraine prophylaxis |
| [26024701](https://pubmed.ncbi.nlm.nih.gov/26024701/) | 2015 | RCT | Acta Med Iran | Propranolol vs pregabalin for childhood migraine prophylaxis |
| [28223480](https://pubmed.ncbi.nlm.nih.gov/28223480/) | 2017 | Preclinical | PNAS | Pregabalin inhibits cortical spreading depression in vivo |
| [34052386](https://pubmed.ncbi.nlm.nih.gov/34052386/) | 2022 | RCT | Arthroscopy | Perioperative pregabalin vs interscalene block after rotator cuff repair (tendon-related, postoperative pain) |
| [39688824](https://pubmed.ncbi.nlm.nih.gov/39688824/) | 2024 | Clinical study | Pain Physician | Prednisolone vs pregabalin for post-dural puncture headache |

<!-- review:begin au-lt-20261225-pregabalin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Pregabalin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00313820](https://clinicaltrials.gov/study/NCT00313820) | Efficacy Of Pregabalin In Subjects With Post-Stroke Central Neuropathic Pain | Phase 4 | Completed | 220 | Pfizer Investigational Site | 2006-08 – 2008-09 |
| [NCT00380874](https://clinicaltrials.gov/study/NCT00380874) | Prevention And Treatment Of Chemotherapy-Induced Peripheral Neuropathy In Subjects With Advanced Colorectal Cancer | Phase 4 | Terminated | 64 | Pfizer Investigational Site | 2007-01 – 2008-03 |
| [NCT02187159](https://clinicaltrials.gov/study/NCT02187159) | Treatment of Pain Associated With Fibromyalgia | Phase 3 | Completed | 1270 | Camperdown · Campsie · Coffs Harbour and 8 more site(s) | 2014-11 – 2016-07-07 |
| [NCT01089556](https://clinicaltrials.gov/study/NCT01089556) | A Study in Painful Diabetic Neuropathy | Phase 3 | Completed | 811 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Mon - Fri from 9 AM to 5 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician. | 2010-03 – 2011-11 |
| [NCT00333866](https://clinicaltrials.gov/study/NCT00333866) | Randomized, Double-Blind, Placebo-Controlled Trial Of Pregabalin In Patients With Fibromyalgia. | Phase 3 | Completed | 747 | Pfizer Investigational Site | 2006-07 – 2007-11 |
| [NCT00551135](https://clinicaltrials.gov/study/NCT00551135) | Surgical Pain After Inguinal Hernia Repair (SPAIHR) | Phase 3 | Completed | 425 | Pfizer Investigational Site | 2008-01 – 2009-09 |
| [NCT00150293](https://clinicaltrials.gov/study/NCT00150293) | Evaluation of Long-Term Safety and Efficacy of Pregabalin in Patients With Partial Seizures. | Phase 3 | Completed | 337 | Pfizer Investigational Site | 2002-03 – 2005-11 |
| [NCT00141245](https://clinicaltrials.gov/study/NCT00141245) | To Evaluate Long-Term Safety and Efficacy of Pregabalin in Patients With Partial Seizures. | Phase 3 | Completed | 325 | Pfizer Investigational Site | 1998-10 – 2005-11 |
| [NCT00141375](https://clinicaltrials.gov/study/NCT00141375) | To Evaluate Long-Term Safety and Efficacy of Pregabalin in the Treatment of Neuropathic Pain After Spinal Cord Injury. | Phase 3 | Completed | 132 | Pfizer Investigational Site | 2002-08 – 2006-01 |
| [NCT04499209](https://clinicaltrials.gov/study/NCT04499209) | Pharmacokinetics Study of XG005 Capsule | Phase 1 | Completed | 50 | Linear Clinical Research Ltd | 2017-10-16 – 2018-03-19 |
| [NCT00978341](https://clinicaltrials.gov/study/NCT00978341) | Study to Determine if a Reduction in Pain Can be Measured in Spinal Cord Injured Patients Using a New Study Design | N/A | Terminated | 15 | Pfizer Investigational Site | 2007-02 – 2008-10 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 11 record(s) found; 11 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-pregabalin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2335X | Lyzalon | Pregabalin | Capsule 75 mg | Valid |
| 2348N | Lyzalon | Pregabalin | Capsule 25 mg | Valid |
| 2355Y | Lyzalon | Pregabalin | Capsule 150 mg | Valid |
| 2363J | Lyzalon | Pregabalin | Capsule 300 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-pregabalin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Pregabalin the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 75 mg | 1 |
| Form and strength | Capsule 25 mg | 1 |
| Form and strength | Capsule 150 mg | 1 |
| Form and strength | Capsule 300 mg | 1 |
| Brand listed on the PBS | Lyzalon | 4 |
| Ingredient(s) | Pregabalin | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-pregabalin-1 -->

## Safety Considerations

- **Contraindications from the knowledge graph:** The TxGNN knowledge graph lists drug-disease contraindication links, which are not drawn from label text. They include thrombocytopenia, several forms of angioedema, myopathy and other muscle diseases (including rhabdomyolysis), impaired renal function and atrioventricular block. Some of these may reflect warnings and precautions, so they should be checked against the PI.
- **Drug interactions:** The interaction screen returned 100 records. The **Major** interactions identified are with **morphine** (including liposomal morphine), which is consistent with additive central nervous system and respiratory depression. **Moderate** interactions include diphenoxylate, difenoxin, dronabinol, nabilone, opium, metoclopramide, sibutramine and the thiazolidinediones (pioglitazone, rosiglitazone, troglitazone).
- Sexual dysfunction and abuse potential have also been described.

For label warnings and contraindications, please refer to the TGA-approved Product Information (PI).

## Conclusion and Next Steps

**Decision: Hold (tendinitis)**

**Rationale:**
- The tendinitis prediction has the highest TxGNN score (0.9971) but no registered trials and only indirect literature. The mechanistic link is limited to possible neuropathic pain components.
- Their evidence concerns symptom control in specific settings, so they would need cautious, guarded evaluation.

**To proceed, the following is needed:**
- Mechanism of action data and the TGA Product Information (including approved indications, warnings and contraindications), both currently missing
- For tendinitis, a focused literature review or a pilot trial in tendinopathy with neuropathic features
- A plan for managing opioid co-prescribing and renal impairment

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lyrica Cr (pregabalin) prescribing information, Viatris Specialty LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f280bbd8-2af2-444a-bd96-e409337ca6dd) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 11 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

