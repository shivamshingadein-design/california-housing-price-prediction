# California Housing Price Prediction

## Project Overview

This project uses Machine Learning and Linear Regression to predict California housing prices based on various housing features. An interactive web application is developed using Streamlit, allowing users to enter input values and get predicted house prices.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Streamlit
- Pickle

## Dataset

The California Housing Dataset is used to train and evaluate the Linear Regression model. It contains housing-related information such as median income, housing age, average rooms, population, and geographical location.

## Project Features

- Data loading and preprocessing
- Exploratory Data Analysis (EDA)
- Linear Regression model training
- Model evaluation
- Saving the trained model using Pickle
- Interactive Streamlit user interface
- Housing price prediction based on user inputs

## Project Structure

```text
California-Housing-Price-Prediction/
│
├── app.py
├── model.pkl
├── requirements.txt
```

## Installation and Setup

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project directory:

```bash
cd california-housing-price-prediction
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Run the Streamlit application:

```bash
streamlit run app.py
```

## Machine Learning Algorithm

**Linear Regression** is used to establish the relationship between housing features and median house values and make price predictions.

## Application Interface

The Streamlit application provides a user-friendly interface where users can enter housing details and obtain predicted house prices.

## Conclusion

This project demonstrates the practical application of Machine Learning using Linear Regression and Streamlit to develop an interactive California housing price prediction system.

## Author

Shivam Shingade
