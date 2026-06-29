# Case Analista de Planejamento

Professional Python project for turning a planning case workbook into reproducible data-quality artifacts. The original notebook is preserved and reusable pipeline code now lives in `src/planning_case/`.

## Staff Data Engineer assessment

This project is useful for showing a realistic BI-to-Data transition: Excel ingestion, cleaning and metric preparation. The engineering gap was reproducibility and formal structure.

## How to run

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m pytest
python -m planning_case.pipeline --input data/raw/input.xlsx --output data/processed
```

## Current limitations

- The source Excel file is not committed.
- Business metric definitions should be documented as data contracts.
- Transformations from the notebook should be extracted into typed functions in later PRs.
