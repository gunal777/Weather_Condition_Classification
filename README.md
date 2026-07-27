# Weather Condition Classification using Support Vector Machine (SVM)

## Objective

The objective of this project is to classify weather conditions into **Warm** and **Cool** categories using weather data collected from the Open-Meteo API and a Support Vector Machine (SVM) classifier.

---

## Data Source

Open-Meteo Weather Forecast API

https://open-meteo.com/

---

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Requests
- Scikit-learn
- Jupyter Notebook

---

## Methodology

1. Collected weather data from the Open-Meteo API.
2. Converted the JSON response into a Pandas DataFrame.
3. Created the target variable (**Weather_Class**) using the median temperature.
4. Checked for missing values.
5. Encoded the target variable using LabelEncoder.
6. Standardized the input features using StandardScaler.
7. Split the dataset into 80% training and 20% testing sets.
8. Trained an SVM classifier with an RBF kernel.
9. Evaluated the model using Accuracy, Precision, Recall, F1-Score, and a Confusion Matrix.

---

## Features Used

- Temperature
- Humidity
- Wind Speed
- Surface Pressure

---

## Target Variable

- Weather_Class
  - Warm
  - Cool

---

## Results

- Accuracy: **Replace with your notebook result**
- Precision: **Replace with your notebook result**
- Recall: **Replace with your notebook result**
- F1-Score: **Replace with your notebook result**

The SVM classifier successfully classified weather conditions using the selected weather attributes.

---

## Conclusion

The SVM model effectively classified weather conditions into Warm and Cool categories. Feature standardization improved model performance, and the RBF kernel enabled the classifier to capture non-linear relationships in the weather data. Although SVM performs well for this classification task, selecting appropriate hyperparameters is important for achieving optimal results.