# DRAFT !

MSML use sorts logic as the backbone of type safety. Sorts are mapped to Python classes and types.
The base package of msml comes with a predefined sorts for the defined operators. If you have any wishes feel free to open an [issue](https://github.com/CognitionGuidedSurgery/msml/issues). 

We use two sorts trees! One tree is the **type** the other one is for **representation**. The **type** hierarchy describes the data type (mesh, index set, image etc.). The **representation** expresses how the data is represented in memory or on hdd.

Questions:
1. Both **type** and **representation** should be represented as a Python class hierarchy
2. How is this hierarchy defined / constructed ? Directly in Python or from XML/RDF?
 


## The predefined hierarchy

### data type hierarchy 
* IndexSet
  * NodeSet
  * FaceSet
  * ElementSet
  * MultiPurposeIndexSet
* Mesh
  * Volume
    * Tetrahdral
    * Hexahedral
    * QuadraticTetrahedral
  * Surface
    * Triangular

### type hierarchy 

* *top*  `object`
  * **int** `int`
  * **float** `float`
  * **str** `str`
    * **filename** `str`
      * **meshfile**
        * **triangular**
        * **quadratic** 
        * **linear**
      * **verticesfile**
  * **indexgroup** `msml.model.sortdef.IndexGroup`
  * **unicode** `unicode`
  * **vertice** `msml.model.sortdef.Vertice`
  * **vertices** `msml.model.sortdef.Vertices`
  * **mesh** `msml.model.sortdef.Mesh`
    * **triangular**
    * **quadratic** 
    * **linear**

### format hierarchy 

* **_empty_** `None` 
  * **vti**
  * **vtk** 
  * **vtu**
  * **image**
    * **png**
    * **jpg**
    * **gif**

## Converters and Checks

A conversion between two types can be done automatically if there is a transfer function known. 
The `msml.sorts` module provides the nessecary interface: 

```python
msml.sorts.register_transfer( given = str, 
                                 to = int,
                                 fn = lambda x: int(x),
                                 precedence = 100)

msml.sorts.register_transfer( given = Sort(filename, vtk), 
                                 to = Sort(filename, vti),
                                 fn = mega_magic(),
                                 precedence = 999)

```
with these definition we are able to build an network of conversions from one type to another. 
For example the conversion from  `str` to  any other type is important for parameters. These are given as a string in XML. Another point is the check of user input in the XML file, especially if a format given. 
The function `register_check` handle this:

```python
msml.sorts.register_check(sort = Sort(filename, vtk), 
    lambda xml_user_input: xml_user_input.endswith(".vtk"))
``` 

## Define a sort by your own

Current List
```meshfile.vtk
triangularMeshfile.vtk
linearTetMeshfile.vtk
bool
filename
linearTetMesh+displacementOutputRequestfile.vtk+file.vtu
imagefile.vtk
file.vtu
bool
imagefile.vtk
imagefile.vti
file.vtk
bool
bool
triangularMeshfile.vtk
segmentationImagefile.vti
filename
int
linearTetMesh, quadraticTetMeshfile.vtk
indexgroupvector.int
vector.float
string
linearTetMesh, quadraticTetMeshfile.vtk
triangularMeshfile.vtk
triangularMeshfile.vtk
linearTetMeshfile.vtk
indexGroupvector.int
int
linearTetMesh+triangularMeshfile.vtk
linearTetMesh+triangularMeshfile.vtk
bool
triangularMeshfile.stl
triangularMeshfile.vtk
filename
linearTetMesh+quadraticTetMeshfile.vtk
linearTetMesh+quadraticTetMeshstring
string
string
segmentationImagefile.vti
linearTetMeshfile.vtk
filename
float
float
float
float
float
bool
bool
bool
bool
triangularMeshfile.vtk
linearTetMeshfile.vtk
filename
bool
float
float
float
float
float
bool
bool
bool
bool
*
*
*
*
*
*
*
*
*
*
*
*
*
*
*
*
*
*
*
*
```
