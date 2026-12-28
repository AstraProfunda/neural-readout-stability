# Same-prediction temporal-error diagnostic
Historical exploratory extension of the existing ten-field/eight-donor VISp analysis.

**Question:** Does a frozen 30-way readout retain coarse temporal location even when it misses exact seconds, or does coarse location degrade too?

No new animals added. Refit exactly the existing primary 30-class logistic regressions, give the frozen arm five source-day repeats, the refit arm five target-day repeats, and predict identical five held-out target trials. Two complementary half-splits, average splits then fields then donors. Code verifies exact scores equal those in the delivered cohort report. Cells are either present on the first two days (primary) or all three (sensitivity). For the *same* 30-way predictions count exact second, error magnitude ≤1 second, and correctly decoded one of six contiguous 5-second regions. Positions are noncircular; uniform chance respectively 3.33%, 9.78% (88/900), 16.67%. Also fit a distinct six-class model with the same repeat splits. No test-set tuning. Intervals are donor bootstrap descriptive (20,000 resamples); not confirmatory.

| Primary metric | Frozen | Refit | Difference |
|---|---:|---:|---:|
| Exact second | 25.58% | 42.04% | +16.46 pp |
| Within ±1 second | 38.77% | 53.85% | +15.08 pp |
| Correct 5-second region | 44.04% | 57.96% | +13.92 pp |
| Separately trained six-class decoder | 43.54% | 57.67% | +14.13 pp |
| Mean absolute error (s) | 6.30 | 4.59 | −1.71 |

**Interpretation:** Coarsening the *same* predictions does not remove the transfer gap. Chance-adjusted gaps (raw accuracy gap divided by 1−chance) are 17.03, 16.72, and 16.70 percentage points respectively. Only 18.1% of frozen *incorrect* guesses are one second away (averaged within field/split then donor). On the all-three-day cell criterion the same qualitative pattern holds: chance-adjusted gaps 16.57, 16.97, 15.52 points. Thus excellent first-vs-last binary accuracy is not evidence that the entire coarse temporal geometry survives: those endpoints may be easy anchors, and their binary task differs in cardinality and baseline accuracy. Current strongest finding is target refitting improves movie-position accuracy across tolerances. Still limited to the development cohort (n=8) and session changes cannot identify a time-only cause.

![Figure](visp_same_prediction.png)

**Next**: predeclare matched binary tasks of fixed cardinality using adjacent versus widely separated pairs across the clip, on new independently identified donors; compare same test repeats plus equal target training budgets. Then relate confusion margins to geometry using disjoint within-day repeat partitions as a noise baseline. Do not treat overlapping scores or pairs as independent.

## Reproduce
Uses the same public MAT files, metadata and run_cohort.py as VISp_cross_session_cohort_v03.zip. Extract this supplement alongside that package, preserve source files in cohort/, then run `python same_prediction_errors.py` and `python plot_same_prediction.py`. Regenerates exact individual trial classifications (true/predicted seconds) locally from the author's public signals; this release includes animal-level tables but no trial-level predictions or raw signals. Sources: Deitch et al. [2021](https://doi.org/10.1016/j.cub.2021.07.062), Aitken et al. [2022](https://doi.org/10.1371/journal.pcbi.1010716).


The full directory structure, code and aggregate outputs are bundled in the [versioned archive](neural-readout-stability-v0.1.0.zip).
