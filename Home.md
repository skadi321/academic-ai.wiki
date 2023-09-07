These are the contents of my undergraduate thesis.

# Application of machine learning techniques for academic success prediction
## Problem Description 
### Problem Formulation
The problem is formulated as a three-category classification task (dropout, enrolled, and graduate) at the end of the normal duration of the course.
###  Data collection, assessment, and management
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

### Dataset Description
Below is a table with attributes
| Attribute Name                    | Possible Values                                        |
|-----------------------------------|--------------------------------------------------------|
| Marital Status                    | 1—Single<br>2—Married<br>3—Widowed<br>4—Divorced<br>5—Cohabiting<br>6—Legally Separated |
| Application Type                  | 1—Phase 1—general quota<br>2—Regulation No. 612/93<br>3—Phase 1—special quota (Azores Island)<br>4—Graduates from other higher courses<br>5—Regulation No. 854-B/99<br>6—International Student (undergraduate)<br>7—Phase 1—special quota (Madeira Island)<br>8—Phase 2—general quota<br>9—Phase 3—general quota<br>10—Regulation No. 533-A/99, point b2) (Different Plan)<br>11—Regulation No. 533-A/99, point b3 (Other Institution)<br>12—Older than 23 years<br>13—Transfer<br>14—Change of direction/study<br>15—Technological specialization graduates<br>16—Change of institution/direction<br>17—Short cycle graduates<br>18—Change of institution/direction (International) |
| Application Number (ordinal)     | Positive integer                                      |
| Faculty                           | 1—Biofuel Production Technologies<br>2—Animation and Multimedia Design<br>3—Social Work (evening classes)<br>4—Agronomy<br>5—Communication Design<br>6—Veterinary Nursing<br>7—Computer Engineering<br>8—Equestrianism<br>9—Management<br>10—Social Work<br>11—Tourism<br>12—Nursing<br>13—Oral Hygiene<br>14—Advertising and Marketing Management<br>15—Journalism and Communication<br>16—Primary Education<br>17—Management (evening classes) |
| Day/Evening Classes               | 1—Day<br>0—Evening                                     |
| Previous Education                | 1—Secondary Education<br>2—Higher Education—undergraduate degree<br>3—Higher Education—diploma<br>4—Higher Education—master's degree<br>5—Higher Education—doctorate<br>6—Different levels of higher education<br>7—12th year of schooling—incomplete<br>8—11th year of schooling—incomplete |
| Nationality                       | 1—Portuguese<br>2—German<br>3—Spanish<br>4—Italian<br>5—Dutch<br>6—English<br>7—Lithuanian<br>8—Angolan<br>9—Cape Verdean<br>10—Guinean<br>11—Mozambican<br>12—São Toméan<br>13—Turkish<br>14—Brazilian<br>15—Romanian<br>16—Moldovan<br>17—Mexican<br>18—Ukrainian<br>19—Russian<br>20—Cuban<br>21—Colombian |
| Mother's Education                        | 1—Secondary Education<br>2—Higher Education—undergraduate degree<br>3—Higher Education—diploma<br>4—Higher Education—master's degree<br>5—Higher Education—doctorate<br>6—Different levels of higher education<br>7—12th year of schooling—incomplete<br>8—11th year of schooling—incomplete<br>9—7th grade (old system)<br>10—Other—11th year of schooling<br>11—2nd year of complementary high school course<br>12—10th year of schooling<br>13—General trade course<br>14—3rd cycle basic education (9th/10th/11th grade) or equivalent<br>15—Complementary high school course<br>16—Technical-vocational course<br>17—Complementary high school course—incomplete<br>18—7th year of schooling<br>19—2nd cycle general high school course<br>20—9th year of schooling—incomplete<br>21—8th year of schooling<br>22—General administration and commerce course<br>23—Supplementary accounting and administration<br>24—Unknown<br>25—Cannot read or write<br>26—Can read without completing 4 years of schooling<br>27—Primary education 1st cycle (4th/5th year) or equivalent<br>28—Primary education 2nd cycle (6th/7th/8th year) or equivalent<br>29—Technological specialization course<br>30—Higher Education—diploma (1st cycle)<br>31—Specialized higher education study course<br>32—Professional higher education technical course<br>33—Higher Education—master's degree (2nd cycle)<br>34—Higher Education—doctorate (3rd cycle) |
| Father's Education                | Same as mother's education                              |
| Mother's Occupation                       | 1—Student<br>2—Legislative and executive officials, directors, managers, and executive managers<br>3—Intellectual and scientific professionals<br>4—Technicians and associate professionals<br>5—Clerical support workers<br>6—Service and sales workers, and protective services and sales workers<br>7—Agricultural and skilled agricultural, forestry, and fishery workers<br>8—Craft and related trades workers<br>9—Plant and machine operators, and assemblers<br>10—Elementary occupations<br>11—Armed forces occupations<br>12—Other situations; 13—(empty)<br>14—Armed forces officers<br>15—Armed forces non-commissioned officers<br>16—Other ranks of the armed forces<br>17—Directors of administrative and commercial services<br>18—Directors of hotels, restaurants, trade, and other services<br>19—Professionals in physical sciences, mathematics, engineering, and related techniques<br>20—Health professionals<br>21—Teaching professionals<br>22—Finance, accounting, administrative organization, and public and commercial relations specialists<br>23—Science and engineering associate professionals<br>24—Health associate professionals<br>25—Associate professionals in legal, social, cultural, and related services<br>26—Information and communications technology technicians<br>27—Office clerks, general and keyboard clerks, and other clerical support workers<br>28—Data processing, accounting, statistical, financial, and insurance clerks, and correspondents in finance and insurance services and related records clerks<br>29—Other administrative associate professionals<br>30—Service workers and sellers<br>31—Sales workers<br>32—Personal care workers and related workers<br>33—Protective services workers<br>34—Market-oriented skilled agricultural and fishery workers<br>35—Farmers and skilled agricultural, forestry, and fishery workers<br>36—Skilled building and construction trades workers, and related trades workers<br>37—Skilled metal, machinery, and related trades workers<br>38—Skilled electrical and electronics trades workers<br>39—Food processing, woodworking, garment, and other craft and related trades workers<br>40—Stationary plant and machine operators, and assemblers<br>41—Assemblers<br>42—Drivers and mobile plant operators<br>43—Unskilled agricultural, livestock, and fisheries workers, and forestry and related workers<br>44—Unskilled extraction and construction workers, and workers in manufacturing and transport<br>45—Kitchen helpers<br>46—Street vendors (excluding food) and street service providers<br>
| Father's Occupation               | Same as mother's occupation                             |
| Moved Out of Home                | 1—Yes<br>0—No                                          |
| Special Educational Needs         | 1—Yes<br>0—No                                          |
| Debtor                            | 1—Yes<br>0—No                                          |
| Paid Educational Costs            | 1—Yes<br>0—No                                          |
| Gender                            | 1—Female<br>0—Male                                     |
| Scholarship                       | 1—Yes<br>0—No                                          |
| Age at Enrollment                 | Non-negative integer                                   |
| International Student             | 1—Yes<br>2—No                                          |
| Number of Credit Courses (1st semester) | Non-negative integer                          |
| Number of Enrolled Courses (1st semester) | Non-negative integer                     |
| Number of Evaluations (1st semester)       | Non-negative integer                                  |
| Number of Passed Courses (1st semester)    | Non-negative integer                                  |
| Average Grade (1st semester)               | Decimal number from 1 to 20                           |
| Courses without Evaluations (1st semester) | Non-negative integer                                  |
| Number of Credit Courses (2nd semester)    | Non-negative integer                                  |
| Number of Enrolled Courses (2nd semester)  | Non-negative integer                                  |
| Number of Evaluations (2nd semester)       | Non-negative integer                                  |
| Number of Passed Courses (2nd semester)    | Non-negative integer                                  |
| Average Grade (2nd semester)               | Decimal number from 1 to 20                           |
| Courses without Evaluations (2nd semester) | Non-negative integer                                  |
| Unemployment Rate                         | Non-negative decimal number                           |
| Inflation                                 | Decimal number (percentage)                          |
| GDP                                       | Decimal number (percentage)                          |




