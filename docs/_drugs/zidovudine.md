---
layout: default
title: Zidovudine
parent: Model Prediction Only (L5)
nav_order: 789
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Zidovudine: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). Approved use: HIV infection and AIDS"
monitor_inn: "Zidovudine"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "obsolete familial combined hyperlipidemia"]
---

# Zidovudine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Zidovudine: From HIV Infection and AIDS to Feline Acquired Immunodeficiency Syndrome
{: .text-alpha }

## One-Sentence Summary

Zidovudine is an antiretroviral medicine originally used to treat HIV infection and AIDS in people.
The TxGNN model predicts it may be effective for **feline acquired immunodeficiency syndrome (FIV/FeLV-related disease in cats)**, a veterinary condition.
This is supported by **0 registered clinical trials** and **20 publications**, all animal studies.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV infection and AIDS (the ARTG approved-indication text is not available in the data compiled for this report) |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 (veterinary clinical and cohort studies; the remainder is preclinical animal work) |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Zidovudine is a nucleoside reverse transcriptase inhibitor (NRTI). According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for zidovudine: "Zidovudine is an antiretroviral agent. […] Zidovudine is a synthetic nucleoside analogue. Intracellularly, zidovudine is phosphorylated to its active 5′-triphosphate metabolite, zidovudine triphosphate (ZDV-TP). The principal mode of action of ZDV-TP is inhibition of reverse transcriptase (RT) via DNA chain termination after incorporation of the nucleotide analogue." ([DailyMed: Retrovir (zidovudine) prescribing information, ViiV Healthcare Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6df09f15-b102-431c-adde-d7aeef6f5d84), label version 2024-11-13; accessed 2026-11-19.) Based on its drug class, it is converted inside cells to an active triphosphate form that blocks the reverse transcriptase enzyme, which retroviruses need to replicate.

Feline immunodeficiency virus (FIV) is a lentivirus closely related to HIV. It replicates through the same reverse transcriptase-dependent process, so the mechanism is directly conserved. This explains the very high model score, and zidovudine has long been used experimentally in cats.

