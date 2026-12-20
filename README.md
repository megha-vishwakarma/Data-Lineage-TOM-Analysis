# Data Lineage & TOM Analysis

An end-to-end data governance case study: trace lineage across a (synthetic) retail-bank data estate with **recursive SQL**, score it against a **Target Operating Model (TOM)**, and turn the findings into an interactive HTML dashboard and a short MP4 walkthrough. Built with **Python, SQL, HTML and CSS**.

> Which reports break if a source system fails? Which assets have no owner, no quality checks or unclassified PII? How far is the organisation from its target operating model, and what should be fixed first?

A 41-second walkthrough video is included at `output/lineage_tom_walkthrough.mp4`.

![Impact analysis](output/preview/03_impact.png)


https://github.com/user-attachments/assets/d6320959-e35d-4f80-9fda-42989252aad7



## What it does

- **Lineage mapping**: 50 assets (sources, staging, core, marts, reports) and 72 dependencies in a SQLite metadata warehouse.
- **Impact and root-cause analysis**: recursive CTEs trace any asset downstream (what breaks?) or upstream (where does it come from?).
- **Governance gap detection**: 11 gap types (no owner, no steward, no DQ checks, unclassified PII, SLA breaches, layer-skipping lineage, manual spreadsheet hand-offs, ...) exposed through one SQL view.
- **TOM maturity scoring**: six dimensions scored 1-5 from the metadata itself, compared with target maturity and turned into a phased roadmap.
- **Risk-ranked remediation backlog**: `criticality x gaps x blast radius`, which surfaces hidden single points of failure such as staging tables.
- **Outputs**: a static dashboard (`report/index.html`, no JavaScript) and `output/lineage_tom_walkthrough.mp4`.

## Quick start

```bash
pip install -r requirements.txt      # matplotlib + numpy (ffmpeg must be on your PATH for the video)
python run_all.py                    # data -> SQLite -> SQL analysis -> HTML report -> MP4
python run_all.py --no-video         # skip the video render
```

Then open `report/index.html`. Hover any node in the lineage map to light up everything downstream of it (pure CSS, generated from the SQL reachability results).

## How it works

```mermaid
flowchart LR
    A[generate_data.py<br/>synthetic metadata] --> B[build_db.py<br/>SQLite + views]
    B --> C[analyze.py<br/>runs sql/*.sql]
    C --> D[(analysis.json<br/>+ CSV exports)]
    D --> E[build_report.py<br/>HTML + CSS]
    D --> F[render_video.py<br/>matplotlib + ffmpeg]
```

Key SQL techniques (all in [`sql/`](sql/)): recursive CTEs for upstream/downstream traversal, a transitive-closure view (`v_reach`) for blast-radius counts, and a single `v_gaps` view that turns every governance check into a countable row.

## TOM scoring

`score = 1 + 4 x coverage`, where coverage (0-1) is measured from the metadata and weighted by asset criticality.

| Dimension | Measured as | Weight | Target |
|---|---|---|---|
| Ownership & Governance | assets with both an owner and a steward | 20% | 4.5 |
| Data Quality | assets covered by DQ checks | 20% | 4.0 |
| Metadata & Catalog | catalog registration + documentation | 15% | 4.0 |
| Lineage Integrity | documented edges + edges that follow the layer flow | 20% | 4.5 |
| Privacy & Security | PII assets that are classified | 15% | 4.5 |
| Automation & Freshness | automated edges + assets within SLA | 10% | 4.0 |

## Sample findings (seeded synthetic data)

- Overall maturity **3.36 / 5** against a target of **4.28**; the biggest gaps are Ownership & Governance and Privacy & Security.
- A failure of `SRC_CORE_BANKING` impacts **19 assets and 7 reports (5 critical)** across 4 waves.
- The top remediation item is a *staging* table (`stg_accounts`): 6 gaps and 16 assets downstream.

## Project structure

```
sql/        schema, views and analysis queries (SQLite)
src/        generate_data, build_db, analyze, build_report, render_video
data/       generated CSVs and lineage.db
report/     index.html, style.css, lineage_hover.css
output/     analysis.json, CSV exports, preview stills, lineage_tom_walkthrough.mp4
run_all.py  runs the whole pipeline
```

## Make it your own

Replace `src/generate_data.py` with an export from your catalog or lineage tool (same three CSV shapes), then re-run `python run_all.py`. Natural extensions: column-level lineage, OpenLineage ingestion, per-domain TOM scorecards, scheduled refresh.

The data is synthetic and the seed is fixed, so results are identical on every run.
