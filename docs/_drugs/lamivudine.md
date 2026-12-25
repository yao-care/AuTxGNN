---
layout: default
title: Lamivudine
parent: Moderate Evidence (L3-L4)
nav_order: 408
evidence_level: L4
indication_count: 5
last_modified_at: 2026-11-24
monitor_inn: "Lamivudine"
predicted_indications: ["simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "obsolete familial combined hyperlipidemia", "chronic hepatitis C virus infection"]
description: "Lamivudine: predicted new indication Simian immunodeficiency virus infection (evidence level L4). In Australia: 8 PBS items (8 currently listed)"
---

# Lamivudine
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **5** 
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

## Lamivudine: Simian immunodeficiency virus infection
{: .text-alpha }

## One-Sentence Summary

Lamivudine is a nucleoside reverse transcriptase inhibitor, originally used to treat chronic hepatitis B and HIV infection (including AIDS).
The TxGNN model predicts it may be effective for **simian immunodeficiency virus (SIV) infection**, but the supporting evidence is **animal-model literature only (15 publications, mostly macaque studies) and no registered clinical trials**.
This prediction largely restates lamivudine's existing anti-HIV activity in an animal model and is not a new human indication.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Simian immunodeficiency virus infection |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L4 |
| Australia Market Status | Listed on the PBS Schedule (8 of 8 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 8 (valid: 8) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for lamivudine: "Lamivudine is an antiretroviral agent. […] Lamivudine is a synthetic nucleoside analogue. Intracellularly, lamivudine is phosphorylated to its active 5′-triphosphate metabolite, lamivudine triphosphate (3TC-TP). The principal mode of action of 3TC-TP is inhibition of HIV-1 reverse transcriptase (RT) via DNA chain termination after incorporation of the nucleotide analogue." ([DailyMed: Epivir (lamivudine) prescribing information, ViiV Healthcare Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=89226149-47fa-4f7d-bb1f-1aa7034486b8), label version 2024-08-15; accessed 2026-11-19.) Based on known pharmacology, lamivudine is a cytosine nucleoside analogue. Its active triphosphate form inhibits viral reverse transcriptase and terminates the growing DNA chain.

SIV is a lentivirus closely related to HIV and uses a similar reverse transcriptase enzyme. Activity against SIV is therefore biologically plausible. The macaque studies in the literature use lamivudine as part of combination antiretroviral regimens, and they have also studied the M184V resistance mutation that lamivudine selects.

The prediction does not describe a new human use. SIV infects non-human primates, so this is essentially the original HIV indication modelled in animals. It has little bearing on a human repurposing decision.

**Other predictions in the top 10** were reviewed and are summarised here for context.
- **Feline acquired immunodeficiency syndrome (rank 2):** the evidence is veterinary only, with no human trials.
- **Hepatitis B virus infection (rank 6):** this is already an approved indication, so it validates the model rather than offering a new opportunity. It has the strongest evidence (L1, with multiple completed Phase 3 trials, mostly using lamivudine as a comparator), and it would be the only prediction to reach "Proceed with Guardrails". Resistance (YMDD mutations) is common with monotherapy, and entecavir or tenofovir are now preferred first-line agents.
- The literature is general hepatitis reviews, and the trials are in HCV/HIV co-infected patients where lamivudine treats the HIV.
- **Ranks 3 and 4 (neurodevelopmental disorder, obsolete familial combined hyperlipidaemia):** model prediction only, with no trials, no literature and no identifiable mechanistic link.

## Clinical Trial Evidence

Currently no related clinical trials registered for simian immunodeficiency virus infection.

## Literature Evidence

The evidence below comes from macaque and in vitro studies. No randomised controlled trials in humans were found.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [19240457](https://pubmed.ncbi.nlm.nih.gov/19240457/) | 2009 | Preclinical (macaque PEP study) | AIDS | Post-exposure prophylaxis with zidovudine, lamivudine and indinavir after vaginal SIV exposure in macaques |
| [15919889](https://pubmed.ncbi.nlm.nih.gov/15919889/) | 2005 | Preclinical (macaque, HAART) | J Virol | Efavirenz, lamivudine and tenofovir suppressed viral load in rhesus macaques infected with RT-SHIV |
| [16973590](https://pubmed.ncbi.nlm.nih.gov/16973590/) | 2006 | Preclinical (macaque) | J Virol | Rapid viral decay in SIV-infected macaques given quadruple antiretroviral therapy |
| [12021341](https://pubmed.ncbi.nlm.nih.gov/12021341/) | 2002 | Preclinical (macaque/in vitro) | J Virol | M184V mutant SIV emerged within 5 weeks of lamivudine or emtricitabine therapy in newborn macaques, with reduced viral fitness |
| [12502828](https://pubmed.ncbi.nlm.nih.gov/12502828/) | 2003 | Preclinical (macaque/in vitro) | J Virol | Tenofovir selected for reversion of M184V in SIV, even in the presence of lamivudine |
| [15040537](https://pubmed.ncbi.nlm.nih.gov/15040537/) | 2004 | In vitro | Antivir Ther | Susceptibility of HIV-2, SIV and SHIV to anti-HIV-1 compounds, with implications for treatment and post-exposure prophylaxis |
| [12163615](https://pubmed.ncbi.nlm.nih.gov/12163615/) | 2002 | In vitro | J Virol | M184V mutation delayed reversion of attenuated SIV variants |
| [12804006](https://pubmed.ncbi.nlm.nih.gov/12804006/) | 2003 | Preclinical (primate) | AIDS Res Hum Retroviruses | HAART (zidovudine, lamivudine, indinavir) altered P-glycoprotein and cellular kinase expression in a primate AIDS model |
| [14610172](https://pubmed.ncbi.nlm.nih.gov/14610172/) | 2003 | Preclinical (macaque) | J Virol | Early post-exposure HAART and lymphocyte proliferation kinetics in SIVmac251 infection (preliminary report) |
| [31658118](https://pubmed.ncbi.nlm.nih.gov/31658118/) | 2020 | Review | Curr Opin HIV AIDS | Islatravir for HIV-1 treatment and prevention (not specific to lamivudine) |

<!-- review:begin au-lt-20261225-lamivudine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Lamivudine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00127972](https://clinicaltrials.gov/study/NCT00127972) | 2NN & CHARM Long-Term Follow-up Study | Phase 4 | Completed | 763 | Holdsworth House Medical Practice | 2004-02 – 2007-04 |
| [NCT00192634](https://clinicaltrials.gov/study/NCT00192634) | A Randomised, Open-label Trial to Assess the Safety and Efficacy of Switching to Tenofovir-emtricitabine or Abacavir-lamivudine: The STEAL Study | Phase 4 | Completed | 357 | Holdsworth House General Practice - Byron Bay · Lismore Sexual Health Clinic - Northen Rivers Area Health Service · John Hunter Hospital and 28 more site(s) | 2005-12 – 2008-08 |
| [NCT00192660](https://clinicaltrials.gov/study/NCT00192660) | HIV Infection And Metabolic Abnormalities Protocol 1 (HAMA001) | Phase 4 | Completed | 80 | St. Vincent's Hospital | 2003-02 – 2007-12 |
| [NCT00192621](https://clinicaltrials.gov/study/NCT00192621) | Seronegatives and Metabolic Abnormalities Protocol 2 (SAMA002): Study to Compare the Effect of Kaletra and Combivir® in HIV-Negative Healthy Subjects | Phase 4 | Completed | 50 | St Vincents Hospital | 2004-11 – 2006-12 |
| [NCT00192595](https://clinicaltrials.gov/study/NCT00192595) | Tenofovir in HIV/HBV Coinfection | Phase 4 | Completed | 36 | St. Vincent's Hospital · The Alfred Hospital | 2004-01 – 2007-01 |
| [NCT00098293](https://clinicaltrials.gov/study/NCT00098293) | Trial of Maraviroc (UK-427,857) in Combination With Zidovudine/Lamivudine Versus Efavirenz in Combination With Zidovudine/Lamivudine | Phase 3 | Completed | 916 | Pfizer Investigational Site | 2004-11 – 2012-12 |
| [NCT01263015](https://clinicaltrials.gov/study/NCT01263015) | A Trial Comparing GSK1349572 50mg Plus Abacavir/Lamivudine Once Daily to Atripla (Also Called The SINGLE Trial) | Phase 3 | Completed | 844 | GSK Investigational Site | 2011-02-01 – 2015-12-03 |
| [NCT03446573](https://clinicaltrials.gov/study/NCT03446573) | Switch Study to Evaluate Dolutegravir Plus Lamivudine in Virologically Suppressed Human Immunodeficiency Virus Type 1 Positive Adults (TANGO) | Phase 3 | Completed | 743 | GSK Investigational Site | 2018-01-18 – 2022-05-03 |
| [NCT00005918](https://clinicaltrials.gov/study/NCT00005918) | Effectiveness and Safety of Two Forms of Stavudine in HIV-Infected Patients | Phase 3 | Completed | 730 | Hugo Ree MD · Prahran Market Clinic | 2000-06 – 2002-04 |
| [NCT02831764](https://clinicaltrials.gov/study/NCT02831764) | An Efficacy, Safety, and Tolerability Study Comparing Dolutegravir (DTG) Plus Lamivudine (3TC) With Dolutegravir Plus Tenofovir/Emtricitabine in Treat… | Phase 3 | Completed | 722 | GSK Investigational Site | 2016-07-18 – 2022-06-29 |
| [NCT02831673](https://clinicaltrials.gov/study/NCT02831673) | An Efficacy, Safety, and Tolerability Study Comparing Dolutegravir Plus Lamivudine With Dolutegravir Plus Tenofovir/Emtricitabine in Treatment naïve H… | Phase 3 | Completed | 719 | GSK Investigational Site | 2016-07-21 – 2022-08-15 |
| [NCT00004583](https://clinicaltrials.gov/study/NCT00004583) | A Phase III Study Comparing Two Different Anti-HIV Drug Combinations in HIV-Positive Patients Without Previous Anti-HIV Drug Therapy | Phase 3 | Completed | 660 | Royal Brisbane Hosp · Royal Perth Hosp · Alfred Hosp | 1999-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 24 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-lamivudine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10284G | Combivir | Lamivudine + zidovudine | Tablet 150 mg-300 mg | Valid |
| 10311Q | 3TC | Lamivudine | Tablet 300 mg | Valid |
| 10315X | Zeffix | Lamivudine | Tablet 100 mg | Valid |
| 10320E | 3TC | Lamivudine | Oral solution 10 mg per mL, 240 mL | Valid |
| 10345L | Triumeq | Dolutegravir + abacavir + lamivudine | Tablet containing dolutegravir 50 mg with abacavir 600 mg and lamivudine 300 mg | Valid |
| 10348P | 3TC | Lamivudine | Tablet 150 mg | Valid |
| 10357D | Abacavir/Lamivudine Viatris | Abacavir + lamivudine | Tablet containing abacavir 600 mg (as sulfate) with lamivudine 300 mg | Valid |
| 11843H | Dovato | Dolutegravir + lamivudine | Tablet containing dolutegravir 50 mg (as sodium) with lamivudine 300 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-lamivudine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Lamivudine the data hold 8 PBS item(s): 8 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 300 mg | 1 |
| Form and strength | Tablet 100 mg | 1 |
| Form and strength | Oral solution 10 mg per mL, 240 mL | 1 |
| Form and strength | Tablet 150 mg | 1 |
| Form and strength | Tablet 150 mg-300 mg | 1 |
| Form and strength | Tablet containing abacavir 600 mg (as sulfate) with lamivudine 300 mg | 1 |
| Form and strength | 2 further value(s) | 2 |
| Brand listed on the PBS | 3TC | 3 |
| Brand listed on the PBS | Zeffix | 1 |
| Brand listed on the PBS | Combivir | 1 |
| Brand listed on the PBS | Abacavir/Lamivudine Viatris | 1 |
| Brand listed on the PBS | Dovato | 1 |
| Brand listed on the PBS | Triumeq | 1 |
| Ingredient(s) | Lamivudine | 4 |
| Ingredient(s) | Lamivudine + zidovudine | 1 |
| Ingredient(s) | Abacavir + lamivudine | 1 |
| Ingredient(s) | Dolutegravir + lamivudine | 1 |
| Ingredient(s) | 1 further value(s) | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 8 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-lamivudine-1 -->

## Safety Considerations

The knowledge graph links lamivudine to the following conditions as contraindication or caution signals. This is graph-derived information and not product label text.
- **Liver and biliary:** liver failure, liver disease, fatty liver disease, non-alcoholic steatohepatitis, pancreatitis, gallbladder disease
- **Renal:** kidney disease, pyoureter
- **Haematological:** neutropenia, agranulocytosis, anaemia (including macrocytic anaemia)
- **Muscle:** myopathy, muscular disease, skeletal muscle disease, myositis, dermatomyositis, familial periodic paralysis
- **Metabolic:** lactic acidosis, hypertriglyceridaemia, obesity disorder, monogenic obesity

**Drug interactions:** 100 interactions were identified in total. The main moderate-level interactions are with:
- Lactitol
- Mannitol
- Sorbitol
- Naltrexone
- Orlistat

Other listed interactions are of unknown severity (for example metformin, omeprazole, pantoprazole, lansoprazole, cimetidine, morphine, vancomycin, amphotericin B and glimepiride).

Please refer to the TGA-approved Product Information (PI) for authoritative warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The SIV prediction is supported only by macaque and in vitro studies, with no human clinical trials. Lamivudine is already approved for HIV, so this is not a genuine new human indication. The evidence level is L4.

**To proceed, the following is needed:**
- A clear decision on whether the SIV/animal-model prediction has any human relevance. If not, deprioritise it.
- Detailed mechanism of action data
- Approved indication text for the ARTG entry and the TGA Product Information safety content
- If a human repurposing opportunity is wanted, evaluate other predictions on their merits. Hepatitis B is the only one with substantial trial evidence, and it is already an approved use.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Epivir (lamivudine) prescribing information, ViiV Healthcare Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=89226149-47fa-4f7d-bb1f-1aa7034486b8) |
| 2026-12-25 | PBS listing facts for Australia (counted over 8 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

