# Example: copilot-instructions.md for a Python ML pipeline

> Copy this to `.github/copilot-instructions.md` and customize.

---

# Churn Prediction Pipeline

## Overview

A Python machine learning pipeline that predicts customer churn for the analytics platform. Uses scikit-learn for models, DVC for data and artifact versioning, and MLflow for experiment tracking. Served via FastAPI in production.

## Tech Stack

- **Language**: Python 3.12
- **ML**: scikit-learn 1.5, pandas 2.2, numpy
- **Experiment Tracking**: MLflow
- **Data Versioning**: DVC
- **Serving**: FastAPI + uvicorn
- **Validation**: Pydantic v2
- **Linting**: ruff
- **Type Checking**: mypy strict mode
- **Testing**: pytest

## Commands

```bash
pip install -e ".[dev]"          # Install with dev dependencies
pytest                           # Run test suite
pytest -x --tb=short             # Stop on first failure
ruff check .                     # Lint
ruff format .                    # Format
mypy src/                        # Type checking
dvc repro                        # Reproduce the full pipeline
dvc push                         # Upload data and models to remote
mlflow ui                        # Start MLflow UI on port 5000
uvicorn src.serving.api:app      # Start FastAPI server
```

## Architecture

```
src/pipeline/
├── data/              # Data loading and preprocessing
├── features/          # Feature engineering
├── models/            # Model training and evaluation
├── serving/           # FastAPI endpoints for predictions
└── utils/             # Shared utilities (logging, config)
notebooks/             # Exploration only (not production code)
tests/
├── unit/              # Fast unit tests (no data, no model)
└── integration/       # Tests that need fixtures
dvc.yaml               # Pipeline stage definitions
params.yaml            # Hyperparameters and config
```

## Conventions

- Python 3.12, type hints on all function signatures
- Pydantic v2 for config and data validation
- NumPy docstring format for public functions
- DVC tracks data files and model artifacts (never commit to git)
- Experiment parameters in `params.yaml`, never hardcoded
- Notebooks in `notebooks/` are for exploration only; production logic goes in `src/`
- Use `logging` module, not print statements
- Set random seeds everywhere for reproducibility

## Data and Models

- Raw data in `data/raw/` (DVC tracked)
- Processed features in `data/processed/` (DVC tracked)
- Model artifacts in `models/` (DVC tracked)
- MLflow experiments logged to `mlruns/` (gitignored, local only)

## Before Declaring Work Complete

- `pytest` passes
- `ruff check .` clean
- `mypy src/` clean
- If pipeline changed: `dvc repro` runs successfully
- If model changed: metrics logged to MLflow and compared against baseline

## Things to Avoid

- Do not commit data files or model artifacts to git (use DVC)
- Do not use Jupyter notebooks for production logic
- Do not use `*` imports
- Do not suppress warnings without documenting why
- Do not hardcode file paths (use `pathlib.Path` and config)
- Do not use pandas in the serving layer (too slow — use numpy arrays)
- Do not introduce new ML libraries without discussion
- Do not modify experiments that have already been run (create new ones)
