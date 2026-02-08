# energy-ai

Local VS Code project for weather-aware solar/grid decision-making.

## Structure
```
energy-ai/
  data/
    raw/            # CSV logs (raw sensor + weather)
    processed/      # features/labels caches
  models/           # saved models
  notebooks/        # EDA and experiments
  src/
    features.py
    train_forecaster.py
    train_switcher.py
    utils.py
    config.py
  app/
    predict_service.py
  scripts/
    run_all.sh
requirements.txt
```

## Quickstart
1. Create a virtualenv and install deps:
```
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

2. Put your historical CSV into `data/raw/` (see `example_data.csv` for columns).
3. Train models:
```
python src/train_forecaster.py --data data/raw/example_data.csv --horizon 15 --model lightgbm
python src/train_switcher.py  --data data/raw/example_data.csv --horizon 15 --clf xgboost
```
4. Run local API:
```
python app/predict_service.py
```
