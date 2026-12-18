# Airbnb Market Analysis Using Python

## Project Overview

This project explores Airbnb listings to understand pricing patterns, property characteristics and customer ratings across different locations.

Using Python, I analyzed 953 Airbnb listings to identify the most common property types, examine geographical price differences, investigate how the number of beds relates to listing prices, and explore whether customer ratings influence pricing.

The goal was to use exploratory data analysis (EDA) to uncover meaningful patterns and generate insights that could help Airbnb hosts and other stakeholders make more informed accommodation and pricing decisions.

## Objectives

- Examine the distribution of Airbnb listing prices.
- Identify the most common property types.
- Compare average listing prices across different locations.
- Investigate the relationship between the number of beds and listing prices.
- Examine the relationship between customer ratings and listing prices.
- Derive business insights from the observed patterns.

## Dataset

The analysis uses the `airbnb.csv` dataset, containing 953 Airbnb listings and seven original columns.

| Column | Description |
|---|---|
| Title | Property type and location |
| Detail | Property description |
| Date | Available booking dates displayed in the listing |
| Price(in dollar) | Listed property price in USD |
| Offer price(in dollar) | Promotional or alternative listed price |
| Review and rating | Customer rating and review count |
| Number of bed | Number of beds in the property |

### Data Cleaning

The dataset was inspected and prepared before analysis.

The preparation process involved:
- Checking missing values and data types.
- Extracting property types and locations from the Title column.
- Converting listing prices into numerical values.
- Extracting customer ratings and review counts.
- Extracting the number of beds from the original column.
- Creating additional columns to support analysis.

The Offer Price column contained 787 missing observations, representing approximately 82.6% of the dataset. These missing values were retained rather than automatically replaced with zero.

## Tools and Technologies

- **Python** – Main programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Google Colab** – Development environment.

## Exploratory Data Analysis

The project investigates five main areas:

### 1. Airbnb Price Distribution

Examines the distribution of listing prices using descriptive statistics and a histogram.

**Finding:** Listing prices range from $16 to $1,463, with an average of approximately $171.36 and a median of $135. The distribution is positively skewed, indicating that a smaller number of expensive listings pull the average upwards.

### 2. Common Property Types

Identifies the most frequently listed accommodation categories.

**Finding:** Homes, Apartments and Cabins are the three most represented property types, with 123, 119 and 116 listings respectively.

### 3. Location-Based Price Analysis

Compares average listing prices across locations with at least five listings.

**Finding:** Malibu, California, records the highest average listing price among the locations analyzed, followed by Tampaksiring, Indonesia. This highlights the differences in advertised prices across destinations.

### 4. Number of Beds vs Listing Prices

Investigates whether properties with more beds tend to have higher listing prices.

**Finding:** Properties with more beds generally record higher average prices, although the relationship is not perfectly linear. Categories with very few listings require cautious interpretation.

### 5. Customer Ratings vs Listing Prices

Uses a scatter plot to examine the relationship between customer ratings and listing prices.

**Finding:** The correlation between ratings and prices is approximately 0.18, indicating a weak positive relationship. Higher customer ratings do not necessarily translate into higher listing prices.

## Key Business Insights

- Airbnb listing prices vary considerably, with most listings concentrated below the overall average.
- Homes, Apartments and Cabins account for a substantial proportion of the sampled listings.
- Location is an important consideration when examining differences in listing prices.
- Properties with greater accommodation capacity generally tend to have higher advertised prices.
- Customer ratings have a weak relationship with listing prices, suggesting that other property and market characteristics also matter.

## Project Limitations

- The dataset represents 953 listings and may not reflect the entire Airbnb market.
- The analysis uses advertised listing prices rather than verified transaction prices.
- Missing promotional prices limit the analysis of discounts.
- The dataset does not provide verified booking volumes, occupancy rates or actual rental revenue.

## Project Structure

```text
Airbnb-Market-Analysis/
│
├── airbnb.csv
├── Airbnb_Market_Analysis.ipynb
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open `Airbnb_Market_Analysis.ipynb` using Jupyter Notebook or Google Colab.
3. Upload `airbnb.csv` to your working environment.
4. Ensure the dataset path in the notebook points to the uploaded CSV file.
5. Run the notebook cells sequentially to reproduce the analysis and visualizations.

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

## Conclusion

The findings show that geographical location and accommodation capacity are useful factors to consider when examining Airbnb listing prices, while customer ratings alone have a relatively weak association with pricing.
