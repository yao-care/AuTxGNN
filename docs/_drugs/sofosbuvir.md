---
layout: default
title: Sofosbuvir
parent: Moderate Evidence (L3-L4)
nav_order: 682
evidence_level: L3
indication_count: 8
last_modified_at: 2026-11-24
description: "Sofosbuvir: predicted new indication Hepatitis B virus infection (evidence level L3). Approved use: Chronic hepatitis C virus infection"
monitor_inn: "sofosbuvir"
predicted_indications: ["hepatitis B virus infection", "hepatitis E virus infection", "hepatitis, viral, animal", "hepatitis A virus infection", "Omsk hemorrhagic fever", "chronic hepatitis B virus infection", "Kyasanur forest disease", "HIV infectious disease"]
---

# Sofosbuvir
{: .fs-9 }

Evidence Level: **L3** | Predicted Indications: **8** 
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

## Sofosbuvir: From Chronic Hepatitis C to Hepatitis B Virus Infection
{: .text-alpha }

## One-Sentence Summary

Sofosbuvir is a nucleotide polymerase inhibitor, originally used to treat chronic hepatitis C virus (HCV) infection.
The TxGNN model predicts it may be effective for **hepatitis B virus infection**, but the supporting data come almost entirely from HCV/HBV co-infection studies. Only **1 small Phase 2 study (n=21)** has looked at HBV directly, and there is no clear mechanistic basis for antiviral activity against HBV.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Chronic hepatitis C virus infection (approved indication text not available in the data compiled) |
| Predicted New Indication | Hepatitis B virus infection |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L3 |
| Australia Market Status | Listed on the PBS Schedule (6 of 6 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 6 (valid: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for sofosbuvir: "Sofosbuvir is a direct-acting antiviral agent against the hepatitis C virus. […] Sofosbuvir is an inhibitor of the HCV NS5B RNA-dependent RNA polymerase, which is essential for viral replication. Sofosbuvir is a nucleotide prodrug that undergoes intracellular metabolism to form the pharmacologically active uridine analog triphosphate (GS-461203), which can be incorporated into HCV RNA by the NS5B polymerase and acts as a chain terminator." ([DailyMed: Sovaldi (sofosbuvir) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=80beab2c-396e-4a37-a4dc-40fdb62859cf), label version 2024-12-26; accessed 2026-11-19.) From what is known, sofosbuvir is a nucleotide analogue that inhibits the HCV NS5B RNA-dependent RNA polymerase. It is marketed in Australia as part of fixed-dose combinations with velpatasvir (Epclusa) and with velpatasvir plus voxilaprevir (Vosevi).

The mechanistic link to HBV is weak. HBV is a DNA virus that replicates through a reverse-transcriptase step, so sofosbuvir has no established direct activity against it. The clinical data come from HCV/HBV co-infection, where clearing HCV can shift HBV-DNA and HBsAg levels. The main safety concern in that setting is HBV reactivation, and the evidence supports monitoring or prophylaxis (for example with tenofovir alafenamide) rather than using sofosbuvir to treat HBV. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence or a proven treatment effect.

The single most relevant study is a Phase 2 open-label trial of ledipasvir/sofosbuvir in HBV mono-infection, which was based on a modest HBsAg reduction seen retrospectively in co-infected patients.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT03312023](https://clinicaltrials.gov/study/NCT03312023) | Phase 2 | Completed | 21 | Ledipasvir/sofosbuvir for 12 weeks in HBV-infected subjects; single-arm and small, so it can only show HBV behaviour and safety, not efficacy |
| [NCT02555943](https://clinicaltrials.gov/study/NCT02555943) | Phase 2/3 | Completed | 23 | DAAs in HCV/HBV co-infection; focus on HBV reactivation during anti-HCV treatment |
| [NCT04997564](https://clinicaltrials.gov/study/NCT04997564) | Phase 4 | Unknown | 120 | SOF/VEL with prophylactic TAF in HCV/HBV co-infection; tests prevention of HBV reactivation |
| [NCT03186313](https://clinicaltrials.gov/study/NCT03186313) | Phase 3 | Completed | 72 | Randomised sofosbuvir-based combinations in genotype 4 HCV; efficacy target is HCV |
| [NCT02483156](https://clinicaltrials.gov/study/NCT02483156) | Phase 2/3 | Completed | 80 | Sofosbuvir plus ribavirin in genotype 4 HCV; HBV link is through the study population |
| [NCT03549312](https://clinicaltrials.gov/study/NCT03549312) | Phase 4 | Unknown | 25 | HIV/HCV switch feasibility study; HBV relevance is incidental |

No ANZCTR identifiers were available in the data compiled.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [36045503](https://pubmed.ncbi.nlm.nih.gov/36045503/) | 2023 | Phase 2 open-label trial | J Med Virol | Ledipasvir/sofosbuvir in HBV mono-infection, with HBsAg and HBV DNA decline as endpoints |
| [42558970](https://pubmed.ncbi.nlm.nih.gov/42558970/) | 2026 | Clinical study | J Clin Transl Hepatol | Safety and efficacy of SOF/VEL with TAF pre-treatment in HBV/HCV co-infection, assessing HBV reactivation |
| [35268497](https://pubmed.ncbi.nlm.nih.gov/35268497/) | 2022 | Cohort | J Clin Med | Different HBV-DNA and HBsAg kinetics in HCV co-infected patients during DAA therapy |
| [33523503](https://pubmed.ncbi.nlm.nih.gov/33523503/) | 2021 | Prospective observational | J Viral Hepat | HBV reactivation in cancer patients receiving DAAs for HCV |
| [26967675](https://pubmed.ncbi.nlm.nih.gov/26967675/) | 2016 | Review | J Clin Virol | HBV reactivation as a challenge during DAA treatment of HCV |
| [31542053](https://pubmed.ncbi.nlm.nih.gov/31542053/) | 2019 | Case report | J Med Case Rep | HBV reactivation with an immune-escape mutant during sofosbuvir/velpatasvir treatment |
| [27621502](https://pubmed.ncbi.nlm.nih.gov/27621502/) | 2015 | Case report | Hosp Pharm | HBV reactivation with simeprevir plus sofosbuvir |
| [25027705](https://pubmed.ncbi.nlm.nih.gov/25027705/) | 2014 | Review | Minerva Gastroenterol Dietol | Antivirals for hepatitis B and C and their effects on kidney function |

<!-- review:begin au-lt-20261225-sofosbuvir-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Sofosbuvir as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02064049](https://clinicaltrials.gov/study/NCT02064049) | Surveillance and Treatment of Prisoners With Hepatitis C | Phase 4 | Completed | 3692 | Goulburn Correctional Centre · Lithgow Correctional Centre · Dillwynia Correctional Centre and 1 more site(s) | 2014-10 – 2019-11 |
| [NCT05016609](https://clinicaltrials.gov/study/NCT05016609) | Same-visit Hepatitis C Testing and Treatment (The QuickStart Study) | Phase 4 | Unknown | 1800 | Mediclinic Australia · Innerspace · Corio Community Health Centre and 3 more site(s) | 2022-03-09 – 2024-06 |
| [NCT03855917](https://clinicaltrials.gov/study/NCT03855917) | Strategic Treatment Reduction in Very Early Liver Disease With 4 Weeks Sofosbuvir Plus Glecepravir-pibrentasvir | Phase 4 | Recruiting | 30 | St Vincent's Hospital · Blacktown Mt Druitt Hospital · Royal Adelaide Hospital | 2020-02-11 – 2029-07-31 |
| [NCT02156570](https://clinicaltrials.gov/study/NCT02156570) | DAA-based Therapy for Recently Acquired Hepatitis C II (DAA = Directly Acting Antiviral) | Phase 4 | Completed | 20 | St Vincent's Hospital · Royal Adelaide Hospital · Alfred Hospital and 1 more site(s) | 2014-10 – 2017-12 |
| [NCT01497366](https://clinicaltrials.gov/study/NCT01497366) | Phase 3 Study of Sofosbuvir and Ribavirin | Phase 3 | Completed | 527 | Canberra Hospital · Royal Prince Alfred Hospital · Concord Repatriation General Hospital and 11 more site(s) | 2011-12 – 2013-04 |
| [NCT02363517](https://clinicaltrials.gov/study/NCT02363517) | The TAP Study: Treating People Who Inject Drugs in Community-Based Settings Using a Social Network Approach | Phase 3 | Unknown | 420 | Burnet Institute | 2015-02 – 2019-12 |
| [NCT01783678](https://clinicaltrials.gov/study/NCT01783678) | A Phase 3, Open-label Study to Investigate the Efficacy and Safety of Sofosbuvir Plus Ribavirin in Chronic Genotype 1, 2, 3 and 4 Hepatitis C Virus (H… | Phase 3 | Completed | 275 | Darlinghurst · Sydney · Melbourne and 1 more site(s) | 2013-01 – 2014-07 |
| [NCT02319031](https://clinicaltrials.gov/study/NCT02319031) | Safety and Efficacy Study of the Combination Daclatasvir (60 mg), Sofosbuvir (400 mg) and Ribavirin (Weight-based Dosing) for 12 or 16 Weeks in Subjec… | Phase 3 | Completed | 53 | Local Institution | 2015-02 – 2015-12 |
| [NCT02939989](https://clinicaltrials.gov/study/NCT02939989) | Efficacy and Safety of Glecaprevir (ABT-493)/Pibrentasvir (ABT 530) (GLE/PIB) in Combination With Sofosbuvir and Ribavirin in Participants With Hepati… | Phase 3 | Completed | 33 | Royal Brisbane and Women's Hospital /ID# 200944 · The Royal Melbourne Hospital /ID# 155727 | 2016-11-21 – 2021-07-30 |
| [NCT02336139](https://clinicaltrials.gov/study/NCT02336139) | A Phase II Trial of Sofosbuvir (SOF) and GS-5816 for People With Chronic Hepatitis C Virus Infection and Recent Injection Drug Use | Phase 2 | Completed | 103 | The Kirby Institute | 2016-03-16 – 2018-11-28 |
| [NCT03487848](https://clinicaltrials.gov/study/NCT03487848) | Evaluation of Daclatasvir (DCV) in Combination With Sofosbuvir (SOF) in Children With Chronic Hepatitis C (CHC) Infection | Phase 2 | Terminated | 5 | Local Institution | 2018-06-25 – 2020-09-17 |
| [NCT03492112](https://clinicaltrials.gov/study/NCT03492112) | A TEst and Treat Intervention aMong Current People Who Inject Drugs With HCV Attending Needle and Syringe PrOgrams | N/A | Completed | 101 | NUAA NSP | 2019-09-10 – 2021-11-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 13 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-sofosbuvir-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11144M | Epclusa | Sofosbuvir + velpatasvir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir | Valid |
| 11145N | Epclusa | Sofosbuvir + velpatasvir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir | Valid |
| 11147Q | Epclusa | Sofosbuvir + velpatasvir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir | Valid |
| 11658N | Vosevi | Sofosbuvir + velpatasvir + voxilaprevir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir and 100 mg voxilaprevir | Valid |
| 11659P | Vosevi | Sofosbuvir + velpatasvir + voxilaprevir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir and 100 mg voxilaprevir | Valid |
| 11665Y | Vosevi | Sofosbuvir + velpatasvir + voxilaprevir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir and 100 mg voxilaprevir | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-sofosbuvir-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Sofosbuvir the data hold 6 PBS item(s): 6 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir | 3 |
| Form and strength | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir and 100 mg voxilaprevir | 3 |
| Brand listed on the PBS | Epclusa | 3 |
| Brand listed on the PBS | Vosevi | 3 |
| Ingredient(s) | Sofosbuvir + velpatasvir | 3 |
| Ingredient(s) | Sofosbuvir + velpatasvir + voxilaprevir | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 6 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-sofosbuvir-1 -->

## Safety Considerations

- **Drug Interactions** (8 interactions recorded):
  - **Major**: apalutamide, enzalutamide, lorlatinib
  - **Moderate**: fostamatinib, warfarin, dicoumarol, encorafenib
  - **Minor**: cyclosporine
- **HBV reactivation**: The literature in this report repeatedly shows that HBV can reactivate when HCV is cleared with direct-acting antivirals in co-infected patients. This is directly relevant to any HBV-related use.

For other warnings and contraindications, please refer to the TGA-approved Product Information (PI).

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
There is no mechanistic basis for direct anti-HBV activity, and the clinical evidence is limited to HCV/HBV co-infection plus one small, single-arm Phase 2 study. The data point towards HBV reactivation risk and monitoring rather than treatment benefit.

**To proceed, the following is needed:**
- Mechanism of action data and any in vitro evidence of anti-HBV activity
- Controlled studies of HBV efficacy in HBV mono-infection, with virological endpoints (HBsAg, HBV DNA)
- Approved indication text and PI safety information (warnings, contraindications) for the Australian products
- A monitoring or prophylaxis plan for HBV reactivation in co-infected patients

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data for sofosbuvir are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Sovaldi (sofosbuvir) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=80beab2c-396e-4a37-a4dc-40fdb62859cf) |
| 2026-12-25 | PBS listing facts for Australia (counted over 6 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

