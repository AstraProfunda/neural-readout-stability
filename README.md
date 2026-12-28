# Neural Readout & Representational Stability

**When does a changing representation still support a stable readout?**

*Nuoyan Xu (AstraProfunda) · Independent computational neuroscience research portfolio · Version 0.1.0*

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25716836.svg)](https://doi.org/10.5281/zenodo.25716836)

This research programme asks whether information remains available when biological activity or computational model representations change, and what adaptation is required to recover it. It combines longitudinal mouse V1 reanalyses, model comparisons of human EEG–fMRI prediction, participant-disjoint perceptual similarity analyses, and preparatory audits of comparative neurobiology data. The analyses use published datasets; this is independent secondary research, not work conducted by the original laboratories or an assertion of collaboration.

![Framework](framework.png)

**Download the [complete versioned reproducibility package](neural-readout-stability-v0.1.0.zip)** (all 89 files, including full directory structure, source snapshots, aggregate tables, requirements and checksum manifest). The repository landing page exposes selected reports and figures for browsing; the complete code and source instructions are in the archive.

## 1. Flagship: retained information vs. stable readout

Let x be neural population activity, y a stimulus label, s a source session and t a target session. Fit a source decoder on source training repeats only. Compare it on the **same held-out target repeats** with a decoder refitted on a matched target training budget. Also evaluate within-source held-out trials and, where feasible, constrained alignment and unlabeled calibration. Define the recoverable readout gap G = accuracy(target refit) − accuracy(source frozen), expressed in percentage points. G tests a model-dependent readout property, not a direct measure of geometric drift, information-theoretic mutual information, or the adaptation performed by a biological brain.

### Results at a glance

| Dataset and task | Independent units | Frozen target | Target refit | Gap |
|---|---:|---:|---:|---:|
| Bauer et al. · six orientations, normal experience | 7 mice, 54-cell sampled pseudopopulations | 47.73% | 59.33% | +11.60 pp |
| Deitch et al. · movie position, 30 classes, development | 8 mice (10 fields) | 25.58% | 42.04% | +16.46 pp |
| Deitch et al. · movie position, 30 classes, independent animals | 6 mice | 20.83% | 34.39% | +13.56 pp |
| Deitch et al. · adjacent 1-second binary pairs, independent animals | same 6 mice | 66.67% | 72.72% | +6.06 pp |
| Deitch et al. · 15-second-separated binary pairs, independent animals | same 6 mice | 67.39% | 77.83% | +10.44 pp |

These are within-study contrasts, not pooled effects. Bauer's and Deitch's tasks, sampling, and recording protocols differ. The pseudopopulation analysis does not establish simultaneous trial-level population geometry. The Deitch cohorts come from the same study/data collection; six new mice are an independent animal validation, not a new-lab replication. No inferential claim that one task is universally more stable follows from their raw accuracies.

![VISp independent validation](visp_validation.png)

**Key revision:** The development cohort's near-90% binary endpoint accuracy initially suggested coarse information survived drift. Rescoring the identical 30-way predictions at relaxed temporal tolerances still produced a comparable chance-adjusted refitting gap, and fixed-cardinality testing on new animals yielded a larger refitting gap for the widely separated pairs. The event-signal sensitivity weakened this difference. The strongest reproducible observation within this work is that matched target training can recover movie-position accuracy; temporal separation alone is not a sufficient explanation. Even a positive gap can reflect readout estimation, SNR, domain statistics, or task difficulty rather than geometry.

- [Development cohort, target-training budget, and sensitivities](VISP_DEVELOPMENT.md)
- [Same-prediction diagnostic](VISP_DIAGNOSTIC.md)
- [Independent-donor matched binary validation](VISP_VALIDATION.md)
- [Bauer orientation readout and failed mechanistic model fit](BAUER_V1.md)

## 2. Complementary tests of representation

| Module | Question | Result and level of evidence |
|---|---|---|
| [EEG–BOLD](EEG_BOLD.md) | Can different model architectures produce similar held-out predictions? | LSTM median MSE advantage over shared-profile linear baseline +0.180–0.271% across 3 seeds; inconsistent against comparable MLP. 75 recordings, not necessarily participants. **Prediction comparison**, not a neural history or geometry result. |
| [FaceSim3D](FACESIM3D.md) | Does high global similarity agreement imply stable local contrasts? | Spearman 0.9368 globally, discovery/validation difference correlation −0.0243, 8/20 discovery-selected extreme pairs same sign in held-out raters. **Internal behavioural verification**; not neural recordings. |
| [Octopus optic lobe](OCTOPUS.md) | Is a low-dimensional fluorescent signal robust to slow-trend handling? | PC1 of standardized signals: 69.5% raw, 56.8% linear detrend, 31.9% after Gaussian trend subtraction. **Exploratory in-sample sensitivity**; stimulus labels and ROI identity unresolved. |
| [Danionella navigation](DANIONELLA.md) | Are trajectories suitable for testing contextual behavioural readout? | 9,720 tracks in 3,240 light-condition files, 9 groups, 95.8% median frame coverage. Duplicate frames, gaps and calibration require resolution. **Data-quality audit only**, no cue causal effect. |

These modules share a discipline: preserve native independent units, hold out entire repeats/recordings/participants, compare matched models or conditional baselines, and distinguish global agreement from local failure. They answer related, not identical, scientific questions. No pooled meta-analysis is warranted at this stage.

## 3. Reproducibility and next steps

- [Unified estimands, alignment controls, and inclusion rules](FRAMEWORK.md)
- [Evidence register and source data](EVIDENCE.csv) · [References](REFERENCES.md)
- [Reproduction status and data policy](REPRODUCIBILITY.md)
- [Release verification](VERIFICATION.md)
- [Cross-laboratory roadmap](ROADMAP.md)

The VISp scripts regenerate the reported results from original publicly available MAT files (download instructions and checksums included). Other modules include aggregate outputs and analysis snapshots; some need locally prepared upstream inputs and are not yet end-to-end public pipelines. No human participant-level records, imaging traces, face images, raw fish trajectories, third-party data archives, model checkpoints or private field data are redistributed.

An associated ecological ML benchmark demonstrates complementary spatial holdout validation: [TabPFN breeding outcomes v1.0.0](https://doi.org/10.5281/zenodo.25619082). It is a separate research output, not a neural readout data point.

## Citation, licensing and authorship

Xu, N. (2026). *Neural Readout & Representational Stability: independent computational neuroscience research portfolio* (Version 0.1.0) [Computer software]. Zenodo. [https://doi.org/10.5281/zenodo.25716836](https://doi.org/10.5281/zenodo.25716836).

Original code: [MIT](LICENSE). Original documentation, figures and aggregate results: [CC BY 4.0](LICENSE-DOCS.md). Third-party materials retain their respective terms.

The underlying published experiments and datasets are credited in [references](REFERENCES.md). These analyses were developed with AI assistance under the research direction of Nuoyan Xu. This package is an exploratory research-software portfolio, not a peer-reviewed article, or a completed cross-laboratory meta-analysis.
