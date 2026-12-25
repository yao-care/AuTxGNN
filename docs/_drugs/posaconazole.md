---
layout: default
title: Posaconazole
parent: Model Prediction Only (L5)
nav_order: 585
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "Posaconazole"
predicted_indications: ["pneumocystosis"]
description: "Posaconazole: predicted new indication Pneumocystosis (evidence level L5). In Australia: 1 PBS item (1 currently listed)"
---

# Posaconazole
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

## Posaconazole: Pneumocystosis
{: .text-alpha }

## One-Sentence Summary

Posaconazole is a triazole antifungal, originally used for fungal infections such as candidiasis, aspergillosis and histoplasmosis.
The TxGNN model predicts it may be effective for **pneumocystosis**, but the data compiled for this report show **no clinical trials directly testing posaconazole** for this condition and only **5 general publications**, none of which show benefit.
The prediction is best regarded as a model-generated hypothesis with weak mechanistic support.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pneumocystosis |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for posaconazole: "Posaconazole is an azole antifungal agent. […] Posaconazole blocks the synthesis of ergosterol, a key component of the fungal cell membrane, through the inhibition of cytochrome P-450 dependent enzyme lanosterol 14α-demethylase responsible for the conversion of lanosterol to ergosterol in the fungal cell membrane. This results in an accumulation of methylated sterol precursors and a depletion of ergosterol within the cell membrane thus weakening the structure and function of the fungal cell membrane." ([DailyMed: Noxafil (posaconazole) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b073b082-7b57-4423-8c06-4fd4263d6f84), label version 2026-02-13; accessed 2026-11-19.) Posaconazole is a triazole antifungal. Drugs in this class generally inhibit fungal lanosterol 14-alpha-demethylase (CYP51), which blocks ergosterol synthesis in the fungal cell membrane.

