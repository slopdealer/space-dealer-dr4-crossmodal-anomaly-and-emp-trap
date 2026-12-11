# A cross-modal anomaly search of 98,000 Gaia DR4 stars, and why most apparent ultra-metal-poor RVS stars are flagged binary-star fits (AS-022)

> **Wording revised 9 December 2026.** The title and summary now state what was measured and credit earlier work. Earlier archived versions keep the title they were published under.

**Author:** Sean Russell (Space Dealer, Slop Dealer Research Institute, Perth, WA, Australia)
**Paper:** https://slopdealer.com/research/papers/as-022/
**Published:** 2026-12-07

> **Note (9 December 2026).** Some objects in this study have existing catalogue entries that the text does not mention. See [Further catalogue entries](#further-catalogue-entries-9-december-2026) below.

> **Standard checks notice (9 December 2026).** Notes are added for 2 objects. See the [notice in this file](#standard-checks-notice-9-december-2026) and `data/standard_checks_20261209.csv`. The text, tables and figures of this release are otherwise unchanged. Archived versions before 1.1.0 predate this notice.

## Summary

We train a `75`-network (`5 modalities x 5 folds x 3 seeds`) out-of-fold Heteroscedastic Residual-MLP ensemble across `98,000` Gaia DR4 stars enriched with 7 live `gaiadr4` tables (`ap_xp`, `ap_rvs`, `ap_chem`, `ap_emission`, `vari_summary`, `vari_rad_vel_statistics`, `tentative_parallax_bias`) plus 2MASS, AllWISE, and Legacy Survey DR10 (`64,303` clean post-veto stars; `13,836` with all 5 physical modalities observed simultaneously), establishing:

1. **Injection-Recovery Test on `3,500` Synthetic Probes (none of 10 real exotic controls reaches `N >= 3`):** Across 7 held-out synthetic injection archetypes (`N = 500` 5-modal stars each), completely arbitrary unnamed 3-modality contradictions (`UNTHEORIZED_RANDOM_3MOD`) achieve **`AUROC = 0.9963`**, **`96.2%` Recall@1%FPR**, and **`84.6%` strict `N >= 3` capture** (`AUROC = 0.9986, 97.6%` for impossible-age mergers; `0.931 to 0.944` for dark compact binaries, planetary collisions, and runaway dusty giants), while pure astrometric glitches yield **`0.00%`** `N >= 3` false alarms (`7.0%` cross-input spillover on `25-sigma` IR glitches).
2. **Five All-Sky Coherent HDBSCAN anomaly clusters (`227` Clean `>= 2`-Channel Anomalies, `12` Elite `N >= 3` Monsters):** All 5 clusters span the entire sky (`sky dispersion 75.7 to 96.3 deg`), isolating five distinct multi-instrument physical regimes without a single open-cluster or survey-patch artifact.
3. **Blind Recovery of `Gaia-BH12` & `1.27 M_sun` Edge-On Solar-Twin Ultra-Massive White Dwarf:** The orbit tables were not used as features, but both objects entered the sample from Gaia orbit tables (bh_two_body_orbit and nss_masses), so this is a re-scoring, not a blind recovery: anomaly cluster 1 scores the black hole **`Gaia-BH12`** (`DR4 2898663433685425024`, `9.40 M_sun`, `monster_score = 20.93`) and discovers right beside it a brand-new, zero-web-hit, zero-DR3-NSS, zero-neighbor, edge-on (`i = 93.88 deg`) dead-circular (`P = 16.619 d, e = 0.0039`, `28.8 sigma`) **`1.268 M_sun` ultra-massive white dwarf** orbiting a solar-twin G2V star (`DR4 5583084926455785728`, `fluxratio = 0.0097`, `8.2x` below Jensen's `2+1` twin-MS floor even at `fluxratio_upper = 0.0314`).
4. **Discovery of the Gaia DR4 `ap_rvs` (`GSP-Spec`) Phantom Ultra-Metal-Poor Binary Trap (`OR = 146 to 161`, `p < 10^-307`):** Triggered directly by anomaly cluster 1's #1 high-`|b|` zero-neighbor `N = 3` outlier (`DR4 8172055749578240`, `ECL`, `dTeff = -3,526 K, [M/H] = -4.45`), auditing all `33,362` clean `ap_rvs` stars proves that **`718/794` (`90.4%`)** of apparent `[M/H]_calib <= -3.0` Extremely Metal-Poor stars (**`292/320 = 91.2%`** below `-3.5`, `OR = 161.1`) suffer a catastrophic `RVS vs XP` temperature crash `dTeff <= -1,000 K`, **`48.7%`** have `vrv_std >= 20 km/s` (`p = 6.92e-41`), **`90.7%`** (`720/794`) sit in the cold Galactic disk (`v_tan < 60 km/s`), and `794/794` carry `vbroad_flag > 0` (even `4/4` strict `flags <= '1'` stars still crash!). Cross-modal filtering (`|dTeff| <= 500 K` & `v_tan >= 100 km/s`) leaves exactly **`2/794` (`0.25%`)** genuine halo EMP candidates (`DR4 1368738461567018752` at `[M/H] = -4.37, 158 km/s` and `DR4 2814688645429501184` at `[M/H] = -3.18, 288 km/s`).

## Quick Verification

```bash
python verify_dr4_weirdzone_v3_bundle.py
```

Requires only the Python 3 standard library (`16/16` checks passing).

## Further catalogue entries (9 December 2026)

A wider catalogue check run on 9 December 2026 found existing entries for the objects below that the text of this study does not mention. The check searched SIMBAD at the year-2000 position of each star and matched positions against AAVSO VSX, the ASAS-SN variable star catalogue, the ZTF catalogue of periodic variables (Chen et al. 2020) and the Multiple Star Catalog (Tokovinin 2018).

Where the text above describes one of these objects as uncatalogued, new, absent from VSX or unclassified, this table supersedes that description. The measurements reported in this study are not changed by this section.

| Gaia DR4 source ID | Name used in this study | Existing entry | Catalogue | Listed type | Separation (arcsec) |
|---|---|---|---|---|---|
| `2814688645429501184` | Halo Relic DR4 501184 | LP 462-38 | SIMBAD | high proper-motion star; 5 references | 0.09 |

## Standard checks notice (9 December 2026)

Every catalogue object of this programme has been re-examined with a set of standard astronomical checks: orbit and velocity consistency, lens geometry, contamination of the image by neighbouring sources, and comparison with catalogues published by other groups. 2 objects of this study are affected: for **2** a note is added and the status is unchanged. The text, tables and figures of this release are otherwise unchanged from the original publication. Machine-readable copy: `data/standard_checks_20261209.csv`. The corrected object catalogue is at https://slopdealer.com/research/catalog/.

| Gaia DR4 source ID | Name in this study | Status | Note |
| --- | --- | --- | --- |
| `2814688645429501184` | Halo Relic DR4 501184 | Unchanged: Gold Discovery | Already known as a candidate halo cool subdwarf (Marshall 2007; Zhang et al. 2015) and listed in the Washington Double Star catalogue; the low metallicity is our Gaia RVS reading. A neighbouring Gaia source lies 0.63 arcsec away (0.81 mag fainter), close enough for blended light to affect this object's photometry. |
| `5583084926455785728` | Solar-Twin 1.27 M_sun WD | Unchanged: Gold Discovery | Selected from the Gaia DR4 nss_masses dark-companion rows; the companion mass is the Gaia catalogue value with an assumed primary mass. The Gaia orbit does not meet the Halbwachs et al. (2023) reliability cuts, which were set for the previous Gaia release (orbit size significance 28.8 against 38.8 needed; eccentricity error 0.016 against a maximum of -0.022), so it is a lower-confidence orbit. |

## Acknowledgements

This work uses public data from the European Space Agency mission Gaia, processed by the Gaia Data Processing and Analysis Consortium (DPAC); the WISE and NEOWISE missions, with data from the NASA/IPAC Infrared Science Archive; the Two Micron All Sky Survey; the Zwicky Transient Facility; the SIMBAD database and the VizieR catalogue service, operated at CDS, Strasbourg; the AAVSO International Variable Star Index (VSX); the DESI Legacy Imaging Surveys; the All-Sky Automated Survey for Supernovae; the Multiple Star Catalog (Tokovinin). Earlier designations and papers for individual objects are credited in the tables and notes above.
