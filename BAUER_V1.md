# Bauer et al. — experience-dependent V1 drift

[Original paper](https://doi.org/10.1038/s41467-024-53326-x). Seven mice, 1,746 tracked source cells and 54-cell sampled pseudopopulations in the audited normal-period integration comparison; six orientation classes. Equal held-out target construction, train source vs refit target; the sampled population comparison is not a decoder trained on simultaneous neural population trials. Source fixed target accuracy 47.733%, target-day refit 59.334%, +11.601 pp, averaged across mice. The independent own-within comparison 62.334% is a distinct metric, not the matched target refit.

Round 12 correction: the analytically audited all-cell normal offset power is 0.56744, not the earlier sparse-sample 0.45957. The historical frozen joint model predicts 0.35642, outside its pre-existing 25% power tolerance. Thus matching the readout gap did not satisfy all the model criteria; no new fitting in that round. An unsuccessful mechanism check is retained rather than presenting partial agreement as confirmation. Conditional Monte Carlo sampling error is not between-animal uncertainty.

See aggregate outputs in results/ and numerical code snapshots in scripts/. The local prepared observation_templates.npz, per-cell data and intermediate historical parameters are not included; this is a documented archived analysis, not turnkey reproduction from the original imaging data. The planned test under restricted experience needs a comparable held-out analysis before making a condition-specific claim.


The full directory structure, code and aggregate outputs are bundled in the [versioned archive](neural-readout-stability-v0.1.0.zip).
