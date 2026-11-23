---
layout: whitepaper
title: "When a NAM is fit for purpose: FDA's 2026 draft guidance and the evidence behind regulatory decisions"
summary: "FDA's March 2026 draft guidance on new approach methodologies provides a timely framework for evaluating human relevance, context of use, technical performance and study integrity. Reviewer case studies reveal why mechanistic insight and regulatory sufficiency are not interchangeable."
authors:
  - PharmaToxAI
date: 2026-11-23
published: true
pdf: ""
---

A human-cell assay may produce a reproducible signal, an organ-on-chip may reproduce a recognisable tissue phenotype, and a computational model may predict an adverse outcome with apparently strong retrospective performance. None of these observations establishes, by itself, that the method can support a particular regulatory decision.

In March 2026, the US Food and Drug Administration (FDA) issued the draft guidance *General Considerations for the Use of New Approach Methodologies in Drug Development*. Its importance is less a new experimental technique than an explicit focus on the evidence required to use a New Approach Methodology (NAM) in drug development. The document is a **draft, non-binding guidance, not for implementation**, and concerns FDA-regulated drug development; it should not be treated as a globally applicable validation standard or as a cosmetics regulation.

The document arrives alongside a revealing account from FDA/CDER/Office of New Drugs (OND) reviewers: *FDA/CDER/OND Experience With New Approach Methodologies (NAMs)*, first published online in November 2025. That article reports how NAM evidence has been used, where submissions fell short, and why a plausible mechanistic signal may be useful without being sufficient to replace an established nonclinical study.

Together, these primary sources offer a practical question for computational and experimental toxicology: **what evidence would make a result trustworthy for the decision it is expected to support?**

## Regulatory context: a draft framework, not a blanket approval

FDA's March 2026 draft guidance was announced in the Federal Register on 19 March 2026 under docket FDA-2025-D-6131. It describes a framework and general recommendations for the validation, design and reporting of NAMs used in drug development. Its stated scope does not cover the qualification of individual NAMs, and it does not address NAM use in drug discovery.

That scope matters. A model that is adequate for exploratory compound prioritisation may be insufficient to support an investigational new drug submission. Conversely, a method does not necessarily need to predict every clinical outcome to provide useful supportive evidence for a narrowly defined question.

The regulatory challenge is therefore not solved by declaring a technology “validated” in the abstract. Evidence must be evaluated relative to an intended **context of use (COU)**: the particular role of a method, its endpoint, population or chemical scope, and the decision informed by the result.

FDA's reviewers describe a spectrum of use, from methods that have replaced specific animal tests to NAM evidence used to refine clinical monitoring or investigate a mechanistic hypothesis. This is a more realistic picture than the idea of one universal replacement test.

## What FDA reviewers found in actual submissions

The CDER/OND article by Yao and colleagues is especially informative because it reports regulatory review experience rather than a technology developer's performance claim. The authors identify recurrent deficiencies: an insufficiently defined context of use; weak justification connecting the measured endpoint to a clinically meaningful effect; limited technical characterisation; and incomplete information on study or data integrity.

These limitations were not always fatal to every use of the data. Some NAM findings could still inform a mechanistic interpretation, a potential biomarker or the design of a clinical study. What they could not necessarily do was carry the full weight of a safety conclusion.

Several examples make the distinction concrete.

### Liver injury: useful mechanistic evidence, incomplete disease representation

In one anonymised drug-development case, serious liver injury occurred in patients with a rare disease despite an absence of comparable findings in standard nonhuman toxicology studies. The sponsor combined micropatterned co-cultures of primary human hepatocytes with computational simulations of drug disposition and hepatotoxicity.

The experimental platform measured multiple endpoints, including cell morphology, mitochondrial function, urea production, apoptosis, oxidative stress and extracellular markers. Computational work incorporated pharmacokinetic simulations and mechanistic information about bile-acid handling and mitochondrial dysfunction.

The findings were consistent with plausible mechanisms of hepatotoxicity and helped identify candidate susceptibility markers. Yet the reviewers identified important limits: the hepatocytes were not derived from patients with the disease, the culture did not reproduce the full disease physiology, the adequacy of donor number was insufficiently justified, and exposure conditions had uncertain relevance to the clinical regimen.

The NAMs therefore contributed **supportive mechanistic evidence**. The serious clinical findings, rather than the assay results, determined the consequential safety actions. The case illustrates why multiple endpoints and sophisticated simulations do not automatically resolve uncertainty about population relevance.

