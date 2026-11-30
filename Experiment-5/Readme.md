Experiment 5: DISEASE CLASSIFICATION

AIM :

To classify biomedical observations into disease classes using supervised machine learning.

INPUT :

A CSV dataset with rows as samples, numerical biomedical predictors and one categorical class column named Disease. Example: biomedical_dataset.csv.

INPUT FILE / PARAMETERS :
Dataset / classifier: biomedical_dataset.csv / Decision Tree Classifier.

THEORY / PRINCIPLE :
Biomedical classification uses measured features to predict predefined classes. This experiment demonstrates data cleaning, missing-value imputation, train/test separation, decision-tree training, prediction and performance evaluation.

PROCESSING FLOWCHART :
<img width="880" height="302" alt="image" src="https://github.com/user-attachments/assets/1179a752-9a83-4596-b2bc-c0d94b650aa9" />

PROCEDURE :
1.Load and inspect the dataset. 2.Separate the disease label from predictors. 3.Select numerical predictors. 4.Input missing values using the median. 5.Partition data into training and test sets. 6.Train a decision tree. 7.Predict the test set. 8.Calculate accuracy and class-wise metrics. 9.Display the confusion matrix and tree.

OUTPUT:
FIGURE 1: Classification Tree Viewer

<img width="972" height="471" alt="image" src="https://github.com/user-attachments/assets/82b29ca9-9d30-4932-a4e5-964475814607" />

FIGURE 2: Disease classification Confusion Matrix

<img width="672" height="583" alt="image" src="https://github.com/user-attachments/assets/7ce9cc0b-c1ec-4764-abef-bc645cc8473b" />

FIGURE 3: Trained Decision Tree

<img width="677" height="587" alt="image" src="https://github.com/user-attachments/assets/7606938d-8969-438d-b464-66adda1064d7" />

FIGURE 4: Biomedical Feature Distributions

<img width="690" height="593" alt="image" src="https://github.com/user-attachments/assets/f2c12cfd-48a8-4a6f-a685-f1ba43194e56" />

RESULT
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
