---
layout: default
title: Nizatidine
parent: Model Prediction Only (L5)
nav_order: 509
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
monitor_inn: "Nizatidine"
predicted_indications: ["duodenal obstruction", "gastroduodenitis", "multiple endocrine neoplasia"]
description: "Nizatidine: predicted new indication Duodenal obstruction (evidence level L5). In Australia: 4 PBS items (4 currently listed)"
---

# Nizatidine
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

## Nizatidine: Duodenal obstruction
{: .text-alpha }

## One-Sentence Summary

Nizatidine is an H2-receptor antagonist originally used for gastric ulcer, duodenal ulcer, peptic ulcer disease and gastro-oesophageal reflux disease.
The TxGNN model predicts it may be effective for **duodenal obstruction**.
No clinical trials are registered in the data compiled for this report, but **20 publications** (including several randomised, placebo-controlled trials) support the indication.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Duodenal obstruction |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for nizatidine: "Nizatidine is a competitive, reversible inhibitor of histamine at the histamine H 2 -receptors, particularly those in the gastric parietal cells. Antisecretory Activity Effects on Acid Secretion Nizatidine significantly inhibited nocturnal gastric acid secretion for up to 12 hours." ([DailyMed: nizatidine prescribing information, Epic Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e9957997-8b85-48a0-9bb3-b878cb223236), label version 2025-01-02; accessed 2026-11-19.) Based on known pharmacology, nizatidine is an H2-receptor antagonist. It blocks histamine-driven gastric acid secretion and reduces basal, nocturnal and stimulated acid output. Acid suppression is the core mechanism behind ulcer healing.

The predicted indication overlaps almost completely with nizatidine's established uses (gastric ulcer, duodenal ulcer, peptic ulcer disease). The prediction therefore reflects consistency with existing knowledge rather than a new therapeutic direction. The literature includes randomised, placebo-controlled, multicentre trials in active duodenal ulcer and benign gastric ulcer, as well as maintenance-therapy studies.

### Other Predicted Indications (for context)

The model also produced lower-ranked predictions. Their support is much weaker:

| Predicted Indication | Score | Evidence Level | Assessment |
|------|------|------|------|
| Gastroduodenitis | 0.9958 | L3 | Studies on NSAID-induced gastroduodenal lesions; study designs unclear; Research Question |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Selected publications for active peptic ulcer disease (priority to randomised trials):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [1526089](https://pubmed.ncbi.nlm.nih.gov/1526089/) | 1992 | RCT | Clin Pharmacol Ther | Eight-week, multicentre, double-blind comparison of nizatidine 150 mg twice daily and 300 mg at bedtime versus placebo in healing active benign gastric ulcer |
| [2570656](https://pubmed.ncbi.nlm.nih.gov/2570656/) | 1989 | RCT | Clin Pharmacol Ther | Two-phase, placebo-controlled trial of nizatidine 150 mg twice daily for duodenal ulcer healing and recurrence |
| [7960687](https://pubmed.ncbi.nlm.nih.gov/7960687/) | 1994 | RCT | Isr J Med Sci | Nizatidine 300 mg nightly versus placebo for 4 weeks in 55 patients with active duodenal ulcer; healing and mucosal inflammatory mediators assessed |
| [2892259](https://pubmed.ncbi.nlm.nih.gov/2892259/) | 1987 | RCT | Scand J Gastroenterol Suppl | One-year maintenance in 513 patients with healed duodenal ulcer; 12-month recurrence 34% with nizatidine versus 64% with placebo |
| [7863254](https://pubmed.ncbi.nlm.nih.gov/7863254/) | 1994 | Open clinical study | Scand J Gastroenterol Suppl | Maintenance nizatidine in healed duodenal ulcer, with quality-of-life assessment |
| [2905640](https://pubmed.ncbi.nlm.nih.gov/2905640/) | 1988 | Review | Drugs | Pharmacodynamic and pharmacokinetic properties and therapeutic use in peptic ulcer disease |
| [2184124](https://pubmed.ncbi.nlm.nih.gov/2184124/) | 1990 | Review | Gastroenterol Clin North Am | Overview of medical therapy of peptic ulcer disease; nizatidine is safe and effective but has no new properties of clinical importance |
| [2892253](https://pubmed.ncbi.nlm.nih.gov/2892253/) | 1987 | Safety summary | Scand J Gastroenterol Suppl | Safety assessment in about 3,800 nizatidine-treated individuals in US and European trials |
| [1355465](https://pubmed.ncbi.nlm.nih.gov/1355465/) | 1992 | Review | Gastroenterol Clin North Am | Control of gastric acid secretion by H2-receptor antagonists and H+/K+-ATPase inhibitors |
| [26883979](https://pubmed.ncbi.nlm.nih.gov/26883979/) | 2016 | Preclinical (rat) | Life Sci | Gastroprotective effects of several H2 antagonists on ibuprofen-induced gastric ulcer |

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1504E | Tazac | Nizatidine | Capsule 300 mg | Valid |
| 1505F | Tazac | Nizatidine | Capsule 150 mg | Valid |
| 14306Y | Tazac | Nizatidine | Capsule 150 mg | Valid |
| 14372K | Tazac | Nizatidine | Capsule 300 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-nizatidine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Nizatidine the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Capsule 150 mg | 2 |
| Form and strength | Capsule 300 mg | 2 |
| Brand listed on the PBS | Tazac | 4 |
| Ingredient(s) | Nizatidine | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-nizatidine-1 -->

## Safety Considerations

- **Contraindication signals from the knowledge graph** (not label text): liver disease, gallbladder disease, impaired renal function, and gastric cancer/neoplasm (including diffuse gastric adenocarcinoma and linitis plastica). These should be checked against the TGA Product Information.
- **Drug interactions** (100 interactions recorded; examples shown):
  - Major: atazanavir, dasatinib
  - Moderate: acalabrutinib, bosutinib, brigatinib, cefditoren, cefpodoxime, cefuroxime, ceritinib, chlorpropamide, dabrafenib, dacomitinib
  - Minor: ketorolac, ibuprofen, diclofenac, alendronic acid, axitinib, cyanocobalamin, magnesium oxide, oxaprozin

  Many of the major and moderate interactions probably reflect reduced absorption of drugs that need an acidic gastric environment (for example some kinase inhibitors, atazanavir and some cephalosporins). This is an inference, not stated in the data.
- A published safety review reports that long-term low-dose H2-antagonist maintenance appears safe over several years (PMID 1679672).

Warnings and contraindications from the approved label were not available. Please refer to the TGA-approved Product Information (PI) for complete safety information.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
The evidence is literature-based only; no registered trials were supplied, and most of the studies date from the 1980s and 1990s. The other predictions are indirect or unsupported and should be held.

**To proceed, the following is needed:**
- The TGA-approved Product Information for Tazac, including approved indications, warnings and contraindications (the label review was a blocking data gap)
- Mechanism of action data from DrugBank
- Confirmation of the ARTG-approved indications against the predicted indication
- Comparison with current guidelines, as PPIs are generally preferred for many acid-related conditions
- A review of the interaction list, particularly for drugs that need gastric acid for absorption

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: nizatidine prescribing information, Epic Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e9957997-8b85-48a0-9bb3-b878cb223236) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

