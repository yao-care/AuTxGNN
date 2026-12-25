---
layout: default
title: Clavulanic Acid
parent: Model Prediction Only (L5)
nav_order: 169
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Clavulanic Acid: predicted new indication Ureaplasma urethritis (evidence level L5). Approved use: Urinary tract infection, bacterial pneumonia…"
monitor_inn: "clavulanic acid"
predicted_indications: ["Ureaplasma urethritis", "gonococcal urethritis", "uterine inflammatory disease", "xanthogranulomatous pyelonephritis", "urogenital tuberculosis", "celiac trunk compression syndrome", "abdominal ectopic pregnancy", "abdominal cystic lymphangioma", "lymph node palisaded myofibroblastoma", "disease of uterine broad ligament"]
---

# Clavulanic Acid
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

## Clavulanic Acid: From Bacterial Infections to Ureaplasma urethritis
{: .text-alpha }

## One-Sentence Summary

Clavulanic acid is a beta-lactamase inhibitor, used in combination with amoxicillin to treat bacterial infections such as urinary tract infections and bacterial pneumonia.
The TxGNN model predicts it may be effective for **gonococcal urethritis** (the highest-ranked prediction with any real supporting literature), with **no registered clinical trials** and **9 publications**, mostly small, older studies from the 1980s.
This is largely a historical indication, so the evidence is limited in current relevance.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Urinary tract infection, bacterial pneumonia, staphylococcal infection, Escherichia coli infection, Klebsiella pneumonia and related bacterial infections (the approved indication text for the Australian listing was not available) |
| Predicted New Indication | Gonococcal urethritis (the top-ranked prediction, Ureaplasma urethritis, has a mechanistic mismatch; see below) |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (10 of 10 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 10 (valid: 10) |
| Recommended Decision | Hold |

**Note on prediction ranking:** The rank 1 prediction, Ureaplasma urethritis (score 0.9993), is not recommended for evaluation. Ureaplasma lacks a cell wall, so beta-lactams are not expected to work. Gonococcal urethritis has the same score and the only meaningful clinical literature, so it is presented as the lead candidate.

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of clavulanic acid as: Bacterial beta-lactamase TEM inhibitor ([ChEMBL CHEMBL1003 (clavulanate potassium): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1003), CC BY-SA 3.0; accessed 2026-12-01.) Based on known pharmacology, clavulanic acid is a beta-lactamase inhibitor. It has little antibacterial activity of its own, but it protects amoxicillin from being broken down by bacterial beta-lactamase enzymes.

Penicillinase-producing *Neisseria gonorrhoeae* (PPNG) resists plain amoxicillin by destroying it with beta-lactamase. Adding clavulanic acid restores amoxicillin activity against these strains. This is mechanistically coherent with the drug's existing use in other bacterial infections, including urinary tract infections.

However, resistance to gonorrhoea treatment has since shifted to non-beta-lactamase mechanisms (such as chromosomal and penicillin-binding protein changes), and current guidelines favour ceftriaxone. The prediction is therefore plausible pharmacologically but of limited current clinical relevance.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [3533755](https://pubmed.ncbi.nlm.nih.gov/3533755/) | 1986 | Randomised comparative trial | Genitourin Med | Amoxicillin 3 g + clavulanic acid 0.25 g (with probenecid) compared with cefuroxime axetil for uncomplicated urogenital and rectal gonorrhoea in 500 patients |
| [6365235](https://pubmed.ncbi.nlm.nih.gov/6365235/) | 1984 | Comparative clinical trial | Br J Vener Dis | In 121 men, single-dose oral amoxicillin-clavulanate had 9.4% culture-positive at day 7 vs 26.3% with intramuscular procaine penicillin |
| [6428699](https://pubmed.ncbi.nlm.nih.gov/6428699/) | 1984 | Clinical study | Br J Vener Dis | Two-dose Augmentin cured 95.9% of 97 men vs 87.4% with kanamycin; equally effective against PPNG |
| [4007860](https://pubmed.ncbi.nlm.nih.gov/4007860/) | 1985 | Clinical study (dose comparison) | Genitourin Med | Single-dose amoxicillin 3 g + clavulanic acid 125 mg plus probenecid cured 97 of 100 patients; 11 of 13 PPNG infections cured |
| [3004176](https://pubmed.ncbi.nlm.nih.gov/3004176/) | 1985 | Clinical study | Afr J Med Med Sci | Single-dose Augmentin tested in Ibadan, Nigeria, where about 80% of strains were PPNG |
| [6757686](https://pubmed.ncbi.nlm.nih.gov/6757686/) | 1982 | Clinical study | Med J Malaysia | Single-dose oral amoxicillin-clavulanate in males with gonococcal urethritis (no abstract available) |
| [3147528](https://pubmed.ncbi.nlm.nih.gov/3147528/) | 1988 | Clinical study | Sex Transm Dis | Review of treatment options for antibiotic-resistant gonorrhoea, including clavulanic acid added to amoxicillin |
| [3132029](https://pubmed.ncbi.nlm.nih.gov/3132029/) | 1988 | Laboratory study | Hinyokika Kiyo | Susceptibility testing of 89 gonococcal isolates, including amoxicillin-clavulanate |
| [21947096](https://pubmed.ncbi.nlm.nih.gov/21947096/) | 2011 | Review | Rev Esp Quimioter | Best empirical treatment of urethritis in Madrid |

---

<!-- review:begin au-lt-20261225-clavulanic_acid-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Clavulanic Acid as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00656747](https://clinicaltrials.gov/study/NCT00656747) | Moxifloxacin Versus Amoxicillin Clavulanic Acid in Treatment of Acute Exacerbation of Chronic Bronchitis | Phase 4 | Completed | 1372 | Concord · Brisbane · Adelaide and 2 more site(s) | 2008-03 – 2010-12 |
| [NCT02783859](https://clinicaltrials.gov/study/NCT02783859) | Hospitalised Pneumonia With Extended Treatment (HOPE) Study | Phase 4 | Completed | 314 | Menzies School of Health Research | 2016-06 – 2022-12 |
| [NCT07202052](https://clinicaltrials.gov/study/NCT07202052) | Role of Antibiotic Therapy or Immunoglobulin On iNfections in hAematoLogy Platform Trial (RATIONAL-PT) | Phase 2/3 | Recruiting | 900 | Royal Adelaide Hospital · Austin Hospital · Northern Health | 2025-05-06 – 2027-03-31 |
| [NCT07202091](https://clinicaltrials.gov/study/NCT07202091) | Role of Antibiotic Therapy or Immunoglobulin On iNfections in hAematoLogy Immunoglobulin Stopping or Extension (Stop Ig) | Phase 2/3 | Recruiting | 900 | Royal Adelaide Hospital · Austin Hospital · Northern Health | 2025-05-06 – 2027-03-31 |
| [NCT05678621](https://clinicaltrials.gov/study/NCT05678621) | Role of Antibiotic Therapy or Immunoglobulin On iNfections in hAematoLogy: Immunoglobulin Stopping or Extension | Phase 2/3 | Recruiting | 300 | Canberra Hospital · Concord Hospital · Royal North Shore and 4 more site(s) | 2022-11-30 – 2027-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 5 record(s) found; 5 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-clavulanic_acid-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1891M | AMCLAVOX DUO 500/125 | Amoxicillin + clavulanic acid | Tablet containing 500 mg amoxicillin (as trihydrate) with 125 mg clavulanic acid (as potassium clavulanate) | Valid |
| 1892N | Curam | Amoxicillin + clavulanic acid | Powder for oral suspension containing 125 mg amoxicillin (as trihydrate) with 31.25 mg clavulanic acid (as potassium cl… | Valid |
| 5006L | APO-Amoxycillin and Clavulanic Acid | Amoxicillin + clavulanic acid | Tablet containing 875 mg amoxicillin (as trihydrate) with 125 mg clavulanic acid (as potassium clavulanate) | Valid |
| 5008N | AMCLAVOX DUO 500/125 | Amoxicillin + clavulanic acid | Tablet containing 500 mg amoxicillin (as trihydrate) with 125 mg clavulanic acid (as potassium clavulanate) | Valid |
| 5009P | Curam | Amoxicillin + clavulanic acid | Powder for oral suspension containing 125 mg amoxicillin (as trihydrate) with 31.25 mg clavulanic acid (as potassium cl… | Valid |
| 5011R | Augmentin Duo 400 | Amoxicillin + clavulanic acid | Powder for oral suspension containing 400 mg amoxicillin (as trihydrate) with 57 mg clavulanic acid (as potassium clavu… | Valid |
| 8254K | APO-Amoxycillin and Clavulanic Acid | Amoxicillin + clavulanic acid | Tablet containing 875 mg amoxicillin (as trihydrate) with 125 mg clavulanic acid (as potassium clavulanate) | Valid |
| 8319W | Augmentin Duo 400 | Amoxicillin + clavulanic acid | Powder for oral suspension containing 400 mg amoxicillin (as trihydrate) with 57 mg clavulanic acid (as potassium clavu… | Valid |
| 11933C | APO-Amoxycillin and Clavulanic Acid | Amoxicillin + clavulanic acid | Tablet containing 875 mg amoxicillin (as trihydrate) with 125 mg clavulanic acid (as potassium clavulanate) | Valid |
| 11941L | AMCLAVOX DUO 500/125 | Amoxicillin + clavulanic acid | Tablet containing 500 mg amoxicillin (as trihydrate) with 125 mg clavulanic acid (as potassium clavulanate) | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

---

<!-- review:begin au-lf-20261225-clavulanic_acid-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Clavulanic Acid the data hold 10 PBS item(s): 10 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet containing 875 mg amoxicillin (as trihydrate) with 125 mg clavulanic acid (as potassium clavulanate) | 3 |
| Form and strength | Tablet containing 500 mg amoxicillin (as trihydrate) with 125 mg clavulanic acid (as potassium clavulanate) | 3 |
| Form and strength | Powder for oral suspension containing 125 mg amoxicillin (as trihydrate) with 31.25 mg clavulanic acid (as potassium clavulanate) per 5 mL, 75 mL | 2 |
| Form and strength | Powder for oral suspension containing 400 mg amoxicillin (as trihydrate) with 57 mg clavulanic acid (as potassium clavulanate) per 5 mL, 60 mL | 2 |
| Brand listed on the PBS | APO-Amoxycillin and Clavulanic Acid | 3 |
| Brand listed on the PBS | AMCLAVOX DUO 500/125 | 3 |
| Brand listed on the PBS | Curam | 2 |
| Brand listed on the PBS | Augmentin Duo 400 | 2 |
| Ingredient(s) | Amoxicillin + clavulanic acid | 10 |

Source: PBS Schedule items as held in the data used for this report; counted over 10 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-clavulanic_acid-1 -->

## Safety Considerations

The following scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence; they do not come from product label text.

- **Disease associations listed as contraindications or cautions:** kidney disease, liver disease, gallbladder disease, cholestasis (including benign recurrent and familial intrahepatic forms), *Clostridium difficile* colitis, perinatal necrotising enterocolitis, pyoureter, infectious mononucleosis, and chronic Epstein-Barr virus infection syndrome.
- **Drug Interactions:** 16 interactions were identified.
  - **Major:** leflunomide, teriflunomide
  - **Moderate:** methotrexate, tioguanine, epirubicin, clofarabine, trabectedin, idelalisib, brentuximab vedotin, asparaginase (*E. coli*), pegaspargase, interferon beta-1a, interferon beta-1b, peginterferon beta-1a, naltrexone, balsalazide

Please refer to the TGA-approved Product Information (PI) for authoritative warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The mechanism is sound, and 1980s studies showed high cure rates for gonococcal urethritis. The evidence is old, small and not from Phase 3 RCTs, and current guidelines favour ceftriaxone because of widespread resistance. The other nine predictions have no human trial evidence or lack a plausible mechanism (for example, Ureaplasma urethritis, celiac trunk compression syndrome and abdominal ectopic pregnancy).

**To proceed, the following is needed:**
- Current Australian gonococcal resistance surveillance data for amoxicillin-clavulanate
- Comparison with current guideline-recommended therapy
- Mechanism of action data and TGA Product Information warnings and contraindications (currently missing)
- The approved indication text for the ARTG entry

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1003 (clavulanate potassium): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1003) |
| 2026-12-25 | PBS listing facts for Australia (counted over 10 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

