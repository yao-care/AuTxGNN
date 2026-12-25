---
layout: default
title: Dienogest
parent: Model Prediction Only (L5)
nav_order: 215
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Dienogest: predicted new indication amenorrhea (disease) (evidence level L5). Approved use: Not stated in the data compiled for this report (literature describes…"
monitor_inn: "Dienogest"
predicted_indications: ["amenorrhea (disease)", "primary ovarian failure", "breast fibrocystic disease", "isolated growth hormone deficiency", "symptomatic form of fragile X syndrome in female carrier", "blepharophimosis-epicanthus inversus-ptosis", "hypogonadotropic hypogonadism with or without anosmia", "partial trisomy/tetrasomy of the short arm of chromosome 5", "blepharophimosis-epicanthus inversus-ptosis due to 3q23 rearrangement syndrome", "partial trisomy/tetrasomy of the short arm of chromosome 18"]
---

# Dienogest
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

## Dienogest: From Endometriosis (Presumed) to amenorrhea (disease)
{: .text-alpha }

## One-Sentence Summary

Dienogest is an oral progestin that appears in the PBS data compiled for this report as a 2 mg tablet (Visanne). The data compiled for this report did not include approved indication text, and the literature points to endometriosis as its established use. The TxGNN model predicts it may be effective for **amenorrhoea**, but there are **0 registered clinical trials** and only **7 publications**, none of which directly tests dienogest as a treatment for amenorrhoea.

<!-- review:begin au-lic-20261201s-dienogest-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Dienogest is an oral progestin marketed in Australia as a 2 mg tablet (Visanne)." Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201s-dienogest-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the data compiled for this report (literature describes endometriosis as the approved use) |
| Predicted New Indication | Amenorrhoea |
| TxGNN Prediction Score | 0.9971 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of dienogest as: Unknown ([ChEMBL CHEMBL1201864 (dienogest): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201864), CC BY-SA 3.0; accessed 2026-11-19.) Based on the literature, dienogest is a fourth-generation progestin with antiproliferative, anti-ovulatory and endometrial-decidualising activity. It suppresses ovarian oestradiol production.

Amenorrhoea is a commonly reported effect of dienogest therapy in endometriosis. That means the link to this prediction is largely an **effect or bleeding-pattern observation**, not a therapeutic target. Dienogest tends to *cause* amenorrhoea rather than treat it. The existing literature concerns endometriosis, adverse-effect profiling and case reports, so the high model score is not backed by direct clinical evidence. The prediction should be treated as a research question, not a treatment opportunity.

Other predicted indications (primary ovarian failure, hypogonadotropic hypogonadism, isolated growth hormone deficiency, chromosomal disorders and others) have no clinical or literature support. Their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Mechanistically, suppressing the ovarian and gonadotropin axis would be unlikely to help in several of them.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [39090694](https://pubmed.ncbi.nlm.nih.gov/39090694/) | 2024 | Systematic review / Bayesian meta-analysis | BMC Pharmacol Toxicol | Summarises adverse events and their prevalence with dienogest in endometriosis and adenomyosis |
| [29161960](https://pubmed.ncbi.nlm.nih.gov/29161960/) | 2018 | Retrospective cohort (n=514) | Reprod Sci | Long-term (>12 months) dienogest 2 mg daily in ovarian endometrioma: efficacy, safety and recurrence |
| [34405378](https://pubmed.ncbi.nlm.nih.gov/34405378/) | 2022 | Review | Rev Endocr Metab Disord | Endocrine background of hormonal treatments for endometriosis |
| [41329046](https://pubmed.ncbi.nlm.nih.gov/41329046/) | 2026 | Clinical/pharmacodynamic study | Eur J Contracept Reprod Health Care | Further evidence for 2 mg dienogest in endometriosis; amenorrhoea noted as a treatment objective |
| [42438810](https://pubmed.ncbi.nlm.nih.gov/42438810/) | 2026 | Case report | JCEM Case Reports | Primary hyperparathyroidism unmasked after starting dienogest for menorrhagia |
| [34918698](https://pubmed.ncbi.nlm.nih.gov/34918698/) | 2021 | Case report | Medicine | Ovarian granulosa cell tumour in a patient with PCOS (indirect relevance) |
| [40543564](https://pubmed.ncbi.nlm.nih.gov/40543564/) | 2025 | Review / imaging | J Pediatr Adolesc Gynecol | Advanced visualisation of Müllerian anomalies (indirect relevance) |

No publication evaluates dienogest as a treatment for amenorrhoea.

<!-- review:begin au-lt-20261225-dienogest-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Dienogest as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00307801](https://clinicaltrials.gov/study/NCT00307801) | Efficacy and Safety Study for the Treatment of Dysfunctional Uterine Bleeding | Phase 3 | Completed | 231 | Private Practice Dr. Ian Fraser · King Edward Memorial Hospital | 2006-02 – 2008-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-dienogest-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 14667Y | Visanne | Dienogest | Tablet 2 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-dienogest-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Dienogest the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 2 mg | 1 |
| Brand listed on the PBS | Visanne | 1 |
| Ingredient(s) | Dienogest | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-dienogest-1 -->

## Safety Considerations

- **Drug Interactions**: 37 interactions were identified in total. Major-level interactions in the data include sugammadex, griseofulvin, bexarotene, brigatinib, dabrafenib and encorafenib. Moderate-level interactions include linaclotide, metreleptin, prucalopride, miltefosine, adalimumab, anakinra, certolizumab pegol and cladribine, among others. Ethanol is listed as minor.
- **Knowledge-graph contraindication signals** (from a drug-disease network, not label text): hypertension, epilepsy, liver disease, gallbladder disease, kidney disease, porphyria, diabetes mellitus, diabetic ketoacidosis, hypertriglyceridaemia, hypothyroidism, systemic lupus erythematosus, asthma, hypercalcaemia, female breast carcinoma and thrombophlebitis. These need verification against the Product Information.
- **Case-level signal**: one 2026 case report describes primary hyperparathyroidism emerging after dienogest, raising a possible calcium-homeostasis question.

Please refer to the TGA-approved Product Information (PI) for official warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The high model score (0.9971) is not supported by direct evidence. Amenorrhoea is a recognised effect of dienogest rather than a condition it treats, and there are no registered trials. Evidence is at L4 (mechanistic and indirect literature only).

**To proceed, the following is needed:**
- The TGA-approved Product Information, including the approved indication, warnings and contraindications
- Detailed mechanism of action data
- A clear clinical rationale for whether a drug that induces amenorrhoea could treat any amenorrhoea subtype
- Reframing the question, for example towards specific bleeding disorders, before any trial design
- Review of the knowledge-graph contraindication signals and the major drug interactions

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1201864 (dienogest): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201864) |
| 2026-12-01 | „Dienogest is an oral progestin marketed in Australia as a 2 mg tablet (Visanne).“ → „Dienogest is an oral progestin that appears in the PBS data compiled for this report as a …“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

