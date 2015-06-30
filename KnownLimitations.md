# Known Limitations

The Co-dfns compiler currently has the following known limitations. For each 
limitation there is an existing problem issue associated with the limitation 
for users to track progress on the issue over time.

## Syntactic Features

* [#184](../issues/184) Guards are not implemented
* [#218](../issues/218) Error Guards are not implemented
* [#185](../issues/185) Recursion is not supported
* [#219](../issues/219) User-defined operators are not supported
* [#183](../issues/183) Selective Assignment is not supported
* [#154](../issues/154) Character type is not supported
* [#182](../issues/182) Indexed Assignment is not supported
* [#220](../issues/220) We do not support modified assignment
* [#222](../issues/222) Namespaces must be closed (no free variables)
* [#223](../issues/223) Nested namespaces are not supported

## Runtime Features

* [#154](../issues/154) Character type is not supported
* [#176](../issues/176) Scalar Function Support is incomplete
* [#177](../issues/177) Mixed function support is incomplete
* [#178](../issues/178) We do not support the axis operator
* [#179](../issues/179) Bracket/Squad indexing is limited
* [#180](../issues/180) Operator support is limited
* [#181](../issues/181) Shy and no result values are not supported
* [#228](../issues/228) Not (~) does not signal DOMAIN ERROR on non-Boolean arguments

## Usability

* [#212](../issues/212) Left arguments are not handled robustly
* [#211](../issues/211) Fixing a namespace fixes it at the top-level
* [#130](../issues/130) Constant functions (or functions that are folded 
  into constants) error out
* [#221](../issues/221) Errors do not provide debugging information
* [#224](../issues/224) The Windows experience could be improved

