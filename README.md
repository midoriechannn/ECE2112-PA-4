# ECE2112 PA #4 | DOCUMENTATION

**After downloading the file, it is placed within the same directory as the jupyter notebook named `"ECE2112_PA4"`.**


**ECE BOARD EXAM PROBLEM:**

**Using data wrangling and data visualization technique with storytelling, analyze the data and present different (i) data frames; and (ii) visuals using the dataset given.**

**DATA WRANGLING**

**&nbsp;&nbsp;&nbsp;&nbsp;1. Create the following data frames based on the format provided:**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

**Example: Vis = [“Name”, “Gender”, “Track”, “Math<70”]; hometown is constant as Visayas**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
**Output:**
| Name   | Gender |   Track |   Math |
|---:|:------------------|------:|------:|
| S4 | Male | Instrumentation | 65 |
| S11 | Female | Communication | 48 |
| S22 | Female | Communication | 64 |

**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a. Filename: Instru = [“Name”, “GEAS”, “Electronics >70”]; where track is constant as Instrumentation and hometown Luzon**

**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b. Filename: Mindy = [ “Name”, “Track”, “Electronics”, “Average >=55”]; where hometown is constant as Mindanao and gender Female**


**CODE**
```
#Imports the pandas and matplotlib libraries
import pandas as pd
import matplotlib.pyplot as plt
```
▸ The pandas library is imported as pd while the matplotlib library is imported as plt.

```
# Loads and displays the excel file
df = pd.read_excel('board2.xlsx')
df
```
▸ The `board2.xlsx` file is loaded using the `pd.read_excel()` function, and then displayed.

**OUTPUT 1**
|    | Name   | Gender   | Track            | Hometown   |   Math |   Electronics |   GEAS |   Communication |
|---:|:-------|:---------|:-----------------|:-----------|-------:|--------------:|-------:|----------------:|
|  0 | S1     | Male     | Instrumentation  | Luzon      |     58 |            89 |     75 |              78 |
|  1 | S2     | Female   | Communication    | Mindanao   |     52 |            75 |     90 |              52 |
|  2 | S3     | Female   | Instrumentation  | Mindanao   |     83 |            74 |     77 |              57 |
|  3 | S4     | Male     | Instrumentation  | Visayas    |     65 |            58 |     91 |              68 |
|  4 | S5     | Male     | Communication    | Luzon      |     59 |            86 |     43 |              88 |
... | ... | ... | ... | ... | ... | ... | ... | ... |
| 25 | S26    | Female   | Instrumentation  | Visayas    |     71 |            47 |     83 |              62 |
| 26 | S27    | Male     | Microelectronics | Visayas    |     70 |            47 |     40 |              86 |
| 27 | S28    | Male     | Communication    | Visayas    |     85 |            53 |     80 |              53 |
| 28 | S29    | Male     | Instrumentation  | Mindanao   |     73 |            48 |     71 |              62 |
| 29 | S30    | Male     | Instrumentation  | Luzon      |     78 |            81 |     57 |              56 |

**Data Wrangling**
```
# Creates/displays a subset of the DataFrame 'df' 
Instru = df.loc[(df['Track'] == 'Instrumentation') &
                (df['Hometown'] == 'Luzon') &
                (df['Electronics'] > 70),
                ['Name', 'GEAS', 'Electronics']].reset_index(drop=1)
Instru
```
▸ The data frame `df` is indexed using the `.loc[]` function to create a new subset named `Instru`.

▸ `(df['Track'] == 'Instrumentation')` filters the rows where the `Track` column has the value `Instrumentation`.

▸ `(df['Hometown'] == 'Luzon')` further filters the rows to only include those where the `Hometown` column has the value `Luzon.`

▸ `(df['Electronics'] > 70)` ensures that only rows where the `Electronics` score is higher than 70 are selected.

▸ The `&` operator combines these conditions to one single constrain, so only rows meeting all three conditions are included in the new data frame.

▸ `['Name', 'GEAS', 'Electronics']` specifies the columns to be displayed.

▸ Lastly, `.reset_index(drop=1)` resets the index of the newly filtered data frame and drops the original index.

**OUTPUT 2**

|    | Name   |   GEAS |   Electronics |
|---:|:-------|-------:|--------------:|
|  0 | S1     |     75 |            89 |
|  1 | S8     |     64 |            81 |
|  2 | S30    |     57 |            81 |

```
# Adds a new column called "Average" that contains the mean value of the grades
df['Average'] = df[['Math', 'Electronics', 'GEAS', 'Communication']].mean(axis=1)

# Generates a filtered version of the DataFrame 'df' that includes only the desired data
Mindy = df.loc[(df['Hometown'] == 'Mindanao') &
               (df['Gender'] == 'Female') &
               (df['Average'] >= 55), 
               ['Name', 'Track', 'Electronics', 'Average']].reset_index(drop=1)
Mindy
```

