# Emberline: Wildfire Spread Prediction

Predict next-day fire perimeter growth from multispectral remote sensing, terrain, weather and drought layers. Spatial-temporal modeling with proper geographic cross-validation to avoid spatial leakage.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Next-day spread forecasts can help crews and residents prepare.

| | |
|---|---|
| **Input** | Today's fire mask, terrain and weather layers |
| **Output** | tomorrow's fire mask |
| **Category** | Geospatial ML |
| **Difficulty** | Expert |

## Planned work

1. **Explore layers**
2. **Baselines**
3. **Segmentation**
4. **Spatial cross-validation**
5. **Explain**

The end product: a map viewer comparing predicted and actual spread.

## Data

Next Day Wildfire Spread (US, satellite-derived) and the 1.88 million US wildfires database.

- <https://www.kaggle.com/datasets/fantineh/next-day-wildfire-spread>
- <https://www.kaggle.com/datasets/rtatman/188-million-us-wildfires>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd emberline-wildfire-spread-prediction
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, TensorFlow or PyTorch, rasterio, folium

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
