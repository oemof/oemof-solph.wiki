![oemof_logo_small](https://cloud.githubusercontent.com/assets/4760584/14350714/53648842-fccb-11e5-91f6-ebe21c891289.png)

### Core

- Fixed API (attributes/methods)
- There is a team of core/main developers making decisions via consensus
- New methods/attributes have to be approved by the core developers
- Fixed set of classes (class hirarchy cut-off at a certain level)
- using the oemof developer rules
- Special rules for new features

### Namespace

- Directly connected to oemof core classes
- Organisation team for every namespace-package (is part of namespace team)
- Packages sharing oemof's namespace have to understand/be able to work with the API
- They shouldn't be (designed to be) usable standalone (otherwise they'd be one level further out)
- using the oemof developer rules

### oemof

- using the oemof developer rules
- is mainly contributed by oemof-developers (otherwise it should be moved to linked energy modells)
- can be used as stand-alone application

### Linked or used energy modelling packages

- reasonably mature
- sustainable development
- good scientific standard
- sufficient documentation
- publications

### Used python packages

- reasonably mature
- sustainable development