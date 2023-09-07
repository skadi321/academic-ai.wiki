These are the contents of my undergraduate thesis(Croatian).

# Application of machine learning techniques for academic success prediction
## Problem Formulation
The problem is formulated as a three-category classification task (dropout, enrolled, and graduate) at the end of the normal duration of the course.
##  Data collection, assessment, and management
Dataset is the result of paper _Predicting Student Dropout and Academic Success_ by _Valentim Realinho_, _Jorge Machado_, _Luís Baptista_ and _Mónica V. Martins_. "_The data are collected in three different formats: (i) as Microsoft Access databases from CNAES; (ii) as comma-separated values (CSV) files from the AMS; and (iii) as manual data collected from the site of PORDATA concerning macroeconomics data.... 
Process involved these 4 steps.
1. Prepare National Competition Data. The data relating to the National Competition
for Access to Higher Education (CNAES) are received, every year, after the results
of the competition, as a Microsoft Access database. We developed a Visual Basic
for Applications (VBA) program that collects, from the different Microsoft Access
databases (one for each year), the information needed and exports a CSV file (competition.csv) that contains one row for each student with fields related to the group
“Data at Enrollment” described in Table 1.

2. Prepare Student Records Data. In this step, the CSV received from the AMS with
students’ records is prepared to be processed in the next steps. This file contains
13,992 rows and 398 columns, with a significant number of rows and columns that
are duplicated or irrelevant to our study. To resume, this step comprises the deletion
of students’ records enrolled in old courses that do not currently accept enrollments,
the deletion of students’ records with irrelevant ways of enrollment such as Erasmus,
the selection and renaming of relevant columns, and the elimination of duplicated
rows. At the end of this step, all data related to the groups “Demographics Data” and
“Socioeconomics Data” (see Table 1) are gathered to be used in the next steps.

3. Prepare Student Evaluations Data. In this step, the CSV file with all the information
related to the evaluation attempts of students is processed. For each student that
results from the processing in the previous step, the attributes related to the groups
“Academic data at the end of 1st semester” and “Academic data are calculated at the
end of 2nd semester” (see Table 1).

4. Merge and Preprocessing Data. All data gathered in the previous steps are merged into
one single dataset in which are added the attributes related to “Macroeconomics Data”.
Then, we performed rigorous data preprocessing to handle anomalies, unexplainable
outliers, and missing values. Finally, each student is classified as a dropout, enrolled,
or graduate depending on their situation at the end of the normal duration of the
course (3 years, except Nursing which has 4 years). The result is the final dataset,
available at https://doi.org/10.5281/zenodo.5777339 (accessed on 10 October 2022).
_ 
## Exploratory data analysis and visualization

Correlations are shown on image below(Labels are in Croatian)
![Heatmap](https://github.com/skadi321/academic-ai/assets/31631877/95376fd1-424b-42c8-a574-a434bcb9917a)

It is important to notice that that target class is not evenly distributed, as shown below.
![Figure_2](https://github.com/skadi321/academic-ai/assets/31631877/dae91987-f1df-43d6-8d00-2eda641df7da)

##  Model selection and training
There will be three models used:
* Decision Trees
* K-Nearest Neighbors
* Neural Networks
Data will be split:
* Training - 80%
* Test - 15%
* Validation - 5%
Metric used to evaluate models:
F1 score



