# Video Game Global Sales Analysis

## Project Overview

This project focuses on analyzing historical video game sales to help a video game publisher determine which genres and regional markets to prioritize for future game development and marketing strategies.

Using Power BI, I developed an interactive report to identify market trends, compare genre performance, and provide data-driven business recommendations.

## Business Question

**Which genres and regional markets should a video game publisher prioritize?**

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Modeling
- CSV Dataset

## Dataset

The dataset contains historical video game sales across multiple platforms, genres, publishers, and regional markets.

- 16,594 game releases
- 11,490 unique game titles
- 12 video game genres
- Historical data from 1980–2016, including records with unknown release years
- Four regional markets: North America, Europe, Japan, and Other Regions

Sales are measured in millions of units.


**Data Source:** [Video Game Sales Dataset (CSV)](Dataset/vgsales.csv)


## Data Preparation

- Cleaned and transformed data using Power Query.
- Handled missing values and invalid release years.
- Grouped release years by decade.
- Unpivoted regional sales columns for regional analysis.
- Established relationships between tables.
- Created DAX measures to evaluate sales performance.

## Power BI Report

The report consists of five pages:

1. **Business & Data** – Project objectives, dataset information, and limitations.
2. **Market Overview** – Global sales, regional sales, and key performance indicators.
3. **Genre Performance** – Comparison of total sales and average sales per release by genre.
4. **Regional Opportunity** – Analysis of genre preferences across regional markets.
5. **Recommendations** – Business recommendations based on the findings.


## Dashboard Preview

### Market Overview
![Market Overview](Visualizations/MarketOverview.png)

### Genre Performance
![Genre Performance](Visualizations/GenrePerformance.png)

### Regional Opportunity
![Regional Opportunity](Visualizations/RegionalOpportunity.png)


## Key Findings

- Action was the highest-selling genre globally, with approximately 1.75 billion units sold.
- North America was the largest regional market, followed by Europe.
- Action was the leading genre in both North America and Europe.
- Role-Playing was the highest-selling genre in Japan, with approximately 352 million units sold.
- Platform and Shooter games generated higher average sales per release than Action games.

## Business Recommendations

- Prioritize Action and Sports games for North American and European markets.
- Explore Role-Playing games specifically for the Japanese market.
- Consider Platform and Shooter games due to their higher average sales per release.
- Conduct additional research on current market demand, development costs, and competition before making investment decisions.

## Project Files

- `vgsales.csv` – Original dataset.
- `VideoGamesGlobalSales.pbix` – Initial Power BI project.
- `VideoGamesGlobalSalesFinal.pbix` – Completed Power BI report.

## Skills Demonstrated

- Data Cleaning and Transformation
- Exploratory Data Analysis
- Data Modeling and Relationships
- DAX Measures and KPI Development
- Interactive Dashboard Development
- Business Intelligence and Reporting
- Data Storytelling
- Data-Driven Decision Making

## Conclusion

This project demonstrates how historical sales data can be used to identify business opportunities and support strategic decisions within the video game industry. The analysis highlights the importance of understanding regional preferences and evaluating both total sales and sales per release when developing a publishing strategy.

Historical sales performance does not guarantee future success or profitability.
