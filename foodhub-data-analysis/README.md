# FoodHub: Food Delivery Data Analysis

Exploratory data analysis of 1,898 orders from FoodHub, a New York food aggregator app, to understand demand and turn it into business recommendations.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue) ![Type](https://img.shields.io/badge/Project-EDA-green)

## Business problem
FoodHub connects customers to many restaurants through one app and earns a commission on each order. The company wants to understand demand across restaurants and cuisines, and find ways to improve the business and the customer experience.

## Data
`data/foodhub_order.csv`: 1,898 orders and 9 columns (order and customer IDs, restaurant, cuisine, order cost, weekday or weekend, rating, food preparation time and delivery time).

## Approach
* Data quality checks and treatment of the "Not given" rating label as missing
* Univariate and multivariate EDA (distributions, cuisine and day comparisons, correlations)
* Answers to 17 business questions, including top restaurants, promotion eligibility, FoodHub's commission revenue and the share of slow orders
* A one tailed two sample z test comparing weekday and weekend delivery times

## Key findings
* **Demand is concentrated:** about 71% of orders arrive on weekends, and American, Japanese, Italian and Chinese food make up about 83% of orders.
* **Weekday delivery is the bottleneck:** weekday deliveries average about 28 minutes against about 22 on weekends (z test, p < 0.001), while food preparation time is the same on both.
* **Higher value orders carry the revenue:** orders above 20 USD are about 29% of volume but about 60% of FoodHub's roughly 6,166 USD commission.
* **Ratings are sparse:** about 39% of orders are unrated, and rated orders only range from 3 to 5.
* **Loyalty is thin:** about 65% of customers ordered only once.

![Orders by cuisine](images/cuisine.png)
![Top restaurants by order value](images/revenue.png)

## Recommendations
1. Fix weekday delivery first: review driver scheduling for weekday peaks and set an end to end time target.
2. Plan driver capacity around the weekend peak.
3. Grow average order value with bundles and free delivery thresholds just above 20 USD.
4. Collect more useful ratings with short post delivery prompts.
5. Build repeat business with vouchers and a tiered loyalty programme.

## How to run

**Locally**
```bash
git clone <this repository's URL>
cd <repository folder>
pip install -r requirements.txt
jupyter notebook FoodHub_Data_Analysis.ipynb
```

**Google Colab:** upload the notebook, then run the commented upload lines in the "Load the data" cell and choose the CSV file(s) from the `data` folder.

The notebook is saved with all outputs, so GitHub shows the full analysis without running anything.

## Repository structure
```
├── FoodHub_Data_Analysis.ipynb   # full analysis with outputs
├── data/foodhub_order.csv        # order data
├── images/                       # charts used in this README
└── requirements.txt
```

## Related project
A South African version of this project, with payday, township coverage and driver economics questions, lives in **foodhub-sa-food-delivery-analysis**.

## Data source
FoodHub case study dataset, as published in public GitHub repositories (for example Rajesh2015/FoodHub-Data-Analysis).

## Author
**Kekeletso Basholo**, Department of Mathematical Statistics and Actuarial Science, University of the Free State, Bloemfontein, South Africa.
