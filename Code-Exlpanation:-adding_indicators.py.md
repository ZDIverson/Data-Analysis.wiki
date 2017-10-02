# Program: adding_indicators.py

**Overview:**

adding_indicators.py program applies 


**Indicators**

An indicator is an observed value of a variable, or in other words "a sign of a presence or absence of the concept being studied"





### Breaking Down the Program:

**Libaries** 

The libraries needed for this program are pandas and pickle. Note I needed to install them before I could import and use them. Also note I don't need the quandl library or package anymore.

``` python
import pandas as pd              # Python Data Analysis Library
import pickle                    # Python data Serialization Library
import quandl
import matplotlib.pyplot as plt  # Pythons plotting library
from matplotlib import style     # Customize plots with style

style.use('fivethirtyeight')     # Picking the Five Thirthy Eight plot style        
```



**Grabbing HPI Data and Quandl Key**

I first read in my own quandl api key. Next I'm going to uses the states hpi data gotten earlier so I need to load/grab the data. To grab the states hpi data thats in a pickle file, I opened it use the open function with the name of the file in the first parameter, and the read binary as the second parameter. I then create that data frame and load the data into the new created data frame. 

``` python
q_key = open("api_key.txt", "r").read()


pickle_in = open('states_percent.pickle', 'rb')  
data = pd.DataFrame()                            
data = pickle.load(pickle_in)                   
```


**Getting Mortgage Data**

I'm gonna use a mortgage indicator to use it as a predictor for futre HPI data. I'm using Freddie Mac mortgage dataset. Just earlier, it is fairly simple to grab the data create a dataframe, make the quandl api get call, rename the column to something more meaningful then 'Value', and convert it to a percentage. Next we resampled the data to month by first resampling the data by day and then taking that data and resampling the data to month. The reason to resample the data to month is because that's because how the rest of our data is structured, by end of month.

``` python
                    
def mortgage_30y():
    m30 = pd.DataFrame()
    m30 = quandl.get("FMAC/MORTG", trim_start="1975-01-01", authtoken=q_key)
    m30["Value"] = (m30["Value"]-m30["Value"][0]) / m30["Value"][0] * 100.0
    m30=m30.resample('1D').mean()
    m30=m30.resample('M').mean()
    m30.columns = ['M30']
    return m30             
```


**Getting sp500, GDP, and Unemployment data**

I now grab all the rest of the indicators, which are sp500, GDP, and US Unemployment data. Note for every function I used the quandl api to get the data, then converted the data to a percentage of change. Finally resampling it to fit the structure of our existing data.

``` python
def sp500_data():
    df = quandl.get("MULTPL/SP500_REAL_PRICE_MONTH", trim_start="1975-01-01", authtoken=q_key)
    df["Value"] = (df["Value"]-df["Value"][0]) / df["Value"][0] * 100.0
    df=df.resample('M').mean()
    df.rename(columns={'Value':'sp500'}, inplace=True)
    df = df['sp500']
    return df


def gdp_data():
    df = quandl.get("BCB/4385", trim_start="1975-01-01", authtoken=q_key)
    df["Value"] = (df["Value"]-df["Value"][0]) / df["Value"][0] * 100.0
    df=df.resample('M').mean()
    df.rename(columns={'Value':'GDP'}, inplace=True)
    df = df['GDP']
    return df


def us_unemployment():
    df = quandl.get("FRED/UNRATE", trim_start="1975-01-01", authtoken=q_key)
    df["Value"] = (df["Value"]-df["Value"][0]) / df["Value"][0] * 100.0
    df=df.resample('1D').mean()
    df=df.resample('M').mean()
    df.columns = ['Unemployment Rate']
    return df


# Getting Housing Price Index of the United States
def HPI_Benchmark():
    df = pd.DataFrame()                                                     # Creating the Data Frame Variable
    df = quandl.get('FMAC/HPI_USA', authtoken = q_key)                      # Using my own quanndle account key to get the dataset of the HPI of the Unted States
    df.rename(columns={'Value':str('United States HPI')}, inplace=True)     # Rename the Columns from Value to USA
    df['United States HPI'] = (df['United States HPI'] - df['United States HPI'][0]) / df['United States HPI'][0] * 100.0           # Convert to Percentage

    return df                                                               # Return Data Frame

``` 

** Calling Functions and pickling data**

I use the functions to grab the data in dataframes join them all and pickle the data into a new file.
``` python
benchmark = pd.DataFrame()
benchmark = HPI_Benchmark()
#print (benchmark.head())
pickle_in = open('fifty_states_percent.pickle', 'rb')
states = pd.DataFrame()
states = pickle.load(pickle_in)

sp500 = sp500_data()
m30 = mortgage_30y()
gdp = gdp_data()
unemployment = us_unemployment()

HPI = pd.DataFrame()
HPI = states.join([benchmark,m30,sp500,gdp,unemployment])
HPI.dropna(inplace = True)
print(HPI.head())

HPI.to_pickle('HPI2.pickle')
``` 
**END...**