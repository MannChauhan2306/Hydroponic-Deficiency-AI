# 15_STICS_modelling

Model inputs, observation tables, code and result tables of the study
"From parameter calibration to model diagnosis: Using digital phenotyping to evaluate STICS in hydroponic lettuce".

The experiment ran from 22 August to 3 October 2024 in the GREENTRIBE phenotyping greenhouse (INESC TEC, Porto, Portugal), with 45 lettuce plants in pots.

## Codes

A plant is identified as, for example, `75GA1`:

- `50` or `75`: target percentage of the water loss replaced at each irrigation.
- `G` or `R`: cultivar Grand Rapid or Lollo Rossa.
- `A`, `B` or `C`: nutrient solution with 6, 13 or 17 mmol N per litre.
- `1` to `5`: plant within the treatment.

Solution B was used for calibration; A and C were withheld for evaluation.

## Contents

| Folder | Content |
|---|---|
| `01_observations` | Measurements that are not in the other folders of this dataset (see below) |
| `02_stics_inputs` | STICS 10.5.0 input files: workspace `ws_iot4lettuce` (simulation units, one management file per plant, climate, substrate, station, initial conditions, observation files), the two plant files and the general parameter files |
| `03_code` | Python package `stics_lettuce` (data preparation, model check, sensitivity, calibration, evaluation), its configuration files and observation tables, and the pipeline guide `README_pipeline.md` |
| `04_evaluation` | Scripts and tables of the calibration and evaluation reported in the article, and the scripts that compute the numbers and figures of the article |
| `05_supplement_tables` | Tables cited in the Supplementary material of the article |

### 01_observations

| File | Content |
|---|---|
| `irrigation_matrix_renewed.xlsx` | Pot mass before and after each irrigation and the volume applied, per plant (g and mL). This is the version read by the final simulations |
| `predicted_fresh_weight.xlsx` | Shoot fresh mass estimated during the experiment from plant height and diameter (g per plant), used to set the irrigation targets. These estimates were higher than the fresh mass measured at harvest (80 to 100 g against 22 to 45 g per plant) |
| `shoot_fresh_weight.xlsx` | Shoot fresh mass of each plant at harvest (3 October 2024) and the derived dry mass |
| `shoot_nitrogen_treatment.xlsx` | Total nitrogen of the pooled mature-leaf sample of each treatment |
| `nutri_solutions.xlsx` | Laboratory composition of the pooled leaf samples (sheet `Plants`) and of the three nutrient solutions (sheet `NS`) |
| `tauxcouv_results.csv` | Canopy cover of each plant and date, derived from the top-view RGB images in `04_OAK-1` |

### 05_supplement_tables

| File | Content | Rows |
|---|---|---|
| `sensitivity_51_parameters.csv` | Local sensitivity screening of 51 STICS parameters (plus and minus 10% around the initial configuration, B plants), both cultivars: scaled effects on canopy cover and water loss, and elasticities | 102 |
| `pareto_fronts.csv` | Pooled Pareto fronts of the calibration under solution B (three algorithms, three seeds): scaled objectives and parameter vectors | 570 |
| `algorithm_runs_20_seeds.csv` | One row per run of the 20-seed comparison: hypervolume ratio, IGD+, front size, selected vector | 120 |
| `algorithm_tests.csv` | Kruskal-Wallis, Wilcoxon rank-sum with Holm correction and Vargha-Delaney A | 16 |
| `dli_sensors.csv` | Daily light integral of the two radiation sensors on their 17 common days, as supplied and after correction | 17 |

Scaled effect: root mean square of half the difference between the +10% and -10% runs, divided by the scaling constant of the objective (dimensionless).

## Notes

- STICS and JavaSTICS are not included. The simulations used version 10.5.0, available from the STICS project (https://stics.inrae.fr).
- The raw outputs of the individual simulations are not included; the tables in `04_evaluation` were computed from them.
- Paths in the files are relative: `.` is the root of the original repository.
- The scripts in `04_evaluation` are a record of the analysis. They refer to the layout of the original repository (for example `utils\docs\...` and `JavaSTICS-10.5.0-STICS-10.5.0\artifacts\...`) and to simulation outputs that are not included, so they need those paths adjusted before they can be run.
- Climate records, SPAD readings, manual measurements and the RGB images with their segmentation masks are in folders `03_Climate`, `11_SPAD`, `13_Manual_measurements` and `04_OAK-1` of this dataset.
