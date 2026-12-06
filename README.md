# Olist Last-Mile Delivery Route Optimization

**ISOM 839 team** · Anshuman Agrawal, Inka, and Juan

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/agrawalanshuman/olist-last-mile-delivery-optimization/blob/main/ISOM839_Olist_Routing_Milestone.ipynb)

This project compares a sequential dispatch baseline with a mixed-integer linear programming (MILP) route plan for 20 historical Olist orders in São Paulo. The orders share a recorded carrier handoff date of November 28, 2017. The model uses ZIP-prefix centroids, an assumed depot and fleet, and estimated distance-based costs. Reported savings apply to the modeled scenario.

## Run the notebook

Open the notebook with the **Open in Colab** button above, then select **Runtime → Run all**. The notebook downloads the five required CSVs from the public mirror linked below and writes fresh outputs under `results/` in the Colab session. No Drive mount, Kaggle account, or manual upload is needed.

To run locally, clone the repository, install the dependencies with `python -m pip install -r requirements.txt jupyterlab`, then run `jupyter lab` from the repository root. Open [the routing notebook](ISOM839_Olist_Routing_Milestone.ipynb) and run all cells. The notebook uses the same public mirror locally. For offline use, place copies of the five CSVs in a local `data/` directory before running.

## Data

The project uses orders, customers, order items, products, and geolocation from the Olist Brazilian E-Commerce Public Dataset. The notebook reads these CSVs from a GitHub mirror pinned to a specific commit. [Original dataset on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) · [Pinned CSV mirror](https://github.com/tunguyenn99/ecommerce-data-modeling/tree/63401c2739ae42dd9bbfa7e20227fe7b7de725a3/dataset)

## Milestone outputs

These files capture the submitted milestone run. A fresh run writes the same four output files. Solver versions and time limits can affect the route and reported gap.

| File | Contents |
| --- | --- |
| [selected_20_stops.csv](results/selected_20_stops.csv) | Selected orders, parcel weights, and ZIP-prefix coordinates |
| [cost_comparison.csv](results/cost_comparison.csv) | Baseline and MILP fleet usage, distance, and modeled cost |
| [sensitivity.csv](results/sensitivity.csv) | Costs under three road-distance multipliers with routes held fixed |
| [milestone_results.json](results/milestone_results.json) | Solver status, gap, costs, savings, and routes |

[Dry-run presentation](presentation/ISOM839_Olist_Dry_Run_Deck.pptx)
