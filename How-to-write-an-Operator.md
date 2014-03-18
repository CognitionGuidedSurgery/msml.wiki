An operator in MSML is a function that perform a bunch of operation. 
This is similiar to a python function definition. 

An Operator consists of:

* runtime information
  * python operator (module, function)
  * shell operator (command template)
  * shared object operator (file, symbol name)
* list input slots (name, type, format)
* list of output slots (name, type, format)
* list of paramters (name, type)
* arbitary meta data in annotations element

## Example 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<msml:operator xmlns:msml="http://sfb125.de/msml"
               xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
               xsi:schemaLocation="http://sfb125.de/msml" 
               name="colormesh">
    <runtime>
        <python module="msml.ext.misc"
                function="colorMeshOperator"/>
    </runtime>

    <input>
        <arg name="mesh"
             type="linearTetMesh, quadraticTetMesh"
             format="file.vtk"/>

        <arg name="coloredMesh"
             type="triangularMesh"
             format="file.vtk"/>
    </input>

    <output>
        <arg name="coloredMesh"
             type="triangularMesh"
             format="file.vtk"/>
    </output>

</msml:operator>
```

### XML-Elements

#### operator

Attribute | Value | Annotation
----------|-------|--------------
name | Identifier | Name of the operator, this will be the tag name in the msml workflow.

Allowed subtypes: `<runtime>`, `<input>`, `<output>`, `<parameters>` 

#### operator > runtime

Attribute: none

Allowed Elements: `<python>`, `<sh>`, `<so>` 

#### operator > runtime > python

> Defines information for a python operator (a function in python)

Attribute | Value | Annotation
----------|-------|--------------
`module`    | string     | module name (should be a valid python identifier)
`function`  | string     | function name (should be a valid python identifier)

Allowed elements: none

#### operator > runtime > sh

> Defines runtime information for a shell operator (shell scripts or executables, ...)

Attribute | Value | Annotation
----------|-------|--------------
`template` | string     | The command line to be executed. Use ${input_name} as placeholders for the values of the input slots

Allowed elements: none

#### operator > runtime > so

> defines an operator based on a symbol in a shared object

Attribute | Value | Annotation
----------|-------|--------------
`file`   | string     | file name to shared object or dll file
`symbol` | string     | symbol name within the given file

Allowed elements: none

#### operator > input, operator > output, operator > parameters

> A list of `<arg>`. Defines the input, output or parameters slots.

### arg

> Describes a slot

Attribute | Value | Annotation
----------|-------|--------------
`name`     | Identifier | the slot name 
`type`     | string     | slot type 
`format`   | string     | slot format
`optional` | bool (0/1) | argument is optional (=> no error when not set by user)
`default`  | string     | default value (only suitable for parameters)

Allowed elements: `<meta>` 

#### arg > meta

> Meta data for a slot (e.g. documentation)
> The `value` attribute can be omitted when the content is written as a text node.

Attribute  | Value | Annotation
-----------|-------|--------------
`key`      | Identifier | entry key
`value`    | string     |

```xml
<arg name="dvf" type="file.vtk">
   <meta key="doc" value="displacement field"/>
</arg>

<arg name="dvf" type="file.vtk">
   <meta key="doc">displacement field</meta>
</arg>
```

Allowed elements: None

#### operator > annotation

> A bunch of meta data

Attributes: none

Allowed elements: `<entry>`

```xml
<annotation>
  <entry key="doc">This is the user documentation.
  ...
  ...
  </entry>
</annoation>
```

#### operator > annoation > entry

> Meta data for the whole operator (e.g. documenation)
> The `value` attribute can be omitted when the content is written as a text node.

Attribute | Value | Annotation
----------|-------|--------------
`key`      | Identifier | entry key
`value`    | string     |
