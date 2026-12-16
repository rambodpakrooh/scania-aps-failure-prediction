# Scania APS Failure Prediction

## Project Overview

This project aims to predict failures in the Air Pressure System (APS) of Scania trucks using sensor data. It is a binary classification problem in which the objective is to identify whether a truck is associated with an APS failure.

## Business Problem

The cost of missing an actual APS failure is significantly higher than the cost of unnecessarily inspecting a truck. Therefore, the model should account for the unequal costs of false negatives and false positives.

## Dataset

The dataset used in this project is the [APS Failure at Scania Trucks dataset](https://archive.ics.uci.edu/dataset/421/aps+failure+at+scania+trucks), available from the UCI Machine Learning Repository.

It contains:
- 60,000 training observations.
- 16,000 test observations.
- 170 numerical features.
- One binary target variable (`class`).

The training dataset is highly imbalanced:
- Negative class (`neg`): 59,000 observations (98.33%).
- Positive class (`pos`): 1,000 observations (1.67%).

The dataset contains missing values, which are represented as `na` in the original files.

## Technologies

- Python
- Pandas
- NumPy
- Scipy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

## Project Structure

*To be updated as the project develops.*

## Methodology

*Exploratory data analysis, preprocessing, model development, evaluation, and deployment details will be added as the project progresses.*