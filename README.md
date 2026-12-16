# When a Ride Is the Missing Treatment

[![CI](https://github.com/Builder106/datafest-2026/actions/workflows/ci.yml/badge.svg)](https://github.com/Builder106/datafest-2026/actions/workflows/ci.yml)

At Wesleyan's ASA DataFest 2026, Team 13 used de-identified Stormont Vail Health records to study how reported transportation barriers relate to emergency department visits and inpatient admissions.

[Project site](https://datafest-2026.vercel.app/) · [Write-up](Team13_Writeup.pdf) · [Presentation](Team13_Presentation.pdf) · [Run the analysis](analysis/README.md)

## Findings

| Outcome | No barrier reported (55,653 patients) | Barrier reported (2,986 patients) | Age- and sex-adjusted odds ratio |
| --- | --- | --- | --- |
| Emergency department visits per person-year | 0.48 | 1.94 | |
| Inpatient admissions per person-year | 0.22 | 0.70 | |
| Any emergency department visit | 43% | 68% | 3.17 (95% CI 2.93 to 3.43) |
| Any inpatient admission | 35% | 63% | 3.49 (95% CI 3.23 to 3.77) |

The rates count visits or admissions over observed follow-up. The adjusted odds ratios compare whether patients had any visit or admission. Roughly 6% of patients in the release answered the transportation questions. The groups show an association within the screened sample, and the study cannot estimate the effect of offering rides. Missing diagnosis codes limit the chronic-condition comparisons, and missing location codes prevented geographic analysis. See the [write-up](Team13_Writeup.pdf) for the cohort results.

## From records to figures

R loads the source files into DuckDB and builds a patient-level table. The main results figures read the analysis CSVs. The Flourish exports follow their own path from DuckDB.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/pipeline-dark.png">
  <img src="assets/diagrams/pipeline.png" alt="Seven CSVs load into DuckDB. The patient table feeds the outcome analysis and Flourish export. The figures read the result tables written by the outcome analysis." width="848">
</picture>

[Edit the diagram](assets/diagrams/pipeline.html).

The [analysis guide](analysis/README.md) covers the full runner, including cleaning, exploratory analysis, model evaluation, and the separate slide chart export.

## Data and license

The source health records are subject to the DataFest data-use agreement and are excluded from this repository. To reproduce the analysis, use the official CSV bundle and follow the [setup instructions](analysis/README.md#run-the-pipeline). The code uses the [MIT License](LICENSE).

Thanks to Stormont Vail Health for providing the data, Wesleyan's Quantitative Analysis Center for hosting, and the American Statistical Association for organizing DataFest.
