---
layout: default
title: Voxilaprevir
parent: Model Prediction Only (L5)
nav_order: 786
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "voxilaprevir"
predicted_indications: ["hepatitis B virus infection", "hepatitis E virus infection", "hepatitis, viral, animal", "hepatitis A virus infection", "Omsk hemorrhagic fever", "Kyasanur forest disease", "HIV infectious disease", "chronic hepatitis B virus infection", "simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome"]
description: "Voxilaprevir: predicted new indication Hepatitis B virus infection (evidence level L5). In Australia: 3 PBS items (3 currently listed)"
---

# Voxilaprevir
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

## Voxilaprevir: Hepatitis B virus infection
{: .text-alpha }

## One-Sentence Summary

Voxilaprevir is an HCV NS3/4A protease inhibitor, originally used (as part of a fixed-dose combination with sofosbuvir and velpatasvir) to treat chronic hepatitis C virus infection.
The TxGNN model predicts it may be effective for **hepatitis B virus infection**, but there are **no clinical trials** and **no publications** that actually test voxilaprevir against HBV, so the prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hepatitis B virus infection |
| TxGNN Prediction Score | 0.9984 |
| Evidence Level | L5 (the data compiled for this report assigns L4, but none of the retrieved publications tests voxilaprevir in HBV, so L5 is the more accurate level) |
| Australia Market Status | Listed on the PBS Schedule (3 of 3 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 3 (valid: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of voxilaprevir as: Hepatitis C virus serine protease, NS3/NS4A inhibitor ([ChEMBL CHEMBL3707372 (voxilaprevir): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3707372), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, voxilaprevir is an HCV NS3/4A serine protease inhibitor, used in combination with sofosbuvir (an NS5B polymerase inhibitor) and velpatasvir (an NS5A inhibitor). Its efficacy in HCV, including retreatment after failure of other direct-acting antivirals, is well established.

A direct mechanistic link to HBV is **not supported**. HBV replicates through a reverse transcriptase/polymerase and a core-capsid-based process and has no NS3/4A-like protease. The very high TxGNN score most likely reflects network proximity within the viral hepatitis category rather than a pharmacological rationale. HBV matters for voxilaprevir mainly as a safety issue: HBV reactivation is a recognised risk during DAA therapy in HCV/HBV co-infected patients. That is not a therapeutic effect.

Other predictions (ranks 2–10) were also reviewed. Hepatitis A, hepatitis E, HIV and the animal-model conditions all lack a plausible direct mechanism, and none has trial or literature evidence of voxilaprevir activity. Omsk haemorrhagic fever and Kyasanur forest disease involve flaviviruses related to HCV, so NS3 protease homology offers a speculative rationale, but there is no supporting data.

## Clinical Trial Evidence

Currently no related clinical trials are registered for hepatitis B virus infection.

## Literature Evidence

None of the nine retrieved publications tests voxilaprevir against HBV. They concern HCV and are listed only for context.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35248212](https://pubmed.ncbi.nlm.nih.gov/35248212/) | 2022 | Single-arm trial (cohort) | Lancet Gastroenterol Hepatol | SOF/VEL/VOX retreatment of HCV after prior DAA failure in Rwanda (SHARED-3) |
| [36535062](https://pubmed.ncbi.nlm.nih.gov/36535062/) | 2022 | Cohort | J Gastrointestin Liver Dis | Real-world SOF/VEL/VOX in Romanian genotype 1b patients who did not respond to earlier DAAs |
| [31041789](https://pubmed.ncbi.nlm.nih.gov/31041789/) | 2019 | Review | Semin Liver Dis | Retreatment of HCV patients after DAA failure |
| [31114957](https://pubmed.ncbi.nlm.nih.gov/31114957/) | 2019 | Review | Clin Pharmacokinet | Pharmacokinetic and pharmacodynamic considerations for HCV therapy |
| [30964552](https://pubmed.ncbi.nlm.nih.gov/30964552/) | 2019 | Preclinical/virology | Hepatology | Resistance patterns of HCV protease inhibitor escape variants |
| [40611935](https://pubmed.ncbi.nlm.nih.gov/40611935/) | 2025 | Cohort | J Clin Exp Hepatol | Resistance-associated substitutions and predictors of DAA treatment failure in an HCV elimination programme |
| [29369303](https://pubmed.ncbi.nlm.nih.gov/29369303/) | 2018 | Conference report | AIDS Rev | Summary of the International Conference on Viral Hepatitis 2017 |
| [40414600](https://pubmed.ncbi.nlm.nih.gov/40414600/) | 2025 | Economic analysis | Ann Hepatol | International comparison of HBV and HCV drug prices |
| [41570233](https://pubmed.ncbi.nlm.nih.gov/41570233/) | 2025 | Epidemiology | Vopr Virusol | Prevalence of HIV, HBV and HCV markers among dental patients |

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11658N | Vosevi | Sofosbuvir + velpatasvir + voxilaprevir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir and 100 mg voxilaprevir | Valid |
| 11659P | Vosevi | Sofosbuvir + velpatasvir + voxilaprevir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir and 100 mg voxilaprevir | Valid |
| 11665Y | Vosevi | Sofosbuvir + velpatasvir + voxilaprevir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir and 100 mg voxilaprevir | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-voxilaprevir-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Voxilaprevir the data hold 3 PBS item(s): 3 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir and 100 mg voxilaprevir | 3 |
| Brand listed on the PBS | Vosevi | 3 |
| Ingredient(s) | Sofosbuvir + velpatasvir + voxilaprevir | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 3 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-voxilaprevir-1 -->

## Safety Considerations

- **Drug Interactions:** 19 interacting drugs were identified (Moderate and Major). The Major-level interactions are:
  - Rosuvastatin
  - Edoxaban
  - Cyclosporine

  Moderate-level interactions include:
  - Apixaban
  - Cobicistat
  - Ethinylestradiol
  - Eltrombopag
  - Obeticholic acid
  - Eluxadoline
  - Several oncology agents (afatinib, bosutinib, cobimetinib, idelalisib, lapatinib, lenvatinib, olaparib, pazopanib)
  - Artesunate
  - Teriflunomide
- **HBV reactivation:** In HCV/HBV co-infected patients, HBV reactivation is a recognised risk during DAA therapy. This is a safety consideration and does not indicate benefit against HBV.

Please refer to the TGA-approved Product Information (PI) for warnings and contraindications, which were not available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a high model score. HBV has no NS3/4A-like protease target, no trial or publication tests voxilaprevir in HBV, and no other predicted indication has credible supporting evidence either.

**To proceed, the following is needed:**
- In vitro antiviral activity data for voxilaprevir against HBV
- Mechanism of action data (MOA) to test any plausible link
- TGA Product Information warnings and contraindications for safety screening
- A review of HBV reactivation risk and monitoring in HCV/HBV co-infected patients
- If any new indication is pursued, an interaction-management plan covering the Major-level interactions

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not currently available from the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL3707372 (voxilaprevir): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3707372) |
| 2026-12-25 | PBS listing facts for Australia (counted over 3 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

