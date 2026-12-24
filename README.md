# Explicit formulas for the ideal Bose gas fugacity and equation of state

**Author:** Moshe Barak (Independent researcher) — ORCID: [0009-0002-5772-2058](https://orcid.org/0009-0002-5772-2058)

**Preprint DOI:** [10.5281/zenodo.25608171](https://doi.org/10.5281/zenodo.25608171) (Zenodo, Publication / Preprint, December 24, 2026)

**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

**Keywords:** ideal Bose gas; fugacity; chemical potential; Bose-Einstein condensation; polylogarithm; rational approximation; equation of state

## Abstract

For a three-dimensional ideal Bose gas above the condensation temperature, the density fixes the fugacity z = exp(mu/k_B T) through y := n lambda^3 = Li_{3/2}(z), where Li_{3/2} is the polylogarithm, lambda the thermal wavelength, and 0 <= y <= zeta(3/2) approx 2.612375, with equality at Bose-Einstein condensation. This relation has no elementary inverse, and the chemical potential is normally obtained by numerical root-finding on the polylogarithm. We give explicit rational formulas in the variable u = 1 - y/zeta(3/2), which removes the square-root singularity at condensation: z_hat(y) = y R(u) with R a ratio of degree-5 polynomials, and for the equation of state P/(n k_B T) = Li_{5/2}(z)/Li_{3/2}(z) approx S(u) with S a ratio of degree-4 polynomials. Both are fitted by minimax relative error with the exact endpoint values and slopes at condensation and in the classical limit imposed. The maximum relative error over the whole range is 6.1e-12 for the fugacity (hence the same absolute error in mu/k_B T) and 1.5e-13 for the equation of state, by a dense-grid and Lipschitz-derivative bound. The formulas are branch-free, evaluate in about 6 ns in C (about 1 ns in float32), and one Newton step from z_hat reaches about 1.6e-15 maximum relative error. For comparison, the classical value z = y errs by up to 161%, and the order-8 virial (series-reversion) inverse still errs by 4.2e-6 at condensation.

## Files

- `bose-fugacity-eos.pdf` — the preprint.
- `bose-fugacity-eos.zip` — accompanying archive (code / verification material as in the Zenodo record).

## Citation

Barak, M. (2026). *Explicit formulas for the ideal Bose gas fugacity and equation of state*. Zenodo. https://doi.org/10.5281/zenodo.25608171

See `CITATION.cff` for machine-readable citation metadata.

## AI disclosure

This work was produced with substantial assistance from an AI system (Muse, by Meta), which carried out the literature search, fitting, verification, benchmarking, and drafting under the author's direction. The author is responsible for the final content.
