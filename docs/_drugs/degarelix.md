---
layout: default
title: Degarelix
parent: Model Prediction Only (L5)
nav_order: 206
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Degarelix: predicted new indication hypertrichosis (disease) (evidence level L5). Approved use: Not available in the data compiled for this report"
monitor_inn: "Degarelix"
predicted_indications: ["hypertrichosis (disease)", "Ambras type hypertrichosis universalis congenita", "syndrome with a Dandy-Walker malformation as major feature", "malformation syndrome with odontal and/or periodontal component", "isolated genetic hair shaft abnormality", "allergic urticaria", "cold urticaria", "familial male-limited precocious puberty", "centra precocious puberty 1", "familial isolated trichomegaly"]
---

# Degarelix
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

## Degarelix: From Prostate Cancer to Hypertrichosis (disease)
{: .text-alpha }

## One-Sentence Summary

Degarelix is a GnRH receptor antagonist marketed in Australia as Firmagon (80 mg and 120 mg powder for injection). The data compiled for this report did not include an approved indication text for it. The TxGNN model predicts it may be effective for **hypertrichosis**, but there are **0 clinical trials** and **0 publications** supporting this direction, and the mechanistic rationale is weak.

<!-- review:begin au-lic-20261124b-degarelix-1 -->

> **Review correction (2026-11-24)**: Originally stated: "marketed in Australia as Firmagon 80 mg." Corrected: the earlier wording described the strengths of only the PBS items originally collected for this page. The current PBS items for this ingredient include other strengths (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-degarelix-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the data compiled for this report (the ARTG entry has no indication text) |
| Predicted New Indication | Hypertrichosis |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for degarelix: "Degarelix is a GnRH receptor antagonist. It binds reversibly to the pituitary GnRH receptors, thereby reducing the release of gonadotropins and consequently testosterone." ([DailyMed: Firmagon (degarelix) prescribing information, Ferring Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ab11dd8a-0fd9-4013-89ab-e114557c7e4b), label version 2024-01-30; accessed 2026-11-19.) Degarelix is a GnRH receptor antagonist. It suppresses LH and FSH and, as a result, testosterone and downstream androgens.

Hypertrichosis is generally not androgen-dependent (unlike hirsutism), so the link to androgen suppression is weak. The very high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, and there is no supporting trial or literature evidence. Hypertrichosis is also a recognised adverse effect of some drugs, and no data suggest degarelix would treat it.

The other top-ranked predictions are similarly poorly supported. They include Ambras-type hypertrichosis, Dandy-Walker malformation syndromes, malformation syndromes with dental involvement, isolated hair shaft abnormalities, allergic and cold urticaria, and familial isolated trichomegaly. They are mostly genetic or developmental conditions with no plausible GnRH-related mechanism, and the scores likely reflect network proximity rather than a real therapeutic link.

Two lower-ranked predictions are mechanistically closer to degarelix's axis but still lack clinical evidence:
- **Central precocious puberty:** GnRH antagonism is plausible and GnRH agonists are standard of care. Degarelix has no paediatric trials and requires depot injections with notable injection-site reactions.
- **Familial male-limited precocious puberty:** This is driven by activating LHCGR mutations downstream of the pituitary, so GnRH blockade would not be expected to control it.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2784M | Firmagon 80mg | Degarelix | Powder for injection 80 mg (as acetate), injection set | Valid |
| 2785N | Firmagon 120mg | Degarelix | Powder for injection 120 mg (as acetate), 2, injection set | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-degarelix-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Degarelix the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Powder for injection 80 mg (as acetate), injection set | 1 |
| Form and strength | Powder for injection 120 mg (as acetate), 2, injection set | 1 |
| Brand listed on the PBS | Firmagon 80mg | 1 |
| Brand listed on the PBS | Firmagon 120mg | 1 |
| Ingredient(s) | Degarelix | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-degarelix-1 -->

## Cytotoxicity

Degarelix is a hormonal agent, not a conventional cytotoxic, and the data compiled for this report did not classify it as antineoplastic. This section is therefore omitted.

---

## Safety Considerations

- **Contraindications (associations, not label text):** long QT syndrome, familial long QT syndrome, torsades de pointes, liver disease, gallbladder disease, potassium deficiency disease.
- **Drug Interactions:** 100 interactions were identified in total. The first 20 returned include:
  - **Major:** cisapride, dolasetron.
  - **Moderate:** famotidine, loperamide, bisacodyl, clarithromycin, picosulfuric acid, polyethylene glycol (3350 with electrolytes), castor oil, glycerin, granisetron, lactitol, lactulose, levofloxacin, magnesium citrate, magnesium hydroxide, mineral oil, ondansetron, palonosetron.
  - **Minor:** metronidazole.
  - Many of these are QT-prolonging or electrolyte-disturbing agents, which is consistent with the QT-related contraindication signals above.

Label warnings and contraindications were not available. Please refer to the TGA-approved Product Information (PI) for full safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score. There are no clinical trials or publications, and the mechanism does not support efficacy in hypertrichosis, which is generally not androgen-driven.

**To proceed, the following is needed:**
- Approved indication text and PI warnings and contraindications from the TGA/ARTG record
- Detailed mechanism of action data
- Any preclinical or clinical evidence linking GnRH antagonism to hypertrichosis
- If a more plausible candidate is pursued (e.g. central precocious puberty), a paediatric safety and feasibility assessment first

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Firmagon (degarelix) prescribing information, Ferring Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ab11dd8a-0fd9-4013-89ab-e114557c7e4b) |
| 2026-11-24 | Corrected: strengths updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

