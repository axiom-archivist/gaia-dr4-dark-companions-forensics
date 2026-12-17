# Eight Unclaimed Dark Compact-Object Candidates in Gaia DR4's `no_m1` Orbital + SB1 Blind Spot and Raw-Epoch Alias Refutation of Gaia DR4 5548704572242388224

**Author:** Yassir Essai (Independent Researcher, `axiom-archivist`)  
**Date:** December 17, 2026  

---

## Abstract

We present a two-part forensic astrometric and spectroscopic investigation of **Gaia Data Release 4 (DR4)** targeting dormant heavy neutron star and lower mass-gap black hole ($\sim 1.7\text{--}2.5\,M_\odot$) binaries.

1. **All-Sky `no_m1` Orbital + SB1 Blind Spot:** We identify and exhaustively mine a structural blind spot missed by automated DR4 compact-object screens: non-variable, unblended subgiant and giant binaries that (i) carry an astrometric `Orbital` solution without `AstroSpectroSB1` or eclipsing solutions, (ii) possess a matching radial-velocity orbit in Gaia DR4, and (iii) lack a primary-mass entry in `gaiadr4.nss_masses` (GAMS `m1_status = no_row`) due to Galactic-plane dust or evolved surface gravity ($\log g < 3.8$). Across `44,221` all-sky `Orbital` $\times$ `rvs_two_body_orbit` pairs ($f_{M,\text{ast}} \ge 0.55\,M_\odot$), we isolate `35` pure double-blindspot systems and verify nine clean, non-variable targets directly in Gaia DR4's raw 66-month 10-CCD `epoch_astrometry`. Using **independent `SB1` radial-velocity orbits** (`bootstrap_probability = 1.0` for all 7 SB1 targets) paired with **final** astrometric inclinations—avoiding reliance on preliminary LIA orbital geometry—we compute the photocenter ratio $a_{0,\text{final}} / a_{1,\text{SB1}}(i_{\text{final}})$ with 20,000-draw Monte Carlo uncertainty propagation and parallax zero-point sensitivity checks. One candidate (`2207907760480934400`, $a_0/a_1 = 0.843 \pm 0.056$) is openly demoted for luminous dilution ($l \approx 11.5\%$), leaving **eight unclaimed dark compact-object candidates** with $22.9\text{--}69.3\,\mu\text{as}$ raw residual RMS ($\chi^2_\nu = 0.78\text{--}3.38$), zero multipeaks, zero blends, zero $<3''$ neighbors, and zero GALEX UV detections. Three Tier-1 headliners—bright edge-on giant **`6741195537533576704`** ($G = 12.12$, $22.9\,\mu\text{as}$ RMS, $a_0/a_1 = 1.023 \pm 0.035$, $M_2 = 1.82\text{--}2.17\,M_\odot$) and low-luminosity subgiants **`2144364470950982272`** ($M_{G,0} = +1.65$, $26.6\,\mu\text{as}$, $a_0/a_1 = 0.936 \pm 0.024$) and **`5296714339868296192`** ($M_{G,0} = +1.39$, $33.4\,\mu\text{as}$, $a_0/a_1 = 0.917 \pm 0.037$)—exclude single main-sequence companions at $+9.5\sigma$ to $+29.1\sigma$ and place equal-mass inner main-sequence triples in $+2.4\sigma$ to $+6.0\sigma$ tension under catalog parallaxes.
2. **Source-Specific Raw-Epoch Alias Refutation of `Gaia DR4 5548704572242388224`:** We refute an official `gaiadr4.nss_masses` lower mass-gap black hole candidate ($M_2 = 3.08\,[2.57\text{--}3.72]\,M_\odot$ around a $0.744\,M_\odot$ K-dwarf at $P = 101.42\,\text{d}$, GAMS $p_{\text{tr}} = 1.46 \times 10^{-9}$). Unpacking all 78 AGIS FoV transits (`675` CCDs), we show that a long-period orbit ($P \approx 2131\text{--}3000\,\text{d}$) beats $101.42\,\text{d}$ by $\Delta\chi^2 = +25\text{--}29$, noiseless window-function injection reveals $93.7\%$ South-Ecliptic-Pole alias leakage ($\beta = -75.76^\circ$), and $95\text{--}96\%$ of unrestricted $20\text{--}5000\,\text{d}$ bootstrap resamples select $P > 1000\,\text{d}$, collapsing the companion to a $0.24\text{--}0.33\,M_\odot$ M-dwarf.

