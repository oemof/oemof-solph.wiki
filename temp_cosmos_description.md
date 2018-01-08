```diff
  The framework and its underlying concept are implemented using an objectoriented approach
  in the high-level programming language Python
- . It is published under the GNU GPL3 license and consists of different libraries
- that can be grouped according to their mutual compatibility, resulting in the layer structure shown
- in Figure 2.
+ , published under the GNU GPL3 license.
+ The content of the framework is grouped in functional and organisational units.
+ To lower the entry and review barriers between the libraries as many commonalities as possible
+ are used/ensured/implemented(?).
- Four main layers can be used to categorize the libraries:
+ Therefore four layer are used to categorize the libraries with their dependencies and commonalities.
+ (All layers in the oemof cosmos should be related to the field of energy system modelling ???)

  1. At the core layer the generic graph structure is implemented. At this layer
  the basic application programming interface (API) is defined. Additionally,
  the description of an energy system as well as the format of input and output
  data for core-objects is defined.
+ As this structure is generalisable this layer is intended to be the base for existing and
+ future model approaches. Beispiel(?)

  2. The namespace layer contains these associated libraries that are based on the core
  APIs and inherit from core-objects. These could be libraries for
- cost or power-flow optimization or other purposes.
+ for all kind of models as cost, power-flow or any kind of optimisation approaches.
+ By now only one library is based on the core layer is implemented but the structure is 
+ capable to add further concepts such as rule based optimisation...
+ (da würde ich noch gucken, wie alternative Ansätze prägnant heißen)

  3. The oemof layer contains libraries associated with oemof. It is not based on
  a cross-level API. However, it is developed within the framework and conse-
  quently follows common development rules (Section 3.3)
- . These libraries can either be used independently or combined with all other libraries.
+ , which makes it easy to combine them within an application.
+ As most modellers are not primarily programmers, sharing the same developing, structure and
+ documentation helps to learn the ropes of useful libraries. Due to their concluded API these
+ libraries can be used, reviewed and developed by third part modellers and experts as well.
+ Examples. Windpowerlib - feed-in time series of wind energy turbines from metrological data.

- 4. Finally, the outermost linked packages layer includes open source projects
- known to be used by or to use libraries from the layers below. These open
- source projects complete the toolbox for energy modelling. With this layer
- the advantage of synergies with energy related open source projects that link
- to or are linked to the framework is used.
+ 4. As Pfenning et. al [...] mentioned that open source does not necessarily leads
+ to cooperation the fourth layer contains libraries that could be part of the layers below but
+ already exist as a community project and have been proofed to be integrable in oemof models due
+ to quality and longevity. Therefore the focus lies on the provision of adapters and the 
+ contribution to these projects.
+ Example pvlib: Adapters in feedinlib / examples, contribution to implement the needs of energy system modellers.
```