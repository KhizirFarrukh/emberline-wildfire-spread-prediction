# Wildfire Spread Prediction

**Project name:** Emberline
**Category:** Geospatial ML
**Difficulty:** Expert

## Overview

Predict next-day fire perimeter growth from multispectral remote sensing, terrain, weather and drought layers. Spatial-temporal modeling with proper geographic cross-validation to avoid spatial leakage.

## Motivation

Next-day spread forecasts can help crews and residents prepare.

## Problem definition

- **Input:** Today's fire mask, terrain and weather layers
- **Output:** tomorrow's fire mask

## Data

Next Day Wildfire Spread (US, satellite-derived) and the 1.88 million US wildfires database.

- <https://www.kaggle.com/datasets/fantineh/next-day-wildfire-spread>
- <https://www.kaggle.com/datasets/rtatman/188-million-us-wildfires>

## Approach

- **Explore layers:** Understand each channel and its missing data.
- **Baselines:** Persistence and dilation toward the wind.
- **Segmentation:** Logistic per pixel, then U-Net.
- **Spatial cross-validation:** Hold out regions and years.
- **Explain:** Channel ablations.

**Models compared:** Persistence, per-pixel logistic regression, U-Net, ConvLSTM.

## How success is measured

PR-AUC and IoU on newly burning pixels against persistence.

## Challenges

- Spatial leakage.
- Treated as an operational tool.

## Deliverable

A map viewer comparing predicted and actual spread.

## Technology

Python, TensorFlow or PyTorch, rasterio, folium

## Possible extensions

- Probabilistic risk maps.
