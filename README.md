E-Commerce Customer Behavior Prediction
📌 Project Overview

This project implements a Linear Regression model to predict the Yearly Amount Spent by customers of an e-commerce clothing store. The goal is to help the company decide whether to focus their efforts on their mobile app or their website based on customer behavior and membership length.

The system analyzes customer data, including:

    Average session length with a stylist.

    Time spent on the mobile app and website.

    Length of membership with the store.

📊 Dataset Description

The dataset consists of customer information from a clothing store that offers in-person styling sessions. After the sessions, customers order clothes via a mobile app or website.
Feature	Description
Avg. Session Length	Average session of in-store advice sessions.
Time on App	Average time spent on the mobile application in minutes.
Time on Website	Average time spent on the website in minutes.
Length of Membership	How many years the customer has been a member.
Yearly Amount Spent	The target variable (Amount in USD).
🛠️ Technical Stack

    Language: Python

    Libraries:

        Pandas for data manipulation.

        NumPy for numerical operations.

        Matplotlib & Seaborn for data visualization (EDA).

        Scikit-Learn for model building and evaluation.

🚀 Key Features

    Exploratory Data Analysis (EDA): Visualizing correlations using Seaborn Jointplots and Pairplots.

    Linear Regression Model: Training a multiple linear regression model using a 70/30 train-test split.

    Model Evaluation: Calculating performance metrics:

        Mean Absolute Error (MAE)

        Mean Squared Error (MSE)

        Root Mean Squared Error (RMSE)

    Residual Analysis: Checking for normal distribution of residuals to validate model assumptions.

📈 Results & Conclusion

The model identified that Length of Membership and Time on App are the most significant factors in predicting yearly spend.

    Insight: One unit increase in Membership Length correlates to approximately $61 increase in yearly spend.

    Recommendation: The company should likely focus more on their mobile app experience as it has a much higher correlation with revenue compared to the website.

⚙️ How to Run

    Clone the repository:
    Bash

    git clone https://github.com/your-username/ecommerce-linear-regression.git

    Install dependencies:
    Bash

    pip install pandas seaborn scikit-learn matplotlib

    Run the Jupyter Notebook or Python script:
    Bash

    jupyter notebook linear_regression_project.ipynb
