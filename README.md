# Restaurant Analysis and Recommendation System

## Project Overview

This project was completed as part of my Data Analyst / Machine Learning internship.

The project focuses on analyzing restaurant data, cleaning and preprocessing the dataset, building a restaurant recommendation system, predicting primary cuisine categories using Machine Learning, and analyzing restaurants based on their geographical location.

## Dataset Description

The dataset contains restaurant information such as:

- Restaurant Name
- Cuisines
- City
- Locality
- Latitude
- Longitude
- Average Cost for Two
- Price Range
- Aggregate Rating
- Votes
- Table Booking
- Online Delivery

The dataset contains 9,551 restaurant records.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook
- GitHub

## Tasks Completed

### Task 1 – Data Cleaning and Preprocessing

Performed data exploration and preprocessing including:

- Missing-value analysis
- Cuisine data cleaning
- Duplicate/invalid data handling
- Feature preparation
- Exploratory analysis

### Task 2 – Restaurant Recommendation System

Developed a restaurant recommendation system based on:

- Cuisine preference
- City
- Price range
- Cuisine similarity
- Restaurant rating
- Popularity

A weighted scoring system was used to rank restaurants.

### Task 3 – Cuisine Prediction

Built a Random Forest classification model to predict the primary cuisine of a restaurant.

Results:

- Number of classes: 99
- Training samples: 7,624
- Testing samples: 1,906
- Preprocessed features: 132
- Top-1 Accuracy: 27.33%
- Top-3 Accuracy: 52.36%

The Top-3 result demonstrates that the model performs better when multiple possible cuisine predictions are considered.

### Task 4 – Location-Based Restaurant Analysis

Analyzed restaurant distribution and ratings based on geographical information.

Important results:

- Number of unique cities: 141
- Latitude range: -41.330428 to 55.97698
- Longitude range: -157.948486 to 174.8320893
- New Delhi has the highest number of restaurants in the dataset with 5,473 restaurants.

## Project Conclusion

This project provided practical experience in data cleaning, exploratory data analysis, feature engineering, machine learning, recommendation systems, and geographical analysis.

The recommendation system successfully ranks restaurants based on user preferences such as cuisine, city, and price range.

The cuisine prediction model achieved a Top-1 accuracy of 27.33% and a Top-3 accuracy of 52.36%. The difference between these metrics shows that predicting multiple possible cuisine categories can provide more useful results than relying only on a single prediction.

The project demonstrates how restaurant data can be transformed into useful insights and intelligent recommendation features using Python and Machine Learning.

## Future Improvements

- Improve cuisine prediction using advanced ML algorithms
- Handle class imbalance more effectively
- Experiment with XGBoost and gradient boosting models
- Build a web interface using Streamlit or Flask
- Add interactive maps for restaurant locations
- Improve the recommendation algorithm using collaborative filtering
- Deploy the recommendation system as a web application

## Author

Sanio Frederic

AI/ML Student
