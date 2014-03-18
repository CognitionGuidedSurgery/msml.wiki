Elements are very special. They describe information in the scene graph and are handled by the exporters. Normally any definition of a new element leads to a change in an exporter.

## Example 

```xml
<msml:element xmlns:msml="http://sfb125.de/msml"
              xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
              xsi:schemaLocation="http://sfb125.de/msml" name="linearElasticMaterial"
              category="material" quantity="single">

    <description>
        Choose a linear elastic model
    </description>

    <parameters>
        <arg name="poissonRatio" default="0.3">
            <meta key="doc" value="Set the poisson ratio of the model"/>
        </arg>
        <arg name="youngModulus" default="3000">
            <meta key="doc" value="Set the young modulus of the model"/>
        </arg>
    </parameters>
</msml:element>
```

#### element > description 

> Text node with documentation

### element > parameters

> A list of `<arg>` describing the parameters slot for this element. 
> `type` and `format` are allowed.

### element > parameters > arg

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
