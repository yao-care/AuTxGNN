---
layout: default
title: Fludarabine
parent: High Evidence (L1-L2)
nav_order: 303
evidence_level: L2
indication_count: 10
last_modified_at: 2026-11-24
description: "Fludarabine: predicted new indication Plasma cell myeloma (evidence level L2). Approved use: Not available in the data compiled for this report"
monitor_inn: "Fludarabine"
predicted_indications: ["plasma cell myeloma", "hyperthyroidism", "autosomal dominant familial hematuria-retinal arteriolar tortuosity-contractures syndrome", "indolent plasma cell myeloma", "resistance to thyroid hormone due to a mutation in thyroid hormone receptor beta", "brain small vessel disease 1 with or without ocular anomalies", "myelodysplastic syndrome", "unclassified myelodysplastic syndrome", "partial deletion of the long arm of chromosome 5", "diabetic nephropathy"]
---

# Fludarabine
{: .fs-9 }

Evidence Level: **L2** | Predicted Indications: **10** 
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

## Fludarabine: From Haematological Malignancy Treatment to Plasma Cell Myeloma
{: .text-alpha }

## One-Sentence Summary

Fludarabine is a purine nucleoside analogue chemotherapy agent. It is registered in Australia as an intravenous injection and an oral tablet, though the data compiled for this report do not include its approved indication text.
The TxGNN model predicts it may be useful for **plasma cell myeloma**, and the evidence is mostly indirect: fludarabine appears in **transplant conditioning and CAR-T lymphodepletion regimens** (**28 listed clinical trials** and **20 publications**), not as a standalone antimyeloma therapy.

<!-- review:begin au-lic-20261124b-fludarabine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "registered in Australia as an intravenous injection," Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-fludarabine-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (the ARTG entry has no indication text) |
| Predicted New Indication | Plasma cell myeloma |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L2 (as assigned in the compiled data; supporting trials are mostly Phase 1/2 conditioning studies, not myeloma-specific Phase 3 RCTs) |
| Australia Market Status | Listed on the PBS Schedule (3 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 3) |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for fludarabine: "Fludarabine phosphate is rapidly converted to active 2-fluoro-ara-ATP, which appears to inhibit DNA synthesis through inhibition of DNA polymerase alpha, ribonucleotide reductase and DNA primase." ([DailyMed: fludarabine phosphate prescribing information, Hisun Pharmaceuticals USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=291f6ee2-f5d2-ae6c-e063-6294a90a5951), label version 2026-09-20; accessed 2026-11-19.) Based on known information, fludarabine is a purine nucleoside analogue that inhibits DNA synthesis and is cytotoxic to lymphocytes.

In myeloma, fludarabine is used mainly as a **lymphodepleting and conditioning agent**, not as an antimyeloma monotherapy. It is given with cyclophosphamide before BCMA-directed CAR-T therapy, and with busulfan or melphalan before allogeneic stem cell transplant. Its role is supportive: it suppresses the immune system so that cell therapies or donor cells can engraft. Preclinical work also shows direct antimyeloma activity in vitro and in vivo.

The TxGNN prediction is therefore best read as support for fludarabine's role within myeloma treatment regimens, not as evidence that it should be used alone.

**Other predicted indications (for context):**
- **Indolent plasma cell myeloma** (score 0.9976, L2): the same conditioning rationale applies, with supporting transplant trials including one completed Phase 3 trial (NCT00075478, n=87, mixed haematological malignancies).
- **Myelodysplastic syndrome** (score 0.9975, L2): fludarabine is an established conditioning backbone before allogeneic transplant, including Phase 2 trials of busulfan/fludarabine and a randomised Phase 3 trial of treosulfan versus busulfan plus fludarabine.
- **Unclassified myelodysplastic syndrome** (score 0.9969, L3): a single prospective Phase 2 report of treosulfan/fludarabine conditioning, with no dedicated trials.
- **Hyperthyroidism, thyroid hormone resistance, brain small vessel disease, the hematuria-retinal arteriolar tortuosity syndrome, the chromosome 5q deletion and diabetic nephropathy** have no plausible supporting evidence and are likely TxGNN model (deep learning) artefacts (Hold).

---

## Clinical Trial Evidence

