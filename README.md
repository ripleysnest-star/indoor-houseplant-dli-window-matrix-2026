# 2026-2027 Indoor Houseplant Daily Light Integral (DLI), PPFD & Window-Aspect Matrix (90 Species)

**Publisher:** Ripleys Nest (Lake District, UK), [https://ripleysnest.com/pages/indoor-houseplant-dli-and-window-light-guide](https://ripleysnest.com/pages/indoor-houseplant-dli-and-window-light-guide)  
**License:** CC BY 4.0 ([https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/))  
**Published:** 2026-12-14 · **Version:** 1.0.0 · **Rows:** 90 verified indoor houseplants

## Overview
This open dataset cross-walks **90 indoor houseplants** (including trailing, upright sculptural, rosette, and gothic-foliage species suited to cachepots and head planters) against **Purdue University Extension HO-238-W** Daily Light Integral (`DLI`, `mol·m⁻²·d⁻¹`) bands, **Virginia Cooperative Extension SPES-720** daylight foot-candle/lux-to-PAR conversion constants, UK (`53°N`) and US (`40°N`) window-aspect distance guidelines, **Kew POWO** taxonomy links, and **ASPCA** cat/dog pet-safety classifications.

## Summary Counts
- **Total species:** 90 (`47` ASPCA non-toxic to cats and dogs)
- **Low DLI (`3-6 mol·m⁻²·d⁻¹`):** 18 species
- **Medium DLI (`6-12 mol·m⁻²·d⁻¹`):** 16 species
- **High DLI (`12-18 mol·m⁻²·d⁻¹`):** 25 species
- **Very High / Direct Sun (`18+ mol·m⁻²·d⁻¹`):** 31 species

## Formulas Used (Purdue HO-238-W & Virginia Tech SPES-720)
- Sunlight `PPFD (µmol·m⁻²·s⁻¹) = Foot-candles × 0.20` (equivalent to `Lux × 0.0185`)
- `DLI (mol·m⁻²·d⁻¹) = PPFD × Photoperiod (hours) × 0.0036`

## Files Included
- `indoor-houseplant-dli-window-matrix-2026.csv`, Machine-readable UTF-8 CSV (90 rows, 29 columns)
- `indoor-houseplant-dli-window-matrix-2026.json`, Structured JSON with conversion constants and source metadata
- `datapackage.json`, Frictionless Data v2 descriptor
- `Indoor_window_orientation_DLI_PPFD_decay_curve.svg`, CC BY 4.0 vector reference diagram (Wikimedia Commons ready)
- `Ripleys-Nest-Indoor-Houseplant-DLI-Window-Reference-2026.pdf`, 2-page print-ready reference sheet
- `CITATION.cff` & `LICENSE` (CC BY 4.0)

## How to Cite
Ripleys Nest (2026). *2026-2027 Indoor Houseplant Daily Light Integral (DLI), PPFD & Window-Aspect Matrix (90 Species)* (Version 1.0.0) [Data set]. Lake District, UK. https://ripleysnest.com/pages/indoor-houseplant-dli-and-window-light-guide

## Open-Data Archive and Citation

- Canonical guide: https://ripleysnest.com/pages/indoor-houseplant-dli-and-window-light-guide
- Zenodo archive (DOI `10.5281/zenodo.25195233`): https://zenodo.org/records/25195233
- Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (last verified 25 December 2026)

```bibtex
@dataset{ripleysnest_dli_matrix_2026,
  author = {{Ripleys Nest}},
  title = {Indoor Houseplant DLI and Window Light Matrix (90 Species, 47 ASPCA Pet-Safe)},
  year = {2026},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.25195233},
  url = {https://ripleysnest.com/pages/indoor-houseplant-dli-and-window-light-guide}
}
```
