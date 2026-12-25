---
layout: default
title: Sulfasalazine
parent: Model Prediction Only (L5)
nav_order: 691
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-24
description: "Sulfasalazine: predicted new indication Brachydactyly-syndactyly syndrome (evidence level L5). Approved use: Rheumatoid arthritis, ulcerative colitis, inflammatory bowel disease…"
monitor_inn: "Sulfasalazine"
predicted_indications: ["brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "congenital hypotrichosis with juvenile macular dystrophy", "osteoarthritis", "WHIM syndrome", "acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis"]
---

# Sulfasalazine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Sulfasalazine: From Rheumatoid Arthritis and Inflammatory Bowel Disease to Brachydactyly-Syndactyly Syndrome
{: .text-alpha }

## One-Sentence Summary

Sulfasalazine is an anti-inflammatory drug originally used for rheumatoid arthritis, ulcerative colitis and other inflammatory bowel and joint diseases.
The TxGNN model gives its highest-ranked prediction as **brachydactyly-syndactyly syndrome**, a rare congenital limb malformation, but there are **no clinical trials and no publications** supporting this prediction.
It is a purely computational result, and the most biologically plausible candidate in the top 10 is **osteoarthritis**, supported only by preclinical data.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Rheumatoid arthritis, ulcerative colitis, inflammatory bowel disease, juvenile idiopathic arthritis, spondyloarthropathy (the ARTG entry lists no approved indication text) |
| Predicted New Indication | Brachydactyly-syndactyly syndrome |
| TxGNN Prediction Score | 0.9994 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (4 of 4 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for sulfasalazine: "The mode of action of sulfasalazine (SSZ) or its metabolites, 5-aminosalicylic acid (5-ASA) and sulfapyridine (SP), may be related to the anti-inflammatory and/or immunomodulatory properties that have been observed in animal and in vitro models, to its affinity for connective tissue, and/or to the relatively high concentration it reaches in serous fluids, the liver and intestinal walls, as demonstrated in autoradiographic studies in animals. In ulcerative colitis, clinical studies utilizing rectal administration of SSZ, SP and 5-ASA have indicated that the major therapeutic action may reside in the 5-ASA moiety." ([DailyMed: Azulfidine En-Tabs (sulfasalazine) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b9ef541a-93c8-4428-ba45-398aa0b327d1), label version 2026-10-27; accessed 2026-11-19.) Sulfasalazine is known to have anti-inflammatory activity, and the compiled preclinical literature points to inhibition of NF-kB signalling and of the cystine/glutamate antiporter (xCT).

For brachydactyly-syndactyly syndrome, no mechanistic link could be identified. It is a rare congenital limb malformation of genetic origin, and sulfasalazine's anti-inflammatory actions have no evident relevance to its pathophysiology. The high score reflects a computational pattern only, and the same applies to the other rare genetic conditions in the top 10 (for example colobomatous microphthalmia-rhizomelic dysplasia syndrome, WHIM syndrome and acromesomelic dysplasia, Hunter-Thompson type).

Two other top-10 predictions are more meaningful:
- **Osteoarthritis (rank 5):** Preclinical studies suggest sulfasalazine reduces cytokine-stimulated cartilage proteoglycan and collagen release, lowers prostaglandin and leukotriene production, and attenuates cartilage destruction in an animal model. A sulfasalazine-hyaluronic acid formulation also reduced inflammation and cartilage degradation in a rat model. This is in vitro and animal data only, with no human efficacy data.
- **Spondyloarthropathy, susceptibility to (rank 8):** This is already among sulfasalazine's original indications, so it reflects existing use rather than true repurposing.

## Clinical Trial Evidence

Currently no related clinical trials registered for brachydactyly-syndactyly syndrome, or for osteoarthritis and spondyloarthropathy in the data compiled for this report.

## Literature Evidence

Currently no related literature available for brachydactyly-syndactyly syndrome.

For the most plausible candidate, osteoarthritis, the most relevant publications are preclinical:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29548914](https://pubmed.ncbi.nlm.nih.gov/29548914/) | 2018 | Preclinical (rat model) | Int J Biol Macromol | Sulfasalazine-containing hyaluronic acid released drug for up to 60 days and reduced inflammation and cartilage degradation in a rat osteoarthritis model |
| [26466556](https://pubmed.ncbi.nlm.nih.gov/26466556/) | 2016 | Preclinical (animal model) | J Orthop Res | Sulfasalazine attenuated cartilage destruction after ACL transection and meniscectomy, via inhibition of the cystine/glutamate antiporter |
| [19690126](https://pubmed.ncbi.nlm.nih.gov/19690126/) | 2009 | Preclinical (in vitro) | Rheumatology (Oxford) | Sulfasalazine blocked proteoglycan and collagen release from cytokine-stimulated cartilage and down-regulated metalloproteinases |
| [24329131](https://pubmed.ncbi.nlm.nih.gov/24329131/) | 2014 | Preclinical (chondrocyte proteomics) | Mod Rheumatol | Examined the effects of sulfasalazine and tofacitinib on the protein profile of articular chondrocytes |
| [1673814](https://pubmed.ncbi.nlm.nih.gov/1673814/) | 1991 | Preclinical (in vitro) | Wien Klin Wochenschr | Sulfasalazine and its metabolites altered prostaglandin and leukotriene release from human synovial tissue |
| [35958605](https://pubmed.ncbi.nlm.nih.gov/35958605/) | 2022 | Review | Front Immunol | Review of ferroptosis in inflammatory arthritis, including osteoarthritis (indirect evidence) |

For spondyloarthropathy, the retrieved literature is mainly reviews, plus one pharmacogenetic study:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [25413361](https://pubmed.ncbi.nlm.nih.gov/25413361/) | 2014 | Pharmacogenetic case-control | BMC Pharmacol Toxicol | NAT polymorphisms in Han Chinese patients with ankylosing spondylitis and their link to sulfasalazine adverse reactions |
| [19938189](https://pubmed.ncbi.nlm.nih.gov/19938189/) | 2009 | Review | World J Gastroenterol | Rheumatic manifestations of inflammatory bowel disease |
| [15922688](https://pubmed.ncbi.nlm.nih.gov/15922688/) | 2005 | Review | Am J Med | Update on spondyloarthritis pathogenesis and management |

<!-- review:begin au-lt-20261225-sulfasalazine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Sulfasalazine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT03254589](https://clinicaltrials.gov/study/NCT03254589) | Methotrexate, Blood Pressure and Arterial Function in Rheumatoid Arthritis | Phase 4 | Completed | 124 | Southern Adelaide Local Health Network | 2017-10-01 – 2023-12-31 |
| [NCT01709578](https://clinicaltrials.gov/study/NCT01709578) | To Evaluate The Effect Of SAR153191 (REGN88) Added To Other RA Drugs In Patients With RA Who Are Not Responding To Or Intolerant Of Anti-TNF Therapy (… | Phase 3 | Completed | 546 | Investigational Site Number 036014 | 2012-10 – 2015-03 |
| [NCT07726368](https://clinicaltrials.gov/study/NCT07726368) | Study of ECC4703 With Sulfasalazine and Pitavastatin | Phase 1 | Recruiting | 40 | Nucleus Network Pty Ltd | 2026-08-07 – 2026-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-sulfasalazine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2093E | Salazopyrin | Sulfasalazine | Tablet 500 mg | Valid |
| 2096H | Pyralin EN | Sulfasalazine | Tablet 500 mg (enteric coated) | Valid |
| 13433B | Pyralin EN | Sulfasalazine | Tablet 500 mg (enteric coated) | Valid |
| 13557M | Salazopyrin | Sulfasalazine | Tablet 500 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-sulfasalazine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Sulfasalazine the data hold 4 PBS item(s): 4 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 500 mg (enteric coated) | 2 |
| Form and strength | Tablet 500 mg | 2 |
| Brand listed on the PBS | Pyralin EN | 2 |
| Brand listed on the PBS | Salazopyrin | 2 |
| Ingredient(s) | Sulfasalazine | 4 |

Source: PBS Schedule items as held in the data used for this report; counted over 4 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-sulfasalazine-1 -->

## Safety Considerations

**Contraindications and cautions (from the knowledge graph, not label text):** Sulfasalazine is associated with caution or contraindication in the following conditions:
- Porphyria (including inherited porphyria and porphyrin metabolism disease)
- Kidney disease, liver disease, gallbladder disease, urinary tract obstruction and pyoureter
- Asthma (including intrinsic and allergic asthma)
- Blood disorders: neutropenia, agranulocytosis, aplastic anaemia (including idiopathic)
- G6PD deficiency and slow acetylator status
- Metabolic disorders: glycogen storage disease, cystinuria, galactosemia

**Drug Interactions:** The interaction screen returned 100 interactions in total. The first 20 shown include:
- **Major:** prilocaine (topical), human immunoglobulin G (intravenous), methenamine
- **Moderate:** ketorolac, ibuprofen, celecoxib, acyclovir, ethinylestradiol, estradiol, alpelisib, amphotericin B, amikacin, apalutamide, azathioprine, asparaginase, bacitracin, aminolevulinic acid (topical)
- **Minor:** folic acid

Please refer to the TGA-approved Product Information (PI) for the official warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction (brachydactyly-syndactyly syndrome) has no clinical trials, no literature and no plausible mechanism, so it is a model output only (Evidence Level L5). Osteoarthritis has a plausible rationale (Evidence Level L4), but support is limited to in vitro and animal studies. It would be better treated as a research question than as a candidate for clinical use. Spondyloarthropathy is an existing indication, not a new one.

**To proceed, the following is needed:**
- Detailed mechanism of action data for sulfasalazine
- Human efficacy data for osteoarthritis, such as a pilot clinical trial, before any clinical decision
- Approved indication text and safety information from the TGA Product Information, which were not available in the data compiled for this report
- Confirmation of the route and formulation needed (the Australian products are oral tablets, plain and enteric-coated, whereas the preclinical osteoarthritis work used a sulfasalazine-hyaluronic acid formulation)

<!-- review:begin au-lic-20261124b-sulfasalazine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "(the only Australian product is an oral enteric-coated tablet, whereas" Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-sulfasalazine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Azulfidine En-Tabs (sulfasalazine) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b9ef541a-93c8-4428-ba45-398aa0b327d1) |
| 2026-11-24 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 4 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

