# Python KNN Assignment

K-Nearest Neighbors machine learning assignment in Python (M3).

Part of Harbour.Space University master's program.

**Built:** 2022 (Harbour.Space University - M3)

---

## What This Assignment Covers

This assignment focuses on **KNN (K-Nearest Neighbors) Classification**, a fundamental supervised machine learning algorithm. Topics include:

- Loading and exploring a dataset with `pandas`
- Preprocessing and splitting data for training/testing
- Training a KNN classifier using `scikit-learn`
- Evaluating model accuracy (accuracy score, confusion matrix)
- Visualizing results with `matplotlib` / `seaborn`
- Tuning the value of **K** for optimal performance

---

## What is KNN?

**K-Nearest Neighbors (KNN)** is a simple, non-parametric classification algorithm. It works by:

1. Taking a data point you want to classify
2. Finding the **K closest points** in the training set (using a distance metric like Euclidean distance)
3. Assigning the **majority class** among those K neighbors as the predicted label

KNN is intuitive and requires no training phase — it just memorizes the dataset and classifies at prediction time. The choice of **K** is the key hyperparameter: too small → noisy; too large → over-smoothed boundaries.

---

## Setup

### Prerequisites

- Python 3.8+
- pip

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run in Jupyter Notebook

```bash
jupyter notebook
```

Then open the `.ipynb` file from the `python-for-ds-assignment/` directory in your browser.

### Run as a Python Script (if applicable)

```bash
python python-for-ds-assignment/knn_assignment.py
```

---

## Project Structure

```
python-knn-assignment/
├── python-for-ds-assignment/   # Main assignment notebooks/scripts
├── requirements.txt            # Python dependencies
├── .gitignore
└── README.md
```

---

## Dependencies

| Package       | Purpose                              |
|---------------|--------------------------------------|
| numpy         | Numerical computing                  |
| pandas        | Data loading and manipulation        |
| scikit-learn  | KNN model, train/test split, metrics |
| matplotlib    | Plotting and visualization           |
| seaborn       | Statistical data visualization       |
| jupyter       | Interactive notebook environment     |
