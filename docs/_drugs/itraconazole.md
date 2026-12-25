---
layout: default
title: Itraconazole
parent: Model Prediction Only (L5)
nav_order: 397
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "Itraconazole"
predicted_indications: ["pneumocystosis"]
description: "Itraconazole: predicted new indication Pneumocystosis (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Itraconazole
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Itraconazole: Pneumocystosis
{: .text-alpha }

## One-Sentence Summary

Itraconazole is a triazole antifungal originally used for systemic fungal infections such as candidiasis, aspergillosis, histoplasmosis, blastomycosis and sporotrichosis.
The prediction is best treated as a model signal rather than an evidence-backed lead.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pneumocystosis |
| TxGNN Prediction Score | 0.9934 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for itraconazole: "In vitro studies have demonstrated that itraconazole inhibits the cytochrome P450-dependent synthesis of ergosterol, which is a vital component of fungal cell membranes." ([DailyMed: Sporanox (itraconazole) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a4d555fa-787c-40fb-bb7d-b0d4f7318fd0), label version 2026-07-13; accessed 2026-11-19.) Itraconazole is a triazole antifungal; this class inhibits CYP51 (lanosterol 14-alpha-demethylase), blocking ergosterol synthesis in fungal cell membranes. This is general class knowledge rather than data from the compiled record.

For pneumocystosis, the mechanistic link is weak. *Pneumocystis jirovecii* is fungal, but its membrane contains very little ergosterol (cholesterol is the main sterol), so the azole target is poorly relevant. The retrieved literature consists of general reviews on prophylaxis in transplant, HIV and neutropenic populations and histoplasmosis papers; none shows itraconazole efficacy against Pneumocystis.

By contrast, the lower-ranked predictions are mechanistically more coherent, because the pathogens are ergosterol-containing fungi (see the table of other predictions in the Conclusion).

---

## Clinical Trial Evidence

