# EDA_Used_Cars_Dataset
An Exploratory Data Analysis (EDA) repository for a used cars dataset, analyzing key factors that drive vehicle pricing—including age, mileage, fuel type, transmission, and brand reputation. Features data cleaning, feature correlation, and key visual insights to help understand market trends and predict resale values.

Project Overview & EDA Workflow
1. Data Loading & Initial Inspection
   
   >pd.read_csv(): Imports the raw dataset from a CSV file into a pandas DataFrame object for manipulation.
   
   >df.head() / df.tail(): Displays the first 5 and last 5 rows of the dataset to provide a quick visual overview of the features and data values.
   
   >df.info(): Shows structural metadata, including total rows, column names, non-null counts, and data types (int64, float64, object).
   
   >df.describe(): Generates summary statistics for numerical features, such as mean, standard deviation, minimum, maximum, and quartile values.
   
2. Data Cleaning & Preprocessing
   
   >df.duplicated().sum() / df.drop_duplicates(): Checks for duplicate rows across the dataset and removes them to prevent data leakage or biased results.
   
   >str.strip().str.title(): Standardizes categorical text data by stripping leading/trailing whitespace and converting strings to Title Case.
   
   >df.unique(): Displays distinct values per categorical column to spot inconsistencies, typos, or unexpected entries.
   
   >df.isnull().sum() / df.dropna(): Detects missing values per feature and drops rows containing missing data.
   
3. Exploratory Data Analysis & Visualization
   
- Univariate Analysis: Examines individual variables in isolation.
  
     >sns.histplot(..., kde=True): Plots frequency distributions for numerical variables alongside a Kernel Density Estimate (KDE) curve.
     
     >sns.countplot(): Displays value counts for categorical variables using bar charts.
     
- Bivariate & Multivariate Analysis: Examines relationships between two or more variables.
  
     >sns.scatterplot(): Plots two continuous variables (e.g., Mileage_kmpl vs. Price_INR) to identify trends and visual relationships.
     
     >sns.pairplot(): Generates a matrix of scatter plots across all numerical features to visualize pairwise relationships simultaneously.
     
     >sns.heatmap(df.corr()): Displays a correlation matrix representing linear relationships between numerical variables using color coding.
     
     >sns.boxplot(): Displays the five-number summary (minimum, Q1, median, Q3, maximum) of numerical features to identify outliers.
     
4. Feature Encoding & Export
   
   >LabelEncoder(): Encodes categorical string variables into numeric integers required by machine learning algorithms.
   
   >pickle.dump(): Serializes the processed DataFrame to disk as a binary .pkl file.
   
   >df.to_csv(..., index=False): Exports the cleaned dataset into a final CSV file without saving index numbers.
   
