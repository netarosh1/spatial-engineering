# Sensory Refuges — GIS Analysis (Tel Aviv–Yafo)

Code for the project "Beyond Distance: Evaluating the Suitability and Spatial Accessibility of Urban Sensory Refuges" (Spatial Data Engineering, 2026–27).

Run from the project root with jupyter lab (or VS Code). Install dependencies with pip install -r requirements.txt. Run the notebooks in order; each one reads the outputs of the previous one.

1. 01_data_exploration.ipynb: data audit (feature counts, CRS, invalid and empty geometries, park types, noise codes).
2. 02_noise_and_parks.ipynb: repairs invalid park geometries, overlays parks with noise polygons (louder code wins where polygons overlap) and calculates the quiet share (≤55 dB) of each park.
3. 03_accessibility_scenarios.ipynb: samples street points every 100 m, keeps points above 65 dB, calculates straight-line distance to the nearest refuge, compares configurations C1–C4, aggregates coverage by statistical area, runs the Strauss garden scenario and saves Maps 1 and 2. It also exports the inputs for notebook 4 to outputs/tables/04_interim_inputs.gpkg.
4. 04_final_evaluation.ipynb: final evaluation. It checks the interim inputs, filters out non-pedestrian origins (highways, ramps, railways), tests how sensitive coverage is to that filtering, and uses C2 with conservative filtering as the main baseline. It aggregates coverage by statistical area (origins within 1 m of an area boundary are assigned to the nearest area), ranks priority areas by population-weighted shortfall, and screens 74 large parks that fall short of the quiet threshold as intervention candidates: newly covered origins, population-weighted benefit, efficiency per 1,000 m² of extra quiet area, and Pareto frontier. It also runs sensitivity tests on intervention scale and on the quiet threshold (40–60%), checks the refuge definition against an 80% quiet share and a contiguous quiet patch of at least 0.5 ha (04_refuge_definition_checks.csv), and assesses a combined Arber Menachem + Yohananof intervention. Finally, it compares all pairs of candidates, tests which third park adds the most priority origins, and evaluates the recommended three-phase scenario with Perlok (04_phased_scenarios.csv, 04_third_phase_options.csv, 04_three_phase_intervention). Maps and tables are saved with the 04_ prefix.

Noise codes (isov3) were translated with the layer legend in the municipal ArcGIS REST directory: 1 = ≤55, 2 = 55–60, 3 = 60–65, 4 = 65–70, 5 = 70–75, 6 = >75 dB(A). The metric and observation period are not stated in the metadata.

Data: Tel Aviv–Yafo Municipality GIS (layers 551, 786, 507, 512), exported as GeoPackages to data/raw. Results are saved under outputs/.

The analysis measures access to relatively quiet green space; it does not establish that any site is sensorily suitable for a given autistic person.
