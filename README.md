# FC Porto Squad Data Integration

A visual ETL pipeline built in KNIME that cleans, normalises and re-shapes FC Porto player data from raw CSV exports into multiple output formats, plus two exploratory charts.

## Pipeline

- **Input** — `players.csv` and `player_valuations.csv` (player attributes and market valuations)
- **Cleaning** — missing-value filtering, row filtering and column resorting to isolate the FC Porto squad
- **Transform** — normalisation, grouping/ranking, and joins between player attributes and valuations
- **Output** — the same cleaned dataset written out as CSV, JSON, XML and XLSX, plus two charts:
  - `PieChartEstatura.svg` — squad height distribution
  - `PieChartPlayersValues.svg` — squad market-value distribution

Built as a KNIME workflow (`dataint/workflow.knime`), so the full node graph — filters, joiners, group-by, rankers and format writers — is visual and re-runnable inside KNIME Analytics Platform rather than hand-written code.

## Tech stack

KNIME Analytics Platform

## Running

Open `ProjetoISI/dataint` as a workflow in KNIME Analytics Platform and execute it; outputs are written to `ProjetoISI/data/output`. (Per-node execution caches are excluded from version control and are regenerated automatically when the workflow runs.)

## Author

Guilherme Azeredo — [GitHub](https://github.com/azeredo-99) · [LinkedIn](https://www.linkedin.com/in/guilherme-azeredo-a11bb0254/)
