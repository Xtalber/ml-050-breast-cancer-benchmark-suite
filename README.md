# Wisconsin Breast Cancer — Multi-Model Benchmark Suite

Oncology Diagnostics: Side-by-side benchmark across linear, bagging, and boosting families on the Wisconsin Breast Cancer dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`LogisticRegression`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.9825, f1=0.9825 |
| RandomForest | accuracy=0.9474, f1=0.9474 |
| ExtraTrees | accuracy=0.9474, f1=0.9474 |
| HistGradientBoosting | accuracy=0.9649, f1=0.9647 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-04-10`) represent a synthetic retrospective demonstration timeline.
