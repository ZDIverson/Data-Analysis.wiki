# Program: rolling_statistics_corr_between_states.py

**Overview:**

rolling_statistics_corr_between_states.py program applies rolling statistics on the HPI data frame. Specifically rolling mean and standard deviation.

**Rolling Statistics**

In statistics, a moving average is a calculation to analyze data points by creating series of averages of different subsets of the full data set.



### Breaking Down the Program:

**Libaries** 

The libraries needed for this program are pandas and pickle. Note I needed to install them before I could import and use them. 

To review Pandas is the data analysis package, pickle is the data serialization package, matplotib is the graph or plotting package. 

``` python
import pandas as pd              
import pickle                  
import matplotlib.pyplot as plt 
from matplotlib import style     
style.use('fivethirtyeight')          
```


**Setting up the Figure**

I created a figure object called fig, and two axis objects called ax1 and ax2. Then shared ax2 with ax1.

``` python
fig = plt.figure()
ax1 = plt.subplot2grid((2,1), (0,0))
ax2 = plt.subplot2grid((2,1), (1,0), sharex=ax1)

```

**Grabbing HPI Data**

Just like before we grab our serialized data from states_percent.pickle file by first opening the file. Then creating a data frame and loading the data into the newly created data frame.

``` python
 

pickle_in = open('states_percent.pickle', 'rb')  
data = pd.DataFrame()                            
data = pickle.load(pickle_in)                   
```


**Apply Rolling Correlation to Texas and Alaska HPI Data**

I now aplly a rolling correlation to two specific column in the data frame Texas and Alaska. What I learned earlier is that Texas and Alaska have a strong correlated HPI, what I mean about that is that there HPI is very similar, there related to each other. I apply the rolling cor to the Texas and Alaska datasets with a window of 12 then store it in a new dataframe.
 


``` python
                    
TX_AK_12corr = pd.rolling_corr(data['TX'], data['AK'], 12)
          
```


**Plotting Texas, Alaska, and correlated Texas-Alaska data**

Now that I have the moving correlated data of the relationship between Texas and Alaska I want to see it visually. I plot Texas and Alaska data on the first axis objec then plot the corr data on the second axis and plot it.
``` python
data['TX'].plot(ax=ax1, label="TX HPI")
data['AK'].plot(ax=ax1, label="AK HPI")
ax1.legend(loc=4)

TX_AK_12corr.plot(ax=ax2)

plt.show()
``` 

**Analysis of Graph**

Looking at the figure or graph the top axis shows the relationship of Texas and Alaska housing price index. They are related both appear to be increasing overtime. Now look at the second axis at the bottom half of the graph, you can see it stays close to 1 then drops in these valleys and rises. The drops in the correlated graph show me that the Texas and Alaska HPI data are splitting about as far as HPI values. Looking at time period of 1979 - 1984, there is a big drop in the correlation on the second axis(graph at bottom half of figure). This is because Alaska HPI value plateaus and even decreases while Texas HPI value stays increasing. 

The idea here is that every time the correlation drops between Texas and Alaska you should divest your housing in the state with high and increasing HPI value and invest in housing with the low HPI value. The reason being that Alaska and Texas are highly correlated and that means I can be confident that eventually the correlation between the two states will go back to 90% or higher. And this means from a investment stand point that the assets in the state with the lower HPI will increase and rise to be similar to the state with the HPI meaning you housing assets will increase in value in that state.

Take a look at the graph!

**END...**