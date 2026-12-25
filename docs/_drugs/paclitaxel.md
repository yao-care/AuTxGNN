---
layout: default
title: Paclitaxel
parent: Model Prediction Only (L5)
nav_order: 541
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "Paclitaxel"
predicted_indications: ["parameningeal embryonal rhabdomyosarcoma", "botryoid-type embryonal rhabdomyosarcoma of the vagina"]
description: "Paclitaxel: predicted new indication Parameningeal embryonal rhabdomyosarcoma (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Paclitaxel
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

## Paclitaxel: Parameningeal embryonal rhabdomyosarcoma
{: .text-alpha }

## One-Sentence Summary

Paclitaxel is a microtubule-stabilising cytotoxic chemotherapy, originally used for ovarian cancer.
The TxGNN model predicts it may be effective for **parameningeal embryonal rhabdomyosarcoma**,
with **40 registered clinical trials** and **20 publications** compiled for this indication. Paclitaxel is already widely used in breast cancer in clinical practice, so this is closer to a label-adjacent indication than a novel repurposing.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Parameningeal embryonal rhabdomyosarcoma |
| TxGNN Prediction Score | 0.9973 |
| Evidence Level | L5 (based on the supplied data; see note below) |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Proceed with Guardrails |

**Note on evidence level:** The supplied trial list contains mostly Phase 1/2 studies, although several completed Phase 3 trials with paclitaxel-containing regimens are listed (for example NCT00667251, NCT00006459, NCT00513292, NCT00431080, NCT00075270). In most of these, paclitaxel is a backbone rather than the variable being tested, so L2 reflects the supplied data rather than the full real-world evidence base.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for paclitaxel: "Paclitaxel protein-bound particles for injectable suspension (albumin-bound) is a microtubule inhibitor that promotes the assembly of microtubules from tubulin dimers and stabilizes microtubules by preventing depolymerization. This stability results in the inhibition of the normal dynamic reorganization of the microtubule network that is essential for vital interphase and mitotic cellular functions." ([DailyMed: Paclitaxel Protein-Bound Particles For Injectable Suspension (Albumin-Bound) (paclitaxel) prescribing information, NorthStar Rx LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1e9d5093-fbfc-470a-8520-811c46a8870c), label version 2025-09-17; accessed 2026-11-19.) Based on known pharmacology, paclitaxel stabilises microtubules, causing G2/M arrest and apoptosis in rapidly dividing tumour cells.

Ovarian cancer and breast cancer are both epithelial malignancies that respond to taxane-based chemotherapy. Reviews in the supplied literature describe paclitaxel and docetaxel as evidence-based components of therapy for advanced breast, lung and ovarian carcinomas, and paclitaxel is used in adjuvant and metastatic breast cancer regimens. The cytotoxic mechanism does not depend on hormone receptor signalling, which is why it is also relevant across receptor-defined subtypes.

## Clinical Trial Evidence

