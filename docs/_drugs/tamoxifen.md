---
layout: default
title: Tamoxifen
parent: Model Prediction Only (L5)
nav_order: 699
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
monitor_inn: "Tamoxifen"
predicted_indications: ["mammary Paget disease", "Ehrlich tumor carcinoma", "botryoid-type embryonal rhabdomyosarcoma of the vagina"]
description: "Tamoxifen: predicted new indication Mammary Paget disease (evidence level L5). In Australia: 6 PBS items (6 currently listed)"
---

# Tamoxifen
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

## Tamoxifen: Mammary Paget disease
{: .text-alpha }

## One-Sentence Summary

Tamoxifen is an oral selective oestrogen receptor modulator, originally used to treat breast carcinoma (female breast carcinoma, invasive ductal carcinoma and ductal adenocarcinoma).
The TxGNN model predicts it may be effective for **mammary Paget disease**, but the supporting evidence is thin: **1 clinical trial** (not testing tamoxifen for this condition) and **10 publications**, mostly case reports and surgical series.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Mammary Paget disease |
| TxGNN Prediction Score | 0.9969 |
| Evidence Level | L5 (for mammary Paget disease) |
| Australia Market Status | Listed on the PBS Schedule (6 of 6 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 6 (valid: 6) |
| Recommended Decision | Hold |

**Other predicted indications in the data compiled for this report:**

| Predicted Indication | TxGNN Score | Evidence Level | Decision |
|------|------|------|------|
| Oestrogen-receptor positive breast cancer | 0.9967 | L1 | Proceed with Guardrails |
| Ehrlich tumour carcinoma (mouse model) | 0.9967 | L5 | Hold |
| Botryoid-type embryonal rhabdomyosarcoma of the vagina | 0.9967 | L5 | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for tamoxifen: "Tamoxifen is an estrogen agonist/antagonist. Tamoxifen competes with estrogen for binding to the estrogen receptor, which can result in a decrease in estrogen receptor signaling-dependent growth in breast tissue. Tamoxifen has demonstrated antitumor activity against human breast cancer cell lines xenografted in mice." ([DailyMed: Soltamox (tamoxifen citrate) prescribing information, Mayne Pharma](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1e6ff055-590c-41e6-9530-1fdf04cdbd02), label version 2021-11-29; accessed 2026-11-19.) Based on known pharmacology, tamoxifen is a selective oestrogen receptor modulator that blocks oestrogen receptors in breast tissue. Its efficacy in hormone receptor-positive breast cancer is well established.

Mammary Paget disease is usually associated with underlying ductal carcinoma in situ or invasive breast cancer, which is often hormone receptor-positive. In that setting, oestrogen receptor antagonism is plausible. One case report describes a response of hormone receptor-positive extramammary Paget disease to tamoxifen, and a case of extensive Paget disease of the nipple responded to tamoxifen alongside radiotherapy.

However, there is no direct trial evidence of tamoxifen efficacy in Paget disease itself. The high TxGNN score likely reflects the drug's existing breast cancer indications rather than specific benefit in this condition.

For context, the strongest evidence in this dataset applies to related, more established conditions:
- **Breast carcinoma in situ (DCIS):** randomised trials, including the placebo-controlled TAM-01 low-dose tamoxifen trial, support recurrence reduction.
- **Oestrogen-receptor positive breast cancer:** this matches the drug's original use and is not novel repurposing.

---

## Clinical Trial Evidence

Trial evidence for mammary Paget disease itself is limited to one trial, which does not test tamoxifen efficacy in this condition.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00002920](https://clinicaltrials.gov/study/NCT00002920) | Phase 3 | Completed | 313 | Medroxyprogesterone vs observation to prevent endometrial pathology in postmenopausal women taking tamoxifen (including those with Paget disease of the nipple). It addresses a tamoxifen adverse effect, not efficacy. |

**Selected trials for the better-supported related indication, breast carcinoma in situ:**

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT06982313](https://clinicaltrials.gov/study/NCT06982313) | N/A | Completed | 1545 | Long-term follow-up of TAM-01 (low-dose tamoxifen) with pooled analysis in DCIS and high-risk lesions |
| [NCT01357772](https://clinicaltrials.gov/study/NCT01357772) | Phase 3 | Active, not recruiting | 500 | Placebo-controlled low-dose tamoxifen (5 mg/day) in breast intraepithelial neoplasia |
| [NCT00072462](https://clinicaltrials.gov/study/NCT00072462) | Phase 3 | Completed | 2980 | IBIS-II DCIS: tamoxifen vs anastrozole after surgery |
| [NCT00053898](https://clinicaltrials.gov/study/NCT00053898) | Phase 3 | Completed | 3104 | Anastrozole vs tamoxifen in postmenopausal DCIS after lumpectomy and radiotherapy |
| [NCT00003857](https://clinicaltrials.gov/study/NCT00003857) | Phase 3 | Completed | 636 | Tamoxifen alone vs tamoxifen plus radiotherapy in good-risk DCIS |
| [NCT04046159](https://clinicaltrials.gov/study/NCT04046159) | Phase 3 | Unknown | 810 | Radiotherapy vs low-dose tamoxifen after breast-conserving surgery in low-risk ER-positive DCIS |
| [NCT06671912](https://clinicaltrials.gov/study/NCT06671912) | Phase 3 | Suspended | 1556 | LoTam: low-dose tamoxifen vs usual hormonal therapy in molecular low-risk early breast cancer |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [25759627](https://pubmed.ncbi.nlm.nih.gov/25759627/) | 2014 | Meta-analysis (cohort) | Breast Care | Local recurrence after mastectomy vs breast-conserving surgery for Paget disease; total recurrence 20-40% |
| [1648987](https://pubmed.ncbi.nlm.nih.gov/1648987/) | 1991 | Review | Br J Surg | 48 women with Paget disease of the nipple; mostly treated surgically, tamoxifen in one case |
| [14965622](https://pubmed.ncbi.nlm.nih.gov/14965622/) | 2001 | Case report | Breast | Extensive nipple Paget disease; response to tamoxifen, then radiotherapy |
| [34463889](https://pubmed.ncbi.nlm.nih.gov/34463889/) | 2022 | Case report | Invest New Drugs | Hormone receptor-positive metastatic extramammary Paget disease treated successfully with tamoxifen |
| [16277886](https://pubmed.ncbi.nlm.nih.gov/16277886/) | 2005 | Case report/series | Clin Breast Cancer | Paget disease as local recurrence after breast-conserving treatment |
| [8955252](https://pubmed.ncbi.nlm.nih.gov/8955252/) | 1996 | Case report | Am Surg | Paget disease of the male breast; review of 32 cases |
| [19112575](https://pubmed.ncbi.nlm.nih.gov/19112575/) | 2009 | Case report | Arch Gynecol Obstet | Synchronous vulvar and breast Paget disease with underlying cancer |
| [12924421](https://pubmed.ncbi.nlm.nih.gov/12924421/) | 2003 | Case report | Surg Today | Synchronous bilateral breast cancer with Paget disease |
| [17319355](https://pubmed.ncbi.nlm.nih.gov/17319355/) | 2006 | Cohort | Niger J Clin Pract | 8 of 240 breast cancer patients had nipple-areola Paget disease |
| [18288984](https://pubmed.ncbi.nlm.nih.gov/18288984/) | 2008 | Review | Curr Med Chem | Pharmacotherapies for bone loss; only tangentially relevant |

**Key supporting RCTs for breast carcinoma in situ:**
- [36917758](https://pubmed.ncbi.nlm.nih.gov/36917758/) (2023, J Clin Oncol): 10-year TAM-01 results, low-dose tamoxifen to prevent recurrence in breast intraepithelial neoplasia.
- [30973790](https://pubmed.ncbi.nlm.nih.gov/30973790/) (2019, J Clin Oncol): TAM-01 primary results, low-dose tamoxifen to prevent local and contralateral recurrence.
- [23076938](https://pubmed.ncbi.nlm.nih.gov/23076938/) (2012, Cochrane): postoperative tamoxifen for DCIS.

---

<!-- review:begin au-lt-20261225-tamoxifen-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Tamoxifen as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00310180](https://clinicaltrials.gov/study/NCT00310180) | Hormone Therapy With or Without Combination Chemotherapy in Treating Women Who Have Undergone Surgery for Node-Negative Breast Cancer (The TAILORx Tri… | Phase 3 | Active Not Recruiting | 10273 | Border Medical Oncology · Coffs Harbour Health Campus-North Coast Cancer Institute · Concord Repatriation General Hospital and 11 more site(s) | 2006-04-07 – 2030-09-30 |
| [NCT05514054](https://clinicaltrials.gov/study/NCT05514054) | A Study of Imlunestrant Versus Standard Endocrine Therapy in Participants With Early Breast Cancer | Phase 3 | Active Not Recruiting | 8000 | Ballarat Health Services · Box Hill Hospital · Monash Health and 18 more site(s) | 2022-10-04 – 2032-03 |
| [NCT05952557](https://clinicaltrials.gov/study/NCT05952557) | An Adjuvant Endocrine-based Therapy Study of Camizestrant (AZD9833) in ER+/HER2- Early Breast Cancer (CAMBRIA-2) | Phase 3 | Active Not Recruiting | 5511 | Research Site | 2023-10-05 – 2037-05-06 |
| [NCT00038467](https://clinicaltrials.gov/study/NCT00038467) | Randomized Trial Of Exemestane Versus Continued Tamoxifen In Postmenopausal Women With Early Breast Cancer | Phase 3 | Completed | 4740 | Pfizer Investigational Site | 1998-02 – 2013-03 |
| [NCT06492616](https://clinicaltrials.gov/study/NCT06492616) | A Study of Elacestrant Versus Standard Endocrine Therapy in Women and Men With ER+,HER2-, Early Breast Cancer With High Risk of Recurrence | Phase 3 | Active Not Recruiting | 4556 | St Vincent's Hospital Sydney · Lake Macquarie Private Hospital - Oncology · St George Hospital - Medical Oncology and 22 more site(s) | 2024-09-27 – 2032-10 |
| [NCT05774951](https://clinicaltrials.gov/study/NCT05774951) | A Study of Camizestrant in ER+/HER2- Early Breast Cancer After at Least 2 Years of Standard Adjuvant Endocrine Therapy | Phase 3 | Recruiting | 4300 | Research Site | 2023-03-31 – 2036-05-29 |
| [NCT00072462](https://clinicaltrials.gov/study/NCT00072462) | Adjuvant Tamoxifen Compared With Anastrozole in Treating Postmenopausal Women With Ductal Carcinoma In Situ | Phase 3 | Completed | 2980 | Australia | 2003-09 – 2021-05-31 |
| [NCT00066703](https://clinicaltrials.gov/study/NCT00066703) | Triptorelin With Either Exemestane or Tamoxifen in Treating Premenopausal Women With Hormone-Responsive Breast Cancer | Phase 3 | Completed | 2672 | Cancer Therapy Centre at Campbelltown Hospital · Coffs Harbour Health Campus · Lismore Base Hospital and 17 more site(s) | 2003-11-03 – 2024-10-23 |
| [NCT02278120](https://clinicaltrials.gov/study/NCT02278120) | Study of Efficacy and Safety in Premenopausal Women With Hormone Receptor Positive, HER2-negative Advanced Breast Cancer | Phase 3 | Completed | 672 | Novartis Investigative Site | 2014-11-20 – 2023-04-20 |
| [NCT00002528](https://clinicaltrials.gov/study/NCT00002528) | Surgery With or Without Lymph Node Removal in Treating Older Women With Stage I or Stage IIA Breast Cancer | Phase 3 | Completed | 473 | Royal Prince Alfred Hospital, Sydney · Newcastle Mater Misericordiae Hospital · Royal Adelaide Hospital and 2 more site(s) | 1993-05 – 2010-08 |
| [NCT00002529](https://clinicaltrials.gov/study/NCT00002529) | Hormone Therapy and Chemotherapy in Treating Perimenopausal or Postmenopausal Women With Node-Positive Breast Cancer | Phase 3 | Completed | 452 | Newcastle Mater Misericordiae Hospital · Royal Prince Alfred Hospital, Sydney · Royal Adelaide Hospital and 2 more site(s) | 1993-05 – 2010-08 |
| [NCT00002784](https://clinicaltrials.gov/study/NCT00002784) | High-Dose Combination Chemotherapy Plus Peripheral Stem Cell Transplantation Compared With Standard Combination Chemotherapy in Treating Women With Hi… | Phase 3 | Completed | 344 | Newcastle Mater Misericordiae Hospital · Royal Prince Alfred Hospital, Sydney · Royal Adelaide Hospital and 2 more site(s) | 1996-06 – 2011-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 22 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-tamoxifen-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1880Y | Nolvadex-D | Tamoxifen | Tablet 20 mg (as citrate) | Valid |
| 2110C | Genox 20 | Tamoxifen | Tablet 20 mg (as citrate) | Valid |
| 10911G | Nolvadex-D | Tamoxifen | Tablet 20 mg (as citrate) | Valid |
| 13906X | Nolvadex-D | Tamoxifen | Tablet 20 mg (as citrate) | Valid |
| 13960R | Nolvadex-D | Tamoxifen | Tablet 20 mg (as citrate) | Valid |
| 13997Q | Genox 20 | Tamoxifen | Tablet 20 mg (as citrate) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-tamoxifen-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Tamoxifen the data hold 6 PBS item(s): 6 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 20 mg (as citrate) | 6 |
| Brand listed on the PBS | Nolvadex-D | 4 |
| Brand listed on the PBS | Genox 20 | 2 |
| Ingredient(s) | Tamoxifen | 6 |

Source: PBS Schedule items as held in the data used for this report; counted over 6 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-tamoxifen-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted/hormonal therapy (selective oestrogen receptor modulator), not a conventional cytotoxic |
| Myelosuppression Risk | Low; however, thrombocytopenia and leukopenia appear among the knowledge-graph contraindication associations, so periodic FBC is reasonable |
| Emetogenicity Classification | Low |
| Monitoring Items | FBC, liver function, calcium, gynaecological review (endometrial symptoms), thromboembolic symptoms |
| Handling Protection | Please refer to the Product Information (PI) warnings and precautions |

---

## Safety Considerations

Product Information warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for authoritative safety information.

- **Knowledge-graph contraindication associations** (not label text; verify against the PI): thrombocytopenia, leukopenia, hypercalcaemia, nephrocalcinosis, phosphorus metabolism disorders, stroke and cerebrovascular disorders, cerebral infarction, pulmonary embolism, vision disorders and blindness.
- **Drug interactions:** 100 interactions were identified. Examples of **major** interactions include bupropion, cimetidine, lorcaserin, dolasetron, eliglustat, cisapride, fenfluramine and dexfenfluramine. Examples of **moderate** interactions include famotidine, loperamide, aprepitant, dexamethasone, clarithromycin, granisetron and levofloxacin. Minor: fidaxomicin. Several major interactions relate to CYP2D6 inhibition or QT prolongation.
- **Other considerations noted in the data:** endometrial and thromboembolic risk, CYP2D6 metabolism, and endocrine resistance mechanisms.

---

## Conclusion and Next Steps

**Decision: Hold** (for mammary Paget disease)

**Rationale:**
Evidence for tamoxifen in mammary Paget disease is limited to case reports and surgical series, with no trial testing tamoxifen efficacy in this condition (L4). The high TxGNN score appears to reflect the drug's general breast cancer associations.

By contrast, **breast carcinoma in situ** and **oestrogen-receptor positive breast cancer** are L1 with a decision of **Proceed with Guardrails**. These are established uses of tamoxifen, not novel repurposing. Guardrails: restrict to hormone receptor-positive disease, individualise by risk and benefit, and monitor for endometrial and thromboembolic events.

**To proceed, the following is needed:**
- Hormone receptor status data and prospective or registry evidence for tamoxifen specifically in mammary Paget disease
- Mechanism of action data and the TGA Product Information (warnings, contraindications, approved indications) for ARTG 10911G
- A safety monitoring plan covering endometrial and thromboembolic risk, CYP2D6 status and interacting medicines
- Review of the other predicted indications (rated L5) as low priority, noting that Ehrlich tumour carcinoma is a mouse model and not a human indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Soltamox (tamoxifen citrate) prescribing information, Mayne Pharma](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1e6ff055-590c-41e6-9530-1fdf04cdbd02) |
| 2026-12-25 | PBS listing facts for Australia (counted over 6 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

