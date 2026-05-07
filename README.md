# SeoulBikeData-Prediction-Regression-Model


##  By Detect Lung Cancer Using Patient's Data

This project applies **data science and machine learning** techniques to predict rent bike count outcomes based on diagnostic and treatment data.
It includes **EDA, preprocessing, outlier handling, feature encoding, model training, and evaluation** using multiple algorithms.

---

###  Project Workflow

1. **Data Preprocessing**

   * Missing value handling using `SimpleImputer`
   * Outlier capping with the **IQR method**
   * Label/One-Hot Encoding of categorical variables
   * Class balancing using undersampling / SMOTE

2. **Exploratory Data Analysis (EDA)**

   * Statistical summary
   * Visualizations (class balance, boxplots, histograms, correlation heatmap, etc.)

3. **Model Building**

   * Trained multiple models:

    * Logistic Regression
    * DecisionTreeRegresso
    * RandomForestRegressor

4. **Evaluation Metrics**

   * Mean_squared_error, r2_score, Mean_absolute_error
   * ROC curve visualization

---

###  Technical Stack

* **Python**
* **Pandas, NumPy, Scikit-learn, Seaborn, Matplotlib**
* **XGBoost (optional)**
* **Jupyter Notebook**



### 📁 Files

| File                              | Description                                         |
| --------------------------------------------------------------------------------------- |
| `SeoulBikeData.csv`               | Patient diagnosis dataset                           |
| `SeoulBikeData_Regression.ipynb`  | Main notebook with EDA, model building & evaluation |                        
| `README.md`                       | Project overview                                    |



### Key Insights

* The dataset required extensive preprocessing and balancing due to class imbalance.
* Tree-based models (LinearRegression, DecisionTreeRegressor, RandomForestRegressor) performed best.
* The workflow ensures full reproducibility and scalability for reental cike count prediction use cases.

---
