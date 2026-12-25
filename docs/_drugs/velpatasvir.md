---
layout: default
title: Velpatasvir
parent: Moderate Evidence (L3-L4)
nav_order: 772
evidence_level: L4
indication_count: 10
last_modified_at: 2026-11-24
description: "Velpatasvir: predicted new indication Hepatitis B virus infection (evidence level L4). Approved use: Chronic hepatitis C virus infection"
monitor_inn: "velpatasvir"
predicted_indications: ["hepatitis B virus infection", "hepatitis E virus infection", "hepatitis A virus infection", "hepatitis, viral, animal", "Omsk hemorrhagic fever", "Kyasanur forest disease", "HIV infectious disease", "simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
---

# Velpatasvir
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **10** 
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

## Velpatasvir: From Chronic Hepatitis C to Hepatitis B Virus Infection
{: .text-alpha }

## One-Sentence Summary

Velpatasvir is an HCV NS5A inhibitor, used in fixed-dose combinations with sofosbuvir (and with voxilaprevir) to treat chronic hepatitis C virus infection.
The TxGNN model predicts it may be effective for **hepatitis B virus infection**, but the supporting evidence is weak. The **5 linked clinical trials** and **literature** concern HCV treatment or HBV reactivation safety, not HBV efficacy of velpatasvir.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Chronic hepatitis C virus infection |
| Predicted New Indication | Hepatitis B virus infection |
| TxGNN Prediction Score | 0.9987 |
| Evidence Level | L4 |
| Australia Market Status | Listed on the PBS Schedule (6 of 6 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 6 (valid: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of velpatasvir as: Nonstructural protein 5A inhibitor ([ChEMBL CHEMBL3545062 (velpatasvir): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3545062), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, velpatasvir is part of the sofosbuvir/velpatasvir combination (and the sofosbuvir/velpatasvir/voxilaprevir combination). It acts as an HCV NS5A inhibitor, and its efficacy in chronic hepatitis C is well established.

The link to HBV is weak. HBV is a DNA virus that replicates via reverse transcription, and velpatasvir has no established activity against it. The very high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The related trials do not support an anti-HBV effect. In the trial of SOF/VEL with prophylactic tenofovir alafenamide (TAF), the HBV protection comes from TAF. The literature on HBV in this setting concerns HBV reactivation during HCV direct-acting antiviral treatment, which is a safety concern rather than a treatment indication.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT04997564](https://clinicaltrials.gov/study/NCT04997564) | Phase 4 | Unknown | 120 | 12-week SOF/VEL with prophylactic TAF in HCV/HBV co-infected adults. TAF provides the HBV protection, so it shows nothing about velpatasvir's anti-HBV efficacy |
| [NCT03549312](https://clinicaltrials.gov/study/NCT03549312) | Phase 4 | Unknown | 25 | Switch to E/C/F/TAF, then SOF/VEL, in HIV-HCV co-infected patients on opioid substitution therapy. Indirect; the HBV-active component is TAF |
| [NCT02836925](https://clinicaltrials.gov/study/NCT02836925) | Phase 2 | Completed | 40 | Interferon-free HCV therapy in HCV-associated indolent B-cell lymphoma. Not relevant to HBV |
| [NCT03579576](https://clinicaltrials.gov/study/NCT03579576) | N/A | Completed | 803 | Simplified HCV testing and treatment in Myanmar. HCV only |
| [NCT07560046](https://clinicaltrials.gov/study/NCT07560046) | Phase 4 | Not yet recruiting | 1280 | Point-of-care HCV test-and-treat cluster trial. No HBV efficacy endpoint |

No trial evaluates velpatasvir for HBV efficacy.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31542053](https://pubmed.ncbi.nlm.nih.gov/31542053/) | 2019 | Case report | J Med Case Rep | HBV reactivation with an HBsAg immune-escape mutant during SOF/VEL treatment in an anti-HBc positive patient |
| [42558970](https://pubmed.ncbi.nlm.nih.gov/42558970/) | 2026 | Multicentre study | J Clin Transl Hepatol | Safety and efficacy of SOF/VEL with TAF pre-treatment on HBV reactivation in HBV/HCV co-infection |
| [32935438](https://pubmed.ncbi.nlm.nih.gov/32935438/) | 2021 | Cohort | J Viral Hepat | Simplified HCV treatment in Myanmar; HBV co-infected patients received concurrent tenofovir |
| [39735164](https://pubmed.ncbi.nlm.nih.gov/39735164/) | 2024 | Real-world study | J Virus Erad | Real-world SOF/VEL effectiveness in Chinese HCV patients, including HCV/HBV co-infection |
| [34092970](https://pubmed.ncbi.nlm.nih.gov/34092970/) | 2021 | Review | World J Gastroenterol | Management of paediatric viral hepatitis B and C; HBV treatment remains non-curative |
| [35248213](https://pubmed.ncbi.nlm.nih.gov/35248213/) | 2022 | Single-arm trial | Lancet Gastroenterol Hepatol | SOF/VEL in treatment-naive HCV patients in Rwanda (SHARED-3) |
| [31041789](https://pubmed.ncbi.nlm.nih.gov/31041789/) | 2019 | Review | Semin Liver Dis | Retreatment of HCV patients after direct-acting antiviral failure |

The literature supports HCV use and HBV reactivation risk only. It does not show anti-HBV activity of velpatasvir.

<!-- review:begin au-lt-20261225-velpatasvir-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Velpatasvir as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT02064049](https://clinicaltrials.gov/study/NCT02064049) | Surveillance and Treatment of Prisoners With Hepatitis C | Phase 4 | Completed | 3692 | Goulburn Correctional Centre · Lithgow Correctional Centre · Dillwynia Correctional Centre and 1 more site(s) | 2014-10 – 2019-11 |
| [NCT05016609](https://clinicaltrials.gov/study/NCT05016609) | Same-visit Hepatitis C Testing and Treatment (The QuickStart Study) | Phase 4 | Unknown | 1800 | Mediclinic Australia · Innerspace · Corio Community Health Centre and 3 more site(s) | 2022-03-09 – 2024-06 |
| [NCT03492112](https://clinicaltrials.gov/study/NCT03492112) | A TEst and Treat Intervention aMong Current People Who Inject Drugs With HCV Attending Needle and Syringe PrOgrams | N/A | Completed | 101 | NUAA NSP | 2019-09-10 – 2021-11-30 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-velpatasvir-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 11144M | Epclusa | Sofosbuvir + velpatasvir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir | Valid |
| 11145N | Epclusa | Sofosbuvir + velpatasvir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir | Valid |
| 11147Q | Epclusa | Sofosbuvir + velpatasvir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir | Valid |
| 11658N | Vosevi | Sofosbuvir + velpatasvir + voxilaprevir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir and 100 mg voxilaprevir | Valid |
| 11659P | Vosevi | Sofosbuvir + velpatasvir + voxilaprevir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir and 100 mg voxilaprevir | Valid |
| 11665Y | Vosevi | Sofosbuvir + velpatasvir + voxilaprevir | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir and 100 mg voxilaprevir | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-velpatasvir-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Velpatasvir the data hold 6 PBS item(s): 6 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir | 3 |
| Form and strength | Tablet containing 400 mg sofosbuvir with 100 mg velpatasvir and 100 mg voxilaprevir | 3 |
| Brand listed on the PBS | Epclusa | 3 |
| Brand listed on the PBS | Vosevi | 3 |
| Ingredient(s) | Sofosbuvir + velpatasvir | 3 |
| Ingredient(s) | Sofosbuvir + velpatasvir + voxilaprevir | 3 |

Source: PBS Schedule items as held in the data used for this report; counted over 6 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-velpatasvir-1 -->

## Safety Considerations

- **Drug Interactions**: 57 interactions are recorded. Examples include:
  - **Major**: dexamethasone and the proton pump inhibitors (omeprazole, esomeprazole, lansoprazole, dexlansoprazole, pantoprazole, rabeprazole)
  - **Moderate**: antacids (aluminium hydroxide, calcium carbonate, magnesium hydroxide, magnesium oxide, magnesium carbonate, magaldrate), H2 blockers (cimetidine, famotidine, nizatidine) and naldemedine
  - **Minor**: fidaxomicin, naloxegol and prucalopride
- **HBV reactivation**: The literature describes HBV reactivation during HCV direct-acting antiviral therapy in patients with past or current HBV infection. This is directly relevant to any HBV-related use.

Please refer to the TGA-approved Product Information (PI) for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Velpatasvir has no established anti-HBV activity. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Every linked trial and paper concerns HCV treatment or HBV reactivation safety. No study supports velpatasvir for HBV, so the evidence level is L4 at best.

**To proceed, the following is needed:**
- Mechanism of action data, and in vitro evidence of anti-HBV activity
- Preclinical or early-phase studies of velpatasvir against HBV
- Approved indication text and PI safety information (warnings and contraindications) for the Australian products
- For HCV/HBV co-infection, guidance on HBV screening and monitoring (and antiviral prophylaxis) during SOF/VEL therapy, which is a safety management question rather than a new indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL3545062 (velpatasvir): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3545062) |
| 2026-12-25 | PBS listing facts for Australia (counted over 6 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

