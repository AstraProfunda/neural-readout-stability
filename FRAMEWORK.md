# Unified framework: information retention, readout compatibility, and adaptation

## Common question
A population or model can change its representation while retaining information about the same stimulus or task. Conversely, similar global representations or predictive performance can conceal local disagreement. We distinguish:

1. **Availability:** how much task information is empirically readable by the specified decoder with adequate training on a held-out target condition (not all information in the representation).
2. **Compatibility:** how well an unchanged source decoder works on that same target test set.
3. **Adaptation:** which restricted transformations or amounts of target examples restore compatibility.
4. **Geometry:** whether disjoint, noise-controlled estimates of relations among stimuli survive across contexts, and whether they predict the readout deficit. A readout gap alone is not a geometry measurement.

## Core protocol for identified neurons and repeated stimulus labels
For donor i, source and target sessions s,t, retain shared features identified by registration without looking at outcome. Select complete trials/repeats, never randomly split autocorrelated bins. Separate disjoint training and test repeats; match label set and trial budget; fit all standardization, dimensionality reduction and hyperparameters inside training data only. Evaluate:

- source within-session performance A_s on source test repeats;
- target frozen A_F on held-out target trials;
- target refit A_R(k) on identical target test trials, using k labeled target repeats;
- target calibration A_C(k) on the same tests, with k target repeats: offsets, reduced-dimensional alignment or other constrained transforms. Record whether labels were used, parameters optimized, and the calibration sample budget. Compare like with like.
- G_i(k) = A_R(k) − A_F; positive means refit improves this decoder. C_i(k) = A_C(k) − A_F. If G_i is near zero, ratios of recovery are unstable; report absolute differences. With fixed cardinality, compare raw paired gaps. If cardinality differs, chance adjustment G/(1−chance) is descriptive only, not a guarantee of equal task difficulty.
- Compare nearby and separated stimuli at equal cardinality and data coverage. Report source and target-refit difficulty; do not interpret a larger recoverable gap as greater intrinsic drift without further controls.
- Estimate geometry from independent within-day repeat partitions; use cross-validated distances or independently estimated stimulus RDMs with a split-half reliability baseline. Alignment fit only on source training features and declared target training anchors, never target test labels. Include shuffled-anchor and source-only controls. This geometry/mediation analysis is planned, not completed here.

## Hierarchy of experimental units
Animal-level means, averaging multiple fields and repeat splits within mouse, for longitudinal V1. Participant-disjoint splits for perceptual judgments; condition overlap removed. Recording-level folds for EEG–BOLD, because participant mapping is unavailable. The latter does not establish generalization to new people. For group trajectories, groups are the independent units; individual tracks and time frames are repeated/correlated. For one optic-lobe run use descriptive results only, not ROIs as independent animals.

## A common register, not a common effect size
- Tier A: direct matched test-set readout comparisons (Bauer orientation and Allen movie). Report separately because stimulus, population construction, and session context differ.
- Tier B: complementary prediction or perceptual-agreement analyses (EEG–BOLD, FaceSim3D). Their estimates are not G_i(k).
- Tier C: data audit or descriptive signal analysis (octopus, Danionella). Not evidence for cross-session decoding.
- Tier P: prospective independent-lab tests. No numerical findings.

Formal meta-analysis would require prior harmonization of the same outcome, labels, matching, train/test separation and target adaptation constraints, plus comparable independent study-level effects and uncertainty. A single published dataset re-analysed multiple ways is one source, not multiple independent studies. We therefore report a set of matched within-study comparisons without pooling.
