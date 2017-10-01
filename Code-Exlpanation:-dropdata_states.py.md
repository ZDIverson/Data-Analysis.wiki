# Program: dropdata_states.py

**Overview:**

50_states_corr.py this program resamples data from texas HPI from month to annualy.
It then graphs is an displays it show what resample does to data visually.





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


**Creating Data Frames**

I'm gonna need two data frames later on. Creating them using the DataFrame function that is in the Pandas package/library.


``` python

# Creating data frames to use later
DF2 = pd.DataFrame()
tx = pd.DataFrame()                      
                  
```


**Resampling Data**

I have loaded my 50 states HPI data, now I create a new column named 'TX1yr' and I resample the tx monthly hpi data to annualy or yearly and specify that I want the mean. 

``` python
data['TX1yr']= data['TX'].resample('A').mean()
```

**Seeing Not a Number Data**

I specified that I want to prind the two specific columns in the data frame with this syntax "[['TX','TX1yr']]. This shows me that there are rows under the column 'TX1yr' that are 'nan'. 'nan' stands for not a number, which is not good to have in data frames. The reason that there are nan's in the data frame is because we specified that we want to resample the data to annualy vs monthly so that there will be only data points every year.
``` python
print(data[['TX','TX1yr']].head()) 
```


**Dropping Not a Number Data**

Now that I have not a number data, I want to get rid of it. It is easy just use the dropna function on the data frame. Note here I use the data data frame object with the dropna function but it goes into another data frame object named 'DF2'.

``` python
DF2 = data.dropna() # Drops all rows that have nan in it
```



**Printing New Data Frame**

I now have a new data frame object full with data. To make sure I dropped all the nan rows, I print the DF2 data frame object specifying the 'TX' and the 'TX1yr' columns.

``` python

print('\n---------------\n')
print(DF2[['TX','TX1yr']].head()) 
```



**Graphing the Data**

To visually see the TX and TX1yr data I graph it using the plot function specifying the ax1 object I created earlier. NOTE since I dropped all ROWS that have 'nan' in it this the only rows left will be a date once year. The 'TX' column will have the HPI data on that date of the year while the 'TX1yr' column has the average HPI data of the year. Look at the graph... hmm interesting!


``` python
DF2[['TX','TX1yr']].plot(ax = ax1)


plt.legend()
plt.show() 
```
**END...**