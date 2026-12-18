# YSO-variability
Reproduces analysis presented in YSO variability paper

The code is structured into notebooks:

| No. | Notebook | What it does | Paper sections | Figures | Tables |
|---|---|---|---|---|---|
| 01 | Base sample | Cross-matches the membership, morphology and accretion catalogues, downloads the K2 light curves from MAST and applies the light-curve cuts | 2 | 1 | — |
| 02 | V866 Sco fit | Fits one light curve step by step to show the method: periodogram, bending power-law and DRW fits, simulations, profile likelihood and rms–flux relation | 3 | 2 | — |
| 03 | Reliable sample | Applies the six reliability criteria and selects the clean subsample | 4.1 | 3 | — |
| 04 | Batch fits | Fits every light curve in the base or reliable sample; gallery of the reliable fits, bend frequencies, spectral shapes and rms–flux relations | 4.1, 4.3, 4.4 | 4, 6 | 1, 2 |
| 05 | Example fits | Example power spectra with rms–flux insets for DO Tau and EPIC 204864076 | 4.1 | 5 | — |
| 06 | Plane and rotation | Compares the bend frequencies with the variability-plane prediction; compiles rotation periods and compares them with the bend time-scales | 4.5, 4.6, 4.7 | 7, 8, 9 | — |
| 07 | Radii | Bend, corotation and magnetospheric truncation radii | 4.7 | 10 | 3 |
| 08 | ZTF | Gaussian-process power-spectrum fits of the ZTF light curves, to test the K2 selection effects | 5.1 | 11 | — |