The compiled data list 28 trials for plasma cell myeloma. The most relevant 10 are shown below. In nearly all of them, fludarabine is part of conditioning or lymphodepletion rather than the tested intervention.

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT03303950](https://clinicaltrials.gov/study/NCT03303950) | Phase 2 | Terminated | 6 | Busulfan, fludarabine and cyclophosphamide conditioning before donor transplant in myeloma or myelofibrosis; terminated early |
| [NCT01008462](https://clinicaltrials.gov/study/NCT01008462) | Phase 2 | Completed | 16 | Sequential autologous then nonmyeloablative haploidentical transplant in high-risk lymphoma, myeloma or CLL |
| [NCT01658319](https://clinicaltrials.gov/study/NCT01658319) | Phase 1 | Completed | 20 | Fludarabine plus methoxyamine (TRC102) in relapsed/refractory haematological malignancies; mixed population |
| [NCT00309842](https://clinicaltrials.gov/study/NCT00309842) | Phase 2 | Completed | 213 | Cyclophosphamide/fludarabine/TBI conditioning for unrelated cord blood transplant; myeloma is a subset |
| [NCT00014508](https://clinicaltrials.gov/study/NCT00014508) | Phase 2 | Completed | Not reported | Autologous transplant followed by mini-allogeneic transplant in myeloma |
| [NCT06045806](https://clinicaltrials.gov/study/NCT06045806) | Phase 3 | Active, not recruiting | 79 | Ide-cel plus lenalidomide maintenance vs lenalidomide alone (KarMMa-9); fludarabine is part of lymphodepletion only |
| [NCT07764978](https://clinicaltrials.gov/study/NCT07764978) | Phase 3 | Recruiting | 750 | BCMA/CD19 CAR-T (AZD0120) consolidation in newly diagnosed myeloma (DURGA-5); fludarabine is background lymphodepletion |
| [NCT06413498](https://clinicaltrials.gov/study/NCT06413498) | Phase 3 | Active, not recruiting | 452 | Anitocabtagene autoleucel vs standard of care in relapsed/refractory myeloma (iMMagine-3) |
| [NCT00909948](https://clinicaltrials.gov/study/NCT00909948) | Phase 1 | Terminated | 7 | Recipient leukocyte infusion after nonmyeloablative transplant; limited evidence on fludarabine |
| [NCT05020444](https://clinicaltrials.gov/study/NCT05020444) | Phase 1 | Active, not recruiting | 16 | TriPRIL CAR-T cells with fludarabine/cyclophosphamide lymphodepletion in relapsed/refractory myeloma |

No ANZCTR trial identifiers were available in the compiled data.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17976186](https://pubmed.ncbi.nlm.nih.gov/17976186/) | 2007 | Preclinical | Eur J Haematol | Fludarabine inhibited the RPMI8226 myeloma cell line in vitro and in vivo, with reduced Akt phosphorylation |
| [38483213](https://pubmed.ncbi.nlm.nih.gov/38483213/) | 2024 | Phase 1 trial | Am J Clin Oncol | Bortezomib, fludarabine and melphalan, with or without total marrow irradiation, as allogeneic transplant conditioning in high-risk myeloma |
| [17310135](https://pubmed.ncbi.nlm.nih.gov/17310135/) | 2007 | Retrospective multicentre analysis | Bone Marrow Transplant | Fludarabine/treosulfan reduced-toxicity conditioning before allogeneic transplant in 34 myeloma patients |
| [37701906](https://pubmed.ncbi.nlm.nih.gov/37701906/) | 2023 | Phase 2 | Leuk Res Rep | Split-dose busulfan, fludarabine and post-transplant cyclophosphamide; 2 myeloma patients, 1-year overall survival 50% for the combined group |
| [40972962](https://pubmed.ncbi.nlm.nih.gov/40972962/) | 2025 | Real-world cohort | Transplant Cell Ther | Fludarabine exposure before ide-cel was associated with toxicities, with notable pharmacokinetic variability |
| [39365257](https://pubmed.ncbi.nlm.nih.gov/39365257/) | 2025 | Cohort | Blood | Standard-of-care cilta-cel in 236 relapsed/refractory myeloma patients (fludarabine is part of lymphodepletion) |
| [38659046](https://pubmed.ncbi.nlm.nih.gov/38659046/) | 2024 | Cohort | J Hematol Oncol | Five-year follow-up of LEGEND-2 CAR-T showing durable responses |
| [35333600](https://pubmed.ncbi.nlm.nih.gov/35333600/) | 2022 | Cohort | J Clin Oncol | Long-term follow-up of combined BCMA and CD19 CAR-T in myeloma |
| [7781758](https://pubmed.ncbi.nlm.nih.gov/7781758/) | 1995 | Report | Eur J Haematol | Fludarabine in plasma cell leukaemia (no abstract available) |
| [1638466](https://pubmed.ncbi.nlm.nih.gov/1638466/) | 1992 | Review | Cancer | Early review of new agents, including a new chemotherapeutic agent, for myeloma and non-Hodgkin lymphoma |

---

<!-- review:begin au-lt-20261225-fludarabine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Fludarabine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT01117441](https://clinicaltrials.gov/study/NCT01117441) | International Collaborative Treatment Protocol For Children And Adolescents With Acute Lymphoblastic Leukemia | Phase 3 | Completed | 6136 | The Sydney Children's Hospital, Centre for Children's Cancer and Blood Disorders · The Children's Hospital at Westmead, Department of Oncology | 2010-06 – 2021-12-31 |
| [NCT03643276](https://clinicaltrials.gov/study/NCT03643276) | Treatment Protocol for Children and Adolescents With Acute Lymphoblastic Leukemia - AIEOP-BFM ALL 2017 | Phase 3 | Recruiting | 5000 | Sydney Children's Hospital · The Children's Hospital at Westmead | 2018-07-15 – 2028-07-14 |
| [NCT01949129](https://clinicaltrials.gov/study/NCT01949129) | Allogeneic Stem Cell Transplantation for Children and Adolescents With Acute Lymphoblastic Leukaemia | Phase 2/3 | Active Not Recruiting | 1800 | Children's Cancer Centre The Royal Children's Hospital · Princess Margaret Hospital for Children · Sydney Children's Hospital and 2 more site(s) | 2013-04 – 2030-06-01 |
| [NCT00281918](https://clinicaltrials.gov/study/NCT00281918) | Fludarabine and Cyclophosphamide With or Without Rituximab in Patients With Previously Untreated Chronic B-Cell Lymphocytic Leukemia | Phase 3 | Completed | 817 | Gosford Hospital · Westmead Institute for Cancer Research at Westmead Hospital · Royal Brisbane and Women's Hospital and 3 more site(s) | 2003-07 – 2011-10 |
| [NCT05257083](https://clinicaltrials.gov/study/NCT05257083) | A Study of Daratumumab, Bortezomib, Lenalidomide and Dexamethasone (DVRd) Followed by Ciltacabtagene Autoleucel Versus Daratumumab, Bortezomib, Lenali… | Phase 3 | Active Not Recruiting | 759 | Princess Alexandra Hospital · Royal Prince Alfred Hospital · Royal Brisbane and Womens Hospital and 6 more site(s) | 2023-10-10 – 2040-08 |
| [NCT07735637](https://clinicaltrials.gov/study/NCT07735637) | A Phase III, Multicentre Study to Evaluate Consolidation Treatment With AZD0120 Compared With ASCT, in Participants With Newly Diagnosed Multiple Myel… | Phase 3 | Recruiting | 750 | Research Site | 2026-09-24 – 2039-11-17 |
| [NCT07764978](https://clinicaltrials.gov/study/NCT07764978) | Study of AZD0120 in Newly Diagnosed Multiple Myeloma Ineligible for ASCT | Phase 3 | Recruiting | 750 | Research Site | 2026-06-26 – 2034-05-12 |
| [NCT04923893](https://clinicaltrials.gov/study/NCT04923893) | A Study of Bortezomib, Lenalidomide and Dexamethasone (VRd) Followed by Cilta-cel, a CAR-T Therapy Directed Against BCMA Versus VRd Followed by Lenali… | Phase 3 | Active Not Recruiting | 743 | Royal Prince Alfred Hospital · Western Sydney Local Health District · St Vincents Hospital Melbourne and 6 more site(s) | 2021-08-19 – 2036-09-22 |
| [NCT02724163](https://clinicaltrials.gov/study/NCT02724163) | International Randomised Phase III Clinical Trial in Children With Acute Myeloid Leukaemia | Phase 3 | Active Not Recruiting | 700 | Women and Children's Hospital Adelaide · Queensland Children's Hospital · Monash Children's Hospital and 5 more site(s) | 2016-04 – 2032-12 |
| [NCT00090051](https://clinicaltrials.gov/study/NCT00090051) | FCR Versus FC Alone in the Treatment of Chronic Lymphocytic Leukemia (CLL) in Relapsed Patients | Phase 3 | Completed | 552 | Concord Repatriation General Hospital; Haematology · Mater Hospital; Division of Cancer Services · Frankston Hospital; Oncology/Haematology and 1 more site(s) | 2003-07-31 – 2012-05-31 |
| [NCT07479797](https://clinicaltrials.gov/study/NCT07479797) | Study Evaluating the Efficacy of KITE-753 Versus Axicabtagene Ciloleucel in Participants With Relapsed or Refractory Large B-Cell Lymphoma After First… | Phase 3 | Active Not Recruiting | 550 | Royal Prince Alfred Hospital · Concord Repatriation General Hospital · Epworth Healthcare | 2026-05-22 – 2031-05 |
| [NCT06413498](https://clinicaltrials.gov/study/NCT06413498) | A Study Comparing Anitocabtagene Autoleucel to Standard of Care Therapy in Participants With Relapsed/ Refractory Multiple Myeloma | Phase 3 | Active Not Recruiting | 452 | Royal Prince Alfred Hospital · Royal North Shore Hospital · Royal Adelaide Hospital and 2 more site(s) | 2024-08-23 – 2031-07 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 53 record(s) found; 12 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-fludarabine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 4393F | Fludarabine Ebewe | Fludarabine | Solution for I.V. injection 50 mg fludarabine phosphate in 2 mL | Valid |
| 7233Q | Fludarabine Ebewe | Fludarabine | Solution for I.V. injection 50 mg fludarabine phosphate in 2 mL | Valid |
| 9184J | Fludara | Fludarabine | Tablet containing fludarabine phosphate 10 mg | Valid |
| 15144C | Fludarabine Phosphate Injection, USP 50 mg/2 mL (Areva, USA) | Fludarabine | Solution for I.V. injection 50 mg fludarabine phosphate in 2 mL (s19A) | No longer listed on the PBS Schedule |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The product is supplied under Section 19A, so it is imported and not a standard fully registered product.

---

<!-- review:begin au-lf-20261225-fludarabine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Fludarabine the data hold 4 PBS item(s): 3 currently listed and 1 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Solution for I.V. injection 50 mg fludarabine phosphate in 2 mL | 2 |
| Form and strength | Tablet containing fludarabine phosphate 10 mg | 1 |
| Brand listed on the PBS | Fludarabine Ebewe | 2 |
| Brand listed on the PBS | Fludara | 1 |
| Ingredient(s) | Fludarabine | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 3 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-fludarabine-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (purine nucleoside analogue) |
| Myelosuppression Risk | High (neutropenia, thrombocytopenia and anaemia are well recognised; lymphopenia is expected and is the intended effect in conditioning) |
| Emetogenicity Classification | Low to moderate |
| Monitoring Items | FBC with differential, renal function (dose adjustment is needed in renal impairment), liver function, and neurological status |
| Handling Protection | Must follow cytotoxic drug handling regulations |

Please also refer to the Product Information (PI) warnings and precautions. The compiled literature notes that high doses are associated with severe neurotoxicity, and that therapy-related myelodysplastic syndrome and acute myeloid leukaemia can follow fludarabine combination chemotherapy.

---

## Safety Considerations

- **Drug Interactions:** A search found 100 recorded interactions, and the main ones with a stated severity are:
  - **Moderate:** metronidazole, rosuvastatin, simvastatin, tinidazole
  - **Minor:** levofloxacin
  - Many others have an unknown severity (for example amphotericin B, cimetidine, famotidine, omeprazole, pantoprazole, metformin, morphine and amoxicillin).

Warnings and contraindications were not available in the compiled data. Please refer to the TGA-approved Product Information (PI) for full safety information, particularly because this is a Section 19A imported product.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
- Fludarabine has a well-established role in myeloma care as a conditioning and lymphodepleting agent (CAR-T and allogeneic transplant), supported by multiple Phase 2 trials, a completed Phase 3 trial in mixed haematological malignancies, and preclinical antimyeloma activity.
- The evidence does not support fludarabine as a standalone antimyeloma treatment, and the high TxGNN score should not be read that way.

**To proceed, the following is needed:**
- The approved indication text and the PI warnings and contraindications for ARTG 15144C, since these were missing from the compiled data
- Detailed mechanism of action data
- Myeloma-specific efficacy and safety data for fludarabine-based conditioning, as distinct from the CAR-T or transplant product being tested
- Dosing and exposure monitoring plans (fludarabine pharmacokinetics vary widely and exposure has been linked to toxicity after ide-cel), with renal function checks
- A safety monitoring plan for myelosuppression, infection risk, neurotoxicity and secondary myeloid neoplasms
- Confirmation of supply arrangements, given the Section 19A status

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: fludarabine phosphate prescribing information, Hisun Pharmaceuticals USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=291f6ee2-f5d2-ae6c-e063-6294a90a5951) |
| 2026-11-24 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 3 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 12 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

