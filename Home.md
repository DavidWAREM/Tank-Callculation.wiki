# Student Project: Automation of DVGW W300-1 compliant tank design - Group ASDF
![Water Tank](https://www.hrgreen.com/wp-content/uploads/2022/03/HRG-Pasadena-water_0855-scaled-1.jpg)
> Image Courtesy
[HR Green - Choosing right water storage community important decision](https://www.hrgreen.com/blog/choosing-right-water-storage-community-important-decision/)

## Background

The DVGW W300-1 law gives the needed criteria for a water tank design in volume. Sometimes the water consumption of a water tank changes and therefore there has to be evaluated after a certain time, if the tank with the given outflow still fulfils the DVGW W300-1 law. This code checks automatically, if the criteria are still fulfilled. 

## Terminology

As the demand of an area can change with time the needed volume of a water 
tank supplying this area may also change. Therefore, using past daily consumption 
data of the last couple of years as well as the hourly inflow and outflow of the 
water tank on a peak day a new needed volume should be determined.

Based on the DVGW W300-1 the tank should cover up certain scenarios. Therefore the following categories are defined:
1. The Volume should at least be able to supply the area for half a day of a day with maximum consumption:
    **V = 0.5 * Qdmax**
2. In case of a fire the tank should be able to give water for fire fighting for 2 hours while being able to cover about one third of a day (~ 7 hours) of a day with maximum consumption: 
    **V = (2 * V_fire) + (0.3 * Qdmax)**
3. As the tank should not be empty as otherwise air could enter the pipes the tank should always hava a minimum volume inside. Therefore a minimum water height of 0.5 m is needed in the tank
   The tank is also needed to equalize the fluctuation of the water consumption in the area.
   Adding both volumes the needed volume: **V = Q_fluk + Q_min**

As the tank should cover all scenarios, only the biggest volume needs to be compared with the current volume of the water tank. 
So, we can determine if the tank is big enough or even too big so the volume needs to be reduced or if it is to small and needs to be planned new with a bigger volume.

## Requirements

Python libraries: numpy, pandas and matplotlib 

As the demand of an area can change with time the needed volume of a water tank supplying this area may also change. Therefore, using past daily consumption data of the last couple of years as well as the hourly inflow and outflow of the water tank on a peak day a new needed volume should be determined.

## Python Programming
The code is divided into three parts, each one to calculate a criteria. At last, the water tank capacity is the summation of all three criteria. The software library Panda is used to import the excel data and to imported data is handled as a Dataframe, which in-turn uses Numpy.

