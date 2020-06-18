## CSEE 5590 0002 Python for Deep Learning
### ICP 4
> **No.** 49 <br>
> **Group** 12

> **Name**: Srichakradhar Reddy <br>
> **student ID**: 16298670 <br>
> **email**: snp8b@umsystem.edu <br>

## Task 1:
Find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class.
Do you think we should keep this feature?

**Code**: [1_correlation.py](https://github.com/srichakradhar/CSEE55900002-Python-for-Deep-Learning/blob/master/ICP4/1_correlation.py)

### Output
```
srichakradhar@IdeaPad-Y480:~/Documents/2020Summer/CSEE55900002PyDL/ICP4$ python 1_correlation.py 
Index(['Survived', 'Pclass', 'Sex', 'Age', 'Fare', 'Embarked'], dtype='object')
0.5433513806577557
```

![1_correlation](https://user-images.githubusercontent.com/1732922/85055794-c3053b00-b163-11ea-9b62-6e3a15a21328.png)

## Task 2:
* Implement Naïve Bayes and linear SVM methods using scikit-learn library
* Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kdUse
* `train_test_split` to create training and testing part
* Evaluate the model on testing partusing score and `classification_report(y_true, y_pred)`

**Code**: [2_svm.py](https://github.com/srichakradhar/CSEE55900002-Python-for-Deep-Learning/blob/master/ICP4/2_svm.py)

### Output
```
srichakradhar@IdeaPad-Y480:~/ICP4$ python 2_svm.py 
(214, 10)
Naïve Bayes
Total number of points: 43
Mislabeled points : 16
Accuracy 62.79%


              precision    recall  f1-score   support

           1       0.62      0.90      0.73        20
           2       0.80      0.31      0.44        13
           3       0.00      0.00      0.00         4
           5       0.50      1.00      0.67         1
           6       0.33      1.00      0.50         1
           7       1.00      0.75      0.86         4

    accuracy                           0.63        43
   macro avg       0.54      0.66      0.53        43
weighted avg       0.64      0.63      0.58        43

Linear SVM accuracy is: 58.14
SVM RBF model accuracy is: 30.23


              precision    recall  f1-score   support

           1       0.00      0.00      0.00        20
           2       0.30      1.00      0.46        13
           3       0.00      0.00      0.00         4
           5       0.00      0.00      0.00         1
           6       0.00      0.00      0.00         1
           7       0.00      0.00      0.00         4

    accuracy                           0.30        43
   macro avg       0.05      0.17      0.08        43
weighted avg       0.09      0.30      0.14        43
```

![2_svm](https://user-images.githubusercontent.com/1732922/85056030-25f6d200-b164-11ea-9a47-649369076b2b.png)
