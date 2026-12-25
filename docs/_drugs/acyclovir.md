---
layout: default
title: Acyclovir
parent: Model Prediction Only (L5)
nav_order: 24
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Acyclovir: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). Approved use: Herpes simplex infections, herpes zoster, chickenpox, herpes labialis…"
monitor_inn: "acyclovir"
predicted_indications: ["punctate epithelial keratoconjunctivitis", "common wart", "post-infectious neuralgia", "hepatitis C induced liver cirrhosis", "eosinophilic pustular folliculitis", "sequela of COVID-19", "vulvovaginal candidiasis", "papular urticaria", "disease of orbital region", "epidemic keratoconjunctivitis"]
---

# Acyclovir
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

## Acyclovir: From Herpesvirus Infections to Punctate Epithelial Keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Acyclovir is an antiviral drug originally used to treat herpes simplex infections, herpes zoster (shingles), chickenpox, herpes labialis, herpes simplex encephalitis and genital herpes.
The TxGNN model's top-ranked prediction is **punctate epithelial keratoconjunctivitis**, but it has no supporting trials. The best-supported prediction is **common wart**, with **4 clinical trials** and a **published randomised controlled trial (RCT)** with several smaller comparative studies of intralesional acyclovir.
This report therefore evaluates the common wart prediction (rank 2) as the main candidate and covers the other predictions briefly.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Herpes simplex infections, herpes zoster, chickenpox, herpes labialis, herpes simplex encephalitis, genital herpes (the ARTG entry has no indication text recorded) |
| Predicted New Indication | Common wart (the top-ranked prediction, punctate epithelial keratoconjunctivitis, has no clinical support) |
| TxGNN Prediction Score | 0.9946 for common wart (0.9967 for punctate epithelial keratoconjunctivitis) |
| Evidence Level | L5 (common wart) |
| Australia Market Status | Listed on the PBS Schedule (6 of 6 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | 6 (valid: 6) |
| Recommended Decision | Proceed with Guardrails (as a research question, not for routine use) |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for acyclovir: "Acyclovir is a synthetic purine nucleoside analogue with in vitro and in vivo inhibitory activity against herpes simplex virus types 1 (HSV-1), 2 (HSV-2), and varicella-zoster virus (VZV). The inhibitory activity of acyclovir is highly selective due to its affinity for the enzyme thymidine kinase (TK) encoded by HSV and VZV." ([DailyMed: acyclovir prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=499c6a98-0614-4ded-8526-909942bae8a4), label version 2026-06-26; accessed 2026-11-19.) Acyclovir is a nucleoside analogue (a guanosine analogue) that is known to work against herpes simplex virus and varicella-zoster virus. Its efficacy in these infections is established.

Common warts are caused by human papillomavirus (HPV), a DNA virus. HPV does not have the viral thymidine kinase that acyclovir normally relies on to be activated, so a direct antiviral effect is unlikely. Proposed explanations for the observed effect of intralesional (injected into the lesion) or oral acyclovir include non-specific immune stimulation and a local irritation-triggered immune response. These explanations are hypotheses rather than established mechanisms.

The clinical signal is nonetheless consistent. Several small randomised studies have compared intralesional acyclovir with cryotherapy, Candida antigen, vitamin D3, 5-fluorouracil, HPV vaccine, hepatitis B vaccine and PPD immunotherapy. These trials are small (40–92 participants), mostly single-centre, and several have unknown registry status. Confirmatory Phase 3 evidence is lacking.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT06261684](https://clinicaltrials.gov/study/NCT06261684) | Phase 2/3 | Unknown | 92 | Intralesional acyclovir vs cryotherapy in plantar warts (RCT); published as PMID 40889709 |
| [NCT05429151](https://clinicaltrials.gov/study/NCT05429151) | Phase 4 | Unknown | 40 | Intralesional acyclovir vs Candida antigen in plantar warts, with dermoscopic assessment |
| [NCT07448844](https://clinicaltrials.gov/study/NCT07448844) | Phase 4 | Recruiting | 40 | Intralesional vitamin D3 vs acyclovir in cutaneous viral warts (people aged 12 and over); no results yet |
| [NCT05324904](https://clinicaltrials.gov/study/NCT05324904) | Not specified | Unknown | 44 | Intralesional vitamin D3 vs acyclovir in plantar warts |

No ANZCTR identifiers were available in the data compiled for this report.

For **disease of orbital region** (rank 9, mostly herpetic eye disease), the relevant registered trials are small:

| Trial Number | Phase | Status | Enrolment | Key Findings |
|---------|------|------|------|---------|
| [NCT06757907](https://clinicaltrials.gov/study/NCT06757907) | Not specified | Completed | 20 | Topical ganciclovir vs systemic acyclovir in herpetic keratitis (acyclovir is the comparator) |
| [NCT03389191](https://clinicaltrials.gov/study/NCT03389191) | Not specified | Unknown | 30 | Oral acyclovir in refractory viral uveitis |
| [NCT05313828](https://clinicaltrials.gov/study/NCT05313828) | Not specified | Unknown | 40 | Comparison of treatment modalities for dendritic viral ulcer |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [40889709](https://pubmed.ncbi.nlm.nih.gov/40889709/) | 2026 | RCT | J Am Acad Dermatol | Intralesional acyclovir vs cryotherapy in plantar warts |
| [40488756](https://pubmed.ncbi.nlm.nih.gov/40488756/) | 2025 | RCT/Comparative | Arch Dermatol Res | Intralesional acyclovir vs intralesional 5-fluorouracil in recalcitrant warts |
| [40056255](https://pubmed.ncbi.nlm.nih.gov/40056255/) | 2025 | RCT/Comparative | Arch Dermatol Res | Intralesional acyclovir vs quadrivalent HPV vaccine in recalcitrant cutaneous warts (60 patients) |
| [38822848](https://pubmed.ncbi.nlm.nih.gov/38822848/) | 2024 | RCT | Arch Dermatol Res | Intralesional acyclovir vs hepatitis B vaccine in resistant plantar warts (48 patients) |
| [41686619](https://pubmed.ncbi.nlm.nih.gov/41686619/) | 2026 | Systematic review and network meta-analysis | Medicine | Comparison of treatment modalities for cutaneous warts, including intralesional acyclovir |
| [37303436](https://pubmed.ncbi.nlm.nih.gov/37303436/) | 2023 | Comparative study | Cureus | Intralesional acyclovir vs intralesional PPD immunotherapy in viral warts |
| [34412535](https://pubmed.ncbi.nlm.nih.gov/34412535/) | 2022 | Clinical study | J Cutan Med Surg | Intralesional acyclovir as a potential option for cutaneous warts |
| [38793636](https://pubmed.ncbi.nlm.nih.gov/38793636/) | 2024 | Case series and review | Viruses | Remission of HPV-related disease (e.g. penile condyloma) with acyclovir or valaciclovir |
| [26885794](https://pubmed.ncbi.nlm.nih.gov/26885794/) | 2016 | Case report | J Drugs Dermatol | Persistent plantar warts resolved after oral acyclovir given for herpes zoster |
| [6467981](https://pubmed.ncbi.nlm.nih.gov/6467981/) | 1984 | Report | Cutis | Verrucae vulgares and acyclovir ointment |

Evidence for the other predictions is weak:
- **Punctate epithelial keratoconjunctivitis (rank 1):** the two retrieved papers concern microsporidial keratoconjunctivitis and corneal lipidosis in AIDS, and neither supports acyclovir use.
- **Sequela of COVID-19 (rank 6):** the literature mostly describes herpesvirus reactivation during or after COVID-19, where acyclovir treats the herpesvirus. One hypothesis paper ([35446232](https://pubmed.ncbi.nlm.nih.gov/35446232/)) is speculative.
- **Disease of orbital region (rank 9):** only case reports and a review of herpes zoster ophthalmicus, which largely extends the approved zoster indication.
- **Hepatitis C cirrhosis, vulvovaginal candidiasis, epidemic keratoconjunctivitis:** acyclovir has no expected activity against HCV, Candida or adenovirus, and the retrieved papers give no acyclovir-specific support.
- **Post-infectious neuralgia, eosinophilic pustular folliculitis, papular urticaria:** no trials or literature were retrieved.

---

<!-- review:begin au-lt-20261225-acyclovir-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Acyclovir as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT00769314](https://clinicaltrials.gov/study/NCT00769314) | Phase 3 Clinical Study for the Treatment of Cold Sore | Phase 3 | Completed | 1727 | Taylor Square Private Clinic · Central Brunswick Medical Centre | 2007-05 – 2009-08 |
| [NCT00001038](https://clinicaltrials.gov/study/NCT00001038) | A Study of Valacyclovir Hydrochloride in the Prevention of Life-Threatening Cytomegalovirus Disease in HIV-Infected Patients | Phase 3 | Completed | 1200 | Saint Vincent's Hosp Med Centre | – |
| [NCT03443869](https://clinicaltrials.gov/study/NCT03443869) | Letermovir Versus Valganciclovir to Prevent Human Cytomegalovirus Disease in Kidney Transplant Recipients (MK-8228-002) | Phase 3 | Completed | 601 | Royal Prince Alfred Hospital ( Site 0005) · Westmead Hospital ( Site 0006) · Princess Alexandra Hospital ( Site 0004) and 3 more site(s) | 2018-05-03 – 2022-04-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 3 record(s) found; 3 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-acyclovir-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 1002R | XOROX | Aciclovir | Eye ointment 30 mg per g, 4.5 g | Valid |
| 1003T | Aciclovir Sandoz | Aciclovir | Tablet 200 mg | Valid |
| 1007B | Aciclovir Sandoz | Aciclovir | Tablet 200 mg | Valid |
| 1052J | Aciclovir Sandoz | Aciclovir | Tablet 800 mg | Valid |
| 1555W | APO-Aciclovir | Aciclovir | Tablet 200 mg | Valid |
| 5501M | XOROX | Aciclovir | Eye ointment 30 mg per g, 4.5 g | Valid |

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

The current PBS items are eye ointments (XOROX) and oral tablets (200 mg and 800 mg). There is no intralesional product in the data compiled for this report, so the route used in the wart studies (injection into the lesion) does not match the listed forms. Route compatibility has not been assessed.

<!-- review:begin au-lic-20261117-acyclovir-1 -->

> **Review correction (2026-11-17)**: Originally stated: "The only registered product is an ophthalmic ointment. There is no registered intralesional or oral product in the data compiled for this report, so the route used in the wart studies (injection into the lesion) does not match the registered form." Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261117-acyclovir-1 -->

---

<!-- review:begin au-lf-20261225-acyclovir-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Acyclovir the data hold 6 PBS item(s): 6 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Tablet 200 mg | 3 |
| Form and strength | Eye ointment 30 mg per g, 4.5 g | 2 |
| Form and strength | Tablet 800 mg | 1 |
| Brand listed on the PBS | Aciclovir Sandoz | 3 |
| Brand listed on the PBS | XOROX | 2 |
| Brand listed on the PBS | APO-Aciclovir | 1 |
| Ingredient(s) | Aciclovir | 6 |

Source: PBS Schedule items as held in the data used for this report; counted over 6 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-acyclovir-1 -->

## Safety Considerations

- **Contraindications suggested by the knowledge graph (not label text):** the TxGNN knowledge graph links acyclovir to a long list of conditions, including hypertension, kidney disease and impaired renal function, diabetes mellitus and diabetic ketoacidosis, hyperglycaemia, adrenocortical insufficiency (Addison disease), obesity, stroke and cerebrovascular disorders, myocardial infarction, haemolytic-uraemic syndrome, thrombocytopenic purpura, peripheral vascular disease and skin atrophy. These come from graph relationships, not product labelling, and should be verified against the Product Information.
- **Drug interactions:** 454 interactions were identified. The Moderate-level interactions are with balsalazide, mesalazine, olsalazine, sulfasalazine and trospium. Other listed interactions have an unclassified severity, including amphotericin B, mannitol, calcitriol, metformin, glimepiride, rosiglitazone, morphine, doxycycline, epinephrine and the proton pump inhibitors omeprazole, pantoprazole and lansoprazole.

For key warnings and label contraindications, please refer to the TGA-approved Product Information (PI) for safety information.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails** (for common wart, as a research question only; Hold for all other predictions)

**Rationale:**
- Several small randomised studies, including a published RCT against cryotherapy, point in a consistent direction for intralesional acyclovir in warts. However, the trials are small and mostly single-centre, the mechanism is unclear, and no Phase 3 confirmation exists. The other nine predictions have little or no supporting evidence and should be held. The herpetic eye conditions (orbital region) largely extend existing approved uses.

**To proceed, the following is needed:**
- A larger, multicentre, preferably placebo- or standard-of-care-controlled Phase 3 trial of intralesional acyclovir in warts, with long-term recurrence follow-up
- Clarification of the mechanism of action, since the standard antiviral mechanism does not apply to HPV
- A formulation and route assessment, because the listed PBS items are eye ointments and oral tablets and no injectable product was identified
- Review of the TGA Product Information for warnings and contraindications, which were not available in the data compiled for this report
- Verification of the knowledge-graph contraindications and the interaction list against the PI, particularly for patients with renal impairment

<!-- review:begin au-lic-20261124b-acyclovir-1 -->

> **Review correction (2026-11-24)**: Originally stated: "because the only ARTG-listed product is an eye ointment and no injectable or oral product was identified" Corrected: the earlier wording described the dosage forms of only the PBS items originally collected for this page. The current PBS items for this ingredient include other dosage forms (PBS public data API, Schedule effective 2026-11-01). PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/).

<!-- review:end au-lic-20261124b-acyclovir-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-17 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: acyclovir prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=499c6a98-0614-4ded-8526-909942bae8a4) |
| 2026-11-24 | Corrected: dosage forms updated to the current PBS Schedule | Corrected | [PBS public data API – items, Schedule 4753 (effective 2026-11-01) (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items); [PBS Schedule](https://www.pbs.gov.au/) |
| 2026-12-25 | PBS listing facts for Australia (counted over 6 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