---

## 1. Master Astrometric & Spectroscopic Catalog (Tables 1–4)

### Table 1: Astrometric and Spectroscopic Properties

| ID (Tier) | Gaia DR4 Source ID | Dist [pc (ly)] | G | M_G0 | Teff / log g | RV (N) | P_ast / P_RV [d] | e_RV | K1 [km/s] | i_final |
|---|---|---:|---:|---:|---|---|---:|---:|---:|---:|
| **G3** (Tier 1) | `6741195537533576704` | 2071 (6,755) | 12.12 | +0.11 | 4258 / 2.12 | SB1 (29) | 905.8 / 911.1 | 0.498 | 23.00 ± 0.40 | 84.7° ± 0.6° |
| **G2** (Tier 1) | `2144364470950982272` | 1578 (5,146) | 12.64 | +1.65 | 4483 / 2.65 | SB1 (42) | 464.4 / 460.7 | 0.329 | 20.75 ± 0.30 | 126.8° ± 1.1° |
| **G1** (Tier 1) | `5296714339868296192` | 1504 (4,907) | 12.65 | +1.39 | 4764 / 3.18 | SB1 (34) | 1028.0 / 1022.9 | 0.543 | 23.08 ± 0.82 | 79.0° ± 0.6° |
| **G8** (Tier 2) | `5349312674038365440` | 3570 (11,645) | 13.78 | +0.64 | 4792 / 2.50 | SB1 (22) | 1079.7 / 1099.0 | 0.132 | 18.10 ± 1.18 | 98.8° ± 1.3° |
| **G5** (Tier 2) | `5930546436381811840` | 3466 (11,304) | 12.62 | -0.34 | 4032 / 1.67 | SB1 (21) | 833.8 / 841.1 | 0.280 | 11.65 ± 0.42 | 34.3° ± 2.7° |
| **G7** (Tier 2) | `6148356601757179008` | 2581 (8,417) | 12.99 | +0.56 | 4877 / 2.90 | SB1 (42) | 561.7 / 557.3 | 0.036 | 12.77 ± 0.48 | 37.4° ± 2.3° |
| **T8** (Tier 2) | `4068184952623257856` | 1526 (4,979) | 13.57 | +0.26 | 4709 / 2.16 | LIA (14) | 1187.3 / 1197.0 | 0.031 | 17.54 ± 1.60 | 95.2° ± 0.9° |
| **T4** (Tier 2) | `5944524394591680896` | 2143 (6,990) | 14.23 | +0.01 | 4625 / 2.35 | LIA (17) | 1593.0 / 1532.3 | 0.556 | 21.37 ± 2.73 | 98.5° ± 1.3° |
| **G6** (Demoted) | `2207907760480934400` | 1535 (5,006) | 14.00 | -0.90 | 6889 / 2.90 | SB1 (33) | 597.5 / 593.0 | 0.053 | 25.13 ± 1.49 | 66.5° ± 1.3° |

### Table 2: Raw 66-Month 10-CCD `epoch_astrometry` Verification

