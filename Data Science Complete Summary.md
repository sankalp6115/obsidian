How to use this: Each topic has a _30-second answer_ (what you say if asked), a few _key points_, and sometimes a _likely follow-up_. If you can say the 30-second answer out loud for every topic, you're covered. Skip anything marked ⏩ unless you have spare time.

---

# UNIT 1: Introduction to Data Science

## 1.1 Data Science

30-sec answer: Data science is an interdisciplinary field that uses statistics, programming, and domain knowledge to extract insights and make predictions from data.

- Lifecycle: Problem definition → Data collection → Cleaning/preprocessing → Exploratory analysis → Modelling → Evaluation → Deployment → Monitoring.
- Skills: Statistics + Programming (Python/R/SQL) + Domain knowledge.
- Data scientist vs analyst vs ML engineer: Analyst explains the past; data scientist predicts/models; ML engineer deploys models at scale.

## 1.2 Data Analytics

30-sec answer: Data analytics is examining data to find patterns and support decisions. It's narrower than data science and focuses on answering specific business questions.

|Type|Question answered|Example|
|---|---|---|
|Descriptive|What happened?|Monthly sales report|
|Diagnostic|Why did it happen?|Why did sales drop in March?|
|Predictive|What will happen?|Forecast next quarter's sales|
|Prescriptive|What should we do?|Recommend optimal pricing|

Likely follow-up: _Difference between data science and data analytics?_ → Analytics = describing/explaining existing data; data science = also builds predictive models and algorithms.

## 1.3 Machine Learning

30-sec answer: ML lets computers learn patterns from data and improve at a task without being explicitly programmed with rules.

### Supervised Learning

- Trained on labelled data (input + correct output).
- Classification (discrete output): spam detection, disease yes/no. Algorithms: Logistic Regression, KNN, Decision Tree, SVM, Naive Bayes, Random Forest.
- Regression (continuous output): house price prediction. Algorithms: Linear Regression, Ridge/Lasso, SVR.

### Unsupervised Learning

- Trained on unlabelled data; finds hidden structure.
- Clustering: K-Means, Hierarchical, DBSCAN (customer segmentation).
- Dimensionality reduction: PCA.
- Association rules: Apriori (market-basket analysis).

### Reinforcement Learning

- An agent interacts with an environment, takes actions, and receives rewards/penalties. Goal: maximize cumulative reward.
- Key terms: agent, environment, state, action, reward, policy.
- Examples: game-playing (AlphaGo), robotics, self-driving, recommendation tuning.
- Algorithms: Q-Learning, Deep Q-Networks.

### Quick comparison

||Supervised|Unsupervised|Reinforcement|
|---|---|---|---|
|Data|Labelled|Unlabelled|No fixed dataset; feedback via rewards|
|Goal|Predict output|Find structure|Maximize reward|
|Example|Spam filter|Customer segments|Game-playing AI|

Key ML concepts worth a line each:

- Overfitting: model memorizes training data, performs poorly on new data (high variance).
- Underfitting: model too simple, performs poorly everywhere (high bias).
- Train/validation/test split; cross-validation.
- Bias–variance tradeoff.

## 1.4 Deep Learning

30-sec answer: Deep learning is a subset of ML that uses neural networks with many layers to learn complex patterns, especially from images, text, and audio.

### Artificial Neural Networks (ANN)

- Inspired by biological neurons. Layers: Input → Hidden layer(s) → Output.
- Each neuron: weighted sum of inputs + bias → activation function (ReLU, Sigmoid, Tanh, Softmax).
- Training: forward pass → compute loss → backpropagation (gradients) → update weights using gradient descent.
- More hidden layers = "deep".

### Convolutional Neural Networks (CNN)

- Specialised for grid-like data (images).
- Layers: Convolution (filters detect features like edges) → Activation (ReLU) → Pooling (downsamples, e.g., max pooling) → Flatten → Fully connected → Output.
- Why CNN over ANN for images? Fewer parameters (weight sharing), captures spatial patterns, translation invariance.
- Uses: image classification, object detection, medical imaging.

⏩ Just name-drop: RNN/LSTM (sequences, text), Transformers (modern NLP).

### ML vs DL (common question)

