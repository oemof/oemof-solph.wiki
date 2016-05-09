# Core classes

Core classes and their attributes have a representation in an mathematical energy system graph:

* Node (former Entity): label (formely uid), inputs, outputs, registry, flow (object with optional bounds) 
    * Bus: type (or grouping by label?)
    * Component
        * Sink (multiple inputs, no output):
        * Source (multiple outputs, no input):
        * Transformer (multiple outputs, multiple inputs)

Geoinformation gets factored out into it's own class which should be used as a mixin:

  ```
  class Locatable(Node, Geoinformation): pass
  ```

All buses are balanced. If the need for unbalanced buses (e.g. resource buses) comes up it can be solved in the specific package e.g. solph by providing a subclass that holds the required attributes.
 
# Cookbook for stuff not mentioned above

Some things can be modelled using the above concepts so they are not inherent parts of the core classes.
 
## Transports

Transport objects are modelled as transformers since there is not difference.

## Storages

A storage can be defined by two transformers, charge and discharge, and an additional storage bus. That's why it does not have a direct (single node) representation in an energy system graph and is not part of the core.

## Special transformers

Special transformers such as CHP (one input, two outputs) or OneInputTwoOutputs can be modelled using the core Transformer class since multiple inputs/outputs are possible.

## Costs

Costs can be modelled by additional Buses where the corresponding flows depend on the other flows in the energy system graph.