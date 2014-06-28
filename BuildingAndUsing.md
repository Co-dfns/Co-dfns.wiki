# Building and Using Co-dfns

## Build Requirements

1. Dyalog APL 14.0 or better
2. LLVM/Clang 3.3+

## Building Co-dfns

Simply enter `make` at the project root and you should get a `Codfns.dyalog` 
namespace and `libcodfns.so` shared object to use.

## Configuring the compiler

Before using the Codfns namespace, the compiler must be configured. Set the 
following namespace variables:

Variable        | Description
--------------- | ----------------------------------------------------------
`CodfnsRuntime` | The path to the `libcodfns.so` including the object name.


