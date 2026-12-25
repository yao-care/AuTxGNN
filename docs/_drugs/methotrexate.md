---
layout: default
title: Methotrexate
parent: Model Prediction Only (L5)
nav_order: 463
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-24
description: "Methotrexate: predicted new indication Pulmonary blastoma (evidence level L5). Approved use: Acute lymphoblastic leukaemia, non-Hodgkin lymphoma…"
monitor_inn: "Methotrexate"
predicted_indications: ["pulmonary blastoma", "primary pulmonary lymphoma", "well-differentiated fetal adenocarcinoma of the lung", "Hodgkins lymphoma", "rhabdomyosarcoma (disease)", "parameningeal embryonal rhabdomyosarcoma", "botryoid-type embryonal rhabdomyosarcoma of the vagina"]
---

# Methotrexate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Methotrexate: From Acute Lymphoblastic Leukaemia and Lymphoma to Pulmonary Blastoma
{: .text-alpha }

## One-Sentence Summary

Methotrexate is an antifolate medicine originally used for acute lymphoblastic leukaemia, non-Hodgkin lymphoma, rheumatoid arthritis, psoriasis and cutaneous T-cell lymphoma.
The TxGNN model predicts it may be effective for **pulmonary blastoma** (the top-ranked prediction), but this prediction has **no clinical trials and no publications** supporting it.
Other predictions in the list have more support, notably **Hodgkin lymphoma** and **rhabdomyosarcoma**, and these are discussed below.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Acute lymphoblastic leukaemia, non-Hodgkin lymphoma, rheumatoid arthritis, psoriasis, mycosis fungoides (approved indication text for the Australian product is not available) |
| Predicted New Indication | Pulmonary blastoma (top-ranked) |
| TxGNN Prediction Score | 0.9945 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (at least 20 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | at least 20 |
| Recommended Decision | Hold |

**Other predictions of note** (all scores 0.9921 to 0.9945):

| Rank | Predicted Indication | Score | Evidence Level | Decision |
|------|------|------|------|------|
| 2 | Primary pulmonary lymphoma | 0.9945 | L5 | Hold |
| 5 | Hodgkin lymphoma | 0.9932 | L3 | Research question |
| 6 | Rhabdomyosarcoma | 0.9925 | L2 | Research question |

Ranks 4 and 7 to 10 (well-differentiated fetal adenocarcinoma of the lung, two CLL/SLL subtypes, parameningeal embryonal rhabdomyosarcoma, and botryoid-type embryonal rhabdomyosarcoma of the vagina) have prediction-only support (L5, Hold).

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for methotrexate: "Methotrexate inhibits dihydrofolic acid reductase. Dihydrofolates must be reduced to tetrahydrofolates by this enzyme before they can be utilized as carriers of one-carbon groups in the synthesis of purine nucleotides and thymidylate." ([DailyMed: Jylamvo (methotrexate) prescribing information, SHORLA ONCOLOGY INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=96e931f5-51ae-4bdf-a441-bb0dd26d4c0e), label version 2026-11-05; accessed 2026-11-19.) Methotrexate is generally recognised as an antifolate that inhibits dihydrofolate reductase (DHFR) and impairs nucleotide synthesis in rapidly dividing cells. Its efficacy in leukaemia and lymphoma is established, and mechanistically it may be applicable to other fast-growing tumours.

For **pulmonary blastoma**, this link is plausible but unsupported. It is a rare, aggressive lung tumour, and no trials or literature were retrieved.

The better-supported predictions share the same rationale:
- **Hodgkin lymphoma:** methotrexate is established in non-Hodgkin lymphoma and has been used in the VBM regimen (vinblastine, bleomycin, methotrexate) for early-stage Hodgkin lymphoma.
- **Rhabdomyosarcoma:** a Phase 2 trial of high-dose methotrexate in children with high-risk rhabdomyosarcoma has been published, but the data are old and efficacy is unconfirmed.
- **Small cell lung carcinoma:** methotrexate appeared in historical combination chemotherapy, but the retrieved trials involve non-small cell lung cancer or supportive care.

## Clinical Evidence for Pulmonary Blastoma

Currently no related clinical trials registered.

### Selected Trials for Other Predictions

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT03520842](https://clinicaltrials.gov/study/NCT03520842) | Phase 2 | Completed | 22 | Regorafenib plus oral methotrexate in KRAS-mutated NSCLC (small cell lung carcinoma prediction; different histology) |
| [NCT05663866](https://clinicaltrials.gov/study/NCT05663866) | Phase 2 | Active, not recruiting | 68 | Methotrexate to prevent amivantamab infusion reactions in NSCLC (supportive care only) |
| [NCT00290498](https://clinicaltrials.gov/study/NCT00290498) | Phase 2 | Completed | 67 | R-HCVAD alternating with rituximab-methotrexate-cytarabine vs R-CHOP in aggressive B-cell NHL (Hodgkin lymphoma prediction; NHL rather than Hodgkin) |
| [NCT00005977](https://clinicaltrials.gov/study/NCT00005977) | Phase 3 | Completed | 83 | Methotrexate dose intensification in advanced small non-cleaved cell NHL and B-cell ALL |
| [NCT03206671](https://clinicaltrials.gov/study/NCT03206671) | Phase 3 | Active, not recruiting | 650 | B-NHL 2013 protocol for children and adolescents with mature aggressive B-cell lymphoma (NHL, not Hodgkin) |
| [NCT00928018](https://clinicaltrials.gov/study/NCT00928018) | Phase 3 | Completed | 139 | Methotrexate as part of GVHD prophylaxis in lymphoma transplant (supportive care) |
| [NCT00574496](https://clinicaltrials.gov/study/NCT00574496) | Phase 2 | Completed | 25 | Salvage chemotherapy then allogeneic transplant in high-risk or relapsed Hodgkin lymphoma (methotrexate likely GVHD prophylaxis) |
| [NCT00357084](https://clinicaltrials.gov/study/NCT00357084) | Phase 2 | Completed | 53 | Methotrexate with glucocorticoids for acute GVHD (relevance to rhabdomyosarcoma uncertain) |

Most of these trials use methotrexate as one component or as supportive care, so they do not isolate its antitumour effect in the predicted indication. No trial tests methotrexate specifically for pulmonary blastoma.

## Literature Evidence

No literature was retrieved for pulmonary blastoma. The most relevant publications for the other predictions are:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [14635074](https://pubmed.ncbi.nlm.nih.gov/14635074/) | 2003 | Clinical study | Cancer | VBM chemotherapy plus irradiation in early-stage, favourable Hodgkin lymphoma |
| [21592816](https://pubmed.ncbi.nlm.nih.gov/21592816/) | 2012 | Review | Crit Rev Oncol Hematol | VBM gave 94-100% complete remission in early Hodgkin lymphoma, with early pulmonary toxicity |
| [9329466](https://pubmed.ncbi.nlm.nih.gov/9329466/) | 1997 | Phase 2 trial | J Pediatr Hematol Oncol | High-dose methotrexate in untreated children with high-risk or metastatic rhabdomyosarcoma |
| [36614297](https://pubmed.ncbi.nlm.nih.gov/36614297/) | 2023 | Cohort | Int J Mol Sci | BOMP-EPI (includes methotrexate) in adult relapsed or metastatic rhabdomyosarcoma |
| [2835443](https://pubmed.ncbi.nlm.nih.gov/2835443/) | 1988 | Clinical study | J Clin Oncol | Adjuvant chemotherapy after resection of small cell lung carcinoma |
| [2983855](https://pubmed.ncbi.nlm.nih.gov/2983855/) | 1985 | Clinical study | Cancer | Adding methotrexate to VAC plus radiotherapy in small cell lung cancer; no improvement reported |
| [30842385](https://pubmed.ncbi.nlm.nih.gov/30842385/) | 2019 | Cohort | Rinsho Ketsueki | High-dose methotrexate plus rituximab in primary CNS lymphoma (not pulmonary) |
| [32590768](https://pubmed.ncbi.nlm.nih.gov/32590768/) | 2020 | Case report | Medicine | Primary pulmonary NK/T-cell lymphoma, two cases and review |
| [38720609](https://pubmed.ncbi.nlm.nih.gov/38720609/) | 2024 | Case report | Kyobu Geka | Primary pulmonary DLBCL arising from methotrexate-associated lymphoproliferative disorder |

Note that some retrieved papers describe methotrexate as a *cause* of lymphoproliferative disorders rather than a treatment, and several concern CNS lymphoma rather than pulmonary disease.

<!-- review:begin au-lt-20261225-methotrexate-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Methotrexate as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02187055](https://clinicaltrials.gov/study/NCT02187055) | An Efficacy And Safety Study Evaluating Tofacitinib With And Without Methotrexate Compared To Adalimumab With Methotrexate | Phase 4 | Completed | 1152 | Royal Prince Alfred Hospital · Pacific Private Clinic · QML Pathology and 3 more site(s) | 2014-08 – 2016-12 |
| [NCT00420927](https://clinicaltrials.gov/study/NCT00420927) | Study of the Optimal Protocol for Methotrexate and Adalimumab Combination Therapy in Early Rheumatoid Arthritis | Phase 4 | Completed | 1032 | Site Reference ID/Investigator# 8380 · Site Reference ID/Investigator# 6954 · Site Reference ID/Investigator# 6940 | 2006-12 – 2010-07 |
| [NCT01500278](https://clinicaltrials.gov/study/NCT01500278) | Study to Assess the Short- and Long-term Efficacy of Certolizumab Pegol Plus Methotrexate Compared to Adalimumab Plus Methotrexate in Subjects With Mo… | Phase 4 | Completed | 915 | 6 · 5 · 2 and 5 more site(s) | 2011-12 – 2016-01 |
| [NCT00565409](https://clinicaltrials.gov/study/NCT00565409) | Study Comparing Etanercept in Combination With Methotrexate in Subjects With Rheumatoid Arthritis | Phase 4 | Completed | 834 | Pfizer Investigational Site | 2008-03 – 2011-05 |
| [NCT02831855](https://clinicaltrials.gov/study/NCT02831855) | Methotrexate Withdrawal Study of Tofacitinib Modified Release Formulation in Subjects With Rheumatoid Arthritis | Phase 4 | Completed | 694 | Genesis Research Services Pty Ltd · Optimus Clinical Research Pty Ltd · Rheumatology Research Unit and 1 more site(s) | 2016-09-01 – 2018-12-17 |
| [NCT02814175](https://clinicaltrials.gov/study/NCT02814175) | A Study of Subjects With Psoriatic Arthritis to Investigate the Effectiveness of Adalimumab Introduction Compared With Methotrexate Dose Escalation (C… | Phase 4 | Completed | 246 | Royal Prince Alfred Hospital /ID# 153144 · Optimus Clinical Research Pty. /ID# 153145 · Liverpool Hospital /ID# 153147 and 2 more site(s) | 2016-08-05 – 2020-03-19 |
| [NCT02177071](https://clinicaltrials.gov/study/NCT02177071) | A proSpective Randomized Controlled Trial comParing infliximAb-antimetabolites Combination Therapy to Anti-metabolites monotheRapy and Infliximab mono… | Phase 4 | Completed | 211 | St Vincent Hospital | 2015-10-09 – 2021-10 |
| [NCT03254589](https://clinicaltrials.gov/study/NCT03254589) | Methotrexate, Blood Pressure and Arterial Function in Rheumatoid Arthritis | Phase 4 | Completed | 124 | Southern Adelaide Local Health Network | 2017-10-01 – 2023-12-31 |
| [NCT01190930](https://clinicaltrials.gov/study/NCT01190930) | Risk-Adapted Chemotherapy in Treating Younger Patients With Newly Diagnosed Standard-Risk Acute Lymphoblastic Leukemia or Localized B-Lineage Lymphobl… | Phase 3 | Completed | 9350 | John Hunter Children's Hospital · Sydney Children's Hospital · Royal Brisbane and Women's Hospital and 6 more site(s) | 2010-08-11 – 2026-03-31 |
| [NCT03914625](https://clinicaltrials.gov/study/NCT03914625) | A Study to Investigate Blinatumomab in Combination With Chemotherapy in Patients With Newly Diagnosed B-Lymphoblastic Leukemia | Phase 3 | Active Not Recruiting | 6720 | John Hunter Children's Hospital · The Children's Hospital at Westmead · Queensland Children's Hospital and 4 more site(s) | 2019-07-03 – 2027-09-30 |
| [NCT01117441](https://clinicaltrials.gov/study/NCT01117441) | International Collaborative Treatment Protocol For Children And Adolescents With Acute Lymphoblastic Leukemia | Phase 3 | Completed | 6136 | The Sydney Children's Hospital, Centre for Children's Cancer and Blood Disorders · The Children's Hospital at Westmead, Department of Oncology | 2010-06 – 2021-12-31 |
| [NCT03959085](https://clinicaltrials.gov/study/NCT03959085) | Inotuzumab Ozogamicin and Post-Induction Chemotherapy in Treating Patients With High-Risk B-ALL, Mixed Phenotype Acute Leukemia, and B-LLy | Phase 3 | Recruiting | 5951 | John Hunter Children's Hospital · The Children's Hospital at Westmead · Queensland Children's Hospital and 5 more site(s) | 2019-10-31 – 2032-03-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 113 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-methotrexate-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1622J | Chexate | Methotrexate | Tablet 2.5 mg | Valid |
| 1623K | Chexate | Methotrexate | Tablet 10 mg | Valid |
| 2272N | Chexate | Methotrexate | Tablet 10 mg | Valid |
| 2395C | DBL Methotrexate | Methotrexate | Injection 50 mg in 2 mL vial | Valid |
| 2396D | DBL Methotrexate | Methotrexate | Injection 5 mg in 2 mL vial | Valid |
| 4502Y | Methotrexate Ebewe | Methotrexate | Solution concentrate for I.V. infusion 5000 mg in 50 mL vial | Valid |
| 4512L | Methotrexate Ebewe | Methotrexate | Solution concentrate for I.V. infusion 5000 mg in 50 mL vial | Valid |
| 7250N | Methotrexate Ebewe | Methotrexate | Solution concentrate for I.V. infusion 5000 mg in 50 mL vial | Valid |
| 11268C | Trexject | Methotrexate | Injection 15 mg in 0.3 mL pre-filled syringe | Valid |
| 11275K | Trexject | Methotrexate | Injection 7.5 mg in 0.15 mL pre-filled syringe | Valid |
| 11283W | Trexject | Methotrexate | Injection 10 mg in 0.2 mL pre-filled syringe | Valid |
| 11288D | Trexject | Methotrexate | Injection 20 mg in 0.4 mL pre-filled syringe | Valid |
| 11295L | Trexject | Methotrexate | Injection 25 mg in 0.5 mL pre-filled syringe | Valid |
| 13882P | DBL Methotrexate | Methotrexate | Injection 50 mg in 2 mL vial | Valid |
| 14089M | Trexject | Methotrexate | Injection 10 mg in 0.2 mL pre-filled syringe | Valid |
| 14091P | Trexject | Methotrexate | Injection 7.5 mg in 0.15 mL pre-filled syringe | Valid |
| 14097Y | Trexject | Methotrexate | Injection 20 mg in 0.4 mL pre-filled syringe | Valid |
| 14102F | Trexject | Methotrexate | Injection 15 mg in 0.3 mL pre-filled syringe | Valid |
| 14103G | Trexject | Methotrexate | Injection 25 mg in 0.5 mL pre-filled syringe | Valid |
| 14643Q | Methoblastin | Methotrexate | Tablet 10 mg | Valid |

The table shows 20 of 21 PBS items for this ingredient in these data (items on the current PBS Schedule first).

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The listed presentations include injections and oral tablets.

<!-- review:begin au-lic-20261124b-methotrexate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Only injectable presentations are listed in the data." Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-methotrexate-1 -->

<!-- review:begin au-lf-20261225-methotrexate-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Methotrexate the data hold 20 PBS item(s): 20 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 10 mg | 3 |
| Form and strength | Solution concentrate for I.V. infusion 5000 mg in 50 mL vial | 3 |
| Form and strength | Injection 15 mg in 0.3 mL pre-filled syringe | 2 |
| Form and strength | Injection 7.5 mg in 0.15 mL pre-filled syringe | 2 |
| Form and strength | Injection 10 mg in 0.2 mL pre-filled syringe | 2 |
| Form and strength | Injection 20 mg in 0.4 mL pre-filled syringe | 2 |
| Form and strength | 4 further value(s) | 6 |
| Brand listed on the PBS | Trexject | 10 |
| Brand listed on the PBS | DBL Methotrexate | 3 |
| Brand listed on the PBS | Chexate | 3 |
| Brand listed on the PBS | Methotrexate Ebewe | 3 |
| Brand listed on the PBS | Methoblastin | 1 |
| Ingredient(s) | Methotrexate | 20 |

Source: PBS Schedule items as held in the data used for this report; counted over 20 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-methotrexate-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (antifolate antimetabolite) |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions; the knowledge graph flags leukopenia, thrombocytopenia and anaemia as contraindicated conditions |
| Emetogenicity Classification | Please refer to the Product Information (PI) warnings and precautions |
| Monitoring Items | Full blood count, liver and renal function (consistent with the contraindication signals listed below) |
| Handling Protection | Follow local cytotoxic drug handling requirements |

## Safety Considerations

Label-based warnings and contraindications were not available in the data compiled. Please refer to the TGA-approved Product Information (PI).

**Contraindicated conditions (TxGNN model (deep learning) signals, not label text; they may reflect similarities the model learned between related diseases, not biological evidence):** liver failure, liver disease, kidney disease, gallbladder disease, thrombocytopenia, leukopenia, anaemia (including macrocytic), peptic and gastric ulcer disease, ulcerative colitis, inflammatory bowel disease, stomatitis, interstitial lung disease, pulmonary fibrosis, substance abuse or dependence, immune system disease, and pyoureter.

**Drug interactions:** 100 interactions were identified; the 20 listed in the data include these **major** ones:
- Rabeprazole
- Amoxicillin
- Acetylsalicylic acid (aspirin)

Moderate interactions include doxycycline, tetracycline, clarithromycin, mesalazine, balsalazide, amphotericin B, bupropion, pioglitazone, acarbose, chenodeoxycholic acid, and several corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone). Potassium citrate is a minor interaction.

Relevant to lung indications: interstitial lung disease and pulmonary fibrosis appear as contraindications, and pulmonary toxicity was noted with VBM in early Hodgkin lymphoma trials.

## Conclusion and Next Steps

**Decision: Hold** (for the top-ranked indication, pulmonary blastoma)

**Rationale:**
- The pulmonary blastoma prediction rests on model score alone (L5), with no trials or publications. Of the other predictions, Hodgkin lymphoma (L3) and rhabdomyosarcoma (L2) have the most support and could be taken forward as research questions, while the evidence for small cell lung carcinoma and primary pulmonary lymphoma is indirect.

**To proceed, the following is needed:**
- Mechanism of action data to strengthen the mechanistic-link analysis
- TGA-approved Product Information for warnings, contraindications and approved indications (a blocking gap for safety screening)
- Targeted literature review and case-series data for pulmonary blastoma
- For Hodgkin lymphoma and rhabdomyosarcoma, a focused review of modern evidence, since the supporting studies are older and mixed
- A pulmonary safety plan, given the lung-related contraindication signals

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Jylamvo (methotrexate) prescribing information, SHORLA ONCOLOGY INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=96e931f5-51ae-4bdf-a441-bb0dd26d4c0e) |
| 2026-11-24 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 20 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

