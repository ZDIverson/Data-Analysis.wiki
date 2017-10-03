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


``` python
housing_data = pd.read_pickle('HPI2.pickle')
housing_data = housing_data.pct_change()

housing_data.replace([np.inf, -np.inf], np.nan, inplace=True)
```
