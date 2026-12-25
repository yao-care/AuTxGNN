---
layout: default
title: Pemetrexed
parent: Model Prediction Only (L5)
nav_order: 556
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
monitor_inn: "Pemetrexed"
predicted_indications: ["pleural adenomatoid tumor", "pericardium cancer", "iminoglycinuria"]
description: "Pemetrexed: predicted new indication Pleural adenomatoid tumor (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Pemetrexed
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Pemetrexed: Pleural adenomatoid tumor
{: .text-alpha }

## One-Sentence Summary

Pemetrexed is an antifolate chemotherapy originally used for non-small cell lung cancer and malignant pleural mesothelioma.
The TxGNN model predicts it may be effective for **pleural adenomatoid tumor**,
with **7 registered clinical trials** and **20 publications** currently supporting this direction. Most of this evidence comes from small Phase 2 studies, retrospective series and reviews.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pleural adenomatoid tumor |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for pemetrexed: "Pemetrexed is a folate analog metabolic inhibitor that disrupts folate-dependent metabolic processes essential for cell replication. In vitro studies show that pemetrexed inhibits thymidylate synthase (TS), dihydrofolate reductase (DHFR), and glycinamide ribonucleotide formyltransferase (GARFT), which are folate-dependent enzymes involved in the de novo biosynthesis of thymidine and purine nucleotides." ([DailyMed: Pemfexy (pemetrexed) prescribing information, Acacia Pharma, Ltd.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=caef07ce-066b-4c48-98dc-974b05ebbbe0), label version 2026-06-18; accessed 2026-11-19.) Based on known pharmacology, pemetrexed is a multi-targeted antifolate that inhibits thymidylate synthase, dihydrofolate reductase (DHFR) and glycinamide ribonucleotide formyltransferase (GARFT). This blocks purine and pyrimidine synthesis in rapidly dividing cells.

Peritoneal and pleural mesothelioma share the same mesothelial histology and folate-dependent proliferation. Pemetrexed plus cisplatin is the established first-line chemotherapy for pleural mesothelioma, supported by a pivotal Phase 3 trial, and is commonly extrapolated to the peritoneal form. Because peritoneal mesothelioma is rare, prospective disease-specific trials are scarce, and systemic therapy recommendations are mostly extrapolated from pleural disease.

