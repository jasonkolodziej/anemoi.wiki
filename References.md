# References

Scope v2.1 and the reference implementation both make claims that trace to published work — algorithms named but not cited, thresholds stated as fact, methodological choices with a literature behind them. This page supplies the citations.

Entries marked **[implemented]** correspond to something in the codebase; **[claim]** backs a number or assertion in the scope; **[precedent]** is prior work the design either follows or should be measured against.

---

## 1. Tropical cyclone data

**Landsea, C. W., and J. L. Franklin, 2013:** Atlantic hurricane database uncertainty and presentation of a new database format. *Monthly Weather Review*, **141**(10), 3576–3592.
[doi:10.1175/MWR-D-12-00254.1](https://doi.org/10.1175/MWR-D-12-00254.1) · [PDF](https://www.nhc.noaa.gov/pdf/landsea-franklin-mwr2013.pdf)

**[implemented] The single most relevant paper to [Train/Serve Consistency](Train-Serve-Consistency).** It is both the HURDAT2 format reference and the quantification of best-track uncertainty, derived from a survey of the NHC Hurricane Specialists who build the tracks. Two things it establishes that the implementation depends on:

- <cite index="20-1">NHC best tracks are recorded at a precision of 5 kt for intensity, 1 mb for pressure, and 0.1° latitude/longitude — roughly 6 n mi</cite>. This is exactly the quantisation `emulate_working_fix()` applies, and `test_quantisation_can_leave_a_position_unchanged` pins.
- <cite index="11-1">A best track is a subjectively *smoothed* representation of a storm's history, based on a poststorm assessment of all available data</cite>, and <cite index="11-1">variations with periods shorter than 24 h are typically not captured</cite>. That smoothing is the leakage the working/final split exists to prevent — it is a property of the product, not an artefact.

**Torn, R. D., and C. Snyder, 2012:** Uncertainty of tropical cyclone best-track information. *Weather and Forecasting*, **27**(3), 715–729.
[doi:10.1175/WAF-D-11-00085.1](https://doi.org/10.1175/WAF-D-11-00085.1)

**[implemented] This is the paper to calibrate `WorkingTrackNoise` against.** It quantifies uncertainty by verifying Dvorak estimates against aircraft reconnaissance. Landsea and Franklin summarise its findings: <cite index="31-1">roughly 10 kt for tropical storms and 12 kt for category 1–2 and satellite-only major hurricanes, with pressure uncertainties near 7 mb for tropical storms, 10 mb for category 1–2, and 12 mb for major hurricanes</cite>.

That matters for the defaults. The implementation ships `intensity_rms_kt=5.0` and `pressure_rms_mb=3.0` as documented placeholders from the scope — **the literature suggests both are optimistic by roughly a factor of two**, and the pressure figure by more. The papers also find uncertainty is *intensity-dependent* (<cite index="29-1">position uncertainty decreases for more intense storms while intensity uncertainty increases with intensity</cite>), which the current scalar-RMS emulator does not represent. Worth folding in when `recalibrate_from_pairs()` runs against a real archive. See [Roadmap](Roadmap).

**Sampson, C. R., and A. J. Schrader, 2000:** The Automated Tropical Cyclone Forecasting System (version 3.2). *Bulletin of the American Meteorological Society*, **81**(6), 1231–1240.
[doi:10.1175/1520-0477(2000)081<1231:TATCFS>2.3.CO;2](https://doi.org/10.1175/1520-0477(2000)081%3C1231:TATCFS%3E2.3.CO;2)

The ATCF reference — the a-deck/b-deck format the working best-track ingestion will parse.

**HURDAT2 format documentation**, NHC: [Atlantic](https://www.nhc.noaa.gov/data/hurdat/hurdat2-format-atlantic.pdf) · [database](https://www.nhc.noaa.gov/data/hurdat/)

---

## 2. Reanalysis and operational analysis

**Hersbach, H., and Coauthors, 2020:** The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, **146**(730), 1999–2049.
[doi:10.1002/qj.3803](https://doi.org/10.1002/qj.3803)

The Stage A pretraining dataset. Also documents the ERA5T preliminary product on which the [skew audit](Monitoring) depends.

---

## 3. Potential intensity

**Emanuel, K. A., 1995:** Sensitivity of tropical cyclones to surface exchange coefficients and a revised steady-state model incorporating eye dynamics. *Journal of the Atmospheric Sciences*, **52**(22), 3969–3976.
[doi:10.1175/1520-0469(1995)052<3969:SOTCTS>2.0.CO;2](https://doi.org/10.1175/1520-0469(1995)052%3C3969:SOTCTS%3E2.0.CO;2)

**Bister, M., and K. A. Emanuel, 1998:** Dissipative heating and hurricane intensity. *Meteorology and Atmospheric Physics*, **65**, 233–240.
[doi:10.1007/BF01030791](https://doi.org/10.1007/BF01030791)

**[implemented, as a placeholder]** Scope §4.3 names "Kerry Emanuel's algorithm" for potential intensity. `features.potential_intensity()` is an SST/OHC/shear regression standing in for it.

The citation to use is both papers, not just the 1995 one. Emanuel's own description of the operational algorithm notes it <cite index="2-1">generalises the 1995 treatment to an open-cycle heat engine and accounts for dissipative heating, which earlier treatments neglected — modifications described in Bister and Emanuel (1998)</cite>. Reference implementation: [Emanuel's `pcmin` code, MIT](https://emanuel.mit.edu/maximum-intensity-estimation/). It needs a full thermodynamic sounding, which is why the proxy exists.

---

## 4. Rapid intensification

**Kaplan, J., and M. DeMaria, 2003:** Large-scale characteristics of rapidly intensifying tropical cyclones in the North Atlantic basin. *Weather and Forecasting*, **18**(6), 1093–1108.
[doi:10.1175/1520-0434(2003)018<1093:LCORIT>2.0.CO;2](https://doi.org/10.1175/1520-0434(2003)018%3C1093:LCORIT%3E2.0.CO;2)

**[implemented]** The source of `RI_THRESHOLD_KT = 30.0` and `RI_WINDOW_HOURS = 24`. Worth knowing where the number comes from: <cite index="74-1">RI is defined as approximately the 95th percentile of over-water 24-h intensity changes for Atlantic storms developing 1989–2000, which works out to a 30 kt increase</cite>. It is a percentile of a continuous distribution, not a physical discontinuity — <cite index="81-1">later work finds no discernible gap near 30 kt/24 h and describes the threshold as a statistical or practical choice</cite>.

So `ri_alert_probability: 0.3` in `monitoring.yaml` is a threshold on a threshold. Both are tunable, and neither is physics.

---

## 5. The cone of uncertainty

**NHC track forecast cone:** [Definition of the NHC Track Forecast Cone](https://www.nhc.noaa.gov/aboutcone.shtml) · [Forecast verification](https://www.nhc.noaa.gov/verification/)

**[implemented]** `CLIMATOLOGICAL_CONE_NM` is a placeholder table. The real construction: <cite index="85-1">circles are placed along the forecast track, each sized so that two-thirds of historical official forecast errors over a five-year sample fall within it</cite>. Radii are re-derived annually.

Published Atlantic values give a sense of the target. For 2023 (from 2018–22 errors), the radii in n mi were 26 at 12 h, 39 at 24 h, 53 at 36 h, 67 at 48 h, 99 at 72 h, 145 at 96 h and 205 at 120 h (tabulated by [Predicting Tropical Cyclone Track Forecast Errors using a Probabilistic Neural Network](https://arxiv.org/abs/2503.09840), appendix S5). The implementation's placeholders are close to these, which is convenient but not a substitute for pulling the current season's table.

**One thing that has changed and the scope does not reflect:** for the 2026 season <cite index="90-1">NHC is issuing an experimental cone graphic built from **ellipses rather than circles**, to account separately for the speed and directional components of forecast error</cite>. That maps directly onto the cross-track/along-track decomposition the implementation already computes in `metrics/track.py` — an elliptical `ConeSegment` is a natural extension and would align the product with where NHC is heading. See [Roadmap](Roadmap).

---

## 6. Machine learning weather prediction

The four papers that constitute the prior art for this system's architecture choices.

**Pathak, J., and Coauthors, 2022:** FourCastNet: A global data-driven high-resolution weather model using adaptive Fourier neural operators.
[arXiv:2202.11214](https://arxiv.org/abs/2202.11214)

**Bi, K., L. Xie, H. Zhang, X. Chen, X. Gu, and Q. Tian, 2023:** Accurate medium-range global weather forecasting with 3D neural networks. *Nature*, **619**(7970), 533–538.
[doi:10.1038/s41586-023-06185-3](https://doi.org/10.1038/s41586-023-06185-3)

Pangu-Weather. The precedent for the [Transformer](Model-Catalog) backbone.

**Lam, R., and Coauthors, 2023:** Learning skillful medium-range global weather forecasting. *Science*, **382**(6677), 1416–1421.
[doi:10.1126/science.adi2336](https://doi.org/10.1126/science.adi2336) · [arXiv:2212.12794](https://arxiv.org/abs/2212.12794) · [code](https://github.com/google-deepmind/graphcast)

GraphCast. **[precedent]** The direct precedent for the GNN component, and specifically for TC work: <cite index="34-1">it outperforms the most accurate operational deterministic systems on 90% of 1380 verification targets, with forecasts supporting better severe event prediction including tropical cyclone tracking</cite>.

**Price, I., and Coauthors, 2025:** Probabilistic weather forecasting with machine learning. *Nature*, **637**(8044), 84–90.
[doi:10.1038/s41586-024-08252-9](https://doi.org/10.1038/s41586-024-08252-9) · [arXiv:2312.15796](https://arxiv.org/abs/2312.15796)

GenCast. **[precedent] The closest published analogue to MERIDIAN** — a conditional diffusion model generating weather ensembles, and <cite index="53-1">the first probabilistic ML weather model to significantly outperform ECMWF's ENS at high resolution</cite>.

**It is also independent validation of the entire §4.6 train/serve policy.** GenCast was trained on ERA5, and <cite index="53-1">has since been fine-tuned on operationally available HRES-fc0 data as part of Google's WeatherNext family of operational models</cite> — the released repository <cite index="56-1">provides download links for both ERA5 and operational versions of the model weights</cite>.

That is exactly the Stage A / Stage B structure, arrived at independently by a team shipping an operational system. Pretrain on reanalysis for volume, fine-tune on the operational analysis for deployment, and keep the two sets of weights distinct. Worth citing in §4.6 directly: the policy is not a local invention, it is convergent practice.

---

## 7. Forecast verification

**Diebold, F. X., and R. S. Mariano, 1995:** Comparing predictive accuracy. *Journal of Business & Economic Statistics*, **13**(3), 253–263.
[doi:10.1080/07350015.1995.10524599](https://doi.org/10.1080/07350015.1995.10524599) · [PDF](https://www.sas.upenn.edu/~fdiebold/papers/paper68/pa.dm.pdf)

**[implemented]** `metrics.track.diebold_mariano`.

**Coroneo, L., and F. Iacone, 2024:** Testing for equal predictive accuracy with strong dependence.
[arXiv:2409.12662](https://arxiv.org/abs/2409.12662)

**[implemented — supports the docstring caveat]** The implementation warns that serially-correlated 6-hourly fixes must be aggregated to one case per storm first. This paper is why: <cite index="103-1">the power of the DM test decreases as dependence in the loss differential increases, and past a certain threshold the test has no power and the correct null is spuriously rejected</cite>. Applied naively to 6-hourly fixes from the same storm, the test would not merely be anti-conservative — it could reject in the wrong direction. The aggregation helper is [still unwritten](Roadmap).

**Gneiting, T., and A. E. Raftery, 2007:** Strictly proper scoring rules, prediction, and estimation. *Journal of the American Statistical Association*, **102**(477), 359–378.
[doi:10.1198/016214506000001437](https://doi.org/10.1198/016214506000001437)

**[implemented]** The CRPS form used in `metrics.probabilistic.crps_ensemble` — `E|X − y| − ½E|X − X'|` — is the kernel representation from this paper. It also supplies the property the docstring relies on: for a deterministic forecast, CRPS reduces to absolute error.

Original CRPS: **Matheson, J. E., and R. L. Winkler, 1976:** Scoring rules for continuous probability distributions. *Management Science*, **22**(10), 1087–1096. [doi:10.1287/mnsc.22.10.1087](https://doi.org/10.1287/mnsc.22.10.1087)

**Hamill, T. M., 2001:** Interpretation of rank histograms for verifying ensemble forecasts. *Monthly Weather Review*, **129**(3), 550–560.
[doi:10.1175/1520-0493(2001)129<0550:IORHFV>2.0.CO;2](https://doi.org/10.1175/1520-0493(2001)129%3C0550:IORHFV%3E2.0.CO;2)

**[implemented]** `metrics.probabilistic.rank_histogram`. **Read this before drawing conclusions from one.** Its central point is that a U-shaped histogram does not uniquely indicate underdispersion — observation error and conditional biases produce the same signature. Since underdispersion is the failure mode MERIDIAN is most likely to exhibit, this is the paper that stops the diagnostic being over-read.

**Hersbach, H., 2000:** Decomposition of the continuous ranked probability score for ensemble prediction systems. *Weather and Forecasting*, **15**(5), 559–570.
[doi:10.1175/1520-0434(2000)015<0559:DOTCRP>2.0.CO;2](https://doi.org/10.1175/1520-0434(2000)015%3C0559:DOTCRP%3E2.0.CO;2)

Decomposing CRPS into reliability and resolution, useful when a CRPS regression needs diagnosing.

---

## 8. Physics-informed networks

**Raissi, M., P. Perdikaris, and G. E. Karniadakis, 2019:** Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations. *Journal of Computational Physics*, **378**, 686–707.
[doi:10.1016/j.jcp.2018.10.045](https://doi.org/10.1016/j.jcp.2018.10.045)

**[implemented]** The canonical PINN reference, and the one that settles the §3.6 correction recorded in the [Decision Log](Decision-Log): governing equations enter through the **loss**, not the forward pass. v2's §3.6 listed them under "Input".

**Karniadakis, G. E., and Coauthors, 2021:** Physics-informed machine learning. *Nature Reviews Physics*, **3**(6), 422–440.
[doi:10.1038/s42254-021-00314-5](https://doi.org/10.1038/s42254-021-00314-5)

---

## 9. Baselines and targets

**NHC Forecast Verification:** [verification homepage](https://www.nhc.noaa.gov/verification/) · [error database](https://www.nhc.noaa.gov/verification/verify7.shtml) · [GPRA history](https://www.nhc.noaa.gov/verification/pdfs/GPRA_history.pdf) · [2024 report](https://www.nhc.noaa.gov/verification/pdfs/Verification_2024.pdf) · [2025 preview](https://www.nhc.noaa.gov/pdf/NHC_Verification_Report_2025_Preview.pdf)

**[claim — and the numbers are worse for us than the scope admits]**

Scope Appendix B sets a 48 h track target of `< 75 nm` with a production threshold of `< 90 nm`, and notes that recent NHC performance "suggests the v2 absolute targets may trail the consensus baseline." That note understates it.

| Season | NHC official 48 h Atlantic track error |
|---|---|
| 2023 | 69 n mi (a difficult year) |
| 2024 | **45.4 n mi** — a record; <cite index="104-1">mean track errors at every forecast interval broke accuracy records</cite> |
| 2025 | **53.4 n mi** — <cite index="106-1">below the 2020–2024 means at every lead time</cite> |

NOAA's own GPRA target for 2026 is 51.0 n mi. So the operating baseline is roughly **45–55 nm at 48 h**, not the 55–65 the wiki previously stated, and not remotely close to 90.

**A system whose *production threshold* is 90 nm would be admitted to production while being twice as bad as the incumbent.** The beat-rate gate is the only thing preventing that, which is precisely why it is the primary criterion. The absolute thresholds should be re-derived from the verification database rather than adjusted by intuition. See [Verification Metrics](Verification-Metrics).

Two useful notes from the 2025 report for anyone building the backtest:

- <cite index="106-1">Atlantic 24–72 h track errors have fallen roughly 75% over about twenty years, with 60–70% reductions at 96–120 h</cite>. Any historical backtest spanning decades is scored against a **moving** baseline; a fixed threshold is meaningless across that span.
- <cite index="106-1">The report uses CLIPER5, a climatology-and-persistence model, to estimate baseline difficulty, and interprets 2025's larger intensity errors as evidence that the season was substantially harder to forecast than normal</cite>. A difficulty-normalised baseline belongs in the verification layer alongside raw error — a good year and an easy year are not the same thing, and the beat rate alone will not distinguish them.

**Cangialosi, J. P., and Coauthors, 2020:** Recent progress in tropical cyclone intensity forecasting at the National Hurricane Center. *Weather and Forecasting*, **35**(5), 1913–1922. [doi:10.1175/WAF-D-20-0059.1](https://doi.org/10.1175/WAF-D-20-0059.1)

---

## What to do with this

Three of these are not just citations — they change something.

1. **Torn & Snyder (2012)** says the working-track noise defaults are optimistic and that the error is intensity-dependent. Recalibrating against it, or against a real archive, comes before Stage B is meaningful.
2. **GenCast's operational fine-tuning** is independent confirmation of §4.6 and should be cited in it. It also means the ERA5→operational two-stage pattern has a public reference implementation to compare against.
3. **NHC's 2024–25 verification numbers** make Appendix B's absolute thresholds untenable as written. They need re-deriving, not adjusting.

The 2026 experimental **elliptical cone** is a fourth, lower-priority item: it fits the cross/along-track decomposition already in the codebase.

---

Related: [Verification Metrics](Verification-Metrics) · [Train/Serve Consistency](Train-Serve-Consistency) · [Decision Log](Decision-Log) · [Roadmap](Roadmap)
