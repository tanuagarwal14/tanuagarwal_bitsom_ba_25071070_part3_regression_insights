# Part 3: Regression-Based Business Insights & Model Interpretation

## Business Problem Summary

A retail chain wants to identify the factors that are most strongly associated with monthly sales across its stores. The objective is to use regression analysis to understand which business variables influence sales and provide recommendations to support business decisions.

---

## Dataset Description

The dataset contains monthly store-level business data, including sales, marketing, inventory, staffing, customer ratings, store characteristics, and other operational variables.

The dataset includes the following variables:

* store_id
* month
* region
* store_type
* marketing_spend
* footfall
* avg_discount_pct
* staff_count
* inventory_availability_pct
* competitor_distance_km
* holiday_flag
* customer_rating
* monthly_sales
* monthly_profit

---

## Dependent Variable

**monthly_sales**

This is the target variable that will be predicted using regression analysis.

---

## Potential Independent Variables

* marketing_spend
* footfall
* avg_discount_pct
* staff_count
* inventory_availability_pct
* competitor_distance_km
* holiday_flag
* customer_rating
* region
* store_type

---

## Numerical Variables

* marketing_spend
* footfall
* avg_discount_pct
* staff_count
* inventory_availability_pct
* competitor_distance_km
* customer_rating
* monthly_sales
* monthly_profit

---

## Categorical Variables

* region
* store_type

---

## Variables That May Need Cleaning or Transformation

* Missing values
* Duplicate records
* Outliers in numerical variables
* Dummy variables will be created for the categorical variables used in the regression model.

---

## Variables That May Not Be Useful for Regression

* **store_id** (used only as a unique identifier)
* **monthly_profit** (not used because the objective is to explain monthly sales)
* **month** (not included in the regression model because the analysis focuses on business drivers rather than seasonal effects)
