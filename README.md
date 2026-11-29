# 🍽️ Zomato Restaurant Exploratory Data Analysis (EDA)

An end-to-end exploratory data analysis of **148 Zomato restaurant listings**, built with Python (pandas, NumPy, Matplotlib, Seaborn). The project cleans the raw data and answers 10 business questions about ratings, votes, pricing, online ordering and table booking.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Data Cleaning & Preparation](#-data-cleaning--preparation)
- [Questions Answered](#-questions-answered)
- [Key Findings](#-key-findings)
- [How to Run](#-how-to-run)
- [Project Structure](#-project-structure)
- [Limitations & Future Work](#-limitations--future-work)

---

## 🎯 Project Overview

Restaurants on Zomato differ a lot in type, price, rating and the services they offer. This project explores the data to understand:

- Which restaurant types attract the most customer votes
- How ratings, votes and cost relate to each other
- Whether online ordering and table booking go hand in hand with better ratings

---

## 📂 Dataset

**File:** `zomato_data.csv` — 148 rows × 7 columns, no missing values, no duplicate rows.

| Column | Description |
|---|---|
| `Restaurant Name` | Name of the restaurant (145 unique names; a few appear more than once) |
| `Online_Order` | Whether the restaurant accepts online orders (`Yes` / `No`) |
| `Book_Table` | Whether table booking is available (`Yes` / `No`) |
| `Rate` | Customer rating, stored as text like `4.1/5` (converted to float during cleaning) |
| `Votes` | Number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two people (renamed to `approx_cost`) |
| `Listed_In(Type)` | Restaurant category: `Dining`, `Cafes`, `Buffet`, `other` |

---

## 🛠️ Tech Stack

- **Python 3**
- **pandas**, **NumPy** – data manipulation
- **Matplotlib**, **Seaborn** – visualisation
- **Jupyter Notebook** – analysis environment

---

## 🧹 Data Cleaning & Preparation

1. **Converted `Rate` to numeric** – the `4.1/5` text format was split on `/` and cast to `float`.
2. **Standardised column names** – all column names converted to lowercase.
3. **Renamed the cost column** – `approx_cost(for two people)` → `approx_cost`.
4. **Checked data quality** – 0 missing values and 0 duplicate rows were found.

---

## ❓ Questions Answered

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant rating and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is the most common?
7. What rating do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two?
9. Does online or offline ordering get better ratings?
10. Which restaurant types have more offline-ordering records?

---

## 🔍 Key Findings

### Restaurant types

| Type | Restaurants | Total votes | Avg. rating | Avg. cost for two |
|---|---:|---:|---:|---:|
| Dining | 110 | 20,363 | 3.57 | 357.27 |
| Cafes | 23 | 6,434 | 3.77 | 545.65 |
| other | 8 | 9,367 | 3.91 | 668.75 |
| Buffet | 7 | 3,028 | 3.84 | 671.43 |

- **Dining dominates** – 74% of all listings and 52% of the 39,192 total votes, yet it has the **lowest average rating** and the **lowest average cost**.
- **Buffet and `other` are the most expensive** (≈ 670 for two) and also rate highest.

### Ratings & votes

- Ratings range from **2.6 to 4.6**; the most common rating is **3.8** (19 restaurants), and most restaurants fall between **3.2 and 4.1**.
- Votes are **heavily skewed**: median = 43.5, mean = 264.8, max = 4,884.
- There is a **positive relationship** between rating and votes – every restaurant with roughly 1,000+ votes is rated 4.0 or higher – but a high rating alone does not guarantee many votes.
- **Top 5 by votes:** Empire Restaurant (4,884), Meghana Foods (4,401), Onesta (2,556, listed twice), Kabab Magic (1,720). Empire and Meghana alone account for ~24% of all votes.

### Online ordering & table booking

- **58** restaurants accept online orders, **90** do not.
- Restaurants **with online ordering have higher ratings** (median ≈ 3.9 vs ≈ 3.4 for those without).
- **Dining is the only type that is mostly offline** (77 offline vs 33 online); Cafes, Buffet and `other` lean online.
- **Table booking is rare** – only **8 of 148** restaurants (5.4%) offer it.

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd <your-repo-folder>

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Launch the notebook
jupyter notebook Zomato_EDA_project.ipynb
```

Make sure `zomato_data.csv` is in the same folder as the notebook.

---

## 🗂️ Project Structure

```
├── Zomato_EDA_project.ipynb        # Main analysis notebook
├── zomato_data.csv                 # Dataset (148 restaurants)
├── Zomato_EDA_Presentation.pptx    # Summary presentation
└── README.md
```

---

## ⚠️ Limitations & Future Work

- **Small sample** – only 148 restaurants, and 110 of them are `Dining`, so the other categories (7–23 restaurants) give less reliable averages.
- **Correlation ≠ causation** – the link between online ordering and higher ratings is an association, not proof that online ordering improves ratings.
- **Question 6** counts *restaurants per type*, not actual customer orders.
- **Duplicate names** – e.g. *Onesta* and *San Churro Cafe* appear twice in the data (145 unique names across 148 rows), so one restaurant can show up more than once in rankings such as the Top 5 by votes.
- **Future work:** statistical tests (t-test / ANOVA) on rating differences, correlation of cost with rating, a larger dataset with location and cuisine, and a simple rating-prediction model.
