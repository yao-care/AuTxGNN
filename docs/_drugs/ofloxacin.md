---
layout: default
title: Ofloxacin
parent: Model Prediction Only (L5)
nav_order: 520
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Ofloxacin: predicted new indication Polyclonal hyperviscosity syndrome (evidence level L5). Approved use: Typhoid fever, salmonellosis, urinary tract infection, bronchitis…"
monitor_inn: "Ofloxacin"
predicted_indications: ["polyclonal hyperviscosity syndrome", "hyperamylasemia", "congenital analbuminemia", "blood group incompatibility", "premalignant hematological system disease", "monoclonal gammopathy", "hematological disease associated with an acquired peripheral neuropathy", "septicemic plague", "congenital hematological disorder", "punctate epithelial keratoconjunctivitis"]
---

# Ofloxacin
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

## Ofloxacin: From Bacterial Infections to Polyclonal Hyperviscosity Syndrome
{: .text-alpha }

## One-Sentence Summary

Ofloxacin is a fluoroquinolone antibacterial, originally used for infections such as typhoid fever, urinary tract infection, bronchitis and bacterial pneumonia.
The TxGNN model predicts it may be effective for **polyclonal hyperviscosity syndrome**, but there are **0 clinical trials** and **0 publications** supporting this prediction. It is a model-only prediction with no mechanistic rationale.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Typhoid fever, salmonellosis, urinary tract infection, bronchitis, bacterial pneumonia and other bacterial infections (the ARTG entry does not state an approved indication) |
| Predicted New Indication | Polyclonal hyperviscosity syndrome |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for ofloxacin: "Ofloxacin exerts its antibacterial activity by inhibiting DNA gyrase, a bacterial topoisomerase. DNA gyrase is an essential enzyme which controls DNA topology and assists in DNA replication, repair, deactivation, and transcription." ([DailyMed: Ofloxacin Otic (ofloxacin) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=42366170-e536-46a1-9735-d76e5820a9de), label version 2026-10-23; accessed 2026-11-19.) Ofloxacin is a fluoroquinolone, a class that inhibits bacterial DNA gyrase and topoisomerase IV, and its efficacy in bacterial infections is well established.

Polyclonal hyperviscosity syndrome is a plasma protein/immunoglobulin disorder, and there is no plausible link between antibacterial DNA gyrase inhibition and this condition. The high score from the TxGNN model (deep learning) may reflect similarities the model learned between related diseases, not biological evidence. This prediction is not considered reasonable on current evidence.

**Other predictions reviewed**

Nine other predictions were reviewed. Most are also model-only (L5) with no mechanistic link: hyperamylasemia, congenital analbuminemia, blood group incompatibility, premalignant haematological disease, monoclonal gammopathy, a haematological disease associated with acquired peripheral neuropathy, and congenital haematological disorder. For the neuropathy-related prediction, fluoroquinolones are themselves associated with peripheral neuropathy, which argues against use.

Two predictions have somewhat more substance:

- **Septicaemic plague (rank 8, L4):** This is biologically plausible. *Yersinia pestis* is highly susceptible to ofloxacin in vitro, and mouse and primate models show benefit for prophylaxis and treatment. However, no human trials were identified, and this is better viewed as an extension of ofloxacin's antibacterial spectrum than true repurposing.
- **Punctate epithelial keratoconjunctivitis (rank 10, L4):** Ofloxacin is available as an ophthalmic antibacterial, so a loose link exists if a bacterial component is present. The only retrieved paper is a case report on a vernal shield ulcer healed by surgical debridement, which does not support ofloxacin efficacy. The condition is often viral or inflammatory.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

For the top-ranked prediction (polyclonal hyperviscosity syndrome), currently no related literature available.

