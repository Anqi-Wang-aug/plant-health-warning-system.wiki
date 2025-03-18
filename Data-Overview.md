The dataset for this project is from Kaggle created by [andresaftari](https://www.kaggle.com/andresaftari). It consists of 2695 data records on 10 features including ambient temperature and soil moisture

Link to the dataset: [Cherry Tomato Plant Parameter](https://www.kaggle.com/datasets/andresaftari/moniflora-backup-rtdb)

# Why this dataset?

I aim to build an RL model using tabular data, while very few data on plant health monitoring is tabular. This dataset is more suitable for RL task as 

- It doesn't have a target
- Data are collected more frequently. 

# Data Overview

This section only comments briefly on this dataset's characteristics. More information on processing the data is going to be mentioned in [data processing]() 

## Time Gap
This dataset is collected from 2024/04/30-2024/07/21.This dataset contains date gap between these period:
1. 2024/5/4-2024/5/7
2. 2024/5/7=2024/5/9
3. 2024/5/13-2024/7/21

## Description on Numerical Columns
A summary on numerical column is given below: 

<img width="541" alt="image" src="https://github.com/user-attachments/assets/b39b9944-5dcf-42e5-88fa-a70488e8a2e1" />

Although ranges of most features are reasonable, the minimum value of moisture at 0 is more likely due to an error.

## Correlation matrix
The correlation matrix of numerical values from this data is pictured below: 

<img width="398" alt="image" src="https://github.com/user-attachments/assets/d8cdb82b-781c-48ad-9d0d-fa23959147f9" />

Although battery level show a very strong positive correlation with moisture, we have to assume that this happens by coincidence or an external factor (e.g. time) i.e. battery level is independent from plant health status changes.

Other noteworthy correlations are: 
1. temperature and conductivity
2. light and temperature 
3. conductivity and moisture
4. light and moisture