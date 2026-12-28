# Independent VISp validation — matched binary readout tasks (v0.5)

## Question and outcome
The prior developmental cohort (10 fields from 8 mice) suggested a 30-way cross-session readout gap of +16.46 percentage points from refitting on held-out target-session training repeats; the endpoint binary contrast had +3.13 pp. The subsequent same-prediction diagnostic (v0.4) found similar chance-adjusted gaps (~17 pp) for exact-second, ±1-second, and 5-second-region scoring of the identical 30-way predictions. This did not establish a fine/coarse effect independent of task cardinality.

Here we fixed the number of classes, training observations, and label coverage before examining a new donor cohort. Each near pair spans adjacent one-second bins; each far pair spans 15 seconds. Both sets partition all 30 movie seconds once, with 15 independently fitted binary decoders. No source or target test trials inform standardization or fitting. First/last 5 whole repeats are complementary train/test splits; paired models share target tests. All reported summaries are donor-level means.

| Primary raw delta F/F, new mice (n=6) | Source within-day | Target frozen | Target refit | Refit minus frozen |
|---|---:|---:|---:|---:|
| Adjacent pairs | 75.44% | 66.67% | 72.72% | +6.06 pp |
| 15-second separated pairs | 78.61% | 67.39% | 77.83% | +10.44 pp |
| 30-way position | 34.33% | 20.83% | 34.39% | +13.56 pp |

Near minus far gap: -4.39 pp (donor-level percentile bootstrap descriptive 95% interval -7.17 to -1.61 pp; far larger in 5/6, one tie to numerical precision). Raw dF/F with cells tracked in all three sessions: -5.44 pp [-7.94, -2.06]; events: -0.94 pp [-4.33, 2.94]. The primary result argues against a simple interpretation that temporally nearby, equally sized classification tasks necessarily suffer the larger refit gap. It does NOT establish that far-separated stimuli have greater underlying neural drift: far pairs were more discriminable in held-out source repeats and target-fit tests, whereas frozen target accuracies were similar. The readout gap is not a direct measure of representational geometry. The 30-way refit benefit was positive in five of six donors; one had a small negative gap. Distinguish day/condition-dependent recoverable information from an inference about biological compensation.

## Source and exclusions
Deitch, Rubin & Ziv (2021), *Current Biology*, https://doi.org/10.1016/j.cub.2021.07.062; author-processed dataset at https://github.com/zivlab/visual_drift/tree/main/data/calcium_excitatory/VISp. Underlying Allen Brain Observatory data. Metadata from https://github.com/dandi/example-notebooks/tree/main/000728/AllenInstitute/asset_metadata. Candidate selection and exclusion rationale in protocol.md; no outcome-based replacements. Eight prespecified distinct donors, two excluded on tied session-age metadata (one MAT, one Allen metadata), six retained. Exact Git blob SHA-1 and row masks validated, SHA-256 recorded. Session gap 1–7 days; A/B/C protocol transitions and different stimulus context preclude a causal time-only interpretation. Each donor one field (38–199 matched cells).

## Reproduction
Download the eight named MATs to data/ from the author repository, preserving bytes. Install Python scipy numpy pandas scikit-learn matplotlib. Run OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 python run_validation.py; then python plot_validation.py. Included metadata, audit, protocol, donor summaries (pair-by-split accuracies regenerate locally), JSON summary, and figures; not the original data. The bootstrap resamples donors, not trials/pairs. Small independent donor sample, same laboratory/data collection. The two omitted donors remain excluded until independent timestamps resolve chronology; their files were not analyzed.

## Cross-lab continuation (not a completed cross-lab test)
1. Marks & Goard (2021), https://doi.org/10.1038/s41467-021-25436-3; longitudinal chronic mouse V1 movie imaging is a closer independent-lab endpoint. Their public source https://zenodo.org/records/5177340 includes a 14.5 GB archive, not individually downloadable files verified; no data downloaded here. Original paper already compares decoding across sessions; our next question is matched-budget frozen vs refit, equal class cardinality. Confirm movie repeat count, cell identities, session chronology, bin duration, and source/target trials before comparing.
2. Spacek et al. (Busse Lab, 2022), https://doi.org/10.7554/eLife.70469; movie responses under CT feedback suppression/control in mouse dLGN, dataset https://doi.org/10.12751/g-node.58bc8k (981 MiB; Python pickled dataframes). Repeated stimulus design makes cross-condition readout a complementary panel. Repository access returned HTTP 403 in this environment; not downloaded and no new analysis. Need simultaneous unit and repeat/condition keys. Use same 5-repeat budget for both source and target per binary task if validated, but shorter stimulus windows and different condition/region mean no pooled raw accuracy or causal inference about longitudinal drift. Compare frozen, target refit and unlabeled target calibration on matched held-out target repeats.
3. Previously obtained Bauer V1 orientation decoding under altered experience forms a separate task-specific contextual panel (not an independent matched movie replication). Do not combine effects until estimands and stimulus bins align.

Private exploratory research artifact, not a publication, and no repository changes.


The full directory structure, code and aggregate outputs are bundled in the [versioned archive](neural-readout-stability-v0.1.0.zip).
