## Variable names, units and other attributes

### Introduction

Everyone who runs a flux tower has their favourite, usually unique, home-made convention when it comes to naming variables and the syntax used for units.  Sometimes, they'll even invent a different convention for each tower in a network.  Sometimes, they'll get so carried away with their cleverness that they'll use completely different ways of writing the same unit **within the same data logger program**.

Sadly, such creativity has to be curtailed in the interests of simplicity and time saving.  And such creativity has to firmly suppressed if we are to produce a homogeneous data set across multiple sites while meeting rigous convention standards such as Climate and Forecasting Metadata Conventions.

To this end, PyFluxPro imposes rules on variable naming, ways of expressing units and other variable attributes.  This section describes these rules.



| Prefix | Units    | long_name                      | standard_name                               |
| ------ | -------- | ------------------------------ | ------------------------------------------- |
| AH     | g/m^3    | Absolute humidity              | mass_concentration_of_water_vapor_in_air    |
| CO2    | umol/mol | CO2 concentration              | mole_fraction_of_carbon_dioxide_in_air      |
|        | mg/m^3   | CO2 concentration              | mass_concentration_of_carbon_dioxide_in_air |
| EC     | dS/m     | Electrical conductivity (soil) | *electrical_conductivity_of_soil*           |
| Fa     | W/m^2    | Available energy               | *surface_upward_flux_of_available_energy*   |
|        |          |                                |                                             |

