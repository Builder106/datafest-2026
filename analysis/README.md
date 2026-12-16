# DataFest 2026 analysis

## Run the pipeline

Use R 4.3 or later and the official DataFest 2026 CSV bundle. Place the seven CSVs under `DataFest 2026 - Data Challenge/Data/2026-ASA-DataFest-Data-Files/`. The [configuration](R/00_config.R) lists the expected filenames.

Run these commands from the repository root.

```bash
Rscript -e 'p <- path.expand("~/R/datafest_libs"); dir.create(p, recursive = TRUE, showWarnings = FALSE); install.packages(c("data.table","duckdb","DBI","dplyr","tidyr","stringr","lubridate","ggplot2","scales","rpart"), lib=p)'
Rscript analysis/R/run_all.R
Rscript analysis/tests/smoke_test_outputs.R
```

[`run_all.R`](R/run_all.R) loads the CSVs into `~/.datafest_cache/datafest.duckdb`, then runs the exploratory analysis, patient journeys, cleaning and imputation, dimensionality reduction, outcome analysis, model evaluation, figures, and Flourish export. Add `--skip-etl` to reuse the existing database. See the [pipeline architecture](../docs/PIPELINE_ARCHITECTURE.md) for more detail.

## Outputs

| Output | Directory under `analysis/output/` |
| --- | --- |
| Analysis tables and model summaries | `tables/` |
| Analysis figures | `figures/` |
| Annual and quarterly chart CSVs | `flourish/annual/` and `flourish/quarterly/` |
| Submission sources | `deliverables/` |

The Flourish exporter uses the [shared SQL](sql/). Once the patient table exists, [the shell exporter](sh/flourish_export_duckdb_cli.sh) can run those queries using the DuckDB CLI. Set `DATAFEST_FLOURISH_CLI_ONLY=1` when running [`06_flourish_export.R`](R/06_flourish_export.R) separately to delegate to the CLI. Run `Rscript analysis/R/07_slide4_line_export.R` separately to turn the annual and quarterly CSVs into the slide charts.

## Predictive model evaluation

[`04b_model_evaluation.R`](R/04b_model_evaluation.R) compares a training-prevalence baseline, bagged trees, and a random-subspace tree ensemble. It runs five stratified patient folds separately for any emergency department visit and any inpatient admission. Predictors are age, reported transportation status, and sex indicators. Each fold fills missing numeric values using medians from the training patients, with zero for a feature missing in the entire training fold.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/model-evaluation-dark.png">
  <img src="../assets/diagrams/model-evaluation.png" alt="Each fold has separate training and held-out patients. Missing values in both groups are filled using training medians. Models are fitted on training patients and scored on held-out patients." width="850">
</picture>

[Edit the diagram](../assets/diagrams/model-evaluation.html).

The exported `model_<outcome>_*.csv` files contain settings, fold scores, aggregate scores, and permutation importance. Scores include AUC, log loss, and Brier score. Importance measures the change in held-out log loss after shuffling a feature. Patient-level predictions are kept out of the exports. See [the evaluation helper](R/functions.R) for tree settings and metric formulas.

This evaluation describes how well the models distinguish patients with and without acute-care use within the observed window. Transportation status uses survey answers from that same window. A prospective evaluation would need a dated baseline and outcomes measured afterward.

## Checks

`Rscript analysis/tests/run_coverage.R` measures coverage of the deterministic helpers in `R/functions.R`. The output smoke test runs after the data-backed pipeline and checks for expected files.

## Submission PDFs

The [write-up](../Team13_Writeup.pdf) and [presentation](../Team13_Presentation.pdf) are available at the repository root. The [deliverable sources](output/deliverables/) include Markdown templates and the submitted write-up's LaTeX source.
