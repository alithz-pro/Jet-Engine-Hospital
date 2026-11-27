# Jet Engine Hospital ✈️

**Predictive maintenance and early-warning system for NASA turbofan engines.**

Jet Engine Hospital is a machine-learning project focused on predicting engine degradation and supporting maintenance decisions using sensor data from the NASA C-MAPSS turbofan engine dataset.

The system combines Remaining Useful Life (RUL) prediction, failure-horizon classification, unsupervised anomaly detection, uncertainty estimation, and a maintenance decision policy into a unified predictive-maintenance pipeline.

> **Project type:** Machine Learning course project  
> **Domain:** Predictive Maintenance  
> **Dataset:** NASA C-MAPSS Turbofan Engine Degradation  
> **Primary focus:** Time-series modeling, regression, classification, anomaly detection, and decision-making

---

## Overview

Aircraft engines are complex systems whose components gradually degrade through operation. Predicting their remaining useful life can help plan maintenance before failures occur while avoiding unnecessary maintenance on healthy engines.

Jet Engine Hospital analyzes engine sensor measurements over time to estimate degradation, predict the remaining life of an engine, detect unusual behavior, and generate actionable maintenance recommendations.

The project is designed as a multi-task predictive system rather than a single standalone prediction model.

---

## Objectives

The system addresses four main tasks:

### 1. Remaining Useful Life (RUL) Prediction

Estimate the number of operational cycles remaining before an engine reaches failure.

This is formulated as a regression problem using engine sensor measurements and operational history.

### 2. Failure-Horizon Classification

Predict whether an engine is approaching failure within specified time horizons.

The system considers failure-risk horizons of:

- 10 cycles
- 20 cycles
- 30 cycles

This provides complementary information to the continuous RUL estimate.

### 3. Anomaly Detection

Identify unusual engine behavior through unsupervised anomaly-detection methods.

Anomaly detection provides an additional perspective on engine health beyond supervised predictions.

### 4. Maintenance Decision Support

Combine model outputs into an actionable maintenance policy with three possible recommendations:

- **CONTINUE** — Continue operation under normal monitoring.
- **INSPECT** — Recommend closer inspection.
- **STOP** — Recommend stopping operation based on predicted risk.

The decision layer uses an explicit asymmetric maintenance-cost policy, recognizing that the consequences of different maintenance decisions are not equivalent.

---

## Dataset

The project uses the **NASA C-MAPSS Turbofan Engine Degradation Simulation Dataset**.

The benchmark contains multiple subsets with different operating conditions and failure modes.

| Subset | Operating conditions | Fault modes | Difficulty |
|---|---:|---:|---|
| FD001 | 1 | 1 | Baseline |
| FD002 | 6 | 1 | Multiple operating conditions |
| FD003 | 1 | 2 | Multiple failure modes |
| FD004 | 6 | 2 | Combined complexity |

The subsets provide progressively more challenging scenarios for evaluating predictive-maintenance models.

The data contains engine operational information, sensor measurements, and run-to-failure trajectories in the training data. Test engines are observed up to an earlier cutoff point, with remaining useful life provided separately.

---

## Machine Learning Pipeline

The project implements a unified experimental pipeline.

### Data Preparation

- Dataset loading
- Data validation and auditing
- Engine-level data splitting
- RUL target generation
- Failure-horizon label generation
- Time-series feature preparation

### Feature Engineering

The feature pipeline includes:

- Trailing-window features
- Regime-aware residual features
- Operating-condition handling
- Sensor preprocessing
- Feature scaling
- Regime clustering
- PCA-based processing where applicable

Features are designed to respect the temporal nature of the problem and avoid future information leaking into past predictions.

### Model Training

The system combines model families for multiple predictive tasks:

- RUL regression
- Failure-horizon classification
- Unsupervised anomaly detection

Model selection and calibration are conducted using training and validation engines, with test engines reserved for final evaluation.

---

## Causality and Data Leakage Prevention

A major focus of the pipeline is avoiding temporal leakage.

The experimental protocol enforces:

- Engine-level separation between train, validation, and test data
- Preprocessing fitted only on training engines
- Feature windows restricted to each engine's own history
- Validation-based tuning and calibration
- Causality checks on generated features

The pipeline includes an automated causality check that verifies whether features at a particular cycle can be reproduced using only the history available up to that cycle.

This is important for predictive-maintenance systems, where using future sensor information would produce misleadingly optimistic results.

---

## Uncertainty Estimation

The project includes uncertainty estimation for RUL predictions.

Instead of relying only on a single predicted number, the system can produce prediction intervals using conformal methods, including:

- Split Conformal Prediction
- Conformalized Quantile Regression (CQR)

