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
