---
layout: default
title: Rilpivirine
parent: Model Prediction Only (L5)
nav_order: 634
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
description: "Rilpivirine: predicted new indication Feline acquired immunodeficiency syndrome . The best-evidenced predic… (evidence level L5). Approved use: HIV infectious disease"
monitor_inn: "Rilpivirine"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
---

# Rilpivirine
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

## Rilpivirine: From HIV Infection to Feline Acquired Immunodeficiency Syndrome
{: .text-alpha }

## One-Sentence Summary

Rilpivirine is a non-nucleoside reverse transcriptase inhibitor (NNRTI) originally used to treat HIV infection and AIDS.
The TxGNN model's top-ranked prediction is feline acquired immunodeficiency syndrome. However, the best-supported prediction is **simian immunodeficiency virus (SIV) infection**, which has **no registered clinical trials** and **5 publications**, all preclinical or review articles.
Overall, this prediction is largely an extension of the existing HIV indication rather than a new human use.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV infectious disease; AIDS (the ARTG entry has no indication text in the data compiled for this report) |
| Predicted New Indication | Feline acquired immunodeficiency syndrome (top-ranked by TxGNN; veterinary). The best-evidenced prediction is simian immunodeficiency virus infection (rank 2, an animal model of HIV) |
| TxGNN Prediction Score | 0.9997 (both feline AIDS and SIV infection) |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (3 of 3 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 3 (valid: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for rilpivirine: "Rilpivirine is an antiviral drug. […] Rilpivirine is a diarylpyrimidine non-nucleoside reverse transcriptase inhibitor (NNRTI) of human immunodeficiency virus type 1 (HIV-1) and inhibits HIV-1 replication by non-competitive inhibition of HIV-1 reverse transcriptase (RT). Rilpivirine does not inhibit the human cellular DNA polymerases α, β and γ." ([DailyMed: Edurant (rilpivirine hydrochloride) prescribing information, Janssen Products, LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=03880372-2c68-45c6-a53a-f420c49541d6), label version 2025-08-28; accessed 2026-11-19.) Based on known information, rilpivirine is an NNRTI that allosterically inhibits HIV-1 reverse transcriptase. Its efficacy in HIV infection is established, and it may be mechanistically applicable to related lentiviral infections.

**Feline AIDS (rank 1):** Feline immunodeficiency virus (FIV) has a reverse transcriptase related to that of HIV. A 2023 biochemical and structural study compared NNRTIs, including rilpivirine, against FIV and HIV enzymes. The evidence is in vitro and indirect, with no in vivo or clinical data in cats. This is a veterinary indication with limited relevance to human drug repurposing.

**SIV infection (rank 2):** SIV and SHIV (a chimeric virus containing HIV-1 reverse transcriptase) are the standard macaque models of HIV, so rilpivirine's mechanism is directly relevant. Macaque studies of long-acting rilpivirine, alone or with cabotegravir, cover resistance selection, post-exposure prophylaxis and sustained remission after early treatment. These data mainly support the existing HIV indication and long-acting formulation development.

Another prediction, a genetic neurodevelopmental disorder, has no evidence or plausible mechanistic link. Its score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered for the lead predicted indications (feline AIDS and SIV infection).

## Literature Evidence

The table lists the 6 publications compiled for the two lead predictions. Preclinical studies are listed first, followed by a review.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38031646](https://pubmed.ncbi.nlm.nih.gov/38031646/) | 2023 | In vitro biochemical/structural study | J Vet Sci | Compared nevirapine, efavirenz and rilpivirine against feline and human immunodeficiency virus reverse transcriptase to assess NNRTI potential for FIV |
| [26438501](https://pubmed.ncbi.nlm.nih.gov/26438501/) | 2015 | Preclinical (macaque) | Antimicrob Agents Chemother | Long-acting rilpivirine selected drug-resistant variants at a low frequency in macaques infected with SIV containing HIV-1 reverse transcriptase |
| [41370971](https://pubmed.ncbi.nlm.nih.gov/41370971/) | 2026 | Preclinical (macaque) | EBioMedicine | Evaluated a single injection of long-acting cabotegravir plus rilpivirine as post-exposure prophylaxis |
| [39632836](https://pubmed.ncbi.nlm.nih.gov/39632836/) | 2024 | Preclinical (macaque) | Nat Commun | Early treatment with long-acting cabotegravir/rilpivirine plus oral emtricitabine/tenofovir alafenamide was studied for SHIV remission |
| [42040962](https://pubmed.ncbi.nlm.nih.gov/42040962/) | 2026 | Preclinical (newborn macaque) | Research Square | Long-acting lenacapavir with cabotegravir achieved sustained virologic remission in early-life SIV infection (rilpivirine not the focus) |
| [29746267](https://pubmed.ncbi.nlm.nih.gov/29746267/) | 2018 | Review | Curr Opin HIV AIDS | Review of cabotegravir for antiretroviral therapy and prevention (indirect for rilpivirine) |

<!-- review:begin au-lt-20261225-rilpivirine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Rilpivirine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01715636](https://clinicaltrials.gov/study/NCT01715636) | Safety, Tolerability,and Adherence to Co-formulated Tenofovir-emtricitabine-rilpivirine Used as HIV Nonoccupational Post-exposure Prophylaxis in Men W… | Phase 4 | Completed | 100 | Sydney Sexual Heatlh Centre · St Vincents Hospital · The Alfred Hospital and 1 more site(s) | 2012-12 – 2014-07 |
| [NCT03299049](https://clinicaltrials.gov/study/NCT03299049) | Efficacy, Safety and Tolerability Study of Long-acting Cabotegravir Plus Long-acting Rilpivirine (CAB LA + RPV LA) in Human-immunodeficiency Virus-1 (… | Phase 3 | Active Not Recruiting | 1049 | GSK Investigational Site | 2017-10-27 – 2029-12-31 |
| [NCT07682961](https://clinicaltrials.gov/study/NCT07682961) | Study of Lenacapavir, Teropavimab, and Zinlirvimab Versus Cabotegravir and Rilpivirine in Virologically Suppressed Adults With HIV-1 on Oral Daily Ant… | Phase 3 | Recruiting | 850 | Taylor Square Private Clinic · Momentum Clinical Research Darlinghurst · East Sydney Doctors and 2 more site(s) | 2026-07-14 – 2033-03 |
| [NCT04542070](https://clinicaltrials.gov/study/NCT04542070) | A Study to Evaluate Efficacy and Safety of Cabotegravir (CAB) Long Acting (LA) Plus (+) Rilpivirine (RPV) LA Versus BIKTARVY® (BIK) in Participants Wi… | Phase 3 | Completed | 687 | GSK Investigational Site | 2020-11-09 – 2023-04-17 |
| [NCT02951052](https://clinicaltrials.gov/study/NCT02951052) | Study Evaluating the Efficacy, Safety, and Tolerability of Switching to Long-acting Cabotegravir Plus Long-acting Rilpivirine From Current Antiretrovi… | Phase 3 | Active Not Recruiting | 618 | GSK Investigational Site | 2016-10-28 – 2029-12-31 |
| [NCT01266902](https://clinicaltrials.gov/study/NCT01266902) | A Trial With TMC278-TIDP6-C222 for Continued TMC278 Access in Patients Infected With Human Immunodeficiency Virus-1 | Phase 3 | Completed | 482 | Darlinghurst · Melbourne · Perth and 2 more site(s) | 2011-02 – 2020-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 6 record(s) found; 6 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-rilpivirine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10298B | Edurant | Rilpivirine | Tablet 25 mg (as hydrochloride) | Valid |
| 11104K | Odefsey | emtricitabine + rilpivirine + tenofovir alafenamide | Tablet containing emtricitabine 200 mg with rilpivirine 25 mg with tenofovir alafenamide 25 mg | Valid |
| 11540J | Juluca | Dolutegravir + rilpivirine | Tablet containing dolutegravir 50 mg (as sodium) with rilpivirine 25 mg (as hydrochloride) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-rilpivirine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Rilpivirine the data hold 3 PBS item(s): 3 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 25 mg (as hydrochloride) | 1 |
| Form and strength | Tablet containing dolutegravir 50 mg (as sodium) with rilpivirine 25 mg (as hydrochloride) | 1 |
| Form and strength | Tablet containing emtricitabine 200 mg with rilpivirine 25 mg with tenofovir alafenamide 25 mg | 1 |
| Brand listed on the PBS | Edurant | 1 |
| Brand listed on the PBS | Juluca | 1 |
| Brand listed on the PBS | Odefsey | 1 |
| Ingredient(s) | Rilpivirine | 1 |
| Ingredient(s) | Dolutegravir + rilpivirine | 1 |
| Ingredient(s) | emtricitabine + rilpivirine + tenofovir alafenamide | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 3 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-rilpivirine-1 -->

## Safety Considerations

- **Contraindications and disease associations (knowledge graph, not label text):** The knowledge graph links rilpivirine to long QT syndrome (including familial), torsades de pointes, liver failure, liver disease, fatty liver disease, non-alcoholic steatohepatitis, kidney disease, chronic hepatitis B virus infection, lactic acidosis, Fanconi renotubular syndrome, hypophosphataemia, osteomalacia, rickets, gallbladder disease, obesity disorders and pyoureter. Some of these entries likely reflect class effects of other antiretrovirals, and they should be verified against the label.
- **Drug interactions (100 recorded; main ones shown):**
  - **Major:** famotidine, ranitidine, cimetidine, omeprazole, esomeprazole, rabeprazole, dexlansoprazole, dexamethasone, dolasetron, cisapride. Acid-suppressing drugs are the key concern because rilpivirine absorption depends on gastric acidity.
  - **Moderate:** loperamide, aprepitant, bisacodyl, clarithromycin, magnesium oxide, aluminium hydroxide, calcium carbonate, castor oil, clotrimazole, polyethylene glycol with electrolytes.

For warnings and formal contraindications, please refer to the TGA-approved Product Information (PI).

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top predictions are either veterinary (feline AIDS) or animal models of the existing HIV indication (SIV/SHIV), supported only by in vitro and macaque data (Evidence Level L4). They do not represent a new human indication, and no clinical trials are registered.

**To proceed, the following is needed:**
- Mechanism of action data and the ARTG approved indication text
- TGA Product Information warnings and contraindications to complete safety screening
- If a human question is pursued, a focus on the human-relevant leads: long-acting rilpivirine in pregnancy and HIV/HCV coinfection (where one cohort suggests possible liver stiffness benefit), neither of which is anti-HCV efficacy
- Verification of knowledge graph contraindications (QT prolongation, hepatic and renal disease) against the PI

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Edurant (rilpivirine hydrochloride) prescribing information, Janssen Products, LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=03880372-2c68-45c6-a53a-f420c49541d6) |
| 2026-12-25 | PBS listing facts for Australia (counted over 3 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 6 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

