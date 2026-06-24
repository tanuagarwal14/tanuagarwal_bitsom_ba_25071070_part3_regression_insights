# Task 6: Model Comparison

## Model 1: Simple Regression (Marketing Spend)

**Dependent Variable:** monthly_sales

**Independent Variable:** marketing_spend

**R-squared:** 0.167

The model explains about 16.7% of the variation in monthly sales. Marketing spend has a statistically significant positive relationship with monthly sales, but the model explains only a small portion of sales performance.

**Business Usefulness**

This model is useful for understanding the impact of marketing spend on sales. However, sales are influenced by many other factors, so marketing spend alone is not enough for decision-making.

**Limitations**

The model considers only one independent variable and does not account for customer traffic, inventory, or store characteristics.

---

## Model 2: Simple Regression (Footfall)

**Dependent Variable:** monthly_sales

**Independent Variable:** footfall

**R-squared:** 0.736

The model explains about 73.6% of the variation in monthly sales. Footfall has a statistically significant positive relationship with monthly sales and is a much stronger predictor than marketing spend.

**Business Usefulness**

This model provides a much better understanding of sales performance because customer traffic is closely related to sales.

**Limitations**

Although the model performs well, it still ignores other important business factors such as inventory availability and store type.

---

## Model 3: Multiple Regression

**Dependent Variable:** monthly_sales

**Independent Variables**

- marketing_spend
- footfall
- inventory_availability_pct
- high_street
- mall
- residential

**R-squared:** 0.820

The multiple regression model explains about 82.0% of the variation in monthly sales, making it the strongest model among the three.

Marketing spend, footfall, inventory availability, high_street, and residential were statistically significant. The mall variable was not statistically significant and should be interpreted with caution.

**Business Usefulness**

This model provides the most complete view of the factors associated with monthly sales because it considers multiple business variables at the same time.

**Limitations**

Regression identifies relationships between variables but does not prove that one variable directly causes changes in sales. Other business factors that are not included in the model may also influence sales.

---

## Overall Comparison

Among the three models, the multiple regression model performed the best because it had the highest R-squared value (0.820) and included multiple significant predictors. While the simple regression models help explain the individual impact of marketing spend and footfall, the multiple regression model provides a more complete explanation of monthly sales and is the most useful model for business decision-making.