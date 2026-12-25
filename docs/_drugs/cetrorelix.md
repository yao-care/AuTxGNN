---
layout: default
title: Cetrorelix
parent: Model Prediction Only (L5)
nav_order: 149
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Cetrorelix: predicted new indication Hypertrichosis (evidence level L5). Approved use: Inhibition of premature LH surges in women undergoing controlled ovar…"
monitor_inn: "Cetrorelix"
predicted_indications: ["hypertrichosis (disease)", "Ambras type hypertrichosis universalis congenita", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "persistent fetal circulation syndrome", "familial isolated trichomegaly", "familial male-limited precocious puberty", "aromatase excess syndrome", "centra precocious puberty 1"]
---

# Cetrorelix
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

## Cetrorelix: From Controlled Ovarian Stimulation (Fertility Treatment) to Hypertrichosis
{: .text-alpha }

## One-Sentence Summary

Cetrorelix is a GnRH receptor antagonist used to prevent premature LH surges in women undergoing controlled ovarian stimulation as part of fertility treatment.
The TxGNN model predicts it may be effective for **hypertrichosis**, but there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Inhibition of premature LH surges in women undergoing controlled ovarian stimulation (the ARTG indication text was not available in the data compiled for this report; this is taken from the pharmacology record) |
| Predicted New Indication | Hypertrichosis |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Cetrorelix is a peptide antagonist of the GnRH receptor (GNRHR). By blocking this receptor it suppresses LH and FSH release, which lowers gonadal sex hormone production, including androgens. This description draws on the pharmacology record. According to the Clinical Pharmacology section of the US FDA-approved prescribing information for cetrorelix: "GnRH induces the production and release of luteinizing hormone (LH) and follicle stimulating hormone (FSH) from the gonadotrophic cells of the anterior pituitary. Due to a positive estradiol (E2) feedback at midcycle, GnRH liberation is enhanced resulting in an LH-surge." ([DailyMed: Cetrotide (cetrorelix acetate) prescribing information, EMD Serono, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=aca7768e-28a7-4027-b1d8-e66247665f79), label version 2025-09-22; accessed 2026-11-19.)

In theory, lower androgen signalling could help androgen-dependent hirsutism. However, hypertrichosis is generally androgen-independent, so the mechanistic link is weak. The very high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It is not backed by any clinical or literature data. It should be read as a hypothesis only.

The other top-ranked predictions are also doubtful:

- **Ambras type hypertrichosis universalis congenita, isolated genetic hair shaft abnormality and familial isolated trichomegaly:** these are gene-driven hair conditions. GnRH antagonism has no plausible direct effect on them, and the scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.
- **Malformation syndrome with odontal/periodontal component and syndrome with Dandy-Walker malformation:** these are structural developmental conditions with no identifiable mechanistic connection to GnRH blockade.
- **Persistent fetal circulation syndrome:** this neonatal pulmonary hypertension condition has no known GnRH pathway involvement, and cetrorelix has no neonatal indication or safety data.
- **Aromatase excess syndrome:** the problem lies downstream of the GnRH axis, and aromatase inhibitors are the mechanistically appropriate approach.
- **Familial male-limited precocious puberty:** this is the most hormonally relevant prediction, flagged as a research question. It is caused by activating LHCGR mutations that act independently of gonadotropins, so a GnRH antagonist acting upstream is unlikely to work. Standard treatment uses antiandrogens plus aromatase inhibitors.
- **Central precocious puberty 1:** this was not yet assessed (score 0.9929).

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin au-lt-20261225-cetrorelix-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Cetrorelix as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00244452](https://clinicaltrials.gov/study/NCT00244452) | A Multinational, Randomized, Double-Blind, Placebo-Controlled, Parallel Group Study to Investigate the Efficacy, Safety and Duration of Effect of a Si… | Phase 2 | Completed | – | Site 6101 · Site 6103 · Site 6104 and 1 more site(s) | 2005-11 – 2006-09 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-cetrorelix-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 9599F | Cetrotide | Cetrorelix | Powder for injection 250 micrograms (as acetate) with diluent | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

Cetrorelix is available in Australia only as an injectable.

<!-- review:begin au-lf-20261225-cetrorelix-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Cetrorelix the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Powder for injection 250 micrograms (as acetate) with diluent | 1 |
| Brand listed on the PBS | Cetrotide | 1 |
| Ingredient(s) | Cetrorelix | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-cetrorelix-1 -->

## Safety Considerations

Please refer to the TGA-approved Product Information (PI) for safety information. Warnings and contraindications were not available in the data compiled for this report.

The only interaction-type record is pharmacological: cetrorelix acts on the human GnRH1 receptor (GNRHR). No drug-drug interactions were identified.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for hypertrichosis has a very high model score but no clinical trials or literature, and the mechanistic link is weak because hypertrichosis is generally androgen-independent. Evidence is at L5 (model prediction only).

**To proceed, the following is needed:**
- Retrieval of the TGA Product Information to confirm the approved indication, warnings and contraindications
- Mechanism-of-action data from DrugBank
- A literature and trial search for GnRH antagonists in hypertrichosis and hirsutism, to find any human or preclinical evidence
- If the hormonal predictions are pursued, a focused review of central precocious puberty (the most biologically plausible target, though it has not yet been assessed) and of whether cetrorelix offers any advantage over established GnRH agonists
- Assessment of route and formulation compatibility (cetrorelix is injectable only in Australia) and of the paediatric safety data that any of these predicted conditions would require

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-20 | "Detailed mechanism-of-action data were not available in the data compiled for this report, so this description draws on the pharmacology record" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Cetrotide (cetrorelix acetate) prescribing information, EMD Serono, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=aca7768e-28a7-4027-b1d8-e66247665f79) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

