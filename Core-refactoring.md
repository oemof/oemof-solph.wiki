# Core classes

Core classes and their attributes have a representation in an mathematical energy system graph. 

* Node (former Entity)
    * Bus
    * Component
        * Sink
        * Source
        * Transformer

A storage can be defined by two transformers and one bus and does not have a represantation in an energy system graph. Thus, it is not in the core. Special transformers such as CHP (one input, two outputs) can be modelled using the core Transformer class since multiple inputs/outputs are possible.