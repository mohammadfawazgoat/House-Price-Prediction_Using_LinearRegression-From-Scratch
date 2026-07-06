# 🏡 House Price Prediction using Linear Regression from Scratch

A clean, minimalist implementation of **Multiple Linear Regression built completely from scratch** using NumPy and Pandas. This project demonstrates the core mathematical mechanics of machine learning—such as Gradient Descent and Feature Scaling—without relying on high-level libraries like Scikit-learn for model training.

---

## 🚀 Features & Implementation Details

*   **From-Scratch Implementation:** Built the entire Linear Regression model, cost function, and gradient descent optimization using vectorized operations.
*   **Feature Scaling:** Implemented z-score normalization to ensure faster and more stable gradient descent convergence.
*   **Vectorization:** Leveraged matrix multiplication via NumPy to handle multi-feature computations efficiently.
*   **Evaluation:** Evaluated the final model performance using the R² (Coefficient of Determination) metric.

---

## 📊 Results

The model achieves a solid baseline performance on the dataset:
*   **$R^2$ Score:** `0.63`

---

## 🛠️ Tech Stack & Dependencies

*   **Languages:** Python
*   **Core Math & Data:** NumPy, Pandas
*   **Visualization:** Matplotlib
*   **Helper Tools (Preprocessing/Evaluation Utilities):** Scikit-learn (`StandardScaler`, `train_test_split`, `r2_score`)

---

## 📂 Project Structure

```text
House-Price-Prediction/
│── House Price Prediction.ipynb   # Main Jupyter Notebook with code & analysis
│── README.md                      # Project documentation
└── requirements.txt               # List of project dependencies
