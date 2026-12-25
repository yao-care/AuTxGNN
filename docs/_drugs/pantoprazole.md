---
layout: default
title: Pantoprazole
parent: Model Prediction Only (L5)
nav_order: 546
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "Pantoprazole"
predicted_indications: ["duodenal obstruction"]
description: "Pantoprazole: predicted new indication Duodenal obstruction (evidence level L5). In Australia: 16 PBS items (16 currently listed)"
---

# Pantoprazole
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

## Pantoprazole: Duodenal obstruction
{: .text-alpha }

## One-Sentence Summary

Pantoprazole is a proton pump inhibitor originally used for peptic ulcer disease, gastro-oesophageal reflux disease, oesophagitis and Zollinger-Ellison syndrome.
The TxGNN model predicts it may be effective for **duodenal obstruction**.
The data compiled for this report include **1 clinical trial** (a completed Phase 3 RCT) and **19 publications** for this indication.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Duodenal obstruction |
| TxGNN Prediction Score | 0.9921 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (16 of 16 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 16 (valid: 16) |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for pantoprazole: "Pantoprazole is a PPI that suppresses the final step in gastric acid production by covalently binding to the (H +, K + )-ATPase enzyme system at the secretory surface of the gastric parietal cell. This effect leads to inhibition of both basal and stimulated gastric acid secretion irrespective of the stimulus." ([DailyMed: Protonix I.V. (pantoprazole sodium) prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3cde88e6-28f2-4cbe-8c3f-770b05cc0e1b), label version 2026-11-06; accessed 2026-11-19.) From the literature, pantoprazole irreversibly inhibits the gastric H+/K+ ATPase (proton pump) in parietal cells. This suppresses gastric acid secretion and allows ulcers to heal.

The model's other predictions fall into three groups:
- **Established acid-related uses:** duodenal ulcer (rank 6) and gastric ulcer (rank 8) are on-label and supported by Phase 3 evidence (both L1, Proceed with Guardrails).
- **Plausible adjunct or indirect uses:** peptic ulcer perforation, gastrojejunal ulcer and duodenogastric reflux have limited or indirect evidence (L3–L4, Research Question).
- **Unsupported predictions:** duodenal obstruction, acne, smouldering systemic mastocytosis and lymphoadenopathic mastocytosis with eosinophilia have no credible mechanistic link or evidence (L5, Hold). The high scores for acne and duodenal obstruction appear to be model artefacts.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT02084420](https://clinicaltrials.gov/study/NCT02084420) | Phase 3 | Completed | 323 | Multicentre, randomised, double-blind trial of ilaprazole vs pantoprazole triple therapy for 7 days in H. pylori-positive gastric and/or duodenal ulcer patients |

For the related indications of duodenal and gastric ulcer, further trials are listed in the model output. They include NCT00374101 (Phase 3, n=450, high vs standard dose PPI in bleeding peptic ulcer) and NCT00843063 (Phase 4, n=161, famotidine vs pantoprazole for preventing recurrent aspirin-induced ulcer).

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38384180](https://pubmed.ncbi.nlm.nih.gov/38384180/) | 2024 | RCT | Gut and Liver | Tegoprazan (a potassium-competitive acid blocker) in endoscopic resection-induced artificial ulcers; pantoprazole is not the study drug |
| [38345252](https://pubmed.ncbi.nlm.nih.gov/38345252/) | 2024 | Systematic review / network meta-analysis | Am J Gastroenterol | P-CAB vs PPI for grade C/D oesophagitis |
| [19938880](https://pubmed.ncbi.nlm.nih.gov/19938880/) | 2009 | Review | Clin Drug Investig | Pantoprazole binds irreversibly to the proton pump; short-term efficacy in reflux disease; no drug interactions identified in numerous studies |
| [21534455](https://pubmed.ncbi.nlm.nih.gov/21534455/) | 2011 | Review | Med Arh | PPIs in the management of GERD |
| [10638560](https://pubmed.ncbi.nlm.nih.gov/10638560/) | 2000 | Clinical trial | Am J Gastroenterol | Pantoprazole vs ranitidine in duodenal ulcer (Brazilian multicentre study) |
| [15244210](https://pubmed.ncbi.nlm.nih.gov/15244210/) | 2003 | Clinical trial | Hepatogastroenterology | Lansoprazole vs pantoprazole in active duodenal ulcer and H. pylori eradication |
| [15989651](https://pubmed.ncbi.nlm.nih.gov/15989651/) | 1997 | Review | Expert Opin Investig Drugs | Pantoprazole gives faster pain relief and ulcer healing than H2 antagonists |
| [38652367](https://pubmed.ncbi.nlm.nih.gov/38652367/) | 2024 | Preclinical (rat) | Inflammopharmacology | Pantoprazole plus mesenchymal stem cells in experimental gastric ulcer |

<!-- review:begin au-lt-20261225-pantoprazole-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Pantoprazole as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01776424](https://clinicaltrials.gov/study/NCT01776424) | Rivaroxaban for the Prevention of Major Cardiovascular Events in Coronary or Peripheral Artery Disease | Phase 3 | Completed | 27395 | Bruce · Gosford · New Lambton Heights and 13 more site(s) | 2013-02-28 – 2021-06-15 |
| [NCT03374800](https://clinicaltrials.gov/study/NCT03374800) | Re-EValuating the Inhibition of Stress Erosions (REVISE) Trial | Phase 3 | Completed | 4800 | Bankstown-Lidcombe Hospital · Blacktown Hospital · Sutherland Hospital and 16 more site(s) | 2018-07-09 – 2024-01-31 |
| [NCT00312806](https://clinicaltrials.gov/study/NCT00312806) | Effect of Pantoprazole on the Symptoms of Acid Reflux Disease in Adult Patients (BY1023/M3-341) | Phase 3 | Completed | 2000 | Altana Pharma/Nycomed | 2006-05 – 2007-07 |
| [NCT00336219](https://clinicaltrials.gov/study/NCT00336219) | Symptom Assessment in Adult Patients With Erosive GERD (Gastroesophageal Reflux Disease) or enGERD (Endoscopic-negative GERD) After Treatment With Pan… | Phase 3 | Completed | 628 | Altana Pharma/Nycomed | 2006-08 – 2007-04 |
| [NCT02290327](https://clinicaltrials.gov/study/NCT02290327) | Re-Evaluating the Inhibition of Stress Erosions: Gastrointestinal Bleeding Prophylaxis In ICU | Phase 3 | Completed | 91 | Royal Adelaide | 2015-05 |
| [NCT00259012](https://clinicaltrials.gov/study/NCT00259012) | Study Evaluating Pantoprazole Sodium Enteric-Coated Spheroid Suspension In Infants With Presumed GERD | Phase 3 | Completed | 67 | Brisbane | 2005-11 – 2008-03 |
| [NCT00362609](https://clinicaltrials.gov/study/NCT00362609) | Study Evaluating Pantoprazole in Neonates and Preterm Infants With GERD | Phase 3 | Completed | 59 | Brisbane | 2006-07 – 2007-12 |
| [NCT00868296](https://clinicaltrials.gov/study/NCT00868296) | Open Label Safety Study of Enteric-Coated Spheroid Suspension in Infants Aged Less Than 12 Months With Presumed Gastroesophageal Reflux Disease (GERD) | Phase 3 | Completed | 58 | Brisbane | 2006-03 – 2008-03 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 8 record(s) found; 8 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-pantoprazole-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8007K | Somac | Pantoprazole | Tablet (enteric coated) 40 mg (as sodium sesquihydrate) | Valid |
| 8008L | Somac | Pantoprazole | Tablet (enteric coated) 40 mg (as sodium sesquihydrate) | Valid |
| 8399C | Somac | Pantoprazole | Tablet (enteric coated) 20 mg (as sodium sesquihydrate) | Valid |
| 9423Y | Somac | Pantoprazole | Sachet containing granules 40 mg (as sodium sesquihydrate) | Valid |
| 9424B | Somac | Pantoprazole | Sachet containing granules 40 mg (as sodium sesquihydrate) | Valid |
| 11678P | Somac | Pantoprazole | Sachet containing granules 40 mg (as sodium sesquihydrate) | Valid |
| 11681T | Somac | Pantoprazole | Tablet (enteric coated) 40 mg (as sodium sesquihydrate) | Valid |
| 12277E | Somac | Pantoprazole | Tablet (enteric coated) 40 mg (as sodium sesquihydrate) | Valid |
| 12282K | Somac | Pantoprazole | Sachet containing granules 40 mg (as sodium sesquihydrate) | Valid |
| 14330F | Somac | Pantoprazole | Tablet (enteric coated) 40 mg (as sodium sesquihydrate) | Valid |
| 14362X | Somac | Pantoprazole | Tablet (enteric coated) 40 mg (as sodium sesquihydrate) | Valid |
| 14394N | Somac | Pantoprazole | Tablet (enteric coated) 40 mg (as sodium sesquihydrate) | Valid |
| 14395P | Somac | Pantoprazole | Sachet containing granules 40 mg (as sodium sesquihydrate) | Valid |
| 14466J | Somac | Pantoprazole | Sachet containing granules 40 mg (as sodium sesquihydrate) | Valid |
| 14500E | Somac | Pantoprazole | Sachet containing granules 40 mg (as sodium sesquihydrate) | Valid |
| 14501F | Somac | Pantoprazole | Tablet (enteric coated) 20 mg (as sodium sesquihydrate) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-pantoprazole-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Pantoprazole the data hold 16 PBS item(s): 16 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Sachet containing granules 40 mg (as sodium sesquihydrate) | 7 |
| Form and strength | Tablet (enteric coated) 40 mg (as sodium sesquihydrate) | 7 |
| Form and strength | Tablet (enteric coated) 20 mg (as sodium sesquihydrate) | 2 |
| Brand listed on the PBS | Somac | 16 |
| Ingredient(s) | Pantoprazole | 16 |

Source: PBS Schedule items as held in the data used for this report; counted over 16 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-pantoprazole-1 -->

## Safety Considerations

- **Contraindications recorded in the knowledge graph (not label text):** osteoporosis, postmenopausal osteoporosis, bone fracture and pernicious anaemia. These are consistent with concerns about long-term PPI use affecting bone health and vitamin B12 absorption.
- **Drug interactions:** 100 interactions were identified. Examples include:
  - **Major:** acalabrutinib, atazanavir.
  - **Moderate:** alpelisib, amphotericin B, amikacin, amphetamine, apalutamide, armodafinil, atorvastatin, bosutinib, bumetanide, fenofibrate, hydrochlorothiazide.
  - **Minor:** acetylsalicylic acid, axitinib, bortezomib, brivaracetam, cyanocobalamin.

Please refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Active peptic ulcer disease is an established acid-related use of pantoprazole. It is supported by a completed Phase 3 RCT and by Phase 3 evidence in duodenal and gastric ulcer, so efficacy is not in doubt. The "guardrails" reflect missing Australian label and safety data, not uncertainty about benefit. The unsupported predictions (acne, mastocytosis, duodenal obstruction) should not be pursued.

**To proceed, the following is needed:**
- Review of the TGA Product Information for Somac, including approved indications, warnings and contraindications, which are not in the compiled data
- Detailed mechanism of action data from DrugBank
- Confirmation that the approved indications and the sachet granule formulation suit the intended ulcer use
- A review of the major interactions (acalabrutinib, atazanavir) and of long-term risks (bone health, vitamin B12 status)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Protonix I.V. (pantoprazole sodium) prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3cde88e6-28f2-4cbe-8c3f-770b05cc0e1b) |
| 2026-12-25 | PBS listing facts for Australia (counted over 16 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 8 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

