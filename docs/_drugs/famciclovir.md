---
layout: default
title: Famciclovir
parent: Model Prediction Only (L5)
nav_order: 284
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
monitor_inn: "Famciclovir"
predicted_indications: ["post-infectious neuralgia", "sequela of COVID-19", "hepatitis C induced liver cirrhosis", "malignant pleural mesothelioma", "AIDS-related disorder", "malignant epithelioid mesothelioma", "chickenpox", "sarcomatoid mesothelioma", "malignant visceral pleura tumor"]
description: "Famciclovir: predicted new indication Post-infectious neuralgia (evidence level L5). In Australia: 6 PBS items (6 currently listed)"
---

# Famciclovir
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Famciclovir: Post-infectious neuralgia
{: .text-alpha }

## One-Sentence Summary

Famciclovir is an oral antiviral originally used to treat herpes zoster (shingles).
The TxGNN model's top-ranked prediction is post-infectious neuralgia, but the best-supported candidate in the data compiled for this report is **chickenpox**, which is caused by the same virus (varicella zoster virus, VZV).
Chickenpox has **5 linked clinical trials** (2 completed Phase 3 studies of famciclovir) and **20 publications**, although none is a confirmatory chickenpox efficacy trial.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Post-infectious neuralgia |
| TxGNN Prediction Score | 0.9975 |
| Evidence Level | L5 (post-infectious neuralgia); L1 as scored for chickenpox, though no trial confirms chickenpox efficacy (see below) |
| Australia Market Status | Listed on the PBS Schedule (6 of 6 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 6 (valid: 6) |
| Recommended Decision | Hold for post-infectious neuralgia; Proceed with Guardrails for chickenpox |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for famciclovir: "Famciclovir is an orally administered prodrug of the anti-alpha herpes viral agent penciclovir." ([DailyMed: famciclovir prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2c44b8d2-3b70-4e8b-af03-2e917178f761), label version 2026-11-13; accessed 2026-11-19.) Based on known pharmacology, famciclovir is a prodrug of penciclovir. After phosphorylation by viral thymidine kinase, penciclovir inhibits VZV DNA polymerase and reduces viral replication.

**Chickenpox (rank 7):** Chickenpox and herpes zoster are both caused by VZV, so the mechanism applies directly. This is closely related to the existing zoster use rather than a truly novel indication. The evidence is largely extrapolated from zoster and paediatric pharmacokinetic data.

**Post-infectious neuralgia (rank 1):** Postherpetic neuralgia is a sequela of zoster, so early antiviral therapy could plausibly reduce its incidence or severity. This is an indirect link. The only linked trial tests oxycodone, not famciclovir.

**Other predictions:** The remaining predictions have little or no mechanistic support:
- Sequela of COVID-19, hepatitis C-induced cirrhosis, anogenital HPV infection and the mesothelioma subtypes have no clear mechanistic link. Famciclovir acts on herpesvirus DNA polymerase, and HCV and HPV lack a comparable target.
- AIDS-related disorder has only indirect support, through treatment of herpesvirus coinfections.

---

## Clinical Trial Evidence

Trials linked to chickenpox (rank 7):

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT00098046](https://clinicaltrials.gov/study/NCT00098046) | Phase 3 | Completed | 76 | Pharmacokinetics and safety of a famciclovir oral paediatric formulation in children aged 1-12 years with VZV infection |
| [NCT01327144](https://clinicaltrials.gov/study/NCT01327144) | Phase 3 | Completed | 177 | Famciclovir 500 mg vs aciclovir 400 mg in herpes zoster (direct VZV evidence, not chickenpox-specific) |
| [NCT07099157](https://clinicaltrials.gov/study/NCT07099157) | Phase 4 | Recruiting | 140 | Brivudine vs famciclovir in acute herpes zoster (comparator context) |
| [NCT03120962](https://clinicaltrials.gov/study/NCT03120962) | NA | Unknown | 140 | Early oxycodone in acute zoster to prevent postherpetic neuralgia (famciclovir not the intervention; also linked to post-infectious neuralgia) |
| [NCT06798662](https://clinicaltrials.gov/study/NCT06798662) | NA | Not yet recruiting | 120 | Nerve block and pulse radiofrequency for acute zoster pain (not an antiviral study) |

No registered trials were found for the other predicted indications.

---

## Literature Evidence

Publications linked to chickenpox (up to 10 shown, drawn mainly from reviews of VZV management):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42693145](https://pubmed.ncbi.nlm.nih.gov/42693145/) | 2026 | Review | Nat Rev Dis Primers | Overview of VZV infection, including chickenpox, zoster and complications |
| [33672709](https://pubmed.ncbi.nlm.nih.gov/33672709/) | 2021 | Review | Molecules | Advances in managing VZV infections |
| [29431387](https://pubmed.ncbi.nlm.nih.gov/29431387/) | 2017 | Review | Am Fam Physician | Prevention and management of herpes zoster and postherpetic neuralgia |
| [36851652](https://pubmed.ncbi.nlm.nih.gov/36851652/) | 2023 | Review | Viruses | HSV and VZV infections in cancer patients |
| [9675639](https://pubmed.ncbi.nlm.nih.gov/9675639/) | 1997 | Review | Intervirology | Famciclovir and valaciclovir are effective in acute zoster, including zoster-associated pain |
| [12182687](https://pubmed.ncbi.nlm.nih.gov/12182687/) | 2002 | Review | Drugs Aging | Famciclovir and valaciclovir offer less frequent dosing than aciclovir in elderly zoster patients |
| [11487454](https://pubmed.ncbi.nlm.nih.gov/11487454/) | 2001 | Review | Curr Treat Options Neurol | Famciclovir, valaciclovir and high-dose aciclovir are beneficial if started within 3 days of rash |
| [21486500](https://pubmed.ncbi.nlm.nih.gov/21486500/) | 2011 | Review | BMJ Clin Evid | Chickenpox overview |
| [8809466](https://pubmed.ncbi.nlm.nih.gov/8809466/) | 1996 | Review | Clin Microbiol Rev | VZV biology, varicella and zoster |
| [10375341](https://pubmed.ncbi.nlm.nih.gov/10375341/) | 1999 | Review | Ann Intern Med | Recent advances in VZV infection |

Literature for other predictions is limited:
- **AIDS-related disorder:** six reviews and observational reports. One cohort ([21837785](https://pubmed.ncbi.nlm.nih.gov/21837785/), 2011) found that valaciclovir, famciclovir or antiretrovirals reduced HHV-8 replication in HIV-positive men.
- **Anogenital HPV infection:** an STI guideline and a review that cover famciclovir for genital herpes, not HPV.
- **Hepatitis C cirrhosis:** a 2000 review with no direct famciclovir evidence.
- **Sequela of COVID-19:** only a nanocochleate gel formulation study.
- **Post-infectious neuralgia and the mesothelioma subtypes:** no literature.

---

<!-- review:begin au-lt-20261225-famciclovir-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Famciclovir as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00171990](https://clinicaltrials.gov/study/NCT00171990) | Efficacy and Safety of Oral Famciclovir in Patients With Active Recurrent Genital Herpes | Phase 3 | Completed | 1461 | Novartis Investigative Site | 2003-01 – 2006-02 |
| [NCT00306787](https://clinicaltrials.gov/study/NCT00306787) | Efficacy and Safety of Famciclovir 1-day Treatment Compared to 3-day Treatment With Valacyclovir in Adults With Recurrent Genital Herpes | Phase 3 | Completed | 1179 | Novartis Investigative Site | 2006-03 – 2008-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 2 record(s) found; 2 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-famciclovir-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 2274Q | Famvir | Famciclovir | Tablet 250 mg | Valid |
| 8002E | Famvir | Famciclovir | Tablet 250 mg | Valid |
| 8092X | Famvir | Famciclovir | Tablet 125 mg | Valid |
| 8217L | Famvir | Famciclovir | Tablet 250 mg | Valid |
| 8896F | Famvir | Famciclovir | Tablet 500 mg | Valid |
| 8897G | Famvir | Famciclovir | Tablet 500 mg | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-famciclovir-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Famciclovir the data hold 6 PBS item(s): 6 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 250 mg | 3 |
| Form and strength | Tablet 500 mg | 2 |
| Form and strength | Tablet 125 mg | 1 |
| Brand listed on the PBS | Famvir | 6 |
| Ingredient(s) | Famciclovir | 6 |

Source: PBS Schedule items as held in the data used for this report; counted over 6 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-famciclovir-1 -->

## Safety Considerations

- **Contraindications (knowledge graph, not label text):** kidney disease and pyoureter are flagged in the TxGNN knowledge graph. These should be checked against the Product Information.
- **Drug Interactions:** 84 potential interactions were identified, all with an unclassified severity level. Examples include calcitriol, doxycycline, metformin, morphine, omeprazole, pantoprazole, prednisone, simvastatin and vancomycin.

Warnings and label contraindications were not available. Please refer to the TGA-approved Product Information (PI) for full safety information, including renal dose adjustment.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails (chickenpox); Hold (post-infectious neuralgia and all other predictions)**

**Rationale:**
- Chickenpox shares its causative virus and mechanism with the approved zoster use. Two completed Phase 3 trials (a paediatric PK/safety study and a zoster efficacy comparison) support the direction. However, none is a confirmatory chickenpox efficacy trial, so the evidence is extrapolated, and the L1 score should be read with that caveat.
- Post-infectious neuralgia is plausible but untested, since the only linked trial does not involve famciclovir.
- The remaining predictions rest on computation alone or on indirect evidence and should not be pursued without further justification.

**To proceed, the following is needed:**
- Approved indication text and Product Information for ARTG 2274Q, including warnings and contraindications
- Mechanism of action data from DrugBank
- A chickenpox-specific efficacy study, or a regulatory review of extrapolation from zoster and paediatric PK data
- A trial of famciclovir for preventing postherpetic neuralgia, if that indication is pursued
- Paediatric dosing and formulation availability in Australia, as the listed PBS items are tablets only (125 mg, 250 mg and 500 mg)
- Review of the 84 interaction entries, which have no severity classification, and of the renal impairment flags

<!-- review:begin au-lic-20261124b-famciclovir-1 -->

> **Review correction (2026-11-24)**: Originally stated: "as the current ARTG entry is a 250 mg tablet only" Corrected: the earlier wording described the strengths of only the PBS items originally collected for this page. The current PBS items for this ingredient include other strengths (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-famciclovir-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: famciclovir prescribing information, PD-Rx Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2c44b8d2-3b70-4e8b-af03-2e917178f761) |
| 2026-11-24 | Corrected: strengths updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 6 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

