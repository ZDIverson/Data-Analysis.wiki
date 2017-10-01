# Program: state_data.py

**Overview:**

state_data.py is the first python program for this project. This program grabs House Price Index data from quandl and serializes the data into a pickle file.




**What is Quandl?**

Based off their website Quandl is 'Quandl is a platform for financial, economic, and alternative data that serves investment professionals.' Basically it's a company that has data sets and lets people use them. Some of the data sets are free and some cost money. 




**Why Python?**

I decided to use python because I have heard good things about their data analysis library and I went to further develop my python skills.




### Breaking Down the Program:

**Libaries** 

The three libraries needed for this program are quandl pandas and pickle. Note you will need to install quandl, pickle and pandas in order to use it. To install `pip install quandl`, `pip install pickle`, and  `pip install pandas`, this will allow me to use quandl, pickle and pandas packages later on. Pandas is pythons data analysis library, more detail can be found [here](http://pandas.pydata.org/). Pickle is pythons way to serialize data.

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

Next we create a data frame called main_df using pandas data frame functon. A data frame is a 2-dimensional labeled data structure with columns of potentially different types. I sort of think its a Excel spreadsheet or SQL table. Once we do that we grab the abbreviations of all 50 states with the function we created earlier.


``` python
main_df = pd.DataFrame()

#Grabbing the list of states
states = state_list()
```

**Grabbing HPI Data from Quandl**

The data set we will be using is from the company Freddie Mac specifing HPI. Looking at the Quandl website once your in the Freddie Mac dataset if you want HPI for states, the query for the API is 'FMAC/HPI_[Insert State Abbreviation here]'. I know the structure of the query for the api, how do I call it? From the documentation it's simple, use the get function with query then the API key as parameters. Now onto the fun part, I loop through the list of abbreviations and create the query by concatenating the FMAC/HPI with the state. Then I rename the column to that state, convert it to a percentage, print out the query so I see progress and add it to the data frame created earlier. The logic for that checks if the main_df data frame is empty, if it is empyt then adds the data, otherwise it joins the data with the existing data.

``` python
for abv in states:
    #Creating the query for all states
    query = ("FMAC/HPI_" + str(abv))
    #Getting the data frame from quandl
    df = quandl.get(query, authtoken = q_key)
    #Renaming the columns form Value to the State Abbreviation
    df.rename(columns={'Value':str(abv)}, inplace=True)
    #Converting it to percentage
    df[abv] = (df[abv] - df[abv][0]) / df[abv][0] * 100.0
    #Printing it out to let me know what dataframe were getting
    print(query)

    #Data Frame Joining logic
    if main_df.empty:
        main_df = df
    else:
        main_df = main_df.join(df)
```

**Pickling Data**

Now that I have the data, I pickle it and write it out to a file. The reason to serialize data, in this case pickle is because it allows you access it later without having to make another api call it stores the data locally, allowing quick access later. To pickle data, use the open function with the name of the pickle file, the write in binary mode or wb. Once the file is created and opened we write the data into the file using pickle.dumb, with the data in the first parameter and the file object in the second parameter. Finally we close the pickle file!

``` python
pickle_out = open('states_percent.pickle', 'wb') # Create a file called 'states_percent.pickle' and let it know that we plane on writing bytes 'wb'.
pickle.dump(main_df, pickle_out) # Writing our datafram to the pickle file
pickle_out.close() # Close the pickle file
```

**END...**