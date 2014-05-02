# DRAFT !

MSML use sorts logic as the backbone of type safety. Sorts are mapped to Python classes and types.
The base package of msml comes with a predefined sorts for the defined operators. If you have any wishes feel free to open an [issue](https://github.com/CognitionGuidedSurgery/msml/issues). 

We use two sorts trees! One tree is the **logical type** the other one is for **physical type**. The **logical** hierarchy describes the data type (mesh, index set, image etc.). The **physical** expresses how the data is represented in memory or on hdd.

Questions:

1. Both **logical** and **physical** should be represented as a Python class hierarchy

2. How is this hierarchy defined / constructed ? Directly in Python or from XML/RDF?

> weigl: First in Python, RDF/XML maybe later 


## The predefined hierarchy

### logical type hierarchy 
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
* Image
    * Image2D
    * Image3D
* PhysicalQuantities
  * Scalar
    * VonMises Stress
  * Vector
    * Displacement
    * Force
    * Velocity
  * Tensor
    * Stress

### physical type hierarchy
* InMemory
  * float
  * int
  * uint
  * str
  * ListUI
  * ListI
  * ListF
* AsFilename (``str``)
  * JPG
  * PNG 
  * ContainerFile     
    * VTK
        * .vtk
        * .vtu
        * .vti
    * STL
    * DICOM
    * HDF5


## Converters and Checks

A conversion between two representations can be done automatically if there is a knwon transfer function. 
The `msml.sorts` module provides the nessecary interface: 

```python
msml.sorts.register_transfer( given = Sort(Mesh.Surface:triangular, AsFilename.VTK.vtk), 
                                 to = (Mesh.Surface:triangular, AsFilename.STL),
                                 fn = lambda x: int(x),
                                 precedence = 100)

```
The automatic conversion can only take place between Sorts that have the same data types, but different representations. Only operators can change one data type to another. This mapping is usually not unique. With these definition we are able to build an network of conversions from one type to another. Another point is the check of user input in the XML file, especially if a format given. 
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