Literature for the other predictions is limited and indirect. The most relevant items are for septicaemic plague:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [16127904](https://pubmed.ncbi.nlm.nih.gov/16127904/) | 2002 | Animal study | Antibiot Khimioter | Ofloxacin was effective in experimental plague prophylaxis and treatment in mice; efficacy was lower against strains lacking fraction I and mouse toxin |
| [8203841](https://pubmed.ncbi.nlm.nih.gov/8203841/) | 1994 | Animal study | Antimicrob Agents Chemother | Ofloxacin and other antibiotics compared with streptomycin in a murine *Y. pestis* systemic infection model |
| [9517950](https://pubmed.ncbi.nlm.nih.gov/9517950/) | 1998 | Animal study | Antimicrob Agents Chemother | Mouse model of pneumonic plague used to compare antibiotic treatments with streptomycin |
| [11871319](https://pubmed.ncbi.nlm.nih.gov/11871319/) | 2001 | Animal study | Antibiot Khimioter | Primate model of bubonic plague developed to evaluate antibacterial efficacy |
| [10987101](https://pubmed.ncbi.nlm.nih.gov/10987101/) | 2000 | Animal study | Antibiot Khimioter | Combined fluoroquinolone and specific plague prevention evaluated in mice; fluoroquinolones, including ofloxacin, interfered with post-vaccine immunity |
| [8540736](https://pubmed.ncbi.nlm.nih.gov/8540736/) | 1995 | In vitro | Antimicrob Agents Chemother | Ofloxacin was highly active against 78 *Y. pestis* strains (ceftriaxone and ciprofloxacin most active) |
| [8913481](https://pubmed.ncbi.nlm.nih.gov/8913481/) | 1996 | In vitro | Antimicrob Agents Chemother | Ofloxacin was highly active against 100 human *Y. pestis* isolates (MIC90 <0.03 µg/mL) |
| [11858365](https://pubmed.ncbi.nlm.nih.gov/11858365/) | 2002 | Case report | Joint Bone Spine | *S. lugdunensis* discitis in a patient with multiple myeloma treated with ofloxacin and pristinamycin; unrelated to treating monoclonal gammopathy |
| [16670489](https://pubmed.ncbi.nlm.nih.gov/16670489/) | 2006 | Case report | Cornea | Vernal shield ulcer healed after surgical debridement; does not establish ofloxacin efficacy |

<!-- review:begin au-lt-20261225-ofloxacin-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Ofloxacin as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02735707](https://clinicaltrials.gov/study/NCT02735707) | Randomized, Embedded, Multifactorial Adaptive Platform Trial for Community- Acquired Pneumonia | Phase 3 | Recruiting | 20000 | Canberra Hospital · Bankstown-Lidcombe Hospital · Blacktown Hospital and 56 more site(s) | 2016-04-11 – 2029-02 |
| [NCT04682288](https://clinicaltrials.gov/study/NCT04682288) | Levofloxacin Ocular Implant for Ocular Surgery | Phase 1 | Completed | 5 | Melbourne Eye Specialists | 2021-01-04 – 2021-10-14 |
| [NCT05441930](https://clinicaltrials.gov/study/NCT05441930) | A Study of Levofloxacin Ocular Implant in Patients Undergoing Routine Bilateral Cataract Surgery | Phase 1 | Withdrawn | 0 | Melbourne Eye Specialists | 2023-06-23 – 2024-03-14 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-ofloxacin-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 5567B | Ocuflox | Ofloxacin | Eye drops 3 mg per mL, 5 mL | Valid |
| 8383F | Ocuflox | Ofloxacin | Eye drops 3 mg per mL, 5 mL | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the table above are ophthalmic formulations; the table shows the current PBS Schedule status of each. Its route is unlikely to suit a systemic condition such as polyclonal hyperviscosity syndrome.

<!-- review:begin au-lic-20261117-ofloxacin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The only listed product is an ophthalmic formulation." Corrected: the earlier wording counted only the PBS items originally collected for this page. The data now include the current PBS items for this ingredient (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-ofloxacin-1 -->

<!-- review:begin au-lf-20261225-ofloxacin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Ofloxacin the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Eye drops 3 mg per mL, 5 mL | 2 |
| Brand listed on the PBS | Ocuflox | 2 |
| Ingredient(s) | Ofloxacin | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-ofloxacin-1 -->

## Safety Considerations

**Contraindications flagged in the knowledge graph (not label text)**

The TxGNN knowledge graph links ofloxacin to many contraindicated conditions. The main groups are:

- **Cardiac:** long QT syndrome (including familial), torsades de pointes
- **Neurological and neuromuscular:** epilepsy, myasthenia gravis, peripheral neuropathy and other peripheral nervous system disease
- **Liver and kidney:** liver failure, liver disease, drug-induced liver injury, kidney disease, impaired renal function
- **Musculoskeletal:** tendinitis, periarthritis, rhabdomyolysis
- **Metabolic:** diabetes mellitus, diabetic ketoacidosis, potassium deficiency
- **Haematological:** thrombocytopenia, anaemia, leukopenia
- **Gastrointestinal:** *Clostridium difficile* colitis

**Drug Interactions**

Interaction screening returned 100 interactions. Examples of those classed as **Major** are:

- Corticosteroids: hydrocortisone, dexamethasone, betamethasone and triamcinolone
- Bupropion
- Chlorpropamide

Examples of those classed as **Moderate** include:

- Antidiabetic agents: metformin, pioglitazone, acarbose, canagliflozin, alogliptin and albiglutide
- Famotidine
- Loperamide
- Acetylsalicylic acid
- Calcium and potassium salts

For ofloxacin, the corticosteroid combinations raise tendon-injury concerns, and the antidiabetic combinations raise concerns about blood glucose disturbance.

Please also refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction is supported only by a score from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence. There are no trials or literature, and no plausible mechanism links an antibacterial DNA gyrase inhibitor to a plasma protein disorder. The only locally registered product is an eye drop, and the safety profile includes numerous flagged contraindications.

**To proceed, the following is needed:**
- Mechanism of action data and a credible biological rationale for polyclonal hyperviscosity syndrome
- Any preclinical or clinical evidence for the predicted indication
- The TGA Product Information, including warnings and contraindications, to support safety screening
- If pursuing a more plausible direction, such as plague, a review of existing guidelines and human data, noting that this is an antibacterial spectrum extension and not true repurposing

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: PBS item count updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ofloxacin Otic (ofloxacin) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=42366170-e536-46a1-9735-d76e5820a9de) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

