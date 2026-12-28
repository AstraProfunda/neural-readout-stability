# Danionella — trajectory data readiness

[Upstream data and analysis code](https://doi.org/10.17617/3.OL0FHH). Initial audit of 3,240 illuminated trial files (9,720 tracks from nine groups). Median frame coverage 95.8%; 807 tracks with duplicate frames, 8,274 tracks with gaps; 46,861 adjacent-frame jumps greater than 100 pixels. Spatial calibration not verified. This is descriptive data quality; these tracks do not support a causal effect of cues yet and are not neural activity.

The audit code can be run against the original public archive in a fresh local directory. It writes intermediate raw extracted tracks locally; do not commit those to public hosting. Only aggregate summary included; no raw trajectories or identifying records.


The full directory structure, code and aggregate outputs are bundled in the [versioned archive](neural-readout-stability-v0.1.0.zip).