| ID | Gaia DR4 Source ID | N_tr | mp/bl/n3" | red_chi2 (5p → 9p) | Δχ² | F-stat | RMS | Orb/SA | JK min Δχ² | Boot (20%) |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| **G3** | `6741195537533576704` | 57 | 0/0/0 | 145.1 → 0.88 | 7,502 | 2,135.9 | 22.9 μas | 16.5× | 6,541 | 100% |
| **G2** | `2144364470950982272` | 78 | 0/0/0 | 151.6 → 0.95 | 11,003 | 2,882.6 | 26.6 μas | 43.8× | 10,437 | 100% |
| **G1** | `5296714339868296192` | 73 | 0/0/0 | 347.8 → 1.47 | 23,553 | 4,004.3 | 33.4 μas | 32.0× | 20,413 | 100% |
| **G8** | `5349312674038365440` | 100 | 0/0/0 | 35.8 → 1.16 | 3,291 | 706.6 | 45.0 μas | 45.9× | 3,097 | 100% |
| **G5** | `5930546436381811840` | 69 | 0/0/0 | 95.8 → 0.78 | 6,082 | 1,942.2 | 24.0 μas | 20.4× | 5,776 | 100% |
| **G7** | `6148356601757179008` | 84 | 0/0/0 | 76.2 → 1.01 | 5,941 | 1,475.1 | 31.2 μas | 9.5× | 5,540 | 100% |
| **T8** | `4068184952623257856` | 67 | 0/0/0 | 275.3 → 3.38 | 16,871 | 1,249.5 | 69.3 μas | 2.5× | 15,180 | 100% |
| **T4** | `5944524394591680896` | 49 | 0/0/0 | 53.8 → 0.83 | 2,336 | 695.0 | 45.0 μas | 7.8× | 1,918 | Ecc.* |
| **G6** | `2207907760480934400` | 80 | 0/0/0 | 80.7 → 1.28 | 5,961 | 1,160.7 | 52.0 μas | 150.7× | 5,510 | 100% |

*\*For `T4` (`5944524394591680896`, `e = 0.60`), the 2D `(P, e)` grid favors `P = 1550 d, e = 0.60` ($\chi^2_\nu = 0.83$) over the best circular fit ($\chi^2_\nu = 3.67$) by $\Delta\chi^2 = +113.8$, with a `50×` eccentric bootstrap period of `1550 [1450–1600] d`.*

### Table 3: LIA-Independent Photocenter Darkness, Companion Masses & Impostor Audit

| ID | Gaia DR4 Source ID | a0/a1 (NSS) | a0/a1 (ZP-cor) | l_med (2σ max) | M2_min (1.5) | M2_RV (1.0) | M2_RV (1.5) | M2_ast (ZP-cor) | vs 1-MS / Triple |
|---|---|---:|---:|---|---:|---:|---:|---:|---|
| **G3** | `6741195537533576704` | 1.023 ± 0.035 | 0.923 | 0.0% (<2.9%) | 2.15 | 1.82 | 2.17 ± 0.07 | 2.27 (1.92) | +9.5σ / +2.4σ |
| **G2** | `2144364470950982272` | 0.936 ± 0.024 | 0.859 | 3.9% (<7.0%) | 1.47 | 1.74 | 2.08 ± 0.07 | 1.85 (1.62) | +29.1σ / +6.0σ |
| **G1** | `5296714339868296192` | 0.917 ± 0.037 | 0.834 | 5.2% (<10.4%) | 2.19 | 1.90 | 2.25 ± 0.14 | 1.95 (1.68) | +18.1σ / +3.3σ |
| **G8** | `5349312674038365440` | 0.988 ± 0.088 | 0.799 | 0.7% (<12.1%) | 2.01 | 1.70 | 2.03 ± 0.22 | 2.03 (1.46) | +4.3σ / +0.8σ |
| **G5** | `5930546436381811840` | 1.102 ± 0.096 | 0.916 | 0.0% (<5.5%) | 0.89 | 1.71 | 2.04 ± 0.26 | 2.42 (1.79) | +3.0σ / +1.4σ |
| **G7** | `6148356601757179008` | 1.087 ± 0.078 | 0.931 | 0.0% (<3.9%) | 0.88 | 1.49 | 1.80 ± 0.18 | 2.04 (1.60) | +4.6σ / +1.8σ |
| **T8** | `4068184952623257856` | 1.007 ± 0.095 | 0.930 | 0.0% (<11.8%) | 2.03 | 1.70 | 2.03 ± 0.30 | 2.08 (1.83) | +3.2σ / +0.7σ |
| **T4** | `5944524394591680896` | 1.060 ± 0.227 | 0.959 | 0.0% (<31.3%) | 2.37 | 1.99 | 2.30 ± 0.59 | 2.42 (2.05) | +1.7σ / +0.6σ |
| **G6** | `2207907760480934400` | 0.843 ± 0.056 | 0.773 | 11.5% (<21.4%) | 2.49 | 2.47 | 2.86 ± 0.31 | 2.14 (1.86) | +2.3σ / -1.8σ |

