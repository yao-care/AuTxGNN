---
layout: default
title: Metronidazole
parent: Model Prediction Only (L5)
nav_order: 473
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Metronidazole: predicted new indication Pneumocystosis (evidence level L5). Approved use: Anaerobic bacterial infections, giardiasis, bacterial vaginosis…"
monitor_inn: "Metronidazole"
predicted_indications: ["pneumocystosis", "punctate epithelial keratoconjunctivitis", "ulcerative proctosigmoiditis", "nocardiosis", "postmenopausal atrophic vaginitis", "Cryptococcal meningitis", "papillary conjunctivitis", "myiasis", "cap polyposis", "ulceration of vulva"]
---

# Metronidazole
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

## Metronidazole: From Anaerobic and Protozoal Infections to Pneumocystosis
{: .text-alpha }

## One-Sentence Summary

Metronidazole is an antibacterial and antiprotozoal drug, originally used for anaerobic infections, giardiasis, bacterial vaginosis, rosacea and similar conditions.
The TxGNN model predicts it may be effective for **pneumocystosis**, but there are **no registered clinical trials** and only **10 publications**, none of which shows metronidazole efficacy against *Pneumocystis*.
The prediction is therefore best viewed as a model signal with a weak mechanistic basis, not an evidence-backed lead.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Anaerobic bacterial infections, giardiasis, bacterial vaginosis, rosacea, peritonitis, intracranial abscess and others (approved indication text for the Australian product is not available) |
| Predicted New Indication | Pneumocystosis |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (8 of 8 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 8 (valid: 8) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for metronidazole: "Metronidazole, a nitroimidazole, exerts antibacterial effects in an anaerobic environment against most obligate anaerobes. Once metronidazole enters the organism by passive diffusion and activated in the cytoplasm of susceptible anaerobic bacteria, it is reduced; this process includes intra-cellular electron transport donors such as ferredoxin and transfer of an electron to the nitro group of the metronidazole leading to formation of a short-lived nitroso free radical." ([DailyMed: metronidazole prescribing information, Hospira, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=49360d6f-c8b3-420e-af75-154cf7b05255), label version 2026-11-02; accessed 2026-11-19.) Metronidazole is a nitroimidazole that is active against anaerobic bacteria and protozoa. Reduction of its nitro group produces DNA-damaging radicals.

*Pneumocystis* is now classified as a fungus, and the nitro-reduction mechanism does not give an established link to it. The retrieved literature is made up of general antiparasitic drug reviews and AIDS opportunistic infection reports. In these, metronidazole was used for coexisting infections such as amoebiasis, not for *Pneumocystis*. The standard treatment mentioned in the literature is trimethoprim-sulfamethoxazole.

The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [1545596](https://pubmed.ncbi.nlm.nih.gov/1545596/) | 1992 | Review | Mayo Clin Proc | Overview of antiparasitic agents, including resistance and toxicity issues |
| [7355683](https://pubmed.ncbi.nlm.nih.gov/7355683/) | 1980 | Review | Am Fam Physician | Drugs of choice: metronidazole for amoebic colitis and trichomoniasis; trimethoprim-sulfamethoxazole for pneumocystis pneumonia |
| [1782741](https://pubmed.ncbi.nlm.nih.gov/1782741/) | 1991 | Review | Clin Pharmacokinet | Pharmacokinetic rationale for antiprotozoal therapy in normal and immunocompromised hosts |
| [2996829](https://pubmed.ncbi.nlm.nih.gov/2996829/) | 1985 | Review | Clin Pharm | Therapies for infectious complications of AIDS, with *P. carinii* pneumonia the most common |
| [26518395](https://pubmed.ncbi.nlm.nih.gov/26518395/) | 2015 | Review | Top Antivir Med | HIV-related opportunistic infections remain relevant; no metronidazole benefit shown |
| [9 others] | – | – | – | Case reports and reviews are not listed individually because they do not address metronidazole use in pneumocystosis |

Note: [6282154](https://pubmed.ncbi.nlm.nih.gov/6282154/) (1982, case report) and [2338506](https://pubmed.ncbi.nlm.nih.gov/2338506/) (1990, case report) describe patients treated with metronidazole for other conditions who then developed *Pneumocystis* pneumonia. They do not support efficacy.

<!-- review:begin au-lt-20261225-metronidazole-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Metronidazole as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00230971](https://clinicaltrials.gov/study/NCT00230971) | Study Comparing Tigecycline Versus Ceftriaxone Sodium Plus Metronidazole in Complicated Intra-abdominal Infection (cIAI) | Phase 4 | Completed | 473 | Nambour · Cairns · Parkville | 2005-10 – 2008-09 |
| [NCT01420367](https://clinicaltrials.gov/study/NCT01420367) | Are Post-operative Antibiotics Indicated in Simple Appendicitis? | N/A | Completed | 300 | Monash Medical Centre | 2011-11 – 2013-12 |
| [NCT07875673](https://clinicaltrials.gov/study/NCT07875673) | A Study to Test New Investigational Drugs (LCFA-01and LC103) for Bacterial Vaginosis (BV) Treatment | Phase 1 | Not Yet Recruiting | 280 | Emeritus Research Sydney · University of the Sunshine Coast Clinical Trials Maroochydore · University of the Sunshine Coast Clinical Trials Morayfield and 1 more site(s) | 2027-02-03 – 2028-05-20 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-metronidazole-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1621H | METRONIDAMED | Metronidazole | Tablet 400 mg | Valid |
| 1630T | Flagyl S | Metronidazole | Oral suspension containing metronidazole benzoate 320 mg per 5 mL, 100 mL | Valid |
| 1636D | METRONIDAMED | Metronidazole | Tablet 200 mg | Valid |
| 1642K | Flagyl | Metronidazole | Suppositories 500 mg, 10 | Valid |
| 3339R | METRONIDAMED | Metronidazole | Tablet 200 mg | Valid |
| 3341W | Flagyl S | Metronidazole | Oral suspension containing metronidazole benzoate 320 mg per 5 mL, 100 mL | Valid |
| 5155H | METRONIDAMED | Metronidazole | Tablet 400 mg | Valid |
| 5157K | Flagyl | Metronidazole | Suppositories 500 mg, 10 | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-metronidazole-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Metronidazole the data hold 8 PBS item(s): 8 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 400 mg | 2 |
| Form and strength | Oral suspension containing metronidazole benzoate 320 mg per 5 mL, 100 mL | 2 |
| Form and strength | Tablet 200 mg | 2 |
| Form and strength | Suppositories 500 mg, 10 | 2 |
| Brand listed on the PBS | METRONIDAMED | 4 |
| Brand listed on the PBS | Flagyl S | 2 |
| Brand listed on the PBS | Flagyl | 2 |
| Ingredient(s) | Metronidazole | 8 |

Source: PBS Schedule items as held in the data used for this report; counted over 8 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-metronidazole-1 -->

## Safety Considerations

**Contraindications / conditions of concern (not label text):** liver failure and liver disease, epilepsy, kidney disease, haematological disease, neutropenia, leukopenia, agranulocytosis, blood coagulation disease, congestive heart failure, diabetes mellitus and diabetic ketoacidosis, gout, gallbladder disease, peripheral neuropathy and other peripheral nervous system disease, brain disease, optic nerve and visual pathway disease, non-infectious meningitis, dermatitis, pyoureter, and substance abuse/dependence.

**Drug Interactions:** 100 interactions were identified. Among those reviewed:
- **Major:** Ethanol (avoid concurrent use)
- **Moderate:** Paclitaxel, adalimumab, trastuzumab emtansine, ethinylestradiol, estradiol, butalbital, amobarbital, amiodarone, celecoxib, loperamide
- **Minor:** Abiraterone, tramadol, famotidine, salbutamol, alfuzosin, amisulpride, amitriptyline, anagrelide, propofol

Please also refer to the TGA-approved Product Information (PI) for the full warnings and contraindications, as label text was not available.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no clinical trials and no supporting literature, and *Pneumocystis* is a fungus against which metronidazole has no known mechanism. Effective, established treatment already exists, so there is no clear unmet need to justify further investigation.

**To proceed, the following is needed:**
- Mechanistic or in vitro evidence of metronidazole activity against *Pneumocystis*
- Mechanism of action data for the drug
- Review of the TGA Product Information for approved indications, warnings and contraindications
- Comparison with the other predicted indications, as ulcerative proctosigmoiditis, cap polyposis, myiasis and vulvar ulceration have more biologically plausible, though still indirect, support (L4)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: metronidazole prescribing information, Hospira, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=49360d6f-c8b3-420e-af75-154cf7b05255) |
| 2026-12-25 | PBS listing facts for Australia (counted over 8 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

