---
layout: default
title: Emtricitabine
parent: Model Prediction Only (L5)
nav_order: 248
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
monitor_inn: "emtricitabine"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
description: "Emtricitabine: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). In Australia: 17 PBS items (17 currently listed)"
---

# Emtricitabine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Emtricitabine: Feline acquired immunodeficiency syndrome
{: .text-alpha }

## One-Sentence Summary

Emtricitabine is a nucleoside reverse transcriptase inhibitor, originally used to treat HIV infection and AIDS (always in combination with other antiretrovirals).
The TxGNN model predicts it may be effective for **simian immunodeficiency virus (SIV) infection**, with **0 registered clinical trials** and **20 publications** (mostly macaque studies) currently supporting this direction.
This is an animal-model finding that largely mirrors the existing HIV indication, not a new human use.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (17 of 17 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 17 (valid: 17) |
| Recommended Decision | Hold |

*Note: The first-ranked prediction, feline immunodeficiency virus (FIV) infection, is a veterinary indication with a single supporting paper, so this report focuses on the second-ranked prediction, SIV infection, which has the stronger evidence base. A third prediction (a rare neurodevelopmental disorder) has no mechanistic link and no evidence, and is not assessed further.*

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for emtricitabine: "Emtricitabine is an antiretroviral drug. […] FTC, a synthetic nucleoside analog of cytidine, is phosphorylated by cellular enzymes to form emtricitabine 5'-triphosphate (FTC-TP), which inhibits the activity of the HIV-1 reverse transcriptase (RT) by competing with the natural substrate deoxycytidine 5'-triphosphate and by being incorporated into nascent viral DNA resulting in chain termination. FTC-TP is a weak inhibitor of mammalian DNA polymerases α, β, ε, and mitochondrial DNA polymerase γ." ([DailyMed: Emtriva (emtricitabine) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d6599395-3944-44f9-97f2-e0424c6b6a1f), label version 2026-11-06; accessed 2026-11-19.) Based on known pharmacology, emtricitabine is a nucleoside reverse transcriptase inhibitor (NRTI) that acts on HIV-1 reverse transcriptase. Its efficacy in HIV is established, and mechanistically it may be applicable to related lentiviruses that rely on similar reverse transcriptase enzymes.

SIV and SHIV (simian/human immunodeficiency virus) infection in macaques are the standard preclinical models of HIV. Emtricitabine combined with tenofovir (as TDF or TAF) protected macaques from SHIV acquisition in several prophylaxis studies. The emtricitabine resistance pathway (M184V mutation) has also been characterised in SIV. The mechanistic link is therefore well supported.

However, the evidence is entirely animal-model data that serves as a proxy for the already-approved human HIV indication. SIV infection is not a human disease, so this prediction does not represent a genuinely new human indication. The TxGNN score reflects network proximity to HIV rather than independent clinical validation.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Ten of the 20 publications are listed below, prioritising the most relevant. Study types are based on titles and abstracts as provided.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [27465645](https://pubmed.ncbi.nlm.nih.gov/27465645/) | 2016 | Preclinical (macaque) | J Infect Dis | Oral emtricitabine + tenofovir alafenamide protected macaques from rectal SHIV infection |
| [31362305](https://pubmed.ncbi.nlm.nih.gov/31362305/) | 2019 | Preclinical (macaque) | J Infect Dis | Oral TAF/emtricitabine or TAF alone tested against vaginal SHIV infection |
| [26743846](https://pubmed.ncbi.nlm.nih.gov/26743846/) | 2016 | Preclinical (macaque) | J Infect Dis | Emtricitabine/TDF prevented vaginal SHIV infection in macaques with Chlamydia and Trichomonas coinfection |
| [23633402](https://pubmed.ncbi.nlm.nih.gov/23633402/) | 2013 | Preclinical (macaque) | J Infect Dis | Emtricitabine/TDF prophylaxis tested against tenofovir-resistant (K65R) SHIV |
| [21632769](https://pubmed.ncbi.nlm.nih.gov/21632769/) | 2011 | Preclinical (macaque) | J Virol | Intermittent Truvada prophylaxis tested against emtricitabine-resistant (M184V) SHIV |
| [12021341](https://pubmed.ncbi.nlm.nih.gov/12021341/) | 2002 | Preclinical (virology) | J Virol | M184V mutant SIV emerged within 5 weeks on lamivudine or emtricitabine in newborn macaques, with reduced viral fitness |
| [22814162](https://pubmed.ncbi.nlm.nih.gov/22814162/) | 2012 | Preclinical (macaque) | Jpn J Infect Dis | Double oral dose of emtricitabine/tenofovir before exposure protected against highly pathogenic SHIV |
| [24914761](https://pubmed.ncbi.nlm.nih.gov/24914761/) | 2014 | Preclinical (macaque) | AIDS Res Hum Retroviruses | HIV vaccine plus partially protective oral PrEP prevented SHIV infection in macaques |
| [22964889](https://pubmed.ncbi.nlm.nih.gov/22964889/) | 2012 | Review | Curr Opin HIV AIDS | Lessons from animal models of antiretroviral prophylaxis |
| [22918448](https://pubmed.ncbi.nlm.nih.gov/22918448/) | 2012 | Review | Curr Opin HIV AIDS | Considerations for antiretroviral chemoprophylaxis in men who have sex with men |

<!-- review:begin au-lt-20261225-emtricitabine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Emtricitabine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00192634](https://clinicaltrials.gov/study/NCT00192634) | A Randomised, Open-label Trial to Assess the Safety and Efficacy of Switching to Tenofovir-emtricitabine or Abacavir-lamivudine: The STEAL Study | Phase 4 | Completed | 357 | Holdsworth House General Practice - Byron Bay · Lismore Sexual Health Clinic - Northen Rivers Area Health Service · John Hunter Hospital and 28 more site(s) | 2005-12 – 2008-08 |
| [NCT02206555](https://clinicaltrials.gov/study/NCT02206555) | PrEP Demonstration Project (PRELUDE Study) | Phase 4 | Completed | 327 | RPA Sexual Health · Holdsworth House Medical Practice · St Vincent's Hospital HIV, Immunology and Infectious Disease Unit and 2 more site(s) | 2014-11-14 – 2017-12-20 |
| [NCT01715636](https://clinicaltrials.gov/study/NCT01715636) | Safety, Tolerability,and Adherence to Co-formulated Tenofovir-emtricitabine-rilpivirine Used as HIV Nonoccupational Post-exposure Prophylaxis in Men W… | Phase 4 | Completed | 100 | Sydney Sexual Heatlh Centre · St Vincents Hospital · The Alfred Hospital and 1 more site(s) | 2012-12 – 2014-07 |
| [NCT02211690](https://clinicaltrials.gov/study/NCT02211690) | The Tolerability of, and Adherence to, Dolutegravir With Co-formulated Tenofovir-emtricitabine for HIV Non-occupational Post-exposure Prophylaxis | Phase 4 | Completed | 100 | St Vincent's Hospital Centre for Applied Medical Research · Sydney Sexual Health Centre · Clinic 16, Royal North Shore Hospital and 2 more site(s) | 2014-08 – 2016-02 |
| [NCT01258439](https://clinicaltrials.gov/study/NCT01258439) | Post-prandial Lipid Effects of Raltegravir (RAL) vs Ritonavir -Boosted Darunavir (DRV-r) in Anti-retroviral Therapy (ART)- Naive Adults or Adults Reco… | Phase 4 | Completed | 25 | Holdsworth House Medical Practice · St Vincent Hospital, Clinical Research Program | 2010-11 – 2014-07 |
| [NCT00272779](https://clinicaltrials.gov/study/NCT00272779) | BMS-Reyataz Study in Treatment in Naive Subjects to Compare the Efficacy and Safety Between Boosted Reyataz and Kaletra When in Combination With Fixed… | Phase 3 | Completed | 1057 | Local Institution | 2005-11 – 2008-10 |
| [NCT03327155](https://clinicaltrials.gov/study/NCT03327155) | Western Australian Pre-exposure Prophylaxis for HIV Implementation Trial | Phase 3 | Completed | 900 | South Terrace Sexual Health Clinic · GP on Beaufort · Royal Perth Hospital Sexual Health Clinic and 1 more site(s) | 2017-11-16 – 2020-07-20 |
| [NCT01345630](https://clinicaltrials.gov/study/NCT01345630) | Comparative Trial Of Maraviroc Versus Emtricitabine/Tenofovir Both With Darunavir/Ritonavir In Antiretroviral-Naive Patients Infected With CCR5 Tropic… | Phase 3 | Terminated | 813 | East Sydney Doctors · Holdsworth House General Practice · St Vincent's Hospital and 4 more site(s) | 2011-09 – 2014-01 |
| [NCT02831764](https://clinicaltrials.gov/study/NCT02831764) | An Efficacy, Safety, and Tolerability Study Comparing Dolutegravir (DTG) Plus Lamivudine (3TC) With Dolutegravir Plus Tenofovir/Emtricitabine in Treat… | Phase 3 | Completed | 722 | GSK Investigational Site | 2016-07-18 – 2022-06-29 |
| [NCT02831673](https://clinicaltrials.gov/study/NCT02831673) | An Efficacy, Safety, and Tolerability Study Comparing Dolutegravir Plus Lamivudine With Dolutegravir Plus Tenofovir/Emtricitabine in Treatment naïve H… | Phase 3 | Completed | 719 | GSK Investigational Site | 2016-07-21 – 2022-08-15 |
| [NCT00043966](https://clinicaltrials.gov/study/NCT00043966) | Study of Lopinavir, Ritonavir, Tenofovir and Emtricitabine in HIV-Infected Antiretroviral Naïve Subjects | Phase 3 | Completed | 200 | Ground Zero Medical Centre / AIDS Research Initiative · Holdsworth House General Practice | 2002-07 |
| [NCT07202546](https://clinicaltrials.gov/study/NCT07202546) | A Phase 2b Study Evaluating Oral VH4524184 Regimens in Treatment Naïve Persons With HIV-1 (INNOVATE Study) | Phase 2 | Recruiting | 186 | GSK Investigational Site | 2026-02-11 – 2032-07-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 13 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-emtricitabine-1 -->

## Australia Market Information

Emtricitabine is available in Australia only as fixed-dose combination tablets. No approved indication text was available in the data compiled for this report.

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10347N | CIPLA TENOFOVIR + EMTRICITABINE 300/200 | tenofovir disoproxil + emtricitabine | Tablet containing tenofovir disoproxil fumarate 300 mg with emtricitabine 200 mg | Valid |
| 11099E | Descovy | emtricitabine + tenofovir alafenamide | Tablet containing emtricitabine 200 mg with tenofovir alafenamide 10 mg | Valid |
| 11104K | Odefsey | emtricitabine + rilpivirine + tenofovir alafenamide | Tablet containing emtricitabine 200 mg with rilpivirine 25 mg with tenofovir alafenamide 25 mg | Valid |
| 11113X | Descovy | emtricitabine + tenofovir alafenamide | Tablet containing emtricitabine 200 mg with tenofovir alafenamide 25 mg | Valid |
| 11114Y | Genvoya | tenofovir alafenamide + emtricitabine + elvitegravir + cobicistat | Tablet containing tenofovir alafenamide 10 mg with emtricitabine 200 mg, elvitegravir 150 mg and cobicistat 150 mg | Valid |
| 11149T | Tenofovir Disoproxil Emtricitabine Viatris 300/200 | tenofovir disoproxil + emtricitabine | Tablet containing tenofovir disoproxil maleate 300 mg with emtricitabine 200 mg | Valid |
| 11276L | CIPLA TENOFOVIR + EMTRICITABINE 300/200 | tenofovir disoproxil + emtricitabine | Tablet containing tenofovir disoproxil fumarate 300 mg with emtricitabine 200 mg | Valid |
| 11296M | Tenofovir Disoproxil Emtricitabine Viatris 300/200 | tenofovir disoproxil + emtricitabine | Tablet containing tenofovir disoproxil maleate 300 mg with emtricitabine 200 mg | Valid |
| 11649D | Biktarvy | bictegravir + emtricitabine + tenofovir alafenamide | Tablet containing bictegravir 50 mg with emtricitabine 200 mg with tenofovir alafenamide 25 mg | Valid |
| 11732L | Tenofovir Disoproxil Emtricitabine Efavirenz Viatris 300/200/600 | tenofovir disoproxil + emtricitabine + efavirenz | Tablet containing tenofovir disoproxil maleate 300 mg with emtricitabine 200 mg and efavirenz 600 mg | Valid |
| 11955F | Symtuza | darunavir + cobicistat + emtricitabine + tenofovir alafenamide | Tablet containing darunavir 800 mg with cobicistat 150 mg, emtricitabine 200 mg and tenofovir alafenamide 10 mg | Valid |
| 12506F | Tenofovir/Emtricitabine Sandoz 301/200 | tenofovir disoproxil + emtricitabine | Tablet containing tenofovir disoproxil succinate 301 mg with emtricitabine 200 mg | Valid |
| 12542D | Tenofovir/Emtricitabine Sandoz 301/200 | tenofovir disoproxil + emtricitabine | Tablet containing tenofovir disoproxil succinate 301 mg with emtricitabine 200 mg | Valid |
| 15231P | Efavirenz, Emtricitabine and Tenofovir Disoproxil Fumarate Tablet 600 mg/200 mg… | tenofovir disoproxil + emtricitabine + efavirenz | Tablet containing tenofovir disoproxil fumarate 300 mg with emtricitabine 200 mg and efavirenz 600 mg (s19A) | Valid |
| 15366R | Tenofovir Disoproxil Emtricitabine Viatris 300/200 | tenofovir disoproxil + emtricitabine | Tablet containing tenofovir disoproxil maleate 300 mg with emtricitabine 200 mg | Valid |
| 15383P | CIPLA TENOFOVIR + EMTRICITABINE 300/200 | tenofovir disoproxil + emtricitabine | Tablet containing tenofovir disoproxil fumarate 300 mg with emtricitabine 200 mg | Valid |
| 15410C | Tenofovir/Emtricitabine Sandoz 301/200 | tenofovir disoproxil + emtricitabine | Tablet containing tenofovir disoproxil succinate 301 mg with emtricitabine 200 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

Genvoya (11114Y) and Symtuza (11955F) are also PBS items in these data. The PBS items in the data compiled for this report are oral combination tablets (generic tenofovir disoproxil with emtricitabine, Descovy, Odefsey, Biktarvy, Genvoya, Symtuza and efavirenz combination items); the table above shows the current PBS Schedule status of each.

<!-- review:begin au-lic-20261117-emtricitabine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All 7 entries are oral tablets and currently valid." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-emtricitabine-1 -->

<!-- review:begin au-lic-20261124-emtricitabine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Two further entries are registered: Genvoya (ARTG 11114Y) and Symtuza (ARTG 11955F)." Corrected: 11114Y and 11955F are PBS item codes, not ARTG numbers, and the table now lists all PBS items in the data, so they are no longer "further" entries beyond the table. PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124-emtricitabine-1 -->

<!-- review:begin au-lf-20261225-emtricitabine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Emtricitabine the data hold 17 PBS item(s): 17 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing tenofovir disoproxil fumarate 300 mg with emtricitabine 200 mg | 3 |
| Form and strength | Tablet containing tenofovir disoproxil maleate 300 mg with emtricitabine 200 mg | 3 |
| Form and strength | Tablet containing tenofovir disoproxil succinate 301 mg with emtricitabine 200 mg | 3 |
| Form and strength | Tablet containing emtricitabine 200 mg with tenofovir alafenamide 10 mg | 1 |
| Form and strength | Tablet containing bictegravir 50 mg with emtricitabine 200 mg with tenofovir alafenamide 25 mg | 1 |
| Form and strength | Tablet containing tenofovir disoproxil maleate 300 mg with emtricitabine 200 mg and efavirenz 600 mg | 1 |
| Form and strength | 5 further value(s) | 5 |
| Brand listed on the PBS | CIPLA TENOFOVIR + EMTRICITABINE 300/200 | 3 |
| Brand listed on the PBS | Tenofovir Disoproxil Emtricitabine Viatris 300/200 | 3 |
| Brand listed on the PBS | Tenofovir/Emtricitabine Sandoz 301/200 | 3 |
| Brand listed on the PBS | Descovy | 2 |
| Brand listed on the PBS | Biktarvy | 1 |
| Brand listed on the PBS | Tenofovir Disoproxil Emtricitabine Efavirenz Viatris 300/200/600 | 1 |
| Brand listed on the PBS | 4 further value(s) | 4 |
| Ingredient(s) | tenofovir disoproxil + emtricitabine | 9 |
| Ingredient(s) | emtricitabine + tenofovir alafenamide | 2 |
| Ingredient(s) | tenofovir disoproxil + emtricitabine + efavirenz | 2 |
| Ingredient(s) | bictegravir + emtricitabine + tenofovir alafenamide | 1 |
| Ingredient(s) | 3 further value(s) | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 17 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-emtricitabine-1 -->

## Safety Considerations

- **Contraindications and warnings from the knowledge graph** (drug-disease associations from the TxGNN knowledge graph, not label text): liver disease and liver failure, kidney disease, chronic hepatitis B and C virus infection, lactic acidosis, Fanconi renotubular syndrome, hypophosphatemia, osteomalacia and rickets, fatty liver disease and non-alcoholic steatohepatitis, hypertriglyceridemia, long QT syndrome and torsades de pointes, epilepsy, and several psychiatric conditions (anxiety, dysthymic and delusional disorders, paranoid schizophrenia). Many of these likely reflect partner drugs in the combination products rather than emtricitabine alone, and they should be verified against the Product Information.
- **Drug Interactions** (20 recorded; main ones):
  - **Major:** leflunomide, teriflunomide
  - **Moderate:** cobicistat, methotrexate, interferon beta-1a/1b, peginterferon beta-1a, orlistat, naltrexone, cladribine, clofarabine, epirubicin, idelalisib, tioguanine, trabectedin, cabozantinib, brentuximab vedotin, asparaginase and pegaspargase
  - **Minor:** eribulin

Please refer to the TGA-approved Product Information (PI) for authoritative warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The supporting evidence is entirely preclinical (macaque and virology studies) and is a proxy for the existing HIV indication. SIV infection is not a human disease, so no new human indication is established. The top-ranked feline prediction rests on a single paper whose design could not be verified.

**To proceed, the following is needed:**
- A clear definition of the intended human use, if any, since the current evidence maps onto the already-approved HIV treatment and prophylaxis indications
- Mechanism of action data (MOA) for emtricitabine
- Approved indication text and Product Information (warnings and contraindications) for the ARTG-listed products
- Full-text review of the literature, since many study designs were inferred from titles and abstracts

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Emtriva (emtricitabine) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d6599395-3944-44f9-97f2-e0424c6b6a1f) |
| 2026-12-01 | Corrected: Genvoya and Symtuza codes are PBS item codes; wording no longer refers to the old table | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 17 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

