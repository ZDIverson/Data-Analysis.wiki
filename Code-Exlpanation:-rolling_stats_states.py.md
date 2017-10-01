# Program: resample_states.py

**Overview:**

rolling_stats_states.py program applies rolling statistics on the HPI data frame.

**Rolling Statistics**

In statistics, a moving average (rolling average or running average) is a calculation to analyze data points by creating series of averages of different subsets of the full data set (Definition from [here](https://en.wikipedia.org/wiki/Moving_average)). A moving average is commonly used with time series data to smooth out short-term fluctuations and highlight longer-term trends or cycles. The simplest form of a moving average, appropriately known as a simple moving average (SMA), is calculated by taking the arithmetic mean of a given set of values. For example, to calculate a basic 10-day moving average you would add up the closing prices from the past 10 days and then divide the result by 10.

Read more: Moving Averages: What Are They? http://www.investopedia.com/university/movingaverage/movingaverages1.asp#ixzz4uEj1bmhQ 



### Breaking Down the Program:

**Libaries** 

The libraries needed for this program are pandas and pickle. Note I needed to install them before I could import and use them. Also note I don't need the quandl library or package anymore.

``` python
import quandl                   
import pandas as pd              
import pickle                  
import matplotlib.pyplot as plt 
from matplotlib import style     
style.use('fivethirtyeight')          
```


**Setting up the Figure**
The is the same as before, setting up. The plt.figure creates a figure object, the .subplot2grid creates an axes object in the figure.

``` python
# Setting Up Figure
fig = plt.figure()
ax1 = plt.subplot2grid((1,1), (0,0))
```

**Grabbing HPI Data**

I'm going to uses the states hpi data gotten earlier so I need to load/grab the data. To grab the states hpi data thats in a pickle file, I opened it use the open function with the name of the file in the first parameter, and the read binary as the second parameter. I then create that data frame and load the data into the new created data frame.

``` python
 

pickle_in = open('states_percent.pickle', 'rb')  
data = pd.DataFrame()                            
data = pickle.load(pickle_in)                   
```


**Apply Rolling Average to Texas HPI Data**

To do a rolling mean or moving average, I apply the rolling_mean function specifying the column 'TX' which is Texas monthly HPI data. What this does is it takes a 12 row window period and calcualtes the average of 12 points and does this over the whole data frame. So the first 11 rows will be nan. Why?! Well because since we picked 12 for the window it needs 12 data plots to calculate the average.
 


``` python

data['TX12MA'] = pd.rolling_mean(data['TX'], 12)  
                    
                  
```


**Plotting the Monthly Texas and 12 Windo Moving Average Texas Data**

Now that I did a rolling mean on the data I want to plot it agains the montly data and see how that data relates to the montly HPI data. I specify that I want plot the 'TX' and the 'TX12MA' columns only to the axis object we created earlier. The tell the plot to show the legend and show the figure/graph.

``` python
data[['TX','TX12MA']].plot(ax = ax1)


plt.legend()
plt.show()
``` 

**END...**