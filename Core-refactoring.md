# Core classes

Core classes and their attributes have a representation in an mathematical energy system graph:

* Node (former Entity): uid, flow (*bounds), inputs, outputs 
    * Bus
    * Component
        * Sink
        * Source
        * Transformer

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