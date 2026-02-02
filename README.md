Project Objective
      This dataset contains information about several high schools and colleges in New York City, including their average scores and percent of students tested. The main goal is to explore patterns of student performance 
according to their average scores and participation across schools and boroughs. 

Dataset Description
Column                    Description
school_name               Name of the school
borough	                  NYC borough where the school is located
building_code	            Unique code for the school building
average_math	            Average math score of students
average_reading	          Average reading score of students
average_writing	          Average writing score of students
percent_tested	          Percentage of students who took the test

Data Validation
* The percent_tested column has missing values, which were filled with mean to avoid errors
* All column names were capitalized for consistency.
* All numeric and categorical columns are in the correct format.
* There were no outiler in numeric columns that could skew results.
   
Key Questions
* Which schools will be top performing schools?
* Which building code has the highest participation rate?
* Do schools are located in which area the most?
* Does higher test participation correlate with higer scores?

Insights
* Most schools in the dataset are located in Brooklyn.
* There is a positive correlation between percent tested and average scores of each school.
* Stuyvesant High Scool emerges as the highest performing school, Staten Island follow as a second and Bronx High School become third one.
* Participation rates are significantly high in M895, R440, Q180, M873 and Q798 building codes.

Data Source : Kaggle
