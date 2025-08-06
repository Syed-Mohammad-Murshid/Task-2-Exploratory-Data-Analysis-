Task 2: Exploratory Data Analysis (EDA) - Titanic Dataset

Objective:
To perform EDA on the Titanic dataset and extract meaningful insights through visualizations and summary statistics.

Steps Performed:
1. Loaded the Titanic dataset directly from a public URL.
2. Checked dataset structure and summary statistics:
   - Used `.info()` and `.describe()`
3. Analyzed missing values across features.
4. Visualized numeric features using:
   - Histograms
   - Boxplots
5. Checked correlation between numeric variables using:
   - Correlation heatmap
6. Explored feature relationships using:
   - Pairplot
7. Analyzed categorical features using:
   - Countplots
8. Saved processed dataset as `titanic_eda.csv`.

Insights Gained:
- Missing values exist in `Age`, `Cabin`, and `Embarked`.
- High correlation between `Fare` and `Pclass`.
- Most passengers traveled in 3rd class and were male.
- Outliers in `Fare` (few passengers paid very high fares).

Tools Used:
- Python
- Pandas
- NumPy
- Seaborn
