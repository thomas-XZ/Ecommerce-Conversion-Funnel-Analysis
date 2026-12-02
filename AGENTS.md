# Repository Guidelines

## Project Structure

`README.md` defines the funnel, metric denominators, and acceptance checks. The project is in the planning stage, with these paths reserved for implementation:

- `sql/01_event_quality.sql` for event coverage and data quality, `sql/02_session_funnel.sql` for session-level modeling, and `sql/03_segment_funnel.sql` for overall and segmented summaries.
- `analysis/funnel.ipynb` for charts based on exported summaries and `analysis/ab_test.md` for the experiment proposal.
- `outputs/` for aggregate CSVs and generated charts.

## Running the Analysis

Once the scripts are implemented, run them in numeric order in the BigQuery console using GoogleSQL. Validate queries before execution and use `_TABLE_SUFFIX` to limit scans to `20201101` through `20210131` for the baseline analysis. Export the summaries as CSVs and run all cells in `analysis/funnel.ipynb` (open it with `jupyter notebook analysis/funnel.ipynb` from the repository root). Record the query date, analysis window, session counts, and stage conversion rates.

## Style and Naming

Use uppercase SQL keywords, descriptive `snake_case` aliases and CTE names, and the `NN_description.sql` pattern for SQL files. Use four spaces for Python indentation and `snake_case` for Python functions and variables. Name metrics so their stage and unit are clear, as in `purchase_sessions`. Keep table names, date bounds, and CSV inputs easy to find.

## Validation

Run synthetic session cases in BigQuery for repeated events, skipped stages, out-of-order events, ambiguous timestamp ties, and sessions spanning midnight. Verify one row per session and nonincreasing counts from `view_item` through `purchase`. Reconcile device and acquisition-source totals against the overall counts separately, including unknown values. Check that zero denominators produce `NULL` rates and that the saved CSVs reproduce the notebook charts.

## Commits and Pull Requests

Use short, imperative commit subjects such as `Add session funnel quality checks`. In pull requests, describe what changed and how you verified it. Link the issue when one exists, include the query window and affected metrics for SQL changes, and attach updated charts when visuals change.
