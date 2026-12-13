# PSF and Noise Bias in Weak-Lensing Shear Measurement

A GalSim simulation study of how the point-spread function (PSF) and pixel noise bias measured galaxy
ellipticity, shear and size, comparing shape measurements with and without PSF correction.

Galaxies with known intrinsic shapes are sheared by a known amount, blurred by a PSF, pixelised and given noise.
Their shapes are then measured, and the recovered shear is compared with the true one by fitting

g_meas = (1 + m) g_true + c

where **m** is the multiplicative bias and **c** the additive bias. This is the standard way shear-measurement
methods are calibrated in weak-lensing surveys.

![Example galaxy at each stage of the simulation](plots/example_images.png)

## Key results

From 80,000 simulated images (400 galaxies, each with a 90°-rotated copy, × 5 applied shears × 20 PSF / S/N conditions); errors are 1σ bootstrap.

| | Result |
|---|---|
| **No PSF correction** | Shear is underestimated by 33–53%: m = −0.33 (Gaussian PSF, FWHM 0.5″) to −0.53 (FWHM 1.1″), −0.52 for a Moffat PSF (S/N = 100). The bias grows with PSF size relative to galaxy size. |
| **KSB PSF correction, S/N = 100** | m = +0.025 to +0.027 (± 0.003) for Gaussian PSFs and −0.033 ± 0.003 for the Moffat PSF: most of the bias is removed, but a percent-level residual remains and depends on the PSF profile. |
| **Noise bias** | KSB m rises to +0.03–0.05 at S/N = 50 and +0.09–0.15 at S/N = 20. At S/N = 10, KSB fails or returns \|g\| > 1 for 17–30% of galaxy pairs and the result is unreliable. |
| **Additive bias** | c is consistent with zero (within 3σ in every condition), as expected for round PSFs and isotropic noise. |
| **Size** | For exponential disks the PSF inflates the measured size by 17–55%; subtracting PSF second moments reduces this to 8–20% (31% for Moffat). For de Vaucouleurs (n = 4) profiles, moment-based sizes are dominated by the unresolved central cusp and moment subtraction fails. |
| **PSF model error** | A PSF model whose FWHM is 1% too large shifts m by about +0.017 (dm / d(δFWHM/FWHM) ≈ 1.6–1.7). Keeping \|m\| below ~2 × 10⁻³ (a Euclid-level requirement) would need the PSF size known to roughly 0.1%. |

![Multiplicative bias versus PSF size and S/N](plots/bias_m.png)

![Shear bias caused by an error in the PSF model width](plots/psf_model_error.png)

More figures: [additive bias c](plots/bias_c.png) · [measured vs true size](plots/size_bias.png)

## Method

- **Galaxies:** Exponential (disk-like) or de Vaucouleurs (Sérsic n = 4) profiles, 50/50; half-light radius uniform in
  0.4–1.0″; intrinsic ellipticity |e| from a Gaussian with σ = 0.25, truncated at 0.7; random orientation.
  64 × 64 pixel stamps at 0.2″/pixel.
- **Order of operations:** intrinsic shape → lensing shear → PSF convolution → pixelisation → Gaussian noise.
- **Grid:** Gaussian PSFs with FWHM 0.5″, 0.7″, 0.9″, 1.1″ and a Moffat PSF (β = 3, FWHM 0.9″);
  S/N = 10, 20, 50, 100 (optimal, matched-filter S/N); applied shear g1 ∈ {−0.04, −0.02, 0, 0.02, 0.04}.
- **Variance reduction:**
  - every galaxy is paired with a copy rotated by 90° (shape-noise cancellation);
  - each galaxy is drawn at all five shears with the same noise realisation, so only the shear changes;
  - the same 400 galaxy pairs are used in every PSF / S/N condition, so differences between conditions come from the PSF and noise.
- **Measurement:** (a) uncorrected observed shape from `galsim.hsm.FindAdaptiveMom`;
  (b) PSF-corrected shear from `galsim.hsm.EstimateShear` with the KSB method.
- **Bias fit:** linear fit of mean measured vs true shear per condition; uncertainties from 200 bootstrap resamples of
  galaxy pairs. A pair is dropped at all shears if any fit fails or KSB returns |g| > 1, so the cut cannot depend on the shear.
- **PSF model error:** images drawn with the true PSF, KSB given a PSF model with FWHM wrong by −5% to +5% (S/N = 100).

### Checks done during development

- An early version drew different random galaxies at each shear value, which mixed galaxy-to-galaxy differences into
  the slope; using the same galaxy and noise at every shear fixed this.
- At low S/N, KSB occasionally returned extreme values (one galaxy gave g ≈ −79,000), which dominated the averages;
  hence the |g| > 1 cut. At S/N = 20 the KSB bias stays at m ≈ +0.07 to +0.13 for cuts anywhere between |g| < 0.7 and |g| < 5, so the cut is not what causes it.
- The apparent 1/(S/N) trend in c was checked with four different noise seeds: c changes sign between seeds while
  m stays the same, confirming that c is consistent with zero.

## How to run

Open `shear_bias_study.ipynb` in Google Colab or Jupyter and run all cells (about 6–10 minutes).
All random seeds are fixed, so the numbers above are reproduced exactly.

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute shear_bias_study.ipynb
```

## Repository contents

| Path | Contents |
|---|---|
| `shear_bias_study.ipynb` | The full analysis: simulation, measurement, bias fits, plots and results |
| `data/shape_measurements.csv` | Every measurement (80,000 rows): galaxy properties, true shear, measured shapes and sizes, failure flags |
| `data/bias_summary.csv` | m and c with bootstrap errors for every PSF / S/N condition and both methods |
| `data/size_summary.csv` | Median size bias per galaxy type, PSF and S/N |
| `data/psf_model_error.csv` | m and c versus PSF model FWHM error |
| `plots/` | All figures |
| `requirements.txt` | Python packages |

## Limitations

- Simple parametric galaxies, isolated (no blending or neighbours).
- Round PSFs only and shear applied along g1 only, so PSF anisotropy and leakage into the additive bias are not tested.
- Gaussian pixel noise only (no Poisson noise, detector effects or background errors).
- S/N is the optimal matched-filter S/N, which is higher than the flux-based S/N quoted by many surveys.
- One PSF-correction method (KSB as implemented in GalSim's HSM module), with a simple outlier cut.
- 400 galaxy pairs per condition give percent-level precision on m, not the 10⁻³ precision that real surveys need.

## Next steps

1. Compare the measured PSF-error sensitivity with the analytic prediction from second moments (roughly 2 T_PSF / T_gal).
2. Run REGAUSS and metacalibration on the same galaxies to see how much of the residual bias is specific to KSB.
3. Add PSF ellipticity and g2 shear to measure additive bias and PSF leakage.
4. Use realistic galaxy morphologies (e.g. COSMOS images), Poisson noise and blended neighbours.
5. Use these simulations, where the true shear is known, to train and validate a deep-learning PSF deconvolution or
   shape-measurement method, tested with the same m / c framework.

The earlier, simpler version of this project (10 galaxies, no bias estimates) is available in the commit history.
