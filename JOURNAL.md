# JOURNAL: When a Ride Is the Missing Treatment (DataFest 2026, Team 13)

> random notes on decisions, pivots, bugs, and whatever else is worth remembering later.
> newest stuff at the top.

## 2026-11-06: added cross-validated ensemble evaluation with permutation importance #decision #milestone

wrote `04b_model_evaluation.R` for retrospective any-ED and any-inpatient prediction using 5 stratified patient folds, comparing a prevalence baseline against bagged and random-subspace shallow `rpart` trees (50 trees, depth 3).

it reads raw `patient_analytic` and fits imputation inside training folds rather than reusing the globally cleaned table, restricting predictors to age, transportation status, and sex so utilization features can't leak the outcome. still retrospective since screening and outcomes share the same window, not prospective clinical validation.

## 2026-11-06: added statistical correlations, PCA, and pure-R UMAP #decision #milestone

added `03c_eda_dimred.R` plus EDA helpers in `analysis/R/functions.R` for Pearson/Spearman correlation matrices, t-test p-values, PCA loadings/projections, and a pure-R UMAP implementation (fuzzy simplicial sets + Cauchy-kernel gradient descent so we avoid C++ compile deps).

## 2026-11-06: built missing-data imputation and outlier capping pipeline #decision #milestone

added `03b_clean_impute.R` and cleaning helpers in `analysis/R/functions.R`. caps outliers with Tukey IQR fences and MAD Hampel filters (Winsorizing instead of dropping rows so cohort size stays intact) and imputes medians/modes while keeping binary missingness flags so unmeasured SDOH signals don't disappear.

## 2026-10-17: stripped template tells and fixed the "3x" ED claim #decision

audit caught the site saying patients "visit the ED 3x as often" when the visit rate ratio is actually 4.0x (1.94 vs 0.48), 3.17 is the adjusted *odds ratio* for any ED visit :/ fixed the page, meta description, and social card to say "about four times as many" and kept 3.17 clearly labeled as an odds ratio.

also cut an unsupported claim about consistency across cohort definitions and outcome variants, and didn't put the E-value (5.72) on the page since `08_sensitivity_analysis.R` uses the rare-outcome formula `OR + sqrt(OR(OR-1))`, which overstates things when 43-68% of patients have an ED visit. swapped the stock template chrome and Tailwind colors for Newsreader, Public Sans, warm neutrals, and a plain outcomes table.

## 2026-10-17: added animated SVG evidence to the site #decision

added four inline SVGs backed by `Team13_Writeup.pdf`: forest plot of adjusted ORs (ED 3.17, inpatient 3.49), cohort dumbbell chart, screening funnel (947,685 -> 61,052 -> 2,986), and the barrier loop.

used `IntersectionObserver` to play animations once instead of CSS `view()` timelines since Firefox still lacks scroll-driven animations and scroll-scrubbed charts stall if someone stops scrolling halfway. kept labels in HTML with only marks in SVG so phone screens don't shrink text inside `viewBox`.

## 2026-08-07: added IPW sensitivity analysis and interactive cohort matrix #milestone #docs

added `analysis/R/08_sensitivity_analysis.R` for IPW and E-value sensitivity checks, plus an interactive chronic cohort matrix on `docs/index.html` and DuckDB schema notes in `docs/PIPELINE_ARCHITECTURE.md`.

## 2026-06-13: fixed hardcoded R paths after moving the repo #incident

test audit caught all 14 R scripts hardcoding `ROOT <- ".../My Drive/.../DataFest"` with absolute `source()` calls, which blew up the moment the repo moved :/ replaced them with a self-locating `ROOT` block (checking `DATAFEST_ROOT`, `--file=`/`ofile`, or `getwd()`).

two annoying macOS gotchas: `normalizePath(mustWork=FALSE)` won't collapse `../..` for nonexistent paths, and `commandArgs()` encodes spaces in `--file=` as `~+~`, so the detector decodes `~+~` back to spaces first. kept the output smoke test local-only since `analysis/output/` is gitignored and fails on fresh CI checkouts.

## 2026-05-20: switched the judges' writeup to first-person singular #decision

changed the PDF writeup from "we" to "I" because the submission ended up solo, while leaving "Team 13 from Wesleyan University" in the slide deck and talk script so they match how it was actually presented.

