# CaseA_code: Surrogate-Assisted vs. Original Memetic Algorithm (MA) for Ocean SAR Path Optimization (Case A)

This repository contains the experimental implementation code and pre-trained Surrogate Models used for the **Case A** scenario of the Ocean Search Path Optimization research, detailed in the paper: *Rescuing at Scale: Surrogate-Assisted Memetic Algorithms for Ocean Search Path Optimization*.

The core objective is to compare the performance and efficiency of the **Surrogate-Assisted Memetic Algorithm (SA-MA)** against the **Original Memetic Algorithm (MA)**.

## Project Context: SAR Path Optimization

The project focuses on finding the optimal search path for Maritime Search and Rescue (SAR) operations. The SA-MA framework accelerates this process by utilizing fast **Surrogate Models** to estimate search path fitness, replacing the time-consuming full fitness function evaluations.

### 🔬 Optimization Models

| Type | Files | Description |
| :--- | :--- | :--- |
| **Surrogate-Assisted MA (SA-MA)** | `CaseA_CFR(depth_1/2).py`, `CaseA_Linear_poly.py` | The main optimization logic where the costly fitness function is replaced by a fast, pre-trained surrogate model for efficient path evaluation. |
| **Original MA** | `CaseA_MA.py` | The baseline **Memetic Algorithm** code that relies on the **original, full-cost fitness function** for evaluation. Used as a comparative benchmark. |
| **Pre-trained Surrogates** | `.pkl` files | The trained models (Linear, Polynomial) that are loaded by the SA-MA scripts to serve as the fast fitness estimator. |

## Repository Structure

| File/Folder | Description |
| :--- | :--- |
| `19-07-25-XX-XX-XX.csv` | Raw experimental data or simulation results used for training the surrogates and validating the optimization results. |
| `Linear.pkl` | Pre-trained **Linear Regression** Surrogate Model. |
| `Poly_d_2.pkl` | Pre-trained **Polynomial Regression (degree 2)** Surrogate Model. |
| `Poly_d_3.pkl` | Pre-trained **Polynomial Regression (degree 3)** Surrogate Model. |
| `CaseA_CFR(depth_1).py` | SA-MA implementation using the **CFR (depth 1)** surrogate model. |
| `CaseA_CFR(depth_2).py` | SA-MA implementation using the **CFR (depth 2)** surrogate model. |
| `CaseA_Linear_poly.py` | SA-MA implementation using the **Linear/Polynomial Regression** surrogate models. |
| `CaseA_MA.py` | The **Original MA** implementation, using the full, high-cost fitness function (no surrogate). |

## Usage: Running the Optimization Experiments

To reproduce the experimental results for Case A, execute the following scripts.

### Prerequisites
Install necessary Python packages.

```bash
pip install pandas numpy scikit-learn # and other dependencies for MA and CFR



# 1. Run the Original MA (Baseline comparison)
python CaseA_MA.py

# 2. Run SA-MA using Linear/Polynomial Surrogates
python CaseA_Linear_poly.py

# 3. Run SA-MA using CFR Surrogates
python CaseA_CFR(depth_1).py
python CaseA_CFR(depth_2).py

