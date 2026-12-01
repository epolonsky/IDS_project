By: Elena Polonsky 00001623036, Skye La Rosa 00001610133, Ashley Foster 00001727047

# Machine Learning Architectural Decision Record and Final Report

## 1. Executive Summary and Project Goals

Intrusion detection systems (IDS) are designed to monitor network traffic and detect potential cyber attacks before they can cause damage to the computer and the data on it. Most companies now rely on computer networks to store and exchange sensitive information, which makes protecting these networks from harmful activity extremely important. Traditional intrusion detection methods often rely on set rules in order to identify known attacks. However, machine learning methods provide an alternative by learning patterns from network traffic to distinguish between normal and malicious behaviour. This allows them to be able to identify attacks that may have not been seen before.

The goal of this project is to create and evaluate a machine learning classification model that can detect Denial-of-Service (DoS) attacks in networking traffic. This project uses data from CIC-IDS2017 dataset, which is a publicly available network detection dataset containing both benign network traffic and multiple categories of cyberattacks over the course of seven days. Specifically, the project focuses on the Wednesday portion of the dataset, which has benign traffic and multiple types of DoS attacks. A modified version of the dataset, provided by the class instructor, is used instead of the original dataset that is available on their main website. The Wednesday dataset contains five traffic categories including Benign, DoS GoldenEye, DoS Hulk, DoS slowhttptest, and DoS slowloris. The dataset also contains Heartbleed records, which are not in the DoS attack category and are therefore removed during the data cleaning steps of the project.

The original dataset contains network packet information which is collected through packet capture (PCAP) files. The packet captures are processed using CICFlowMeter, which is a network analysis tool that extracts flow based information from different network communications. Instead of analyzing every individual packet, the dataset represents network flows. Each flow has 78 numerical and categorical features, which includes information about packet sizes, flow duration, transmission rates, and other information regarding the characteristics of the network communication. This information will allow the machine learning algorithm to identify the different patterns found in normal vs malicious network activity.

In this project, the provided traffic categories are transformed into numerical values for binary classification. The benign traffic is assigned under the label benign and the DoS attacks are assigned under one attack label. This makes it easier for the machine learning model to identify which networking activity is considered an attack or just regular activity. The project follows a standard machine learning pipeline starting with an extraction, transformation, loading (ETL) workflow. In the first step the data is extracted from a few CSV, JSON, and Parquet format files. The data goes through transformation steps for cleaning to make sure there are no errors in the dataset and so that it is ready for analysis. Transformation includes identifying and removing duplicate records, removing rows with missing data, standardizing column headers, and converting labels into numerical values for binary classification. The cleaned dataset is stored as a CSV file and loaded as a Pandas data frame.

Once the dataset is cleaned, exploratory data analysis is performed to understand the characteristics of the data before beginning training the machine learning model. At this step the dataset’s dimensions, feature distributions, class frequencies, and potential outliers, are examined. Additionally, statistical analyses and different visualizations are used to look at the relationships between the features and to see variable correlation. This allows you to see what data preprocessing steps need to be done before giving the data to the machine learning model. After the exploratory data analysis is complete, the data is then preprocessed to prepare it for the machine learning step. This includes splitting the data into training and testing subdatasets, as well as feature engineering, which includes feature scaling and feature selection. This will help improve the model’s performance.

In the machine learning steps, five different classification algorithms are evaluated to compare different approaches at identifying DoS attacks. Each model is trained using the training dataset and is then evaluated on previously unseen test data. Model performance is evaluated using accuracy, precision, F1-scores, confusion matrixes, and AUC metrics as well as mean-squared error, mean absolute error, coefficient of determination (R2). The models are evaluated to see which is the best classifier for identifying attack traffic most accurately.

This project has both technical and business oriented goals. Technical goals include developing a machine learning classification system that is able to distinguish between benign network traffic and DoS attack traffic, process and clean the given CIC-IDS2017 Wednesday dataset to make sure it is consistent across each of the given files, perform exploratory data analysis to understand feature distribution, any correlation, outliers, or class imbalances, perform preprocessing and feature engineering to prepare the data to be used in the machine learning model, create training and test datasets and test five different classification algorithms, and finally identify which classification algorithm is the most efficient at detecting attacks. Business goals include demonstrating how machine learning methods can be used for network security and monitor harmful network behavior, help different organizations be able to identify these harmful network behaviors efficiently, reduce the risk of DoS network attacks as well as reduce the risk of false security alerts that mssjudge benign traffic as attack traffic, and demonstrate how modern data driven classification methods can be more effective for cybersecurity measures.

