---
layout: default
title: Atazanavir
parent: Model Prediction Only (L5)
nav_order: 64
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Atazanavir: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). Approved use: HIV infectious disease"
monitor_inn: "Atazanavir"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "obsolete familial combined hyperlipidemia"]
---

# Atazanavir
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

## Atazanavir: From HIV Infection to Feline Acquired Immunodeficiency Syndrome
{: .text-alpha }

## One-Sentence Summary

Atazanavir is an HIV protease inhibitor, originally used to treat HIV infection and AIDS.
The TxGNN model predicts it may be effective for **feline acquired immunodeficiency syndrome** (score 0.9998), but **no clinical trials and no publications** support this prediction.
It is a model-only signal and should be treated as a hypothesis.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV infectious disease; AIDS (the ARTG entry in the compiled data has no indication text) |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for atazanavir: "Atazanavir is an HIV-1 antiretroviral drug. […] Atazanavir (ATV) is an azapeptide HIV-1 protease inhibitor (PI). The compound selectively inhibits the virus-specific processing of viral Gag and Gag-Pol polyproteins in HIV-1-infected cells, thus preventing formation of mature virions." ([DailyMed: Reyataz (atazanavir) prescribing information, E.R. Squibb & Sons, L.L.C.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=165cff62-b284-4a27-a65d-9ec8a5bfcdd8), label version 2024-12-05; accessed 2026-11-19.) Based on known information, atazanavir belongs to the HIV protease inhibitor class. Its efficacy in HIV infection is established, and mechanistically it may be applicable to related lentivirus infections.

Feline immunodeficiency virus (FIV) is a lentivirus related to HIV-1 and encodes its own protease. The high prediction score most likely reflects similarity to the HIV indication. However, FIV protease differs from HIV-1 protease in substrate specificity and inhibitor sensitivity, so atazanavir activity against it has not been established.

This is also a veterinary condition. It is not a human indication that could be assessed for TGA registration or PBS listing.

**Other predictions in the ranked list (for context):**
- **Simian immunodeficiency virus infection** (score 0.9998, L4): Plausible mechanism, since SIV protease is broadly susceptible to HIV protease inhibitors. The only publication is a macaque study of combination antiretroviral therapy (PMID 20497048), which does not isolate atazanavir and has no direct clinical relevance.
- **Other predictions** (neurodevelopmental disorder, obsolete familial combined hyperlipidaemia, prostatic fibroma, Brenner tumour, benign reproductive neoplasms, benign prostate phyllodes tumour): No plausible mechanistic link, no trials and no literature. These are likely TxGNN model (deep learning) artefacts.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the top-ranked prediction (feline acquired immunodeficiency syndrome).

For the second-ranked prediction (SIV infection), one publication was found:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [20497048](https://pubmed.ncbi.nlm.nih.gov/20497048/) | 2010 | Animal study | J Infect Dis | In SIV-infected macaques, combination antiretroviral therapy reduced central nervous system viral replication and inflammation, but viral DNA persisted. The study does not isolate atazanavir. |

<!-- review:begin au-lt-20261225-atazanavir-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Atazanavir as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00874523](https://clinicaltrials.gov/study/NCT00874523) | Raltegravir and Atazanavir Dosing Strategy Study | Phase 3 | Completed | 26 | Holdsworth House Medical Practice · St Vincent's Hospital | 2009-07 – 2011-07 |
| [NCT00028301](https://clinicaltrials.gov/study/NCT00028301) | Atazanavir Versus Lopinavir/Ritonavir (LPV/RTV) in Patients Who Have Not Had Success With Protease Inhibitor-Containing HAART Regimen(s) | Phase 3 | Completed | – | Alfred Hosp · Prahran Market Clinic · Saint Vincent's Hosp Med Centre and 1 more site(s) | 2001-02 – 2003-09 |
| [NCT02386098](https://clinicaltrials.gov/study/NCT02386098) | Strategy-confirming Study of BMS-955176 to Treat HIV-1 Infected Treatment-experienced Adults | Phase 2 | Terminated | 86 | GSK Investigational Site | 2015-07-08 – 2017-06-07 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-atazanavir-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10692R | Evotaz | Atazanavir + cobicistat | Tablet containing 300 mg atazanavir and 150 mg cobicistat | Valid |
| 10321F | Reyataz | Atazanavir | Capsule 300 mg (as sulfate) | No longer listed on the PBS Schedule |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-atazanavir-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Atazanavir the data hold 2 PBS item(s): 1 currently listed and 1 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing 300 mg atazanavir and 150 mg cobicistat | 1 |
| Brand listed on the PBS | Evotaz | 1 |
| Ingredient(s) | Atazanavir + cobicistat | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-atazanavir-1 -->

## Safety Considerations

**Contraindication-related disease associations (from knowledge-graph data, not label text):**
liver failure, liver disease, gallbladder disease, hyperglycaemia, diabetes mellitus, diabetic ketoacidosis, chronic hepatitis B and C virus infection, haemophilia, hyperbilirubinaemia (including Gilbert syndrome), nephrolithiasis, acute urate nephropathy, atrioventricular block and lactic acidosis.

**Drug Interactions:** The interaction screen returned 100 records, of which 20 were reviewed. Examples include:
- **Major:** famotidine, ranitidine, rabeprazole, omeprazole (acid-suppressing agents), loperamide, and the corticosteroids triamcinolone and budesonide.
- **Moderate:** acarbose, metformin, pioglitazone, alogliptin, albiglutide, hydrocortisone, betamethasone, alosetron, aprepitant, aluminium hydroxide and calcium carbonate.

Label-based warnings and contraindications were not available. Please refer to the TGA-approved Product Information (PI) for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction rests on model output alone (L5), with no trials or publications. FIV protease sensitivity to atazanavir is unproven, and the indication is veterinary rather than human.

**To proceed, the following is needed:**
- In vitro data showing atazanavir activity against FIV protease, or SIV protease if that direction is pursued
- Mechanism of action data (MOA) from DrugBank
- Package insert warnings and contraindications, to complete safety screening
- Clarification of whether a veterinary indication is within scope, as human-relevant candidates (such as congenital HIV, for pregnancy exposure and safety) are largely extensions of the existing indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Reyataz (atazanavir) prescribing information, E.R. Squibb & Sons, L.L.C.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=165cff62-b284-4a27-a65d-9ec8a5bfcdd8) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

