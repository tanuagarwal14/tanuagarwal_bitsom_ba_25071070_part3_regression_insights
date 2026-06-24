# Task 8: Model Equations

## Simple Regression Model 1

**Dependent Variable:** monthly_sales

**Independent Variable:** marketing_spend

### Regression Equation

Monthly Sales = 560777.35 + (2.13 × Marketing Spend)

### Interpretation

The model shows a positive relationship between marketing spend and monthly sales. On average, increasing marketing spend is associated with higher sales. The variable is statistically significant, but the model explains only a small portion of the variation in sales (R² = 0.167).

---

## Simple Regression Model 2

**Dependent Variable:** monthly_sales

**Independent Variable:** footfall

### Regression Equation

Monthly Sales = 446410.58 + (35.68 × Footfall)

### Interpretation

The model shows that stores with higher customer footfall generally achieve higher monthly sales. This model explains a much larger proportion of the variation in sales (R² = 0.736), making footfall a stronger predictor than marketing spend.

---

## Multiple Regression Model

### Regression Equation

Monthly Sales = 146249.80 − (22957.90 × High Street) − (11306.63 × Mall) − (39654.57 × Residential) + (1.18 × Marketing Spend) + (33.68 × Footfall) + (3062.93 × Inventory Availability)

### Coefficient Explanation

* **Marketing Spend:** A higher marketing spend is associated with higher monthly sales while keeping the other variables constant.
* **Footfall:** Stores with more customer visits are expected to generate higher monthly sales.
* **Inventory Availability:** Better inventory availability is associated with higher monthly sales.
* **High Street:** High Street stores are expected to have lower monthly sales than Airport stores after accounting for the other variables.
* **Mall:** The Mall coefficient is negative, but it is not statistically significant and should be interpreted with caution.
* **Residential:** Residential stores are expected to have lower monthly sales than Airport stores after accounting for the other variables.

---

## Dummy Variable Approach

The categorical variable **store_type** was converted into dummy variables before running the multiple regression model.

The following dummy variables were created:

* high_street
* mall
* residential

The **Airport** store type was used as the reference category and was not included as a dummy variable. This allows the effect of the other store types to be compared against Airport stores while avoiding the dummy variable trap.

---

## Final Model Selected

The **Multiple Regression Model** was selected as the final model.

### Reason for Selection

The multiple regression model performed better than both simple regression models because it explained the highest proportion of variation in monthly sales (R² = 0.820). It also included multiple business factors instead of relying on only one variable, making it more useful for business decision-making. Although the Mall dummy variable was not statistically significant, the overall model provided the strongest explanation of monthly sales.
