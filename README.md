# Phishing Website Detection: Model Complexity and Robustness

## Authors
- Young Eon Park
- Daniel Rhee

## Project Overview

This project investigates how manipulated website feature modifications affect the performance of machine learning models in detecting phishing websites across varying levels of model complexity.

## Research Question
How does the manipulation of website features influence the performance of detecting phishing websites across varying model complexity?

## Dataset
UCI Phishing Websites Dataset
- 11,055 observations
- 30 pre-extracted features
- Binary classification: phishing or legitimate

## Models
- Logistic Regression
- Decision Trees
- Multilayer Perceptrons (MLPs)

## Experiments
- Baseline classification performance
- Feature sensitivity analysis
- Feature ablation analysis
- Held-out test evaluation

All final experiments were conducted across five random seeds, with using phishing recall as the primary evaluation metric.

## Repository Contents
- `phishing_detection.ipynb`: Complete preprocessing, model training, experimental methodology, evaluation, and results.

## How to Run
Open the notebook in Google Colab and select Runtime → Run all.

## Dataset Source
https://archive.ics.uci.edu/dataset/327/phishing+websites
