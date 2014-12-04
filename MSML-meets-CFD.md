# Integration of HiFlow3-CFD in MSML

New boundary conditions: Pressure, velocity (time depended for instationary problems)

Output: pVTU - already integrated into HiFlow exporter, HDF5 format

Generic framework for PDE numerics -> XML input format can be written with HiFlow exporter

# Integration of VMTK



## Work packages

* Answer question: Which modules are interactive? Can the interaction be deactivated? 
* Understanding the Pyping system, how can descriptions of operators be accessed? Call -help on scripts? Reflection? Parsing Python?
* Convert one example into MSML XML alphabet description
* Write VMTKOperator (inherits from PythonOperator) that calls the VMTK scripts
* Write conversion script that writes out MSML alphabet XMLs for all VMTK scripts

