# Titanic-Passenger-Survival-engine

## 1. Project Title - Titanic Passenger Survival Analysis and Prediction System

## 2. Problem Statement
The sinking of the Titanic is one of the most infamous shipwrecks in history.

On April 15, 1912, during her maiden voyage, the widely considered “unsinkable” RMS Titanic sank after colliding with an iceberg. Unfortunately, there weren’t enough lifeboats for everyone onboard, resulting in the death of 1502 out of 2224 passengers and crew.

Some passenger characteristics such as age, sex, passenger class, ticket fare and family relationships may have played a role in determining survival outcomes.

The problem I am trying to solve is,**'What sort of people aboard the Titanic were likely to survive?,using passenger data (ie name, age, gender, socio-economic class, etc).**

This project therefore seeks to demonstrate how data analysis, database management and data visualizations can be applied to an existing historical dataset to generate meaningful insights and predictive outcomes.

## 3. Project Objectives
**General Objective**
To develop a data analysis and machine learning solution that examines passenger survival patterns and predicts survival outcomes using historical Titanic passenger data.

**Specific Objectives**
- To examine, clean and organize the existing Titanic passenger dataset using Microsoft Excel and MySQL for subsequent analysis.
- To design and implement a MySQL database for storing, managing and querying the provided passenger records.
- To perform data preprocessing and exploratory data analysis using Python to identify patterns and relationships between passenger characteristics and survival outcomes.
- To develop and interactive Tableau dashboards for exploring passenger demographics, survivval distributions and relationships between passenger characteristics and survival outcomes.
- To develop and evaluate supervised machine learning models using Python to predict passenger survival based on historical passenger information.

## 4. Proposed Solution
This proposed solution helps me to develop a Titanic Passenger Survival Analysis and Prediction System that utilizes the existing passenger dataset provided by Kaggle to investigate passenger survival patterns and predict survival outcomes.

The system will integrate Excel, MySQL, Python and Tableau to perform different stages of data analysis and protective modelling.

Step 1: Excel - Understanding the data
I will use Excel to start examining the provided dataset.For example:
- How many passengers are recorded?
- Which columns contain missing values?
- What is the distribution of passengers by sex and class?

Step 2: MySQL - Organizing the data
I can create a database and store passenger records in structured tables.
I can ask questions using MySQL like;
```SQL
SELECT Sex, COUNT(*)
FROM passengers
GROUP BY Sex;
```
This will help me understand passenger distributions.

Step 3: Python - Analyzing and Predicting
I can use Python to clean and prepare the data, investigate relationships and train machine learning models.
For example, I can investigate whether passenger class and age are associated with survival.

Step 4: Tableau - Communicating findings
I can develop several dashboards showing:
- Overall survival distribution
- Survival rates by sex
- Survival rates by passenger class
- Survival patterns across age groups
- Other relevant passenger characteristics

Step 5: Machine Learning - Generating predictions
The trained model makes predictions on the separate Kaggle test dataset.
I can export the predictions into a CSV file for submission.

## 5. System Features
**1. Data Inspection and Preliminary Analysis (Excel)**
- Calculate the total number of passenger records.
- Determine the number of passengers who survived and those who didn't.
- Identify & investigate duplicate records.
- Examine missing values in passenger records.
- Use Pivot Tables and charts to explore passenger distributions and survival patterns.

**2. Database Management and SQL Analysis (MySQL)**
- Create a database and tables for storing passenger information.
- Import the provided datasets.
- Retrieve and filter passenger records using SQL queries.
- Calculate passenger counts and survival rates using aggregate functions.
- Analyze survival patterns based on passenger characteristics.

**3. Data Analysis and Predictive Modelling (Python)**
- Clean and preprocess passenger data.
- Handle missing values and categorical values.
- Train supervised machine learning models to predict passenger survival.
- Generate survival predictions for the test dataset.

