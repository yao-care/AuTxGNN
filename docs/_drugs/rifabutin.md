---
layout: default
title: Rifabutin
parent: Model Prediction Only (L5)
nav_order: 631
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Rifabutin"
predicted_indications: ["HIV infectious disease", "multiple endocrine neoplasia", "sclerosing cholangitis", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "conjunctivitis", "leprosy", "endocarditis", "pneumocystosis", "feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection"]
description: "Rifabutin: predicted new indication HIV infectious disease (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Rifabutin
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

## Rifabutin: HIV infectious disease
{: .text-alpha }

## One-Sentence Summary

Rifabutin is a rifamycin antibacterial. The approved indication text is not recorded in the local data. The TxGNN model predicts it may be relevant to **HIV infectious disease**. The 30+ registered trials and 20 publications retrieved were mostly about treating or preventing mycobacterial infections in people with HIV, or about drug interactions with antiretrovirals. None of them treats HIV infection itself, so the evidence level is **L5**.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | HIV infectious disease |
| TxGNN Prediction Score | 0.9988 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for rifabutin: "Rifabutin inhibits DNA-dependent RNA polymerase in susceptible strains of Escherichia coli and Bacillus subtilis but not in mammalian cells. In resistant strains of E. coli, rifabutin, like rifampin, did not inhibit this enzyme." ([DailyMed: rifabutin prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=25a60937-cbbe-4a50-994f-2ce15203f589), label version 2026-09-01; accessed 2026-11-19.) Rifabutin is a rifamycin that inhibits bacterial DNA-dependent RNA polymerase (rpoB). It has no direct activity against HIV.

The link to HIV is indirect. People with advanced HIV are prone to opportunistic mycobacterial infections, namely *Mycobacterium avium* complex (MAC) and tuberculosis. Rifabutin has been studied for preventing and treating these infections. It is a weaker CYP3A inducer than rifampicin, so it is often preferred when a patient also takes protease inhibitors. It still interacts significantly with several antiretrovirals (for example dolutegravir, lopinavir/ritonavir and long-acting cabotegravir/rilpivirine), and these interactions need dose adjustment and monitoring.

The prediction is best read as "HIV-associated MAC/TB management", not as treatment of HIV infection. No cited study evaluates rifabutin for HIV infection itself, which is why the evidence level is L5.

---

## Clinical Trial Evidence

