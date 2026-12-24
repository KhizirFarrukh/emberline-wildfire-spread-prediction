# Plan: Emberline (Wildfire Spread Prediction)

## Objective

**Given:** Today's fire mask, terrain and weather layers.

**Produce:** tomorrow's fire mask.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a map viewer comparing predicted and actual spread.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: Next Day Wildfire Spread (US, satellite-derived) and the 1.88 million US wildfires database.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Explore layers

Understand each channel and its missing data.

### Phase 2: Baselines

Persistence and dilation toward the wind.

### Phase 3: Segmentation

Logistic per pixel, then U-Net.

### Phase 4: Spatial cross-validation

Hold out regions and years.

### Phase 5: Explain

Channel ablations.

### Phase 6: Package and write up

- Build the deliverable: a map viewer comparing predicted and actual spread.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

Persistence, per-pixel logistic regression, U-Net, ConvLSTM.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

PR-AUC and IoU on newly burning pixels against persistence.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Spatial leakage | Block splits by region and time |
| Treated as an operational tool | Label it research only |

## Tools

Python, TensorFlow or PyTorch, rasterio, folium

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Explore layers
- [ ] Phase 2: Baselines
- [ ] Phase 3: Segmentation
- [ ] Phase 4: Spatial cross-validation
- [ ] Phase 5: Explain
- [ ] Phase 6: Package and write up
