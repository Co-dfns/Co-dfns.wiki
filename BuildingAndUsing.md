# Building and Using Co-dfns

To build the Co-dfns compiler, ensure the following build requirements have 
been met:

1. Dyalog APL 14.0 or better
2. LLVM/Clang 3.3+

You can then simply enter `make` at the project root and you should
get a `Codfns.dyalog` namespace and `libcodfns.so` shared object to use.
Before using the Codfns namespace, the compiler must be configured. Set the
following namespace variables:

Variable        | Description
--------------- | ----------------------------------------------------------
`CodfnsRuntime` | The path to the `libcodfns.so` including the object name.


