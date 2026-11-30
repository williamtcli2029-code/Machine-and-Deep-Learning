# Kaggle Intro to ML Summary

## 1. Data Exploration & Cleaning (`pandas`)
* **Inspect data:** `df.describe()` (summary stats), `df.columns` (column names), `df.index` (row labels).
* **Drop missing rows:** `df.dropna(axis=0)` drops rows containing missing values (`axis=0` = vertical/rows).
* **Select features:** Define a list of column names first, then pass it to the DataFrame:
  ```python
  features = ['feature_1', 'feature_2']
  X = df[features]
  ```

---

## 2. Scikit-Learn Modeling Workflow
1. **Define:** Choose model type and parameters (e.g., `DecisionTreeRegressor(random_state=0)`).
2. **Fit:** Capture patterns from training data (`model.fit(train_X, train_y)`).
3. **Predict:** Generate predictions as a 1D array (`preds = model.predict(val_X)`).
4. **Evaluate:** Measure prediction accuracy on unseen data.

---

## 3. Model Validation & MAE
* **Train/Validation Split:** Hold out unseen validation data to test real-world performance (`random_state` ensures reproducible splits):
  ```python
  from sklearn.model_selection import train_test_split
  train_X, val_X, train_y, val_y = train_test_split(X, y, random_state=0)
  ```
* **Mean Absolute Error (MAE):** Average absolute difference between actual and predicted values:
  $$\text{MAE} = \frac{1}{n} \sum |y - \hat{y}|$$
  ```python
  from sklearn.metrics import mean_absolute_error
  mae = mean_absolute_error(val_y, preds)
  ```

---

## 4. Underfitting vs. Overfitting
* **Underfitting (Tree too shallow):** Fails to capture key patterns; high error on **both** training and validation data.
* **Overfitting (Tree too deep):** Memorizes spurious noise; very low error on training data, high error on validation data.
* **Tuning (`max_leaf_nodes`):** Limits the maximum number of leaf "baskets" in a tree to balance underfitting and overfitting.

---

## 5. Random Forests
* **How it works:** Combines many decision trees and averages their predictions for better accuracy and stability out of the box.
* **Code:**
  ```python
  from sklearn.ensemble import RandomForestRegressor
  forest_model = RandomForestRegressor(random_state=1)
  forest_model.fit(train_X, train_y)
  preds = forest_model.predict(val_X)
  ```
