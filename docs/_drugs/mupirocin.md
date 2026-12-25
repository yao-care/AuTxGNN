---
layout: default
title: Mupirocin
parent: Model Prediction Only (L5)
nav_order: 490
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "Mupirocin"
predicted_indications: ["pleural empyema (disease)", "punctate epithelial keratoconjunctivitis"]
description: "Mupirocin: predicted new indication Pleural empyema (disease) (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Mupirocin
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

## Mupirocin: Pleural empyema (disease)
{: .text-alpha }

## One-Sentence Summary

Mupirocin is a topical antibiotic originally used to treat impetigo, including bullous impetigo.
The TxGNN model predicts it may be useful for **Pleural Empyema**, with **no registered clinical trials** and **13 publications** (mostly epidemiology and case reports, plus one retrospective cohort study) supporting this direction.

> **Note on indication selection:** The top-ranked TxGNN prediction (pleural empyema, score 0.9949) has no supporting evidence and a weak biological rationale for a topical agent. This report therefore focuses on the best-supported prediction, SSSS (rank 9), and summarises the other predictions briefly.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pleural empyema (disease) |
| TxGNN Prediction Score | 0.9949 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for mupirocin: "Mupirocin is an RNA synthetase inhibitor antibacterial. […] Mupirocin inhibits bacterial protein synthesis by reversibly and specifically binding to bacterial isoleucyl-transfer RNA (tRNA) synthetase. Mupirocin is bactericidal at concentrations achieved by topical administration." ([DailyMed: Pirnuo (mupirocin) prescribing information, Glenmark Pharmaceuticals Inc., USA](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=89c43f7b-1a88-45bf-a356-07518d4e7870), label version 2020-03-20; accessed 2026-11-19.) From general pharmacology, mupirocin inhibits bacterial isoleucyl-tRNA synthetase and is active against *Staphylococcus aureus*, including many methicillin-susceptible strains.

SSSS is caused by exfoliative toxins produced by *S. aureus*. It is closely related to bullous impetigo, which is also toxin-mediated and caused by the same organism. Because mupirocin is already used for bullous impetigo, its use as a topical adjunct in SSSS is biologically plausible.

There are important limits. Mupirocin does not neutralise the toxin and cannot replace systemic antibiotics in SSSS. Resistance is also a concern: Greek studies (PMID 30418106, 28592549) describe emerging mupirocin- and fusidic acid-resistant *S. aureus* clones, including an ST121 clone causing SSSS.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

