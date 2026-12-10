# 🛒 Instacart Grocery Orders — Exploratory Data Analysis

An end-to-end data analysis project exploring customer ordering behavior on the Instacart grocery delivery platform. Built with Python and Pandas, this project covers data preprocessing, cleaning, and multi-level exploratory data analysis across five relational tables.

---

## 📌 Overview

Instacart is a grocery delivery platform where customers place orders online and receive their purchases at home. This project analyzes a modified version of the original Instacart dataset, which includes intentionally introduced missing values and duplicates to simulate real-world data quality challenges.

The analysis is structured in three stages:
1. **Data Overview** — understanding the structure and initial quality of each table
2. **Data Preprocessing** — fixing data types, handling missing values, and removing duplicates
3. **Exploratory Data Analysis (EDA)** — uncovering patterns in customer ordering behavior

This project was developed as part of the **TripleTen Data Science program (Project 3)**.

---

## 🎯 Key Findings

- Peak ordering hours are between **9 AM and 4 PM**, with Sunday and Monday being the busiest days
- Most customers reorder within **7 or 30 days**, suggesting weekly and monthly shopping cycles
- The **top 20 most popular products** are dominated by fresh produce (bananas, strawberries, avocados)
- Products added **first to the cart** have the highest reorder rates, indicating strong habitual purchasing behavior
- A significant portion of customers place **only 1–5 orders**, while a smaller group are highly frequent buyers

---

## 🔍 Analysis Structure

### Foundational Analysis
- Validate column value ranges
- Orders by hour of day
- Orders by day of week
- Days between orders distribution

### Intermediate Analysis
- Wednesday vs. Saturday order pattern comparison
- Orders per customer distribution
- Top 20 most popular products

### Advanced Analysis
- Items per order distribution
- Top 20 most reordered products
- Reorder ratio per product
- Reorder ratio per customer
- Top 20 first-added items to cart

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas | Data loading, cleaning, and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |

---

## 📁 Project Structure

```
instacart-eda/
│
├── README.md                        # Project documentation
└── notebooks/
    └── notebook_Projeto_3_EN.ipynb  # Full analysis notebook
```

---

## 📊 Dataset

The dataset consists of five relational tables from the Instacart platform:

| File | Description |
|------|-------------|
| `instacart_orders.csv` | One row per order (order ID, user ID, day, hour, days since prior order) |
| `products.csv` | Product catalog with aisle and department references |
| `order_products.csv` | Items included in each order with cart position and reorder flag |
| `aisles.csv` | Aisle reference table |
| `departments.csv` | Department reference table |

> **Note:** The dataset is not included in this repository. It was provided by the TripleTen Data Science program. A similar version of the original data is available at [Kaggle — Instacart Market Basket Analysis](https://www.kaggle.com/competitions/instacart-market-basket-analysis/data).

---

## 🚀 Running Locally

1. **Clone the repository**
```bash
git clone https://github.com/Deialima/instacart-eda.git
cd instacart-eda
```

2. **Install dependencies**
```bash
pip install pandas numpy matplotlib jupyter
```

3. **Download the dataset** from [Kaggle](https://www.kaggle.com/competitions/instacart-market-basket-analysis/data) and place the CSV files in a `/datasets/` folder

4. **Launch Jupyter Notebook**
```bash
jupyter notebook notebooks/notebook_Projeto_3_EN.ipynb
```

---

## 👩‍💻 Author

**Andreia Lima**
Data Analyst & Aspiring Data Scientist
[GitHub](https://github.com/Deialima) · [LinkedIn](https://www.linkedin.com/in/andreia-lima-4a8747168/)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