The prediction is a veterinary indication, so it is of limited relevance to human drug repurposing. It largely reflects the drug's existing antiretroviral activity in a closely related animal model. The findings in the same-family simian immunodeficiency virus (SIV) model point the same way.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [22816032](https://pubmed.ncbi.nlm.nih.gov/22816032/) | 2012 | Veterinary clinical study | Viruses | Compared zidovudine alone and combined with interferon-α, lamivudine or valproic acid in naturally FIV-infected cats over one year, assessing viral load, CD4+/CD8+ ratio and neurological signs |
| [7495172](https://pubmed.ncbi.nlm.nih.gov/7495172/) | 1995 | Controlled veterinary study | Zentralbl Veterinarmed A | Long-term oral AZT (5 mg/kg three times daily) vs conventional symptomatic therapy in FIV-seropositive cats with clinical disease (n = 9 vs 5) |
| [1363008](https://pubmed.ncbi.nlm.nih.gov/1363008/) | 1992 | Veterinary clinical study | Vet Immunol Immunopathol | Assessed efficacy and side effects of AZT and PMEA in cats naturally infected with FIV or FeLV who had clinical symptoms |
| [25855689](https://pubmed.ncbi.nlm.nih.gov/25855689/) | 2016 | Veterinary follow-up | J Feline Med Surg | Effects of 5-6 years of antiretroviral therapy, starting with AZT, in FIV-infected domestic cats |
| [21723621](https://pubmed.ncbi.nlm.nih.gov/21723621/) | 2011 | Veterinary cohort | Vet Immunol Immunopathol | Immune-endocrine interactions in 20 treated and untreated naturally FIV-infected cats followed for six months |
| [7688949](https://pubmed.ncbi.nlm.nih.gov/7688949/) | 1993 | Experimental animal study | Arch Virol | In experimentally infected cats, zidovudine did not prevent infection but lowered plasma virus titres at 2 weeks |
| [8381867](https://pubmed.ncbi.nlm.nih.gov/8381867/) | 1993 | Experimental animal study | J Acquir Immune Defic Syndr | Prophylactic zidovudine prevented early viraemia and lymphocyte decline but not primary FIV infection |
| [7749786](https://pubmed.ncbi.nlm.nih.gov/7749786/) | 1995 | Experimental animal study | J Acquir Immune Defic Syndr | Early suppression of viraemia did not alter the spread of FIV infection; CD4 counts were higher in treated cats |
| [2178336](https://pubmed.ncbi.nlm.nih.gov/2178336/) | 1990 | Animal study (FeLV) | Antimicrob Agents Chemother | Interferon-α plus AZT vs AZT alone in presymptomatic cats with persistent FeLV-related immunodeficiency |
| [2164083](https://pubmed.ncbi.nlm.nih.gov/2164083/) | 1990 | Animal study (FeLV) | J Acquir Immune Defic Syndr | AZT inhibited FeLV-FAIDS replication in vitro, with added effect from interferon-α; oral dosing in cats reached measurable plasma levels |

---

<!-- review:begin au-lt-20261225-zidovudine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Zidovudine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00192660](https://clinicaltrials.gov/study/NCT00192660) | HIV Infection And Metabolic Abnormalities Protocol 1 (HAMA001) | Phase 4 | Completed | 80 | St. Vincent's Hospital | 2003-02 – 2007-12 |
| [NCT00192621](https://clinicaltrials.gov/study/NCT00192621) | Seronegatives and Metabolic Abnormalities Protocol 2 (SAMA002): Study to Compare the Effect of Kaletra and Combivir® in HIV-Negative Healthy Subjects | Phase 4 | Completed | 50 | St Vincents Hospital | 2004-11 – 2006-12 |
| [NCT00192595](https://clinicaltrials.gov/study/NCT00192595) | Tenofovir in HIV/HBV Coinfection | Phase 4 | Completed | 36 | St. Vincent's Hospital · The Alfred Hospital | 2004-01 – 2007-01 |
| [NCT00098293](https://clinicaltrials.gov/study/NCT00098293) | Trial of Maraviroc (UK-427,857) in Combination With Zidovudine/Lamivudine Versus Efavirenz in Combination With Zidovudine/Lamivudine | Phase 3 | Completed | 916 | Pfizer Investigational Site | 2004-11 – 2012-12 |
| [NCT00001119](https://clinicaltrials.gov/study/NCT00001119) | Effects on the Immune System of Anti-HIV Drugs in Patients Recently Infected With HIV | N/A | Completed | 288 | Saint Vincent's Hosp Med Centre | 1999-10 |
| [NCT00002001](https://clinicaltrials.gov/study/NCT00002001) | The Antiviral Efficacy of Concurrent Zidovudine and 2',3'-Dideoxyinosine or 2',3'-Dideoxycytidine in Patients With Human Immunodeficiency Virus Diseas… | N/A | Completed | – | Saint Vincent's Hosp Med Centre | – |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 6 record(s) found; 6 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-zidovudine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10266H | Retrovir | Zidovudine | Capsule 100 mg | Valid |
| 10284G | Combivir | Lamivudine + zidovudine | Tablet 150 mg-300 mg | Valid |
| 10360G | Retrovir | Zidovudine | Capsule 250 mg | Valid |
| 10361H | Retrovir | Zidovudine | Syrup 10 mg per mL, 200 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-zidovudine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Zidovudine the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 100 mg | 1 |
| Form and strength | Capsule 250 mg | 1 |
| Form and strength | Syrup 10 mg per mL, 200 mL | 1 |
| Form and strength | Tablet 150 mg-300 mg | 1 |
| Brand listed on the PBS | Retrovir | 3 |
| Brand listed on the PBS | Combivir | 1 |
| Ingredient(s) | Zidovudine | 3 |
| Ingredient(s) | Lamivudine + zidovudine | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-zidovudine-1 -->

## Safety Considerations

Disease associations recorded for zidovudine in the knowledge graph used by the model (these are not label text) include:
- **Haematological:** neutropenia, agranulocytosis, anaemia (including macrocytic anaemia)
- **Hepatic and metabolic:** liver disease and failure, fatty liver disease, non-alcoholic steatohepatitis, lactic acidosis, hypertriglyceridaemia, pancreatitis, gallbladder disease
- **Muscle:** myopathy, myositis, dermatomyositis, skeletal muscle disease
- **Other:** kidney disease, obesity disorders

Drug interactions: 100 interactions were recorded. The main ones are:
- **Moderate:** amphotericin B (including lipid and cholesteryl sulfate formulations), corticosteroids (betamethasone, budesonide, dexamethasone, hydrocortisone, prednisolone, prednisone, triamcinolone), statins (rosuvastatin, simvastatin), naltrexone and orlistat
- **Minor:** cimetidine and clarithromycin

Trial literature also describes pharmacokinetic interactions with probenecid and acetaminophen.

For full warnings and contraindications, please refer to the TGA-approved Product Information (PI).

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction is a veterinary indication supported only by animal studies, with no human trials. It is of limited value for human drug repurposing in Australia. The model's high score mainly reflects zidovudine's known antiretroviral mechanism.

Two lower-ranked predictions have direct human evidence, but they fall within the existing HIV indication family rather than being true repurposing. They are:
- **AIDS-related complex:** a completed Phase 3 trial (NCT00001011, 538 participants), which is historical because current practice uses combination antiretroviral therapy.
- **Perinatal and congenital HIV:** Phase 3 trials (NCT00102960, NCT00001104) and guideline-level evidence.

These two could proceed with guardrails: haematological monitoring, myopathy and lactic acidosis surveillance, DDI review, and monitoring for congenital malformations and neonatal haematological toxicity in pregnancy use.

**To proceed, the following is needed:**
- A clear scope decision on whether veterinary indications are in scope for this assessment
- Detailed mechanism-of-action data
- TGA Product Information warnings and contraindications, and the approved indication text for the ARTG entry
- For the human-relevant predictions, comparison against current Australian antiretroviral guidelines

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data were not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Retrovir (zidovudine) prescribing information, ViiV Healthcare Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6df09f15-b102-431c-adde-d7aeef6f5d84) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 6 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

