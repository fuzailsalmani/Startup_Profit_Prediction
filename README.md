# Startup Profit Prediction using Multiple Linear Regression

Predicting the yearly profit of a startup from its spending, team size and city.

## Business Problem
An investor wants to know which startup is likely to earn more profit before investing money.
This project builds a Multiple Linear Regression model to predict profit and explains which factors matter most.

## Dataset
A **synthetic dataset of 1,000 startups** created with Python (NumPy and Pandas). Profit is generated from a hidden formula plus random noise, so the data behaves like real business data and we can check how close the model gets to the truth.

| Column | Meaning |
|---|---|
| `rd_spend` | Money spent on Research & Development |
| `marketing_spend` | Money spent on marketing and ads |
| `admin_cost` | Daily running costs (rent, office, salaries) |
| `employees` | Number of employees |
| `city` | Mumbai, Bengaluru or Delhi |
| `profit` | Yearly profit (target) |

## Project Steps
1. Defined the business problem
2. Created the synthetic dataset
3. Exploratory Data Analysis (EDA)
4. Data cleaning and One-Hot Encoding
5. Train/Test split (80% / 20%)
6. Trained the Multiple Linear Regression model
7. Evaluated the model (R², MAE, RMSE)
8. Checked the regression assumptions
9. Predicted the profit of a new startup
10. 5-Fold Cross-Validation

## Key EDA Insights
- No missing values and no duplicate rows.
- `rd_spend` has the strongest link with profit (correlation 0.87), then `marketing_spend` (0.42).
- Features are independent of each other, so there is no multicollinearity.

![Correlation Heatmap](images/correlation_heatmap.png) |
![R&D Spend vs Profit](images/R&D_spend_vs_profit.png) |

## Model Results

| Metric | Value |
|---|---|
| R² (test set) | 0.9525 |
| MAE | ₹6,509.74 |
| RMSE | ₹7,888.69 |
| 5-Fold CV average R² | 0.958 (std 0.005) |
| 5-Fold CV average MAE | ₹6,307.21 |

### What the model learned

| Feature | Coefficient | Meaning |
|---|---|---|
| `rd_spend` | 0.8194 | ₹1 more on R&D adds about ₹0.82 profit |
| `marketing_spend` | 0.1507 | ₹1 more on marketing adds about ₹0.15 profit |
| `admin_cost` | -0.0462 | ₹1 more on admin cost reduces profit by about ₹0.05 |
| `employees` | 145.15 | Each extra employee adds about ₹145 profit |
| `city_Delhi` | -10,945.55 | Delhi earns about ₹10,946 less than Bengaluru |
| `city_Mumbai` | -3,312.85 | Mumbai earns about ₹3,313 less than Bengaluru |

The learned coefficients are very close to the true values used to create the data.

## Assumption Checks
Linearity, normal residuals, constant variance and no multicollinearity (all VIF values below 1.4) were checked, and all are satisfied.

![Assumption Checks](images/assumption_checks.png)

## Business Insights
- Startups that invest more in **R&D** earn the most extra profit per rupee spent.
- High admin spending does not bring returns.
- Bengaluru startups earn slightly more than Mumbai and Delhi startups.

## Limitations
- The data is synthetic, so real-world data would be messier.
- Only 5 features are used. Real profit also depends on market size, competition and team quality.
- Linear regression captures only straight-line relationships.

## Next Steps
Ridge and Lasso regression, Random Forest comparison, and testing on a real startup dataset.

## Tools Used
Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, Statsmodels, Jupyter Notebook

## How to Run
```bash
git clone https://github.com/fuzailsalmani/Startup_Profit_Prediction.git
cd Startup_Profit_Prediction
pip install -r requirements.txt
jupyter notebook notebooks/Startup_Profit_Prediction.ipynb
```

## Author
**Mohd Fuzail Salmani** | [LinkedIn] - https://www.linkedin.com/in/fuzailsalmani