The table lists the most relevant trials from the data compiled (up to 10). Many involve paclitaxel only as part of a combination regimen.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00003539](https://clinicaltrials.gov/study/NCT00003539) | Phase 2 | Completed | 50 | Weekly 1-hour paclitaxel plus trastuzumab in metastatic breast cancer; paclitaxel is a direct regimen component |
| [NCT00006120](https://clinicaltrials.gov/study/NCT00006120) | Phase 2 | Unknown | Not reported | Randomised comparison of two schedules of docetaxel or paclitaxel in metastatic breast cancer |
| [NCT00006459](https://clinicaltrials.gov/study/NCT00006459) | Phase 3 | Completed | Not reported | Gemcitabine plus paclitaxel versus paclitaxel alone in locally recurrent or metastatic breast cancer |
| [NCT00667251](https://clinicaltrials.gov/study/NCT00667251) | Phase 3 | Completed | 652 | Taxane-based chemotherapy with lapatinib versus trastuzumab as first-line therapy in HER2-positive metastatic breast cancer |
| [NCT00075270](https://clinicaltrials.gov/study/NCT00075270) | Phase 3 | Completed | 580 | Lapatinib plus paclitaxel versus paclitaxel alone in first-line advanced or metastatic breast cancer |
| [NCT00553358](https://clinicaltrials.gov/study/NCT00553358) | Phase 3 | Completed | 455 | Neo-ALTTO: neoadjuvant lapatinib, trastuzumab or both, each plus paclitaxel, in HER2-positive primary breast cancer |
| [NCT00513292](https://clinicaltrials.gov/study/NCT00513292) | Phase 3 | Completed | 280 | Neoadjuvant FEC followed by paclitaxel plus trastuzumab versus the reverse sequence in HER2-positive operable breast cancer |
| [NCT00431080](https://clinicaltrials.gov/study/NCT00431080) | Phase 3 | Completed | 478 | Dose-dense FE75C followed by docetaxel versus paclitaxel as adjuvant therapy in node-positive breast cancer |
| [NCT01822314](https://clinicaltrials.gov/study/NCT01822314) | Phase 3 | Completed | 632 | ETNA: neoadjuvant nab-paclitaxel versus solvent-based paclitaxel in HER2-negative high-risk breast cancer (different formulation) |
| [NCT00934895](https://clinicaltrials.gov/study/NCT00934895) | Phase 1/2 | Terminated | 27 | Weekly nab-paclitaxel with everolimus in advanced breast cancer; terminated early (different formulation) |

No ANZCTR identifiers are available in the data compiled. Further trials are listed for this indication but are not shown here.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [10791395](https://pubmed.ncbi.nlm.nih.gov/10791395/) | 2000 | Review | Lancet | Taxanes are evidence-based components of therapy for advanced breast, lung and ovarian carcinomas |
| [9282422](https://pubmed.ncbi.nlm.nih.gov/9282422/) | 1997 | Review | Drug Ther Bull | Review of paclitaxel and docetaxel in breast and ovarian cancer |
| [11147586](https://pubmed.ncbi.nlm.nih.gov/11147586/) | 2000 | Phase 2 study | Cancer | Doxorubicin plus paclitaxel in advanced breast carcinoma; efficacy and toxicity assessed, with attention to prior adjuvant anthracycline |
| [11745249](https://pubmed.ncbi.nlm.nih.gov/11745249/) | 2001 | Clinical study | Cancer | Paclitaxel in multimodality treatment of inflammatory breast carcinoma |
| [9296218](https://pubmed.ncbi.nlm.nih.gov/9296218/) | 1997 | Dose-finding study | Ann Oncol | Maximum tolerated doses of 3-hour paclitaxel with cyclophosphamide in advanced breast cancer |
| [10898354](https://pubmed.ncbi.nlm.nih.gov/10898354/) | 2000 | Review | Cancer | Developments in breast cancer chemotherapy |
| [24823476](https://pubmed.ncbi.nlm.nih.gov/24823476/) | 2014 | Translational | Nat Commun | TEKT4 germline variations enriched after treatment and linked to paclitaxel resistance |
| [20665703](https://pubmed.ncbi.nlm.nih.gov/20665703/) | 2011 | Preclinical | J Cell Physiol | ZD6474 enhances paclitaxel effects in breast carcinoma cells |
| [39317691](https://pubmed.ncbi.nlm.nih.gov/39317691/) | 2024 | Computational/preclinical | Chem Biol Drug Des | Paclitaxel combinations and in vivo biomarkers in breast carcinoma |

The literature for this indication consists mainly of reviews, Phase 2 studies and preclinical work; no randomised controlled trial of paclitaxel itself is included.

<!-- review:begin au-lt-20261225-paclitaxel-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Paclitaxel as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT04489888](https://clinicaltrials.gov/study/NCT04489888) | A Study of Pembrolizumab (MK-3475) Plus Carboplatin and Paclitaxel as First-line Treatment of Recurrent/Metastatic Head and Neck Squamous Cell Carcino… | Phase 4 | Completed | 101 | Orange Health Services ( Site 0106) · The Townsville Hospital ( Site 0105) · Gold Coast University Hospital ( Site 0103) and 1 more site(s) | 2020-10-27 – 2024-06-28 |
| [NCT01358877](https://clinicaltrials.gov/study/NCT01358877) | A Study of Pertuzumab in Addition to Chemotherapy and Trastuzumab as Adjuvant Therapy in Participants With Human Epidermal Growth Receptor 2 (HER2)-Po… | Phase 3 | Completed | 4804 | Lismore Base Hospital · Mater Misericordiae Hospital · Newcastle Mater Misericordiae Hospital and 10 more site(s) | 2011-11-08 – 2024-11-28 |
| [NCT02477826](https://clinicaltrials.gov/study/NCT02477826) | An Investigational Immuno-therapy Trial of Nivolumab, or Nivolumab Plus Ipilimumab, or Nivolumab Plus Platinum-doublet Chemotherapy, Compared to Plati… | Phase 3 | Completed | 2747 | Local Institution - 0182 · Local Institution - 0301 · Local Institution - 0300 and 7 more site(s) | 2015-08-05 – 2024-10-25 |
| [NCT06966700](https://clinicaltrials.gov/study/NCT06966700) | A Clinical Study of Sacituzumab Tirumotecan (Sac-TMT, MK-2870) in People With Breast Cancer (MK-2870-032) | Phase 3 | Recruiting | 2400 | Chris O'Brien Lifehouse ( Site 1206) · Macquarie University ( Site 1203) · Westmead Hospital ( Site 1200) and 1 more site(s) | 2025-06-30 – 2034-12-29 |
| [NCT03498716](https://clinicaltrials.gov/study/NCT03498716) | A Study Comparing Atezolizumab (Anti PD-L1 Antibody) In Combination With Adjuvant Anthracycline/Taxane-Based Chemotherapy Versus Chemotherapy Alone In… | Phase 3 | Terminated | 2199 | St Vincent's Hospital Sydney · Lismore Base Hospital · Macquarie University Hospital and 12 more site(s) | 2018-08-02 – 2023-08-14 |
| [NCT01572038](https://clinicaltrials.gov/study/NCT01572038) | A Study of Pertuzumab in Combination With Trastuzumab (Herceptin) and a Taxane in First-Line Treatment in Participants With Human Epidermal Growth Fac… | Phase 3 | Completed | 1436 | Canberra Hospital; Medical Oncology · Royal Prince Alfred Hospital; Medical Oncology · HOCA Chermside and 3 more site(s) | 2012-06-01 – 2019-09-20 |
| [NCT03740165](https://clinicaltrials.gov/study/NCT03740165) | Study of Chemotherapy With Pembrolizumab (MK-3475) Followed by Maintenance With Olaparib (MK-7339) for the First-Line Treatment of Women With BRCA Non… | Phase 3 | Completed | 1367 | St George Hospital ( Site 2207) · Cairns and Hinterland Hospital and Health Service ( Site 2201) · Ballarat Health Services ( Site 2202) and 2 more site(s) | 2018-12-18 – 2026-06-16 |
| [NCT06312176](https://clinicaltrials.gov/study/NCT06312176) | A Study of Sacituzumab Tirumotecan (MK-2870) as a Single Agent and in Combination With Pembrolizumab (MK-3475) Versus Treatment of Physician's Choice… | Phase 3 | Active Not Recruiting | 1320 | Macquarie University-MQ Health Clinical Trials Unit ( Site 2002) · Westmead Hospital ( Site 2000) · Frankston Hospital-Oncology and Haematology ( Site 2003) and 1 more site(s) | 2024-04-14 – 2032-06-11 |
| [NCT03038100](https://clinicaltrials.gov/study/NCT03038100) | A Study of Atezolizumab Versus Placebo in Combination With Paclitaxel, Carboplatin, and Bevacizumab in Participants With Newly-Diagnosed Stage III or… | Phase 3 | Completed | 1301 | The Royal North Shore Hospital; Northern Sydney Cancer Centre · Cabrini Hospital; Cabrini Foundation · Peter MacCallum Cancer Center | 2017-03-08 – 2022-08-12 |
| [NCT01285609](https://clinicaltrials.gov/study/NCT01285609) | Phase 3 Trial in Squamous Non Small Cell Lung Cancer Subjects Comparing Ipilimumab Versus Placebo in Addition to Paclitaxel and Carboplatin | Phase 3 | Completed | 1289 | Local Institution | 2011-01-16 – 2017-08-22 |
| [NCT00484315](https://clinicaltrials.gov/study/NCT00484315) | TAXUS PERSEUS Workhorse | Phase 3 | Completed | 1264 | Royal Adelaide Hospital, Adelaide, SA, Australia · Monash Medical Centre · St. Vincents Public, | 2007-07 – 2013-10 |
| [NCT02576574](https://clinicaltrials.gov/study/NCT02576574) | Avelumab in First-line NSCLC (JAVELIN Lung 100) | Phase 3 | Completed | 1214 | Albury Wodonga Regional Cancer Centre · Coffs Harbour Health Campus · St George Private Hospital and 11 more site(s) | 2015-10-29 – 2024-01-29 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 199 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-paclitaxel-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 4567J | Paclitaxel Ebewe | Paclitaxel | Solution concentrate for I.V. infusion 300 mg in 50 mL | Valid |
| 7254T | Paclitaxel Ebewe | Paclitaxel | Solution concentrate for I.V. infusion 300 mg in 50 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-paclitaxel-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Paclitaxel the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Solution concentrate for I.V. infusion 300 mg in 50 mL | 2 |
| Brand listed on the PBS | Paclitaxel Ebewe | 2 |
| Ingredient(s) | Paclitaxel | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-paclitaxel-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (taxane; microtubule stabiliser) |
| Myelosuppression Risk | High. Neutropenia is a key toxicity (neutropenia and thrombocytopenia appear among the knowledge-graph contraindicated conditions) |
| Emetogenicity Classification | Low to moderate |
| Monitoring Items | Full blood count with differential, liver function, renal function, and neuropathy and hypersensitivity monitoring |
| Handling Protection | Must follow cytotoxic drug handling regulations |

Specific toxicity data were not available in the data compiled; please refer to the Product Information (PI) warnings and precautions. The classifications above reflect general knowledge of the taxane class.

## Safety Considerations

Label-based warnings and contraindications were not available. Please refer to the TGA-approved Product Information (PI) for these.

- **Contraindicated or high-risk conditions (knowledge graph, not label text):** neutropenia, agranulocytosis, thrombocytopenia, anaemia, liver disease, hyperbilirubinaemia (including Gilbert syndrome), kidney disease, peripheral neuropathy, myocardial infarction, sudden cardiac arrest, asthma, psoriasis, diabetes mellitus, diabetic ketoacidosis, and anxiety and related disorders. These should be verified against the PI.
- **Drug interactions (100 recorded; main ones shown):**
  - Moderate: aprepitant, cimetidine, clarithromycin, clotrimazole, dexamethasone, eliglustat, metronidazole, miconazole, rolapitant, rosuvastatin, simvastatin, tinidazole, troglitazone
  - Minor: ascorbic acid, levofloxacin
  - Unknown severity: glimepiride, doxycycline, morphine, metformin, omeprazole

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Paclitaxel is mechanistically plausible and already widely used in breast cancer, with numerous Phase 2 and Phase 3 trials of paclitaxel-containing regimens. However, in most of these trials paclitaxel is a backbone or comparator rather than the tested variable, and the Australian product has no approved indication text on record.

**To proceed, the following is needed:**
- The TGA Product Information, to confirm approved indications, warnings and contraindications
- Detailed mechanism of action data
- A review of paclitaxel-specific efficacy evidence (for example, the Phase 3 trials where it is the comparator or randomised variable) for the specific breast cancer subtype and setting
- A safety monitoring plan covering myelosuppression, hypersensitivity, neuropathy and drug interactions

**Other predicted indications in the data compiled (for context):**
- **Estrogen-receptor negative breast cancer and estrogen-receptor positive breast cancer:** Proceed with Guardrails; Phase 2 evidence, with paclitaxel mostly part of combinations
- **Hormone-resistant breast carcinoma:** Research Question; Phase 1/2 evidence only
- **Ehrlich tumour carcinoma, bilateral breast carcinoma, nipple carcinoma:** Hold; preclinical or case-report evidence only
- **Parameningeal embryonal rhabdomyosarcoma and botryoid-type embryonal rhabdomyosarcoma of the vagina:** Hold; model prediction only, with no trials or literature

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Paclitaxel Protein-Bound Particles For Injectable Suspension (Albumin-Bound) (paclitaxel) prescribing information, NorthStar Rx LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1e9d5093-fbfc-470a-8520-811c46a8870c) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

