# Old table

https://ethercalc.org/na9i1duoiqho

# Proposals from developer days

**BUS (core)**

Everything up-to-date in new core

**HEATBUS (solph)**

re_temperature: speaking name?

temperature: speaking name?

**COMPONENT (solph)**

maximum_nominal_value

**TRANSFORMER (solph)**

conversion_factor (efficiency is domain specific)

**STORAGE (solph)**

A storage has 3 decision variables!

nominal_capacity

maximum_nominal_capacity

initial_capacity

capacity_loss

state_of_charge (normalized or absolute?) (no attribute but appears in results) --> ergibt sich aus actual_value von 

in- und ouput-flow bus + max/min (DoD)

nominal_input_capacity_ratio

nominal_output_capacity_ratio

input_conversion_factor

output_conversion_factor

**CHP**

**VARIABLEEFFICIENCYCHP**

coeff

eta_total

in_max : list

in_min : list

optimization_options : dict

**SIMPLEEXTRACTIONCHP**

beta

eta_el_cond

in_max : list

optimization_options : dict

sigma