## 2026-05-18: split the site's audience from the README #decision

first draft of `docs/index.html` was basically a mirror of the README (mermaid diagram, reproduce steps, tech stack), which gave it no point. stripped the developer clutter for portfolio viewers, added the stat grid and CSS bar chart (0.48 vs 1.94 ED/PY), and re-cut the OG image to 1200x630 so social platforms stop letterboxing the 1200x420 README banner.

## 2026-04-19: logistic model is the load-bearing result (OR survives age) #milestone

crude gap (1.94 vs 0.48 ED visits/person-year, 4x) is easy to dismiss as confounding, so the real weight sits on `any_ed ~ transport + age + sex` in `04_analyses.R` across n=58,639 screened patients: adjusted OR 3.17 (95% CI 2.93-3.43) for any ED use and 3.49 for inpatient.

best counter to age confounding: barrier patients are actually *younger* (median 51 vs 61), so it isn't just older sicker patients. used `age_proxy = 2026 - BirthYearBin` since the bundle only gives birth-year bins.

## 2026-04-19: picked four chronic ICD-10 cohorts to rule out "they're just sicker" #decision

to answer skeptics claiming barrier patients simply have worse underlying disease, `03_journey.R` anchors on index encounters for hypertension (`I10`), type-2 diabetes (`E11`), CKD (`N18`), and AFib (`I48`) and checks 180-day ED returns after that visit.

the gap roughly doubles inside every single cohort (diabetes 40% vs 17%, hypertension 33% vs 15%, CKD 37% vs 21%, AFib 34% vs 24%), matching on `diagnosis.GroupCode` (`ICD-10-CM: I10`, etc.). that was the moment the finding felt real :)

## 2026-04-19: 20% unjoined diagnosis keys make the chronic cohort a floor #incident

QA join in `01_etl.R` showed ~20% of encounter rows carry a `PrimaryDiagnosisKey` with no match in the diagnosis lookup (a known data quirk confirmed in sponsor Q&A). chose not to drop or impute them, just flagged the chronic cohort as a lower bound and deduped multi-row diagnosis keys with `ANY_VALUE`.

## 2026-04-19: killed the geographic map and department labels #pivot

loaded TIGER census data hoping to map barriers by block group, then EDA killed it fast: 65% of patients have no parseable FIPS code, so any spatial model would've been fit on a biased third of the sample.

same story for `DepartmentType` (71% `*Unknown`), so the acute-care split relies strictly on boolean flags (`IsEdVisit`, `IsInpatientAdmission`, `IsObservation`) instead.

## 2026-04-19: defined transport exposure as "ever answered Yes" #decision

collapsed the two Transportation Needs screening questions per patient in `03_journey.R`: barrier = ever Yes (n=2,986), no_barrier = ever No and never Yes (n=55,653), plus declined/unable as its own bucket (n=1,438).

"ever Yes" is intentionally sensitive since we care about flagging an at-risk cohort rather than point prevalence. only ~6% of the 947,685 patients are screened at all (non-randomly), so absolute prevalences don't generalize system-wide.

## 2026-04-19: DuckDB 1.3 index segfaulted, running index-free #incident

building indexes on nullable BIGINT columns segfaulted under DuckDB v1.3 :/ instead of fighting it, `01_etl.R` skips indexes and relies on DuckDB hash joins, which tear through the ~7.6M-row encounter table fast enough anyway. left a loud comment in the code so future-me doesn't re-add indexes and bring back the crash.

## 2026-04-19: built a base-graphics figure parachute when ggplot2 crashed #incident

`05_figures.R` crashed via `rlang` in the competition R enviroment right before the Sunday noon deadline, so i wrote `05_figures_base.R` using only `data.table` and base graphics (no `dplyr`, no `ggplot2`) plus `DATAFEST_USE_DUCKDB` and `DATAFEST_FLOURISH_CLI_ONLY` flags as escape hatches.

## 2026-04-19: repo started private with raw EHR bundle gitignored #decision

DataFest rules forbid public repos with competition data, code, or decks before May 2, so commit one gitignored the entire CSV bundle, DuckDB artifacts, organizer PDFs, and generated outputs. the repo only tracks pipeline code and dictionaries; anyone reproducing has to drop the CSV bundle in locally.
