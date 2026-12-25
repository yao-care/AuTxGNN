---
layout: default
title: Glecaprevir
parent: Model Prediction Only (L5)
nav_order: 336
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "glecaprevir"
predicted_indications: ["HIV infectious disease", "hepatitis B virus infection", "feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "hepatitis E virus infection", "hepatitis, viral, animal", "hepatitis A virus infection", "Omsk hemorrhagic fever", "Kyasanur forest disease", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
description: "Glecaprevir: predicted new indication HIV infectious disease (evidence level L5). In Australia: 9 PBS items (9 currently listed)"
---

# Glecaprevir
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

## Glecaprevir: HIV infectious disease
{: .text-alpha }

## One-Sentence Summary

Glecaprevir is a hepatitis C virus (HCV) NS3/4A protease inhibitor, marketed in Australia in a fixed-dose tablet with pibrentasvir (Maviret).
The TxGNN model predicts it may be relevant to **HIV infectious disease**, but the studies retrieved treat hepatitis C in people who also have HIV, not HIV itself.
Evidence level is **L5**: **7 clinical trials** and **21 publications** were retrieved, but none directly studies HIV infection as the target disease.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | HIV infectious disease |
| TxGNN Prediction Score | 0.9987 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (9 of 9 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 9 (valid: 9) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of glecaprevir as: Hepatitis C virus serine protease, NS3/NS4A inhibitor ([ChEMBL CHEMBL3545363 (glecaprevir): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3545363), CC BY-SA 3.0; accessed 2026-11-19.) Glecaprevir is known to inhibit the HCV NS3/4A protease, and it has no established direct anti-HIV activity.

The high TxGNN score most likely reflects the close relationship between HIV and HCV: the two infections share patient populations, and there are well-documented drug interactions between HCV antivirals and HIV antiretrovirals. The retrieved trials and papers involve HIV/HCV co-infection, where glecaprevir/pibrentasvir treats the hepatitis C component. This is better understood as use in a co-infected population than as true repurposing against HIV. The prediction should be treated as a research question, not a treatment signal.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02738138](https://clinicaltrials.gov/study/NCT02738138) | Phase 3 | Completed | 153 | EXPEDITION-2: glecaprevir/pibrentasvir (ABT-493/ABT-530) in HCV genotype 1–6 with HIV-1 co-infection; the endpoint is HCV outcome |
| [NCT03222583](https://clinicaltrials.gov/study/NCT03222583) | Phase 3 | Completed | 546 | Placebo-controlled study in non-cirrhotic Asian adults with HCV, with or without HIV co-infection |
| [NCT03235349](https://clinicaltrials.gov/study/NCT03235349) | Phase 3 | Completed | 160 | Open-label study in Asian adults with HCV and compensated cirrhosis, with or without HIV co-infection |
| [NCT02634008](https://clinicaltrials.gov/study/NCT02634008) | Phase 3 | Completed | 83 | Pilot of DAA regimens, including glecaprevir/pibrentasvir, in recently acquired HCV with or without HIV; the regimen is largely paritaprevir-based |
| [NCT04042740](https://clinicaltrials.gov/study/NCT04042740) | Phase 2 | Completed | 45 | PURGE-C: 4-week glecaprevir/pibrentasvir in acute HCV, with or without HIV-1 co-infection |
| [NCT03823911](https://clinicaltrials.gov/study/NCT03823911) | Phase 4 | Completed | 87 | Cardiovascular risk after HCV eradication in HCV mono-infected and HIV/HCV co-infected people |
| [NCT07040319](https://clinicaltrials.gov/study/NCT07040319) | Phase 1/2 | Recruiting | 30 | Pharmacokinetics and safety of glecaprevir/pibrentasvir started in pregnancy, with or without HIV |

All of these trials measure HCV or related outcomes. None tests glecaprevir as a treatment for HIV infection itself.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37671831](https://pubmed.ncbi.nlm.nih.gov/37671831/) | 2023 | Cohort | J Antimicrob Chemother | Real-world response to glecaprevir/pibrentasvir in HIV/HCV-coinfected patients |
| [39697370](https://pubmed.ncbi.nlm.nih.gov/39697370/) | 2024 | Observational | Clin Exp Hepatol | Effectiveness of glecaprevir/pibrentasvir in HIV/HCV patients on bictegravir/emtricitabine/tenofovir alafenamide |
| [31504702](https://pubmed.ncbi.nlm.nih.gov/31504702/) | 2020 | Pharmacology | J Infect Dis | Drug interactions of glecaprevir/pibrentasvir with HIV antiretrovirals |
| [31284039](https://pubmed.ncbi.nlm.nih.gov/31284039/) | 2019 | Meta-analysis | Int J Antimicrob Agents | Systematic review of 13 studies (3,082 patients); overall SVR12 97.8% in HCV |
| [41297677](https://pubmed.ncbi.nlm.nih.gov/41297677/) | 2026 | Single-arm Phase IIIb | J Hepatol | 8-week glecaprevir/pibrentasvir in acute HCV |
| [32754824](https://pubmed.ncbi.nlm.nih.gov/32754824/) | 2020 | Cohort | Adv Ther | Real-world 8-week regimen in treatment-naive patients with compensated cirrhosis |
| [31114957](https://pubmed.ncbi.nlm.nih.gov/31114957/) | 2019 | Review | Clin Pharmacokinet | Pharmacokinetic and pharmacodynamic considerations for HCV therapy |
| [30499343](https://pubmed.ncbi.nlm.nih.gov/30499343/) | 2019 | Review | Future Microbiol | Overview of glecaprevir/pibrentasvir for chronic HCV |
| [29595065](https://pubmed.ncbi.nlm.nih.gov/29595065/) | 2018 | Review | Expert Opin Pharmacother | Protease inhibitor therapy for HCV, noting HIV coinfection rates |
| [38367631](https://pubmed.ncbi.nlm.nih.gov/38367631/) | 2024 | Review | Lancet Gastroenterol Hepatol | Global registration and reimbursement of HCV direct-acting antivirals |

The literature concerns HCV treatment, including in people with HIV. It does not show anti-HIV activity.

---

<!-- review:begin au-lt-20261225-glecaprevir-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Glecaprevir as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT03855917](https://clinicaltrials.gov/study/NCT03855917) | Strategic Treatment Reduction in Very Early Liver Disease With 4 Weeks Sofosbuvir Plus Glecepravir-pibrentasvir | Phase 4 | Recruiting | 30 | St Vincent's Hospital · Blacktown Mt Druitt Hospital · Royal Adelaide Hospital | 2020-02-11 – 2029-07-31 |
| [NCT02441283](https://clinicaltrials.gov/study/NCT02441283) | A Study to Assess Resistance and Durability of Response to ABT-493 and/or ABT-530 | Phase 2/3 | Completed | 384 | St. Vincent's Hospital, Darlinghurst /ID# 155395 · St. Vincents Hospital /ID# 155394 · Westmead Hospital /ID# 155392 and 3 more site(s) | 2015-06-22 – 2019-10-15 |
| [NCT03117569](https://clinicaltrials.gov/study/NCT03117569) | Trial of Simplified Treatment Monitoring for 8 Weeks Glecaprevir/Pibrentasvir in Chronic Hepatitis C Patients | Phase 3 | Completed | 380 | East Sydney Doctors · St Vincent's Hospital Sydney · Holdsworth House Medical Practice and 3 more site(s) | 2017-08-21 – 2018-12-19 |
| [NCT04903626](https://clinicaltrials.gov/study/NCT04903626) | Study to Evaluate Adverse Events and Change in Disease Activity in Adult and Adolescent Participants With Acute Hepatitis C Virus (HCV) Infection on T… | Phase 3 | Completed | 286 | Royal Adelaide Hospital /ID# 227167 · The Alfred Hospital /ID# 227169 | 2021-08-24 – 2024-09-17 |
| [NCT02966795](https://clinicaltrials.gov/study/NCT02966795) | A Study of of Glecaprevir/Pibrentasvir in Adults With Chronic Hepatitis C Virus (HCV) Genotype 5 or 6 Infection | Phase 3 | Completed | 84 | Nepean Hospital Kingswood /ID# 157027 · Royal Brisbane and Women's Hospital /ID# 157025 · Royal Melbourne Hospital /ID# 157024 | 2017-01-25 – 2018-08-29 |
| [NCT02634008](https://clinicaltrials.gov/study/NCT02634008) | Treatment of Recently Acquired Hepatitis C With the 3D Regimen or G/P | Phase 3 | Completed | 83 | St Vincent's Hospital · Royal Adelaide Hospital · Alfred Hospital | 2016-06 – 2021-04-30 |
| [NCT02939989](https://clinicaltrials.gov/study/NCT02939989) | Efficacy and Safety of Glecaprevir (ABT-493)/Pibrentasvir (ABT 530) (GLE/PIB) in Combination With Sofosbuvir and Ribavirin in Participants With Hepati… | Phase 3 | Completed | 33 | Royal Brisbane and Women's Hospital /ID# 200944 · The Royal Melbourne Hospital /ID# 155727 | 2016-11-21 – 2021-07-30 |
| [NCT03492112](https://clinicaltrials.gov/study/NCT03492112) | A TEst and Treat Intervention aMong Current People Who Inject Drugs With HCV Attending Needle and Syringe PrOgrams | N/A | Completed | 101 | NUAA NSP | 2019-09-10 – 2021-11-30 |
| [NCT03981211](https://clinicaltrials.gov/study/NCT03981211) | Treatment of HOsPitalised Inpatients for Hepatitis C (TOPIC): Therapeutic Intervention Enhancing Care Linkage in People Who Inject Drugs | N/A | Terminated | 21 | Prince of Wales Hospital · St Vincent's Hospital Sydney · Blacktown Mt Druitt Hospital and 4 more site(s) | 2021-02-12 – 2025-09-15 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 9 record(s) found; 9 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-glecaprevir-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11332K | Maviret | Glecaprevir + pibrentasvir | Tablet containing 100 mg glecaprevir with 40 mg pibrentasvir | Valid |
| 11333L | Maviret | Glecaprevir + pibrentasvir | Tablet containing 100 mg glecaprevir with 40 mg pibrentasvir | Valid |
| 11337Q | Maviret | Glecaprevir + pibrentasvir | Tablet containing 100 mg glecaprevir with 40 mg pibrentasvir | Valid |
| 11344C | Maviret | Glecaprevir + pibrentasvir | Tablet containing 100 mg glecaprevir with 40 mg pibrentasvir | Valid |
| 11345D | Maviret | Glecaprevir + pibrentasvir | Tablet containing 100 mg glecaprevir with 40 mg pibrentasvir | Valid |
| 11346E | Maviret | Glecaprevir + pibrentasvir | Tablet containing 100 mg glecaprevir with 40 mg pibrentasvir | Valid |
| 11353M | Maviret | Glecaprevir + pibrentasvir | Tablet containing 100 mg glecaprevir with 40 mg pibrentasvir | Valid |
| 11354N | Maviret | Glecaprevir + pibrentasvir | Tablet containing 100 mg glecaprevir with 40 mg pibrentasvir | Valid |
| 11355P | Maviret | Glecaprevir + pibrentasvir | Tablet containing 100 mg glecaprevir with 40 mg pibrentasvir | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-glecaprevir-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Glecaprevir the data hold 9 PBS item(s): 9 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing 100 mg glecaprevir with 40 mg pibrentasvir | 9 |
| Brand listed on the PBS | Maviret | 9 |
| Ingredient(s) | Glecaprevir + pibrentasvir | 9 |

Source: PBS Schedule items as held in the data used for this report; counted over 9 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-glecaprevir-1 -->

## Safety Considerations

**Drug Interactions** (57 interactions recorded; selected examples):
- **Major:** rosuvastatin, simvastatin, edoxaban
- **Moderate:** dexamethasone, esomeprazole, omeprazole, apixaban, betrixaban, cobicistat, deferasirox, metreleptin, naldemedine, troglitazone, lusutrombopag, revefenacin, griseofulvin
- **Minor:** fidaxomicin, naloxegol, prucalopride, indacaterol

Because HIV antiretrovirals are frequently co-prescribed, interaction checking is particularly important (see PMID 31504702). Please refer to the TGA-approved Product Information (PI) for warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Glecaprevir has no established anti-HIV mechanism, and every trial and publication retrieved addresses hepatitis C, including in people with HIV co-infection, rather than HIV infection itself. The evidence level is therefore L5, and the high score most likely reflects the HIV–HCV relationship rather than an HIV-directed effect.

**To proceed, the following is needed:**
- In vitro evidence of anti-HIV activity, as no such data are currently available
- Detailed mechanism of action data
- Clarification of whether the intended value lies in treating HCV in co-infected people (an existing use) rather than in treating HIV
- Review of the PI for safety and antiretroviral interaction guidance

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL3545363 (glecaprevir): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3545363) |
| 2026-12-25 | PBS listing facts for Australia (counted over 9 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 9 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

