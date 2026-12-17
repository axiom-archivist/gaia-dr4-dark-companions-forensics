# Gaia DR4 Dark-Companion Candidates & 101-Day Orbit Alias Test

**Author:** Yassir Essai (`axiom-archivist`)  
**Release Date:** December 17, 2026 (Revised v2)  
**Zenodo DOI:** *(Add badge after publishing v2 on Zenodo)*

---

## Overview

This repository accompanies the preprint **"Candidate Dark Companions in Gaia DR4 Systems Without Catalogued Masses, and a 101-Day Orbit Alias Test"** (Essai 2026). Using Gaia DR4's calibrated 66-month `epoch_astrometry`, independent `nss_two_body_orbit` `SB1` radial-velocity solutions, and archival multi-band photometry, the study presents:

1. **Eight Dark-Companion Candidates Missing `nss_masses` Rows:**
   * **Tier 1 (`SB1`-Supported Priority Candidates):** `G3` (`6741195537533576704`), `G2` (`2144364470950982272`), `G1` (`5296714339868296192`) — bright (`G = 12.1–12.7`), `22.9–33.4 μas` residual SD, `a0/a1 = 0.917–1.023`, deprojected `M2 = 1.74–2.26 M_sun` (for trial `M1 = 1.0–1.5 M_sun`).
   * **Tier 2A (`SB1`-Supported Additional Candidates):** `G8` (`5349312674038365440`), `G5` (`5930546436381811840`), `G7` (`6148356601757179008`).
   * **Tier 2B (Provisional LIA-Only Candidates):** `T8` (`4068184952623257856`) and `T4` (`5944524394591680896`) — pending free-period RV confirmation.
   * **Demoted Control:** `G6` (`2207907760480934400`, `a0/a1 = 0.843 ± 0.056`, demoted due to likely photocenter dilution); `G4` (`4104409943708496384`) was excluded prior to cataloging (`<3"` neighbour, 1 multipeak transit, no `SB1` row).
   * *Prior-mention credit:* `G1–G8` and `T8` previously appeared in the 40,748-row raw quality-input sample (`data/quality_sample.csv.gz`) of Kumar (2026, doi:10.5281/zenodo.24969918) and were excluded prior to candidate screening (`log g < 3.8`, missing primary mass); none entered its 48 selected candidates, and no prior individual compact-companion claim was found in our audited December 17, 2026 corpus.
2. **Quantified 78-Transit Epoch-Astrometry Alias Test for `Gaia DR4 5548704572242388224`:**
   * Explicitly builds on Kumar (2026)'s prior flag of this source (`P = 101.42 d`, `nss_masses` `M2 = 3.08 M_sun`) in `screen1_candidates.csv` as a *"short period, probable scan-law artefact."*
   * Demonstrates under both fixed-shape and equal-flexibility free-`(P, e, phi)` fits that a long-period orbit family (`P ~ 2131–3000 d`) is favoured over `101.4 d` by `Δχ² = 25–29` (`17–25` under `0.05–0.10 mas` additive FoV noise), indicating the catalogue mass-gap inference is not secure and the data are consistent with a lower-mass stellar companion on a multi-year orbit (not spectroscopically confirmed).

---

## Release Archive Manifest

* **Manuscript:**
  * `GaiaDR4_Dark_Companions_and_Alias_Test_v2.pdf` — Revised two-column preprint PDF.
  * `GaiaDR4_Dark_Companions_and_Alias_Test_v2.tex` — Complete LaTeX source (`pdfLaTeX`, 0 errors, 0 warnings).
* **Machine-Readable Catalogs:**
  * `Final9_Revised_MasterCatalog_v2.csv` — Unified master catalog (integer-string source IDs, consistent point + MC masses, per-source GAMS ZP shifts, and nominal post-2027 phase markers with propagated period timing errors).
  * `Phase8B_ALL_PureDoubleBlindspot_fM055.csv` — Complete 35-source all-sky missing-`nss_masses` table (including the 8 unvetted clean systems).
  * `Phase9_Gold8_Knockout_Scorecard.csv` — Calibrated 66-month epoch-astrometry verification metrics.
* **Diagnostic Figures:**
  * `Phase9_Gold8_True9p_Orbits_Grid.png`
  * `Phase8_Knockout_T8_4068_1187d_2.1Msun_4068184952623257856.png`
  * `Phase8_Knockout_T4_5944_1593d_2.5Msun_5944524394591680896.png`
  * `Phase6_BH1_Alias_Knockout.png`
* **Reproducibility Pipeline & Raw Inputs:**
  * `GaiaDR4_Forensic_Astrometry_Pipeline.ipynb` — Analysis notebook.
  * `epoch_astro_*.csv` — Calibrated Gaia DR4 DataLink `EPOCH_ASTROMETRY` CSVs for all inspected sources (16 files).

---

## Recommended Zenodo Metadata (v2)

* **Resource type:** `Publication` → `Preprint`
* **Title:** `Candidate Dark Companions in Gaia DR4 Systems Without Catalogued Masses, and a 101-Day Orbit Alias Test`
* **Creators:** `Essai, Yassir` (Affiliation: `Independent Researcher`)
* **Keywords:** `Gaia DR4`, `astrometric binaries`, `spectroscopic binaries`, `neutron stars`, `black holes`, `epoch astrometry`, `aliasing`, `catalogs`
* **Licenses:** `CC-BY-4.0` (manuscript, figures, CSV catalogs) + `MIT License` (code & notebooks)
* **Related works:** `https://github.com/axiom-archivist/gaia-dr4-dark-companions-forensics` (`Is supplemented by`, `Software`)

## License

* **Code & analysis notebooks:** MIT License (see `LICENSE`).
* **Manuscript, figures, and CSV data catalogs:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`).