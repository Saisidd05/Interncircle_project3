# InternCircle Project 03 – Customer Churn / Sales Trend Analysis

## Overview
This project analyses a simulated e-commerce orders dataset to identify monthly revenue trends, category performance, and high-value customers. It follows the requirements in the InternCircle Project 03 learner guide.

## Objectives
- Inspect and validate an orders dataset.
- Extract month, weekday, and quarter features from order dates.
- Calculate monthly revenue and month-over-month growth.
- Compare categories using `groupby` and a monthly pivot table.
- Rank customers and calculate the revenue share of the top 10%.
- Present findings and practical business recommendations.

## Dataset
The project uses 2,000 simulated orders generated with NumPy (seed `42`). Columns include `order_date`, `customer_id`, `category`, and `amount`. The four categories are Electronics, Fashion, Home, and Books. The data is synthetic and contains no real customer information.

## Repository Structure
```text
InternCircle_Project03/
├── notebooks/
│   └── Project03_Sales_Analysis.ipynb
├── outputs/
│   ├── monthly_revenue.png
│   ├── category_revenue.png
│   ├── top_customers.png
│   ├── customer_pareto.png
│   └── sales_analysis_dashboard.png
├── reports/
│   └── Business_Insights.md
├── orders_data.csv
├── DATA_NOTE.md
├── requirements.txt
├── .gitignore
└── README.md
```

## Tools
Python 3.10+, NumPy, Pandas, Matplotlib, Seaborn, and Jupyter Notebook.

## Run the Project
1. Clone or download this repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Start Jupyter: `jupyter notebook`
4. Open `notebooks/Project03_Sales_Analysis.ipynb` and run all cells from top to bottom.

You can also upload the notebook to Google Colab.

## Outputs
The `outputs/` folder contains charts generated from the same seeded dataset. The business brief is in `reports/Business_Insights.md`.

## Important Note
This is an educational analysis using generated data. The findings are not claims about a real e-commerce business. Validate recommendations with authorised real-world data before making business decisions.

## Internship
**InternCircle – Project 03 | Data Science & AI**

## Author
**Sai Siddharth N**