### Exploratory data analysis and visualization

Correlations are shown on image below(Labels are in Croatian)
![Heatmap](https://github.com/skadi321/academic-ai/assets/31631877/95376fd1-424b-42c8-a574-a434bcb9917a)

It is important to notice that that target class is not evenly distributed, as shown below.
![Figure_2](https://github.com/skadi321/academic-ai/assets/31631877/dae91987-f1df-43d6-8d00-2eda641df7da)

###  Model selection and training
There will be three models used:
* Decision Trees
* K-Nearest Neighbors
* Neural Networks
Data will be split:
* Training - 80%
* Test - 15%
* Validation - 5%
Metric used to evaluate models:
* F1 score
## Implementation
### Libaries
* numpy
* pandas
* matplotlib.pyplot
* seaborn
* sklearn.preprocessing.LabelEncoder
* sklearn.model_selection.train_test_split
* sklearn.metrics.confusion_matrix
* sklearn.metrics.f1_score
* sklearn.neighbors.KNeighborsClassifier
* sklearn.preprocessing.StandardScaler
* tensorflow
* tensorflow.keras
* tensorflow.keras.layers
* sklearn.tree.DecisionTreeClassifier
### Decision Trees
| Atribute  | Value |
|----------|----------|
| Hyperparameter | Tree Depth |
| Best hyperparameter value |    6     |
| Best F1 score |    0.73    |
| F1 score graph   | ![F1graph](https://github.com/skadi321/academic-ai/assets/31631877/c2b91f64-84ee-4829-8068-2c538808dace) |
| Matrix of confusion (6) |  ![depth6](https://github.com/skadi321/academic-ai/assets/31631877/80b4a11b-e05b-4ac8-ba30-3d8139cf635d) |

[Source code](https://github.com/skadi321/academic-ai/blob/main/Source%20Code/DecisionTree.py) 
### K-nearest Neighbours
| Atribute  | Value |
|----------|----------|
| Hyperparameter | Numbers of neighbours considered |
| Best hyperparameter value |    8     |
| Best F1 score |    0.67    |
| F1 score graph   | ![susjedigraf](https://github.com/skadi321/academic-ai/assets/31631877/9b387214-47d9-484e-b984-e07e4881a3b2) |
| Matrix of confusion (8) | ![confusion_matrix_n_neighbors_8](https://github.com/skadi321/academic-ai/assets/31631877/5d68816a-0f4a-4cb1-9cae-aa17e8f1d598)  |

[Source code](https://github.com/skadi321/academic-ai/blob/main/Source%20Code/NearestNeghbour.py) 
### Neural Networks
| Atribute  | Value |
|----------|----------|
| Hyperparameter | Numbers of layers |
| Best hyperparameter value |    2     |
| Best F1 score |    0.75    |
| F1 score graph   | ![F1graf](https://github.com/skadi321/academic-ai/assets/31631877/e131b706-41ba-42c3-b5b6-b92ad3790556) |
| Matrix of confusion (2) |  ![nn2](https://github.com/skadi321/academic-ai/assets/31631877/5a76060f-74f2-477f-bf22-935c78836a13) |

[Source code](https://github.com/skadi321/academic-ai/blob/main/Source%20Code/NeuralNetwork.py) 



