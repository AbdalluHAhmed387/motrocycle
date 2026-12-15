# Agent guidance

## Project
Motorcycle price analysis and regression exploration in a Python Jupyter notebook. The notebook is the source of truth; the README describes intended structure that may not exist yet.

## Workflow
- Inspect notebook metadata and only the relevant cells before changing analysis.
- Preserve raw data and existing outputs unless explicitly asked to regenerate them.
- Use pandas/NumPy and the libraries already imported by the notebook; do not add a framework.
- Keep preprocessing, train/test splitting, and evaluation reproducible; avoid data leakage.
- Do not execute network scraping or download datasets without explicit need and review.

## Validation
- Validate notebook JSON and cell structure without executing the notebook by default.
- Run targeted tests if added; record commands and actual outcomes.
- Do not invent model metrics or claim notebook execution succeeded.

## Security
- Never commit credentials, downloaded private datasets, or secrets. Treat notebook outputs as potentially sensitive.
- Review URLs and scraping code before network access.