### Kidney-on-chip: measuring a mechanism without demonstrating benefit

A separate case used a microfluidic human kidney co-culture to investigate ischaemia–reperfusion injury and complement activation. The investigational product reduced complement activation in the system. However, that effect was not accompanied by an improvement in cellular injury or barrier integrity.

The assay demonstrated target-related activity, but the evidence did not establish that complement inhibition improved the disease-relevant functional outcome. The reviewers also noted missing biological components, including immune cells, and controls that were not sufficiently linked to the proposed mechanism.

This distinction is frequently overlooked in efficacy-oriented NAM studies: **target engagement, pathway modulation and phenotypic rescue are different endpoints**. A positive result at one level does not establish the next.

### Computational hepatotoxicity: a warning against interpreting negative predictions as reassurance

The same FDA reviewer article discusses a hypothetical weight-of-evidence application involving (Q)SAR predictions of hepatobiliary adverse effects. Multiple model systems, including expert rule-based and statistical approaches, were used with expert review.

The authors emphasise that the relevant hepatobiliary QSAR endpoints had not been qualified or validated for that proposed regulatory use. Positive predictions might justify additional scrutiny, but negative predictions could not be used to rule out drug-induced liver injury. A “no call” was also a meaningful outcome, reflecting the inability of a model to support a reliable prediction for a given compound.

For model developers, this is an important distinction between *model output* and *decision reliability*. A classifier's negative label is not a negative finding when the compound lies outside the model's domain or when the endpoint lacks sufficient external validation.

## Translating these lessons into method development

A defensible NAM development programme should begin with a question that can be evaluated experimentally or computationally. Consider three possible claims about a human liver model:

1. The system detects mitochondrial dysfunction after exposure to a reference compound.
2. The system distinguishes a predefined set of hepatotoxic from non-hepatotoxic reference compounds under specified conditions.
3. The system can replace a particular nonclinical safety study for a specified regulatory decision.

These claims require progressively different evidence. The first requires assay performance and biological specificity. The second additionally requires appropriate reference materials, independent evaluation, uncertainty estimates and an account of spectrum effects. The third demands a regulatory context, decision thresholds and evidence that the model's performance is sufficient for the consequences of an incorrect decision.

Technical characterisation should therefore be designed around the claim rather than added retrospectively. Relevant elements include:

- **Biological relevance:** justification of cell source, phenotype, differentiation state, metabolic competence, disease state and the relationship between the assay endpoint and the adverse outcome.
- **Exposure characterisation:** nominal versus measured concentration, protein binding, adsorption to plastic or microfluidic materials, metabolite formation and exposure duration.
- **Analytical validity:** signal range, limits of detection, repeatability, between-day and between-laboratory reproducibility, interference and missing-data handling.
- **Reference materials:** positive and negative controls that challenge the proposed biological mechanism, rather than merely producing any detectable response.
- **Uncertainty:** variability across donors, cell batches, experimental runs and prediction models, including explicit reporting of indeterminate outcomes.
- **Data integrity:** versioned protocols, raw-data traceability, exclusion criteria, model versions, code and auditability of analytical decisions.

For MTT, resazurin and other metabolic readouts, the biological claim must remain narrower than a direct viable-cell count unless independent evidence supports the stronger interpretation. For transcriptomic or imaging models, a predictive score is likewise only as interpretable as the endpoint labels and experimental conditions used to train it.

## Computational NAMs and the OECD QSAR Assessment Framework

Although FDA's draft guidance addresses NAMs broadly, computational predictions have their own established evaluation practices.

The OECD's * (Q)SAR Assessment Framework*, second edition, published in November 2024 as Series on Testing and Assessment No. 405, provides a harmonised approach to evaluating models, individual predictions and results based on multiple predictions. It introduces the QSAR Result Reporting Format (QRRF) for documenting integrated prediction results.

That framework is particularly relevant to machine-learning systems because strong cross-validation performance can coexist with unreliable predictions for new chemical series. Dataset leakage, duplicated compounds, inconsistent endpoint definitions, narrow assay provenance and poorly calibrated uncertainty can all produce misleading estimates of generalisation.

An operational assessment should separate at least four questions:

**Is the model technically reproducible?** The complete input standardisation, descriptor generation, trained artefact and decision threshold should be recoverable.

**Is the prediction within the applicability domain?** This requires more than a single similarity threshold; chemical, endpoint and mechanistic coverage may diverge.