Other TxGNN predictions in this list are not equally credible. Pleural mesothelioma and its epithelioid, sarcomatoid and biphasic subtypes are on-label or subtypes of an approved use, so they are not true repurposing. Iminoglycinuria and pleural adenomatoid tumour appear to be TxGNN model (deep learning) artefacts. This report focuses on peritoneal mesothelioma.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00061477](https://clinicaltrials.gov/study/NCT00061477) | Phase 2 | Completed | 48 | Front-line pemetrexed plus gemcitabine in pleural or peritoneal mesothelioma; includes the peritoneal population |
| [NCT05001880](https://clinicaltrials.gov/study/NCT05001880) | Phase 2 | Recruiting | 66 | Randomised: carboplatin, pemetrexed and bevacizumab with or without atezolizumab in peritoneal mesothelioma |
| [NCT06543069](https://clinicaltrials.gov/study/NCT06543069) | Phase 2 | Recruiting | 28 | Single-arm: sintilimab and bevacizumab with pemetrexed and cisplatin in unresectable peritoneal mesothelioma |
| [NCT03875144](https://clinicaltrials.gov/study/NCT03875144) | Phase 2 | Suspended | 66 | PIPAC plus systemic cisplatin/pemetrexed versus systemic chemotherapy alone, first line |
| [NCT06057935](https://clinicaltrials.gov/study/NCT06057935) | Phase 2 | Recruiting | 64 | ICARuS II: intraperitoneal versus intravenous chemotherapy after cytoreductive surgery and HIPEC; pemetrexed's role is indirect |
| [NCT02535312](https://clinicaltrials.gov/study/NCT02535312) | Phase 1/2 | Active, not recruiting | 30 | TRC102 with cisplatin and pemetrexed in advanced solid tumours and mesothelioma; mixed population |
| [NCT00402766](https://clinicaltrials.gov/study/NCT00402766) | Phase 1 | Completed | 19 | Cisplatin, pemetrexed and imatinib in metastatic mesothelioma; safety focus, mostly pleural |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31287877](https://pubmed.ncbi.nlm.nih.gov/31287877/) | 2019 | Cohort | Jpn J Clin Oncol | Efficacy and safety of first-line pemetrexed plus cisplatin in advanced peritoneal mesothelioma |
| [28594258](https://pubmed.ncbi.nlm.nih.gov/28594258/) | 2017 | Retrospective | Expert Rev Anticancer Ther | Retrospective evaluation of first-line pemetrexed and cisplatin in peritoneal mesothelioma |
| [21528659](https://pubmed.ncbi.nlm.nih.gov/21528659/) | 2011 | Single-institution series | Tumori | Pemetrexed-cisplatin in chemotherapy-naive peritoneal mesothelioma; efficacy and safety |
| [41133016](https://pubmed.ncbi.nlm.nih.gov/41133016/) | 2025 | Retrospective | Clin Med Insights Oncol | Compared first-line pemetrexed-platinum with gemcitabine-platinum in peritoneal mesothelioma |
| [38806763](https://pubmed.ncbi.nlm.nih.gov/38806763/) | 2024 | Multi-centre study | Ann Surg Oncol | Treatment strategies and outcomes in peritoneal mesothelioma |
| [39413826](https://pubmed.ncbi.nlm.nih.gov/39413826/) | 2024 | Review | J Natl Compr Canc Netw | Systemic options; pemetrexed-based chemotherapy or nivolumab plus ipilimumab, extrapolated from pleural trials |
| [30450291](https://pubmed.ncbi.nlm.nih.gov/30450291/) | 2018 | Review | Transl Lung Cancer Res | Review of malignant peritoneal mesothelioma |
| [35407498](https://pubmed.ncbi.nlm.nih.gov/35407498/) | 2022 | Review | J Clin Med | Cytoreduction plus HIPEC is the preferred initial treatment in selected patients; systemic therapy otherwise |
| [36765620](https://pubmed.ncbi.nlm.nih.gov/36765620/) | 2023 | Review | Cancers | Diagnostic and therapeutic pathway; median overall survival of 34 to 92 months with CRS plus HIPEC |
| [33257382](https://pubmed.ncbi.nlm.nih.gov/33257382/) | 2020 | Case report | BMJ Case Rep | Nivolumab in a patient with peritoneal mesothelioma after initial systemic chemotherapy |

<!-- review:begin au-lt-20261225-pemetrexed-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Pemetrexed as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02477826](https://clinicaltrials.gov/study/NCT02477826) | An Investigational Immuno-therapy Trial of Nivolumab, or Nivolumab Plus Ipilimumab, or Nivolumab Plus Platinum-doublet Chemotherapy, Compared to Plati… | Phase 3 | Completed | 2747 | Local Institution - 0182 · Local Institution - 0301 · Local Institution - 0300 and 7 more site(s) | 2015-08-05 – 2024-10-25 |
| [NCT00087711](https://clinicaltrials.gov/study/NCT00087711) | A Randomized Phase 3 Trial of Pemetrexed and Cisplatin Versus Gemcitabine and Cisplatin in Patients With Locally Advanced or Metastatic Non Small Cell… | Phase 3 | Completed | 1713 | For additional information regarding investigative sites for this trial, contact 1-877-CTLILLY (1-877-285-4559, 1-317-615-4559) Monday-Friday from 9:00 AM to 5:00 PM Eastern Time (UTC/GMT - 5 hours, EST), or speak with your personal physician | 2004-07 – 2008-03 |
| [NCT06712316](https://clinicaltrials.gov/study/NCT06712316) | Safety, Efficacy, and Pharmacokinetics of BNT327 in Combination With Chemotherapy and Other Investigational Agents for Lung Cancer (ROSETTA Lung-02) | Phase 2/3 | Recruiting | 1580 | Cancer Research SA (CRSA) · Royal Adelaide Hospital · Flinders Medical Centre and 12 more site(s) | 2025-01-07 – 2031-12 |
| [NCT02486718](https://clinicaltrials.gov/study/NCT02486718) | Study to Assess Safety and Efficacy of Atezolizumab (MPDL3280A) Compared to Best Supportive Care Following Chemotherapy in Patients With Lung Cancer [… | Phase 3 | Completed | 1280 | Townsville Hospital · Cabrini Hospital Malvern | 2015-10-31 – 2026-08-26 |
| [NCT06119581](https://clinicaltrials.gov/study/NCT06119581) | A Study of First-Line Olomorasib (LY3537982) and Pembrolizumab With or Without Chemotherapy in Patients With Advanced KRAS G12C-Mutant Non-small Cell… | Phase 3 | Recruiting | 1264 | Royal Adelaide Hospital · Icon Cancer Centre Wesley · Ballarat Health Services and 8 more site(s) | 2023-12-21 – 2031-01 |
| [NCT05555732](https://clinicaltrials.gov/study/NCT05555732) | Datopotamab Deruxtecan (Dato-DXd) and Pembrolizumab With or Without Platinum Chemotherapy in 1L Non-Small Cell Lung Cancer (TROPION-Lung07) | Phase 3 | Active Not Recruiting | 1233 | CRSA/ St Andrews Hospital · Flinders Medical Centre (Fmc) · PSEHOG (Peninsula and South Eastern Haematology and Oncology Group) and 3 more site(s) | 2023-01-11 – 2031-05-11 |
| [NCT02576574](https://clinicaltrials.gov/study/NCT02576574) | Avelumab in First-line NSCLC (JAVELIN Lung 100) | Phase 3 | Completed | 1214 | Albury Wodonga Regional Cancer Centre · Coffs Harbour Health Campus · St George Private Hospital and 11 more site(s) | 2015-10-29 – 2024-01-29 |
| [NCT06627647](https://clinicaltrials.gov/study/NCT06627647) | A Global Phase III Study of Rilvegostomig or Pembrolizumab Plus Chemotherapy for First-Line Treatment of Locally Advanced or Metastatic Non-Squamous N… | Phase 3 | Recruiting | 1160 | Research Site | 2024-11-27 – 2030-11-18 |
| [NCT02453282](https://clinicaltrials.gov/study/NCT02453282) | Phase III Open Label First Line Therapy Study of MEDI 4736 (Durvalumab) With or Without Tremelimumab Versus SOC in Non Small-Cell Lung Cancer (NSCLC) | Phase 3 | Active Not Recruiting | 1118 | Research Site | 2015-07-21 – 2026-12-31 |
| [NCT03976323](https://clinicaltrials.gov/study/NCT03976323) | Study of Pembrolizumab With Maintenance Olaparib or Maintenance Pemetrexed in First-line (1L) Metastatic Nonsquamous Non-Small-Cell Lung Cancer (NSCLC… | Phase 3 | Completed | 1003 | Liverpool Hospital ( Site 1201) · Southern Medical Day Care Centre ( Site 1200) · Townsville General Hospital ( Site 1202) and 1 more site(s) | 2019-06-28 – 2026-01-30 |
| [NCT03178552](https://clinicaltrials.gov/study/NCT03178552) | A Study to Evaluate the Efficacy and Safety of Multiple Targeted Therapies as Treatments for Participants With Non-Small Cell Lung Cancer (NSCLC) | Phase 2/3 | Active Not Recruiting | 1000 | Royal North Shore Hospital · The Prince Charles Hospital · Ashford Cancer Center Research | 2017-09-22 – 2027-06-30 |
| [NCT03768063](https://clinicaltrials.gov/study/NCT03768063) | A Study in Patients Previously Enrolled in a Genentech and/or F. Hoffmann-La Roche Ltd Sponsored Atezolizumab Study | Phase 3 | Active Not Recruiting | 1000 | St Vincent'S Hospital | 2019-02-28 – 2028-07-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 127 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-pemetrexed-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 4600D | Pemetrexed Accord | Pemetrexed | Powder for I.V. infusion 100 mg (as disodium) | Valid |
| 7255W | Pemetrexed Accord | Pemetrexed | Powder for I.V. infusion 100 mg (as disodium) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-pemetrexed-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Pemetrexed the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Powder for I.V. infusion 100 mg (as disodium) | 2 |
| Brand listed on the PBS | Pemetrexed Accord | 2 |
| Ingredient(s) | Pemetrexed | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-pemetrexed-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (antifolate class) |
| Emetogenicity Classification | Please refer to the Product Information (PI) |
| Monitoring Items | Full blood count with differential, renal function and liver function; renal function is particularly important because the drug is renally cleared |
| Handling Protection | Follow local cytotoxic drug handling requirements |

## Safety Considerations

- **Contraindication-related conditions (knowledge graph, not label text)**: kidney disease, impaired renal function, pyoureter, thrombocytopenia, neutropenia, agranulocytosis, anaemia and macrocytic anaemia.
- **Drug interactions**: 100 interactions were identified. The 20 listed in the compiled data are all rated Moderate. They include:
  - Famotidine, ranitidine, cimetidine
  - Metformin
  - Amphotericin B (including lipid, cholesteryl sulfate and liposomal forms)
  - Amoxicillin
  - Aspirin
  - Mesalazine, balsalazide, olsalazine
  - Vancomycin, kanamycin, neomycin, polymyxin B, levofloxacin
  - Sapropterin

  Many of these are nephrotoxic or compete for renal tubular secretion, which may raise pemetrexed exposure.

Product label warnings and contraindications were not available. Please refer to the TGA-approved Product Information (PI) for full safety information.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Pemetrexed has a strong mechanistic rationale and is already the standard backbone for pleural mesothelioma. Peritoneal-specific evidence consists of small Phase 2 trials, retrospective cohorts and reviews, with no completed Phase 3 trial, so the evidence level is L2. This is reasonable for specialist-led use with safeguards, not for routine adoption.

**To proceed, the following is needed:**
- The TGA Product Information for Pemetrexed Accord, including indication text, warnings and contraindications, since label data were unavailable.
- Mechanism of action data from DrugBank, which could not be retrieved.
- Results from the recruiting randomised peritoneal mesothelioma trials (NCT05001880, NCT03875144, NCT06057935).
- Multidisciplinary review of each patient, including the role of cytoreductive surgery with HIPEC and immunotherapy options.
- A monitoring plan for renal function and blood counts, with a medication review for nephrotoxic or interacting drugs.
- Standard vitamin supplementation and dosing per the PI, which should be confirmed from the label.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Pemfexy (pemetrexed) prescribing information, Acacia Pharma, Ltd.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=caef07ce-066b-4c48-98dc-974b05ebbbe0) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

