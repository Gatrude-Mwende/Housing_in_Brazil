## HOUSING IN BRAZIL
  ### Market Analysis 🇧🇷
- This project analyzes housing data from the Brazilian real estate market to uncover patterns in home prices, sizes, and geographic locations. By cleaning and merging disparate datasets, the project highlights how housing characteristics are distributed across Brazil's diverse regions. Through interactive maps and statistical visualizations, the analysis provides data-driven insights into regional market dynamics.


  ### Problem Statement
- The Brazilian housing market is characterized by fragmented data with inconsistent formatting, varying currencies (BRL vs. USD), and unstructured location strings. These inconsistencies make it difficult to perform a cohesive national-level analysis. This project cleans and standardizes this data to identify meaningful trends in price distribution and regional affordability.

  ### Project Objectives
1. lean and Prepare: Standardize area measurements and normalize all pricing to USD.

2. Size & Price Distribution: Explore the spread of property dimensions and market values.

3. Geospatial Visualization: Map listing density to identify market concentration hubs.

Regional Comparison: Identify key differences between the South, Southeast, and other regions.

4. Baseline for Prediction: Establish a clean dataset for future machine learning applications.

  ### Dataset Information
Our dataset contains information on over 12,000 residential properties in Brazil, including housing prices, geographic coordinates (latitude/longitude), and property characteristics. It is used to analyze housing trends and price variations across different administrative regions in the Brazilian real estate market.

 ###  Results and Analysis
1. Distribution of Home Prices by Region 

<img src="images/price.png" alt="Distribution_of_Home_Prices" width="1100" height="400">

The regional price distribution reveals a clear economic hierarchy, with the Southeast leading as the most expensive market at over $200,000 due to high demand in hubs like São Paulo. While the South, Northeast, and North maintain consistent averages between $180,000 and $190,000, the Central-West emerges as the most affordable entry point, with mean prices sitting just under $180,000. This ~15% valuation gap underscores the significant premium associated with Brazil's primary economic centers.

 ### Recommendations
1. Feature Standardization: Future data collection should enforce numeric inputs for property area to eliminate the need for complex Regular Expression (Regex) parsing.

2. Granular Tracking: Analysis should be expanded to the city or neighborhood level, as regional averages can mask significant price volatility in high-demand urban centers like São Paulo.

3. Inflation Indexing: Given the conversion from BRL to USD, adding a timestamp to listings would help account for currency fluctuations and provide a more accurate historical price trend.

 ### Conclusions
1. Coastal Density: Interactive mapping confirms that the market is heavily concentrated along the Atlantic coast, particularly in the South and Southeast.

2. Regional Disparity: The Southeast commands the highest average prices, while the Central-West remains the most affordable.

3. Outlier Impact: The presence of high-value luxury outliers in every region suggests that the "average" price is often unrepresentative of the typical home, making median values a better benchmark for the general market.

4. Size Correlation: There is a moderate positive correlation (~0.58) in the South region, indicating that while size matters, roughly 40% of the price is determined by factors like neighborhood prestige and building age.


### Next Steps 
1. Regression Modeling: Training a Random Forest Regressor using lat, lon, and area_m2 as features to predict price_usd.

2. Location Clustering: Using K-Means to group properties into "micro-neighborhoods." State-level data is too broad; price is often determined by the specific street or block.

3. Handling Skewness: Applying a log transformation to the price data to normalize the distribution and minimize the impact of those luxury outliers on a model.

4. Feature Additions: Scraping or merging data on building age or "walk scores" to capture the ~40% of value currently unexplained by size alone.