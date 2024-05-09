## Tools/Services

- **Flask**: Python web framework.
- **Flask-ngrok**: Exposes Flask applications on ngrok servers.
- **Yahoofinance**: Fetches historical stock market data.
- **NumPy**: Numerical computing library.
- **scikit-learn**: Machine learning library for data preprocessing.
- **TensorFlow**: Deep learning framework.
- **Pandas**: Data manipulation and analysis library.
- **Matplotlib**: Plotting library for creating visualizations.
- **GitHub**: Version control and collaboration platform for managing codebase.

## Directions to Set Up a Development Environment

1. **Install Dependencies**: Ensure Python is installed. Run:

    ```bash
    pip install flask flask-ngrok yfinance numpy scikit-learn tensorflow pandas matplotlib
    ```

    Or install from requirements.txt file:

    ```bash
    pip install -r requirements.txt
    ```

2. **Clone Repository**: Clone the project repository from [Stock Prediction System](https://github.com/JyothiDronamraju/GDP-Project-Group5-Functionalities-for-a-stock-prediction-system).

3. **Environment Configuration**: Set up any required environment variables for authentication or configuration.

## Directions to Run the Code for Testing

1. Navigate to the project directory in your terminal.
2. Run the Flask application:

    ```bash
    python sever.py
    ```

3. Access the web interface by opening a browser and navigating to the provided ngrok URL or localhost address.
4. Input the desired stock symbol and submit the form to view predicted stock prices.

## Modifying the Code

Developers can modify the code to enhance or customize the stock prediction system. Here are some areas for modification:

- **Algorithm Parameters**: Adjust parameters such as the look-back window size, LSTM units, and optimization algorithm in the model architecture for improved predictions.
- **Data Preprocessing**: Explore different data preprocessing techniques or feature engineering methods to enhance model performance.
- **Web Interface**: Customize the web interface layout, add additional features, or integrate with external APIs for real-time data retrieval.
- **Visualization**: Modify the plot styles, add additional visualizations, or integrate interactive plotting libraries for a richer user experience.
- **Collaboration on GitHub**: Collaborate with team members using GitHub for version control and code review.
