---
layout: whitepaper
title: "Predicting human skin permeability: why experimental context belongs in QSPR models"
summary: "Recent open skin-permeability datasets make it possible to distinguish molecular structure effects from experimental conditions. This paper examines endpoint definition, data curation, conditional modelling, validation and the limits of regulatory extrapolation."
authors:
  - PharmaToxAI
date: 2026-11-30
published: true
pdf: ""
---

Skin permeability is an unusually instructive problem for quantitative structure–property relationship (QSPR) modelling. A molecular structure can be represented consistently, but the permeability coefficient assigned to that structure depends on how the experiment was performed. A model trained on pooled measurements may consequently predict a property of the historical dataset rather than a well-defined transport experiment.

An April 2026 study by Asgarkhanova and colleagues brings this problem into focus. The authors combined information from SkinPiX and HuskinDB to develop a curated QSPR dataset containing 209 compounds, and evaluated their model against three additional experimental observations [1]. The accompanying data are openly available. This provides a useful opportunity to examine what a skin permeability model should predict, and how its performance should be assessed.

## The physical endpoint

For a homogeneous membrane of thickness L, under steady-state diffusion and ideal partitioning conditions, the permeability coefficient can be expressed as Kp = DK/L, where D is the effective diffusion coefficient and K is the membrane-to-vehicle partition coefficient. Kp has dimensions of length per time. Under sink conditions the steady-state mass flux J is approximately Kp multiplied by the donor concentration.

Human skin is neither homogeneous nor an ideal membrane. Its stratum corneum contains a structured lipid matrix surrounding corneocytes, with additional transport resistance from deeper tissue. Molecular size, ionisation, partitioning and interactions with the vehicle influence transport. The effective coefficient measured in a diffusion cell also depends on the preparation and integrity of the tissue.

A useful historical baseline is the Potts–Guy relationship [2], which links permeability to molecular weight and octanol–water partitioning. Its simplicity makes it a valuable comparator for contemporary machine learning. However, a lipophilicity descriptor cannot capture every change in formulation, chemical activity or membrane preparation. Even an accurate estimate of Kp does not directly specify the fraction of a finite applied dose that will be absorbed.

The distinction matters for risk assessment. If Kp is reported in cm/h, a model predicting log10(Kp) must retain that convention. Converting a coefficient expressed in cm/s to cm/h adds log10(3600), approximately 3.56, to the logarithmic value. An unnoticed unit mismatch can exceed the error attributed to the model itself.

## What the recent datasets contribute

HuskinDB, published by Stepanov, Canipa and Wolber in 2020 [3], provides human skin permeation measurements with associated experimental information. Chedik and colleagues subsequently assembled an updated collection of permeability data from the literature [4]. These resources help move modelling beyond isolated tables of molecular structures and endpoint values.

The 2026 study [1] combines the two resources after selection and cleaning. Its data release [5] also includes the new measurements. The contribution is therefore both a predictive model and a reproducible starting point for further methodological work.

The three newly measured observations provide a prospective element to the evaluation. They are nevertheless too few to establish the reliability of predictions across broad chemical classes or experimental protocols. An independent evaluation on a larger, deliberately diverse set remains necessary. This is a limitation of the available evidence, not a reason to dismiss the dataset.

The literature search for this paper focused on the 2026 QSPR study, its underlying data resources and official dermal absorption guidance. The modelling strategies discussed below are methodological recommendations, not results of a new PharmaToxAI benchmark.

## Defining the prediction target before training

There are at least two defensible ways to formulate the problem.

A structure-only model estimates a representative log Kp for a molecule within a specified experimental domain. Repeated measurements may be summarised by their median, provided that the measurements are sufficiently comparable. This formulation is appropriate when screening new molecules and when experimental details are not yet known. Its uncertainty includes unresolved differences between experiments.

A conditional model instead estimates log Kp given molecular structure and a set of experimental variables. Candidate variables include donor and receptor pH, temperature, vehicle composition, skin preparation and anatomical origin. This approach is useful when the intended protocol is known, or when the aim is to compare predictions under different conditions.

The two targets should not be evaluated as though they were interchangeable. A conditional model has access to information unavailable to a structure-only predictor. Conversely, a median per compound can suppress real experimental differences and obscure a model's inability to reproduce them.

