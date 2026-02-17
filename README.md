# 🍽️ Zomato Data Analysis Project

## 📌 Project Overview

This project was created as part of my hands-on learning in **Data Analysis using Python**.  
The objective is to analyze restaurant data to understand:

- Customer preferences  
- Ratings distribution  
- Voting behavior  
- Ordering patterns (Online vs Offline)

Exploratory Data Analysis (EDA) techniques were used to extract meaningful insights from the dataset.

---

## 🎯 Objectives

The project answers the following business questions:

- Which type of restaurant do most customers order from?
- How many votes has each restaurant type received?
- What ratings are most commonly received?
- What is the average spending on online orders, especially for couples?
- Which ordering mode receives higher ratings?
- Which restaurant type receives more offline orders?

---

## 📊 Dataset Description

The dataset contains information about restaurants listed on Zomato with the following columns:

- `name` – Restaurant name  
- `online_order` – Online ordering availability (Yes/No)  
- `book_table` – Table booking availability (Yes/No)  
- `rate` – Customer rating  
- `votes` – Number of customer votes  
- `approx_cost (for two people)` – Approximate cost for two  
- `listed_in (type)` – Restaurant category  

> Dataset used only for learning and practice purposes.

---

## 🛠️ Libraries Used

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

## 📈 Key Insights

- Dining-type restaurants receive the highest number of customer orders  
- Dining restaurants have received the maximum number of customer votes  
- Most restaurants are rated between 3.5 and 4.0  
- Online orders show higher average spending per order  
- Online ordering mode receives higher ratings compared to offline mode  
- Dining restaurants receive the most offline orders  

---

## 🚀 Learning Outcomes

- Performed Exploratory Data Analysis (EDA)  
- Cleaned and processed real-world dataset  
- Generated data-driven business insights  
- Improved data visualization and analytical skills  

---

## 🔮 Future Improvements

- Build a machine learning model to predict restaurant ratings  
- Create a Power BI dashboard  
