Core classes and their attributes have a representation in an mathematical energy system graph. 

Core classes are:

* Node (former Entity)
    * Bus
    * Component
        * Sink
        * Source
        * Transformer

Transports objects are modelled as transformers since there is not difference.

A storage can be defined by two transformers and one bus and does not have a representation in an energy system graph. Thus, it is not part of the core.

Special transformers such as CHP (one input, two outputs) can be modelled using the core Transformer class since multiple inputs/outputs are possible.