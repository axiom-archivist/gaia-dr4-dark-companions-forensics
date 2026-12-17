# Gaia DR4 Forensic Astrometry: Eight Unclaimed Dark Compact-Object Candidates & Raw-Epoch Refutation of Gaia DR4 5548704572242388224

<!-- After publishing on Zenodo, paste your Zenodo DOI badge Markdown right below this line -->

**Author:** Yassir Essai (`axiom-archivist`)  
**Release Date:** December 17, 2026  

## Overview

This repository accompanies our two-part forensic astrometric and spectroscopic study of **Gaia Data Release 4 (DR4)**:

1. **Eight Unclaimed Dark Compact-Object Candidates (`no_m1` Orbital + SB1 Blind Spot):** Exhaustive all-sky mining of non-variable, unblended subgiant and giant binaries carrying an astrometric `Orbital` solution (without `AstroSpectroSB1` or eclipsing solutions), a matching radial-velocity orbit, and no primary-mass row in `gaiadr4.nss_masses` (GAMS `m1_status = no_row`). Verified directly in raw 66-month 10-CCD `epoch_astrometry` ($22.9\text{--}69.3\,\mu\text{as}$ residual RMS, zero multipeaks/blends, zero $<3''$ neighbors, zero GALEX UV detections) and LIA-independent `SB1` photocenter darkness tests, led by Tier-1 headliners **`6741195537533576704`** (`G3`), **`2144364470950982272`** (`G2`), and **`5296714339868296192`** (`G1`), with open luminous-dilution demotion of `2207907760480934400` (`G6`).
2. **Source-Specific Raw-Epoch Alias Refutation (`Gaia DR4 5548704572242388224`):** Direct 78-transit (675-CCD) refutation of an official `nss_masses` lower mass-gap black hole candidate ($M_2 = 3.08\,[2.57\text{--}3.72]\,M_\odot$ at $P = 101.42\,\text{d}$), demonstrating $93.7\%$ South-Ecliptic-Pole window-function alias leakage ($\beta = -75.76^\circ$) and $95\text{--}96\%$ unrestricted global bootstrap preference for $P > 1000\,\text{d}$ ($\Delta\chi^2 = +25\text{--}29$), collapsing the companion to a $0.24\text{--}0.33\,M_\odot$ M-dwarf.

## Repository Contents

1. **Manuscript:**
   * `GaiaDR4_Unclaimed_Dark_Companions_and_Alias_Refutation.pdf` — Compiled PDF manuscript.
   * `GaiaDR4_Unclaimed_Dark_Companions_and_Alias_Refutation.md` — Markdown edition for browser reading.
   * `GaiaDR4_Unclaimed_Dark_Companions_and_Alias_Refutation.tex` — LaTeX source.
2. **Diagnostic Figures:**
   * `Phase9_Gold8_True9p_Orbits_Grid.png`
   * `Phase8_Knockout_T8_4068_1187d_2.1Msun_4068184952623257856.png`
   * `Phase8_Knockout_T4_5944_1593d_2.5Msun_5944524394591680896.png`
   * `Phase6_BH1_Alias_Knockout.png`
3. **Machine-Readable Data Catalogs:**
   * `Final9_Unclaimed_MasterCatalog.csv` — Master LIA-independent catalog + 2027–2030 follow-up ephemerides.
   * `Phase8B_ALL_PureDoubleBlindspot_fM055.csv` — Complete 35-source all-sky pure double-blindspot drain ($f_{M,\text{ast}} \ge 0.55\,M_\odot$).
   * `Phase9_Gold8_Knockout_Scorecard.csv` — Raw 66-month 10-CCD `epoch_astrometry` verification metrics.
   * `data/epoch_astro_*.csv` (or zipped bundle) — Raw ESA DataLink 66-month epoch-astrometry CSVs.
4. **Reproducible Analysis Notebook:**
   * `GaiaDR4_Forensic_Astrometry_Pipeline.ipynb` (renamed from `Untitled9.ipynb`).

## Zenodo Deposit Metadata

* **Resource Type:** Publication → Preprint
* **Title:** *Eight Unclaimed Dark Compact-Object Candidates in Gaia DR4's no_m1 Orbital + SB1 Blind Spot and Raw-Epoch Alias Refutation of Gaia DR4 5548704572242388224*
* **Author:** Essai, Yassir (Independent Researcher)
* **Keywords:** `Gaia DR4`, `astrometric binaries`, `neutron stars`, `black holes`, `mass gap`, `epoch astrometry`, `spectroscopic binaries`, `scanning-law alias`
* **Related Works:** `https://github.com/axiom-archivist/gaia-dr4-dark-companions-forensics` (*Is supplemented by*)

## License

* **Code & analysis notebooks:** MIT License (see `LICENSE`).
* **Manuscript, figures, and CSV data catalogs:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`).