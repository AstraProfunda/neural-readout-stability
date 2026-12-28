# Octopus optic-lobe imaging — low-dimensional activity sensitivity

[Pungor et al. (2023)](https://doi.org/10.1016/j.cub.2023.05.069). One run, 649 ROIs, 6,229 frames; 5,778 complete frames, continuous complete tail 5,291 frames used for the trend analysis. Per-ROI standardization independently within each preprocessing variant. PC1 variance explained: 69.50% raw tail; 56.79% linear detrend; 31.93% after subtracting a Gaussian-smoothed 30-second-sigma trend. The 30-second sigma is not a cutoff period; the filter is noncausal, unfit for predictive testing across split boundaries. Sampling rate assumed 10 Hz. ROI-to-neuron identity and stimulus pairing remain unresolved. Neither PCA participation ratio nor variance concentration establishes a neural manifold or artifact origin. Not cross-session decoding.

![Trend sensitivity](octopus_trend.png)

Run trend_review.py with locally prepared compact NPZ (not bundled); aggregate metrics included. Establish stimulus alignment and independent repeat splits before decoding.


The full directory structure, code and aggregate outputs are bundled in the [versioned archive](neural-readout-stability-v0.1.0.zip).
