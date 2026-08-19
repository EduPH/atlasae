# atlasae

**Autoencoder atlases: learned charts, tangent bundles, and Stiefel–Whitney
classes from data.**

`atlasae` treats a collection of locally trained autoencoders as an *atlas* on
a data manifold. The transition maps between latent coordinates are
differentiated, the signs of their Jacobian determinants form a Z/2 Čech
cocycle, and orientability is decided by two-colouring the signed nerve of the
cover — with a *sample-computable certificate* that says when the computed
answer can be trusted.

Companion package to the paper

> E. Paluzo-Hidalgo and Y. Ike, *Learning Tangent Bundles and Characteristic
> Classes with Autoencoder Atlases*, 2026.

The paper repository (experiments, LaTeX sources, per-trial results) is at
<https://github.com/EduPH/learningtangentbundle>; this repository contains the
package alone.

## Install

```bash
pip install -e .            # core (numpy/scipy/sklearn/matplotlib/tensorflow)
pip install -e ".[tda]"     # + dreimac/ripser/persim for cover constructions
```

## What it does

- **`AtlasAutoencoder`** — one small autoencoder per neighbourhood of a cover;
  charts train independently on reconstruction (plus optional Jacobian and
  differential regularisers).
- **`fast_fit` / `train_until_certified`** — compiled trainer, and a
  certificate-aware protocol that stops early once the certificate holds.
- **`check_orientability`** — the sign cocycle of the transition Jacobians,
  cocycle verification at the sample points, and the coboundary
  (two-colouring) test.
- **`sign_constancy_report` / `certify_verdict`** — the sampling-density
  margin that proves the signs constant *between* the sample points, and the
  certified verdict built on it (a non-orientable verdict needs one certified
  odd cycle; an orientable verdict needs every overlap component certified).
- **`compare_eta` / `pca_tangent_frames`** — direct measurement of the
  tangent-restricted differential error entering the stability theory.
- **`save_atlas` / `load_atlas`** — persist trained atlases and reload them
  bit-identically.
- Cover constructions (landmark, geodesic, good covers of standard manifolds).

## Quick start

```python
import numpy as np
from atlasae import (AtlasAutoencoder, fast_fit, check_orientability,
                     pca_tangent_frames, compare_eta, tetrahedral_cover_S2)

# a point cloud on the 2-sphere, covered by four caps
pts = np.random.randn(1000, 3); pts /= np.linalg.norm(pts, axis=1, keepdims=True)
assign = tetrahedral_cover_S2(epsilon=0.3).get_assignments(pts)

system = AtlasAutoencoder(data=pts, n_charts=4, subset_assignments=assign,
                          latent_dim=2, hidden_dims=[32, 16])
fast_fit(system, epochs=2000, lambda_jac=0.01, lambda_diff=0.01)

frames = pca_tangent_frames(pts, d=2, k=25)
eta = compare_eta(system, pts, assign, frames_pca=frames)   # theorem hypotheses
result = check_orientability(system, pts, assign, eps_cluster=1.0, min_points=5)
print(eta['eta_pca'], result['is_orientable'])
```

See `examples/quickstart.py` for the same script ready to run.

A note on `min_points`: overlap components with fewer sample points are
discarded as boundary noise. Discarding can only bias the verdict toward
*orientable* (deleting nerve edges destroys odd cycles but never creates
them), so keep it small — the paper uses and recommends `min_points=5` and
documents what goes wrong at larger values.

## Citation

If you use this package, please cite the paper above; citation metadata for
the software itself is in [`CITATION.cff`](CITATION.cff).

## License

MIT — see [`LICENSE`](LICENSE).