### Table 4: 2027–2030 Ground-Based Spectroscopic & Conjunction Ephemerides (Ref: J2017.5)

| ID | Gaia DR4 Source ID | RA [deg] | Dec [deg] | G | i_final | Next RV Max | Next RV Min | Next Conjunction |
|---|---|---:|---:|---:|---:|---|---|---|
| **G3** | `6741195537533576704` | 294.10419 | -35.37898 | 12.12 | 84.7° | 2029-01-06 | 2027-02-21 | 2029-03-19 |
| **G2** | `2144364470950982272` | 282.25659 | +50.31669 | 12.64 | 126.8° | 2027-01-28 | 2027-06-13 | 2027-04-08 |
| **G1** | `5296714339868296192` | 135.18802 | -64.16719 | 12.65 | 79.0° | 2027-11-05 | 2029-04-21 | 2029-01-20 |
| **G8** | `5349312674038365440` | 168.95354 | -51.61193 | 13.78 | 98.8° | 2027-08-25 | 2028-12-19 | 2028-05-19 |
| **G5** | `5930546436381811840` | 249.48549 | -54.08768 | 12.62 | 34.3° | 2028-10-27 | 2027-05-15 | 2029-02-22 |
| **G7** | `6148356601757179008` | 183.14141 | -41.68349 | 12.99 | 37.4° | 2027-11-03 | 2027-02-03 | 2028-03-18 |
| **T8** | `4068184952623257856` | 265.15103 | -24.87680 | 13.57 | 95.2° | 2029-10-20 | 2028-03-24 | 2027-05-16 |
| **T4** | `5944524394591680896` | 247.66195 | -43.48048 | 14.23 | 98.5° | 2029-02-06 | 2029-10-29 | 2029-07-12 |
| **G6** | `2207907760480934400` | 341.02397 | +62.20934 | 14.00 | 66.5° | 2028-04-06 | 2027-06-20 | 2027-01-10 |

---

## 2. Highlights, Self-Caught Demotion & Caveats

* **Tier-1 Headliners (`G3`, `G2`, `G1`):**
  * **`G3` (`6741195537533576704`, `G = 12.12`, `6,755 ly`):** Purest dark-photocenter candidate (`a0/a1 = 1.023 ± 0.035`, `l_med = 0.0%`, `l < 2.9%` at `2σ`), `22.9 μas` RMS (`red_chi2 = 0.88`), independent 29-obs `SB1` (`sig = 58.2`), edge-on `i = 84.7°`, `M2_RV = 1.82–2.17 ± 0.07 M_sun` (`M2_min = 2.15 M_sun` at `M1 = 1.5 M_sun`), single-MS ruled out at `+9.5σ`, equal-mass inner triple at `+2.4σ`.
  * **`G2` (`2144364470950982272`, `G = 12.64`, `5,146 ly`):** Faintest subgiant host (`M_G0 = +1.65`, `A_G = 0.18`), 42-obs `SB1` (`sig = 69.5`), `26.6 μas` RMS (`red_chi2 = 0.95`), `M2_RV = 1.74–2.08 ± 0.07 M_sun`. Rules out a single MS star at `+29.1σ` and places an equal-mass `1.04 + 1.04 M_sun` inner triple (`l = 13.8%`) in `+6.0σ` tension (`+2.8σ` even after ZP correction).
  * **`G1` (`5296714339868296192`, `G = 12.65`, `4,907 ly`):** Second subgiant (`M_G0 = +1.39`, `log g = 3.18`), 34-obs `SB1`, `33.4 μas` RMS (`F = 4,004`), edge-on `i = 79.0°`, `M2_RV = 1.90–2.25 ± 0.14 M_sun` (`M2_min = 2.19 M_sun` at `M1 = 1.5 M_sun`). Excludes single MS at `+18.1σ` and puts an equal-mass triple in `+3.3σ` tension.