These approaches help represent uncertainty around predicted remaining useful life and provide a more informative basis for maintenance decisions.

---

## Maintenance Decision Policy

Predictions are translated into recommendations through a separate decision layer.

```text
Engine Sensor Data
        │
        ▼
Feature Pipeline
        │
        ▼
Prognostics System
        │
        ├── RUL Prediction
        │
        ├── Failure-Horizon Classification
        │
        └── Anomaly Detection
                 │
                 ▼
       Maintenance Decision Policy
                 │
        ┌────────┼─────────┐
        ▼        ▼         ▼
     CONTINUE  INSPECT    STOP
```

The policy considers maintenance costs and risk through an explicit asymmetric cost framework rather than treating every prediction error or decision as equally consequential.

---

## Experimental Evaluation

The project evaluates its predictive-maintenance pipeline across the four NASA dataset subsets.

The evaluation includes:

- Regression metrics
- Classification metrics
- Anomaly-detection analysis
- Engine-level bootstrap evaluation
- Prediction lead-time analysis
- Maintenance-cost evaluation
- Ablation experiments
- Cross-subset comparisons

The experimental protocol also includes advanced analysis on FD004, the most challenging subset in terms of operating conditions and fault modes.

The goal is not merely to maximize one metric, but to understand how different modeling choices affect predictive performance and maintenance decisions.

---

## Interactive Dashboard

The project includes a **Streamlit dashboard** for exploring engine predictions and maintenance recommendations.

The application loads trained model artifacts and performs inference using the same prognostics system used by the experimental pipeline.

The dashboard provides an interactive interface for examining engine prognostics and decision outputs without rerunning the training process.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main implementation |
| Pandas / NumPy | Data processing |
| Scikit-learn | Machine learning and preprocessing |
| Jupyter Notebook | Experiments and analysis |
| Streamlit | Interactive dashboard |
| Matplotlib | Visualization |
| Pytest | Automated testing |

---

## Project Structure

```text
Jet-Engine-Hospital/
│
├── app/
│   ├── app.py
│   └── app_parity_check.py
│
├── artifacts/
│   └── ...
│
├── data/
│   └── ...
│
├── notebooks/
│   └── JetEngineHospital.ipynb
│
├── reports/
│   └── ...
│
├── src/
│   └── jeh/
│       ├── config.py
│       ├── data.py
│       ├── features.py
│       ├── models.py
│       ├── uncertainty.py
│        ├── evaluation.py
│       ├── policy.py
│       ├── pipeline.py
│       ├── experiments.py
│       ├── plots.py
│       └── run_all.py
│
├── tests/
│   └── ...
│
├── requirements.txt
└── README.md
```

---

## Reproducibility and Testing

The project includes reproducibility and correctness checks for the experimental pipeline.

The test suite covers aspects such as:

- Feature causality
- Split separation
- Maintenance policy behavior
- Metric and pipeline correctness

The application also includes a parity check that compares dashboard inference against the notebook's precomputed results to verify consistency between the experimental and application pipelines.

---

## Running the Project

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the full experimental pipeline:

```bash
python -m jeh.run_all
```

Run tests:

```bash
python -m pytest tests -q
```

Launch the dashboard:

```bash
streamlit run app/app.py
```

The project's source package may require setting `PYTHONPATH=src` or running commands within the configured environment.

---

## Learning Outcomes

Through this project, the following concepts were explored:

- Time-series machine learning
- Predictive maintenance
- Regression
- Classification
- Unsupervised anomaly detection
- Feature engineering
- Operating-regime modeling
- Causal feature construction
- Data leakage prevention
- Model calibration
- Conformal prediction
- Uncertainty estimation
- Cost-sensitive decision-making
- Model evaluation
- Ablation studies
- Bootstrap analysis
- Reproducible ML experiments
- Model deployment and inference
- Testing machine-learning pipelines

---

## Limitations

This project uses a simulated turbofan-engine degradation benchmark. Results on simulation data do not automatically translate to real aircraft operations.

Maintenance recommendations are experimental decision-support outputs and must not be used as real-world aviation maintenance instructions.

The system is an educational machine-learning project and has not been certified for operational aviation use.

---

## Course Context

Jet Engine Hospital was developed as the final project for a Machine Learning course.

The project explores how multiple machine-learning techniques can be combined to approach a real-world predictive-maintenance problem, with emphasis on the complete process from data preparation and modeling to evaluation, uncertainty, and decision support.

---

## Disclaimer

This project is intended for educational and research purposes only.

It is not an aviation-certified system and is not intended to replace professional aircraft-engine inspection, maintenance, or safety procedures.
