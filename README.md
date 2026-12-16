# 🚘 Used Car Price Exploratory Data Analysis (EDA)

## 📌 Project Overview
In this data analysis project, I explored a dataset of **201 used automobiles** across **29 technical and categorical features** to determine which vehicle specifications have the strongest statistical impact on car price. Using Python's statistical and visualization libraries, I evaluated linear relationships, categorical distributions, multi-variable groupings, and Pearson correlation significance.

- **Tools & Libraries:** Python, `pandas`, `NumPy`, `Seaborn`, `Matplotlib`, `SciPy` (`scipy.stats`)
- **Deliverable:** Executed Jupyter Notebook (`Used_Car_Price_EDA.ipynb`) with regression plots, boxplots, heatmaps, and correlation tests

---

## 🛠️ Analytical Workflow
1. **Continuous Feature Regression (`Seaborn regplot`):** Evaluated linear trends against `price`, contrasting strong positive predictors (`engine-size`) and inverse predictors (`highway-mpg`) against weak variables (`peak-rpm`, `stroke`).
2. **Categorical Distribution Analysis (`Seaborn boxplot`):** Compared price ranges across `body-style`, `engine-location`, and `drive-wheels`.
3. **Grouping & Pivot Heatmaps (`pandas` + `Matplotlib`):** Grouped average vehicle prices by `drive-wheels` and `body-style`, pivoting the results into a 2D color-coded heatmap.
4. **Statistical Significance Testing (`SciPy pearsonr`):** Calculated Pearson correlation coefficients ($r$) and $p$-values ($p < 0.001$) to validate statistically significant predictors.

---

## 🔍 Key Predictors of Car Price

| Feature | Type | Pearson Correlation ($r$) | Relationship with Price |
| :--- | :---: | :---: | :--- |
| **Engine Size** | Continuous | **+0.872** ($p < 0.001$) | Very strong positive linear relationship |
| **Curb Weight** | Continuous | **+0.834** ($p < 0.001$) | Strong positive linear relationship |
| **Horsepower** | Continuous | **+0.810** ($p < 0.001$) | Strong positive linear relationship |
| **Width** | Continuous | **+0.751** ($p < 0.001$) | Strong positive linear relationship |
| **Highway MPG** | Continuous | **-0.705** ($p < 0.001$) | Moderately strong inverse relationship |
| **Length** | Continuous | **+0.691** ($p < 0.001$) | Moderately strong positive relationship |
| **City MPG** | Continuous | **-0.687** ($p < 0.001$) | Moderately strong inverse relationship |
| **Drive Wheels** | Categorical | — | Rear-wheel drive (`rwd`) averages **$19,758** vs. **$9,245** for `fwd` |

---

## 📂 Repository Files
- `Used_Car_Price_EDA.ipynb` — Complete Jupyter Notebook with data exploration, statistical testing, and visualizations