* **Open Demotion of `G6` (`2207907760480934400`):** Using the independent 33-obs `SB1` amplitude (`K1 = 25.13 km/s`) drops `a0/a1` to `0.843 ± 0.056` (`0.773` ZP-corrected), indicating `l ≈ 11.5–17%` companion light consistent with luminous dilution.
* **Systematic Caveats:** (1) Applying GAMS's tentative parallax zero-point offset (`+0.03–0.06 mas`) lowers `a0/a1` by `8–20%`, though the spectroscopic masses `M2_RV(i_final)` are strictly parallax-independent; (2) compact equal-mass inner MS+MS binaries contribute only `2–5%` optical flux around `M_G0 ≈ 0` giants (`~14%` around subgiants `G1/G2`), making high-resolution blue/optical follow-up spectra (VLT/UVES, Magellan/MIKE, Keck/HIRES) the decisive confirmation step.

---

## 3. Source-Specific Alias Refutation: `Gaia DR4 5548704572242388224`

| Model | Sample | χ² (χ²_ν) | Δχ² vs 5p | a0 [mas] | fM_ast [M_sun] | M2_dark [M_sun] |
|---|---|---:|---:|---:|---:|---:|
| 5-param Single Star | All 78 | 720.5 (9.87) | 0.0 | — | — | — |
| 7-param Acceleration | All 78 | 294.1 (4.14) | 426.5 | — | — | — |
| Gaia Catalog Alias (`P = 101.42 d, e = 0.25`) | All 78 | 119.5 (1.73) | 601.0 | 0.692 | 2.568 | 3.70 |
| Long-Period Circular (`P = 2131 d`) | All 78 | 93.5 (1.36) | 627.0 | 0.931 | 0.0156 | 0.25 |
| Long-Period Eccentric (`P = 3000 d, e = 0.3`) | All 78 | 90.5 (1.31) | 630.0 | 1.466 | 0.0319 | 0.33 |
| Gaia Catalog Alias (`P = 101.42 d, e = 0.25`) | Clean 76 | 110.6 (1.65) | 451.7 | 0.644 | — | — |
| Long-Period Circular (`P = 2131 d`) | Clean 76 | 85.6 (1.28) | 476.7 | 0.894 | 0.0138 | 0.24 |

* **Window-Function Injection Proof:** At ecliptic latitude `β = −75.76°`, injecting a noiseless `2131 d` orbit into the exact `(t_k, ψ_k, σ_k)` timestamps leaks **`93.7%`** of its `Δχ²` into `101.42 d` (with exact half-precession beat `1/101.42 + 1/45.66 = 1/31.49 d⁻¹`).
* **Unrestricted Global Bootstrap (`20–5000 d`):** **`96%`** (All 78) and **`95%`** (Clean 76) select `P > 1000 d`, refuting the official `3.08 [2.57–3.72] M_sun` `nss_masses` black hole candidate as an ordinary **`0.24–0.33 M_sun` M-dwarf**.

---

## 4. Prior-Mention Audit Summary (Cutoff: December 17, 2026 UTC)

Audited across 286 full-text HTML/PDF arXiv papers, ESA DR4 tables, GAMS, all major December 2026 Zenodo deposits (including Devine 24903799, Rush 24752647/24785335/25105725, Pinho 25107657, Jindal 25022863, Srivastava 24886963, Kumar 24969918, Stahl 24883529, 25098777, 25260040), Skydex, Space Dealer (AS-028/AS-044), Wilson, and SIMBAD:
* `G1, G2, G3, G5, G7, G8` (and demoted `G6`) previously appeared only in Kumar's 40,748-row raw orbit-quality input table (`data/quality_sample.csv.gz`, Zenodo 24969918) and were excluded prior to candidate screening (`log g < 3.8`, missing `m1`); **zero prior individual compact-companion claims** were found.
* `T8` (`4068184952623257856`) and `T4` (`5944524394591680896`) had **zero external claims or screening rows** beyond routine ESA/GAMS tables.
* `5548704572242388224` had **zero prior source-specific alias refutations**.