This project focuses on demonstrating the application of machine learning to cybersecurity by developing a machine learning pipeline that is able to identify DoS attacks from regular network activity. Through ETL, model development, and performance evaluation, this project is able to assess different classification algorithms and see how well they work for network intrusion detection. The results of this project demonstrate how machine learning techniques can be applied to business settings and improve the detection of harmful network traffic.

## 2. Data Sources

### 2.1 Context and Technology Choice

The data sources in this project are from the CIC-IDS2017 dataset, which was developed for research in intrusion detection systems (<https://www.unb.ca/cic/datasets/ids-2017.html>). The dataset provided to us by the class instructor is a modified version of the original dataset, containing only the network traffic data for Wednesday, and was uploaded to Sakai in a zip file called `fall2026_L.zip`. The provided files include several CSV, JSON, and parquet files and have network traffic records that are labeled as either benign or attack traffic.

### 2.2 Justifications

We are using this dataset because it is the one given to us by our instructor for the course. He modified the original dataset to fit the project goals which is why we are using the files he provided instead of the exact dataset posted on the website.

### 2.3 Status

- Status: Accepted
- Date: November 9, 2026
- Names: Elena Polonsky, Skye La Rosa, Ashley Foster

---

## Data Engineering Pipeline - Extract, Transform, Load (ETL)

## 3. Data integration (Extract)

### 3.1 Context and Technology Choice

We used Jupyter notebook in VS code to handle all our code. To extract the data we chose to use the Pandas library in python. We used the `fall2026_L.zip` file provided by the class instructor. After unzipping the file, we extracted the files in the form of a list which we parsed through to make a Pandas data frame.

### 3.2 Justifications

We chose VS code because it has a good file management system allowing you to be able to open the files you are working with and has them all laid out for easy navigation. We chose Jupyter notebook because that is the required format for the project given to us by the instructor. We decided to use a list to store each file in the `fall2026_L.zip` in order to be able to parse through each file. We chose to use Pandas as a way to extract the data because that made it easy for us to make a single data frame containing the contents of all the files.

### 3.3 Status

- Status: Accepted
- Date: November 9, 2026
- Names: Elena Polonsky, Skye La Rosa, Ashley Foster

## 4. Data Transformation (Transform)

### 4.1 Context and Technology Choice

For data transformation, we used the Pandas library to clean and transform the dataset. We first removed any leading and trailing whitespaces from the column headers. We then checked the file for duplicate records. After identifying duplicates, we removed them while keeping only the first occurrence of each record. We ignored the `source_file` column when checking for duplicates because it was only used to keep track of which original file each record came from. Next, we checked the dataset for missing values and identified how many rows were affected, as well as which classes contained missing values. Only a small number of rows had missing values, so we decided to remove them. We checked the number of different label types and removed any rows containing Heartbleed records. After cleaning the data, we combined the different DOS attack types into one category called attack, and renamed the BENIGN category to benign. The last thing we did was convert the labels into numerical values for binary classification. We represented attack as 1 and benign as 0.

### 4.2 Justifications

We chose to remove duplicate records because having the same records multiple times could affect the results of our machine learning model. We kept the first occurrence of each record so that we would not remove that record fully but have it exactly once in the dataset. We removed all the rows that had any missing values because there were only a small number of rows with missing values, after removing duplicates first. Removing such a small amount of rows would still allow us to work with a complete dataset without losing significant amounts of information. We removed the Heartbleed record rows because those are not real attacks. We combined all the DoS attack types into one attack category because the main goal of the project is to classify the network traffic either as attack or benign traffic, rather than identifying the type of DoS attack. Additionally, we converted the labels into numerical values because this gives us binary variables to use when we are training our machine learning model.

### 4.3 Status

- Status: Accepted
- Date: November 9, 2026
- Names: Elena Polonsky, Skye La Rosa, Ashley Foster

## 5. Data Storage (Load)

### 5.1 Context and Technology Choice

After completing the transformation steps, we chose to store the cleaned dataset as a CSV file. We named the file `IDS_cleaned.csv`. We then loaded the CSV file back into Jupyter notebook and checked the dimensions and class distribution to make sure the data was saved and loaded correctly without errors. Lastly, we displayed the first 20 rows of the loaded dataset to verify its contents.

### 5.2 Justifications

We chose to save our cleaned dataset as a CSV file because it is a simple format that can be easily read by Python and other common analysis tools. Loading the file back into the notebook allowed us to verify that the data we transformed was stored correctly and ready to be used for the next analysis steps.

### 5.3 Status

- Status: Accepted
- Date: November 9, 2026
- Names: Elena Polonsky, Skye La Rosa, Ashley Foster

## 6. Reading Data

### 6.1 Context and Technology Choice

After saving the cleaned dataset as a CSV file we loaded it back to Jupyter notebook using Pandas. We stored the data in a Pandas data frame called `IDS_cleaned_csv`

### 6.2 Justifications

We chose to use a Pandas data frame because it is easy to work with and easy to use to analyze data in python.

### 6.3 Status

- Status: Accepted
- Date: November 9, 2026
- Names: Elena Polonsky, Skye La Rosa, Ashley Foster

## 7. Exploratory Data Analysis

### 7.1 Context and Technology Choice

After the cleaned Pandas data frame was created, the columns were checked for infinite values. The infinite values were replaced with NaN and the rows containing NaN were dropped from the data frame. The variance of each column was then calculated. The Pandas describe function was used to calculate statistics, like mean and standard deviation, of the columns. A pairplot of the first 6 columns was then created, as well as a correlation matrix of the same columns. The dataframe was then converted to numpy values to be able to perform a K-means cluster analysis on the data.

Additional exploratory data analysis included checking class balance and outliers. First, we printed the unique values in the Label column and counted how many flows belonged to each class. We then create a bar chart and a pie chart to visualize the counts. Second, we wrote a function to identify outliers in the data using the interquartile range (IQR). The function finds Q1 and Q3 of a column. A value is an outlier if it is below Q1 - 1.5 × IQR or above Q3 + 1.5 × IQR. We applied this function to each of the 78 feature columns and calculated the percentage of rows that were outliers in each one. For the five features with the most outliers, we also calculated the percentage of outliers inside the attack flows and inside the benign flows.

### 7.2 Justifications

We chose to remove the rows with infinite values because it would provide easier and cleaner data to perform calculations on and train the model on. We waited until it was in the Pandas dataframe form because it is easy to replace and remove NaN values with Pandas built in methods. We found the variance of each column to identify what columns had low or near 0 variance so they could be identified and removed in future steps. We also calculated the mean and standard deviation for future calculations as well. We chose to represent the first 6 columns in a pairplot to visualize a subset of the data that was more easily digestible than the entire dataset. This reasoning also applies to the correlation matrix. In addition to this it would have taken a lot of computation time to generate the pairplot and correlation matrix for the entire dataset, so we chose a subset of the data. We performed K-means clustering to see how the data clusters and what columns cluster with each other.

We checked the class balance since it affects the reliability of certain evaluation metrics. If the majority of the flows are attacks, a model that labelled every flow as attack would still be mostly accurate without learning anything. This means we cannot rely on accuracy as an evaluation metric alone and we should also use precision, recall, F1 score and false alarm rate.

We used the IQR rule to find outliers since it gives us a percentage we can compare. WE decided to keep the outliers, as some features had a large number of outliers and removing them would mean throwing away a large part of the dataset. Particularly, outliers seemed more common in the benign flows, so removing those outliers may have disproportionately removed benign data the model needs to learn from.

### 7.3 Status

- Status: Accepted
- Date: November 18, 2026
- Names: Elena Polonsky, Skye La Rosa, Ashley Foster

## 8. Data Preprocessing

### 8.1 Context and Technology Choice

Two new dataframes were created named `X` and `y`. `X` contained all the columns from the original cleaned dataframe but the Label column and the `source_file` column. `y` contained only the Label column from the original dataframe. These were then converted to numpy arrays and renamed `features` and `target` respectively. The two arrays were then split into training and test groups using the sklearn `train_test_split` method. The test size parameter was set to 20% of the data, the random state was set to 1, and the stratify parameter was set to the target array. The new groups were called `X_train`, `X_test`, `y_train`, and `y_test`.

### 8.2 Justifications

The dataframe was split into the two new dataframes for the model training and testing. `X` containing the features and `y` containing the labels and being the target for the model. We chose to set the test group to 20% of the data because it is the standard for model training and we wanted to stick to that. We used the stratify parameter to ensure that the proportion of class labels maintains in the training and test groups.

### 8.3 Status

- Status: Accepted
- Date: November 18, 2026
- Names: Elena Polonsky, Skye La Rosa, Ashley Foster

## 9. Feature Engineering

### 9.1 Context and Technology Choice

We used feature selection, feature scaling, and feature extraction with the sklearn library. All three steps used the training data only. We started with the 78 feature columns and calculated the variance of each one. We found and removed the columns that had variances of exactly 0, or the constant columns: Bwd PSH Flags, Fwd URG Flags, Bwd URG Flags, CWE Flag Count, Fwd Avg Bytes/Bulk, Fwd Avg Packets/Bulk, Fwd Avg Bulk Rate, Bwd Avg Bytes/Bulk, Bwd Avg Packets/Bulk, and Bwd Avg Bulk Rate. This left 68 Features.

Next, we standardized the remaining 68 features using StandardScaler. The scaler was fit on the training data only and then used to transform both the training and test data with the training mean and standard deviation.

Lastly, we fit PCA on the standardized training data to see how much of the variation is explained by each component. We plotted the variance explained by each component and the running total. We found that we needed 21 components to keep 95% of the variation and 30 components to keep 99%.

### 9.2 Justifications

We removed the constant columns since a column that has the same value in every flow does not help a model learn to differentiate attack and benign traffic, and so removing it will make training faster.

We chose standardization since the features are on different scales. This helps with models like logistic regression that would otherwise be dominated by features with the largest numbers regardless. Additionally, we fit the scaler on the training data only so that no information from the test data can “leak” into the training.

We ran PCA to find out if the 68 remaining features could be reduced to fewer columns. We decided not to use it for the models, since 68 features is already reasonably small enough to use directly, and the PCA step was mainly exploratory.

### 9.3 Status

- Status: Accepted
- Date: November 27, 2026
- Names: Elena Polonsky, Skye La Rosa, Ashley Foster

## 10. Processed Data Loading

### 10.1 Context and Technology Choice

We put the Label column back next to the standardized features in both the training and test dataframes, meaning each dataframe would have 68 standardized feature columns + the Label column. The training data was saved as `IDS_processed_train.csv` and the test data as `IDS_processed_test.csv` using the Pandas `to_csv` method.

We then loaded both files back into Pandas dataframes labeled `train_loaded` and `test_loaded`, and displayed the first 20 rows of `train_loaded` per the requirements.

### 10.2 Justifications

We saved the processed data as CSV files since we used the same format for the cleaned data previously, and CSV files are easy to work with in Python. The training and test data were saved in two separate clearly labelled files to maintain organization. The model training uses the loaded data frames, so we have static records of exactly what the models were trained on.

### 10.3 Status

- Status: Accepted
- Date: November 27, 2026
- Names: Elena Polonsky, Skye La Rosa, Ashley Foster

## 11. Model Selection and Training

### 11.1 Context and Technology Choice

Using sklearn, we compared five classification algorithms: logistic regression, K-nearest neighbors, Gaussian naive Bayes, a decision tree, and a random forest. The decision tree and random forest used a random state of 1 for reproducibility purposes. The other models used default settings.

We first separated the features from their label in the loaded training and test data. Then, we split off 20% of the training data as a validation set. We made sure to use the parameter stratify to maintain class proportions and a random state of 1 for this split as well.

We created a helper function, `get_metrics`, to efficiently calculate accuracy, precision, recall, F1 score, AUC, and false alarm rate of each model from its predictions. We trained each of the five models on the 23,000+ training flows and measured them against the validation flows. We then ranked the models from best to worst F1 score. We found that Decision Tree had the highest F1 score on the validation set.

After choosing this best model, we retrained all five models on the full training set of 29,000+ flows, preparing for evaluation on the test set in the next step.

### 11.2 Justifications

The five algorithms were chosen for their familiarity based on course content and because they work in different ways. Logistic regression is a linear model, K-nearest neighbors compares distances between flows, naive Bayes uses probabilities, the decision tree uses a series of yes or no questions, and the random forest combines many decision trees. This lets us compare very different approaches to the same problem.

We used the F1 score to choose the best model because we know the classes are imbalanced, so accuracy alone isn’t reliable. Further, F1 balances precision and recall.

We report the false alarm rate, since in a real IDS, normal traffic should ideally not be flagged too often. We used a validation set to pick the best model so that the final test set will stay unseen until the final evaluation. Picking the best model by looking at the test results would no longer make it a fair measure of how the models perform on new, unseen data.

We retrained on the full training set because more training data usually gives a better model, and the validation set is no longer needed once the model has been chosen. The Decision Tree and Random Forest scores on the validation set are very close, so we do not think the small gap between them is important.

### 11.3 Status

- Status: Accepted
- Date: November 27, 2026
- Names: Elena Polonsky, Skye La Rosa, Ashley Foster

## 12. Model Evaluation

### 12.1 Context and Technology Choice

All five models were evaluated on the test set, which contained 7,600+ flows that none of the models should have seen during training or model selection. We decided to use the following classification metrics: accuracy, precision, recall F1 score, confusion matrix, AUC, and false alarm rate.

We made a confusion matrix for the Decision Tree, since this is what we chose as the best model on the validation set. Of the 990 benign flows in the test set, 988 were correctly labelled benign and 2 were wrongly labelled attack. Of the 6,471 attack flows, 6,464 were correctly labelled attack and 7 were missed and labelled benign.

### 12.2 Justifications

We evaluated on the test set only after the models were trained and a best one was chosen, so as to have a fair evaluation on mode performance on new, unseen flows. Due to class imbalance (~87% attack), we used precision and recall together with the F1 score and not just accuracy alone, since that can be misleading.

All five models scored above 0.98 on every metric except false alarm rate. The tree-based models were the best, with Random Forest and Decision Tree having the fewest false alarms (0.10% and 0.20% of benign flows, respectively). Naive Bayes was the weakest, with a false alarm rate of 3.54%. Random Forest scored slightly higher than Decision Tree on the test set, but only with a 0.0006 difference in F1 score.

### 12.3 Status

- Status: Accepted
- Date: November 27, 2026
- Names: Elena Polonsky, Skye La Rosa, Ashley Foster

## 14. Concluding Remarks and Project Summary

### 14.1 Context and Technology Choice

The aim of this project was to build a classifier that could differentiate Denial of Service (DoS) attack traffic from benign traffic using Wednesday Data  CIC-IDS2017 dataset. The pipeline was built within a Jupyter notebook using Pandas and sklearn. We performed a full ETL pipeline, then split our cleaned data into training and test sets. We trained five classification algorithms, chose the best one on a validation set, and evaluated all the algorithms on the test set of data.

We found that all five models score above 0.98 in accuracy, precision, recall, F1 score and AUC. The two tree-based models were the best, with test F1-scores of 0.9999 for the Random Forest and 0.9993 for the Decision Tree, and false alarm rates of 0.10% and 0.20%. This meets the technical goal of detecting DoS attacks, and it supports the business goal of catching attacks while keeping false alarms low, which can be costly and time-wasting.

What worked well in this project was making sure to prevent data leakage as we learned in class, by removing duplicates, splitting the data, and calculating scaling and constant features from the training set only. Checking class balance also helped us see which metrics were most reliable, leading us to pick F1 score as the primary metric to rank the models.

Future iterations could include  improvements such as including more days of traffic other than just Wednesday. The metrics all scored very high, so there may be lower scores if new types of attacks or traffic from other days is introduced.

### 14.3 Status

- Status: Accepted
- Date: November 30, 2026
- Names: Elena Polonsky, Skye La Rosa, Ashley Foster
