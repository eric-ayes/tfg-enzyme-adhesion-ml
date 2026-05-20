# TFG: Enzyme Adhesion Prediction with Machine Learning

Bachelor's Thesis (TFG) — Degree in Artificial Intelligence, UPV/EHU  
Author: Eric Ayestaran Guillorme  
In collaboration with **CIC biomaGUNE** (San Sebastián)

## Overview

Enzymes are widely used in biotechnology, but experimentally testing whether a given enzyme adheres to a specific solid material is costly and difficult to scale. This project develops machine learning models to predict enzyme-material adhesion, with the goal of guiding laboratory experiments and reducing the number of manual tests required.

## Problem Formulation

The problem presents three key technical challenges:

- **Sequential structure**: Enzymes are amino acid sequences that must be converted into numerical representations
- **Multi-label nature**: A single enzyme can adhere to multiple materials simultaneously
- **Missing labels**: Only ~30% of enzyme-material combinations were experimentally evaluated — the remaining ~70% are unknown

## Approaches

### Single-Label (per enzyme-material pair)

Each (enzyme, material) combination treated as an independent classification instance.

| Method | Description |
|--------|-------------|
| Edit Distance + k-NN | Sequence similarity-based classification |
| MiniROCKET | Efficient time series transformer using physicochemical properties and One-Hot Encoding |
| BOSS | Symbolic representation-based model |

### Multi-Label (all materials per enzyme simultaneously)

All material surfaces evaluated jointly for each enzyme, accounting for missing labels.

| Method | Description |
|--------|-------------|
| RakEL | Random k-labelsets baseline |
| Classifier Chains | Sequential multi-label baseline |
| Iterative Pseudo-Labeling | Infers missing labels iteratively using model's own predictions |
| MLML | Integrates enzyme-enzyme and material-material similarity relations |

## Results

- **Single-label** (Edit Distance, MiniROCKET): best quantitative results when pair-level data is available — **>60% weighted accuracy**
- **Multi-label baselines** (RakEL, Classifier Chains): tend to systematically predict no adhesion, failing to detect positives
- **Iterative Pseudo-Labeling**: most robust under missing labels — **F1 macro = 0.509**, better balance between positive and negative adhesion cases
- **Conclusion**: Adapting the ML model to the noisy, partially observed nature of lab data is critical. Pseudo-labeling offers the most realistic and practical solution for real-world deployment

## Tech Stack

- Python · scikit-learn · sktime
- MiniROCKET · BOSS · MLML
- Enzyme sequence featurization (physicochemical properties, One-Hot Encoding)

## Context

Developed in collaboration with **CIC biomaGUNE**, a research center focused on nanoscience and biomaterials. The dataset consists of experimental enzyme-material adhesion measurements across multiple surface types.
