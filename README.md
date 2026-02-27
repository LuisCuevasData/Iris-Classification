# Iris-Classification
Decision tree classification on the Iris dataset using Python (scikit-learn) with EDA, visualizations, and model evaluation.

## Contents
- `IrisClassification.ipynb` — Jupyter Notebook version (recommended)
- `IN400_Unit3.py` — Python script version (VS Code runnable)

## Requirements
- Python 3.x
- pandas
- matplotlib
- seaborn
- scikit-learn

## Key Findings / Conclusions
- The Decision Tree classifier achieved **96.67% test accuracy (29/30 correct)** on the Iris dataset, showing strong predictive performance from the four flower measurements.
- The model achieved **100% training accuracy**, which suggests the tree can fit the training data perfectly and highlights the importance of validating performance on unseen data.
- The **setosa** class was classified perfectly (precision/recall = **1.00/1.00**). Any remaining error tends to occur between **versicolor** and **virginica**, which have more overlapping feature ranges.
- Future improvements would include **cross-validation** and tuning tree complexity (e.g., `max_depth`, `min_samples_leaf`) to reduce potential overfitting and provide a more stable estimate of generalization performance.
