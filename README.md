# Titanic Passenger Data Analysis

## 1. Objective
The objective of this project is to perform Exploratory Data Analysis (EDA) on the Titanic passenger dataset to identify key demographic and ticket-related factors—such as gender, age group, passenger class, and fare—that influenced passenger survival.

## 2. Problem Statement
During the Titanic disaster, survival rates varied significantly across different groups of passengers. This project analyzes historical passenger records to uncover survival patterns and present clear visual insights using Python.

## 3. Dataset Description
* **Dataset:** Titanic Passenger Dataset (`891` rows, `12` columns)
* **Key Features Used:**
  * `Survived`: Target variable (`0` = Did Not Survive, `1` = Survived)
  * `Pclass`: Ticket class (`1` = 1st Class, `2` = 2nd Class, `3` = 3rd Class)
  * `Sex`: Gender of the passenger
  * `Age`: Age in years (grouped into `AGEGROUP` brackets)
  * `SibSp` & `Parch`: Family members aboard
  * `Fare`: Ticket price paid
  * `Embarked`: Port of embarkation

## 4. Tools & Libraries Used
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
* **Platform:** Jupyter Notebook

## 5. Methodology (Data Cleaning & Analysis)
1. **Data Inspection:** Checked dataset shape, column data types, and missing values using `.info()` and `.isnull().sum()`.
2. **Handling Missing Values:**
   * Dropped the `Cabin` column due to a high number of missing values (`687` nulls).
   * Filled missing values in `Age` using the column mean.
   * Removed remaining rows with missing values (`Embarked`) using `dropna()`.
3. **Feature Grouping:** Created `AGEGROUP` categories to compare survival percentages across age brackets.
4. **Exploratory Visualization:** Built bar charts and scatter plots using Matplotlib and Seaborn to analyze distributions and survival trends.

## 6. Key Insights
* **Gender Impact:** Female passengers had a much higher survival rate than male passengers.
* **Class & Fare Impact:** First-class passengers and those who paid higher fares had noticeably higher survival rates across age groups.
* **Age Group Trend:** Younger age groups recorded higher survival percentages compared to older adult brackets.

## 7. Conclusion
Exploratory Data Analysis confirms that passenger gender, socio-economic class (`Pclass`), fare paid, and age group were the strongest factors influencing survival on the Titanic.
