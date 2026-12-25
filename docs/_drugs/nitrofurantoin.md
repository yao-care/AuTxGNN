---
layout: default
title: Nitrofurantoin
parent: Model Prediction Only (L5)
nav_order: 506
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Nitrofurantoin: predicted new indication Rheumatoid arthritis (evidence level L5). Approved use: Not stated in the data compiled for this report (nitrofurantoin is an…"
monitor_inn: "Nitrofurantoin"
predicted_indications: ["rheumatoid arthritis", "autosomal dominant familial hematuria-retinal arteriolar tortuosity-contractures syndrome", "brain small vessel disease 1 with or without ocular anomalies", "diabetic nephropathy", "brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "sclerosing cholangitis", "methemoglobinemia, alpha type", "gout", "methemoglobinemia"]
---

# Nitrofurantoin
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

## Nitrofurantoin: From Urinary Tract Infection (Presumed) to Rheumatoid Arthritis
{: .text-alpha }

## One-Sentence Summary

Nitrofurantoin is an oral antibacterial; the registered indication text was not available in the data compiled for this report, but its established clinical use is for urinary tract infection (UTI).
The TxGNN model predicts it may be effective for **rheumatoid arthritis**, but there are **no registered clinical trials** and the **9 publications** retrieved mostly describe adverse events, not therapeutic benefit.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report (nitrofurantoin is an antibacterial generally used for UTI) |
| Predicted New Indication | Rheumatoid arthritis |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for nitrofurantoin: "Nitrofurantoin is an antibacterial drug. […] Nitrofurantoin is reduced by a wide range of enzymes including bacterial flavoproteins to reactive intermediates which are damaging to macromolecules such as DNA and proteins." ([DailyMed: nitrofurantoin prescribing information, Somerset Therapeutics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dd99ba40-edff-47c3-9ee4-7e5b7774e5b5), label version 2026-01-22; accessed 2026-11-19.) Based on general pharmacology, nitrofurantoin is a nitrofuran antibacterial whose metabolites damage bacterial DNA and ribosomal proteins. It has no known anti-inflammatory or immunomodulatory action relevant to rheumatoid arthritis (RA).

The prediction is therefore not mechanistically supported. The high TxGNN score (0.9989) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence of benefit. The retrieved literature concerns drug-induced pulmonary fibrosis, a methotrexate-nitrofurantoin interaction causing irreversible lung fibrosis in an RA patient, RA-associated interstitial lung disease, and antibiotic exposure as a possible trigger of RA flares. The safety signal points in the opposite direction to a therapeutic effect.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [15195196](https://pubmed.ncbi.nlm.nih.gov/15195196/) | 2004 | Review | Saudi Med J | Drug-induced pulmonary fibrosis; nitrofurantoin is a recognised cause, and RA is a predisposing disease |
| [25362778](https://pubmed.ncbi.nlm.nih.gov/25362778/) | 2014 | Review | Rev Prat | Drug-induced interstitial lung disease; nitrofurantoin listed among implicated antibiotics |
| [31222078](https://pubmed.ncbi.nlm.nih.gov/31222078/) | 2019 | Self-controlled case series | Sci Rep | Association between antibiotic use and RA flares in a UK primary care cohort (n = 31,992) |
| [35145797](https://pubmed.ncbi.nlm.nih.gov/35145797/) | 2022 | Case report | Cureus | Methotrexate and nitrofurantoin interaction causing irreversible pulmonary fibrosis in a 94-year-old woman with RA |
| [3335140](https://pubmed.ncbi.nlm.nih.gov/3335140/) | 1988 | Cohort | Chest | Poor prognosis in RA patients hospitalised for interstitial lung fibrosis (not specific to nitrofurantoin) |
| [41635325](https://pubmed.ncbi.nlm.nih.gov/41635325/) | 2026 | Case report | Cureus | Autoimmune hepatitis versus drug-induced liver injury; nitrofurantoin named as a cause to rule out |
| [8104358](https://pubmed.ncbi.nlm.nih.gov/8104358/) | 1993 | Case report | Rev Pneumol Clin | Gold salt-induced pneumonitis in an RA-treated patient (nitrofurantoin not the focus) |
| [11937933](https://pubmed.ncbi.nlm.nih.gov/11937933/) | 2002 | Case report | Ann Dermatol Venereol | Phenylbutazone-induced sialadenitis; nitrofurantoin mentioned as a rare cause |
| [899886](https://pubmed.ncbi.nlm.nih.gov/899886/) | 1977 | Screening/treatment study | Acta Med Scand | Short-term nitrofurantoin for bacteriuria in middle-aged women; not related to RA |

None of these publications reports a therapeutic benefit of nitrofurantoin in RA.

<!-- review:begin au-lt-20261225-nitrofurantoin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Nitrofurantoin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT04187144](https://clinicaltrials.gov/study/NCT04187144) | Comparative Study to Evaluate Efficacy and Safety of Gepotidacin to Nitrofurantoin in Treatment of Uncomplicated Urinary Tract Infection (UTI) | Phase 3 | Completed | 1606 | GSK Investigational Site | 2020-04-23 – 2022-12-01 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-nitrofurantoin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1692C | Nitrofurantoin BNM | Nitrofurantoin | Capsule 50 mg | Valid |
| 1693D | Nitrofurantoin BNM | Nitrofurantoin | Capsule 100 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-nitrofurantoin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Nitrofurantoin the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 50 mg | 1 |
| Form and strength | Capsule 100 mg | 1 |
| Brand listed on the PBS | Nitrofurantoin BNM | 2 |
| Ingredient(s) | Nitrofurantoin | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-nitrofurantoin-1 -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph (not label text):** diabetes mellitus, diabetic ketoacidosis, anuria, impaired renal function, peripheral neuropathy and other peripheral nervous system disease, interstitial lung disease, pulmonary fibrosis, G6PD deficiency, drug-induced liver injury, hepatitis, obstructive jaundice, biliary tract disease, vitamin B12 and other B-vitamin deficiency, optic neuritis, *Clostridium difficile* colitis, cystinuria, galactosemia and glycogen storage disease.
- **Literature-based safety signals:** pulmonary fibrosis (including a severe interaction with methotrexate, a drug commonly used in RA), hepatotoxicity including autoimmune-like hepatitis, and haemolysis or methaemoglobinaemia, particularly in G6PD deficiency.
- **Drug interactions:** 100 interactions were identified. The main moderate ones include metronidazole, balsalazide, picosulfuric acid, naltrexone, rosuvastatin and simvastatin. Anticholinergics (for example atropine, hyoscyamine, glycopyrronium) and magnesium-containing antacids are listed as minor.

Please also refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score, with no clinical trials, no plausible mechanism, and literature that points to harm (pulmonary, hepatic and haematological toxicity, and a dangerous interaction with methotrexate) rather than benefit in RA.

**To proceed, the following is needed:**
- Mechanism of action data and any biological rationale for an anti-inflammatory or immunomodulatory effect in RA
- The approved indication text and the Product Information (warnings and contraindications) for the ARTG entry
- Preclinical or early clinical evidence of benefit in RA
- A safety assessment covering concurrent methotrexate use, lung and liver risk, and renal function in the RA population

Other predicted indications (for example autosomal dominant familial hematuria-retinal arteriolar tortuosity-contractures syndrome, brain small vessel disease, diabetic nephropathy, sclerosing cholangitis, methaemoglobinaemia and gout) are likewise supported by prediction only, or by adverse-effect literature, and are also on Hold.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: nitrofurantoin prescribing information, Somerset Therapeutics, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dd99ba40-edff-47c3-9ee4-7e5b7774e5b5) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

