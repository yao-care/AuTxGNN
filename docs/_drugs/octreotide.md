---
layout: default
title: Octreotide
parent: Model Prediction Only (L5)
nav_order: 518
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Octreotide: predicted new indication Vulvar inverted follicular keratosis (evidence level L5). Approved use: Acromegaly, hyperpituitarism, carcinoid syndrome"
monitor_inn: "Octreotide"
predicted_indications: ["vulvar inverted follicular keratosis", "seborrheic keratosis"]
---

# Octreotide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Octreotide: From Acromegaly to Vulvar Inverted Follicular Keratosis
{: .text-alpha }

## One-Sentence Summary

Octreotide is a somatostatin analogue originally used to treat acromegaly, hyperpituitarism and carcinoid syndrome.
The TxGNN model predicts it may be effective for **vulvar inverted follicular keratosis**, but **no clinical trials and no publications** currently support this prediction. It is a model-only signal.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Acromegaly, hyperpituitarism, carcinoid syndrome (the ARTG entry has no approved indication text recorded, so these come from the knowledge graph) |
| Predicted New Indication | Vulvar inverted follicular keratosis |
| TxGNN Prediction Score | 0.9958 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (at least 20 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | at least 20 |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for octreotide: "Sandostatin Injection exerts pharmacologic actions similar to the natural hormone, somatostatin. It is an even more potent inhibitor of GH, glucagon, and insulin than somatostatin. […] By virtue of these pharmacological actions, octreotide has been used to treat the symptoms associated with metastatic carcinoid tumors (flushing and diarrhea), and VIP secreting adenomas (watery diarrhea)." ([DailyMed: Sandostatin (octreotide acetate) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4e2c9856-1836-49f0-9472-4dbeeb408f39), label version 2026-07-22; accessed 2026-11-19.) Octreotide is a somatostatin analogue, and its efficacy in acromegaly and carcinoid syndrome is established. However, nothing in the data compiled for this report links it mechanistically to the predicted new indication.

Vulvar inverted follicular keratosis is a benign skin lesion. No somatostatin-pathway involvement has been identified, and no clinical trials or literature support a role for somatostatin receptor agonism here. The high score (0.9958) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

**Other predictions reviewed.** The other top-10 predictions are also weakly supported:

| Rank | Predicted Indication | Score | Evidence Level | Comment |
|---|---|---|---|---|
| 2 | Seborrheic keratosis | 0.9955 | L5 | No evidence; benign epidermal lesion |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for the top-ranked prediction (vulvar inverted follicular keratosis).

For reference, the literature retrieved for lower-ranked predictions is not supportive:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17984930](https://pubmed.ncbi.nlm.nih.gov/17984930/) | 2007 | Case report | Neuro Endocrinol Lett | ACTH response to octreotide in a probable corticotropic adenoma in a patient with Addison's disease. This reflects pituitary receptor biology, not a treatment effect on adrenal failure (Addison disease prediction) |
| [1973178](https://pubmed.ncbi.nlm.nih.gov/1973178/) | 1990 | Physiological/clinical study | J Endocrinol Invest | Somatostatin and octreotide did not acutely affect hypothalamic-pituitary-adrenal function in patients with corticotropin hypersecretion (negative finding) |
| [7627336](https://pubmed.ncbi.nlm.nih.gov/7627336/) | 1995 | Diagnostic imaging study | Eur J Endocrinol | 99mTc-DMSA imaging in pituitary adenomas; not a treatment study |
| [11194482](https://pubmed.ncbi.nlm.nih.gov/11194482/) | 2000 | Case series | Recenti Prog Med | Pituitary pathology in elderly patients; does not evaluate octreotide (adrenocortical insufficiency prediction) |

<!-- review:begin au-lt-20261225-octreotide-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Octreotide as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00412061](https://clinicaltrials.gov/study/NCT00412061) | Everolimus and Octreotide in Patients With Advanced Carcinoid Tumor | Phase 3 | Completed | 429 | Novartis Investigative Site | 2006-12 – 2013-06 |
| [NCT05050942](https://clinicaltrials.gov/study/NCT05050942) | A Trial to Assess Efficacy and Safety of Octreotide Subcutaneous Depot in Patients With GEP-NET | Phase 3 | Active Not Recruiting | 332 | GenesisCare - North Shore · Fiona Stanley Hospital | 2021-10-22 – 2029-02 |
| [NCT03252353](https://clinicaltrials.gov/study/NCT03252353) | Efficacy and Safety of Octreotide Capsules (MYCAPSSA) in Acromegaly | Phase 3 | Unknown | 56 | St Vincent's Private Hospital-NSW · Royal North Shore Public Hospital · St Vincent's Hospital-VIC and 3 more site(s) | 2017-09-01 – 2022-05 |
| [NCT00363051](https://clinicaltrials.gov/study/NCT00363051) | Safety/Efficacy of Everolimus in Adults With Advanced Pancreatic Neuroendocrine Cancer Not Responsive to Chemotherapy | Phase 2 | Completed | 160 | Novartis Investigative Site | 2006-06 – 2012-04 |
| [NCT03798912](https://clinicaltrials.gov/study/NCT03798912) | A First-in-Human Study of the RaniPill, an Oral Drug Delivery Platform | Phase 1 | Completed | 62 | Nucleus Network | 2019-07-09 – 2020-02-17 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-octreotide-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10533J | Sandostatin LAR | Octreotide | Injection (modified release) 20 mg (as acetate), vial and diluent syringe | Valid |
| 10543X | Sandostatin LAR | Octreotide | Injection (modified release) 10 mg (as acetate), vial and diluent syringe | Valid |
| 10549F | Sandostatin LAR | Octreotide | Injection (modified release) 20 mg (as acetate), vial and diluent syringe | Valid |
| 10550G | Sandostatin LAR | Octreotide | Injection (modified release) 30 mg (as acetate), vial and diluent syringe | Valid |
| 10558Q | Sandostatin LAR | Octreotide | Injection (modified release) 30 mg (as acetate), vial and diluent syringe | Valid |
| 10566D | Sandostatin LAR | Octreotide | Injection (modified release) 10 mg (as acetate), vial and diluent syringe | Valid |
| 11501H | Sandostatin LAR | Octreotide | Injection (modified release) 10 mg (as acetate), vial and diluent syringe | Valid |
| 11512X | Sandostatin LAR | Octreotide | Injection (modified release) 30 mg (as acetate), vial and diluent syringe | Valid |
| 11537F | Sandostatin LAR | Octreotide | Injection (modified release) 20 mg (as acetate), vial and diluent syringe | Valid |
| 11893Y | Sandostatin LAR | Octreotide | Injection (modified release) 30 mg (as acetate), vial and diluent syringe | Valid |
| 11894B | Sandostatin LAR | Octreotide | Injection (modified release) 30 mg (as acetate), vial and diluent syringe | Valid |
| 11896D | Sandostatin LAR | Octreotide | Injection (modified release) 30 mg (as acetate), vial and diluent syringe | Valid |
| 15609M | Sandostatin LAR | Octreotide | Injection (modified release) 10 mg (as acetate), vial and diluent syringe | Valid |
| 15610N | Sandostatin 0.1 | Octreotide | Injection 100 micrograms (as acetate) in 1 mL | Valid |
| 15627L | Sandostatin LAR | Octreotide | Injection (modified release) 10 mg (as acetate), vial and diluent syringe | Valid |
| 15628M | Sandostatin 0.05 | Octreotide | Injection 50 micrograms (as acetate) in 1 mL | Valid |
| 15629N | Sandostatin LAR | Octreotide | Injection (modified release) 10 mg (as acetate), vial and diluent syringe | Valid |
| 15638C | Sandostatin 0.1 | Octreotide | Injection 100 micrograms (as acetate) in 1 mL | Valid |
| 15639D | Sandostatin LAR | Octreotide | Injection (modified release) 30 mg (as acetate), vial and diluent syringe | Valid |
| 15647M | Sandostatin LAR | Octreotide | Injection (modified release) 30 mg (as acetate), vial and diluent syringe | Valid |

The table shows 20 of 33 PBS items for this ingredient in these data (items on the current PBS Schedule first).

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-octreotide-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Octreotide the data hold 20 PBS item(s): 20 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Injection (modified release) 30 mg (as acetate), vial and diluent syringe | 8 |
| Form and strength | Injection (modified release) 10 mg (as acetate), vial and diluent syringe | 6 |
| Form and strength | Injection (modified release) 20 mg (as acetate), vial and diluent syringe | 3 |
| Form and strength | Injection 100 micrograms (as acetate) in 1 mL | 2 |
| Form and strength | Injection 50 micrograms (as acetate) in 1 mL | 1 |
| Brand listed on the PBS | Sandostatin LAR | 17 |
| Brand listed on the PBS | Sandostatin 0.1 | 2 |
| Brand listed on the PBS | Sandostatin 0.05 | 1 |
| Ingredient(s) | Octreotide | 20 |

Source: PBS Schedule items as held in the data used for this report; counted over 20 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-octreotide-1 -->

## Safety Considerations

No label-based warnings or contraindications were available. Please refer to the TGA-approved Product Information (PI) for safety information.

**Contraindication-related conditions from the knowledge graph (not label text):**
hyperglycaemia, diabetes mellitus, diabetic ketoacidosis, hypoglycaemia, hypothyroidism (including myxedema and congenital hypothyroidism), liver disease and cirrhosis, gallbladder disease (cholelithiasis, cholecystolithiasis, choledocholithiasis), ileus, intestinal obstruction, sudden cardiac arrest, heart conduction disease, kidney failure, uremia and vitamin B12 deficiency.

**Drug Interactions:**
The interaction query returned 100 interactions. The 20 listed are all rated Moderate, and the main group is glucose-lowering agents, where glycaemic control may be affected:
- Insulins (aspart, degludec, detemir, glargine, glulisine, human isophane, human regular, human inhaled)
- GLP-1 receptor agonists (albiglutide, dulaglutide, semaglutide)
- DPP-4 inhibitors (alogliptin, linagliptin)
- SGLT2 inhibitors (canagliflozin, dapagliflozin, empagliflozin)
- Sulfonylureas (chlorpropamide, glimepiride)
- Others (acarbose, metformin)

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction is supported only by a score from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence. There are no registered trials, no relevant publications and no plausible mechanistic link, so the evidence level is L5. The same holds for the other nine predictions.

**To proceed, the following is needed:**
- Mechanism of action data for octreotide (currently unavailable), and a biological rationale connecting somatostatin receptor signalling to the predicted condition
- Evidence of somatostatin receptor expression in the target tissue, plus preclinical or case-level data
- The ARTG approved indication text and the TGA Product Information, to complete the safety screening
- A review of the knowledge-graph contraindications and the diabetes-related interactions against the intended patient population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Sandostatin (octreotide acetate) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4e2c9856-1836-49f0-9472-4dbeeb408f39) |
| 2026-12-25 | PBS listing facts for Australia (counted over 20 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

