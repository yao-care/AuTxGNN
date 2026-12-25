---
layout: default
title: Budesonide
parent: Model Prediction Only (L5)
nav_order: 114
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Budesonide: predicted new indication Atopic eczema (evidence level L5). Approved use: Crohn's disease, inflammatory bowel disease, Crohn's colitis, asthma…"
monitor_inn: "Budesonide"
predicted_indications: ["atopic eczema", "bronchitis", "dermatitis, atopic", "polyp of vocal cord", "polyp of middle ear", "epulis", "fibroepithelial polyp", "uterine polyp", "polyp of frontal sinus", "polyp of external auditory canal"]
---

# Budesonide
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

## Budesonide: From Crohn's Disease and Asthma to Atopic Eczema
{: .text-alpha }

## One-Sentence Summary

Budesonide is a glucocorticoid originally used for Crohn's disease, inflammatory bowel disease, asthma and allergic rhinitis.
The TxGNN model predicts it may be effective for **atopic eczema** (top-ranked prediction), but **no clinical trials** are registered and the available literature is indirect, so the evidence is limited to model prediction and a preclinical formulation study.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Crohn's disease, inflammatory bowel disease, Crohn's colitis, asthma, allergic rhinitis (the approved indication text for the Australian listing is not available) |
| Predicted New Indication | Atopic eczema |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (at least 20 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | at least 20 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for budesonide: "Budesonide is an anti-inflammatory corticosteroid that exhibits potent glucocorticoid activity and weak mineralocorticoid activity. In standard in vitro and animal models, budesonide has approximately a 200-fold higher affinity for the glucocorticoid receptor and a 1000-fold higher topical anti-inflammatory potency than cortisol (rat croton oil ear edema assay)." ([DailyMed: Budesonide Inhalation Suspension (budesonide) prescribing information, Cipla USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c52c5382-1400-44b9-95be-a30e1cf706da), label version 2026-06-10; accessed 2026-11-19.) Based on known information, budesonide is a potent glucocorticoid, and its efficacy in inflammatory conditions of the gut and airways is established. Mechanistically, its anti-inflammatory and immunosuppressive activity (reduced Th2 cytokine signalling and eosinophil suppression) may be applicable to atopic skin inflammation.

Topical corticosteroids are already standard care for eczema, so the biological rationale is plausible. However, the prediction is not specific to budesonide. No budesonide-specific clinical trials are registered for this indication. The only budesonide-specific therapeutic item is a preclinical formulation study of budesonide-loaded nanoparticle hydrogels for atopic dermatitis. Other retrieved literature concerns eosinophilic esophagitis, corticosteroid allergy and contact dermatitis, which are indirect or tangential.

Note that the prediction list also includes "dermatitis, atopic" (a synonymous entry, score 0.9981) and several other conditions, including bronchitis (0.9981, evidence level L2) and various polyp-type conditions (mostly L4-L5, no meaningful evidence). The bronchitis entry has the strongest clinical trial support of the predictions, but it is not the top-ranked prediction.

## Clinical Trial Evidence

Currently no related clinical trials registered for atopic eczema.

For context, the second-ranked prediction (bronchitis) has budesonide-relevant trials, for example [NCT00624754](https://clinicaltrials.gov/study/NCT00624754) and [NCT01560689](https://clinicaltrials.gov/study/NCT01560689) (both Phase 2, completed, n=32, budesonide/formoterol in bronchiolitis obliterans after stem cell transplantation). These do not support the atopic eczema indication.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38275852](https://pubmed.ncbi.nlm.nih.gov/38275852/) | 2024 | Preclinical formulation study | Gels | Budesonide-loaded pH-sensitive nanoparticles in hydrogels developed for local therapy of paediatric atopic dermatitis |
| [31705907](https://pubmed.ncbi.nlm.nih.gov/31705907/) | 2020 | Review | J Allergy Clin Immunol | Emerging therapies for eosinophilic oesophagitis, including topical steroid formulations (indirect) |
| [14616123](https://pubmed.ncbi.nlm.nih.gov/14616123/) | 2003 | Review | Allergy | Corticosteroid allergy in asthma patients; delayed contact allergy is frequent (safety caution) |
| [19571596](https://pubmed.ncbi.nlm.nih.gov/19571596/) | 2009 | Review | Neuroimmunomodulation | Intranasal corticosteroids and adrenal suppression (safety signal) |
| [16428071](https://pubmed.ncbi.nlm.nih.gov/16428071/) | 2006 | Laboratory study | Int Immunopharmacol | Budesonide, but not tacrolimus, affected immune functions of normal human keratinocytes |
| [9496795](https://pubmed.ncbi.nlm.nih.gov/9496795/) | 1998 | Open longitudinal study | Pediatr Dermatol | Knemometry used to assess short-term growth effects of topical budesonide in 14 children with atopic dermatitis |
| [33931866](https://pubmed.ncbi.nlm.nih.gov/33931866/) | 2021 | Patch test study | Contact Dermatitis | Budesonide is a marker for corticosteroid hypersensitivity; budesonide allergy has trended downward over two decades |
| [37927648](https://pubmed.ncbi.nlm.nih.gov/37927648/) | 2023 | Case report | Cureus | Steroid-induced angioedema and urticaria in a patient with atopic dermatitis |

No randomised controlled trial of budesonide in human atopic eczema was identified.

<!-- review:begin au-lt-20261225-budesonide-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Budesonide as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00479739](https://clinicaltrials.gov/study/NCT00479739) | CONCEPT: A 1-Year Comparison Of A Stable Dose Of SERETIDE® Inhaler With An Adjustable Maintenance Dose Of SYMBICORT® Inhaler. SERETIDE® Inhaler is a T… | Phase 4 | Completed | 700 | GSK Investigational Site | 2002-11 – 2004-07 |
| [NCT00496470](https://clinicaltrials.gov/study/NCT00496470) | Evaluation of Efficacy and Safety of Symbicort® as an add-on Treatment to Spiriva® in Patients With Severe COPD. | Phase 4 | Completed | 660 | Research Site | 2007-05 – 2008-06 |
| [NCT00542880](https://clinicaltrials.gov/study/NCT00542880) | Evaluation of Onset of Effect in Patients With Severe Chronic Obstructive Pulmonary Disease (COPD) Treated With Symbicort® Compared to Seretide® | Phase 4 | Completed | 442 | Research Site | 2007-09 – 2008-08 |
| [NCT02224157](https://clinicaltrials.gov/study/NCT02224157) | A Clinical Study to Evaluate Symbicort Turbuhaler Used 'as Needed' in Adults and Adolescents With Asthma | Phase 3 | Completed | 4215 | Research Site | 2014-11-28 – 2017-08-16 |
| [NCT02149199](https://clinicaltrials.gov/study/NCT02149199) | A Clinical Study to Evaluate Symbicort Turbuhaler Used 'as Needed' in Adults and Adolescents With Asthma. | Phase 3 | Completed | 3850 | Research Site | 2014-07-07 – 2017-08-02 |
| [NCT00242775](https://clinicaltrials.gov/study/NCT00242775) | Comparison of the Efficacy/Safety of Symbicort® Turbuhaler®,Seretide™ Diskus™ 50/500 µg & Terbutaline Turbuhaler® 0.4 mg | Phase 3 | Completed | 2100 | Research Site | 2005-05 – 2006-05 |
| [NCT00679380](https://clinicaltrials.gov/study/NCT00679380) | (CB-01-02/02) Randomized Placebo Controlled Trial of Budesonide-multi-matrix System (MMX™) 6 mg and 9 mg in Patients With Ulcerative Colitis | Phase 3 | Completed | 514 | Centre for Digestive Diseases · Royal Adelaide Hospital · Box Hill Hospital, Department of Gastroenterology Clive Ward Centre, and 2 more site(s) | 2008-06 – 2010-04 |
| [NCT02400476](https://clinicaltrials.gov/study/NCT02400476) | An Open-Label Study to Characterize the Incidence and Severity of Diarrhea in Patients With Early-Stage HER2+ Breast Cancer Treated With Neratinib and… | Phase 2 | Completed | 563 | Sydney Adventist Hospital · Ashford Cancer Centre Research · BCRC-WA, Hollywood Private Hospital | 2015-02 – 2021-04-22 |
| [NCT00117182](https://clinicaltrials.gov/study/NCT00117182) | Aridol Challenge as a Tool to Predict Treatment Response to Inhaled Corticosteroids in COPD | Phase 2 | Completed | 140 | Respiratory Clinic · Peninsula Medical Centre · Wesley Medical Centre and 10 more site(s) | 2005-07 – 2006-08 |
| [NCT00627679](https://clinicaltrials.gov/study/NCT00627679) | Safety and Blood Level Study of Unit Dose Budesonide | Phase 1 | Completed | 16 | Q-Pharm Pty Limited | 2005-12 – 2006-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 10 record(s) found; 10 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-budesonide-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2065Q | Pulmicort Respules | Budesonide | Nebuliser suspension 500 micrograms in 2 mL single dose units, 30 | Valid |
| 2066R | Pulmicort Respules | Budesonide | Nebuliser suspension 1 mg in 2 mL single dose units, 30 | Valid |
| 2070Y | Pulmicort Turbuhaler | Budesonide | Powder for oral inhalation in breath actuated device 100 micrograms per dose, 200 doses | Valid |
| 2071B | Pulmicort Turbuhaler | Budesonide | Powder for oral inhalation in breath actuated device 200 micrograms per dose, 200 doses | Valid |
| 2072C | Pulmicort Turbuhaler | Budesonide | Powder for oral inhalation in breath actuated device 400 micrograms per dose, 200 doses | Valid |
| 10015D | Symbicort Rapihaler 100/3 | Budesonide + formoterol | Pressurised inhalation containing budesonide 100 micrograms with formoterol fumarate dihydrate 3 micrograms per dose, 1… | Valid |
| 10018G | Symbicort Rapihaler 200/6 | Budesonide + formoterol | Pressurised inhalation containing budesonide 200 micrograms with formoterol fumarate dihydrate 6 micrograms per dose, 1… | Valid |
| 10034D | Budenofalk | Budesonide | Rectal foam 2 mg per application, 14 applications, aerosol 16.8 g, 2 | Valid |
| 12915R | Entocort | Budesonide | Capsule (modified release) 3 mg | Valid |
| 12982G | Jorveza | Budesonide | Tablet 1 mg (orally disintegrating) | Valid |
| 12987M | Jorveza | Budesonide | Tablet 500 micrograms (orally disintegrating) | Valid |
| 12994X | Jorveza | Budesonide | Tablet 1 mg (orally disintegrating) | Valid |
| 13711P | Jorveza | Budesonide | Tablet 1 mg (orally disintegrating) | Valid |
| 13719C | Jorveza | Budesonide | Tablet 500 micrograms (orally disintegrating) | Valid |
| 14331G | Pulmicort Turbuhaler | Budesonide | Powder for oral inhalation in breath actuated device 100 micrograms per dose, 200 doses | Valid |
| 14438X | Pulmicort Respules | Budesonide | Nebuliser suspension 500 micrograms in 2 mL single dose units, 30 | Valid |
| 14469M | Pulmicort Respules | Budesonide | Nebuliser suspension 1 mg in 2 mL single dose units, 30 | Valid |
| 14470N | Pulmicort Turbuhaler | Budesonide | Powder for oral inhalation in breath actuated device 400 micrograms per dose, 200 doses | Valid |
| 14503H | Pulmicort Turbuhaler | Budesonide | Powder for oral inhalation in breath actuated device 200 micrograms per dose, 200 doses | Valid |
| 14571X | Budenofalk | Budesonide | Capsule (enteric) 3 mg | Valid |

The table shows 20 of 50 PBS items for this ingredient in these data (items on the current PBS Schedule first).

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The listed Australian products are a rectal foam, oral capsules and orally disintegrating tablets, and inhaled forms (including budesonide with formoterol); none is a dermatological or topical skin formulation. A suitable route of administration for atopic eczema would therefore need separate consideration.

<!-- review:begin au-lic-20261117-budesonide-1 -->

> **Review correction (2026-11-17)**: Originally stated: "The only listed Australian product is a rectal foam, which is not a dermatological or topical skin formulation." Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-budesonide-1 -->

<!-- review:begin au-lf-20261225-budesonide-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Budesonide the data hold 20 PBS item(s): 20 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 1 mg (orally disintegrating) | 3 |
| Form and strength | Tablet 500 micrograms (orally disintegrating) | 2 |
| Form and strength | Powder for oral inhalation in breath actuated device 100 micrograms per dose, 200 doses | 2 |
| Form and strength | Nebuliser suspension 500 micrograms in 2 mL single dose units, 30 | 2 |
| Form and strength | Nebuliser suspension 1 mg in 2 mL single dose units, 30 | 2 |
| Form and strength | Powder for oral inhalation in breath actuated device 400 micrograms per dose, 200 doses | 2 |
| Form and strength | 6 further value(s) | 7 |
| Brand listed on the PBS | Pulmicort Turbuhaler | 6 |
| Brand listed on the PBS | Jorveza | 5 |
| Brand listed on the PBS | Pulmicort Respules | 4 |
| Brand listed on the PBS | Budenofalk | 2 |
| Brand listed on the PBS | Entocort | 1 |
| Brand listed on the PBS | Symbicort Rapihaler 100/3 | 1 |
| Brand listed on the PBS | 1 further value(s) | 1 |
| Ingredient(s) | Budesonide | 18 |
| Ingredient(s) | Budesonide + formoterol | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 20 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-budesonide-1 -->

## Safety Considerations

- **Contraindications flagged by the knowledge graph (not label text):** hypertension, epilepsy, liver disease, gallbladder disease, hyperglycaemia, measles, congestive heart failure, herpes simplex virus keratitis, and a range of pituitary and growth hormone deficiency conditions (e.g. hypopituitarism, Kallmann syndrome, Sheehan syndrome), as well as urea cycle disorders (e.g. citrullinemia, hyperargininemia).
- **Drug Interactions:** 100 interactions were identified. Notable ones include **major** interactions with adalimumab and fosamprenavir. Moderate interactions include zidovudine, isotretinoin, ketorolac, nifedipine, ibuprofen, ethinylestradiol, fluvoxamine, aldesleukin, alemtuzumab, fosaprepitant, fosinopril and fostamatinib. Minor interactions include formoterol and salbutamol.
- **Literature-derived cautions in atopic dermatitis:** corticosteroid contact allergy and hypersensitivity, adrenal suppression with corticosteroid use, and potential growth effects in children.

Warnings and contraindications from the TGA-approved Product Information (PI) were not available. Please refer to the PI for authoritative safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high, and the anti-inflammatory rationale is plausible, but there are no clinical trials in atopic eczema, and the only budesonide-specific therapeutic work is preclinical. The Australian products include a rectal foam as well as oral, inhaled and nebulised forms, and the safety data from the PI are missing.

<!-- review:begin au-lic-20261124b-budesonide-2 -->

> **Review correction (2026-11-24)**: Originally stated: "The only Australian product is a rectal foam, and" Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-budesonide-2 -->

**To proceed, the following is needed:**
- Mechanism of action data for budesonide
- TGA Product Information (warnings, contraindications) for the Australian product
- Budesonide-specific clinical studies in atopic eczema, ideally randomised and controlled, with an appropriate topical formulation
- A route and formulation assessment, since the listed products include a rectal foam as well as oral (capsules and orally disintegrating tablets), inhaled and nebulised forms
- Safety assessment for dermal use, covering systemic absorption, adrenal suppression, growth in children and contact sensitisation
- Review of bronchitis (L2) as a possible alternative lead, once the indication is clearly defined (bronchiolitis obliterans, post-viral bronchiolitis, or COPD-related)

<!-- review:begin au-lic-20261124b-budesonide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "since the registered product is a rectal foam" Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-budesonide-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-17 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Budesonide Inhalation Suspension (budesonide) prescribing information, Cipla USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c52c5382-1400-44b9-95be-a30e1cf706da) |
| 2026-11-24 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-24 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 20 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 10 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

