Read a CSV file with data in multiple columns and compute mean, median mode of each of the columns. 
import pandas as pd
import numpy as np

data=pd.read_csv("/content/sample_data/data.csv")
#print(p)
mean=data.mean()
mode=data.mode()
median=data.median()
print("Mean of each colunm:")
print(mean)
print()
print("Mode of each colunm:")
print(mode)
print("median of each colunm:")
print(median)




Create a game (like lottery/ rock paper/scissors) and write a python code to record how many times the computer won and the user won in an excel file. Plot the graph showing the success rate of user and computer with different colors


import numpy as np


import random

import pandas as pd

import matplotlib.pyplot as plt

user=0

comp=0

results=[]

ip=int(input("Enter the number of trials: "))

for i in range(0,ip,1):

  x= random.randint(1,9)

  y=int(input("Enter a number: "))

  print(x)

  print(y)

  if y>x:

    user+=1

    result='You won'

  else:

    comp+=1

    result='Comp won'

  results.append(result)

print(user)

print(comp)

if user>comp:

  print("You won")

elif user==comp:


  print("Tie")

  result='Tie'

else:

  print("Computer Won")


print(results)

a=np.array(['User point','Comp point'])

b=np.array([user,comp])

c=['b','r']

plt.bar(a,b,color=c)

plt.show()

a=pd.DataFrame(results,columns=['Results'])

a.to_excel('out_turn.xlsx',index=False)


Plot each of the columns with different colors (check what kind of graph is suitable

import pandas as pd

import matplotlib.pyplot as plt


data = pd.read_csv("/content/sample_data/height_weight.csv")


# Selecting numeric columns for plotting

numeric_columns = data.select_dtypes(include=[np.number])


# Plotting each column with different colors

for column in numeric_columns.columns:

    plt.figure(figsize=(10, 6))  # Adjust the figure size as needed

    
    plt.scatter(data.index, data[column], label=column, alpha=0.7)

    
    plt.title(f"{column} vs Index")

    plt.xlabel("Index")

    plt.ylabel(column)

    plt.legend()
    
    plt.show()
