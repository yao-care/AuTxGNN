---
layout: default
title: Cabazitaxel
parent: Model Prediction Only (L5)
nav_order: 119
evidence_level: L5
indication_count: 10
monitor_inn: "Cabazitaxel"
predicted_indications: ["female breast carcinoma", "sickle cell-beta-thalassemia disease syndrome", "sickle cell-hemoglobin c disease syndrome", "hereditary persistence of fetal hemoglobin-sickle cell disease syndrome", "sickle cell-hemoglobin d disease syndrome", "sickle cell-hemoglobin E disease syndrome", "HIV infectious disease", "hyperthyroidism", "neuroblastoma", "rheumatoid arthritis"]
last_modified_at: 2026-11-24
description: "Cabazitaxel: predicted new indication female breast carcinoma (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Cabazitaxel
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

## Cabazitaxel: taxane microtubule inhibitor → female breast carcinoma
{: .text-alpha }

## One-Sentence Summary

Cabazitaxel is a taxane-class cytotoxic drug that stabilises microtubules.
The TxGNN model predicts it may be effective for **female breast carcinoma**. No clinical trials are listed for this prediction, but **20 publications** were compiled, including one randomised phase II neoadjuvant study (GENEVIEVE) and its long-term follow-up. Most of the other publications are preclinical or review articles.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | female breast carcinoma |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for cabazitaxel: "Cabazitaxel is a microtubule inhibitor. Cabazitaxel binds to tubulin and promotes its assembly into microtubules while simultaneously inhibiting disassembly. This leads to the stabilization of microtubules, which results in the inhibition of mitotic and interphase cellular functions." ([DailyMed: Jevtana (cabazitaxel) prescribing information, Sanofi-Aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de3d9c26-572b-4ea4-9b2d-dd58a2b3e8fa), label version 2025-10-07; accessed 2026-11-19.) Based on the published literature, cabazitaxel is a taxane that stabilises microtubules and blocks cell division, the same class as paclitaxel and docetaxel, which are established in breast cancer treatment.

Cabazitaxel has a low affinity for P-glycoprotein, and studies in resistant cell models show it is less cross-resistant than paclitaxel and docetaxel. This suggests possible activity in taxane-resistant breast tumours.

Human data in breast cancer come from the GENEVIEVE randomised phase II study, which compared neoadjuvant cabazitaxel with weekly paclitaxel in HER2-negative disease (triple-negative or luminal B), and from a phase I/II study of cabazitaxel plus capecitabine in metastatic breast cancer after anthracycline and taxane treatment. The remaining publications are mostly preclinical nanoformulation work.

## Clinical Trial Evidence

