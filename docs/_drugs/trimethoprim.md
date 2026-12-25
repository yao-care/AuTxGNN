---
layout: default
title: Trimethoprim
parent: Model Prediction Only (L5)
nav_order: 756
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
description: "Trimethoprim: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). Approved use: Urinary tract infection, infectious otitis media, pneumocystosis…"
monitor_inn: "Trimethoprim"
predicted_indications: ["punctate epithelial keratoconjunctivitis"]
---

# Trimethoprim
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

## Trimethoprim: From Urinary Tract Infection to Punctate Epithelial Keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Trimethoprim is an antibacterial originally used for urinary tract infections, as well as ear, eye and other infections.
The TxGNN model predicts it may be effective for **punctate epithelial keratoconjunctivitis**,
but **no clinical trials or publications** currently support this specific prediction, so it rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Urinary tract infection, infectious otitis media, pneumocystosis, shigellosis, conjunctivitis (indication text is not recorded in the Australian licence data) |
| Predicted New Indication | Punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9957 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (8 of 8 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 8 (valid: 8) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for trimethoprim: "Trimethoprim blocks the production of tetrahydrofolic acid from dihydrofolic acid by binding to and reversibly inhibiting the required enzyme, dihydrofolate reductase. This binding is very much stronger for the bacterial enzyme than for the corresponding mammalian enzyme." ([DailyMed: trimethoprim prescribing information, SQUARE PHARMACEUTICALS PLC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e53ccf1b-315f-4454-824e-f69769908597), label version 2026-11-15; accessed 2026-11-19.) Based on known information, trimethoprim is a dihydrofolate reductase (DHFR) inhibitor antibacterial. Its efficacy in bacterial infections, including conjunctivitis (usually as a topical combination with polymyxin B), is established.

Punctate epithelial keratoconjunctivitis is often viral (for example adenoviral) or inflammatory in origin. An antibacterial would not be expected to act on those causes. The high TxGNN score likely reflects network proximity to the approved conjunctivitis indications rather than a distinct mechanism. Only a possible role against secondary bacterial infection is plausible.

## Clinical Trial Evidence

Currently no related clinical trials registered for punctate epithelial keratoconjunctivitis.

## Literature Evidence

Currently no related literature available for this predicted indication.

For context, the data compiled for this report include literature on the already-established indication of conjunctivitis, which is not new evidence for the predicted indication:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [19043945](https://pubmed.ncbi.nlm.nih.gov/19043945/) | 2008 | RCT | J Pediatr Ophthalmol Strabismus | Polymyxin B/trimethoprim ophthalmic solution compared with moxifloxacin for speed of clinical efficacy in bacterial conjunctivitis |
| [30007329](https://pubmed.ncbi.nlm.nih.gov/30007329/) | 2018 | Systematic review/Meta-analysis | J Pediatric Infect Dis Soc | Antibiotic treatments, including trimethoprim, for neonatal chlamydial conjunctivitis |
| [6204534](https://pubmed.ncbi.nlm.nih.gov/6204534/) | 1984 | Clinical study | Am J Ophthalmol | Trimethoprim-containing ophthalmic solutions in bacterial conjunctivitis or blepharitis |
| [8595639](https://pubmed.ncbi.nlm.nih.gov/8595639/) | 1995 | Survey | Clin Ther | Children with acute bacterial conjunctivitis treated with trimethoprim-polymyxin B ophthalmic solution |

<!-- review:begin au-lt-20261225-trimethoprim-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Trimethoprim as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT05199324](https://clinicaltrials.gov/study/NCT05199324) | Early Oral Switch for Uncomplicated Gram-negative Bacteraemia | Phase 4 | Completed | 720 | Gold Coast University Hospital · Princess Alexandra Hospital · Royal Melbourne Hospital | 2022-06-03 – 2026-07-23 |
| [NCT07202052](https://clinicaltrials.gov/study/NCT07202052) | Role of Antibiotic Therapy or Immunoglobulin On iNfections in hAematoLogy Platform Trial (RATIONAL-PT) | Phase 2/3 | Recruiting | 900 | Royal Adelaide Hospital · Austin Hospital · Northern Health | 2025-05-06 – 2027-03-31 |
| [NCT07202078](https://clinicaltrials.gov/study/NCT07202078) | Role of Antibiotic Therapy or Immunoglobulin On iNfections in hAematoLogy: Starting Immunoglobulin (Start Ig) | Phase 2/3 | Recruiting | 900 | Royal Adelaide Hospital · Austin Hospital · Northern Health | 2025-05-07 – 2027-03-31 |
| [NCT07202091](https://clinicaltrials.gov/study/NCT07202091) | Role of Antibiotic Therapy or Immunoglobulin On iNfections in hAematoLogy Immunoglobulin Stopping or Extension (Stop Ig) | Phase 2/3 | Recruiting | 900 | Royal Adelaide Hospital · Austin Hospital · Northern Health | 2025-05-06 – 2027-03-31 |
| [NCT05678621](https://clinicaltrials.gov/study/NCT05678621) | Role of Antibiotic Therapy or Immunoglobulin On iNfections in hAematoLogy: Immunoglobulin Stopping or Extension | Phase 2/3 | Recruiting | 300 | Canberra Hospital · Concord Hospital · Royal North Shore and 4 more site(s) | 2022-11-30 – 2027-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-trimethoprim-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2666H | Alprim | Trimethoprim | Tablet 300 mg | Valid |
| 2922T | Alprim | Trimethoprim | Tablet 300 mg | Valid |
| 2951H | Bactrim DS | Trimethoprim + sulfamethoxazole | Tablet 160 mg-800 mg | Valid |
| 3103H | Septrin | Trimethoprim + sulfamethoxazole | Paediatric oral suspension 40 mg-200 mg per 5 mL, 100 mL | Valid |
| 3390K | Bactrim DS | Trimethoprim + sulfamethoxazole | Tablet 160 mg-800 mg | Valid |
| 3391L | Septrin | Trimethoprim + sulfamethoxazole | Paediatric oral suspension 40 mg-200 mg per 5 mL, 100 mL | Valid |
| 10784N | Bactrim DS | Trimethoprim + sulfamethoxazole | Tablet 160 mg-800 mg | Valid |
| 10785P | Alprim | Trimethoprim | Tablet 300 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The listed Australian products are oral: trimethoprim tablets and trimethoprim with sulfamethoxazole tablets and paediatric suspension. The predicted ocular indication would likely need a topical ophthalmic formulation, and no route compatibility assessment is available.

<!-- review:begin au-lic-20261117-trimethoprim-1 -->

> **Review correction (2026-11-17)**: Originally stated: "The only listed Australian product is an oral tablet." Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-trimethoprim-1 -->

<!-- review:begin au-lf-20261225-trimethoprim-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Trimethoprim the data hold 8 PBS item(s): 8 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 300 mg | 3 |
| Form and strength | Tablet 160 mg-800 mg | 3 |
| Form and strength | Paediatric oral suspension 40 mg-200 mg per 5 mL, 100 mL | 2 |
| Brand listed on the PBS | Alprim | 3 |
| Brand listed on the PBS | Bactrim DS | 3 |
| Brand listed on the PBS | Septrin | 2 |
| Ingredient(s) | Trimethoprim + sulfamethoxazole | 5 |
| Ingredient(s) | Trimethoprim | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 8 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-trimethoprim-1 -->

## Cytotoxicity

Not applicable. Trimethoprim is not an antineoplastic drug, so this section is omitted.

## Safety Considerations

Product Information warnings and contraindications were not available. The following come from the drug's knowledge-graph relationships and from interaction screening, and should be confirmed against the TGA-approved Product Information (PI).

- **Disease-level contraindications (knowledge graph, not label text)**: porphyria (including inherited porphyria and other porphyrin metabolism disorders), kidney disease, liver disease, gallbladder disease, thrombocytopenia, neutropenia, agranulocytosis, G6PD deficiency, folic acid deficiency anaemia, *Clostridium difficile* colitis, perinatal necrotising enterocolitis, glycogen storage disease, cystinuria, galactosaemia and pyoureter.
- **Drug Interactions** (100 interactions identified; selected examples):
  - **Major**: potassium citrate, potassium bicarbonate, potassium chloride, potassium gluconate (hyperkalaemia risk).
  - **Moderate**: metformin, pioglitazone, rosiglitazone, repaglinide, balsalazide, picosulfuric acid, sapropterin.
- **Other considerations from the prediction analysis**: trimethoprim-sulfamethoxazole is a recognised cause of drug-induced vasculitis and hypersensitivity, and carries a risk of hyperkalaemia and renal effects.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no trials or literature behind it (L5). The proposed indication is often viral or inflammatory, so a DHFR-inhibiting antibacterial has no clear mechanistic role. The only single-ingredient Australian product is an oral tablet (combinations with sulfamethoxazole are also listed as tablets and a paediatric oral suspension).

<!-- review:begin au-lic-20261124b-trimethoprim-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The only Australian product is an oral tablet." Corrected: the earlier wording did not distinguish the single-ingredient product from the combination products that are also PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-trimethoprim-1 -->

**To proceed, the following is needed:**
- Mechanism of action data and a clear causal link (bacterial versus viral or inflammatory aetiology) for punctate epithelial keratoconjunctivitis
- Evidence from clinical studies in this condition, including any registered trials (ClinicalTrials.gov or ANZCTR)
- Route and formulation assessment (a topical ophthalmic product versus the registered oral tablet)
- TGA Product Information warnings and contraindications to complete the safety review

## Other Predicted Indications (Brief Notes)

| Rank | Predicted Indication | Score | Evidence Level | Decision | Note |
|---|---|---|---|---|---|

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-17 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: trimethoprim prescribing information, SQUARE PHARMACEUTICALS PLC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e53ccf1b-315f-4454-824e-f69769908597) |
| 2026-11-24 | Corrected: the only single-ingredient product is distinguished from combination products | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 8 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