No RCTs were found. The most relevant publications are listed below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [37404367](https://pubmed.ncbi.nlm.nih.gov/37404367/) | 2023 | Retrospective cohort | Clin Cosmet Investig Dermatol | Compared treatment duration, influencing factors and costs among different IV antibiotics combined with 2% mupirocin ointment in paediatric SSSS |
| [15482208](https://pubmed.ncbi.nlm.nih.gov/15482208/) | 2004 | Review | Expert Rev Anti Infect Ther | Treatment of bullous impetigo and SSSS in infants; bullous impetigo and SSSS lie on the same toxin-mediated spectrum |
| [8435912](https://pubmed.ncbi.nlm.nih.gov/8435912/) | 1993 | Review | Dermatol Clin | Staphylococcal control in skin disease; topical mupirocin described as a valuable addition for impetigo |
| [35901469](https://pubmed.ncbi.nlm.nih.gov/35901469/) | 2022 | Case report series | Adv Neonatal Care | SSSS identification and wound care in neonates with MSSA |
| [30418106](https://pubmed.ncbi.nlm.nih.gov/30418106/) | 2019 | Epidemiology | J Med Microbiol | SSSS increase linked to a mupirocin- and fusidic acid-resistant MSSA clone (ST121) |
| [28592549](https://pubmed.ncbi.nlm.nih.gov/28592549/) | 2017 | Epidemiology | J Clin Microbiol | Emergence of a mupirocin- and fusidic acid-resistant *S. aureus* clone causing mainly skin infections |
| [31725120](https://pubmed.ncbi.nlm.nih.gov/31725120/) | 2020 | Epidemiology/Cohort | Pediatr Infect Dis J | Increasing SSSS cases caused by ST121 in Houston, Texas |
| [42509990](https://pubmed.ncbi.nlm.nih.gov/42509990/) | 2026 | Retrospective cohort | Children (Basel) | 11-year review of paediatric SSSS: epidemiology, microbiology, management and resistance |
| [16009455](https://pubmed.ncbi.nlm.nih.gov/16009455/) | 2005 | Outbreak investigation | J Hosp Infect | Nosocomial SSSS outbreak in neonates and its control |
| [27047925](https://pubmed.ncbi.nlm.nih.gov/27047925/) | 2014 | Case report | Dermatopathology (Basel) | SSSS in an adult receiving chemotherapy |

---

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 4348W | Bactroban | Mupirocin | Cream 20 mg (as calcium) per g, 15 g | Valid |
| 4350Y | Bactroban | Mupirocin | Ointment 20 mg per g, 15 g | Valid |
| 9440W | Bactroban | Mupirocin | Nasal ointment 20 mg (as calcium) per g, 3 g | Valid |
| 11822F | Mupirocin Nasal (Medsurge) | Mupirocin | Nasal ointment 20 mg (as calcium) per g, 5 g | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The PBS items in the data compiled for this report are nasal ointments and Bactroban skin cream and ointment (20 mg per g, 2%), so a skin formulation like the one used in the SSSS literature appears in these data; compatibility with the predicted indication has not been assessed.

<!-- review:begin au-lic-20261117-mupirocin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The single registered product is a nasal ointment. This is a different formulation from the skin ointment used in the SSSS literature (2% mupirocin), so route and formulation compatibility with the predicted indication is unconfirmed." Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Updated 2026-12-01: fixed PBS item counts and statuses were removed; the Quick Overview and the PBS item table under Australia Market Information show the current state. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-mupirocin-1 -->

---

<!-- review:begin au-lf-20261225-mupirocin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Mupirocin the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Nasal ointment 20 mg (as calcium) per g, 5 g | 1 |
| Form and strength | Cream 20 mg (as calcium) per g, 15 g | 1 |
| Form and strength | Ointment 20 mg per g, 15 g | 1 |
| Form and strength | Nasal ointment 20 mg (as calcium) per g, 3 g | 1 |
| Brand listed on the PBS | Bactroban | 3 |
| Brand listed on the PBS | Mupirocin Nasal (Medsurge) | 1 |
| Ingredient(s) | Mupirocin | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-mupirocin-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signal:** dermatitis is listed as a contraindicated condition in the TxGNN knowledge graph. This is not label text and should be verified against the Product Information.
- **Drug interactions:** The interaction query returned 100 records, all with an unclassified severity level, so no clinically meaningful interaction can be highlighted. Examples include calcitriol, clotrimazole, morphine, metformin, omeprazole and vancomycin.
- **Resistance:** Mupirocin-resistant *S. aureus* has been reported in SSSS-related literature (see above).
- **Ocular use:** An in vitro study (PMID 8222720) raised a corneal epithelial toxicity concern, which is relevant to any ocular use.

For other warnings and contraindications, please refer to the TGA-approved Product Information (PI).

---

## Other Predicted Indications (Summary)

| Rank | Predicted Indication | Score | Evidence Level | Comment |
|---|---|---|---|---|
| 1 | Pleural empyema | 0.9949 | L5 | Prediction only; topical agent has no meaningful pleural exposure |
| 2 | Punctate epithelial keratoconjunctivitis | 0.9910 | L5 | Often viral or non-infectious; no evidence |

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails** (for SSSS only; all other predictions: Hold)

**Rationale:**
SSSS shares its toxin-mediated, *S. aureus*-driven pathophysiology with bullous impetigo, an original indication, and observational data support topical mupirocin as an adjunct to systemic antibiotics. The evidence is limited to observational studies and case reports (L3), so use should stay adjunctive and not a stand-alone treatment.

**To proceed, the following is needed:**
- Product Information warnings and contraindications (the package insert data were not available, which blocks formal safety screening)
- Mechanism of action data confirmed from DrugBank
- Confirmation of the approved indication text and of formulation suitability (the PBS items are nasal ointments and a skin cream and ointment)
- Prospective or comparative studies of topical mupirocin as an adjunct in SSSS
- Local Australian *S. aureus* mupirocin resistance surveillance data
- Review of the dermatitis contraindication signal against the PI

<!-- review:begin au-lic-20261124b-mupirocin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "(the only ARTG entry is a nasal ointment)" Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-mupirocin-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Corrected: dosage forms updated to the current PBS Schedule | Corrected (revised 2026-12-01; earlier version kept in the record) | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Pirnuo (mupirocin) prescribing information, Glenmark Pharmaceuticals Inc., USA](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=89c43f7b-1a88-45bf-a356-07518d4e7870) |
| 2026-11-24 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