Currently no related clinical trials registered for pneumocystosis.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00000639](https://clinicaltrials.gov/study/NCT00000639) | NA | Completed | 400 | Amphotericin B with flucytosine vs amphotericin B alone in AIDS-associated cryptococcal meningitis, followed by a fluconazole vs itraconazole comparison |
| [NCT00012467](https://clinicaltrials.gov/study/NCT00012467) | Phase 2 | Completed | 60 | Interferon-gamma 1b added to standard antifungal therapy; the agents in standard therapy cannot be confirmed from the truncated title |

---

## Literature Evidence

The most relevant publications retrieved for pneumocystosis are listed below. None demonstrates efficacy of itraconazole against Pneumocystis.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [11737382](https://pubmed.ncbi.nlm.nih.gov/11737382/) | 2001 | Randomised placebo-controlled trial (Phase III) | HIV Medicine | Itraconazole capsules for prevention of deep fungal infections in immunodeficient HIV patients; the abstract excerpt does not report a Pneumocystis outcome |
| [15250025](https://pubmed.ncbi.nlm.nih.gov/15250025/) | 2004 | Review | Clin Infect Dis | Antimicrobial prophylaxis in febrile neutropenia; trimethoprim-sulfamethoxazole is highly effective against Pneumocystis pneumonia |
| [21418688](https://pubmed.ncbi.nlm.nih.gov/21418688/) | 2010 | Review | BMJ Clin Evid | Primary and secondary prophylaxis of opportunistic infections in HIV |
| [21973267](https://pubmed.ncbi.nlm.nih.gov/21973267/) | 2011 | Review | Clin Pharmacokinet | Penetration of antifungal and other anti-infective agents into pulmonary epithelial lining fluid |
| [2121456](https://pubmed.ncbi.nlm.nih.gov/2121456/) | 1990 | Review | Drugs | Therapy and prophylaxis of systemic protozoan infections, including Pneumocystis |
| [8016481](https://pubmed.ncbi.nlm.nih.gov/8016481/) | 1993 | Review | Semin Respir Infect | Infection after lung transplantation |
| [8397916](https://pubmed.ncbi.nlm.nih.gov/8397916/) | 1993 | Review | Curr Clin Top Infect Dis | Prophylaxis and treatment of infection in bone marrow transplant recipients |
| [26036497](https://pubmed.ncbi.nlm.nih.gov/26036497/) | 2015 | Cohort | Transplant Proc | Invasive fungal infections after kidney transplantation |
| [2233233](https://pubmed.ncbi.nlm.nih.gov/2233233/) | 1990 | Clinical review | Medicine | Disseminated histoplasmosis in AIDS |
| [36891307](https://pubmed.ncbi.nlm.nih.gov/36891307/) | 2023 | Case report and review | Front Immunol | *T. marneffei* and *P. jirovecii* coinfection in a child with a STAT1 mutation |

---

<!-- review:begin au-lt-20261225-itraconazole-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Itraconazole as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02621905](https://clinicaltrials.gov/study/NCT02621905) | Steady-State Comparative Bioavailability Study in Prophylaxis Patients of Lozanoc® 50 mg With Sporanox® 100 mg | Phase 4 | Completed | 40 | St Vincent's Hospital | 2015-11 – 2016-12 |
| [NCT07070232](https://clinicaltrials.gov/study/NCT07070232) | A Clinical Study to Test if an Investigational Treatment Called BNT326 is Safe and Potentially Beneficial When Used Alone or in Combination With Other… | Phase 1/2 | Recruiting | 1438 | Blacktown Hospital · St Vincent's Hospital Sydney · Melanoma Institute Australia and 6 more site(s) | 2025-08-12 – 2030-03 |
| [NCT05914116](https://clinicaltrials.gov/study/NCT05914116) | A Phase 1/2a Study of DB-1311/BNT324 in Advanced/Metastatic Solid Tumors | Phase 1/2 | Recruiting | 862 | Research Site 208 · Research Site 215 · Research Site 212 and 10 more site(s) | 2023-08-17 – 2028-05 |
| [NCT05384626](https://clinicaltrials.gov/study/NCT05384626) | A Study of Neladalkib (NVL-655) in Patients With Advanced NSCLC and Other Solid Tumors Harboring ALK Rearrangement or Activating ALK Mutation (ALKOVE-… | Phase 1/2 | Recruiting | 840 | Royal North Shore Hospital · Princess Alexandra Hospital · Peter MacCallum Cancer Centre | 2022-06-09 – 2028-01 |
| [NCT05150691](https://clinicaltrials.gov/study/NCT05150691) | A Phase 1/2a Study of DB-1303/BNT323 in Advanced/Metastatic Solid Tumors | Phase 1/2 | Recruiting | 796 | Scientia Clinical Research LTD · Macquarie Clinical Trials Unit · Integrated Clinical Oncology Network Pty Ltd (Icon) and 1 more site(s) | 2022-01-31 – 2027-10 |
| [NCT03513211](https://clinicaltrials.gov/study/NCT03513211) | Phase I/II Study of Hydroxychloroquine With Itraconazole With Biochemically Recurrent Prostate Cancer | Phase 1/2 | Completed | 12 | St Vincent's Hospital | 2018-08-23 – 2023-10-30 |
| [NCT05667662](https://clinicaltrials.gov/study/NCT05667662) | Study to Evaluate Itraconazole Administered as Inhaled Dry Powder in Adults With Asthma and ABPA | Phase 2 | Terminated | 8 | Westmead Hospital · Mater Hospital Brisbane, Respiratory Research Group · Royal Perth Hospital | 2023-02-01 – 2024-02-27 |
| [NCT00585195](https://clinicaltrials.gov/study/NCT00585195) | A Study Of Oral PF-02341066, A C-Met/Hepatocyte Growth Factor Tyrosine Kinase Inhibitor, In Patients With Advanced Cancer | Phase 1 | Completed | 596 | Peter MacCallum Cancer Centre | 2006-04-19 – 2022-01-19 |
| [NCT06400472](https://clinicaltrials.gov/study/NCT06400472) | A Study of Sofe-M in Participants With Selected Advanced Solid Tumors | Phase 1 | Recruiting | 575 | Cancer Research SA · Icon Cancer Centre South Brisbane | 2024-05-20 – 2029-06 |
| [NCT06084481](https://clinicaltrials.gov/study/NCT06084481) | Study to Assess Adverse Events and Change in Disease Activity in Adult Participants With Select Advanced Solid Tumor Indications Receiving Intravenous… | Phase 1 | Recruiting | 325 | Chris O'Brien Lifehouse /ID# 262765 · Austin Health /ID# 256635 | 2023-11-09 – 2027-09 |
| [NCT02675452](https://clinicaltrials.gov/study/NCT02675452) | AMG 176 First in Human Trial in Participants With Relapsed or Refractory Multiple Myeloma and Participants With Relapsed or Refractory Acute Myeloid L… | Phase 1 | Terminated | 141 | Royal North Shore Hospital · The Alfred Hospital · The Royal Melbourne Hospital | 2016-06-13 – 2024-05-27 |
| [NCT06399315](https://clinicaltrials.gov/study/NCT06399315) | Study of Single and Multiple Ascending Doses of ZE46-0134 in Healthy Volunteers | Phase 1 | Completed | 112 | Linear Clinical Research Ltd | 2023-07-28 – 2025-08-26 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 18 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-itraconazole-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8196J | ITRANOX | Itraconazole | Capsule 100 mg | Valid |
| 10732W | Lozanoc | Itraconazole | Capsule 50 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The identifiers of the PBS items in the table above are as recorded in the data compiled for this report (PBS item codes, not ARTG numbers); the table shows the current PBS Schedule status of each.

<!-- review:begin au-lic-20261117-itraconazole-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Only one registered product was identified, and the identifier is as recorded in the data compiled for this report (it should be verified against the ARTG)." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-itraconazole-1 -->

---

<!-- review:begin au-lf-20261225-itraconazole-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Itraconazole the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 50 mg | 1 |
| Form and strength | Capsule 100 mg | 1 |
| Brand listed on the PBS | Lozanoc | 1 |
| Brand listed on the PBS | ITRANOX | 1 |
| Ingredient(s) | Itraconazole | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-itraconazole-1 -->

## Safety Considerations

Safety text from the Australian Product Information was not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for warnings and contraindications.

**Disease associations flagged in the knowledge graph (not label text):** long QT syndrome and torsades de pointes, congestive heart failure, cardiomyopathy and other myocardial disorders, coronary artery disease, liver disease and drug-induced liver injury, kidney disease, chronic obstructive pulmonary disease, peripheral neuropathy, hearing loss and vision disorders, and potassium deficiency. These should be verified against the PI.

**Drug interactions (DDInter, 100 interactions recorded; selected examples):**
- **Major:** loperamide, triamcinolone, budesonide
- **Moderate:** famotidine, ranitidine, cimetidine, omeprazole, rabeprazole, hydrocortisone, dexamethasone, betamethasone, alosetron, aprepitant
- **Minor:** metformin, pioglitazone, chlorpropamide, amphotericin B

Itraconazole is a CYP3A4 inhibitor, so extensive interactions are expected. Acid-suppressing drugs can also reduce absorption of some formulations.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- The top-ranked prediction, pneumocystosis, has no clinical trials and no supporting literature. It also has a weak mechanistic basis, because *Pneumocystis* has little ergosterol. Evidence level is L5.
- The score appears to reflect the drug's antifungal class rather than a real therapeutic signal.

**Other predictions in the data compiled:**

| Rank | Predicted Indication | Score | Evidence Level | Assessment |
|------|------|------|------|------|

**To proceed, the following is needed:**
- Verification of the intervention arms in NCT00012467 and NCT00000639
- The Australian PI warnings, contraindications and approved indication text for ARTG 10732W
- A cardiac, hepatic and drug-interaction risk assessment before any new use is considered

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Sporanox (itraconazole) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a4d555fa-787c-40fb-bb7d-b0d4f7318fd0) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