**4. Data Visualization and Reporting (Tableau)**
- Display overall passenger survival statistics.
- Visualize survival rates by sex and passenger class.
- Compare survival patterns across different age groups.
- Present passenger demographic distributions.
- Develop interactive dashboards for exploring analytical findings.

## 6. Data Requirements
**1. Data Source**
This project will utilize the publicly available Titanic passenger dataset provided by Kaggle through its Titanic: Machine Learning from Disaster competiton.

**Required datasets**
1. **train.csv**: Contains 891 passenger records, including passenger characteristics and their actual survival outcomes.Its used for data analysis and machine learning model training.
2. **test.csv**: Contains 418 passenger records without survival outcomes.Its used to generate predictions using the trained machine learning model.
3. **gender_submission.csv**: Provides a reference for the required Kaggle submission format, containing passenger identifiers and survival predictions.

**Data fields**
- PassengerId
- Survived
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked

**Data Usage**
The provided datasets will be used for preliminary analysis in Excel, structured storage and querying in MySQL, data preprocessing and predictive modelling in Python, and interactive visualization in Tableau.

## 7. Technology Stack
**1. Microsoft Excel**
- Initial data inspection and validation.
- Identification of missing values and potential duplicates.
- Preliminary data analysis using formulas and pivot tables.

**2. MySQL**
- Creation and management of a structured passenger database.
- Storage and organization of passenger records.
- Data retrieval, filtering and analysis using SQL queries.

**3. Python**
- Pandas: Data manipulation and analysis
- NumPy: Numerical operations and calculations
- Scikit-learn: Machine learning model development and evaluation

**4.Tableau**
- Development of interactive dashboards
- Visualizations of passenger demographics and survival patterns
- Presentation of analytical findings

**Git and GitHub**
-Version control and project hosting

## 8. Project Methodology
**1. Data Acquisition**
- Obtain the Titanic passenger datasets from Kaggle and inspect the datasets to understand their structure and variables.

**2. Data Inspection and Cleaning (Excel)**
- Examine passenger records, identify missing values and investigate potential duplicates. Also calculate passenger counts and survival statistics where possible and last but not least perform preliminary analysis using Pivot tables.

**3. Database Creation and SQL Analysis (MySQL)**
- Create a structured database for storing passenger information, import and organize passenger records.
- Perform data retrieval and filtering using SQL queries and also calculate passenger counts & survival rates.

**4. Data Analysis and Preprocessing (Python)**
- Load and prepare the passenger datasets, handle missing values, convert categorical variables into numerical representations where necessary and finally perform exploratory data analysis to identify survival patterns.

**5. Machine Learning Model Development**
- Split the training dataset into training and validation sets.
- Develop and train supervised machine learning models.
- Evaluate model performance.
- Select an appropriate model for generating survival predictions.

**6. Data Visualization and Prediction (Tableau and Python)**
- Develop interactive Tableau dashboards to present passenger demographics and survival patterns.
- Apply the selected machine learning model to the test dataset.
- Generate survival predictions and export the results in the required kaggle submission format.

## 9. Project Scope
**Within Scope**
- Inspecting & cleaning passenger records using Micrososft Excel
- Creating & managing a passenger database using MySQL
- Analyzing passenger information and developing machine learning models using Python
- Creating interactive dashboards using Tableau to present passenger survival patterns

**Outside Scope**
The project will be limited to the passenger information available in the Kaggle datasets.It will not involve collecting new historical data or investigating the actual causes of the Titanic disaster.

## 10. Project Summary
The Titanic Passenger Survival Analysis adn Prediction System aims to demonstrate how data analytics and machine learning can be used to explore historical passenger information and predict survival outcomes.

Using the existing datasets provided by Kaggle, the project will integrate Microsoft Excel, MySQL, Python and Tableau to inspect, organize, analyze & visualize passenger records.

Through this process, the project will identify patterns associated with passenger survival, develop and evaluate a machine learning model, and generate predictions for passengers whose survival outcomes are unknown.

Ultimately, the project will demonstrate how different data technologies can work together to transform existing data into meaningful insights and useful predictions.

