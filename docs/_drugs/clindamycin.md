---
layout: default
title: Clindamycin
parent: Model Prediction Only (L5)
nav_order: 170
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
description: "Clindamycin: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). Approved use: Acne, streptococcal and staphylococcal infections…"
monitor_inn: "Clindamycin"
predicted_indications: ["punctate epithelial keratoconjunctivitis", "exposure keratitis", "non-human animal disease", "neurotrophic keratopathy", "epidemic keratoconjunctivitis", "postmenopausal atrophic vaginitis"]
---

# Clindamycin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Clindamycin: From Bacterial Infections to Punctate Epithelial Keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Clindamycin is a lincosamide antibiotic, originally used for acne, streptococcal and staphylococcal infections, anaerobic infections, bacterial vaginosis and aspiration pneumonia.
The TxGNN model predicts it may be effective for **punctate epithelial keratoconjunctivitis**, but there are currently **no clinical trials** and **no publications** supporting this prediction. It rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Acne, streptococcal and staphylococcal infections, anaerobic bacterial infections, bacterial vaginosis, aspiration pneumonia (the Australian ARTG entry has no approved indication text recorded) |
| Predicted New Indication | Punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for clindamycin: "Clindamycin inhibits bacterial protein synthesis by binding to the 23S RNA of the 50S subunit of the ribosome. Clindamycin is bacteriostatic." ([DailyMed: Cleocin Hydrochloride (clindamycin hydrochloride) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=df9a2a41-b132-4f43-8940-b2d773b1369a), label version 2026-09-16; accessed 2026-11-19.) Based on known information, clindamycin is a lincosamide antibiotic that inhibits bacterial protein synthesis. Its efficacy in Gram-positive and anaerobic bacterial infections is established.

The mechanistic fit with punctate epithelial keratoconjunctivitis is weak. This condition is usually viral or toxic/inflammatory, so any benefit would be limited to a bacterial component. The high score likely reflects network associations with the drug's existing infection and inflammation-related indications rather than a direct biological rationale. Topical ophthalmic clindamycin is also not an established standard.

Other lower-ranked predictions were reviewed. They were mostly eye conditions and none had trial support:

| Rank | Predicted Indication | Score | Evidence Level | Comment |
|---|---|---|---|---|
| 2 | Exposure keratitis | 0.9980 | L5 | Plausible only for secondary Gram-positive bacterial infection. The retrieved papers cover microbial keratitis in general, not this condition or clindamycin. |
| 3 | Non-human animal disease | 0.9969 | L5 | Non-specific category. The papers concern *C. difficile* epidemiology in animals, and clindamycin is a risk factor for that infection. |
| 4 | Neurotrophic keratopathy | 0.9949 | L5 | Caused by impaired corneal nerve supply. Antibiotic mechanism not relevant. |
| 5 | Epidemic keratoconjunctivitis | 0.9949 | L5 | Adenoviral. Clindamycin has no antiviral activity. Retrieved papers concern bovine disease. |
| 6 | Postmenopausal atrophic vaginitis | 0.9903 | L5 | Driven by oestrogen deficiency, not infection. |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for punctate epithelial keratoconjunctivitis.

For the second-ranked prediction (exposure keratitis), the retrieved literature is indirect and none of it studies clindamycin:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [24244625](https://pubmed.ncbi.nlm.nih.gov/24244625/) | 2013 | Retrospective review | PLoS One | Characteristics, antibiotic susceptibility and outcomes of *S. aureus* keratitis, comparing MRSA and MSSA |
| [22880135](https://pubmed.ncbi.nlm.nih.gov/22880135/) | 2012 | Retrospective cohort | PLoS One | Prevalence, clinical features and antibiotic susceptibility of MRSA vs MSSA ocular infections |
| [11581057](https://pubmed.ncbi.nlm.nih.gov/11581057/) | 2001 | Case report | Ophthalmology | Contact lens-related *Bacillus cereus* keratitis linked to a contaminated lens case |

<!-- review:begin au-lt-20261225-clindamycin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Clindamycin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT05137119](https://clinicaltrials.gov/study/NCT05137119) | Staphylococcus Aureus Network Adaptive Platform Trial | Phase 4 | Recruiting | 8000 | Canberra Hospital · Blacktown Hospital · Royal Prince Alfred Hospital and 47 more site(s) | 2022-02-16 – 2030-12-31 |
| [NCT07997639](https://clinicaltrials.gov/study/NCT07997639) | An Adaptive Platform Trial of Treatments for Invasive Streptococcal Infections | Phase 4 | Not Yet Recruiting | 3150 | John Hunter Hospital · Sydney Children's Hospital · Westmead Hospital and 20 more site(s) | 2027-04 – 2031-12-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-clindamycin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 3138E | APO-Clindamycin | Clindamycin | Capsule 150 mg (as hydrochloride) | Valid |
| 5057E | APO-Clindamycin | Clindamycin | Capsule 150 mg (as hydrochloride) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

Only an oral formulation is registered. No ophthalmic formulation is listed.

<!-- review:begin au-lf-20261225-clindamycin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Clindamycin the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 150 mg (as hydrochloride) | 2 |
| Brand listed on the PBS | APO-Clindamycin | 2 |
| Ingredient(s) | Clindamycin | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-clindamycin-1 -->

## Safety Considerations

- **Contraindication-related conditions (from the knowledge graph, not label text)**: liver failure, Crohn's disease, ulcerative colitis and other inflammatory bowel disease, *Clostridium difficile* colitis, diarrhoeal disease, perinatal necrotising enterocolitis, atopic and exfoliative dermatitis, sunburn, and vulvovaginal candidiasis.
- **Drug Interactions**: 100 interactions were identified. Those rated Moderate include balsalazide, clarithromycin, picosulfuric acid, attapulgite and kaolin. Others in the list, such as amphotericin B, aspirin, amoxicillin, doxycycline, vancomycin, metformin, morphine and proton pump inhibitors, have an unrated severity.

Please also refer to the TGA-approved Product Information (PI) for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported by model output only, with no trials or literature, and the mechanism fits poorly with a largely viral or inflammatory eye condition. None of the other nine predicted indications has stronger support.

**To proceed, the following is needed:**
- Detailed mechanism of action data
- Evidence that a bacterial component contributes to punctate epithelial keratoconjunctivitis, followed by preclinical or clinical studies
- Assessment of a suitable ophthalmic route and formulation, since only an oral capsule is registered in Australia
- Full safety review from the TGA Product Information, including gastrointestinal risk (*C. difficile*)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Cleocin Hydrochloride (clindamycin hydrochloride) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=df9a2a41-b132-4f43-8940-b2d773b1369a) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

