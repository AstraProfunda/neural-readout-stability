# FaceSim3D — global agreement vs local reproducibility

[Hofmann et al.](https://doi.org/10.1098/rsos.251515), [upstream project](https://github.com/SHEscher/FaceSim3D), [public data entry](https://osf.io/download/zrk7g/). Independent cleaning yielded 375,643 trials before excluding the 30 people shared between conditions. Static 2D (1,101 participants), dynamic 3D (976 participants); each condition split by participant, all trials from one person together. Define pair similarity as the proportion of co-occurrences for which the two faces were selected as the more similar pair of a triplet. Discovery selects 20 large absolute 3D–2D contrasts; held-out participants evaluate them. No selection on validation data.

Re-run fixed seed 20260926 and 500 participant bootstraps on the existing cleaned input, 2026-12-28: global Spearman 0.9368 (participant pair-weighted 0.9349); discovery vs validation difference-vector rho −0.0243; direction replicated in 8/20 selected pairs. Shared face identities imply the selected pairs are not independent and individual intervals are not multiplicity-adjusted. Static vs dynamic presentation bundles multiple differences. This is behavioural similarity in a fixed face set, not neural or causal geometry.

![Verification](facesim3d_overview.png)

Run facesim_followup.py (see its CLI) given the separately prepared input with subject, group_exp, head1, head2, head3, head_odd columns. Original raw-trial preparation snapshot is included under provenance/. The public release excludes all raw and cleaned trial tables, participant splits and individual records. Summary JSON and figure are aggregate outputs. Other repeated-split code is archival; no summary of those runs is claimed here.


The full directory structure, code and aggregate outputs are bundled in the [versioned archive](neural-readout-stability-v0.1.0.zip).
