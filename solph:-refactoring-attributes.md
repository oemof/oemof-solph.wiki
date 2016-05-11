![](https://gist.githubusercontent.com/ckaldemeyer/0115fa275a692f7fb916496793130f9d/raw/7e031ff90d0082f26d8cdd4fa8720faaa06e10bf/classes.svg)

https://ethercalc.org/na9i1duoiqho

BUS (core)

Everything up-to-date in new core

HEATBUS (solph)

re_temperature: speaking name?
temperature: speaking name?


COMPONENT (solph)

maximum_nominal_value

TRANSFORMER (solph)

conversion_factor (efficiency is domain specific)

STORAGE (solph)

Speicher hat 3 Entscheidungsvariablen

nominal_capacity
maximum_nominal_capacity
initial_capacity
capacity_loss
state_of_charge (normalized or absolute?) (no attribute but appears in results) --> ergibt sich aus actual_value von in- und ouput-flow bus + max/min (DoD)
nominal_input_capacity_ratio
nominal_output_capacity_ratio
input_conversion_factor
output_conversion_factor

CHP

VARIABLEEFFICIENCYCHP

coeff
eta_total
in_max : list
in_min : list
optimization_options : dict


SIMPLEEXTRACTIONCHP

beta
eta_el_cond
in_max : list
optimization_options : dict
sigma