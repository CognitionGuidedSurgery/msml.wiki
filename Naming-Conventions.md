* Element and Operator names in CamelCase with first letter in upper
  case. Consecutives letters in abbreviations in lower case.
  
  *Examples:* `MesherTetgen`, `ApplyDvf`

* Argument names (Input, Output, Parameters) in CamelCase with first
letter in lower case.

        `Examples: meshFilename, input, inputMesh, inputHtml`

* Every operator and element need an documentation.

`        Please use `<description>` for Elements and`
        ``<meta><entry key="doc"> ... </entry></meta>` for Operators.`
  a)   Operators should have a meta entry "category" for defining kind
operators.

         `Examples: Mesher, Slicer, Vizualization, ...`

* Parameters with the output filename should be marked accordingly
`(`target` attribute)` and the name should (not need to) start with "t"`

   Karlsruhe suggests to add a new attribute `target` for `<arg>`
   under `<parameters>` for noting "output parameters".

* Add operator framework (e.g. CGAL) when a celar assiciation is possible