||Machine Learning|Deep Learning|
|---|---|---|
|Feature extraction|Manual|Automatic|
|Data needed|Smaller datasets OK|Large datasets|
|Hardware|CPU often fine|GPU preferred|
|Interpretability|Easier|"Black box"|

## 1.5 Working with Data Sources

30-sec answer: Data comes in many formats; in Python we load it into a Pandas DataFrame for analysis.

```python
import pandas as pd

# CSV
df = pd.read_csv("data.csv")

# Excel
df = pd.read_excel("data.xlsx", sheet_name="Sheet1")

# JSON
df = pd.read_json("data.json")

# SQL Server / any SQL DB
import pyodbc   # or sqlalchemy
conn = pyodbc.connect("DRIVER={SQL Server};SERVER=srv;DATABASE=db;UID=u;PWD=p")
df = pd.read_sql("SELECT * FROM employees", conn)
```

- Structured (tables, SQL, CSV) vs Semi-structured (JSON, XML) vs Unstructured (text, images, audio).
- Other sources: APIs, web scraping, NoSQL (MongoDB), data warehouses.

## 1.6 Real-World Applications

- Healthcare: disease diagnosis from scans (CNN), drug discovery.
- Finance: fraud detection, credit scoring, algorithmic trading.
- E-commerce/Media: recommendation systems (Amazon, Netflix).
- Transport: self-driving cars, route optimization.
- NLP: chatbots, translation, sentiment analysis, voice assistants.
- Agriculture: crop disease detection, yield prediction.
- Manufacturing: predictive maintenance.

## 1.7 Scope of Data Science

- Demand across every industry (IT, healthcare, banking, retail, government).
- Roles: Data Analyst, Data Scientist, ML Engineer, Data Engineer, BI Developer, AI Researcher.
- Growing with big data, cloud, and generative AI. Also raises ethics concerns: privacy, bias, explainability.

---

# UNIT 2: Data Analysis

## 2.1 Data Definitions

- Element (observation/record): a single entity being studied (one row), e.g., one student.
- Variable (feature/attribute): a characteristic measured on each element (one column), e.g., marks, age.
- Dataset: collection of elements and variables.

### Data categorization

```
Data
├── Qualitative (Categorical)
│     ├── Nominal  (no order: gender, city)
│     └── Ordinal  (ordered: low/med/high, ratings)
└── Quantitative (Numerical)
      ├── Discrete   (countable: number of children)
      └── Continuous (measurable: height, temperature)
```

## 2.2 Levels of Measurement (NOIR)

| Level    | Property                       | Example                | Valid operations  |
| -------- | ------------------------------ | ---------------------- | ----------------- |
| Nominal  | Labels only                    | Blood group            | Mode, counts      |
| Ordinal  | Order, but gaps not meaningful | Satisfaction rating    | + Median          |
| Interval | Equal gaps, no true zero       | Temperature in °C      | + Mean, SD        |
| Ratio    | Equal gaps, true zero          | Height, weight, income | All, incl. ratios |

Trick: 0°C doesn't mean "no temperature" (interval); 0 kg means no weight (ratio).

## 2.3 Data Management and Indexing

