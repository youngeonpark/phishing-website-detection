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
- Binary classification: phishing (-1) or legitimate (+1)
- Group-based training, validation, and test split (approximately 60/20/20)

The dataset is retrieved directly from the UCI Machine Learning Repository using the `ucimlrepo` Python package. No manual dataset download is required.

## Models
- Logistic Regression
- Decision Trees (maximum depths of 2, 7, 10, 15, and unlimited)
- Multilayer Perceptrons (hidden layer architectures of (8,), (32,), (32, 16), and (64, 32))

## Experiments
- Baseline classification performance
- Feature sensitivity analysis
- Feature ablation analysis
- Held-out test evaluation

All final experiments were conducted across five random seeds (42–46), using phishing recall as the primary evaluation metric. Accuracy, precision, and F1-score were used as secondary evaluation metrics.

## Dependencies
- Python 3
- NumPy
- pandas
- `scikit-learn`
- `Matplotlib`
- `ucimlrepo`
- Jupyter Notebook

Install the required packages using:
```
pip install numpy pandas scikit-learn matplotlib ucimlrepo notebook nbconvert
```
## Repository Contents
- `phishing_detection.ipynb`: Complete preprocessing, model training, experimental methodology, evaluation, and results. _Daniel Rhee and Young Eon Park are responsible for this file._
- `README.md `: Project documentation and reproduction instructions. _Young Eon Park is responsible for this file._

## How to Run
### Option 1: Google Colab
1. Open phishing_detection.ipynb in Google Colab.
2. Install any required dependencies using the installation command above if they are not already installed.
3. Select **Runtime → Run all.**

_The notebook automatically retrieves the dataset, preprocesses the data, trains the models, conducts the feature manipulation and ablation experiments, and generates the results._

### Option 2: Local Execution
Clone the repository:
```
git clone https://github.com/youngeonpark/phishing-website-detection.git
cd phishing-website-detection
```
Install the dependencies:
```
pip install numpy pandas scikit-learn matplotlib ucimlrepo notebook nbconvert
```
Execute the entire notebook:
```
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 phishing_detection.ipynb
```
Alternatively, launch Jupyter Notebook:
```
jupyter notebook phishing_detection.ipynb
```
Run all cells sequentially to reproduce the main experimental results.

## Dataset Source
https://archive.ics.uci.edu/dataset/327/phishing+websites