For ionisable compounds, pH deserves particular attention. Under ideal aqueous equilibrium, the neutral fraction of a monoprotic acid is 1/(1 + 10^(pH-pKa)); for a monoprotic base it is 1/(1 + 10^(pKa-pH)). These expressions provide physically interpretable features, but their use assumes a suitable pKa and does not fully describe partitioning, ion pairing or nonaqueous vehicles. The donor and receptor compartments can also have different roles in determining the observed flux.

A practical conditional model might use molecular descriptors together with these calculated fractions, temperature and categorical protocol descriptors. Interactions between structure and conditions can be learned with tree ensembles or neural networks. With small datasets, regularised regression and additive models deserve particular attention because they constrain the number of effects that can be estimated.

## Curation is part of the scientific model

The original measurement table should be retained alongside any modelling table. Each record should identify the chemical, source publication, reported value and units, tissue preparation, relevant experimental conditions and any transformation applied during cleaning.

Chemical standardisation requires care. Removing counterions can be appropriate for calculating descriptors of the parent molecule, but the administered salt or formulation may affect the experiment. The original chemical identity should remain available. Similarly, a missing pH is not evidence that the experiment was performed at physiological pH.

Measurements should be grouped by chemical identity before identifying duplicates. Exact repetitions of a published value across databases should not be treated as independent observations. Distinct measurements of the same molecule should be preserved when they represent different conditions. Where records cannot be reconciled, exclusion or explicit uncertainty is preferable to silently averaging them.

Values below analytical quantification limits require separate treatment. A reported upper bound is censored information, not an exact observation at the bound. Depending on the number of such records, censored regression, sensitivity analysis or a documented exclusion rule may be appropriate.

Missing experimental metadata also deserve examination as a potential source of bias. If particular laboratories report pH or tissue thickness more consistently than others, missingness can become a surrogate for publication provenance. A model exploiting that pattern may appear accurate during retrospective testing while failing in a new laboratory.

## Validation should reflect the intended use

A row-wise random split is especially problematic for a dataset containing multiple measurements per molecule. The same structure can occur in both training and test sets, allowing a model to exploit chemical identity even when experimental conditions differ. Such a split may be relevant to interpolation for already characterised compounds, but it is unsuitable as the sole evaluation of new-chemical prediction.

For a new-chemical application, all observations of a molecule should remain in the same fold. A second evaluation can separate structural clusters or scaffolds to investigate extrapolation. Scaffold grouping alone does not guarantee chemical dissimilarity, so nearest-neighbour similarity distributions should also be reported.

A publication-grouped or laboratory-grouped evaluation addresses a different question: whether a model transfers across experimental sources. Where enough data exist, an evaluation that excludes both familiar molecules and familiar sources is particularly informative. It will generally have fewer independent groups, making confidence intervals and transparent reporting important.

Preprocessing, descriptor selection, missing-value imputation and hyperparameter optimisation should be fitted within training folds. Nested cross-validation or an untouched external set is needed when comparing multiple candidate models. Repeated selection against the same external set eventually turns it into a development set.

A useful comparison would include:

- A historical physicochemical baseline, with the correct endpoint units.
- A regularised structure-only regression and a nonlinear descriptor model.
- A conditional model trained on the same eligible compounds and observations.
- A conditions-only diagnostic model to identify protocol or source effects.

The comparison should use identical outer folds and report the number of unique chemicals as well as the number of observations. Mean absolute error, root mean squared error and signed bias in log units are informative together. A log10 error of one corresponds to a tenfold discrepancy in permeability; an aggregate error metric should not obscure the frequency of large individual errors.

## Applicability and uncertainty

A permeability prediction has at least two relevant domains: chemical space and experimental space. A molecule may have close structural analogues in the training data while its intended vehicle, pH or membrane preparation lies outside the observed conditions.

Chemical similarity, descriptor ranges and local residuals can help characterise the first domain. The second requires explicit checks against the training protocols. For a conditional model, reporting both domains is more informative than a single binary applicability flag.

Prediction intervals can be estimated from grouped out-of-fold residuals or conformal calibration, provided the assumptions are appropriate. Standard conformal coverage depends on exchangeability between calibration and future examples; it cannot guarantee the same coverage under arbitrary shifts in chemistry or protocol. Coverage should therefore be examined separately for relevant chemical and experimental subgroups.

