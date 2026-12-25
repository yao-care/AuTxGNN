---
layout: default
title: Sapropterin
parent: Model Prediction Only (L5)
nav_order: 659
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Sapropterin: predicted new indication Disorder of tyrosine metabolism (evidence level L5). Approved use: Phenylketonuria"
monitor_inn: "Sapropterin"
predicted_indications: ["disorder of tyrosine metabolism", "teratogenic Pierre Robin syndrome"]
---

# Sapropterin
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

## Sapropterin: From Phenylketonuria to Disorder of Tyrosine Metabolism
{: .text-alpha }

## One-Sentence Summary

Sapropterin is a synthetic form of tetrahydrobiopterin (BH4), originally used to treat phenylketonuria (PKU) and other disorders of phenylalanine metabolism.
The TxGNN model predicts it may be effective for **disorder of tyrosine metabolism**, but **no clinical trials** are registered for this term, and the **15 publications** retrieved concern PKU, the original indication, rather than a new one.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Phenylketonuria; disorder of phenylalanine metabolism (approved indication text is not listed for the ARTG entry) |
| Predicted New Indication | Disorder of tyrosine metabolism |
| TxGNN Prediction Score | 0.9989 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (11 of 11 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 11 (valid: 11) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for sapropterin: "Sapropterin dihydrochloride is a synthetic form of BH4, the cofactor for the enzyme phenylalanine hydroxylase (PAH). PAH hydroxylates Phe through an oxidative reaction to form tyrosine. In patients with PKU, PAH activity is absent or deficient." ([DailyMed: Zelvysia (sapropterin dihydrochloride) prescribing information, Aucta Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8de84882-dd24-46f2-8416-5e492d4275d1), label version 2025-04-30; accessed 2026-11-19.) Based on known information, sapropterin is a synthetic analogue of tetrahydrobiopterin (BH4), the natural cofactor of phenylalanine hydroxylase. This enzyme converts phenylalanine to tyrosine. Its efficacy in BH4-responsive PKU is established.

The link to "disorder of tyrosine metabolism" is indirect. The retrieved literature is about PKU, not primary tyrosine disorders such as tyrosinemia. The ontology appears to group PKU under tyrosine and aromatic amino acid metabolism, so the high score probably reflects the existing indication rather than a genuinely new one. This prediction should be treated with caution.

Other predictions in the list point the same way:
- **BH4-responsive hyperphenylalaninemia/PKU** and **hyperphenylalaninemia due to BH4 deficiency** are effectively on-label or very close to the original indication. They are clinical standard care rather than true repurposing.
- Lower-ranked predictions such as teratogenic Pierre Robin syndrome have no identifiable mechanistic link. Their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. This prediction has no trial or literature support.

## Clinical Trial Evidence

Currently no related clinical trials registered for disorder of tyrosine metabolism.

For context, the KAMPER registry (NCT01016392) is an observational study of long-term sapropterin safety in PKU. It is not evidence for the predicted indication.

## Literature Evidence

None of the publications below addresses primary tyrosine metabolism disorders. They concern PKU and are shown for context. No RCT of sapropterin in the predicted indication was identified.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29025426](https://pubmed.ncbi.nlm.nih.gov/29025426/) | 2017 | Guideline | Orphanet J Rare Dis | European guidelines on PKU diagnosis and treatment |
| [34784942](https://pubmed.ncbi.nlm.nih.gov/34784942/) | 2021 | Consensus statement | Orphanet J Rare Dis | Italian consensus on PKU management and pharmacological treatment |
| [39237321](https://pubmed.ncbi.nlm.nih.gov/39237321/) | 2025 | Long-term safety study | J Inherit Metab Dis | KAMPER registry final results: long-term safety of sapropterin in 576 participants with PAH deficiency |
| [35899555](https://pubmed.ncbi.nlm.nih.gov/35899555/) | 2022 | Guideline/Consensus | Turk J Pediatr | Expert recommendations on PKU diagnosis, treatment and follow-up in Turkey |
| [20738029](https://pubmed.ncbi.nlm.nih.gov/20738029/) | 2010 | Review | Prescrire Int | Sapropterin helps only a minority of PKU patients |
| [42123950](https://pubmed.ncbi.nlm.nih.gov/42123950/) | 2026 | Review | Nutrients | Nutritional and therapeutic strategies in paediatric PKU |
| [30359206](https://pubmed.ncbi.nlm.nih.gov/30359206/) | 2020 | Review | Nutr Neurosci | Dietary therapeutic approaches in PKU |
| [20123474](https://pubmed.ncbi.nlm.nih.gov/20123474/) | 2010 | Review | Mol Genet Metab | Psychosocial issues and outcomes in maternal PKU |
| [34654619](https://pubmed.ncbi.nlm.nih.gov/34654619/) | 2021 | Registry cohort | Mol Genet Metab | Natural history of PKU in the NBS-PKU Connect registry |
| [26653793](https://pubmed.ncbi.nlm.nih.gov/26653793/) | 2016 | Preclinical (mouse) | Mol Genet Metab | High-dose sapropterin improved monoamine neurotransmitter turnover in murine PKU |

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10086W | Kuvan | Sapropterin | Tablet (soluble) containing sapropterin dihydrochloride 100 mg | Valid |
| 10087X | Kuvan | Sapropterin | Tablet (soluble) containing sapropterin dihydrochloride 100 mg | Valid |
| 11676M | Kuvan | Sapropterin | Tablet (soluble) containing sapropterin dihydrochloride 100 mg | Valid |
| 11691H | Kuvan | Sapropterin | Tablet (soluble) containing sapropterin dihydrochloride 100 mg | Valid |
| 11970B | Kuvan | Sapropterin | Powder for oral solution 500 mg (as dihydrochloride) | Valid |
| 11971C | Kuvan | Sapropterin | Powder for oral solution 500 mg (as dihydrochloride) | Valid |
| 11973E | Kuvan | Sapropterin | Powder for oral solution 500 mg (as dihydrochloride) | Valid |
| 11983Q | Kuvan | Sapropterin | Powder for oral solution 500 mg (as dihydrochloride) | Valid |
| 12569M | Kuvan | Sapropterin | Tablet (soluble) containing sapropterin dihydrochloride 100 mg | Valid |
| 12570N | Kuvan | Sapropterin | Powder for oral solution 500 mg (as dihydrochloride) | Valid |
| 12579C | Kuvan | Sapropterin | Tablet (soluble) containing sapropterin dihydrochloride 100 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-sapropterin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Sapropterin the data hold 11 PBS item(s): 11 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet (soluble) containing sapropterin dihydrochloride 100 mg | 6 |
| Form and strength | Powder for oral solution 500 mg (as dihydrochloride) | 5 |
| Brand listed on the PBS | Kuvan | 11 |
| Ingredient(s) | Sapropterin | 11 |

Source: PBS Schedule items as held in the data used for this report; counted over 11 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-sapropterin-1 -->

## Safety Considerations

- **Contraindications (knowledge graph, not label text)**: neutropenia and agranulocytosis are recorded as contraindicated disease associations.
- **Drug Interactions**: 21 interactions are recorded, all Moderate. Main groups:
  - Vasodilators and nitrates: nitroglycerin, isosorbide dinitrate, isosorbide mononitrate, nitroprusside, nesiritide, hydralazine, minoxidil (oral and topical), alprostadil
  - PDE5 inhibitors: sildenafil, tadalafil, vardenafil
  - Folate-pathway antagonists: methotrexate, pemetrexed, pralatrexate, trimetrexate, trimethoprim, pyrimethamine, proguanil
  - Levodopa

Please refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The predicted new indication has no registered trials and no specific literature. The high score appears to reflect the existing PKU indication rather than a true new use. The closely related BH4-responsive PKU and BH4-deficiency hyperphenylalaninemia are better handled as on-label or established-practice uses than as repurposing candidates.

**To proceed, the following is needed:**
- Clarification of whether "disorder of tyrosine metabolism" refers to a primary tyrosine disorder (such as tyrosinemia) or is an ontology artefact of PKU
- Mechanism of action data, which were unavailable for this report
- TGA Product Information (warnings, contraindications and approved indication text) for the Kuvan ARTG entry
- Reclassification of BH4-responsive PKU and BH4-deficiency hyperphenylalaninemia as on-label indications
- Preclinical or clinical evidence specific to the predicted indication, if it is pursued

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Zelvysia (sapropterin dihydrochloride) prescribing information, Aucta Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8de84882-dd24-46f2-8416-5e492d4275d1) |
| 2026-12-25 | PBS listing facts for Australia (counted over 11 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

