# Hydroponic-Deficiency-AI

Mannkumar Hiteshbhai Chauhan — Weeks 01–03 mentor-review revision and additional source verification.

## Run in Google Colab

1. Extract this project folder (or clone the existing GitHub repository) into Colab or Google Drive. Keep the weekly folder names and contents unchanged.
2. In Colab, set the working directory to the project root (the directory containing `Week 1`, `Week 2` and this README). If needed, install the following packages: `pip install pandas openpyxl numpy pillow scipy matplotlib`.
3. Open `Week 1/Week_01_Data_Audit.ipynb` and run all cells, then open `Week 2/Week_02Image_Preprocessing.ipynb` and run all cells. The notebooks read the included weekly inputs and regenerate their respective `Outputs/` folders. No full monthly archives are needed.

## Week 01 — source audit and linkage

### Scope and sources

- [HydroGrowNet of Batavia, version 5](https://data.mendeley.com/datasets/g6cm3v3wdp/5), Shalash, Hassan, Métwalli and Elhefny (2025), DOI: 10.17632/g6cm3v3wdp.5; CC BY 4.0. The included `Data Composition.pdf` describes the study's nearest-timestamp matching approach (DOI: 10.2139/ssrn.5079228; journal article DOI: 10.1016/j.engappai.2025.111214). No image-to-plant/replicate crosswalk or measured clock-error bound is present in the supplied files.
- [Lettuce NPK Dataset](https://www.kaggle.com/datasets/baronn/lettuce-npk-dataset), published by baronn. The 208 source file entries carry treatment folder labels: FN, -N, -P and -K. Five byte-identical duplicates are recorded, leaving 203 unique source hashes.
- [Pepper Nutrient Deficiency Dataset, version 1](https://data.mendeley.com/datasets/dh5cpvn48j/1), Çetindağ and colleagues (2025), DOI: 10.17632/dh5cpvn48j.1; CC BY 4.0. Source Pascal VOC XML records were inspected to select 70 additional photos, ten per treatment/control class. Five prior nitrogen photos are also retained. Every supplied XML matches the corresponding XML in the publisher's Labels archive byte for byte.

Treatment labels come from source folders or annotations, not inferred from RGB appearance. Separate labeled lettuce and pepper images do not have linked Batavia water-quality readings.

### Results

- **10,671 Batavia image segments on six dates**, 18, 20, 21, 22, 23 and 30 April 2024. The earlier 18 April inventory contains filename timestamps; the five new inventories also record source path and SHA-256. The repository retains compact inventories and the original 24 Batavia preprocessing samples rather than all raw images.
- **208 Lettuce NPK entries** (12 fully nourished, 58 nitrogen, 66 phosphorus, 72 potassium) and **75 annotated pepper photos** (15 nitrogen; 10 each phosphorus, potassium, magnesium, iron, zinc and healthy). The combined image inventory contains 10,954 rows, including 283 source-labeled entries.
- **323 actual portable water-quality records** contain all four populated fields (pH, EC, TDS, water temperature). Source workbook formulas establish that all 323 TDS cells equal EC/2; they are not independent measurements. Numeric values are retained as written; no unit conversion or imputation. There are 167 records from 16–30 April with explicitly usable dates; 156 out-of-scope/ambiguous records remain in the sensor inventory and date audit but are excluded from timestamp matching. The date-audit file preserves raw cells and potential day/month swaps without treating the swaps as confirmed.
- **72 registered plant IDs**, from the Experiment 2 harvest worksheet: 2 treatments (T1/T2), each with 3 replicates and 12 plants per replicate. Plant IDs are namespaced to experiment, treatment and replicate; image filenames encode camera and segment, not plant identity.
- 1/3/5/10-minute sensitivity: 31/102/179/385 candidate image segments. At five minutes, 179 images with a unique nearest nominal experiment slot yield 1,074 replicate-level candidates, six per image. Median absolute gap = 164 seconds. Five minutes is a provisional screening compromise (more coverage than three minutes, less temporal ambiguity than ten). The sampling slots are nominal 10:00/14:00; source documentation does not establish that five minutes is a validated synchronization tolerance.
- **179 experiment-level timestamp associations; zero verified plant-level image–sensor matches.** Each candidate slot lists its replicate records and group mean measurements only; group means are not plant readings. Actual replicated measurements are retained separately in the candidate CSV. Do not use these associations as verified labeled multimodal training pairs.

### Output files

`Week 1/Outputs/` contains image inventory, sensor inventory, plant registry, replicate summary, date audit, daily coverage, deficiency class distribution, duplicate-image audit, threshold sensitivity, candidate-level readings, experiment-level associations, and the per-image matching audit. Unlinked rows have blank verified sensor IDs and measurement values. Source Excel fields use scheduled clock values; exact observation time was not supplied.

For further image dates, add small per-date archives named `YYYY-MM-DD.zip` to `Week 1/Dataset/` or existing inventories named `image_inventory_YYYY-MM-DD.csv` with `image_name,capture_timestamp,camera,segment_index`. Do not include the large raw ZIPs in GitHub. The inventory pipeline creates per-date CSV files from such archives. The supplied new CSVs retain hashes from the original archive.

Real plant-level verification requires a source-backed `Week 1/Dataset/verified_image_links.csv` with columns:
```
image_id,plant_id,batch_id,replicate_id,link_evidence,clock_evidence,deficiency,label_source,clock_uncertainty_seconds
```
Use plant IDs from the exported registry, authoritative camera-to-plant and treatment evidence, actual clock alignment evidence, and a documented nonnegative upper bound on combined timestamp error. The mapping is not included because the supplied sources do not establish it. The notebook validates registry membership and requires a unique nearest complete reading with gap plus clock uncertainty at most 300 seconds. Review the evidence manually before interpreting matched rows as verified.

## Week 02 — preprocessing review

The three included input archives contain the 24 Batavia segments, 208 source-labeled lettuce file entries (losslessly encoded PNGs resized without changing aspect ratio to a 448-pixel maximum dimension, with original and packaged hashes), and 75 original pepper photographs and XML annotations. Full high-resolution Lettuce NPK and monthly Batavia archives are not required. Five exact-byte duplicates are excluded from preprocessing. The pepper manifest records original photo and XML SHA-256, dimensions, treatment labels, and bounding box counts. `pepper_annotation_audit.csv` summarizes the complete uploaded XML corpus; only selected photo/XML pairs are packaged.

The pipeline tests lightness-only gamma 0.9 against CLAHE (8×8 tiles and clip limit 2.0), aspect-preserving 224/320-pixel resizing, horizontal flipping and +8° rotation on an expanded canvas. The exact settings are in `preprocessing_config.json`. Using the final saved JPEGs, geometric metrics are computed after inverse alignment; the rotation check includes final resize and JPEG encoding. Input comparisons are made at a controlled common resolution. Source photo weighting prevents multiple pepper boxes from inflating photo counts.

The audit covers 302 distinct source images (278 labeled) and 461 regions, with 3,227 metric rows and 1,383 saved variants. Labeled-source medians support gamma over CLAHE: chroma shifts 0.241 vs 0.854, edge correlations 0.999 vs 0.939. For 320 vs 224 pixels, edge correlations are 0.982 vs 0.923. The aligned final flip and rotation edge correlations are 1.000 and 0.986; rotation candidate-discoloration IoU is 0.891. Representative grids retain lettuce yellow-green patterns, dark pigmentation and brown margins, and pepper leaf veins and broad coloration. Some pepper ROIs include background, which may influence color proxies.

The source images do not contain pixel-level nutrient symptom masks. Global and candidate discoloration region metrics quantify texture, chroma and hue pattern preservation; these proxies and visual comparisons are not expert validation of every symptom. The class-wise and source-image weighted summaries make exceptions visible. 

`Week 2/Outputs/` contains the sample manifest, sample summary, per-region metrics, class and labeled preservation summaries, comparison grids, and `prepared_images.zip` (prepared, flip and rotate variants). The notebook defines `annotated_pepper_leaf()`, checks source labels and checksums, scales original VOC boxes to actual photo dimensions, and validates all output variants.

## Additional source verification (Weeks 01–03)

- The final published Batavia article ([DOI](https://doi.org/10.1016/j.engappai.2025.111214), sections 2.1.2–2.4 and 4.1) documents the shared hourly ambient system, nearest-time/date merging, and high/low pH, EC and temperature classes. It does not establish individual plant mapping or nutrient deficiency diagnoses for the Batavia segments.
- The original Experiment 1 workbook documents Celsius and ppm for the same hourly measurement stream. Week 3 distinguishes these cross-experiment documented units from direct Experiment 2 verification. Do not transfer the units to portable readings.
- The additional Week 2 quality gate passes 1,017 saved variants and holds 366, including all unlabeled variants, under analyst-defined appearance criteria. The source images and generated archive are unchanged. See `Week 2/Outputs/augmentation_quality_audit.csv`. Expert biological symptom verification is not claimed.
- The Week 3 notebook cleans sensor readings and tests possible afternoon column reversal and date ambiguities, without silently correcting them. 1,680 shared ambient timestamp candidates are separate from verified individual plant/water-quality matches (zero).
- The separate IoT4Lettuce experiment has 129 unique same-plant/date canopy and irrigation associations, not verified five-minute water-quality matches. No records are pooled across experiments.

Run `Week 3/Week_03_Sensor_Cleaning.ipynb` after Week 1 to regenerate the Week 3 outputs. See [Week 3 instructions](Week%203/README.md) for required inputs and limitations.

## GitHub submission

Replace the previous weekly files in your existing repository, retain the `.git` directory, and use a review branch. Commit and push the changes, then create a pull request to the original branch. The large original monthly and full lettuce archives are excluded; included dataset and output archives remain below GitHub's 100 MB per-file limit. Do not commit the whole delivery ZIP; extract its content into the repository.
