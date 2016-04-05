Please add everything you think is important. We will priories and remove topics at the begin of the meeting. 

#### Organisation
* Release cycle of oemof and its sub-repositories (see [@gnn at oemof.db](../../../oemof.db/issues/8))
* Do we need periodical web conferences again or how are we organising ourselves?
* Discuss the [[How-to-release]]-wiki and define some rules (so far there are only suggestions)
* Write/push access to oemof and its sub-repositories repositories
* Merging rules and PRs (see [comment of @gnn](../issues/90#issuecomment-190855187))
* Adding AppVeyor ([example](https://ci.appveyor.com/project/wholmgren/pvlib-python-fv2to/build/1.0.69)) and Travis CI ([example](https://travis-ci.org/pvlib/pvlib-python/builds/108237964)) to check PRs
* How do we decide about new features? Who decides? (That's for sure an interesting question for oep-project i guess...)
* How do we validate models/apps? How can we make sure that the framework code produces correct models it its used in a correct manner (checking interactions etc.)? 
* Do we want a clear development-roadmap and responsible core-devs at different institutions e. g. RLI, ZNES, OVGU?

#### Structure
* Unique class names
* Solph result_object: Dataframe only, indexed by base class objects?
* Re-examinated the use of the EnergySystem and Simulation class. How do we use it? Do they work as expected? (see #70)
* Roadmap to create tests
* Inherit a "Bus" produces a lot of additional but duplicate code (HeatBus)
* Class definitions that consider load flow calculations
* How do we distinguish "real"/generic framework code and usefull but very specific code snippets that are 
worth sharing (e.g. bdew-heatprofile implementation in demandlib)?

#### Inputlib?
* Find a generic way to generate objects from different data sources
* A look at ER-diagrams of different apps might help
* Would pandas be suitable?

#### Outputlib
* What is missing and what is obsolete?
* What would be a suitable structure for different result types e. g. time series, economical params, technical params? See: https://github.com/oemof/oemof/issues/85
* How can the solph-result-dict and dataframe go along with each other? Parallel structures oder a combined object?

#### Code conventions
* Using single or double quotes ([see this answer and its comments in stackoverflow](http://stackoverflow.com/questions/56011/single-quotes-vs-double-quotes-in-python)).

#### Documentation / Docstrings
* Define a header template and replace all existing headers (e.g. authors, dates, ...)
* Documentation of the sub-repositories
* Documentation at [pythonhosted.org](http://pythonhosted.org/oemof/)? There wasn't one for v0.0.3 but there is one for v0.0.4.

#### Marketing
* Lately, other open source models e. g. OSeMOSYS and PsyPSA are advertising a lot via different channels e. g. the openmod mailing list
* Should we also advertise more if we have new announcements, releases, etc.?