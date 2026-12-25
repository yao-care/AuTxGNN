---
layout: default
title: Toremifene
parent: Model Prediction Only (L5)
nav_order: 740
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "Toremifene"
predicted_indications: ["HIV infectious disease"]
description: "Toremifene: predicted new indication HIV infectious disease (evidence level L5). In Australia: 1 PBS item (0 currently listed)"
---

# Toremifene
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Toremifene: HIV infectious disease
{: .text-alpha }

## One-Sentence Summary

Toremifene is a selective estrogen receptor modulator (SERM) used for hormone-dependent breast cancer.
The TxGNN model predicts it may be effective for **HIV infectious disease**, but **no clinical trials** and only **1 preclinical publication** (on a related opportunistic fungal infection, not HIV itself) support this. The prediction is model-based only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | HIV infectious disease |
| TxGNN Prediction Score | 0.9941 |
| Evidence Level | L5 |
| Australia Market Status | Not on the current PBS Schedule (1 of 1 PBS items in this data no longer listed) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 0) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for toremifene: "Toremifene is a nonsteroidal triphenylethylene derivative. Toremifene binds to estrogen receptors and may exert estrogenic, antiestrogenic, or both activities, depending upon the duration of treatment, animal species, gender, target organ, or endpoint selected." ([DailyMed: Fareston (toremifene citrate) prescribing information, Kyowa Kirin, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2cab8dd1-3a10-48e6-86ce-0e5275ed49e5), label version 2024-11-13; accessed 2026-11-19.) Toremifene is a SERM, a chlorinated tamoxifen analogue that blocks estrogen receptor signalling in breast tissue. Its efficacy in breast cancer is well established, but there is no direct mechanistic link to HIV.

The only linked paper (PMID 24520056) is a preclinical study. It reports that estrogen receptor antagonists related to tamoxifen and toremifene have antifungal activity against *Cryptococcus* and work synergistically with fluconazole.

The high TxGNN score (0.9941) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence of antiviral activity.

Related predictions in the same output show a similar pattern:
- Neither shows an effect on HIV disease.
- **Female breast carcinoma:** This is the best-supported prediction (multiple Phase 3 trials). However, it confirms existing use and is not true repurposing.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for HIV infectious disease.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [24520056](https://pubmed.ncbi.nlm.nih.gov/24520056/) | 2014 | Preclinical / in vitro | mBio | Tamoxifen and toremifene are fungicidal against *Cryptococcus* and synergise with fluconazole and amphotericin B. They act by binding EF-hand proteins. No HIV data. |

---

<!-- review:begin au-lt-20261225-toremifene-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Toremifene as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00002529](https://clinicaltrials.gov/study/NCT00002529) | Hormone Therapy and Chemotherapy in Treating Perimenopausal or Postmenopausal Women With Node-Positive Breast Cancer | Phase 3 | Completed | 452 | Newcastle Mater Misericordiae Hospital · Royal Prince Alfred Hospital, Sydney · Royal Adelaide Hospital and 2 more site(s) | 1993-05 – 2010-08 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-toremifene-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 13859K | Fareston | Toremifene | Tablet 60 mg (as citrate) | No longer listed on the PBS Schedule |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Hormonal (endocrine) therapy, a SERM. Not a conventional cytotoxic agent. |
| Myelosuppression Risk | Please refer to the Product Information (PI) warnings and precautions. Leukopenia and thrombocytopenia appear among the knowledge-graph contraindication links (see below). |
| Emetogenicity Classification | Please refer to the PI |
| Monitoring Items | Please refer to the PI. Consider baseline and periodic FBC, electrolytes (potassium, calcium) and ECG given the QT-related signals below. |
| Handling Protection | Please refer to the PI and local handling policies |

---

## Safety Considerations

Label-based warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for these.

- **Knowledge-graph contraindication links** (from the TxGNN knowledge graph, not label text): long QT syndrome, familial long QT syndrome, torsades de pointes, thrombocytopenia, potassium deficiency, hypercalcaemia, nephrocalcinosis, phosphorus metabolism disease, leukopenia and endometrial hyperplasia. QT prolongation is a recognised concern for this drug class.
- **Drug Interactions:** 100 interactions were identified, and 20 are listed in the data reviewed. The **Major** interactions among them are:
  - Dexamethasone
  - Clarithromycin
  - Levofloxacin
  - Dolasetron
  - Palonosetron
  - Picosulfuric acid
  - Polyethylene glycol (3350 with electrolytes)
  - Sodium sulfate

  Several of these are QT-prolonging agents or bowel preparations that can cause electrolyte disturbance. Moderate interactions include famotidine, cimetidine, pioglitazone, loperamide, aprepitant, bisacodyl, metreleptin, miconazole, nateglinide, lactitol and lactulose. The minor interaction listed is metronidazole.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The HIV prediction rests on a model score alone. The only linked evidence is a preclinical study on cryptococcal infection, and there are no clinical trials and no direct anti-HIV data. The QT and drug interaction profile would need careful management in people with HIV, who often take interacting antiretroviral and anti-infective agents.

**To proceed, the following is needed:**
- In vitro or in vivo evidence of anti-HIV activity (or of benefit for a defined HIV-associated condition)
- Mechanism of action data linking toremifene to HIV biology
- The approved indication text and PI safety information (warnings, contraindications) for the Australian product
- A drug interaction and QT risk assessment against common antiretroviral regimens
- These are more plausible than HIV itself.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Fareston (toremifene citrate) prescribing information, Kyowa Kirin, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2cab8dd1-3a10-48e6-86ce-0e5275ed49e5) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

