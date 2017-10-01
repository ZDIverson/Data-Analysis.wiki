# Program: rolling_stats_mean_std_states.py

**Overview:**

rolling_stats_mean_std_states.py program applies rolling statistics on the HPI data frame. Specifically rolling mean and standard deviation.

**Rolling Statistics**

In statistics, a moving average (rolling average or running average) is a calculation to analyze data points by creating series of averages of different subsets of the full data set (Definition from [here](https://en.wikipedia.org/wiki/Moving_average)).

**Standard Deviation**
The Standard Deviation is a measure of how spread out numbers are. Moving Standard Deviation is a statistical measurement of market volatility. It makes no predictions of market direction, but it may serve as a confirming indicator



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
The is the same as before, setting up. The plt.figure creates a figure object, the .subplot2grid creates an axes object in the figure. Creating two axis objects that I will use later.

``` python
fig = plt.figure()
ax1 = plt.subplot2grid((2,1), (0,0))
ax2 = plt.subplot2grid((2,1), (1,0), sharex=ax1)
```

**Grabbing HPI Data**

I'm going to uses the states hpi data gotten earlier so I need to load/grab the data. To grab the states hpi data thats in a pickle file, I opened it use the open function with the name of the file in the first parameter, and the read binary as the second parameter. I then create that data frame and load the data into the new created data frame.

``` python
 

pickle_in = open('states_percent.pickle', 'rb')  
data = pd.DataFrame()                            
data = pickle.load(pickle_in)                   
```


**Apply Rolling Average to Texas HPI Data**

 I apply the rolling_mean function specifying the column 'TX' which is Texas monthly HPI data. What this does is it takes a 12 row window period and calcualtes the average of 12 points and does this over the whole data frame. So the first 11 rows will be nan. Why?! Well because since we picked 12 for the window it needs 12 data plots to calculate the average. I then apply a rolling standard deviation the monthly Texas data with a window of 12 data points.
 


``` python
                    
data['TX12MA'] = data['TX'].rolling(window=12,center=False).mean()     
data['TX12STD'] = data['TX'].rolling(window=12,center=False).std()    
                  
```


**Plotting the Monthly Texas, 12 Window Moving Average Texas Data, and 12 Window Moving standard Deviation**

Now that I applied rolling mean and rolling standard deviation to the 'TX' column. I want to plot it and see what that looks like visually. I plot the 'TX' and the 'TX12MA' on the same axis object of ax1 then I plot the rolling standard deviation on the second axis object ac2. I then give it a custom label and a custom color. Next I do some fancy for loops to get the handles and labels of the two aces objects. I do this so that I can create one legend for the two axis. Finally I show the legend giving it a location of upper center and custom  border box, and finally show the graph.

``` python
data['TX'].plot(ax=ax1)
data['TX12MA'].plot(ax=ax1)
data['TX12STD'].plot(ax=ax2, label ='TX12STD STD', color = '#696969')


handles,labels = [],[]
for ax in fig.axes:
    for h,l in zip(*ax.get_legend_handles_labels()):
        handles.append(h)
        labels.append(l)

plt.legend(handles,labels,loc='upper center', bbox_to_anchor=(0.5, 2.35), ncol=3, fancybox=True, shadow=True)
plt.show()
``` 

**END...**