▸ A new column called **`Average`** is created in `df`, storing the mean of four columns: `Math`, `Electronics`, `GEAS`, and `Communication`.

▸ `.mean(axis=1)` calculates the average **row-wise** (since `axis=1` performs the operation across columns for each row).

▸ The DataFrame `df` is then filtered using `.loc[]` to create a new subset named `Mindy`.

▸ `(df['Hometown'] == 'Mindanao')` selects rows where **Hometown** is *Mindanao*.

▸ `(df['Gender'] == 'Female')` keeps only rows where **Gender** is *Female*.

▸ `(df['Average'] >= 55)` ensures that only rows with an **Average** of 55 or higher are included.

▸ `['Name', 'Track', 'Electronics', 'Average']` specifies which columns to display in the resulting subset.

▸ `.reset_index(drop=1)` resets the index of the subset so it starts from zero and removes the original index.

**OUTPUT 3**
```
|    | Name   | Track            |   Electronics |   Average |
|---:|:-------|:-----------------|--------------:|----------:|
|  0 | S2     | Communication    |            75 |     67.25 |
|  1 | S3     | Instrumentation  |            74 |     72.75 |
|  2 | S15    | Microelectronics |            41 |     59    |
|  3 | S17    | Microelectronics |            79 |     70.5  |
|  4 | S20    | Communication    |            60 |     66.5  |
```

**DATA VISUALIZATION**

```
# Creates a plotter function for avoiding the repetition
def plotter(column):
    # Group by the chosen column and calculate average
    avg_by_column = df.groupby(column)['Average'].mean()
    
    # Setting the figure's size
    plt.figure(figsize=(5,6))
    
    # Creates a bar graph
    plt.bar(avg_by_column.index, avg_by_column.values)
    
    # Labels for the graph
    plt.title('Average Grades by ' + column)
    plt.ylabel('Average Grade')
    plt.xlabel(column)
    
    # Displays the plot
    plt.show()

# Function call to create a plot by 'Gender'
plotter('Gender')

# Function call to create a plot by 'Track'
plotter('Track')

# Function call to create a plot by 'Hometown'
plotter('Hometown') 
```

▸ **Defines a function `plotter(column)`**
This function avoids repeating code when creating bar graphs of **average grades grouped by a chosen column** (like Gender, Track, or Hometown).


▸ **`avg_by_column = df.groupby(column)['Average'].mean()`**
Groups the DataFrame `df` by the chosen column (e.g., Gender),
then calculates the **mean of the "Average" column** for each group.


▸ **`plt.figure(figsize=(5,6))`**
Sets the graph size to **5 inches wide and 6 inches tall**.


▸ **`plt.bar(avg_by_column.index, avg_by_column.values)`**
Creates a bar chart where:

* **X-axis** = the unique values of the chosen column (like Male/Female, STEM/ABM, etc.).
* **Y-axis** = the mean of the "Average" grades for each group.


▸ **`plt.title('Average Grades by ' + column)`**
Adds a title to the graph, clearly stating what category is being compared.


▸ **`plt.ylabel('Average Grade')`**
Labels the y-axis as "Average Grade".


▸ **`plt.xlabel(column)`**
Labels the x-axis with the column name (e.g., Gender, Track, or Hometown).


▸ **`plt.show()`**
Displays the bar chart on the screen.


▸ **Function Calls:**

* `plotter('Gender')` → Creates a bar chart of **Average Grade by Gender**.
* `plotter('Track')` → Creates a bar chart of **Average Grade by Track**.
* `plotter('Hometown')` → Creates a bar chart of **Average Grade by Hometown**.


**OUTPUT 4**


<img width="509" height="546" alt="image" src="https://github.com/user-attachments/assets/ac29c614-c30c-4673-988b-a43706bda0fb" /><img width="520" height="552" alt="image" src="https://github.com/user-attachments/assets/cb4d4069-6333-490c-bf0e-76e16852db1f" /><img width="534" height="566" alt="image" src="https://github.com/user-attachments/assets/35bda54a-7461-4604-b2f7-5ff5a1651399" />



**Does chosen track in college, gender, or hometown contributes to a higher average score?** 
 
**1. Average Grades by Gender**

From bar chart:
- Male students have a slightly higher average grade than Female students.

▸ This suggests that gender has some influence, with females performing a bit better overall.

**2. Average Grades by Track**

From the bar chart:
- Communication students have the highest average grades.
- Microelectronics students come next.
- Instrumentation students have the lowest average grades.
  
▸ Which indicates that the chosen track contributes to performance, with Communication students tending to do better.

**3. Average by Hometown**
   
From the bar chart:
- Luzon students score the highest.
- Visayas students are in the middle.
- Mindanao students have the lowest average.
  
▸ Which suggests that hometown plays a role, with Luzon students achieving slightly higher scores on average.


