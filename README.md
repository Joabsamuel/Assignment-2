# Uber Ride Data Analysis & Demand Forecast 

Hi! This is my second data science assignment where I analyzed a small dataset of Uber rides using Python. The notebook cleans up the ride data, checks for peak hours, calculates basic fare insights, and uses a simple Linear Regression model to predict ride demand for the next two days.

## What this code does
1. **Data Cleaning & Feature Engineering:**
   - Removes any missing values (`dropna`) and duplicate rows (`drop_duplicates`).
   - Adds a new calculated column `Fare_Per_Km` to check the rate per kilometer for each ride.
2. **Basic Insights & Peak Hour Check:**
   - Finds the average fare (`Rs. 218.0`) and average distance (`7.8 km`).
   - Groups rides by hour to flag peak hours (9:00 AM and 7:00 PM had 2 rides each, while 2:00 PM had 1 ride).
3. **Demand Prediction (Machine Learning):**
   - Uses `LinearRegression` from `scikit-learn` on past 5 days of ride counts (`40, 45, 50, 55, 60`) to forecast demand for Day 6 (`65 rides`) and Day 7 (`70 rides`).
4. **Visualizations:**
   - **Bar Chart:** Shows the number of rides per hour to highlight peak times.
   - **Scatter Plot:** Compares ride distance against the total fare.
   - **Line Chart:** Plots the past 5 days of rides alongside the predicted counts for Days 6 and 7.

## Tools & Libraries Used
- Python
- Pandas & NumPy (for data handling and calculations)
- Scikit-Learn (`LinearRegression` for demand forecasting)
- Matplotlib (for plotting the bar, scatter, and line charts)

## How to run it
Click the **Open in Colab** badge at the top of `Untitled4.ipynb` to run the notebook directly in your browser, or download the file to run it locally in Jupyter Notebook.