**How strong is the evidence for this individual compound?** Local performance, relevant analogues, conflicting predictions and experimental provenance can matter more than a global accuracy statistic.

**What decision is the prediction intended to influence?** A screening flag, a request for confirmatory testing and a waiver of an experimental study are not interchangeable regulatory actions.

The OECD framework and FDA's draft guidance address different jurisdictions and regulatory purposes. Their common methodological lesson is the importance of linking evidence quality to a clearly specified use, not an assertion that they create a single harmonised acceptance pathway.

## A practical evidence architecture for integrated NAM platforms

A platform combining QSAR, read-across, human-cell assays and PBPK models should preserve the provenance of each layer instead of collapsing all results into a single toxicity score.

A defensible record might contain the chemical structure and identity; formulation or mixture composition where relevant; assay method and version; exposure conditions; raw and normalised endpoint values; controls; quality flags; model inputs and outputs; applicability assessment; and the reasoning used to connect those observations to a decision.

In read-across, this also requires documentation of source substances, analogue selection, metabolic and mechanistic similarity, exposure differences, endpoint-specific evidence quality and uncertainty. Structural similarity alone cannot substitute for a biological rationale.

For PBPK-supported interpretation, the relevant quantity may be unbound concentration at the target tissue rather than nominal medium concentration. A plausible cellular mechanism does not establish clinical risk unless exposure and time scale are considered. Model-derived internal exposure estimates introduce their own parameter uncertainty and domain limits.

These are design requirements for traceability, not evidence that any particular integrated platform has already achieved regulatory qualification.

## What is established, and what remains unresolved?

The established evidence is that FDA has already used selected NAMs to support particular regulatory decisions and that its reviewers have identified recurring, concrete deficiencies in other submissions. The 2026 draft guidance offers a general framework for strengthening future submissions.

A reasonable interpretation is that **fit-for-purpose validation is more informative than a generic claim of human relevance or technological sophistication**. However, the draft does not establish acceptance criteria for every assay, and it does not guarantee that a method meeting a developer-defined performance threshold will be accepted for a particular submission.

Important unresolved questions include how to compare complex human models against imperfect clinical and animal reference data; how to evaluate rare or delayed adverse effects; how to quantify uncertainty when only a small number of donors is available; and how to update adaptive machine-learning models without undermining the reproducibility of prior regulatory decisions.

The scientific value of NAMs is already evident in their ability to investigate mechanisms, human-specific responses and exposure-dependent effects that conventional tests may inadequately capture. The next step is to demonstrate, for each intended decision, that the evidence is sufficiently complete, reproducible and biologically relevant to justify reliance on the result.

## References

1. U.S. Food and Drug Administration, Center for Drug Evaluation and Research. *General Considerations for the Use of New Approach Methodologies in Drug Development*. Draft Guidance for Industry, March 2026. Docket FDA-2025-D-6131. [Official FDA guidance page](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/general-considerations-use-new-approach-methodologies-drug-development).

2. U.S. Food and Drug Administration. *General Considerations for the Use of New Approach Methodologies in Drug Development; Draft Guidance for Industry; Availability*. *Federal Register*. 2026;91:13313–13314. [Federal Register notice](https://www.govinfo.gov/content/pkg/FR-2026-03-19/html/2026-05390.htm).

3. Yao J, Peretz J, Bebenek I, Avila A, Alapatt T, Lee B, Patel D, Brown P, Davis-Bruno K. *FDA/CDER/OND Experience With New Approach Methodologies (NAMs).* *International Journal of Toxicology*. Published online 13 November 2025; 2026, volume 45, issue 2. [https://doi.org/10.1177/10915818251384270](https://doi.org/10.1177/10915818251384270). Primary regulatory reviewer experience and case studies.

4. OECD. *(Q)SAR Assessment Framework: Guidance for the Regulatory Assessment of (Quantitative) Structure Activity Relationship Models and Predictions, Second Edition*. OECD Series on Testing and Assessment No. 405. OECD Publishing; 2024. [https://doi.org/10.1787/bbdac345-en](https://doi.org/10.1787/bbdac345-en).

5. Kovarich S, Gissi A, Browne P, Fuart-Gatnik M, Moncho S, et al. *QSAR in the AI Era: Reflections for Advancing Chemical Safety Assessment*. *Chemical Research in Toxicology*. 2026;39(6):1059–1071. [https://doi.org/10.1021/acs.chemrestox.6c00079](https://doi.org/10.1021/acs.chemrestox.6c00079). Perspective article used for contextual discussion, not as primary validation evidence.
