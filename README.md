🏠 House Price Prediction using Linear Regression

This project is a simple **Machine Learning model for predicting house prices** using the **Linear Regression algorithm** in Python.

The main objective of this project is to understand the basic workflow of a machine learning project, including data preprocessing, feature selection, model training, prediction, and evaluation.

---

📌 Project Overview

The model predicts the price of a house based on several important features such as:

- Area  
- Number of Bedrooms  
- Number of Bathrooms  
- Number of Stories  
- Parking Availability  
- Main Road Access  
- Guest Room Availability  
- Basement  
- Air Conditioning  
- Preferred Area  

These features help the model learn the relationship between property characteristics and house prices.

---

🧠 Algorithm Used

 Linear Regression

Linear Regression is a fundamental supervised machine learning algorithm used to model the relationship between independent variables (features) and a dependent variable (house price).

It serves as a **baseline model** to understand how different factors influence housing prices.

---

🛠 Tech Stack

The project is implemented using the following technologies and libraries:

- **Python**
- **Pandas** – for data manipulation  
- **NumPy** – for numerical computations  
- **Matplotlib** – for data visualization  
- **Scikit-learn** – for building and evaluating the machine learning model  

---

📂 Dataset

- **File:** `Housing.csv`  
- The dataset contains both **numerical** and **categorical** variables related to house features.
- Categorical variables (such as yes/no values) were converted into **numerical form (1/0)** before training the model.

---

⚙️ Steps Performed

The following steps were performed in the project:

1. Loaded the dataset using Pandas  
2. Performed data cleaning and preprocessing  
3. Converted categorical variables into numerical values  
4. Selected important features for training  
5. Split the dataset into **training and testing sets**  
6. Trained a **Linear Regression model** using Scikit-learn  
7. Evaluated the model using the **R² Score**  
8. Visualized **Actual vs Predicted house prices**

---

📊 Model Evaluation

- **Evaluation Metric:** R² Score  

The Linear Regression model achieved **moderate prediction accuracy**, which is expected because real-world housing prices often depend on complex and sometimes non-linear relationships.

---

📈 Visualization

The project includes an **Actual vs Predicted Price plot**.

- Each point represents a house price prediction.  
- Points closer to the diagonal line indicate **better prediction accuracy**.

---

🚀 How to Run the Project

Install the required Python libraries using the following command:

```bash
