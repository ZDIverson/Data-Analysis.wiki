# Program: state_data.py

**Overview:**

state_data.py is the first python program for this project. This program grabs House Price Index data from quandl and serializes the data into a pickle file.




**What is Quandl?**

Based off their website Quandl is 'Quandl is a platform for financial, economic, and alternative data that serves investment professionals.' Basically it's a company that has data sets and lets people use them. Some of the data sets are free and some cost money. 




**Why Python?**

I decided to use python because I have heard good things about their data analysis library and I went to further develop my python skills.




### Breaking Down the Program:

**Libaries** 

The three libraries needed for this program are quandl pandas and pickle. Note you will need to install quandl and pandas in order to use it. To install `pip install quandl`, and  `pip install pandas`, this willa allow me to use quandl and pandas packages. Pandas is pythons data analysis library, more detail can be found [here](http://pandas.pydata.org/). Pickle is pythons way to serialize data.

``` python
import quandl          
import pandas as pd    
import pickle          
```

**Quandl API Key** 

In order to download and get the data from the quandl api, you need to make an accounts. It is free and allows an easy to get there data. Once you have an account you will be given an API key, this is needed to use the API. I put mine in a text file. All I'm doing here is opening the file where I have it and putting in a variable called q_key.

``` python
q_key = open("api_key.txt", "r").read()        
```

**Grabbing State Abbreviations**
The purpose of this function is to get all 50 state abbreviations and put them in a list. This will be needed later when we grab all 50 states HPI. The read_html grabs all html tables from the webpage specified and returns them as a list of DataFrame objects. The website specified in the parameters has a list of the states and their corresponding abbreviations. Now we want to return the abbreviations, we do this by selectiong the the first table  and then the first column `[0][0]`, now we want just the abbreviations not the title that says 'abbv', we can do this by adding `[1:]`.

``` python
def state_list():
    states = pd.read_html('https://simple.wikipedia.org/wiki/List_of_U.S._states') 
    return states[0][0][1:]
```

**Creating a DataFrame and Grabbing list Abbreviations**

