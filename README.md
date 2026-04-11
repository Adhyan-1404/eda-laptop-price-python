# EDA on Laptop Price Data

_Analyzing laptop specifications and pricing to deliver clean, actionable insights and prepare for predictive modeling using Python and Jupyter Notebook._

<a href="https://adhyan-1404.github.io/eda-laptop-price-python/laptop_eda.html" 
   style="display: inline-block; padding: 12px 24px; background: #238636; color: white; text-decoration: none; border-radius: 6px; font-weight: 600; margin: 10px 0;">
   🌐 View Live EDA Report
</a>

<a id="top"></a>

---

## Table of Contents
- <a href="#overview">Overview</a>
- <a href="#objectives">Objectives</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#key-steps-performed">Key Steps Performed</a>
- <a href="#repository-files">Repository Files</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#notes">Notes</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#final-recommendations">Final Recommendations</a>
- <a href="#Author">Author</a>

---

<h2><a class="anchor" id="overview"></a>Overview</h2>

This project performs Exploratory Data Analysis (EDA) on a laptop dataset (`laptop_data.csv`) containing 1,303 entries with 12 features including brand, specifications, and pricing.

The primary goal is to transform raw laptop data into a consistent, structured, and machine-learning-ready format through rigorous cleaning, feature engineering, and statistical analysis,enabling accurate price prediction models downstream.

---

<h2><a class="anchor" id="objectives"></a>Objectives</h2>

- Clean and preprocess raw laptop data to ensure accuracy and consistency.
- Perform univariate and bivariate analysis to identify pricing patterns and feature relationships.
- Engineer meaningful features from text-based specs (CPU, GPU, Memory, Screen Resolution).
- Detect and analyze outliers to improve data robustness without losing valuable high-end market signals.

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

1. Python (core language) with key libraries :
   - NumPy (numerical computing)
   - Pandas (data manipulation)
   - Matplotlib and Seaborn (visualization)
   - Warnings module (to manage runtime warnings)

2. IDEs :
   - Jupyter Notebook
   - VScode

---

<h2><a class="anchor" id="key-steps-performed"></a>Key Steps Performed</h2>

1. **Data Import & Validation**: Loaded dataset, checked for duplicates, missing values, and invalid entries (none found).
2. **Basic Cleaning**: Dropped redundant index column, converted `Ram` (GB to int) and `Weight` (kg to float) to numeric types.
3. **Feature Engineering**:
   - Extracted `TouchScreen`, `IPS_panel`, `X_resolution`, `Y_resolution`, and calculated `PPI` from `ScreenResolution`.
   - Categorized `Cpu` into performance tiers (`Cpu_Category`) and extracted clock speed (`Cpu_Speed_GHz`).
   - Parsed `Memory` into four numeric columns: `HDD`, `SSD`, `Hybrid`, `Flash_Storage` (with TB to GB conversion).
   - Classified `Gpu` by brand (`Intel`/`Nvidia`/`AMD`) and type (`Integrated`/`Dedicated`).
   - Consolidated `OpSys` into 3 broad categories: `Windows`, `Mac`, `Others/No OS/Linux`.
4. **Univariate Analysis**: Visualized distributions, confirmed right-skew in `Price` applied `log1p` transformation.
5. **Bivariate Analysis**: Analyzed correlations, identified `Ram` (0.68) and `SSD` (0.66) as strongest price predictors.
6. **Outlier Detection**: Validated high-end outliers (e.g., >₹200K laptops) as legitimate premium/workstation units, not errors.
7. **Export**: Saved cleaned dataset as `laptop_cleaned.csv` for modeling.

These steps were accomplished using a combination of regex-based feature extraction, statistical correlation analysis, and visualizations to derive actionable insights and prepare a machine-learning-ready dataset.

---

<h2><a class="anchor" id="repository-files"></a>Repository Files</h2>

- `laptop_eda.ipynb` – Jupyter Notebook with full code, visualizations, and workflow.
- `laptop_eda.html` – Rendered HTML version of the notebook (viewable in browser, static/non-editable).
- `laptop_data.csv` – Raw laptop dataset sourced from Kaggle.
- `laptop_cleaned.csv` – Preprocessed output dataset.
- `README.md` – This project overview.

---

<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```
laptop-price-eda/
│
├── README.md
├── laptop_eda.html
├── laptop_eda.ipynb
├── laptop_data.csv          # Raw input
└── laptop_cleaned.csv       # Cleaned output
```

---

<h2><a class="anchor" id="notes"></a>Notes</h2>

- All transformations preserve business logic (e.g., dual-drive memory parsing, GPU tier classification).
- Log-transformed target (`Price_Log`) ensures homoscedasticity for regression modeling.
- Tree-based models (Random Forest, XGBoost) are recommended due to feature skewness and non-linear relationships.
- High correlation between `X_resolution`/`Y_resolution` (0.99) suggests potential dimensionality reduction later.

---

<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

Make sure to update the **file path** for `laptop_data.csv` in the notebook `laptop_eda.ipynb` to match your local directory. Failing to do so will result in an **error**. Also make sure all the necessary **Python libraries** mentioned in [Tools & Technologies](#tools--technologies) are already installed.

   ```bash
   pip install numpy pandas matplotlib seaborn
   ```

You can run the notebook directly in Jupyter or use an online service like [Google Colab](https://colab.research.google.com) by uploading the notebook file.

* Interactive Notebook : [Click to Open](./laptop_eda.ipynb)
* Static HTML : [Click to Open](./laptop_eda.html)

---

<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

- Use `laptop_cleaned.csv` as the foundation for price prediction modeling (regression).
- Prioritize `Ram`, `SSD`, `Cpu_Category`, and `Gpu_type` as top features in model training.
- Consider encoding categorical variables (`Company`, `TypeName`) via target encoding or embeddings for better generalization.
- Monitor for concept drift if deploying models, laptop specs and pricing evolve rapidly.

---

<h2><a class="anchor" id="author"></a>Author</h2>

Adhyan Saxena    
🔗 [LinkedIn](https://www.linkedin.com/in/adhyan1404)  
🔗 [GitHub](https://github.com/Adhyan-1404)

---
[Return to Top](#top)