- Data management: collecting, cleaning, storing, organizing, securing data. Includes handling missing values (drop / impute with mean-median-mode), duplicates, outliers, and inconsistent formats.
- Indexing: a structure that makes data lookup fast (like a book's index). In databases → B-tree indexes speed up queries; in Pandas → the index labels rows for fast access (`df.loc[]`, `df.iloc[]`).

## 2.4 Introduction to Statistical Learning & Python

- Statistical learning: a set of tools for understanding data — supervised (predict Y from X) and unsupervised (find structure in X).
- Python for DS: NumPy (arrays), Pandas (tables), Matplotlib/Seaborn (plots), SciPy/Statsmodels (statistics), Scikit-learn (ML).

## 2.5 Descriptive Statistics

Summarizes data you already have (vs inferential statistics, which draws conclusions about a population from a sample).

### Measures of central tendency

| Measure | Meaning       | Best used when              |
| ------- | ------------- | --------------------------- |
| Mean    | Average       | Symmetric data, no outliers |
| Median  | Middle value  | Skewed data / outliers      |
| Mode    | Most frequent | Categorical data            |

### Measures of dispersion (spread)

- Range = max − min
- Variance = average squared deviation from the mean
- Standard deviation = √variance (same unit as data)
- IQR = Q3 − Q1 (robust to outliers)
- Coefficient of variation = SD / mean (compares spread across different units)

### Measures of location

- Percentiles, quartiles (Q1, Q2, Q3), deciles. Median = Q2 = 50th percentile.
- Used in box plots.

⏩ Skewness (asymmetry) and kurtosis (tail heaviness). Positive skew → mean > median.

## 2.6 Basic Analysis Techniques

### Statistical hypothesis generation and testing

- Null hypothesis (H₀): no effect / no difference. Alternative (H₁): there is an effect.
- Significance level (α): usually 0.05 (the probability of a Type I error).
- p-value: probability of seeing data this extreme if H₀ is true. If p < α → reject H₀.
- Type I error: rejecting a true H₀ (false positive). Type II error: failing to reject a false H₀ (false negative).
- Steps: state H₀/H₁ → choose α → pick test → compute statistic & p-value → decide.

### Chi-Square (χ²) test

- For categorical variables.
- Test of independence: are two categorical variables related? (e.g., gender vs product preference.)
- Goodness of fit: does observed distribution match expected?
- Formula: χ² = Σ (O − E)² / E
- (O = observed, E = expected frequency.)

### t-Test

- Compares means when sample is small / population SD unknown.
- One-sample: sample mean vs known value.
- Independent (two-sample): means of two separate groups.
- Paired: same group before/after.
- Assumes approximately normal data.

### Analysis of Variance (ANOVA)

- Compares means of 3 or more groups (t-test is for 2).
- Uses F-statistic = variance between groups / variance within groups.
- One-way (one factor) vs two-way (two factors).
- Significant F tells you _some_ group differs, not which one (use post-hoc test like Tukey).
- Why not multiple t-tests? Inflates Type I error.

### Correlation analysis

- Measures strength and direction of a linear relationship between two numeric variables.
- Pearson's r: −1 to +1. (+1 perfect positive, 0 none, −1 perfect negative.)
- Spearman's rank: for ordinal or non-linear monotonic relationships.
- Correlation ≠ causation.

### Maximum Likelihood Estimation (MLE)

- Method to estimate model parameters by choosing values that make the observed data most probable.
- Write the likelihood L(θ) = P(data | θ), then maximize it (usually the log-likelihood).
- Example: MLE of the mean of a normal distribution = sample mean.
- Used in logistic regression, Naive Bayes, and many other models.

## 2.7 Data Analysis Techniques

### Regression analysis

- Models the relationship between a dependent variable (Y) and independent variable(s) (X).
- Types: Simple linear, Multiple linear, Polynomial, Logistic (despite the name, used for classification), Ridge/Lasso.
- Metrics: R², MSE, RMSE, MAE.

### Classification techniques

- Predict a category label.
- Algorithms: Logistic Regression, KNN, Decision Tree, Random Forest, Naive Bayes, SVM.
- Metrics: Accuracy, Precision, Recall, F1-score, Confusion matrix, ROC-AUC.
    - Precision = TP / (TP + FP) | Recall = TP / (TP + FN)

### Clustering

- Group similar items without labels.
- K-Means: choose k → assign points to nearest centroid → update centroids → repeat. Choose k via elbow method.
- Hierarchical: builds a tree (dendrogram). DBSCAN: density-based, finds arbitrary shapes + noise.
- Use: customer segmentation.

### Association rules analysis

- Find items that occur together (market-basket analysis). Rule: _{bread} → {butter}_.
- Support = how often the itemset appears.
- Confidence = P(B | A), how often B appears when A does.
- Lift = confidence / support(B); lift > 1 means positive association.
- Algorithm: Apriori (prunes using the rule that all subsets of a frequent itemset must be frequent).

---

# UNIT 3: Data Modelling

## 3.1 Introduction & Uses of Data Modelling

30-sec answer: A data model is an abstract representation of how data is organized, related, and stored. Data modelling is the process of creating that blueprint before building a database or system.

Uses of data modelling tools (e.g., ER/Studio, ERwin, MySQL Workbench, Lucidchart):

- Visualize structure and relationships clearly.
- Reduce errors and redundancy; improve data quality and consistency.
- Improve communication between business and technical teams.
- Speed up database design; generate SQL schema automatically.
- Support documentation and maintenance.

_(Note: in this unit "modelling" has two senses: designing data structures, and building statistical/ML models like regression & SVM. Be ready for both.)_

## 3.2 Three Perspectives of a Data Model

|Level|Audience|Content|
|---|---|---|
|Conceptual|Business stakeholders|High-level entities and relationships; no technical detail (what data?)|
|Logical|Analysts / architects|Attributes, primary/foreign keys, normalization; independent of DBMS (how organized?)|
|Physical|DBAs / developers|Tables, columns, data types, indexes, storage; specific to a DBMS (how stored?)|

Memory aid: Conceptual = _what_, Logical = _how it's structured_, Physical = _how it's implemented_.

## 3.3 Data Modelling Techniques

### Linear Regression

- Models Y as a linear function of X: Y = β₀ + β₁X + ε (multiple: Y = β₀ + β₁X₁ + β₂X₂ + …).
- Fit by Ordinary Least Squares (OLS) — minimizes the sum of squared residuals.
- Assumptions (LINE): Linearity, Independence of errors, Normality of errors, Equal variance (homoscedasticity). Also no multicollinearity in multiple regression.
- Evaluation: R² (proportion of variance explained), Adjusted R², RMSE.
- Pros: simple, interpretable. Cons: sensitive to outliers, only captures linear relations.

### Non-linear models

- Used when the relationship isn't a straight line.
- Examples: Polynomial regression, Exponential/Logarithmic, Decision trees / Random Forest, Neural networks, Kernel SVM.
- Polynomial regression is still "linear in parameters."
- Risk: higher complexity → overfitting.

### Support Vector Machines (SVM)

30-sec answer: SVM is a supervised algorithm that finds the hyperplane that best separates classes with the maximum margin.

- Hyperplane: decision boundary. Margin: distance between the hyperplane and the nearest points of each class. Support vectors: those nearest points (they define the boundary).
- Hard margin (no misclassification, needs separable data) vs soft margin (allows some errors; controlled by parameter C).
- Kernel trick: maps data into a higher-dimensional space to separate non-linear data without computing the transformation explicitly. Kernels: Linear, Polynomial, RBF (Gaussian), Sigmoid.
- Works for classification (SVC) and regression (SVR).
- Pros: effective in high dimensions, memory efficient. Cons: slow on very large datasets, sensitive to kernel/parameter choice, no direct probability output.

---

# UNIT 4: Data Manipulation and Visualization

## 4.1 Pandas and its Architecture

30-sec answer: Pandas is a Python library for data manipulation and analysis, built on top of NumPy. Its two core structures are Series and DataFrame.

- Architecture: NumPy arrays under the hood → Series (1D) → DataFrame (2D) → Index objects for labels.
- Handles missing data, file I/O (CSV, Excel, SQL), grouping, merging, time series.

## 4.2 Series and DataFrames

- Series: 1-D labelled array (one column). Has values + index.
- DataFrame: 2-D labelled table; each column is a Series; can hold different data types.

```python
import pandas as pd
s  = pd.Series([10, 20, 30], index=["a", "b", "c"])
df = pd.DataFrame({"name": ["A", "B"], "marks": [80, 90]})
```

## 4.3 Columns and Indexes

```python
df.columns                # column labels
df["marks"]               # select column
df[["name", "marks"]]     # multiple columns
df.set_index("name")      # set a column as index
df.reset_index()          # back to default index
df.loc["A"]               # label-based row access
df.iloc[0]                # position-based row access
df.rename(columns={"marks": "score"})
```

- `loc` = label, `iloc` = integer position.

## 4.4 Summary Statistics

```python
df.head()  df.tail()  df.shape  df.info()
df.describe()          # count, mean, std, min, quartiles, max
df.mean()  df.median()  df.std()  df.corr()
df.isnull().sum()      # missing values per column
df["col"].value_counts()
```

## 4.5 Data Alignment

- Pandas automatically aligns data by index labels during operations.
- If labels don't match, the result is NaN.

```python
s1 = pd.Series([1, 2, 3], index=["a", "b", "c"])
s2 = pd.Series([10, 20, 30], index=["b", "c", "d"])
s1 + s2   # a: NaN, b: 12, c: 23, d: NaN
s1.add(s2, fill_value=0)   # avoids NaN
```

## 4.6 Ranking & Sorting

```python
df.sort_values("marks", ascending=False)   # sort by column values
df.sort_index()                            # sort by index
df["marks"].rank(ascending=False)          # assign ranks (ties get average rank by default)
```

- `rank(method=...)`: `average`, `min`, `max`, `first`, `dense`.

## 4.7 Combining / Splitting DataFrames

| Operation          | Function                                   | Idea                  |
| ------------------ | ------------------------------------------ | --------------------- |
| Stack rows/columns | `pd.concat([df1, df2], axis=0 or 1)`       | Like SQL UNION (rows) |
| Join on key        | `pd.merge(df1, df2, on="id", how="inner")` | Like SQL JOIN         |
| Join on index      | `df1.join(df2)`                            | Index-based join      |

- Merge types (`how`): inner, left, right, outer.
- Splitting: boolean filtering (`df[df.age > 20]`), `df.iloc[:5]`, `np.array_split(df, 3)`, or `groupby` to split by category.

## 4.8 Reshaping

Changing the layout of the data without changing the data.

- `pivot` / `pivot_table`: long → wide (rows to columns, with aggregation).
- `melt`: wide → long.
- `stack` / `unstack`: move column labels to row index and vice versa.
- `transpose` (`.T`): swap rows and columns.

## 4.9 Grouping

Split → Apply → Combine pattern.

```python
df.groupby("dept")["salary"].mean()
df.groupby("dept").agg({"salary": ["mean", "max"], "age": "min"})
```

- Like SQL `GROUP BY`. Useful for aggregated summaries per category.

## 4.10 Data Visualization

Why visualize? Spot patterns, outliers, and trends quickly; communicate results. Libraries: Matplotlib (base), Seaborn (statistical, prettier), Plotly (interactive).

|Plot|Use for|Variable type|
|---|---|---|
|Scatter plot|Relationship/correlation between 2 numeric variables; outliers|Numeric vs numeric|
|Histogram|Distribution (shape, skew) of one numeric variable (binned)|Numeric|
|Bar chart|Compare values across categories|Categorical vs numeric|
|Pie chart|Proportions of a whole (use with few categories)|Categorical share|
|Line chart|Trends over time|Time series|
|Box plot|Median, quartiles, outliers|Numeric (by group)|
|Heatmap|Correlation matrix, intensity|Matrix|

```python
import matplotlib.pyplot as plt
plt.scatter(x, y)
plt.hist(data, bins=10)
plt.bar(categories, values)
plt.pie(sizes, labels=labels, autopct="%1.1f%%")
plt.show()
```

Common viva trap: _Histogram vs bar chart?_ → Histogram shows distribution of continuous data in bins (bars touch); bar chart compares discrete categories (bars separated).

---

# Final Checklist (tick these off)

Unit 1

- [ ] Data Science vs Analytics vs ML vs DL
- [ ] Supervised / Unsupervised / Reinforcement with examples
- [ ] ANN (layers, activation, backprop) and CNN (conv, pooling)
- [ ] How to load CSV / Excel / SQL in Python
- [ ] 3–4 real-world applications

Unit 2

- [ ] Variable types + NOIR levels
- [ ] Mean/median/mode, variance, SD, quartiles
- [ ] Hypothesis testing: H₀, p-value, Type I/II errors
- [ ] When to use Chi-square vs t-test vs ANOVA
- [ ] Correlation (Pearson) and MLE idea
- [ ] Regression, classification, clustering (K-Means), association rules (support/confidence/lift)

Unit 3

- [ ] Conceptual vs logical vs physical models
- [ ] Linear regression + assumptions
- [ ] Non-linear models and overfitting
- [ ] SVM: hyperplane, margin, support vectors, kernel trick

Unit 4

- [ ] Series vs DataFrame, `loc` vs `iloc`
- [ ] `describe()`, alignment, sort/rank
- [ ] concat vs merge, pivot vs melt, groupby
- [ ] Which plot for which situation

---

## Quick "When to use which test" cheat sheet

| Situation                                       | Test                |
| ----------------------------------------------- | ------------------- |
| Two categorical variables, related?             | Chi-square          |
| Compare 2 group means                           | t-test              |
| Compare 3+ group means                          | ANOVA               |
| Linear relationship between 2 numeric variables | Pearson correlation |
| Estimate model parameters                       | MLE                 |

Good luck with the viva! 🎯