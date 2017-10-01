# Program: 50_states_corr.py

**Overview:**

50_states_corr.py grabs the data frame from a serialed pickle file and finds interesting facts about it. We also get the HPI of the United States to use it as a benchmark.





### Breaking Down the Program:

**Libaries** 

The four libraries needed for this program are quandl, pandas and pickle. Note I needed to install quandl, pickle, matplotlib and pandas in order to use it. To install `pip install quandl`, `pip install pickle`, `pip install matplotlib`, and  `pip install pandas`, this allowed me to use quandl, pickle and pandas packages later on. Matplotlib is pythons plotting library. I specified the style of the graphs to use the fivethirtyeight format.

``` python
import quandl                   
import pandas as pd              
import pickle                  
import matplotlib.pyplot as plt 
from matplotlib import style     
style.use('fivethirtyeight')          
```

**Quandl API Key** 

Once again I'm opening the file where I have it and putting in a variable called q_key.

``` python
q_key = open("api_key.txt", "r").read()        
```

**Setting up the Figure**
The plt.figure creates a figure object, the .subplot2grid creates an axes object in the figure.

``` python
# Setting Up Figure
fig = plt.figure()
ax1 = plt.subplot2grid((1,1), (0,0))
```

**Getting Housing Price Index of the United States**

I wanted a USA HPI as a benchmark, quandl has that. This function is very similar to the code from the state_data.py program where we grab the HPI data from all 50 states. Essentially I created a data frame, then grabbed the data from quandl using the get function specifing the query and my api key. Then change the column name to 'United States HPI'. Finally convereted it to a percent and returned the data frame.

``` python
def HPI_Benchmark():
    df = pd.DataFrame()                                                    
    df = quandl.get('FMAC/HPI_USA', authtoken = q_key)                  
    df.rename(columns={'Value':str('United States HPI')}, inplace=True)     
    df['United States HPI'] = (df['United States HPI'] - df['United States HPI'][0]) / df['United States HPI'][0] * 100.0          

    return df  
```

**Grabbing HPI Data**

Grabbing all the HPI data, I grabbed the HPI USA data by creating a data frame then calling our new function which grabs the data and returns it as a data frame. To grab the states hpi data thats in a pickle file, I opened it use the open function with the name of the file in the first parameter, and the read binary as the second parameter. I then create that data frame and load the data into the new created data frame.

``` python
benchmark = pd.DataFrame()    
benchmark = HPI_Benchmark()   

pickle_in = open('states_percent.pickle', 'rb')  
data = pd.DataFrame()                            
data = pickle.load(pickle_in)                   
```

**Plotting Data**

Now that I have the data, I graphed so that I can see it visually. To plot the HPI data use the .plot function specifying the axis object created earlier on the data frame that I wanted to see. I then did the same for the benchmark data, this time I added the color black and what the line width should be. Finally I removed the legend because it would mess up the graph with all 51 keys, and then shown the figure with the show function.

``` python
data.plot(ax = ax1)
benchmark.plot(ax = ax1, color = 'k', linewidth=10) 


plt.legend().remove()   # Remove legend
plt.show()              # Show the Graph
```

**First Bit of Analytics on the Dat**

Now that I have all the data, I did some calculations and tried and to find some meaning from it. It is really easy to do some meaninful calculations in python. The two functions I first used was the corr and describe function. The corr function computes pairwise correlation of columns, this function finds correlation between the columns of data. Correlation is a measure of how things are related, an example is 'Your caloric intake and your weight' or 'A dog’s name and the type of dog biscuit they prefer'. High correlation means that there is a relationship between two or more things. An example of high correlation is 'The amount of time your study and your GPA', the more you study the higher your GPA will be, they have relationship that impacts each other. An ecample of low correlation is 'The cost of a car wash and how long it takes to buy a soda inside the station', one doesnt impact or influence the other or vice versa. The describe function is used on a dataset and it generates descriptive statistics that summarize the central tendency, dispersion and shape of a dataset’s distribution. 



``` python
HPI_State_Correlation = data.corr()     # Correlate the Data
print(HPI_State_Correlation)            # Print the correlated Data Frame

print("\n\n----------------\n\n")
print( HPI_State_Correlation.describe() )   # Describing Data
print("\n-----------------\n\n")             # Show the Graph
```
**END...**