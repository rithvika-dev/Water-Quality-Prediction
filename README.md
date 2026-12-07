# Water Quality Prediction and Analysis Using Machine Learning

## Project Overview

This project uses machine learning techniques to analyze water quality parameters and predict whether a water sample is potable (suitable for drinking) or non-potable.

Three classification algorithms are implemented and compared:
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

The project demonstrates data preprocessing, exploratory data analysis, model training, evaluation, and prediction.

## Problem Statement

Water quality is an important factor in public health. This project explores how machine learning can analyze different water-quality parameters and help predict water potability.

## Dataset Description

The dataset contains 3,276 water samples and the following nine input features:

| Feature | Description |
|---|---|
| pH | Acidity or alkalinity |
| Hardness | Water hardness |
| Solids | Total dissolved solids |
| Chloramines | Chloramine concentration |
| Sulfate | Sulfate concentration |
| Conductivity | Electrical conductivity |
| Organic_carbon | Organic carbon content |
| Trihalomethanes | Trihalomethane concentration |
| Turbidity | Water clarity |

**Target variable:** `Potability`

- `0` – Non-potable
- `1` – Potable

## Technologies Used

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib
- Machine Learning Classification Algorithms

## Project Workflow

1. Dataset loading and exploration
2. Data quality assessment
3. Exploratory Data Analysis (EDA)
4. Missing-value handling using median imputation
5. Feature scaling where required
6. Training three classification models
7. Model evaluation using accuracy, precision, recall, and F1-score
8. Confusion matrix analysis
9. Feature importance analysis
10. Prediction on a new water sample
11. Model comparison and saving trained models

## Repository Structure

```text
Water-Quality-Prediction/
│
├── Water_Quality_Prediction_Analysis.ipynb
├── water_potability.csv
├── saved_models.zip
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Upload `water_potability.csv` when prompted by the notebook.
4. Run the notebook cells sequentially.
5. Explore the visualizations, evaluation metrics, and sample predictions.

## Model Evaluation

The three models are evaluated and compared using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrices

Refer to the Jupyter Notebook for the actual evaluation results and model comparison.

## Future Scope

- Integrating real-time water-quality sensor data.
- Expanding the dataset with additional water-quality parameters.
- Developing a web-based water-quality prediction application.
- Exploring advanced machine learning and deep learning techniques.

## Limitations and Disclaimer

This project is developed for educational and analytical purposes. Machine learning predictions do not guarantee drinking-water safety. Actual water potability must be confirmed through appropriate laboratory testing and applicable drinking-water standards.

## Author

**Rithvika J**

B.Tech – Computer Science and Engineering

Anurag University

---

*Developed as part of the VOIS Major Project – 2026–2027.*
