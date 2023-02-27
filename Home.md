# Student Project: Automation of DVGW W300-1 compliant tank design - Group ASDF
![Water Tank](https://www.hrgreen.com/wp-content/uploads/2022/03/HRG-Pasadena-water_0855-scaled-1.jpg)
> Image Courtesy
[HR Green - Choosing right water storage community important decision](https://www.hrgreen.com/blog/choosing-right-water-storage-community-important-decision/)

## Background

The DVGW W300-1 law gives the needed criteria for a water tank design in volume. Sometimes the water consumption of a water tank changes and therefore there has to be evaluated after a certain time, if the tank with the given outflow still fulfils the DVGW W300-1 law. This code checks automatically, if the criteria are still fulfilled. 


## Requirements

As the demand of an area can change with time the needed volume of a water tank supplying this area may also change. Therefore, using past daily consumption data of the last couple of years as well as the hourly inflow and outflow of the water tank on a peak day a new needed volume should be determined.

## Python Programming
The code is divided into three parts, each one to calculate a criteria. At last, the water tank capacity is the summation of all three criteria. The software library Panda is used to import the excel data and to imported data is handled as a Dataframe, which in-turn uses Numpy.