This is where the prediction becomes doubtful. *Pneumocystis jirovecii* does not rely on ergosterol and instead uses cholesterol-type sterols, so azole antifungals are not expected to work against it. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The prediction should therefore be treated with caution.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04368559](https://clinicaltrials.gov/study/NCT04368559) | Phase 3 | Completed | 602 | ReSPECT study: IV rezafungin versus the standard antimicrobial regimen to prevent invasive fungal disease after allogeneic blood and marrow transplantation. Posaconazole is not the agent under study, so this trial provides no direct evidence for posaconazole in pneumocystosis. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26901377](https://pubmed.ncbi.nlm.nih.gov/26901377/) | 2016 | Review | Swiss Med Wkly | Overview of invasive candidiasis, aspergillosis, cryptococcosis and *Pneumocystis* pneumonia. Notes that mould-active posaconazole prophylaxis reduced invasive fungal disease in high-risk haemato-oncology patients. |
| [21973267](https://pubmed.ncbi.nlm.nih.gov/21973267/) | 2011 | Review | Clin Pharmacokinet | Penetration of antifungal and other anti-infective agents into pulmonary epithelial lining fluid. Pharmacokinetic data only. |
| [41232547](https://pubmed.ncbi.nlm.nih.gov/41232547/) | 2026 | Guideline | Lancet Infect Dis | British Society for Medical Mycology recommendations for diagnosing serious fungal diseases (2025 update). Diagnostic focus. |
| [41362140](https://pubmed.ncbi.nlm.nih.gov/41362140/) | 2025 | Guideline | Zhonghua Jie He He Hu Xi Za Zhi | Chinese guidelines for diagnosing and managing invasive pulmonary fungal disease (2025). |
| [35596686](https://pubmed.ncbi.nlm.nih.gov/35596686/) | 2022 | Cohort | Transpl Infect Dis | Infectious complications of acute graft-versus-host disease after liver transplantation. Not specific to posaconazole for pneumocystosis. |

None of these publications demonstrates efficacy of posaconazole against pneumocystosis.

---

<!-- review:begin au-lt-20261225-posaconazole-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Posaconazole as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT03717623](https://clinicaltrials.gov/study/NCT03717623) | Posaconazole Pharmacokinetics in Patients Receiving Chemotherapy or Stem Cell Transplants | Phase 4 | Recruiting | 100 | Melbourne Health | 2019-08-01 – 2025-12-30 |
| [NCT04771130](https://clinicaltrials.gov/study/NCT04771130) | A Study of BGB-11417 in Participants With Myeloid Malignancies | Phase 1/2 | Recruiting | 260 | Concord Repatriation General Hospital · St George Hospital · Orange Health Hospital and 8 more site(s) | 2021-05-24 – 2028-08-31 |
| [NCT03561415](https://clinicaltrials.gov/study/NCT03561415) | Universal Prophylaxis Versus Pre-emptive Therapy With Posaconazole Post-Lung Transplant | Phase 2 | Unknown | 140 | St. Vincent's Hospital · The Prince Charles Hospital · Alfred Health | 2018-07-02 – 2020-09-30 |
| [NCT07155226](https://clinicaltrials.gov/study/NCT07155226) | Study of AZD3632 Monotherapy or in Combination With Anticancer Agents in Participants With Advanced Haematologic Malignancies With KMT2Ar, NPM1m, or O… | Phase 1/2 | Recruiting | 85 | Research Site | 2026-01-09 – 2029-02-15 |
| [NCT02203773](https://clinicaltrials.gov/study/NCT02203773) | Study of ABT-199 (GDC-0199) in Combination With Azacitidine or Decitabine (Chemo Combo) in Subjects With Acute Myelogenous Leukemia (AML) | Phase 1 | Terminated | 212 | St George Hospital /ID# 130356 · Peter MacCallum Cancer Ctr /ID# 130352 · Alfred Health /ID# 130353 | 2014-10-06 – 2022-06-16 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-posaconazole-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10460M | Posaconazole Juno | Posaconazole | Tablet (modified release) 100 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-posaconazole-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Posaconazole the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet (modified release) 100 mg | 1 |
| Brand listed on the PBS | Posaconazole Juno | 1 |
| Ingredient(s) | Posaconazole | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-posaconazole-1 -->

## Safety Considerations

- **Drug Interactions:** The interaction screen returned 100 interacting drugs. Of the 20 shown, the **major** interactions were with loperamide, triamcinolone and budesonide. **Moderate** interactions included:
  - Acid suppressants: famotidine, ranitidine, cimetidine, omeprazole and rabeprazole
  - Corticosteroids: hydrocortisone, dexamethasone and betamethasone
  - Others: aprepitant, clarithromycin, saxagliptin, bisacodyl, picosulfuric acid and polyethylene glycol with electrolytes

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- The prediction rests on model output alone. No trial tests posaconazole for pneumocystosis, and the literature shows no benefit.
- *Pneumocystis* lacks the ergosterol target of azoles, which makes the prediction mechanistically implausible.

**To proceed, the following is needed:**
- Mechanism of action data confirming a plausible target in *Pneumocystis*
- In vitro or animal evidence of posaconazole activity against *Pneumocystis*
- TGA-approved Product Information (PI) warnings and contraindications
- A review of the drug interaction profile if any clinical use is contemplated

**Other predictions in the ranked list:**
- **Vulvovaginal candidiasis:** mechanistically plausible, because *Candida* is within posaconazole's established antifungal spectrum. However, the evidence is limited to in vitro susceptibility studies, isolate typing, guidelines and one mouse vaginal model, with no clinical trial. Effective, cheaper alternatives such as fluconazole and topical azoles exist. It is best treated as a research question rather than a candidate for adoption.
- These appear to be TxGNN model (deep learning) artefacts, and for developmental conditions a teratogenicity concern would outweigh any therapeutic promise.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Noxafil (posaconazole) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b073b082-7b57-4423-8c06-4fd4263d6f84) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

