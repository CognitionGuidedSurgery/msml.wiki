§ 1  Element and Operator names in CamelCase with first letter in upper
case.
        Conservatives letters in abbreviations in lower case
        Examples: MesherTetgen, ApplyDvf
§ 2  Argument names (Input, Output, Parameters) in CamelCase with first
letter in lower case.
        Examples: meshFilename, input, inputMesh, inputHtml
§ 3  Every operator and element need an documentation.
        Please use `<description>` for Elements and
        `<meta><entry key="doc"> ... </entry></meta>` for Operators.
  a)   Operators should have a meta entry "category" for defining kind
operators.
         Examples: Mesher, Slicer, Vizualization, ...
§ 4   Parameters with the output filename should be marked accordingly
(`target` attribute)*
         and the name should (not need to) start with "t"

If anything is missing, please inform.

* will be introduced in the coming scheme change:

##

Another point for targeting the problem with "output parameters":

   Karlsruhe suggests to add a new attribute `target` for `<arg>`
   under `<parameters>` for noting "output parameters".
   This attribute is only for parameter arguments.
