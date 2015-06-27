# Building and Using Co-dfns

The Co-dfns compiler comes shipped as a single namespace that is ready to use. 
by importing the `codfns` workspace you can access the `C.Fix` function and 
use it to compile a namespace script. 

    <file root> codfns.C.Fix <namespace script>

The `namespace script` should be a vector of character vectors. The `file root`
should be the prefix to be used to compile the namespace. The compiler will 
create the following files based on the root:

    <root>_<COMPILER>.log
    <root>_<COMPILER>.c
    <root>_<COMPILER>.so

Where `<COMPILER>` is derived from the `C.COMPILER` setting, which should be 
either `gcc` or `icc`. The scripts used to launch the external compilers can 
be found in the `C` namespace (inside of the `codfns` namespace) and may be 
tweaked for your particular platform and setup. Windows users may want to use 
different compiler flags and either disable or tweak the logging portions, as 
well as use different file extensions by default.

The compiler requires a working C compiler such as gcc or icc. It also requires 
Dyalog APL 14.0 or better. Clang should work as a compiler with an appropriate 
`C.clang` function based off of the `C.gcc` function. 

## Developers

To develop Co-dfns, there are two main functions in the `codfns.dws` workspace 
to use.

The `RELOAD` function slurps in the latest namespaces from the `Compiler/` 
directory and brings them into the `#.codfns` namespace. 

The `TEST` function launches the testing suite. To run an individual test file 
instead of the entire suite, you can invoke the `#.UT.run` function manually:

    #.UT.run <test_file_path>

For running the tests it is recommended to use a maximum workspace size of at
least around 4Gb, otherwise some of the tests will fail. This can be
accomplished by starting mapl like so:
 
    MAXWS=4G mapl codfns.dws

All editing should be conducted on the files in the `Compiler/` directories, 
and not in the workspace itself, in order to maintain indenting and structure. 
