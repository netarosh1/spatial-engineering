# Sensory Refuges — Interim GIS Analysis

Run from the project root using `jupyter lab` (or open notebooks in VS Code). Install dependencies with `pip install -r requirements.txt`.

1. `01_data_exploration.ipynb`: inspect CRS, attributes, categories, geometry and coverage.
2. `02_noise_and_parks.ipynb`: spatial intersection and category-area summary; classification remains disabled until codes and park types are verified.
3. `03_accessibility_scenarios.ipynb`: simplified street-sample Euclidean accessibility and a hypothetical park scenario; requires verified classification.

The `data/raw` folder contains the four user-exported GeoPackages. The parks file has multiple layers; use `layer="green_areas"` explicitly. Results save under `outputs/` when notebooks run.

**Important:** Municipal `isov3` codes are NOT direct dB values. Do not infer their order or thresholds without official metadata. The current notebooks do not make claims of autism-specific sensory suitability.
