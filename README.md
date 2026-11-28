# PRC Data Challenge 2026: Taxi-Out Time Prediction

An open source solution that predicts the **taxi-out time** (AOBT -> ATOT, in seconds) of
aircraft departing from 11 large European airports. Built for the 2026 data challenge run by
the EUROCONTROL Performance Review Commission (PRC) and the OpenSky Network.

- Competition: <https://ansperformance.eu/study/data-challenge/dc2026/>
- Metric: RMSE (seconds), over the January + July 2026 departures
- Licence: GNU GPLv3 (a competition prize condition)

## Status

Waiting on the team registration that grants data access. The pipeline was built before the
data arrived and validated end to end on a synthetic fixture.

## Approach

The problem is set up by following the decomposition of EUROCONTROL's own *additional taxi-out
time* indicator:

    taxi-out = unimpeded reference + queue + congestion

The **reference component** is a faithful reimplementation of the official methodology: P10 for
every (airport, stand, departure runway) combination, and for validity at least 10 flights at
or below P10 (`src/taxiout/domain/reference.py`). The model learns the **residual** over that
baseline.

The **queue and congestion components** are built from the movement stream. In the ranking set
only the block time and the taxi time of departures are blanked out; the take-off time, the
runway, the stand and all of the arrivals are still there. So the traffic around a departure is
fully observable. That is a natural consequence of the **post-operations** setup (which is also
the stated purpose of the competition), and it makes the queue variable, which a real-time
model would have to predict, measurable here.

The same code produces two models:

| | anchor | use |
|---|---|---|
| retrospective | take-off instant | competition submission; post-ops KPI, filling gaps in data |
| causal | off-block instant | real-time decisions such as A-CDM / TSAT / DMAN |

The two can be compared on the same validation set; the difference between them is the
information value of retrospective observability.

## External data

| Source | Licence | Used for |
|--------|---------|----------|
| [Iowa Environmental Mesonet ASOS/METAR](https://mesonet.agron.iastate.edu/) | public domain | temperature, visibility, wind, precipitation; de-icing proxy |
| [OurAirports](https://ourairports.com/data/) | public domain | coordinates (departure bearing), runway counts |

Detailed rationale and licence texts: `docs/external_data.md`.

## Verification

```bash
python -m ruff check src tests scripts
python -m pytest tests -q
```

`.github/workflows/ci.yml` runs the same two checks on every push, then drives the whole
documented pipeline over synthetic data: fixture, probe, training and a submission file.
That last step is the one worth having, because it checks the commands in this README
work from a clean checkout.

Note that GitHub Actions is currently blocked on this account for a billing reason, so
the workflow is present and correct but does not execute here. It runs normally in a
fork. Until that is resolved, verification is the two commands above, run locally before
every commit.

## Documents

| File | Contents |
|-------|--------|
| `docs/facts.md` | Register of verified facts (source + date required) |
| `docs/experiments.md` | Experiment log, negative results included |
| `docs/external_data.md` | External data sets used, with their licences (prize condition) |
| `docs/reference/` | EUROCONTROL official ATXOT methodology document and notes |
| `docs/adr/` | Architecture decisions that are expensive to reverse |
| `docs/literature.md` | Literature review; the rationale for each feature family |
| `docs/paper/` | JOAS paper draft and the official LaTeX template |

## Running it

Python 3.11 or newer is required (`pyproject.toml`).

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

python -m pip install -e ".[dev]"

# external data (needs no competition data)
python -m taxiout.adapters.metar_iem --start 2025-01-01 --end 2026-08-01 \
    --out data/00_raw/metar.parquet
python -m taxiout.adapters.airports --raw-dir data/00_raw

# once the competition data has arrived; --data-dir is the directory containing 00_raw/
python scripts/probe_data.py --data-dir data      # data diagnosis
python scripts/train_baseline.py --data-dir data  # seasonal validation
python scripts/run_ablation.py --data-dir data    # feature family table
python scripts/make_submission.py --data-dir data --team vibrant-lollipop

python -m pytest tests -q
```

A synthetic fixture, to drive the pipes without the data:

```bash
python tests/make_fixture.py --out data/fixture/00_raw
python scripts/train_baseline.py --data-dir data/fixture --rounds 300
```

## Data directory

The pipeline scripts (`probe_data.py`, `train_baseline.py`, `run_ablation.py`,
`make_submission.py`) accept `--data-dir`, the directory that contains `00_raw/`. When the
flag is omitted, `TAXIOUT_DATA_DIR` is used. Keep data and model outputs outside version
control: `.gitignore` excludes `data/`, `*.parquet`, `*.pkl` and `*.joblib`.
