# TODOs

* [ ] sfb125 webservice concept
* [ ] Hiflow-Exporter, rework
  * [ ] rotation 
  * [ ] subprocess 
* [ ] cli to msml
  * A user package exists, examples needed. 
  * Patch for MSML (binary search path) exists  
* [ ] msml to cli
  * 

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
