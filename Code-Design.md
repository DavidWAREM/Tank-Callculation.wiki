# Main file 
| main | [main.py](https://github.com/DavidWAREM/Tank-Callculation/blob/main/main.py) |
| --------- | ----------- |

The main file imports the data from the given excel files for the years 2017 – 2019. Additionally it imports the other files, classes and functions and executes them.

# Logging
|def start_logging| [fun.py](https://github.com/DavidWAREM/Tank-Callculation/blob/main/fun.py)
| --------- | ----------- |

The logging file produces the needed function, so the logging statements in the code will produce the output. The logging level is INFO, the log file is stored in the file log.log.
The logging produces INFO statements, if certen steps in the code run properly and ERROR or EXCEPTION stements, if the user gives a wrong input (e.g. ‘dd’ for “floor_number).


# Plot Data
| def plot_data | [PlotData.py](https://github.com/DavidWAREM/Tank-Callculation/blob/main/PlotData.py#L6) |
| --------- | ----------- |

The plotting function gives the user the option, to plot the yearly consumption data. In the main file, there is the query, if the user wants to plot the data. If yes, the function will produce a plot for the given year with the day of the highest consumption.


# Plausibility
| def check_plausibility | [plausibility.py](https://github.com/DavidWAREM/Tank-Callculation/blob/main/plausibility.py#L6) |
| --------- | ----------- |

The plausibility checks, is the day with the highest consumption is in summer. If it is in winter, engineering experience shows, that it is a wrong input. If the highest consumption is in winter, the code deletes the value and checks again for the highest value. If the highest value is in summer, the code saves the new data in a new file.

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

