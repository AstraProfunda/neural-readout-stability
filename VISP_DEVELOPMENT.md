# Cross-session readout at different task resolutions
Exploratory extension of the Allen VISp feasibility pilot | Nuoyan Xu | 25 December 2026

**Research question:** Does coarse movie-position information remain readable after a session change while fine-grained positioning requires more target-day training?

## Data and analysis population
- Deitch, Rubin & Ziv (2021), *Representational drift in the mouse visual cortex*: [paper](https://doi.org/10.1016/j.cub.2021.07.062), [author data and code](https://github.com/zivlab/visual_drift/tree/main/data/calcium_excitatory/VISp).
- First ten numerically ordered excitatory VISp MAT files, defined before inspecting their new scores (includes earlier exploratory example 511498742). No files failed the row-mask check. The ten containers correspond to eight donors, not ten mice: donors 222420 and 225037 each contribute two fields at different imaging depths. No ROI IDs overlap between fields; multiple fields of one donor are averaged before donor-level analysis.
- Session metadata: Allen Institute's DANDI [tutorial](https://docs.dandiarchive.org/example-notebooks/000728/AllenInstitute/visual_coding_ophys_tutorial/) and companion [container metadata](https://github.com/dandi/example-notebooks/blob/main/000728/AllenInstitute/asset_metadata/experiment_containers_metadata.json) and [session metadata](https://github.com/dandi/example-notebooks/blob/main/000728/AllenInstitute/asset_metadata/visual_coding_sessions_metadata.json); selected rows in cohort_metadata.json. Chronological order was verified within MAT by exact zero-padding masks in both response arrays versus sorted union of registered cells, and joined to the ordered official sessions by container and unique ages, allowing the observed ≤1 day discrepancy between MAT and SDK age fields. In one case the day gap differs by one (3 vs 4); retain both values. Actual timestamps were not retrieved. Each comparison uses the first two sessions, 1–13 days apart by both age sources; transitions differ (A→B, B→A, C→A and C→B). All three session types include Natural Movie 1 but their accompanying stimuli differ. Thus this is chronological cross-session transfer, not a pure time or sensory-experience causal effect.
- Shared cell counts per field 74–238 for the pair and 62–169 across all three sessions. Ten whole movie repeats per session; 30 one-second movie-position categories. First vs last second forms the binary benchmark inspired by Aitken et al. ([2022](https://doi.org/10.1371/journal.pcbi.1010716), Fig. 3e–g). That prior study already tested between-session binary decoding on the same Allen cohort. This extension compares both resolutions under identical split rules and target-repeat budgets, rather than claiming the first cross-session test.

## Method
Primary signal: raw binned ΔF/F, only cells present on both compared days. Binary and 30-way L2 logistic regressions use C=1 and train-only standardization; five source repeats; five untouched target repeats. Complementary chronological half-splits switch early and late repeat groups. For k=0/1/2/5 target training repeats, average all k-subsets of the complementary group, retaining identical test repeats; refit uses k labeled repeats and target-only scaling. Mean-offset calibration estimates an unlabeled target-training-only offset in feature units; no target-test statistics; also test shrunk offset k/(k+1). No test tuning. Average splits within recording field, then fields within donor, then unweighted donor means. Exploratory percentile 95% bootstrap intervals on donor paired gaps (20,000 resamples); with n=8, not confirmatory. Sensitivities repeat 5-repetition contrast using event signal or cells observed across all three days. Chance 50% and 3.33% respectively; avoid mechanically comparing raw accuracy across tasks.

## Results, mean balanced accuracy by unique mouse
| Task | Frozen | Mean offset (5 repeats) | Refit (5 repeats) | Paired gap (percentage points) | 95% descriptive bootstrap interval | Improved donors |
|---|---:|---:|---:|---:|---:|---:|
| Binary endpoints | 87.50% | 80.63% | 90.63% | +3.13 | [-2.50, 9.37] | 5/8 |
| 30 positions | 25.58% | 22.58% | 42.04% | +16.46 | [9.96, 26.17] | 8/8 |

Target refit means at k=1/2/5: binary 61.88/85.25/90.63%; 30-way 21.17/29.68/42.04%. One-repeat retraining underperforms the stable source in both tasks; more repeat availability enables target-refitting gains. Simple mean offsets do not recover the gap in raw ΔF/F. Excluding the exploratory first donor, the 30-way gain is +17.52 pp (7/7 positive).
Event-signal sensitivity: binary +4.06 pp, 30-way +12.94 pp (8/8 positive); all-three-registered-cells sensitivity: binary +7.50 pp, 30-way +16.02 pp (7/8 positive). In primary raw ΔF/F with paired cells the **chance-adjusted** improvement gap (division by 1−chance, fine minus coarse) is +10.78 pp [3.66,18.62], 6/8 positive. This contrast is **not robust across both sensitivity definitions** (event +5.26 pp [−12.20,24.40], all-three +1.57 pp [−8.45,11.55]). Binary accuracy may have a ceiling; task label, information content and chance rate differ. The 30-way target-refitting benefit is the consistent observation; larger task-resolution dependence is a hypothesis for full-cohort confirmation, not an established mechanism.

![Figure](visp_cohort_readout.png)
Each gray line represents an animal, diamonds are animal means, dashed lines are task-specific chance. Budget means reuse the same test sets (not independent estimates). No new-clip or behavior performance claims. No inference that a brain uses this artificial decoder.

## Next step
1. Use all VISp excitatory containers with predeclared eligibility, join donor and session IDs, maintain donor-level estimates, and report out-of-pilot sample separately.
2. Test intermediate resolution levels (predefine different binnings of movie position), balance decoder ceiling and information content, and examine whether low-dimensional alignment or other constrained calibration using equally many target repeats recovers the gap. Do not fit anchor transforms or selection on target test repeats.
3. Examine protocol transitions, elapsed interval, cell count and behavior covariates without implying causal time drift. Compare longitudinal grating datasets (Bauer / Marks & Goard) separately and use Busse perturbation transfer as a separate panel.

## Reproduce
Download the ten listed MAT files from the author's public repository into a local `cohort/` directory next to scripts. Exact filenames and SHA-256s in cohort_audit.csv; dataset bytes are not redistributed.
Use Python 3.12, NumPy 2.3.5, SciPy 1.17.0, scikit-learn 1.8.0, pandas and matplotlib. Run `python run_cohort.py`, then `python plot_cohort.py`. These scripts produce field/animal-level data, all split/budget rows, JSON summary, and figures. FIT warning for 30-way one-repeat refit is expected (one sample per class). The two bootstrap intervals in the summary excluding the pilot are exploratory.


The full directory structure, code and aggregate outputs are bundled in the [versioned archive](neural-readout-stability-v0.1.0.zip).
