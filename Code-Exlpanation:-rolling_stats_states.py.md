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


**Resampling HPI Data**

Resampling statistics refers to the use of the observed data or of a data generating mechanism (such as a die) to produce new hypothetical samples (resamples) that mimic the underlying population, the results of which can then be analyzed (Definition from [Here](http://userwww.sfsu.edu/efc/classes/biol710/boots/rs-boots.htm)).The basic idea of resampling is very simple: mimic the process of sampling by picking another sample at random from a hypothetical populationof interest, usually based on data from your sample. First I created a data frame, then resampled texas HPI data annual and grabbed the mean or the average of that resampled data. I then printed it out to see what resampling the data did. To resample use the pandas resample function specifying 'A' in the parameters which means annual or yearly. 


``` python

tx = pd.DataFrame()                   
tx = data['TX'].resample('A').mean()    
print(tx.head())                        
                  
```


**Plotting the Resampled Data**

Now that I have the resampled yearly Texas data, I want to graph it with the monthly texas HPI data and see the realtionship. To do this I use the 50 states data frame 'data' and specify that I want to graph just the Texas data with "['TX']" then add plot functio with the axis object created earlier and a cusom label. Next plot the resampled data on teh same axis and also give it a custom label. Finally display the legend and show the graph!

``` python
data['TX'].plot(ax = ax1, label = "Monthly TX HPI")  
tx.plot(ax = ax1, label = "Yearly TX HPI")         


plt.legend()    # Display Legend
plt.show()      # Show the figure 
```


**END...**