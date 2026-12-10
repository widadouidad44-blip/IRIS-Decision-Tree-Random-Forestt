
# Decision Analysis: Iris Classification with Decision Tree & Random Forest

## 📌 Project Overview
This project applies supervised machine learning classification algorithms—**Decision Tree** and **Random Forest**—to the **Iris dataset** to classify iris flower species based on sepal and petal measurements. It compares model performance on unseen test data and provides visual insights into decision splits and feature importance.

## 📂 Dataset
* **Iris Dataset:** A classic classification dataset containing 150 samples across three iris species (*setosa*, *versicolor*, and *virginica*) with four numerical features:
  * Sepal length
  * Sepal width
  * Petal length
  * Petal width

## 🛠️ Technologies & Libraries Used
* **Python 3**
* **Google Colab** (Execution Environment)
* **Pandas** (Data handling and tabular inspection)
* **Scikit-learn** (Dataset loading, train-test split, Decision Tree & Random Forest models, and evaluation metrics)
* **Matplotlib** (Decision tree visualization and feature importance plotting)

## ⚙️ Workflow & Methodology
1. **Data Loading & Preparation:** Loading the Iris dataset and separating input features (`X`) from the target species label (`y`).
2. **Train-Test Split:** Splitting the data into **80% training** and **20% testing** sets to evaluate how well each model generalizes to unseen samples.
3. **Model Training:**
   * **Decision Tree Classifier:** Trained to partition the feature space using interpretable decision rules.
   * **Random Forest Classifier:** Trained as an ensemble of decision trees to improve stability and classification accuracy.
4. **Evaluation & Visualization:** Evaluating both models with Accuracy Score, Confusion Matrix, and Classification Report, along with plotting the decision tree and feature importance chart.

## 📊 Key Takeaways
* **Decision Tree** offers clear visual rules showing how features such as petal length and petal width separate the flower classes.
* **Random Forest** combines multiple trees to deliver strong, reliable classification performance.
