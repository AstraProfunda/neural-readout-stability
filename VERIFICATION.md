# Verification performed for this candidate (28 December 2026)

- Re-ran the distributed VISp pilot, budget sweep, development cohort, same-prediction diagnostics and independent-donor validation in a separate QA copy with the original author-hosted data. Recomputed five JSON summaries matched the bundled summaries numerically (tolerance 1e-10), including all numerical results. The plots regenerated.
- Re-ran the FaceSim3D fixed-seed participant split on the previously prepared local cleaned file; global correlation, local difference correlation and direction count reproduce the earlier results. Prepared input excluded from distribution.
- Checked Bauer readout averages against the archived audited cohort table; older Bauer, EEG–BOLD, optic-lobe and Danionella analyses are archived outputs and were not rerun from raw data for this candidate.
- Checked every Python file parses; every local Markdown link has a target, CSVs have consistent rows, JSON and CFF parse, checksums generated. Data exclusion and text review: no raw datasets, individual human records, private study documents, private communications, credentials, or model weights. Visually inspected overview and aggregate result figures. Source-specific rights remain with original data providers.


The full directory structure, code and aggregate outputs are bundled in the [versioned archive](neural-readout-stability-v0.1.0.zip).