Currently no related clinical trials registered. The human studies identified are reported in the literature below.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [28768217](https://pubmed.ncbi.nlm.nih.gov/28768217/) | 2017 | Randomised phase II | Eur J Cancer | GENEVIEVE: cabazitaxel vs weekly paclitaxel as neoadjuvant treatment in operable triple-negative or luminal B/HER2-negative breast cancer, with pathological complete response as the endpoint |
| [38663168](https://pubmed.ncbi.nlm.nih.gov/38663168/) | 2024 | Randomised phase II (long-term follow-up) | ESMO Open | Long-term outcomes of GENEVIEVE; the earlier report had shown differences in pCR rates |
| [21339064](https://pubmed.ncbi.nlm.nih.gov/21339064/) | 2011 | Phase I/II | Eur J Cancer | Cabazitaxel plus capecitabine in metastatic breast cancer after anthracycline and taxane treatment; assessed maximum tolerated dose, safety and activity |
| [25416788](https://pubmed.ncbi.nlm.nih.gov/25416788/) | 2015 | Preclinical/Review | Mol Cancer Ther | Resistance mechanisms; cabazitaxel was less cross-resistant than paclitaxel and docetaxel in resistant models, including MCF-7 breast cancer variants |
| [33753567](https://pubmed.ncbi.nlm.nih.gov/33753567/) | 2021 | Preclinical | J Immunother Cancer | Cabazitaxel's effect on macrophages improves CD47-targeted immunotherapy in triple-negative breast cancer |
| [30529259](https://pubmed.ncbi.nlm.nih.gov/30529259/) | 2019 | Preclinical | J Control Release | Cabazitaxel-loaded nanoparticles gave complete remission in 6 of 8 tumours in a patient-derived breast cancer xenograft |
| [38562610](https://pubmed.ncbi.nlm.nih.gov/38562610/) | 2024 | Preclinical | Int J Nanomedicine | Cabazitaxel-loaded poly(alkyl cyanoacrylate) nanoparticle variants, building on a triple-negative breast cancer xenograft model |
| [28504249](https://pubmed.ncbi.nlm.nih.gov/28504249/) | 2017 | Preclinical | Acta Pharmacol Sin | Cabazitaxel-loaded polymeric micelles against breast cancer metastasis |
| [30521787](https://pubmed.ncbi.nlm.nih.gov/30521787/) | 2019 | Preclinical | Chem Phys Lipids | Cabazitaxel and thymoquinone co-loaded lipospheres for breast cancer |
| [33360926](https://pubmed.ncbi.nlm.nih.gov/33360926/) | 2021 | Preclinical | Colloids Surf B | Cabazitaxel-loaded nanostructured lipid carriers tested in breast cancer cell lines |

<!-- review:begin au-lt-20261225-cabazitaxel-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Cabazitaxel as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01308580](https://clinicaltrials.gov/study/NCT01308580) | Cabazitaxel at 20 mg/m² Compared to 25 mg/m² With Prednisone for the Treatment of Metastatic Castration Resistant Prostate Cancer | Phase 3 | Completed | 1200 | Investigational Site Number 036014 · Investigational Site Number 036013 · Investigational Site Number 036010 and 12 more site(s) | 2011-04 – 2015-08 |
| [NCT01308567](https://clinicaltrials.gov/study/NCT01308567) | Cabazitaxel Versus Docetaxel Both With Prednisone in Patients With Metastatic Castration Resistant Prostate Cancer | Phase 3 | Completed | 1168 | Investigational Site Number 036016 · Investigational Site Number 036008 · Investigational Site Number 036015 and 9 more site(s) | 2011-05-05 – 2018-05 |
| [NCT01254279](https://clinicaltrials.gov/study/NCT01254279) | Early Access to Cabazitaxel in Patients With Metastatic Hormone Refractory Prostate Cancer Previously Treated With a Docetaxel-containing Regimen | Phase 3 | Completed | 984 | Investigational Site Number 036004 · Investigational Site Number 036020 · Investigational Site Number 036001 and 19 more site(s) | 2010-12 – 2014-12 |
| [NCT07213674](https://clinicaltrials.gov/study/NCT07213674) | A Study of Xaluritamig Plus Abiraterone Versus Investigator's Choice in Participants With Chemotherapy-naïve Metastatic Castration-resistant Prostate… | Phase 3 | Recruiting | 750 | Calvary Mater Newcastle Hospital · Icon Cancer Care Wesley · Tasman Oncology Research and 3 more site(s) | 2025-11-28 – 2032-08-30 |
| [NCT06691984](https://clinicaltrials.gov/study/NCT06691984) | Phase 3 Study of Xaluritamig vs Cabazitaxel or Second Androgen Receptor-Directed Therapy in Participants With Progressive Metastatic Castration-Resist… | Phase 3 | Active Not Recruiting | 707 | Chris OBrien Lifehouse · Macquarie University · Princess Alexandra Hospital and 3 more site(s) | 2024-12-09 – 2029-07-30 |
| [NCT07611110](https://clinicaltrials.gov/study/NCT07611110) | AZD2265 Compared With Standard of Care in PSMA-positive Metastatic Castration-resistant Prostate Cancer (VECTRA-01) | Phase 3 | Recruiting | 670 | Research Site | 2026-05-04 – 2030-06-06 |
| [NCT01578655](https://clinicaltrials.gov/study/NCT01578655) | Comparison of Cabazitaxel/Prednisone Alone or in Combination With Custirsen for 2nd Line Chemotherapy in Prostate Cancer | Phase 3 | Completed | 630 | The Canberra Hospital · Royal Prince Alfred Hospital · St George Public Hospital and 8 more site(s) | 2012-08 – 2016-07 |
| [NCT02985957](https://clinicaltrials.gov/study/NCT02985957) | A Study of Nivolumab Plus Ipilimumab, Ipilimumab Alone, or Cabazitaxel in Men With Metastatic Castration-Resistant Prostate Cancer (CheckMate 650) | Phase 2 | Completed | 351 | Local Institution - 0027 · Local Institution - 0059 · Local Institution - 0029 and 4 more site(s) | 2017-03-26 – 2025-01-07 |
| [NCT06353386](https://clinicaltrials.gov/study/NCT06353386) | Substudy 01A: Safety and Efficacy of Opevesostat (MK-5684)-Based Treatment Combinations or Opevesostat Alone in Participants With Metastatic Castratio… | Phase 1/2 | Active Not Recruiting | 220 | Macquarie University-MQ Health Clinical Trials Unit ( Site 0108) · Gallipoli Medical Research Ltd-GMRF CTU ( Site 0107) · Peter MacCallum Cancer Centre-Parkville Cancer Clinical Trials Unit (PCCTU) ( Site 0110) | 2024-05-20 – 2029-01-15 |
| [NCT03392428](https://clinicaltrials.gov/study/NCT03392428) | A Trial of 177Lu-PSMA617 Theranostic Versus Cabazitaxel in Progressive Metastatic Castration Resistant Prostate Cancer | Phase 2 | Completed | 201 | Liverpool Hospital · St Vincent's Hospital · Royal North Shore Hospital and 8 more site(s) | 2018-01-29 – 2021-12-31 |
| [NCT02254785](https://clinicaltrials.gov/study/NCT02254785) | Cabazitaxel vs Abiraterone or Enzalutamide in Patients With Poor Prognosis Metastatic Castration-resistant Prostate Cancer | Phase 2 | Unknown | 120 | Box Hill Hospital · Monash Health-Monash Medical Centre · Peter MacCallum Cancer Centre | 2014-10 – 2020-05 |
| [NCT05340374](https://clinicaltrials.gov/study/NCT05340374) | Cabazitaxel in Combination With 177Lu-PSMA-617 in Metastatic Castration-resistant Prostate Cancer | Phase 1/2 | Active Not Recruiting | 35 | St Vincent's Hospital · Peter MacCallum Cancer Centre | 2022-07-14 – 2026-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 13 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-cabazitaxel-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 4376H | Cabazitaxel Juno | Cabazitaxel | Concentrated injection 60 mg in 1.5 mL, with diluent | Valid |
| 7236W | Cabazitaxel Juno | Cabazitaxel | Concentrated injection 60 mg in 1.5 mL, with diluent | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-cabazitaxel-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Cabazitaxel the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Concentrated injection 60 mg in 1.5 mL, with diluent | 2 |
| Brand listed on the PBS | Cabazitaxel Juno | 2 |
| Ingredient(s) | Cabazitaxel | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-cabazitaxel-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (taxane, microtubule inhibitor) |
| Myelosuppression Risk | High (neutropenia is a leading toxicity of taxanes) |
| Emetogenicity Classification | Low to moderate |
| Monitoring Items | Full blood count with differential, liver function, renal function |
| Handling Protection | Must follow cytotoxic drug handling regulations |

Please also refer to the Product Information (PI) warnings and precautions.

## Safety Considerations

- **Drug Interactions**: The data compiled for this report list 100 interactions. Examples include:
  - Major: deferiprone, samarium (153Sm) lexidronam
  - Moderate: aprepitant, clarithromycin, clotrimazole, metronidazole, miconazole, rosuvastatin, simvastatin, ticagrelor, cobicistat, deferasirox

For other safety information, including warnings and contraindications, please refer to the TGA-approved Product Information (PI).

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Cabazitaxel belongs to a drug class already established in breast cancer, and a randomised phase II study (GENEVIEVE) directly studied it in breast cancer. However, no registered trials were compiled, the evidence is limited to one phase II study with a phase I/II study, and cabazitaxel carries significant myelosuppression risk.

**To proceed, the following is needed:**
- Review of the full GENEVIEVE results (efficacy against the paclitaxel comparator) to judge clinical benefit
- Confirmation of the mechanism of action data
- Review of the TGA Product Information for warnings and contraindications
- A haematological and toxicity monitoring plan appropriate for breast cancer patients

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Jevtana (cabazitaxel) prescribing information, Sanofi-Aventis U.S. LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de3d9c26-572b-4ea4-9b2d-dd58a2b3e8fa) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

