# Week 03 — Sensor cleaning and verified alignment

## Installation
Extract the corrections ZIP into the root of your existing **Hydroponic-Deficiency-AI** repository. Merge folders and replace matching files; retain the previous Week 1 and Week 2 datasets, original inventories, outputs, and Git history. Do not create a new repository or commit the delivery ZIP. No large raw image archive or regenerated image archive is included in this patch.

The small original Experiment 1 workbook is added under `Week 1/Dataset/` as source evidence. Four unchanged, minimal IoT4Lettuce source files are stored once in `Week 1/Dataset/IoT4Lettuce/`. If already present, replace/retain the identical files in their existing location. Do not add a second copy.

Run Week 1, then Week 3 from the repository root or their respective weekly folders with NumPy, pandas and openpyxl installed. Week 2 uses the existing image archives and requires its original dependencies. All four Week 1 cells and all eight Week 3 cells were re-executed for this patch. The Week 2 additional gate was executed against the earlier executed pipeline outputs; the five original cells and image archive are not regenerated for this patch.

## Source evidence
- [HydroGrowNet of Batavia v5](https://data.mendeley.com/datasets/g6cm3v3wdp/5) and [published article](https://doi.org/10.1016/j.engappai.2025.111214), sections 2.1.2–2.4 and 4.1.
- Experiment 1 workbook: hourly ReNile sensor sheet J2 Air temp. C and K2 CO2 PPM. These support cross-experiment documented units; they are not direct EXP2 or portable unit confirmation.
- [IoT4Lettuce v2](https://doi.org/10.5281/zenodo.25757685), CC BY 4.0. Original selected files from `15_STICS_modelling.zip` have hashes in the configuration. No full 39.1 GB download needed.

## Results and limitations
- 323 actual portable water-quality groups, with all TDS values calculated by the original workbook from EC/2; 718 hourly and 45 portable ambient records.
- 1,436 hourly air temperature and CO2 values standardized under cross-experiment documentation; excluded from direct-confirmation eligibility.
- Reversed afternoon columns fit the hourly data much better on nine auditable dates, but the provider has not confirmed the column order. Proposed date/column corrections are exported separately in `portable_column_date_review.csv`; raw values and dates remain unchanged.
- 1,680 shared facility-level ambient timestamp candidates across six dates, stored in `ambient_timestamp_candidates.csv`. These do not establish plant/reservoir linkage.
- Strict plant/time alignment still contains zero verified rows; the prior alignment, linkage audit and sensor-gap CSVs are unchanged.
- Separate IoT4Lettuce: three static lab solution observations, 630 actual irrigation entries, 381 canopy-cover records across 45 plants, 129 unique same-plant/date canopy/irrigation links. Not exact timestamp water-quality matches. Explicit supplementary EC/TDS units apply only to that experiment.
- The Week 03 Word report gives the complete requirement-by-requirement review for Weeks 01–03. Independent symptom confirmation, direct portable sensor units, authoritative plant linkage and clock uncertainty still require evidence.

## Submission
Review the changes in GitHub Desktop, commit and push to your existing review branch, then update/create the required pull request. Keep the same repository URL. Do not claim unverified matches, unit assumptions, or appearance checks are source- or expert-confirmed.
