# TODOs

* [ ] sfb125 webservice concept
* [ ] MSML as a Webservice
  * [ ] Server Setup
  * [ ] Webservice concept (input/output/user)
* [ ] User Repositories/Package concept 
  * [x] Better command line support
  * [x] prototype central registry
    * [ ] rework for xml
  * [x] cmd tool for management of cli
    * [ ] rework for xml
  * [x] chaining repositories (**import**)
  * [ ] requires, provide for packages?
* [ ] Hiflow-Exporter, rework
  * [ ] rotation 
    * [x] calculation of the rotation matrix
    * [x] writing rotation operator 
    * [ ] test rotation operation 
    * [ ] complete in exporter
  * [ ] subprocess 
    * catch output from elasticity into logfile
* [x] cli to msml
  * A user package exists, examples needed. 
  * Patch for MSML (binary search path) exists  
  * [-] new operator class for cli
* [x] msml to cli
  * **Decisions**: 
    * every operator will be exported
    * [x] a tool exports complete MSML Workflows 
      * [x] generating of CLI XML for Workflows
      * `->` Output file detection 
      * [x] generating of a wrapper script (argparse + xml generation)
* [ ] msml-wizard
  * [ ] waiting concept from nico
* [ ] circle ci fix python-vtk #204


# Missing semantics

* What is about multiple constraints with the same forStep value? (support/or not)

# Missing

* **DONE** exporter features 
  * a linter extract needed features from msml file.
  * an exporter declares the supported features
  * Features: multiple object, 
* **DONE** fixate the report numbers and message (global register)
* translating between points and indices

# MSML 2.0

* Exporter should be degraded to normal operators
  * Exporter can be triggered more than one
  * Exporter can be chained
  * Multiple exporter possible
* Reconsider a pure python interface
