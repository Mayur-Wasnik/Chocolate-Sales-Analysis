# Chocolate Sales Analysis

## Overview
This project performs an exploratory data analysis (EDA) of historical chocolate sales data to identify revenue patterns, geographic differences, and seasonal trends that inform business decision-making.

## Project Structure
- **Chocolate Sales.csv** - Raw sales data containing transaction records
- **Chocolate_Sales_EDA.ipynb** - Jupyter notebook with complete exploratory data analysis and machine learning model
- **ChocolateSales.pbit** - Power BI dashboard for interactive visualization
- **requirements.txt** - Python package dependencies

## Installation

### Prerequisites
- Python 3.7 or higher
- pip or conda package manager

### Setup
1. Clone or download this project
2. Navigate to the project directory
3. Install required packages:
```bash
pip install -r requirements.txt
```

## Usage

### Running the Analysis
Open the Jupyter notebook to explore the analysis:
```bash
jupyter notebook Chocolate_Sales_EDA.ipynb
```

The notebook includes:
- Data loading and cleaning
- Exploratory data analysis with visualizations
- Statistical summaries
- Machine learning model (Random Forest Regressor) for sales prediction

## Key Findings

### Top Performing Countries
- **Australia**: $3.65M in total sales (leading market)
- **UK & India**: Strong performers
- **Canada & New Zealand**: Expansion opportunities
![Sales Count by Country](images/sales_count_by_country.png)

### Top Sales Personnel
- **Ches Bonnell**: Top performer with $1.02M+ in sales
- **Oby Sorrel & Madelene Upcott**: Over $1M each

### Top Revenue-Generating Products
1. Smooth Silky Salty
2. 50% Dark Bites
3. White Chocolate
4. Peanut Butter Cubes
5. Eclairs
![Product Count by Country Breakdown](images/product_count_by_country.png)

### Seasonal Patterns
- **Peak Sales**: January and June
- **Q4 Gap**: No recorded sales September-December (requires investigation)
- Monthly fluctuations suggest strong seasonal constraints

### Price Analysis
- **Highest average price per box**: USA market
- **Volume leader by boxes shipped**: Karlen McCaffrey (sales person)

## Machine Learning Model

A Random Forest Regressor was trained to predict box shipments based on:
- Sales person
- Country
- Product
- Date features (Year, Month, Day)
- Amount

### Model Performance
- Feature importances are calculated to identify key sales drivers
- Test set evaluation metrics: R² Score and RMSE

## Business Recommendations

1. **Inventory Planning**: Increase stock levels before January and June peaks
2. **Q4 Investigation**: Analyze reasons for September-December sales gap
3. **Regional Strategy**: Develop targeted approaches for high-performing markets
4. **Customer Segmentation**: Identify patterns in seasonal peaks and customer preferences

## Technologies Used
- **Python**: Data analysis and modeling
- **Pandas**: Data manipulation
- **NumPy**: Numerical computations
- **Matplotlib & Seaborn**: Data visualization
- **scikit-learn**: Machine learning
- **Power BI**: Interactive dashboards

## Next Steps
- Investigate drivers behind Q4 sales absence
- Implement forecasting models for inventory planning
- Conduct customer segmentation analysis
- Develop predictive models for demand forecasting
