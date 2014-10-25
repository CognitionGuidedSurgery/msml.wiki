## Current state
A lightweight version of Variadic Arguments was implemented.


* It allows using an asterik in two parameters of an operator (input file and output filename).
``` 
<generateDVF id="dvf" RefMesh="disp*.vtk" DeformedMesh="${VolumeMesher}" DVFFilename="dvf*.vtk" spacing="10"/>
```
* Works for all operators without any alphabet changes
* Works with conversion (conversions are also operators)
* Finds all files matching the pattern given in input file
* Executes the operator for each file - the output filename is generated based on input pattern and concrete file name of the input. 
```
E.g. input="disp*.vtu" and output="dvf*.vti", existing files: disp01.vtu...disp50.vtu 
 => outputfiles wil be named dfv01.vti...dvf50.vti)
```
* Operator runs are executed in parallel
* The SOFA exporter can create an output sequence usable for operator chains using 
```
<displacement id="disp" timestep="1" useAsterisk="true"/> 
<generateDVF id="dvf" RefMesh="${disp}" DeformedMesh="${VolumeMesher}" DVFFilename="dvf*.vtk" spacing="10/>
```

## What should be doable

* Apply an operator on a list of input and parameters.

* Return of lists as output
  * access to list single elements `x[5] + 1`
  * access to ranges of elements  `x[3..5] := 1..3`
  * setting of specific list elements  `x[5] := a`

* Composition from list for input and output fields:
  * `x[1..5] <+> x[7..8]`

**All above operations need to handle with static type safety.**





***


## Prolog

We have to differ between the variadic arguments (input + parameter) or output.
Support of variadic slots (list values) needs changes during the whole system. Beginning from the XML-Schema, considerations of data types, conversion operators and the support in the operators (cpp, shell, ...).

*REMARK: Stefan and I discuss a similar topic with the introduction of conversion, in special the explicit conversion.*

> **Definition: 1 *Variadic Slots** 
>  A slot *s* with  a virtually type *T* is variadic iff. it accepts list of *T*  (`list[T]`).

## Use cases

### Simple use case: Apply operator to list of files

```xml
<scene>
<variables>
        <listvar name="colored_surf_meshes" value="ColoredSurfaceMesh_*.vtk" logical="Mesh" physical="str"/>
        <listvar name="input_volume_meshes" value="VolumeMesh_*.vtk" logical="Mesh" physical="file.vtk"/>
</variables>

<workflow>
     <colorMeshOperator name="colorMesh" coloredMesh="${colored_surf_meshes}" mesh=${input_volume_meshes} />
</workflow>
              
</scene>

```

Example with precompiler:

```xml
<workflow>
     <!--% for i, x in enumerate(glob("VolumeMesh_*.vtk")) -->
     <colorMeshOperator name="colorMesh_{{i}}" 
                        coloredMesh="cm_{{i}}.vtk" mesh="{{x}}" />
     <!--% endfor --> 
</workflow>
```


### TODO: Use case with simulation output



## Alphabet changes:

An operator slot ``<arg>`` get a variadic flag:

```xml
<operator name="var_case">
   <input>
     <arg name="mesh" physcial="P" logical="T" variadic="true" />
   </input>
    ....
```

or a similar name.

##  Arguments:

We need support given a whole list for the argument `mesh`. 

```xml
<workflow>
   <var_case id="t01" mesh="${all_files.list_of_meshes}" />
</workflow>
```

but also a composition of single values need to be possible:


```xml
<workflow>
   <var_case id="t02" mesh .= "${mesh1}"  mesh .= "${mesh2}"/>
</workflow>
```

This second solution lacks the problem that no specific position can be given.

The conversion is handled below.

## Output values 

Like input we need to defined the acceptance of multiple values

```xml
...
   <ouput>
     <arg name="out"  physical="P" logical="T" variadic="true" />
   </ouput>
  </operator>
```
The operator has now to be secure that `out` is of type `list[T]`

If we want to get to the single values of the output we need to implement new constructs.

### Extract Task 

We define an operator for extracting specific values:

```xml
   <var_cases id="t03"  [...] />
   <print> <!-- using the cascading syntax -->
       <get in="${t03}" n="1" />   <!-- extract second value -->
   </print>
```

But this solution has the problem of the types. The output value from `get` need a fixed apriori known type. But we do not have parametric types operators (like generic operators).

### Extract in Syntax 

We could enhance the syntax of MSML by adding an indexing construct.

```xml
   <var_cases id="t03"  [...] />
   <print val="${t03[1]} /> <!-- direct access -->
```

It is now job of the system, to generate an extractor operator for the given value. With the specific types. 


### Type Conversion

With `${abc}[n]` no problem.
Has to extended for `list[T] -> list[S]` if. `T->S` is known.

**tbd.**

###  Issues

* No looping over variadic output. 
  * Consider the use of a pre processor (=> unrolling loops and variadic templates)
