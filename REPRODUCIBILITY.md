# Reproducibility and access

The primary reproducible benchmark is VISp. Read each study README before running historical scripts. Study-specific dependencies and inputs differ; no claim of a single common raw-data loader is made. Older analysis snapshots can require working directories and specific cached inputs that are **not** distributed. Results from these snapshots are reported as archived outputs, not independently recomputed from raw data in this release.

## VISp
Install Python 3.12, NumPy, SciPy, pandas, scikit-learn and matplotlib, pinned in the root requirements file. For the development cohort, download the MATs listed in cohort_audit.csv from the publicly hosted zivlab/visual_drift repository into studies/visp/cohort/. For the validation cohort, download the eight MAT filenames listed in validation/protocol.md to studies/visp/validation/data/. For the first pilot copy 511498742.mat into studies/visp/. The audit files give SHA-256 hashes; validation code verifies Git blob hashes too.

Run from studies/visp/:
```sh
python pilot_deitch.py
python benchmark_budget.py
python run_cohort.py
python plot_cohort.py
python same_prediction_errors.py
python plot_same_prediction.py
cd validation
python run_validation.py
python plot_validation.py
```
Individual classification predictions and pair-level results are regenerated locally, not bundled. Development and validation scripts report donor-level summary and exploratory intervals. This repository does not include any upstream raw files.

## Complementary modules
- Bauer: numerical code snapshots and audited aggregate outputs. Prepared observation templates omitted; do not claim turnkey reproduction from paper supplements. See study README.
- EEG–BOLD: prior metric audit and aggregate outputs; input features and checkpoints withheld.
- FaceSim3D: participant-disjoint fixed seed independently rerun using existing locally cleaned input; raw/cleaned participant-level tables withheld; original data source and preparation snapshot documented.
- Optic lobe: trend sensitivity script and aggregate metrics; prepared fluorescence arrays omitted.
- Danionella: audit requires original archive; run only in a separate local working folder because code writes extracted trajectory data.

## Attribution
No datasets or pretrained weights are sublicensed by this release. Access third-party sources under their own terms. Do not upload locally generated participant-level artifacts to public hosting. Scripts were developed as independent analytical workflows and some were AI-assisted. Original code is MIT licensed; original documentation, figures and aggregate results are CC BY 4.0. Third-party data and metadata retain their original terms. See LICENSE and LICENSE-DOCS.md.


The full directory structure, code and aggregate outputs are bundled in the [versioned archive](neural-readout-stability-v0.1.0.zip).
