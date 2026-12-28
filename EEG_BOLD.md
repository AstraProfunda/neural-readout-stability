# EEG–BOLD: similar prediction does not establish identical representations

[Herzog et al.](https://doi.org/10.1162/IMAG.a.1160), [data](https://osf.io/8sn9h/), [upstream code](https://github.com/naherzog/DLEEGfMRI). Four frequency bands and 11 preceding two-second windows, 75 recordings, five whole-recording folds (not verified participant-disjoint). Compare regularized baselines, small LSTM, Transformer and a comparable MLP with three prespecified initializations. Source preprocessing and validation only, with no restoration using target BOLD statistics.

| Seed | LSTM vs shared-profile linear (relative MSE reduction %) | MLP vs linear (%) | LSTM vs MLP (%) |
|---:|---:|---:|---:|
| 11 | 0.271 | 0.367 | −0.096 |
| 29 | 0.180 | 0.286 | −0.044 |
| 47 | 0.205 | 0.304 | +0.164 |

Paired medians per held-out recording, calculated separately; positive favors first model. Thus LSTM small advantage over linear is not robust evidence of a recurrence-specific predictive benefit. Transformer gains are variable. Metric audit checked prediction-derived values; no independent participant test or new latent-state geometry comparison. Preprocessing may include future information, so offline prediction is not an online causal estimate.

![Predictions](eeg_bold_comparison.png)

Source snapshots and aggregate summaries are included; local feature cache, person-level records, predictions and model checkpoints are excluded. Raw participant data not redistributed. For a later matched representation comparison, use identical held-out EEG windows, train-only embeddings/anchors, and cross-seed reliability.


The full directory structure, code and aggregate outputs are bundled in the [versioned archive](neural-readout-stability-v0.1.0.zip).