These trials enrolled people with HIV, but they address mycobacterial disease, pharmacokinetics or drug interactions. None addresses HIV infection as the treated condition.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00002101](https://clinicaltrials.gov/study/NCT00002101) | Phase 3 | Completed | 450 | Clarithromycin/ethambutol with rifabutin (two doses) or placebo for MAC bacteraemia in AIDS |
| [NCT00001047](https://clinicaltrials.gov/study/NCT00001047) | Phase 3 | Completed | 400 | Four regimens for disseminated MAC in AIDS, including clarithromycin plus ethambutol with rifabutin or clofazimine |
| [NCT00001030](https://clinicaltrials.gov/study/NCT00001030) | Phase 3 | Completed | 1100 | Clarithromycin vs rifabutin vs both for preventing MAC bacteraemia in HIV patients with CD4 ≤100 |
| [NCT00002122](https://clinicaltrials.gov/study/NCT00002122) | Phase 3 | Completed | 720 | Azithromycin and rifabutin, alone and combined, for preventing disseminated MAC in HIV; fluconazole dosing also compared |
| [NCT00002267](https://clinicaltrials.gov/study/NCT00002267) | Not specified | Completed | 750 | Double-blind, placebo-controlled rifabutin monotherapy for preventing MAC bacteraemia in AIDS |
| [NCT00001995](https://clinicaltrials.gov/study/NCT00001995) | Not specified | Completed | 200 | Double-blind randomised trial of a rifabutin-containing regimen for MAC bacteraemia in AIDS |
| [NCT00023361](https://clinicaltrials.gov/study/NCT00023361) | Not specified | Completed | 215 | Intermittent rifabutin-based regimen for HIV-related tuberculosis (TBTC Study 23) |
| [NCT00651066](https://clinicaltrials.gov/study/NCT00651066) | Phase 2 | Completed | 47 | Rifabutin pharmacokinetics with antiretroviral therapy in TB/HIV co-infection (Vietnam) |
| [NCT00640887](https://clinicaltrials.gov/study/NCT00640887) | Phase 2 | Completed | 48 | Rifabutin pharmacokinetics with antiretroviral therapy in TB/HIV co-infection (South Africa) |
| [NCT00810446](https://clinicaltrials.gov/study/NCT00810446) | Not specified | Completed | 72 | Post-marketing drug-use investigation of Mycobutin in HIV patients (real-world safety) |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33294914](https://pubmed.ncbi.nlm.nih.gov/33294914/) | 2021 | Cohort | J Antimicrob Chemother | Rifabutin pharmacokinetics and safety in TB/HIV-coinfected children on lopinavir/ritonavir; an earlier paediatric study was stopped early for severe neutropenia |
| [31139825](https://pubmed.ncbi.nlm.nih.gov/31139825/) | 2019 | Cohort | J Antimicrob Chemother | Safety and efficacy of rifabutin in HIV/TB-coinfected children on lopinavir/ritonavir-based ART |
| [21819645](https://pubmed.ncbi.nlm.nih.gov/21819645/) | 2012 | Review | Int J Tuberc Lung Dis | Rifabutin as an alternative to rifampicin with protease inhibitor-based ART |
| [17181373](https://pubmed.ncbi.nlm.nih.gov/17181373/) | 2006 | Review | Drugs | Practical therapeutic approach to TB/HIV co-infection |
| [28233512](https://pubmed.ncbi.nlm.nih.gov/28233512/) | 2017 | Review | Microbiol Spectrum | Overview of TB associated with HIV infection |
| [21726477](https://pubmed.ncbi.nlm.nih.gov/21726477/) | 2009 | Review | BMJ Clin Evid | Treating tuberculosis in people with HIV |
| [21418688](https://pubmed.ncbi.nlm.nih.gov/21418688/) | 2010 | Review | BMJ Clin Evid | Primary and secondary prophylaxis of opportunistic infections in HIV |
| [36385424](https://pubmed.ncbi.nlm.nih.gov/36385424/) | 2023 | Pharmacokinetic modelling | Br J Clin Pharmacol | Population PK model of the rifabutin–dolutegravir interaction |
| [36377436](https://pubmed.ncbi.nlm.nih.gov/36377436/) | 2023 | Modelling study | Clin Infect Dis | Managing interactions between long-acting cabotegravir/rilpivirine and inducers such as rifabutin |
| [11996607](https://pubmed.ncbi.nlm.nih.gov/11996607/) | 2002 | Review | Arch Intern Med | Update on rifampin and rifabutin drug interactions |

---

<!-- review:begin au-lt-20261225-rifabutin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Rifabutin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT04310930](https://clinicaltrials.gov/study/NCT04310930) | Finding the Optimal Regimen for Mycobacterium Abscessus Treatment | Phase 2/3 | Recruiting | 300 | St George Hospital · Queensland Children's Hospital · Princess Alexandra Hospital and 19 more site(s) | 2020-03-02 – 2030-06-30 |
| [NCT03618108](https://clinicaltrials.gov/study/NCT03618108) | Anti-chlamydophila Antibiotic Combination Therapy in the Treatment of Patients With Coronary Heart Disease | Phase 2 | Terminated | 20 | Liverpool hospital | 2018-04-04 – 2020-11-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-rifabutin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 6195C | Mycobutin | Rifabutin | Capsule 150 mg | Valid |
| 9541E | Mycobutin | Rifabutin | Capsule 150 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-rifabutin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Rifabutin the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 150 mg | 2 |
| Brand listed on the PBS | Mycobutin | 2 |
| Ingredient(s) | Rifabutin | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-rifabutin-1 -->

## Safety Considerations

- **Drug Interactions**: 100 interacting drugs were identified. Examples:
  - **Major**: eliglustat.
  - **Moderate**: clarithromycin, doxycycline, metronidazole, pioglitazone, saxagliptin, linagliptin, aprepitant, morphine, and corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone).
  - **Minor**: dolasetron.
- **Haematological risk**: severe neutropenia led to early termination of one paediatric study of rifabutin with protease inhibitors, and treatment-limiting neutropenia occurred in children in a related study (see the literature table). Monitoring of blood counts is advisable.
- **Antiretroviral interactions**: the trials and publications above describe significant interactions with several antiretrovirals, requiring dose adjustment and monitoring.

Please refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No cited study treats HIV infection itself. The trials and publications concern mycobacterial disease (MAC and TB) in people with HIV, or drug interactions with antiretrovirals, so the evidence level is L5. Rifabutin has no antiviral mechanism.

**To proceed, the following is needed:**
- A clear definition of the intended indication (for example HIV-associated MAC/TB prophylaxis or treatment rather than HIV infection itself), supported by studies that directly address it
- Mechanism of action data and the TGA PI warnings and contraindications
- A drug-interaction management plan for common antiretroviral regimens
- A haematological monitoring plan, particularly for children and patients on protease inhibitors

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: rifabutin prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=25a60937-cbbe-4a50-994f-2ce15203f589) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

