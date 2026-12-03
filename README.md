# NeuroTrajectory

**Interactive Visual Analytics for Exploring Longitudinal Brain Atrophy and Cognitive Decline in Aging and Dementia**

Final project for IT-7176 Data Visualization, Georgia Southern University.

Authors:
- Oluwadamilare Akinbode
- Taofeek Jimoh

## Overview

NeuroTrajectory is a Python Dash dashboard for exploratory analysis of the OASIS-2 longitudinal dataset. The interface supports cohort filtering, Age-vs-nWBV exploration, linked subject selection, longitudinal nWBV/MMSE/CDR trajectories, selected-vs-remaining comparisons, distribution summaries, and details-on-demand.

The application is for exploratory visual analytics only and is **not** a diagnostic tool.

## Project structure

```text
NeuroTrajectory/
├── app.py
├── requirements.txt
├── README.md
├── EVALUATION_REFINEMENTS_v1.2.md
├── assets/
│   └── style.css
└── data/
    └── processed/
        └── oasis_longitudinal_analysis_ready.csv
```

## Requirements

- Python 3.10+ recommended
- pip

Python dependencies are listed in `requirements.txt`.

## Local setup

### 1. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the dashboard

```bash
python app.py
```

Then open the local address shown in the terminal, typically:

```text
http://127.0.0.1:8050/
```

The processed OASIS-2 CSV required by the app is bundled in `data/processed/`.

## Production deployment

`app.py` exposes the Flask server as:

```python
server = app.server
```

A production WSGI server such as Gunicorn can therefore launch the app with:

```bash
gunicorn app:server --workers 2 --threads 2 --timeout 120
```

This is suitable for Linux hosting platforms such as Render. Gunicorn is not intended to run natively on Windows; use `python app.py` for local Windows development.

## Main analytical workflow

The dashboard is organized around:

**Filter -> Explore -> Select -> Compare -> Inspect**

1. **Filter** the cohort using diagnostic group, age, sex, visit, education, and SES.
2. **Explore** Age vs normalized whole-brain volume (nWBV).
3. **Select** one subject by clicking, or several using Box Select/Lasso.
4. **Compare** selected subjects with the remaining filtered cohort.
5. **Inspect** longitudinal nWBV, MMSE, and CDR trajectories plus exact visit records.

## Important derived attributes

- `YearsFromBaseline = MR Delay / 365.25`
- `Delta_nWBV`: change in nWBV from subject baseline
- `Delta_MMSE`: change in MMSE from subject baseline

The dashboard uses Years from Baseline for longitudinal axes because visit numbers are not assumed to be equally spaced.

## Evaluation-informed refinements

The final guided-use build includes:
- a collapsible five-step Quick Start for first-time users;
- instructional empty states before subject selection;
- stronger emphasis on Subject and Visit-record counts;
- clearer distinction between global filtering and brushing/selection;
- clearer guidance for delta metrics and median interpretation.

See `EVALUATION_REFINEMENTS_v1.2.md` for details.

## Notes

- Linked trajectory views are capped at five selected subjects for readability.
- Missing SES can be explicitly included as an Unknown category.
- Group color semantics are consistent throughout the dashboard.
