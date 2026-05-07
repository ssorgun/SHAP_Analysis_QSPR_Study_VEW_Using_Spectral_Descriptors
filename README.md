# Spectral-Based Topological Indices for Molecular Property Prediction

## Overview

This repository presents a comprehensive machine learning pipeline for predicting five molecular properties using spectral-based topological descriptors. The analysis compares three models (Neural Networks, Random Forest, and XGBoost) across three independent test splits, with feature importance evaluated via SHAP.

---

## Workflow

### Step 1: Computation of Spectral-Based Topological Indices

**File:** `spectralbasedTIs.ipynb`

For each molecular graph scheme, spectral-based topological indices were computed using Python. The calculations leverage graph spectra (adjacency, Laplacian, signless Laplacian, distance matrices, etc.) to derive the following descriptor families:

- Energy (\(E\))
- Estrada Index (\(EE\))
- Resolvent (\(\mathcal{R}\))
- Moments (\(S_k\))
- Highest Eigenvalue (\(HL\))

These indices were generated for seven distinct weighting schemes, resulting in separate Excel files containing the computed topological descriptors for all molecules.

**Output:** Multiple Excel files (one per scheme) containing spectral-based topological indices.

---

### Step 2: Molecular Property Data Compilation

**File:** `molecules_unique_physical_propertieswithoutsamepi.xlsx`

Starting from SMILES strings of 3,336 unique molecules, physicochemical properties were curated. This file contains the target variables used in the prediction tasks:

- **Complexity**
- **ExactMass**
- **MW** (Molecular Weight)
- **PSA** (Polar Surface Area)
- **XLogP**

---

### Step 3: Machine Learning Analysis & SHAP Interpretation

**File:** `Analysisallschemes.ipynb`

This notebook integrates the computed topological indices with the molecular property data and executes the complete modeling pipeline. Key aspects include:

- **Three test splits** (TEST1, TEST2, TEST3) to assess model stability across different data partitions
- **Three models**: Neural Network (NN), Random Forest (RF), and XGBoost
- **SHAP analysis** to identify the top‑5 most influential features for each target and model
- **Results**: Feature importance rankings and SHAP values for all combinations

The analysis is primarily presented for the **`alpha_v`** scheme, with results including:

- Top‑10 SHAP features for each target (Complexity, ExactMass, MW, PSA, XLogP)
- Model stability comparisons across the three test splits
- Feature family dominance patterns (resolvent, energy, Estrada, moments, HL)

---

## Key Findings

- **RF and XGBoost** show perfect stability across test splits, while **NN** exhibits more variability.
- **Resolvent-, energy-, and Estrada-based descriptors** are the most influential feature families across targets.
- **XLogP** predictions yield the highest SHAP values, driven primarily by resolvent and HL‑based features.
- **PSA** is dominated by moment-based descriptors, especially the third moment of the weighted Laplacian (\(S_3^{\mathcal{L}_w}\)).

---

## Repository Structure
