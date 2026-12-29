# Cyclone RI

**An interactive research dashboard for retrospective 24-hour cyclone wind-intensity estimation in the North Indian Ocean.**

Cyclone RI explores historical cyclone observations and compares experimental machine-learning approaches for estimating wind intensity 24 hours ahead. It includes historical examples with known outcomes and a manual-input demonstration.

## Run locally

Open `index.html` in a modern browser. The dashboard is designed as a standalone static HTML page; no server or API key is required for the embedded demonstration.

## Dashboard features

- Historical cyclone exploration and comparison of model estimates with recorded observations.
- Model comparisons, including a persistence baseline, Original Frozen V1, Adaptive V2, and Experimental V3 where offered in the interface.
- Manual 24-hour intensity estimation using user-supplied storm observations.
- Historical test examples with observed 24-hour outcomes and prediction errors.
- Plain-language explanations of the model's estimates and limitations.

## Research interpretation

The historical evaluations discussed during development found an overall mean absolute error (MAE) of **9.26 kt** for Frozen V1 versus **9.40 kt** for Experimental V3 on the evaluated 2021–2025 historical set. On a **19-example rapid-intensification subset**, corresponding MAEs were **25.63 kt** and **23.08 kt**, respectively. These are retrospective experimental results, not evidence that V3 is superior overall or operationally validated. Independent verification of the full training and evaluation pipeline is necessary before making publication claims.

## Important limitations

**Research and educational demonstration only. Not an official cyclone forecast or warning system.** Do not use this dashboard for evacuation, navigation, emergency planning, or other safety-critical decisions. Outputs are experimental estimates based on historical observations, not real-time guidance. Predictions can substantially underestimate rapid intensification.

For authoritative warnings, consult the India Meteorological Department (IMD) and relevant official agencies.

## Project status

Portfolio research prototype. The dashboard is deployed from the repository-root `index.html`; model-training data, notebooks, and independent reproduction scripts are not included in this static-site release.

## Author

**Toulik Talukder**
