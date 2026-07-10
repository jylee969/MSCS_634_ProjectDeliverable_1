Project 1: Data Collection, Cleaning, and Exploration 

Dataset Summary and Key Insights: 

For Project Deliverable 1, I have chosen a credit risk dataset. This dataset contains 12 columns and 32,581 rows, which satisifies the project's requirement. This dataset identifies whether a person is in loan default (labeled as 1) or not (labeled as 0). The dataset has a mixture of categorical and numerical features, where some can be used as key features in determning loan status. 

First, insights will be provided regarding income, age, and loan amount distributions. Income distribution is highly skewed to the right. Most borrowers earn under 100K and most outliers exist greater than 250K. As for age distribution, most borrowers are between 20 and 30 years of age. As for loan amount distribution, most borrowers take out loans around 10K and then around 5K.

Next, let us explore loan intent and grade, relationship between income and loan amount, and relationship between interest rate and loan status. For loan intent, most people borrow for education and medical related reasons. Next are venture and personal related reasons. Most people have loan grades of A and B. Most people between 0 and 250K do not have loan defaults and it seems there people with less income are more likely to have loan defaults. People under loan default have higher interest rate compared to people who are not under loan default.

Lastly, let us explore the correlation results. A person's credit history length is highly positively correlated with a person's age. So as a person is older, credit history length is greater, which makes sense. There are fair correlations between loan_percent_income (loan_amnt/person_income) and loan_amnt, and cb_person_default_on_file and loan_int_rate. This makes sense as loan_amnt is dependent on loan_percent income and if a person with longer default is likely to have a higher loan interest rate.

Steps Taken in Data Cleaning and Exploration:

Data cleaning of different methods were performed. First, missing values were handled by imputing numeric columns with median. Then duplicates were removed. Then to deal with inconsistencies, Y/N was converted to 1/0 for cb_person_default_on_file column to stay consistent with loan_status column containing 0s and 1s, and employment length was converted to integer values as values contained both whole numbers and decimals. Then noisy data was addressed with features of person_age, person_income, loan_int_rate, and loan_amnt. 

Dataset was explored visually using different methods. First, histogram of plots of age, income, and loan amount were provided. Then outliers of income and loan amount were identified using boxplots. Then bar charts of categorical featurs such as loan intent and loan grade were provided. Then scatterplot was provided to show relationship between income and loan amount as well as boxplot showing relationship betweeen interest rate and loan status. Lastly, heatmap was provided to display correlations of different features. 

Challenge Encountered: 

One challenge that I encountered was dealing with inconsistencies. It was addressed by convering Y/N to 1/0 for cb_person_default_on_file column to stay consistent with loan_status column and converting employment length column to integers. 

