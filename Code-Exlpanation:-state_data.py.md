# Program: state_data.py

**Overview:**

state_data.py is the first python program for this project. This program grabs House Price Index data from quandl and serializes the data into a pickle file.




**What is Quandl?**

Based off their website Quandl is 'Quandl is a platform for financial, economic, and alternative data that serves investment professionals.' Basically it's a company that has data sets and lets people use them. Some of the data sets are free and some cost money. 




**Why Python?**

I decided to use python because I have heard good things about their data analysis library and I went to further develop my python skills.




### Breaking Down the Program:

**Libaries** 

The three libraries needed for this program are quandl, pandas and pickle. Note I needed to install quandl, pickle and pandas in order to use it. To install `pip install quandl`, `pip install pickle`, and  `pip install pandas`, this allowed me to use quandl, pickle and pandas packages later on. Pandas is pythons data analysis library, more detail can be found [here](http://pandas.pydata.org/). Pickle is pythons way to serialize data.

``` python
import quandl          
import pandas as pd    
import pickle          
```

**Quandl API Key** 

In order to download and get the data from the quandl api, I needed to make an account. It was free and allows an easy to get there data. Once I created an account I was given an API key, this is needed to use the API. I put mine in a text file. All I'm doing here is opening the file where I have it and putting in a variable called q_key.

``` python
q_key = open("api_key.txt", "r").read()        
```

**Grabbing State Abbreviations**
The purpose of this function is to get all 50 state abbreviations and put them in a list. This will be needed later when I grabbed all 50 states HPI data. The read_html grabs all html tables from the webpage specified and returns them as a list of DataFrame objects. The website specified in the parameters has a list of the states and their corresponding abbreviations. Now I wanted to return the abbreviations, I did this by selectiong the the first table  and then the first column `[0][0]`, now I wanted just the abbreviations not the title that says 'abbv', I did this by adding `[1:]`.

``` python
def state_list():
    states = pd.read_html('https://simple.wikipedia.org/wiki/List_of_U.S._states') 
    return states[0][0][1:]
```

**Creating a DataFrame and Grabbing list Abbreviations**

Next I created a data frame called main_df using pandas data frame functon. A data frame is a 2-dimensional labeled data structure with columns of potentially different types. I sort of think its a Excel spreadsheet or SQL table. Once I did that I grabbed the abbreviations of all 50 states with the function I created earlier.


``` python
main_df = pd.DataFrame()

#Grabbing the list of states
states = state_list()
```

**Grabbing HPI Data from Quandl**

The data set I used later is from the company Freddie Mac specifing HPI. Looking at the Quandl website once I was in the Freddie Mac data set, the query for the API is 'FMAC/HPI_[Insert State Abbreviation here]'. I know the structure of the query for the api, how did I call it? From the documentation it's simple, use the get function with query then the API key as parameters. Now onto the fun part, I looped through the list of abbreviations and create the query by concatenating the FMAC/HPI with the state. Then I renamed the column to that state, converted it to a percentage, print out the query so I saw the progress and added it to the data frame created earlier. The logic for that checks if the main_df data frame is empty, if it is empyt then adds the data, otherwise it joins the data with the existing data.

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

Now that I have the data, I pickled it and wrote it out to a file. The reason to serialize data, in this case pickle is because it allows you access to it later without having to make another api call. It stores the data locally, allowing quick access later. To pickle data, use the open function with the name of the pickle file in the first parameter, then write in binary mode or wb in the second parameter. Once the file is created and opened I wrote the data into the file using pickle.dump, with the data in the first parameter and the file object in the second parameter. Finally I close the pickle file!

``` python
pickle_out = open('states_percent.pickle', 'wb') # Create a file called 'states_percent.pickle' and let it know that we plane on writing bytes 'wb'.
pickle.dump(main_df, pickle_out) # Writing our datafram to the pickle file
pickle_out.close() # Close the pickle file
```

**END...**