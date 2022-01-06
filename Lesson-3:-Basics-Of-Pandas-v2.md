# Basics

Now the we learnt to do most of the excel functions in Python using the following as a reference:

![image](https://user-images.githubusercontent.com/29664888/146557310-bc6f8f6e-88c9-443c-b6e0-f0dcfec8e062.png) 

However, we were not able to do the following yet:

![image](https://user-images.githubusercontent.com/29664888/146557001-46f31b86-a0ef-4305-aa6c-10c8bc689bce.png)

We could have used a combination of for loops and conditional statements but it will just become messy! It is time to learn the proper way to do things for data science. That is to use a Python library called Pandas that has many modules ideal for data science.

To use Pandas we need to import it as using `import pandas as pd`. The `as pd` part is a just an alias we will use. Next, we need to store our data into a new data type, that is similar to a `Dictionary` but far more versatile, this is called a `DataFrame` and its unique to Pandas. This is done done in two ways. The first uses a grouped lists and the second uses a dictionary:

```python
import pandas as pd

index=[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
age=[39, 25, 29, 46, 22, 35, 22, 49, 30, 40, 30]
gender = ["M","M","F","M","F","F","F","M","M","F","M"]
country = ["South Africa","Botswana","South Africa","South Africa","Kenya","Mozambique","Lesotho","Kenya","Kenya","Egypt","Sudan"]

group_list = [index,age,gender,country]

df_list = pd.DataFrame(group_list)

# transpose of dataframe
df_list = df_list.transpose()

# specifying column names
df_list.columns = ['Index', 'Age', 'Gender','Country']

print("Dataframe from grouped lists:")
print(df_list)

# Using a dictionary

dataset = {'Index': index, 'Age': age,'Gender': gender,'Country':country}

df = pd.DataFrame.from_dict(dataset)
df.drop(['Index'],inplace=True,axis=1)

print("Dataframe from dictionary:")
print(df)
```

Output:

```
Dataframe from grouped lists
   Index Age Gender       Country
0      0  39      M  South Africa
1      1  25      M      Botswana
2      2  29      F  South Africa
3      3  46      M  South Africa
4      4  22      F         Kenya
5      5  35      F    Mozambique
6      6  22      F       Lesotho
7      7  49      M         Kenya
8      8  30      M         Kenya
9      9  40      F         Egypt
10    10  30      M         Sudan
Dataframe from dictionary
    Index  Age Gender       Country
0       0   39      M  South Africa
1       1   25      M      Botswana
2       2   29      F  South Africa
3       3   46      M  South Africa
4       4   22      F         Kenya
5       5   35      F    Mozambique
6       6   22      F       Lesotho
7       7   49      M         Kenya
8       8   30      M         Kenya
9       9   40      F         Egypt
10     10   30      M         Sudan
```


https://www.datacamp.com/community/blog/python-pandas-cheat-sheet?utm_medium=email&utm_source=customerio&utm_campaign=dec_flash_2

## Creating a data frame and creating row header in Python itself

```python
# pandas package is required
import pandas as pd
  
# declaring a data frame  with three rowsand three columns
data = [['Mallika', 23, 'Student'], [
    'Yash', 25, 'Tutor'], ['Abc', 14, 'Clerk']]
  
# creating a pandas data frame
data_frame = pd.DataFrame(data, columns=['Name', 'Age', 'Profession'])
  
# printing data frame
print("Data frame")
print(data_frame)
  
# printing row header
print("Row header")
  
print(list(data_frame.columns))
```

Print a column of all data with header:

`data_frame['Name']`

Change specific value:

`df.at[0,’Age']= 20 `

or

`df.at[0,df.column[1]]= 20 `

List header names:

`  list(data_frame.columns)`

Get info of data frame: 

 ` data_frame.info`

Print rows at index 0,1,2:

`  data_frame.loc[[0,1,2]]`

Print row at index 1:

 ` data_frame.loc[1]`

Print specific value:

`print(data_frame.iloc[0,0])`

`Out[42]: 'Name'`

For loop of column values:

```python
for i in range(0,3):
    print(data_frame.iloc[i,0])
Name
John
Dave

```

Length of df:

```python
data_frame.shape[0]
Out: 4

len(data_frame.index)
Out: 4

```

## Stats

```python
print(data_frame.describe())
Out: 
        Name Age Profession
count      4   4          4
unique     4   4          4
top     John  23      Clerk
freq       1   1          1

```

## Reordering Columns

#https://towardsdatascience.com/reordering-pandas-dataframe-columns-thumbs-down-on-standard-solutions-1ff0bc2941d5
```python
import pandas as pd# Write some example data
df = pd.DataFrame({'A':['Al','Myke','Lovie','Dash'], 
                   'B': [6,7,6,6],
                   'C':['Ogna','Hayes','Stoltz','Edens'],
                   'D':['A+','A-','B','C'],
                   'E':['Green','Red','Blue','Yellow'],
                   'F':['Coins','Stamps','Coins','Cards']})
                   
print(df)

# Reset DataFrame with columns in desired order
df2 = df[['F','D','A','C','E','B']]
print(df2)

# Pop and insert method
DColumn = df2.pop('D')
df2.insert(0,'D',DColumn)

print(df2)
```

## Remove Outliers

```python
from scipy import stats
import numpy as np

mylist = [100,110,125,95,115,5,10,100,51,105,10]
print(mylist)
z = stats.zscore(mylist)
print(z)
z = list(np.abs(stats.zscore(mylist)))
thresh = 2
# print(np.where(z > 2))
for index, i in enumerate(mylist):
    if z[index] > 3:
        print(index)
        mylist.remove(3)
    print(index)

print(mylist)
mylist2 = [100,110,125,95,115,5,10,100,51,105,10]


# https://www.kite.com/python/answers/how-to-remove-outliers-from-a-pandas-dataframe-in-python

z_scores = np.abs(stats.zscore(mylist2))
filt_ent = z_scores < 1.5
      
    

print(filt_ent)
```


Ref: https://pandas.pydata.org/