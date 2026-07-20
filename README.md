The Multiple Linear Regression model successfully predicts medical insurance charges, achieving an **R² score of 0.8000** and a **Mean Absolute Error (MAE) of 3,930.33**.

Key findings reveal that **smoking status** is by far the single most influential factor driving insurance costs, followed by **age** and **Body Mass Index (BMI)**. In contrast, **gender** and **geographical region** demonstrate minimal impact on the final insurance charges.

However, a major limitation of Linear Regression in this application is its assumption of strictly additive, linear relationships.

In reality, insurance data exhibits significant non-linear interactions, particularly between **smoking status** and **high BMI**, where medical risks and insurance charges increase disproportionately rather than simply adding together.

As a result, the linear model underperforms when predicting high-cost outliers and tends to oversimplify the complex relationships between different health risk factors.

Advanced non-linear models, such as **Random Forest Regression** or **Polynomial Regression**, are better suited to capture these interactions and can potentially provide more accurate predictions for complex insurance data.