# Data Management Plan (Iteration 1)

[Click here to view sample data file](https://github.com/JyothiDronamraju/GDP-Project-Group5-Functionalities-for-a-stock-prediction-system/blob/main/Data/MSFT.csv)

## Summary of Data:
The stock prediction system uses various types of data, including:
- Historical Stock Prices: Open, Close, High, Low Price of the company stock
- Volume of the company stock traded over a time period.
- Financial Indicators and Sentiment Score

In conclusion, the data helps the stock prediction system to understand and train, predict the stock price projection. This structured data is a crucial part of stock prediction systems implementation of machine learning algorithms and use of indicators.

## Initial Plans to Secure Data:
- **Regular Backup:**
    - Implement regular backups of all data to prevent data loss.
- **Access Control:**
    - Restrict access to the data to authorized users only(Team Members).

## Mapping of Functional Requirements to Data Storage:
1. **Data Collection:**
   - Data: Historical data, financial indicators, sentiment scores essential for prediction
2. **Data Preprocessing (Cleaning, Normalization):**
   - Data: Historical stock prices, financial indicators and Intermediate cleaned datasets for training models
3. **Algorithm Selection (Machine Learning Algorithms):**
   - Data Storage: Historical stock prices, financial indicators, sentiment scores. Files with processed data ready for algorithm input
4. **Training and Testing:**
   - Data Storage: Historical data for training and testing sets, split(80%,20%) into separate for training and testing.
5. **User Interface (Visualize predictions):**
   - Storing the prediction data and model outputs for display in the UI for visualization of price.
