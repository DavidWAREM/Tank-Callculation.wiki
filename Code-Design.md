# Main file 
| main | [main.py](https://github.com/DavidWAREM/Tank-Callculation/blob/main/main.py) |
| --------- | ----------- |

```python
import pandas as pd
from plausibility import Plausibility, PlotDaily
from fun import *
from category import Tank

data_2017 = pd.read_excel(r'data\\Consumption_2017.xlsx')
data_2018 = pd.read_excel(r'data\\Consumption_2018.xlsx')
data_2019 = pd.read_excel(r'data\\Consumption_2019.xlsx')

print("This algorithm will calculate, if the given tank is big enough for the given outflow data,"
      "\nregarding the German law for water supply facilities.")

if __name__ == '__main__':
    start_logging()

    p_2017 = Plausibility(data_raw_2017, "2017")
    pl_2017 = PlotDaily(data_raw_2017, "2017")
    p_2018 = Plausibility(data_raw_2018, "2018")
    pl_2018 = PlotDaily(data_raw_2018, "2018")
    p_2019 = Plausibility(data_raw_2019, "2019")
    pl_2019 = PlotDaily(data_raw_2019, "2019")
    pl_2017.plot_daily()
    p_2017.check_plausibility()
    pl_2018.plot_daily()
    p_2018.check_plausibility()
    pl_2019.plot_daily()
    p_2019.check_plausibility()

    my_tank = Tank()
    my_tank.tank_data()
    my_tank.category_1()
    my_tank.category_2()
    my_tank.category_3()
    my_tank.final_calculation()
```

The main file imports the data from the given excel files for the years 2017 – 2019. Additionally it imports the other files, classes and functions and executes them. As all the classes and functions are already called in the `main.py` the `main.py`can be directly run and it will give the final result.

# Logging
|def start_logging| [fun.py](https://github.com/DavidWAREM/Tank-Callculation/blob/main/fun.py)
| --------- | ----------- |

The logging file produces the needed function, so the logging statements in the code will produce the output. The logging level is INFO, the log file is stored in the file log.log.
The logging produces INFO statements, if certen steps in the code run properly and ERROR or EXCEPTION stements, if the user gives a wrong input (e.g. ‘dd’ for “floor_number).


# Plot Data
| def plot_data | [PlotData.py](https://github.com/DavidWAREM/Tank-Callculation/blob/main/PlotData.py#L6) |
| --------- | ----------- |

The plotting function gives the user the option, to plot the yearly consumption data. In the main file, there is the query, if the user wants to plot the data. If yes, the function will produce a plot for the given year with the day of the highest consumption.

Here *pandas*, *numpy* and *matplotlib* are needed.
With all the needed parameters that are either already determined here or later if the function is called the figure of the plot is created.
```python
def plot_data(date=panda.Series(), consumption=panda.Series(), title="",
            x_label="", y_label="", size=10, color="", ask_plot=True):
    fig, axis = plt.subplots(figsize=(15, 9))
```
With `axis.scatter` a scatter plot is created based on the arguments given.
```python
axis.scatter(x=date, y=consumption,
            marker="o", s=size, color=color)
```
Using `axis.set` the labels of the axes as well as the title of the plot are determined.
With `plot.xlim()` the limit of the x-axis is being determined and with `date.min()` and `date.max()` the limits are set to the minimum and maximum value of the data series of the x-axis.
```python
axis.set(xlabel=x_label, ylabel=y_label, title=title)
plt.xlim(date.min(), date.max())
plt.grid()
```
With `np.argmax()` the row/index of the maximum consumption can be determined.
So, it can be used in the `axis.annotate` and `arrowprops` to locate where an arrow should point on the Qdmax of that year.
```python
index = np.argmax(consumption)
y_max = consumption[index]
x_max = date[index]
axis.annotate('Qdmax', xy=(x_max, y_max), arrowprops=dict(facecolor='red'))
```

# Plausibility
| def check_plausibility | [plausibility.py](https://github.com/DavidWAREM/Tank-Callculation/blob/main/plausibility.py#L6) |
| --------- | ----------- |
| **def plot_daily** | [plausibility.py](https://github.com/DavidWAREM/Tank-Callculation/blob/main/plausibility.py#L6)|

The plausibility checks, is the day with the highest consumption is in summer. If it is in winter, engineering experience shows, that it is a wrong input. If the highest consumption is in winter, the code deletes the value and checks again for the highest value. If the highest value is in summer, the code saves the new data in a new file. Before the data is deleted the raw data can be plotted if wanted.

Here *pandas* and *numpy* are needed.
Here a class `Plausbility` is defined, where two arguments *data* and *year* are defined.
```python
import pandas as pd
import numpy as np
class Plausibility:
    def __init__(self, data, year):
        self.data = data
        self.year = year
```
The *data* should later be selected from the imported data. Whereas the year is defined as a string.

A second function will be defined as `check_plausibility`.
```python
def check_plausibility(self):
    i = 1
    while i > 0:

        data_cons_max = self.data['Consumption'].max()
        date_cons_max = self.data['Date'][self.data['Consumption'] == data_cons_max]
        date_peak_day = np.array(date_cons_max)
        month_peak_day = pd.to_datetime(date_peak_day).month
```
Here we use the *while* statement to see if the month of the daily peak consumption is a "Summer" month. 
The *while* loop will continue until the month is a "Summer" month (`i = 0`).
The steps that are being done here is first getting the highest daily consumption using `data.max()`
After that the date where the highest daily consumption occurred is taken with `data[][data[] == data.max()]`
To be able to determine the month we need to use `np.array()` and `pd.to_datetime().month`.

After getting the month we will use the *if* statement to see if the month is a "Summer" month.
Here we defined Summer from June(6) to September(9).
```python
if 5 < month_peak_day < 10:
    i = 0
    self.data.to_excel("data\\Plausible_Consumption_" + self.year + ".xlsx", index=False)
    logging.info(f"The user input for {self.year} is yes.")
else:
    i = 1
    index = np.argmax(self.data['Consumption'])
    logging.info(f"The raw {index} was a wrong value and was extinguished.")
    self.data = self.data.drop(index)
```
Here we say check with the *if* statement if the month is between Mai(5) and October(10).
- If it is between those months then the variable *i* will get the value 1. So, the *while* loop can close. 
  As here the daily peak consumption is already or finally in summer the data will be saved into an Excel `.xlsx` file in the *data* folder.
- If it is not between those months we will delete that consumption. Therefore the row (index) of the maximum daily consumption will be determined with `np.argmax()`.
  Afer getting the index the row with the maximum daily consumption will be deleted using `data.drop()`.

As mentioned the class `PlotDaily`is defined to plot the raw data if wanted.
This class inherits from the class `Plausibility` as the arguments can be used again in this class. 
In the function `plot_daily` first the user will be asked if he/she wants to see the plot of the raw data or not.
With this the user can determine to plot the data or not.
```python
class PlotDaily(Plausibility):
    def plot_daily(self):
        plot_in = input("Should the Consumption in " + self.year + " be shown? (Please answer in yes/no)")
```
With the input of the user of **yes** or **no** the `plot_data` function from the `plotdata.py`is called and `plt.show()`is `True`or `False`.
Using the `if` statement the plot will be activated or not.
```python
if plot_in == "yes":
            # plot data
    plot_data(self.data['Date'], self.data['Consumption'], "Daily Consumption", "Date [year-month]",
                "Consumption[M3/day]", 10, "navy", True)
    logging.info(f"The user input for {self.year} is yes.")
elif plot_in == "no":
            # not plotting the data
    plot_data(self.data['Date'], self.data['Consumption'], "Daily Consumption", "Date [year-month]",
                "Consumption[M3/day]", 10, "navy", False)
    logging.info(f"The user input for {self.year} =! yes.")
return True
```

# Calculate Criteria 1 
| def category_1 | [Category.py](https://github.com/DavidWAREM/Tank-Callculation/blob/main/Category.py#L106) |
| --------- | ----------- |
| Input:    | Data as excel sheets year 2014-2019    |
| Output:   | Criteria-1 = half of maximum discharge |

1. Import the data from the plausability check from Excel Sheets using Pandas' Dataframe, Repeat for years 2014 to 2019
2. The imported Excel Sheets have two Columns: Datum and Verbrauch, find the maximum value from Verbrauch column for each year. 'Datum' column indicates the date and 'Verbauch' column the consumption on this particular date.
3. Create an Array of list with all Maximum water consumption from each year.
4. Calculate maximum discharge in all these years, indicated as 'qdmax'
5. The criteria-1 for capacity calculation shall be half of qdmax.


# Calculate Criteria 2 
| def category_2 | [Category.py](https://github.com/DavidWAREM/Tank-Callculation/blob/main/Category.py#L153) |
| --------- | ----------- |
| Input:    | Input from the user regarding the supplied area.    |
| Output:   | Additional amount of water volume in case of a fire.    |

1. Askes the user about the supplied area (residual, commercial or industrial), the maximum number of floors in the area and the risk of fire spread (small, medium or high). .
2. Out of the given input the code calculates the additional need of water for the case of the fire.



# Calculate Criteria 3 
| def category_3 | [Category.py](https://github.com/DavidWAREM/Tank-Callculation/blob/main/Category.py#L348) |
| --------- | ----------- |
| Input:    |   Hourly inflow and outflow data from previous years.  |
| Output:   |   The needed minimum tank volume, that the water column is higher than 0.5 meters for the given inflow and outflow.   |

1. First the imports of the hourly data for the years 2019 and 2018 is done. 
2. Then the codes read every line and calculates the difference between inflow and outflow (q_fluc = Volume of fluctuations).
3. The biggest difference then is detected. 
4. The minimum water volume in the tank (q_min) is calculated by the floor area * 0.5.
5. The output of criteria 3 is a volume (q_fluc + q_min).


# Final Calculation

def final_calculation | [Category.py](https://github.com/DavidWAREM/Tank-Callculation/blob/main/Category.py#L383) |
| --------- | ----------- |
| Input:    | criteria 1 - 3, water tank volume |
| Output:   | Answer is the water tank big enough, how big should it be? |

1. Compares the three criteria and takes the biggest one.
2. Compares the biggest criteria with the given tank volume.
3. Gives an output regarding the given tank is big enough and how big the biggest criteria is.

