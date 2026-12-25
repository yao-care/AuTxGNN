---
layout: default
title: Griseofulvin
parent: Model Prediction Only (L5)
nav_order: 346
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
monitor_inn: "Griseofulvin"
predicted_indications: ["myiasis", "wound myiasis", "creeping myiasis", "furuncular myiasis", "echinococcus granulosus infectious disease"]
description: "Griseofulvin: predicted new indication Myiasis (evidence level L5). In Australia: 2 PBS items (2 currently listed)"
---

# Griseofulvin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Griseofulvin: Myiasis
{: .text-alpha }

## One-Sentence Summary

Griseofulvin is an oral antifungal originally used for dermatophyte infections of the skin, hair and nails, such as tinea pedis, tinea corporis, tinea unguium and tinea barbae.
The TxGNN model predicts it may be effective for **myiasis** (a fly larvae infestation), but **no clinical trials and no publications** currently support this prediction.
This is a model-only signal with no demonstrated mechanistic basis, so it should be treated as a hypothesis rather than a lead.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Myiasis |
| TxGNN Prediction Score | 0.9941 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (2 of 2 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for griseofulvin: "The mechanism of griseofulvin consists of binding microtubular proteins, which are required for mitosis. […] The mechanism of griseofulvin consists of binding microtubular proteins, which are required for mitosis. Activity In Vivo Griseofulvin may be active against most strains of the following dermatophytes as described in the INDICATIONS AND USAGE section: Epidermophyton floccosum, Microsporum audouinii, Microsporum canis, Microsporum gypseum, Trichophyton crateriformis, Trichophyton gallinae, Trichophyton interdigitalis, Trichophyton megnini, Trichophyton mentagrophytes, Trichophyton rubrum, Trichophyton sulphureum, Trichophyton schoenleini, Trichophyton tonsurans and Trichophyton verrucosum." ([DailyMed: griseofulvin prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98829d90-b289-4bec-a625-7af412a5cb2d), label version 2025-05-14; accessed 2026-11-19.) Based on known information, griseofulvin is an oral antifungal that disrupts fungal microtubules and mitosis, and it is deposited in keratinised tissue. Its efficacy in dermatophyte infections is well established.

For myiasis, however, no plausible mechanistic link can be established. Myiasis is an infestation of tissue by fly larvae (dipterans), not a fungal disease. Griseofulvin has no known antiparasitic or insecticidal activity. Standard management relies on removal of the larvae, not on an antifungal. The high score (0.9941) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The same applies to the other top-ranked predictions (wound myiasis, creeping myiasis, furuncular myiasis, toxoplasmosis and Bacteroidaceae infection), which have no trials, no literature and no credible mechanism.

Among lower-ranked predictions, **cutaneous candidiasis** is biologically closer because it is fungal. Griseofulvin is generally not effective against *Candida*. The retrieved literature for this indication is indirect.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for myiasis.

For context, the literature retrieved for the lower-ranked prediction of cutaneous candidiasis (20 records, 10 shown) was indirect. It consists mainly of reviews of superficial fungal infections and other antifungals (terbinafine, itraconazole, ketoconazole, tolnaftate), with griseofulvin mentioned as a comparator or a treatment for tinea capitis. It does not show that griseofulvin treats candidiasis.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [8763460](https://pubmed.ncbi.nlm.nih.gov/8763460/) | 1996 | Review | Br J Dermatol | Cutaneous mycoses in children; griseofulvin has been the main treatment in children but is only fungistatic, may cause interactions and needs prolonged dosing |
| [15571501](https://pubmed.ncbi.nlm.nih.gov/15571501/) | 2004 | Review | Dermatol Ther | Therapy of superficial fungal infections; onychomycosis often needs systemic griseofulvin, itraconazole or terbinafine |
| [34898894](https://pubmed.ncbi.nlm.nih.gov/34898894/) | 2021 | Review | J Obstet Gynaecol India | Risks and precautions of common antifungal drugs in pregnancy |
| [10439936](https://pubmed.ncbi.nlm.nih.gov/10439936/) | 1999 | Review | Drugs | Terbinafine in superficial mycoses; mycological cure above 80% in dermatophyte infections |
| [1372222](https://pubmed.ncbi.nlm.nih.gov/1372222/) | 1992 | Review | Drugs | Terbinafine pharmacology and efficacy in tinea corporis, cruris and pedis |
| [8706596](https://pubmed.ncbi.nlm.nih.gov/8706596/) | 1996 | Review | Drugs | Itraconazole in superficial fungal infections, including dermatophytosis and vaginal candidiasis |
| [8077517](https://pubmed.ncbi.nlm.nih.gov/8077517/) | 1994 | Review | J Am Acad Dermatol | Treatment of tropical mycoses (retrieved for the blastomycosis prediction); general, not griseofulvin-specific |

---

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1460W | Grisovin | Griseofulvin | Tablet 125 mg | Valid |
| 2982Y | Grisovin 500 | Griseofulvin | Tablet 500 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-griseofulvin-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Griseofulvin the data hold 2 PBS item(s): 2 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 125 mg | 1 |
| Form and strength | Tablet 500 mg | 1 |
| Brand listed on the PBS | Grisovin | 1 |
| Brand listed on the PBS | Grisovin 500 | 1 |
| Ingredient(s) | Griseofulvin | 2 |

Source: PBS Schedule items as held in the data used for this report; counted over 2 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-griseofulvin-1 -->

## Safety Considerations

No product-label warnings or contraindications were available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for full safety information.

**Contraindication signals from the knowledge graph** (these are not label text and need verification against the PI):
- Liver failure
- Porphyria (including inherited porphyria and other porphyrin metabolism disorders)
- Systemic lupus erythematosus (including the paediatric form)
- Substance abuse/dependence
- Neutropenia and agranulocytosis (including congenital and idiopathic forms)

**Drug interactions** (100 interactions were identified; examples are below, with the most frequent level being Moderate):
- **Anticoagulants and antiplatelets:** warfarin, apixaban, rivaroxaban, dicoumarol, ticagrelor (Moderate); acetylsalicylic acid (Minor)
- **Antidiabetic agents:** saxagliptin, linagliptin, repaglinide (Moderate); liraglutide (Minor)
- **Antiemetics:** aprepitant, rolapitant (Moderate)
- **Antimalarials and antiparasitics:** artemether, mefloquine, praziquantel (Moderate)
- **Others:** eliglustat, naloxegol, nitisinone, macimorelin, fostamatinib (Moderate)

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The myiasis prediction is a computational output only (evidence level L5). There are no registered trials, no supporting literature, and no biologically plausible mechanism linking an antifungal to fly larvae infestation. The knowledge-graph contraindication signals (hepatic, haematological and porphyria-related) and the large number of interactions add risk without any demonstrated benefit.

**To proceed, the following is needed:**
- A credible mechanistic or preclinical rationale for activity against dipteran larvae (none currently exists)
- Mechanism of action data for griseofulvin from DrugBank
- The TGA Product Information (warnings, contraindications and approved indication text), as this was not available for the Australian listing
- If a repurposing direction is still wanted, consider a review of the fungal prediction instead (cutaneous candidiasis). It has a more plausible biological basis but still needs direct comparative evidence, since standard therapies (azoles, nystatin, terbinafine, itraconazole) are already established.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: griseofulvin prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98829d90-b289-4bec-a625-7af412a5cb2d) |
| 2026-12-25 | PBS listing facts for Australia (counted over 2 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

