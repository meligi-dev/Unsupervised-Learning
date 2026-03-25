# Country Profiling and Segmentation

## Overview
This project uses Unsupervised Machine Learning techniques to segment countries based on critical socio-economic and health indicators. The goal is to categorize countries into distinct groups to help identify those in the most urgent need of humanitarian and development assistance, as well as finding countries with similar overall profiles. 

## Dataset
The data used in this project is `Country-data.csv` and contains the following features:
- **child_mort**: Death of children under 5 years of age per 1000 live births.
- **exports**: Exports of goods and services per capita (given as % of GDP).
- **health**: Total health spending per capita (given as % of GDP).
- **imports**: Imports of goods and services per capita (given as % of GDP).
- **income**: Net income per person.
- **inflation**: The measurement of the annual growth rate of the Total GDP implicit price deflator.
- **life_expec**: The average number of years a newborn child would live if the current mortality patterns are to stay the same.
- **total_fer**: The number of children that would be born to each woman if the current age-fertility rates remain the same.
- **gdpp**: The GDP per capita.

## Prerequisites
Ensure that the following dependencies are installed to run the notebooks completely:
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `plotly` (for choropleth and geographic visualization)

## Methodology
1. **Exploratory Data Analysis (EDA):** A systematic exploratory phase that involves visualizing the variable distributions (via histograms) and assessing feature interactions (via correlation heatmap) to understand underlying relationships. 
2. **Data Preprocessing:** Numerical features need to be on the same scale for distance-based clustering algorithms. We scale the data using **`RobustScaler`** to diminish the excessive impact of outliers. The `country` identifier column is inherently excluded from the clustering engine.
3. **Clustering Analysis & Evaluation:** 
    - Determining optimal clusters ($k$) heavily relies on evaluation metrics such as the **Elbow Method** (Inertia curve) and **Silhouette Score analysis**.
    - $K$-Means clustering was applied across a range of clusters. Based on our analysis, $k=3$ and $k=4$ stand as the optimal choices indicating the most sensible socio-economic boundaries. We implemented $k=4$ for a higher granularity segmentation.

## Clusters Overview
Through a $k=4$ segmentation approach, countries are generally grouped along the lines of overall development:
- **Cluster 0:** Developing Countries with generally middle income and functional development patterns.
- **Cluster 1:** High-income, Developed Countries (High GDPP, excellent life expectancy, and minimal child mortality).
- **Cluster 2:** Under-developed/High-Risk Countries in need of assistance (High child mortality, high inflation, poor income).
- **Cluster 3:** Emerging economies with extremely high dependency on goods/services trade or specific variations.

By appending the `Labels` back to our dataframe, we can effectively determine structural aid focus to countries primarily belonging to the high-risk clusters.
