# Temperature approach
## Abstract and Purpose
This document outlines our approach for calculating the flame temperature of the rocket. We do this because combustion temperature influences the final chamber dimensions and flow rate necessary to maintain a predetermined level of thrust. The principle we will use is the Idea that combustion occurs in two distinct and assume that these events are effectively Instantaneous. Phase 1 of combustion is effectively the chemical reaction of the components. In this phase the reaction is Assume to be completely stoichiometric But limited with a limiting reactant the second phase of compassion is the distribution of the energy across the remaining Gases increasing the temperature
## Phase 1
### Given
Reactants
Heat of formation
Molar quantity
Production 
Heat of formation
Molar quantity
Reaction Equation
### Unknown
Combustion enthalpy
Calc 1. Balance the equation
Calc 2. Calculate combustion enthalpy
## Phase 2 

***
### Given
Gas species
Temperature in k
Quantity of mols
Specific heat function in the form of shomate variables
Energy released by reaction
### Unknown
Final Gas temperature
### Process overview
This process can be split further into 3 calculations. The first two calculations aim to set up the third and final calculation by locating the “
### Calc.1 Equalize the temperature
***

Purpose
> The resulting species may not be at the same temperature. For instance the excess reactant may be at a different temperature than the products of the reaction

Process
Identify largest minimum temperature (Equilibrium temperature)
* Collect all temperatures and sort for the largest one
Looping through every species removes the energy required to heat up to an equal temperature.
* Starting with the smallest partition compare the temperature to equilibrium
* If temperature is greater than equilibrium integrate the entire partition otherwise integrate to equilibrium
* Update the temperature and energy accordingly, if temperature has not reached equilibrium start over on the next partition
### Calc. 2 Iterate to final temperature range

***
Purpose
We are unsure in which partition the final temperature is in, so we will iterate through the partitions in the pie wise function of specific heat for the lowest partition. 

Process
Loop through until no more subpartitions exist, the lower bound begins at equilibrium 
* Build a sub partition between the current temperature and the smallest maximum value
* Integrate all functions across this sub partition
* If the energy consumption is greater than remaining energy move to Calc 3, else update the energy, load the next partition from the largest value, and set temperature to previous largest value
### Calc. 3 Calculate final temperature

***
Purpose
Here we finally complete the calculation. Now that we have the final temperature range and excess energy we equate the definite integral with the former with the later. 

Process
Take the shomate equation(s) and solve for the anti derivative function
Substitute for the current temperature of each species and multiply it by its mass (fraction)
Take the sum of the previous and add it to energy to make a constant
Multiply the shomate anti derivative equation by the sum of the masses and subtract all that by the previous constant to create an expression
Solve this expression for x
