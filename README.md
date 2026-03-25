# sales-data-cleaning-and-eda
"A complete data cleaning and exploratory data analysis (EDA) project on a sales dataset using Python, Pandas, and Matplotlib to generate meaningful business insights."

import numpy as np 

import pandas as pd

import matplotlib.pyplot as plt

df = pd.read_csv("D:\\PROJECTS\\New folder\\dirty_sale_data.csv")

df

df["Order Date"] = pd.to_datetime(df["Order Date"], errors="coerce")

df.head()

df.tail()

data.info()

data.duplicated().sum()

df.describe()

df.isna().sum()

df["Order Date"] = df["Order Date"].ffill()

df.columns = df.columns.str.strip()

df["Category"] = df["Category"].fillna(df["Category"].mode()[0])

df["Region"] = df["Region"].fillna(df["Region"].mode()[0])

df["Region"]

df["Sales"] = df["Sales"].fillna(df["Sales"].mean())

df["Sales"]

df["Profit"] = df["Profit"].fillna(df["Profit"].mean())

df["Profit"]

df.drop_duplicates(inplace = True)

data["Order Date"] = pd.to_datetime(data["Order Date"], errors="coerce")

df.dtypes

df[df["Profit"] < 0 ]

# CATEGORY - WISE SALES 

df.groupby("Category")["Sales"].sum()

# CATEGORY - WISE PROFIT 

df.groupby("Category")["Profit"].sum()

# REGION - WISE SALES

df.groupby("Region")["Sales"].sum()

# REGION - WISE PROFIT 

df.groupby("Region")["Profit"].sum()

# WHICH CATEGORY HAS THE HIGHEST SALES

df.groupby("Category")["Sales"].sum().sort_values(ascending = False)

# WHICH CATEGORY HAS THE HIGHEST PROFIT 

df.groupby("Category")["Profit"].sum().sort_values(ascending = False)

# WHERE WE ARE MAKING LOSS?

df[df['Profit'] < 0]

# TOTAL REVENUE

df["Sales"].sum()

# TOTAL PROFIT

df["Profit"].sum()

# Extract Year

df["Year"] = df["Order Date"].dt.year

# Year-wise sales

df.groupby("Year")["Sales"].sum()

# 1. Category vs Sales

df.groupby("Category")["Sales"].sum().plot(kind = "bar")

plt.title("Category vs Sales")

plt.xlabel("Category")

plt.ylabel("Sales")

plt.show()

# 2. Region vs Profit

df.groupby("Region")["Profit"].sum().plot(kind = "bar")

plt.title("REGION VS PROFIT")

plt.xlabel("Region")

plt.ylabel("Profit")

plt.show()

# 3. Profit Distribution¶

plt.hist(df["Profit"])

plt.title("Profit Distribution")

plt.xlabel("Profit")

plt.ylabel("Frequency")

plt.show()
