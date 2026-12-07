# Students Performance Analysis – Python EDA

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Students Performance dataset using Python.

The analysis explores students' academic scores in Mathematics, Reading, and Writing and examines how different factors such as gender, parental education, lunch type, and test preparation are associated with academic performance.

## 🎯 Project Objective

The main objectives of this project are:

- Explore and understand students' academic performance.
- Analyze average scores in Mathematics, Reading, and Writing.
- Compare academic performance across genders.
- Understand the relationship between test preparation and student scores.
- Explore the association between parental education, lunch type, and academic performance.
- Identify meaningful patterns and insights through data visualization.

## 📂 Dataset Information

- **Dataset Name:** Students Performance in Exams
- **Total Records:** 1,000
- **Total Columns:** 8

### Dataset Features

| Column | Description |
|---|---|
| Gender | Gender of students |
| Race/Ethnicity | Group classification |
| Parental Level of Education | Education level of parents |
| Lunch | Type of lunch received |
| Test Preparation Course | Whether students completed test preparation |
| Math Score | Mathematics marks |
| Reading Score | Reading marks |
| Writing Score | Writing marks |

## 🛠️ Tools & Libraries Used

- **Python** – Programming language
- **Jupyter Notebook** – Development environment
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization

## 🔍 Analysis Performed

- Data loading and inspection
- Dataset structure and summary statistics
- Checking missing and duplicate values
- Gender-wise performance analysis
- Subject-wise average score analysis
- Parental education analysis
- Lunch type analysis
- Test preparation course analysis
- Group-wise performance comparisons
- Data visualization using Matplotlib and Seaborn

## 📊 Project Visualizations

### 1. Dataset Overview

![Dataset Overview](dataset_overview.png)

### 2. Gender Analysis

![Gender Count](gender_analysis.png)

### 3. Subject-wise Performance Analysis

![Subject-wise Performance](subject_analysis.png)


## 📈 Key Observations

1. The dataset contains 1,000 student records and 8 columns.
2. Female students performed better in Reading and Writing on average, while male students performed better in Mathematics.
3. Reading had the highest average score (69.169), followed by Writing (68.054).
4. Mathematics had the lowest average score (66.089).
5. Students who completed the test preparation course generally achieved better scores.
6. Students with standard lunch had higher average scores than students with free/reduced lunch.
7. Students whose parents had higher education levels generally showed better academic performance.
8. Group E showed strong academic performance compared with other groups.

## 📝 Conclusion

Through this exploratory data analysis, I found that students' academic performance varies across different factors such as gender, parental education, lunch type, and test preparation.

Reading had the highest average score, while Mathematics had the lowest. Female students performed better in Reading and Writing, whereas male students performed better in Mathematics.

Students who completed the test preparation course generally achieved better scores. Parental education and lunch type also showed an association with students' academic performance.

Overall, this analysis helped me understand the factors associated with students' performance and identify patterns across different groups.

## 📁 Repository Contents
- `StudentsPerformance.csv` - The dataset CSV file is included in this repository along with the Jupyter Notebook and other project files.
- `Students dataset practice.ipynb` – Complete Jupyter Notebook containing Python code, analysis, and visualizations.
- `README.md` – Project documentation.
- `dataset_overview.png` – Dataset overview screenshot.
- `gender_analysis.png` – Subject-wise performance visualization.
- `subject_analysis.png` – Gender-wise performance visualization.

## ▶️ How to Run This Project

1. Clone or download this repository.
2. Install the required Python libraries:

   `pip install pandas numpy matplotlib seaborn`

3. Open the notebook using Jupyter Notebook.
4. Run the notebook cells to explore the analysis.

