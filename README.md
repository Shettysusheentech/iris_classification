# iris_classification
iris classification 
1. **Import Libraries**  
   The script begins by importing essential libraries for data manipulation (`numpy`, `pandas`), visualization (`seaborn`, `matplotlib`), and machine learning (`scikit-learn`).

2. **Load the Iris Dataset**  
   It loads the built-in Iris dataset using `load_iris()` from `sklearn.datasets`.

3. **Prepare Features and Labels**  
   - `x`: A DataFrame containing the four feature columns (sepal and petal measurements).
   - `y`: A Series containing the target labels (species), which are mapped from numeric values to string names using `species_map`.

4. **Combine Features and Labels**  
   A new DataFrame `df` is created by concatenating `x` and `y`, making it easier to visualize and analyze.

5. **Visualize Feature Relationships**  
   - A **pairplot** is generated using `seaborn` to show scatter plots between all feature pairs, colored by species.
   - A **heatmap** is plotted to show the correlation between features.

6. **Split Data into Training and Testing Sets**  
   The dataset is split into training and testing subsets using `train_test_split`, with 20% reserved for testing.

7. **Standardize the Features**  
   - A `StandardScaler` is used to normalize the feature values.
   - Both training and testing data are scaled to have zero mean and unit variance.

8. **Train a Logistic Regression Model**  
   A `LogisticRegression` model is instantiated and trained on the scaled training data.

9. **Make Predictions and Evaluate**  
   - Predictions are made on the test set.
   - A **confusion matrix**, **classification report**, and **accuracy score** are printed to evaluate model performance.
