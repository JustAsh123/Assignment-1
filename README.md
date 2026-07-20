## Objective 
Medical Insurance Cost Prediction using Multiple Linear
Regression

## Dataset Link : 
https://www.kaggle.com/datasets/mirichoi0218/insurance

## Libraries Used : 
- pandas
- numpy
- matplotlib
- sklearn

## Methodology :
1. **Data Preprocessing & Categorical Encoding**:
   - Applied **Label Encoding** for binary categorical variables (`sex` and `smoker`).
   - Applied **One-Hot Encoding** for the multi-class nominal variable (`region`).
2. **Dataset Splitting**: Partitioned the dataset into **80% Training** and **20% Testing** sets (`random_state=0`).
3. **Feature Scaling**: Standardized numerical features using `StandardScaler` to normalize feature distributions.
4. **Model Training**: Trained a **Multiple Linear Regression** model on the scaled training set.
5. **Model Evaluation**: Evaluated model performance on the test set using **MAE**, **MSE**, **R² Score**, and an **Actual vs. Predicted** scatter plot.

## Results

The Multiple Linear Regression model successfully predicts medical insurance charges, achieving the following scores : 

Mean Absolute Error (MAE): 3933.27
Mean Squared Error (MSE): 31827950.23
R² Score: 0.8000

![Scatterplot of Actual vs Predicted Insurance Charges](output.png)

## Conclusion

Key findings reveal that **smoking status** is by far the single most influential factor driving insurance costs, followed by **age** and **Body Mass Index (BMI)**. In contrast, **gender** and **geographical region** demonstrate minimal impact on the final insurance charges.

However, a major limitation of Linear Regression in this application is its assumption of strictly additive, linear relationships.

In reality, insurance data exhibits significant non-linear interactions, particularly between **smoking status** and **high BMI**, where medical risks and insurance charges increase disproportionately rather than simply adding together.

As a result, the linear model underperforms when predicting high-cost outliers and tends to oversimplify the complex relationships between different health risk factors.

Advanced non-linear models, such as **Random Forest Regression** or **Polynomial Regression**, are better suited to capture these interactions and can potentially provide more accurate predictions for complex insurance data.