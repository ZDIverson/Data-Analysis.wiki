# Program: machine_learning_hpi.py
**Overview:**

machine_learning_hpi.py program applies a basic machine learning algorithm to the data frame.


**Machine Learning**

Machine learning is an application of artificial intelligence (AI) that provides systems the ability to automatically learn and improve from experience without being explicitly programmed.





### Breaking Down the Program:

**Libaries** 

The libraries needed for this program are pandas and pickle. Note I needed to install them before I could import and use them. Also note I don't need the quandl library or package anymore. 

``` python
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib import style
import numpy as np
from statistics import mean
from sklearn import svm, preprocessing, cross_validation          
```

**Create Labels Function**

The use of labels is needed for machine learning. It is used to train or teach the computer. This function is needed to give us a value for our labels column that I made later in the code. The function has two parameters. It returns *1* if the future HPI is greater then the current HPI or returns a *2* if the the future HPI is less than or equal to the current HPI.

``` python
def create_labels(cur_hpi, fut_hpi):
    if fut_hpi > cur_hpi:
        return 1
    else:
        return 0
```

**Reading in Data and Formatting it** 

Just like before I read the dataframe from the new pickle file that I created last time. I apply a percent of change function to the data frame. That makes some data inf and -inf, we than replace all those to np nan or not a number value.

``` python
housing_data = pd.read_pickle('HPI2.pickle')
housing_data = housing_data.pct_change()

housing_data.replace([np.inf, -np.inf], np.nan, inplace=True)
```


**Reading in Data and Formatting it** 

The first line creates a new column in the dataframe called 'US_HPI_future' and grabs the HPI of the past month and places that value in the US HPI Future column index. The .shift (-1) function grabs the data of the previous index of 'United States HPI'. Once that is done there are nan value which will not work with Machine Learning so next I dropped all those nan values with the dropna(inpace=true) function. Then I create a label colum and give it a list of mapped return value fromt the function create_labels which takes two arguments, current hpi and future hpi.

``` python
housing_data['US_HPI_future'] = housing_data['United States HPI'].shift(-1)

housing_data.dropna(inplace=True)

housing_data['label'] = list(map(create_labels,housing_data['United States HPI'], housing_data['US_HPI_future']))

```


**Creating test and train sets and applying machine learning** 

The unwritten standard is to X and y for features and labels. The X is the feature set, while the y is the label. 
We drop two columns from convert the dataframe to an array. The preprocessing converts the data from -1 to 1. This typically can make machine learning more accurate. Next we convert our labels into a numpy array and assign to the y variable. Then we use the cross validation function train_test_split function with our feature set and labels, with the 20% of the dataset. This creates a train and test set for feature data set and the labels. Then choose the classifier, in this case the linear kernel. Next we train the classifier with the .fit function, and then test the accuracy of for our known data.

``` python
X = np.array(housing_data.drop(['label','US_HPI_future'], 1))
X = preprocessing.scale(X)

y = np.array(housing_data['label'])


X_train, X_test, y_train, y_test = cross_validation.train_test_split(X, y, test_size=0.2)


clf = svm.SVC(kernel='linear')

clf.fit(X_train, y_train)
print('\n\nScore: ')
print(clf.score(X_test, y_test))
```
