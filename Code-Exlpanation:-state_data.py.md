# Program: state_data.py

**Overview:**

state_data.py is the first python program for this project. This program grabs House Price Index data from quandl and serializes the data into a pickle file.




**What is Quandl?**

Based off their website Quandl is 'Quandl is a platform for financial, economic, and alternative data that serves investment professionals.' Basically it's a company that has data sets and lets people use them. Some of the data sets are free and some cost money. 




**Why Python?**

I decided to use python because I have heard good things about their data analysis library and I went to further develop my python skills.




### Breaking Down the Program:

**Libaries** 
The three libraries needed for this program are quandl pandas and pickle. Note you will need to install quandl in order to use it. To install `pip install quandl`, this quandl package allows for interacting with the quanld api. Pandas is pythons data analysis library, more detail can be found [here](http://pandas.pydata.org/). Pickle is pythons way to serialize data.

``` python
import quandl          
import pandas as pd    
import pickle          
```
