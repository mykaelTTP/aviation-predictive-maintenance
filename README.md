# Aviation Predictive Maintenance – Turbofan Engine Degradation

This project focuses on predictive maintenance using real-world sequential
aerospace data from NASA’s CMAPSS turbofan engine dataset.

The objective is to model engine degradation over time and predict
Remaining Useful Life (RUL), following industry-relevant practices
used in aviation and reliability engineering.

## Project Goals
- Understand multivariate time-series degradation data
- Compute and model Remaining Useful Life (RUL)
- Build interpretable baseline models before advanced approaches
- Apply correct train/test splitting by engine (not by rows)
- Emphasize realistic evaluation and engineering trade-offs

## Dataset
- NASA CMAPSS Turbofan Engine Degradation Dataset
- Subset: FD001 (single operating condition, single fault mode)

## Project Structure

aviation-predictive-maintenance/
│
├── data/
├── notebooks/
│ └── 01_exploration_rul.ipynb
│
├── README.md
├── environment.yml
└── .gitignore


## Status
- Environment created
- Repository initialized
- Dataset loading and exploration in progress
