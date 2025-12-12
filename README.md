

# Course 2 : Blog Post

## Introduction
Whilst adhering to the CRISP-DM methodology, this repo will explore a dataset of my choosing and obtain insights and predictions. The technical work will be done in this repository, and a blog post can be found at this link: https://medium.com/@annalduff/developer-demographics-who-is-powering-the-digital-world-49439df24418

## Dataset 

Taken from the stack overflow 2024 developer survey, I will look to create a binary classification model that will predict whether an individual is currently a professional developer or not. By looking at features such as education level, age and how they learnt to code, we can understand what the most likely indicators are of becoming a professional developer. This would be useful in predicting whether someone was a professional developer or not depending on their characteristics and should they not have disclosed this information. 

The dataset is too large to be added to git, so the CSV file can be found to download at this link: https://survey.stackoverflow.co/datasets/stack-overflow-developer-survey-2024.zip and the website can be found at this link: https://survey.stackoverflow.co/

## Packages used
 * pandas
 * numpy
 * scikit-learn
 * matplotlib
 * seaborn
 * xgboost


## CRISP-DM Methodology 

	1. Business understanding 
Understanding the characteristics of people in certain fields is really important for many reasons, including career guidance, recruitment and market research. In this example, understanding the demographics that correlate with professional success allows for personalised curriculum adjustments to improve career outcomes. The model can also infer any missing data should an individual not disclose their employment status, which can further improve data quality. 

	2. Data understanding 
As someone who currently works in the technical field and is at the beginning of a developer career, there are some insights that can be offered based on observed patterns. For example, degree level education is pretty common in developers, as well as being in the age category of 18-65 (working age). This survey was conducted in 2024 which was the last full calendar year, so contains the latest and most comprehensive information. The data was collected by stack overflow and saved in an excel spreadsheet and then converted to a csv file. There are over 100 features in this dataset and 60,000 data points. The target feature is a binary one, that indicates whether someone is a professional developer (1) or not (0). There is some class imbalance where 0 is the minority class, which will be accounted for in the evaluation stage. In a production environment, this could also be treated with resampling methods and more complex models designed at handling class imbalances. 

	3. Data Preparation 
To prepare for modelling, certain measures were taken. This included the handling of missing values and the transformation of features to be suitable for modelling. For one feature, the nulls were imputed with the median as a stable number, and got others the null values were inferring a degree of missingness, which could be encoded as a binary feature. Using the business and data knowledge listed above, decisions were made to manually select features that would be used for modelling. In a production enviroment, this would have been a more collaborative and iterative process, but for the sake of this project it was done on an individual level. 

	4. Modelling
For the modelling stage, there was a 2 model comparison method adopted. By fitting simple logistic regression and xgboost models, it allowed for direct comparison between the 2 and their repspective performance metrics. A train test split was implemented to allow for adequate testing of the predictions, going with an 80:20 split and a random state of 42 to ensure reusability and consistency.
    
	5. Evaluation
The models were evaluated using several core metrics which included the accuracy score, precision and recall, as well as a confusion matrix to visualise the predictions and their correctness. Due to the imbalanced nature of this data, accuracy was not used as a defining metric as it is not an emcompassing metric for the minority class. For this reason, F1 was determined the primary performance metric for this use case, where XGBoost scored better with scores of 0.55 and 0.89 for 0 and 1 class respectively compared to 0.31 and 0.89 for logistic regression. This means that the overall precision and recall score for the XGBoost model were higher, and the model was better at predicting the positive cases, which in this case was identifying a data point to be a professional developer. For both models, predictions for the minority class are not as consistent, but is notably higher for the XGBoost model. 

	6. Deployment 
In a production environment, the model would require further tuning to ensure its performance was the best it could possibly be. As already mentioned, resampling methods could be used to create a  more balanced distribution of the target feature. This would then be discussed between stakeholders to ensure that model explainability criteria was being met. Considerations would also be made regarding how the models performance would be monitored going forward to ensure that it maintained performance when inferencing new unseen data to make accurate predictions. This model could be used in several buisness and education scanerios to gain insights to the traits of proffessional developers across different organisations rather than at an organisational level. 

