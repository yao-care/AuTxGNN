---
layout: default
title: Interferon Beta-1B
parent: Model Prediction Only (L5)
nav_order: 384
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
monitor_inn: "Interferon beta-1b"
predicted_indications: ["hairy cell leukemia", "autoimmune disease of central nervous system"]
description: "Interferon Beta-1B: predicted new indication Hairy cell leukemia (evidence level L5). In Australia: 1 PBS item (1 currently listed)"
---

# Interferon Beta-1B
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

## Interferon Beta-1B: Hairy cell leukemia
{: .text-alpha }

## One-Sentence Summary

Interferon beta-1b is an immunomodulatory protein originally used to treat relapsing-remitting multiple sclerosis (RRMS).
The TxGNN model's top-ranked prediction is **hairy cell leukaemia**, which has no supporting studies. The best-supported prediction is **autoimmune disease of the central nervous system** (rank 2), with **6 clinical trials** and **18 publications**. This category is largely the same as the drug's existing indication (multiple sclerosis), so it is not a true repurposing finding.

*Note: The first-ranked prediction (hairy cell leukaemia) has no trials or literature (Evidence Level L5, Hold). This report focuses on rank 2 because it is the only top-ranked prediction with substantial evidence. Other predictions are summarised briefly below.*

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hairy cell leukemia |
| TxGNN Prediction Score | 0.9916 |
| Evidence Level | L5 (rank 2); note that the evidence is mostly for MS, the original indication |
| Australia Market Status | Listed on the PBS Schedule (1 of 1 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 1 (valid: 1) |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for interferon beta-1b: "The mechanism of action of BETASERON (interferon beta-1b) in patients with multiple sclerosis is unknown." ([DailyMed: Betaseron (interferon beta-1b) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=66311f74-0472-4fa3-848a-06002ca0def5), label version 2026-03-03; accessed 2026-11-19.) From the published literature, interferon beta-1b is understood to modulate the immune system. It reduces T-cell activation, lowers MHC class II expression on antigen-presenting cells, shifts cytokine balance toward an anti-inflammatory profile, and limits immune-cell trafficking across the blood-brain barrier. The exact mechanism in MS is not fully established.

The predicted category, "autoimmune disease of the central nervous system", is dominated by multiple sclerosis, the drug's existing indication. The prediction is therefore reasonable, but it largely reflects the original indication rather than a new use. The data compiled for this report contain no evidence for non-MS CNS autoimmune conditions. In neuromyelitis optica spectrum disorder (NMOSD), interferon beta may in fact worsen disease.

**Other predictions in the top 10:**
- **Hairy cell leukaemia (rank 1) and its variant (rank 8):** Interferon alpha has established activity in hairy cell leukaemia, and interferon beta-1b acts through the same receptor (IFNAR), so a link is plausible. However, there are no trials or literature for this drug, and the variant is generally less responsive to interferons. Evidence Level L5, Hold.
- **Progressive multiple sclerosis (rank 7):** L2. Indirect support from reviews and a 2024 network meta-analysis. The only Phase 3 trial (NCT00313976) was withdrawn with no participants enrolled. Benefit in primary progressive MS is limited.
- **Multiple sclerosis, susceptibility to (rank 4):** L3. Literature covers pharmacogenomics and adverse reactions only. It is useful for research on response prediction, not as a separate indication.
- The drug carries hepatotoxicity warnings, which argues against use in the liver conditions.

---

## Clinical Trial Evidence

Trials for autoimmune disease of the central nervous system (rank 2):

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00185211](https://clinicaltrials.gov/study/NCT00185211) | Phase 3 | Completed | 468 | Open-label extension of the placebo-controlled BENEFIT study; long-term data on early versus delayed interferon beta-1b in early MS |
| [NCT01333501](https://clinicaltrials.gov/study/NCT01333501) | Phase 4 | Completed | 151 | Randomised, rater-blinded comparison of fingolimod with interferon beta-1b on cognitive symptoms in RRMS |
| [NCT00893217](https://clinicaltrials.gov/study/NCT00893217) | Phase 2 | Completed | 71 | Double-blind safety and tolerability study of 500 mcg versus 250 mcg every other day in RRMS |
| [NCT01158183](https://clinicaltrials.gov/study/NCT01158183) | N/A | Completed | 226 | Real-world observational study of 12-month outcomes in relapsing MS |
| [NCT01111656](https://clinicaltrials.gov/study/NCT01111656) | Phase 2 | Completed | 28 | Follow-up of atorvastatin added to interferon beta-1b in RRMS (small combination study) |
| [NCT01701856](https://clinicaltrials.gov/study/NCT01701856) | Phase 4 | Terminated | 5 | Natalizumab de-escalation to interferon beta-1b; terminated early and uninformative |

Most other trials listed for that category are observational adherence or device studies.

No ANZCTR identifiers are present in the data compiled for this report.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38032059](https://pubmed.ncbi.nlm.nih.gov/38032059/) | 2023 | Network meta-analysis | Cochrane Database Syst Rev | Compares the relative adverse effects of MS immunotherapies |
| [38174776](https://pubmed.ncbi.nlm.nih.gov/38174776/) | 2024 | Network meta-analysis | Cochrane Database Syst Rev | Relative benefit of immunomodulators and immunosuppressants in RRMS (update of the 2015 review) |
| [26384035](https://pubmed.ncbi.nlm.nih.gov/26384035/) | 2015 | Network meta-analysis | Cochrane Database Syst Rev | Original network meta-analysis of therapies for RRMS |
| [39254048](https://pubmed.ncbi.nlm.nih.gov/39254048/) | 2024 | Network meta-analysis | Cochrane Database Syst Rev | Immunomodulators and immunosuppressants in progressive MS |
| [21128695](https://pubmed.ncbi.nlm.nih.gov/21128695/) | 2011 | Review | CNS Drugs | Large randomised trials of 2 to 3.5 years show efficacy of 250 µg every other day in MS, including after a first clinical event |
| [18698876](https://pubmed.ncbi.nlm.nih.gov/18698876/) | 2008 | Review | CNS Drugs | In BENEFIT, relative risk of clinically definite MS was reduced by 41% over 3 years |
| [28440858](https://pubmed.ncbi.nlm.nih.gov/28440858/) | 2017 | Systematic review | Cochrane Database Syst Rev | Disease-modifying drugs after a first clinical attack suggestive of MS |
| [30610426](https://pubmed.ncbi.nlm.nih.gov/30610426/) | 2020 | Long-term follow-up | J Neurol | Long-term outcomes from early treatment of clinically isolated syndrome in BENEFIT 11 |
| [15182221](https://pubmed.ncbi.nlm.nih.gov/15182221/) | 2004 | Review | CNS Drugs | Review of use in RRMS and secondary progressive MS |
| [25482255](https://pubmed.ncbi.nlm.nih.gov/25482255/) | 2014 | Review | Neurol Neurochir Pol | Long-term follow-up of the pivotal trial and the effect of interferon beta on survival |

---

<!-- review:begin au-lt-20261225-interferon_beta-1b-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Interferon Beta-1B as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00099502](https://clinicaltrials.gov/study/NCT00099502) | BEYOND: Betaferon/Betaseron Efficacy Yielding Outcomes of a New Dose in Multiple Sclerosis (MS) Patients | Phase 3 | Completed | 2244 | Gosford · Kogarah · Liverpool and 3 more site(s) | 2003-11 – 2007-08 |
| [NCT00459667](https://clinicaltrials.gov/study/NCT00459667) | BEYOND Follow-up: Betaferon®/Betaseron® Efficacy Yielding Outcomes of a New Dose | Phase 3 | Completed | 1420 | Kogarah · Fitzroy · Parkville and 3 more site(s) | 2007-05 – 2008-03 |
| [NCT02474134](https://clinicaltrials.gov/study/NCT02474134) | Comparison Study of PF530 and Betaferon in Healthy Subjects | Phase 1 | Completed | 12 | CMAX | 2015-03 – 2015-10 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-interferon_beta-1b-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 8101J | Betaferon | Interferon beta-1b | Injection set including 1 vial powder for injection 8,000,000 I.U. (250 micrograms) and solvent | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-interferon_beta-1b-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Interferon Beta-1B the data hold 1 PBS item(s): 1 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Injection set including 1 vial powder for injection 8,000,000 I.U. (250 micrograms) and solvent | 1 |
| Brand listed on the PBS | Betaferon | 1 |
| Ingredient(s) | Interferon beta-1b | 1 |

Source: PBS Schedule items as held in the data used for this report; counted over 1 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-interferon_beta-1b-1 -->

## Safety Considerations

Specific warnings and contraindications are not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for safety information.

**Drug interactions:** 100 interactions were identified in total. Examples include:
- **Major:** Bupropion
- **Moderate:** Pioglitazone, rosiglitazone, simvastatin, rosuvastatin, clarithromycin, levofloxacin, minocycline, naltrexone, orlistat, acarbose, and anabolic steroids (oxandrolone, oxymetholone, stanozolol)

Published literature also notes that interferon beta-1b can cause liver enzyme elevation, injection site reactions, flu-like symptoms, and rarely severe skin reactions.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
The evidence for rank 2 is substantial (a Phase 3 extension trial, several Cochrane network meta-analyses, and many reviews), but it concerns multiple sclerosis, which is the drug's existing indication. It does not demonstrate a new use. The top-ranked prediction, hairy cell leukaemia, has no supporting evidence and should remain on Hold.

**To proceed, the following is needed:**
- Confirm the current TGA-approved indications for Betaferon, as the indication text was not available
- Retrieve the TGA Product Information to complete warnings and contraindications
- Obtain detailed mechanism of action data
- Define whether any non-MS CNS autoimmune condition is being targeted. Evidence for these is absent, and interferon beta may worsen NMOSD.
- For hairy cell leukaemia, a literature and trial review would be needed before any further consideration

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Betaseron (interferon beta-1b) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=66311f74-0472-4fa3-848a-06002ca0def5) |
| 2026-12-25 | PBS listing facts for Australia (counted over 1 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

