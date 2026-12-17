# Tech_analysis_indicators
Quick market TA analysis with 12Data APIs and Streamlit

Step 1: Import the necessary libraries

pandas

twelvedata (This is the 12Data Finance API, it will collect the latest stock market prices and serve as the dataset)

datetime (as well as from datetime import date, timedelta)

plotly

streamlit

Step 2: Obtain an API Key to Collect latest data to acquire the Dataset
Store the API Key in a text file

Use this example in the code to read it iton the program 


Step 3: Select your ticker, period (e.g. days), lookback interval (e.g. 200 days) or another period.
Run it in Streamlit such as with the example provided



Test the inputs in the terminal with this example for Arm Holdings for an hourly period over 100 hours

streamlit run ta_input.py 'ARM' 100 '1h'

Step 4:
Create the python code for the dashboards and run it as a Streamlit app with the example

Step 5:
In order to select other stock tickers or change the settings. such as frequency, and see multiple technical analysis plots use the TA_user_input app.

Disclaimer:
Figure out your trading strategy with a multitude of indicators (e.g. volatility, volume, etc) that you can get with Twelve data and buy or sell according to the data provided. 

Step 6: After reviewing the buy or sell signals from your strategy based on your technical indicators, try running an ML regressor model to predict a future price based on any subset of the indicators or newly lagged closing price features. Use this example as a template to create a first model run
https://github.com/aivanguard/ML_analysis_trading_strategy

  