Repeated measurements also provide information about experimental variability. A model should not interpret disagreement between laboratories solely as an algorithmic failure. Conversely, high variability does not justify an uncalibrated prediction. Where possible, replicate variation and uncertainty in the estimated mean should be reported separately.

## Regulatory interpretation

OECD TG 428 describes experimental assessment of dermal absorption using excised skin [6]. Its supporting guidance [7] and the EFSA guidance for plant protection products [8] provide context for interpreting tissue preparation, exposure conditions and absorption measurements.

These documents address experimental and product-specific questions that cannot be resolved by a molecular permeability coefficient alone. A finite-dose experiment involves changing donor concentration, possible evaporation, depletion and retention in skin. The amount reaching receptor fluid is only one component of the mass balance. A QSPR estimate of steady-state permeability cannot automatically replace these measurements.

For early screening, a permeability model may help prioritise compounds, identify analogues or inform the parameterisation of a dermal exposure model. For a specific formulation or a consequential regulatory decision, its suitability depends on the endpoint, applicability domain, supporting evidence and jurisdiction. The recent QSPR study does not establish general regulatory acceptance of its model.

## Implications for experimental and computational development

A useful next step would be to select compounds for which competing models disagree, then measure permeability under controlled and documented conditions. Rather than choosing only compounds that maximise structural diversity, experimental selection could also target underrepresented ionisation states and protocol combinations. A small factorial experiment varying pH or vehicle for selected compounds could help separate molecular effects from experimental effects.

For PharmaToxAI, the practical design principle is to preserve measurement-level provenance while making both structure-only and conditional prediction possible. A model report should specify the endpoint, units, data version, splitting strategy, domain checks and uncertainty. Experimental follow-up can then address the particular limitation revealed by the prediction.

The 2026 open dataset makes this kind of comparison more feasible. Whether conditional modelling improves prospective accuracy remains an empirical question. Establishing that improvement requires independent measurements, appropriately grouped validation and a clear definition of the experiment the model is intended to represent.

## References

1. Asgarkhanova F, Baybekov S, Marcou G, Champmartin C, Chedik L, Cosnier F, Volkov M, Plyer L, Horvath D, Varnek A. Current Insights on Skin Permeability Data and Quantitative Structure-Property Relationship Modeling. Molecular Informatics. 2026;45(4):e70030. [doi:10.1002/minf.70030](https://doi.org/10.1002/minf.70030).
2. Potts RO, Guy RH. Predicting skin permeability. Pharmaceutical Research. 1992;9:663–669. [doi:10.1023/A:1015810312465](https://doi.org/10.1023/A:1015810312465).
3. Stepanov D, Canipa S, Wolber G. HuskinDB, a database for skin permeation of xenobiotics. Scientific Data. 2020;7:426. [doi:10.1038/s41597-020-00764-z](https://doi.org/10.1038/s41597-020-00764-z).
4. Chedik L, Baybekov S, Cosnier F, Marcou G, Varnek A, Champmartin C. An update of skin permeability data based on a systematic review of recent research. Scientific Data. 2024;11:224. [doi:10.1038/s41597-024-03026-4](https://doi.org/10.1038/s41597-024-03026-4). Data compilation and curation study.
5. Asgarkhanova and colleagues. Supporting datasets for Current Insights on Skin Permeability Data and Quantitative Structure-Property Relationship Modeling. Recherche Data Gouv. [doi:10.57745/ZUU1DH](https://doi.org/10.57745/ZUU1DH).
6. OECD. Test No. 428: Skin Absorption: In Vitro Method. OECD Guidelines for the Testing of Chemicals, Section 4. Paris: OECD Publishing; 2004. [doi:10.1787/9789264071087-en](https://doi.org/10.1787/9789264071087-en).
7. OECD. Guidance Document for the Conduct of Skin Absorption Studies. OECD Series on Testing and Assessment No. 28. Paris: OECD Publishing; 2004. [doi:10.1787/9789264078796-en](https://doi.org/10.1787/9789264078796-en).
8. EFSA Panel on Plant Protection Products and their Residues (PPR). Guidance on dermal absorption. EFSA Journal. 2017;15(6):4873. [doi:10.2903/j.efsa.2017.4873](https://doi.org/10.2903/j.efsa.2017.4873).
