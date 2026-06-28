Sales Performance Regression Analysis

1. Business Problem
Leadership aims to understand drivers of store-level monthly sales to optimize:
- Marketing spend
- Inventory
- Discounting
- Staffing decisions

2. Dataset Description
The dataset contains store-level monthly operational and financial data including:
- Footfall
- Marketing spend
- Inventory availability
- Discounts
- Customer rating
- Sales and profit

3. Variables

Dependent Variable:
- monthly_sales

Independent Variables:
- marketing_spend
- footfall
- avg_discount_pct
- inventory_availability_pct
- staff_count
- customer_rating
- competitor_distance
- holiday_flag
- region
- store_type

4. Data Types

Numerical:
- marketing_spend, footfall, discount %, inventory %, staff_count, rating

Categorical:
- region
- store_type

5. Data Preparation
- Converted categorical variables into dummy variables
- Handled missing/invalid numeric data
- Avoided multicollinearity

6. Regression Approach
- Simple regressions for individual driver analysis
- Multiple regression for combined effect

7. Dummy Variable Strategy
- Region converted into dummy variables
- Reference category: East

8. Model Comparison Summary
- Footfall shows strongest explanatory power
- Inventory availability is significant operational factor
- Marketing spend shows moderate effect

9. Final Model Selected
Multiple regression model including:
- marketing_spend
- footfall
- inventory_availability_pct
- region dummies

10. Business Recommendation
- Prioritize footfall generation
- Ensure high inventory availability
- Optimize marketing efficiency

11. Assumptions & Limitations
- Linear relationship assumed
- No interaction terms included
- Does not prove causation
- Possible omitted variables

12. Screenshots Included
- Simple regression output
- Multiple regression output
- Residual analysis
- Model comparison
