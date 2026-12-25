---
layout: default
title: Apomorphine
parent: Model Prediction Only (L5)
nav_order: 55
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Apomorphine: predicted new indication polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis (evidence level L5). Approved use: Parkinson's disease (and related parkinsonian syndromes). The Austral…"
monitor_inn: "Apomorphine"
predicted_indications: ["polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "congenital disorder of glycosylation with defective fucosylation", "retinal dystrophy with or without extraocular anomalies", "Charcot-Marie-Tooth disease, demyelinating, type 1G", "schizophrenia", "myopia X-linked", "atypical glycine encephalopathy", "myopia 26, X-linked, female-limited", "syndromic myopia", "hydranencephaly (disease)"]
---

# Apomorphine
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

## Apomorphine: From Parkinson's Disease to Polymicrogyria, Perisylvian, with Cerebellar Hypoplasia and Arthrogryposis
{: .text-alpha }

## One-Sentence Summary

Apomorphine is a dopamine agonist originally used to treat Parkinson's disease.
The TxGNN model predicts it may be effective for **schizophrenia**, but only **indirect, mostly historical literature (19 publications)** and **no registered clinical trials** currently relate to this direction.
The predicted effect runs against the usual treatment logic, so this remains a research question rather than a ready candidate.

*Note: The top-ranked TxGNN prediction (polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis) has no trials or literature and no identifiable mechanistic link. This report therefore focuses on the highest-ranked prediction with literature, schizophrenia (rank 5).*

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Parkinson's disease (and related parkinsonian syndromes). The Australian licence entry has no indication text recorded. |
| Predicted New Indication | polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis |
| TxGNN Prediction Score | 0.9969 |
| Evidence Level | L5 |
| Australia Market Status | Listed on the PBS Schedule (at least 20 items) – TGA (ARTG) registration status is not included in this data |
| Number of PBS Items | at least 20 |
| Recommended Decision | Hold (research question only) |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for apomorphine: "ONAPGO is a non-ergoline dopamine agonist with high in vitro binding affinity for the dopamine D4 receptor, and moderate affinity for the dopamine D2, D3, and D5, and adrenergic α1D, α2B, α2C receptors. The precise mechanism of action of ONAPGO as a treatment for Parkinson's disease is unknown, although it is believed to be due to stimulation of post-synaptic dopamine D2-type receptors within the caudate-putamen in the brain." ([DailyMed: Onapgo (apomorphine hydrochloride) prescribing information, MDD US Operations, LLC, a subsidiary of Supernus Pharmaceuticals, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f3552b6e-5ae7-4993-aa1a-e399c4a7080a), label version 2026-10-05; accessed 2026-11-19.) Apomorphine is known as a direct-acting D1/D2 dopamine receptor agonist, and its efficacy in Parkinson's disease is established. The dopamine system is also central to the dopamine hypothesis of schizophrenia, so the target system is plausibly relevant. This is likely what drives the model's prediction.

The direction of effect is the main concern. The dopamine hypothesis implicates enhanced dopamine function in positive symptoms, and established antipsychotics block D2 receptors. A dopamine agonist would therefore be expected to worsen psychosis. A 2001 review (PMID 11394190) describes this as a "dilemma", finding little evidence that apomorphine at doses stimulating postsynaptic receptors induces psychosis. Some older work explored low-dose effects mediated through dopamine autoreceptors, which might reduce dopamine activity.

The older studies mainly used apomorphine as a probe of dopamine receptor sensitivity, not as a therapy. Where treatment was tested, results were negative or inconclusive (see below). The prediction is therefore best viewed as a hypothesis, not a supported repurposing opportunity.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

The data compiled for this report include 19 publications. The most relevant are listed below (up to 10, prioritising clinical studies and reviews).

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [6372737](https://pubmed.ncbi.nlm.nih.gov/6372737/) | 1984 | Clinical study | Arch Gen Psychiatry | Low-dose apomorphine (0.75 mg subcutaneously) versus placebo in 25 male patients with schizophrenia; no significant improvement or deterioration in psychotic or tardive dyskinetic symptoms |
| [6682989](https://pubmed.ncbi.nlm.nih.gov/6682989/) | 1983 | Clinical study (double-blind) | Prog Neuropsychopharmacol Biol Psychiatry | Low-dose apomorphine (0.01 mg/kg) in 12 chronic patients; no overall difference from placebo, though anxiety and depression subscales improved |
| [1099172](https://pubmed.ncbi.nlm.nih.gov/1099172/) | 1975 | Double-blind study | J Neurol Neurosurg Psychiatry | 40 men (mainly alcoholics) given apomorphine 1 mg or placebo for 14 days; no depression or schizophrenic symptoms developed |
| [6718635](https://pubmed.ncbi.nlm.nih.gov/6718635/) | 1984 | Clinical study/Review (design unclear) | Psychopharmacol Bull | Apomorphine and schizophrenia (abstract not available) |
| [6115735](https://pubmed.ncbi.nlm.nih.gov/6115735/) | 1980 | Not classified | Commun Psychopharmacol | Apomorphine in schizophrenia (abstract not available) |
| [11394190](https://pubmed.ncbi.nlm.nih.gov/11394190/) | 2001 | Review/Commentary | J Psychiatry Neurosci | Little or no evidence that apomorphine induces psychosis or worsens symptoms at postsynaptic doses; discusses the tension with the dopamine hypothesis |
| [540209](https://pubmed.ncbi.nlm.nih.gov/540209/) | 1979 | Neuroendocrine study | Br J Psychiatry | Growth hormone and prolactin responses to apomorphine used as research probes in schizophrenia |
| [12727131](https://pubmed.ncbi.nlm.nih.gov/12727131/) | 2003 | Clinical study | Psychoneuroendocrinology | Hormone responses to apomorphine in 20 untreated inpatients with schizophrenia versus controls, relating dopamine and serotonin function to symptom clusters |
| [30805732](https://pubmed.ncbi.nlm.nih.gov/30805732/) | 2019 | Review | J Neural Transm | Background review of classical dopamine agonists, including parenteral apomorphine in Parkinson's disease |
| [33571431](https://pubmed.ncbi.nlm.nih.gov/33571431/) | 2021 | Structural/basic research | Cell | Cryo-EM structures of D1 and D2 receptor signalling complexes; background pharmacology only |

The remaining publications are animal or model studies, or concern other agents (for example BPC 157, clozapine and aripiprazole), and do not directly support the prediction.

<!-- review:begin au-lt-20261225-apomorphine-1 -->

## Registered Clinical Trials in Australia

This table lists the interventional clinical trials registered on ClinicalTrials.gov that name Apomorphine as an intervention and have at least one trial site in Australia. It differs from the «Clinical Trial Evidence» section on this page, which covers trials of the indications predicted by the model and is not filtered by country; this table answers a different question: whether this medicine has registered trials in Australia. Trial titles and site names are copied from the registry and are not rewritten. A trial registration is not evidence that the medicine works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry number | Trial title | Phase | Status | Enrolment | Trial sites in Australia | Period |
|------|------|------|------|------|------|------|
| [NCT07422675](https://clinicaltrials.gov/study/NCT07422675) | SAD Study in Patients With Parkinson's Disease and Motor Fluctuations | Phase 1 | Recruiting | 40 | CMAX · Monash | 2026-02-01 – 2027-01-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Australia AND AREA[StudyType]INTERVENTIONAL). 1 record(s) found; 1 shown, ordered by phase and enrolment. Accessed 2026-12-25

<!-- review:end au-lt-20261225-apomorphine-1 -->

## Australia Market Information

<!-- licenses:begin -->

| PBS Item Code | Product Name | Ingredients | Dosage Form | Status |
|------|------|------|------|------|
| 10950H | Movapo PFS | Apomorphine | Solution for subcutaneous infusion containing apomorphine hydrochloride hemihydrate 50 mg in 10 mL pre-filled syringe | Valid |
| 10971K | Movapo PFS | Apomorphine | Solution for subcutaneous infusion containing apomorphine hydrochloride hemihydrate 50 mg in 10 mL pre-filled syringe | Valid |
| 11083H | Apomine Solution for Infusion | Apomorphine | Injection containing apomorphine hydrochloride hemihydrate 100 mg in 20 mL | Valid |
| 11093W | Apomine Solution for Infusion | Apomorphine | Injection containing apomorphine hydrochloride hemihydrate 100 mg in 20 mL | Valid |
| 11475Y | Movapo Pen | Apomorphine | Solution for subcutaneous injection containing apomorphine hydrochloride 30 mg in 3 mL pre-filled pen | Valid |
| 11477C | Movapo Pen | Apomorphine | Solution for subcutaneous injection containing apomorphine hydrochloride 30 mg in 3 mL pre-filled pen | Valid |
| 11672H | Apomine Intermittent | Apomorphine | Solution for subcutaneous injection containing apomorphine hydrochloride 30 mg in 3 mL pre-filled pen | Valid |
| 11688E | Apomine Intermittent | Apomorphine | Solution for subcutaneous injection containing apomorphine hydrochloride 30 mg in 3 mL pre-filled pen | Valid |
| 12133N | Apomine Intermittent | Apomorphine | Solution for subcutaneous injection containing apomorphine hydrochloride 30 mg in 3 mL pre-filled pen | Valid |
| 12137T | Movapo Pen | Apomorphine | Solution for subcutaneous injection containing apomorphine hydrochloride 30 mg in 3 mL pre-filled pen | Valid |
| 12142C | Apomine Solution for Infusion | Apomorphine | Injection containing apomorphine hydrochloride hemihydrate 100 mg in 20 mL | Valid |
| 12306Q | Movapo | Apomorphine | Injection containing apomorphine hydrochloride hemihydrate 50 mg in 5 mL | Valid |
| 12319J | Movapo PFS | Apomorphine | Solution for subcutaneous infusion containing apomorphine hydrochloride hemihydrate 50 mg in 10 mL pre-filled syringe | Valid |
| 14309D | Apomine Intermittent | Apomorphine | Solution for subcutaneous injection containing apomorphine hydrochloride 30 mg in 3 mL pre-filled pen | Valid |
| 14375N | Apomine Solution for Infusion | Apomorphine | Injection containing apomorphine hydrochloride hemihydrate 100 mg in 20 mL | Valid |
| 14377Q | Movapo PFS | Apomorphine | Solution for subcutaneous infusion containing apomorphine hydrochloride hemihydrate 50 mg in 10 mL pre-filled syringe | Valid |
| 14407G | Movapo | Apomorphine | Injection containing apomorphine hydrochloride hemihydrate 50 mg in 5 mL | Valid |
| 14485J | Movapo Pen | Apomorphine | Solution for subcutaneous injection containing apomorphine hydrochloride 30 mg in 3 mL pre-filled pen | Valid |
| 15111H | MOVAPO POD | Apomorphine | Injection containing apomorphine hydrochloride hemihydrate 100 mg in 20 mL | Valid |
| 15118Q | MOVAPO POD | Apomorphine | Injection containing apomorphine hydrochloride hemihydrate 100 mg in 20 mL | Valid |

The table shows 20 of 24 PBS items for this ingredient in these data (items on the current PBS Schedule first).

Source: PBS Schedule, PBS public data API (Department of Health, Disability and Ageing); product names, ingredients and dosage forms as recorded there. "Valid" means the item is on the current PBS Schedule; TGA (ARTG) registration status is not included in these data.

<!-- licenses:end -->

<!-- review:begin au-lf-20261225-apomorphine-1 -->

## PBS Listing Facts for Australia

This table is generated by a program from the PBS listing data used in this report. For Apomorphine the data hold 20 PBS item(s): 20 currently listed and 0 no longer on the PBS Schedule. The counts below cover only the items currently listed, and the values in the «Value» column are copied from the PBS wording. These are Pharmaceutical Benefits Scheme listings, not TGA (ARTG) registrations; the ARTG registration status is not part of this data.

| Category | Value (PBS wording) | Items currently listed |
|------|------|------|
| Form and strength | Solution for subcutaneous injection containing apomorphine hydrochloride 30 mg in 3 mL pre-filled pen | 8 |
| Form and strength | Injection containing apomorphine hydrochloride hemihydrate 100 mg in 20 mL | 6 |
| Form and strength | Solution for subcutaneous infusion containing apomorphine hydrochloride hemihydrate 50 mg in 10 mL pre-filled syringe | 4 |
| Form and strength | Injection containing apomorphine hydrochloride hemihydrate 50 mg in 5 mL | 2 |
| Brand listed on the PBS | Movapo PFS | 4 |
| Brand listed on the PBS | Apomine Solution for Infusion | 4 |
| Brand listed on the PBS | Movapo Pen | 4 |
| Brand listed on the PBS | Apomine Intermittent | 4 |
| Brand listed on the PBS | Movapo | 2 |
| Brand listed on the PBS | MOVAPO POD | 2 |
| Ingredient(s) | Apomorphine | 20 |

Source: PBS Schedule items as held in the data used for this report; counted over 20 item(s) currently listed in Australia. The program recalculates the table whenever the PBS data change. Accessed 2026-12-25

<!-- review:end au-lf-20261225-apomorphine-1 -->

## Safety Considerations

Product Information warnings and contraindications were not available in the data compiled for this report. Please refer to the TGA-approved Product Information (PI) for full safety information.

**Contraindications from the knowledge graph (not label text):** the TxGNN knowledge graph lists contraindication links to the following conditions. These must be verified against the PI.
- Psychiatric: psychotic disorder, schizophreniform disorder, schizoaffective disorder, mental disorder, substance abuse/dependence. These are directly relevant to the proposed schizophrenia indication.
- Cardiovascular: long QT syndrome (including familial), torsades de pointes, orthostatic hypotension, postural orthostatic tachycardia syndrome, coronary artery disease, cerebrovascular disorder
- Neurological: multiple system atrophy, drug-induced dyskinesia
- Other: liver disease, gallbladder disease, impaired renal function disease, potassium deficiency disease, priapism

**Drug interactions:** the interaction query returned 100 entries. The main ones in the data reviewed:
- **Major:** alosetron, cisapride, dolasetron, granisetron (QT prolongation or related concerns are plausible; verify against the PI)
- **Moderate:** famotidine, loperamide, bupropion, clarithromycin, levofloxacin, metoclopramide, dronabinol, and several laxatives (bisacodyl, castor oil, glycerin, lactitol, lactulose, magnesium citrate, magnesium hydroxide, mineral oil)
- **Minor:** metronidazole

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
- The schizophrenia prediction has no registered trials. The few historical treatment studies (1983–1984) found no significant benefit, and a dopamine agonist is expected to risk worsening psychosis. The knowledge graph also lists psychotic disorders as contraindications.
- The other nine predictions have no trials or literature, and most have no identifiable mechanistic link.

**To proceed, the following is needed:**
- Mechanism of action data (e.g. from DrugBank)
- TGA Product Information with warnings and contraindications, and the approved indication text for the ARTG entry
- A resolution of the safety question of psychosis worsening, for example through a review of the older low-dose autoreceptor hypothesis
- A justification for any new route or formulation, since the apomorphine PBS items in the data compiled for this report are subcutaneous injection and infusion products
- Only if a credible rationale emerges: a carefully designed early-phase study with close psychiatric monitoring

<!-- review:begin au-lic-20261201p-apomorphine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "since only a subcutaneous injectable is marketed in Australia" Fixed PBS item counts and statuses were removed (review 2026-12-01) because they change with the weekly PBS Schedule data; the Quick Overview and the PBS item table under Australia Market Information show the current number and status of PBS items. PBS listing does not show TGA (ARTG) registration status. Source: [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items).

<!-- review:end au-lic-20261201p-apomorphine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Australian data (the PBS Schedule of the Department of Health and Aged Care, and the TGA's ARTG). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Onapgo (apomorphine hydrochloride) prescribing information, MDD US Operations, LLC, a subsidiary of Supernus Pharmaceuticals, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f3552b6e-5ae7-4993-aa1a-e399c4a7080a) |
| 2026-12-01 | „only a subcutaneous injectable is marketed in Australia“ → „the PBS items in the data are subcutaneous injection and infusion products“ | Corrected | [PBS public data API – items (Department of Health, Disability and Ageing)](https://data-api.health.gov.au/pbs/api/v3/items) |
| 2026-12-25 | PBS listing facts for Australia (counted over 20 item(s) currently listed) | Added a sourced section | [PBS — Pharmaceutical Benefits Scheme (public data API)](https://www.pbs.gov.au/pbs/home) |
| 2026-12-25 | Registered trials in Australia: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---

