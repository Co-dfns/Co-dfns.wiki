# Code Generation for Non-scalar Primitive Functions

Non-scalar primitive functions that are not fused or otherwise modified follow 
these basic stages of execution:

1. Determination of the left, right, and result arguments
2. Input validation
3. Output size computation and allocation
4. Computation of result
5. Storage of result into result array

The progressive improvement of the compiler will reduce the amount of code 
required to be inserted in the input validation phase until hopefully this 
phase remains only upon the entry to top-level functions from outside of the 
Co-dfns module. Input validation needs only the shape and the element type of 
the input arrays to do its work, as it will do no work with the elements. 

The output size way require complete information from all input arrays. This 
computation is also possible to abstract in some or all cases out of the core 
of the code, particularly if, as in the case of the `reshape` (`⍴`) function, 
a constant argument suffices to determine the shape of the output entirely, 
without looking at the elements of the non-literal element.

The fifth phase is required only to account for times with the input and output 
arrays may overlap in ways that prevent reuse, meaning that a new array must 
be allocated to take the place of the old result pocket and requiring it to 
be swapped at the end of the computation, after we have obtained all we need 
from the input arrays. 

The first phase is trivial given the calculations of the compiler 
predetermining these environments.

Only the fourth phase is really essential, and it may potentially require all 
information.

## Array input types

In the compiler, constant folding over primitives is absolute, as is constant 
propagation. This means that code for a primitive may need to be generated 
with one of three types of argument pairs:

1. Variable × Variable
2. Variable × Literal
3. Literal × Variable

The monadic case can have only #1, as otherwise it would have been folded.

## Common and Main Phases

There are some phases which can be treated the same regardless of the specific 
primitive being used. In particular, if we assume that the underlying C 
compiler has useless and dead code elimination to some degree, then we can 
assume that certain things will be eliminated by the underlying compiler, and 
we need not optimize them. If this is the case, then we can handle the 
following phases the same regardless of the primitive we are using:

1. Phase #1: This is trivial.
2. Phase #3: The main allocation of this phase is the same every time, as 
   well as a check to see if the output array overlaps one of the input 
   arrays, since mixed function rarely have the ability to reuse the input 
   arrays, and it is simpler to just allocate afresh each time.
3. Phase #5: This final phase, if we follow a specific protocol during 
   allocation, is the same for all of the primitives.

This leaves only the second and fourth phases, with part of the third, to 
handle directly. 

## Required fields and data

The process of extracting and using the data in the DWA system comes down to 
needing only the following fields:

1. Rank
2. Shape
3. Data pointer
4. Data type

We already know the type from the type inferencer. These fields should be 
available to the main phases of computation, and the main phases of computation 
need not be written explicitly with DWA structures in mind. This simplifies 
their definition significantly, and opens the door to future optimizations 
where we can avoid using the collector internally in the compiler. 

These fields should be bound according to the following naming convention 
given in the following table.

Name | Argument | Field
---- | -------- | -----
`lr` | Left     | Rank
`ls` | Left     | Shape
`lv` | Left     | Data
`rr` | Right    | Rank
`rs` | Right    | Shape
`rv` | Right    | Data
`zr` | Result   | Rank
`zs` | Result   | Shape
`zv` | Result   | Data

The left and right arguments should be considered read only and not mutable. 
Only the result should be modified in any way.

There is also sometimes the need to know the total size of an array. This is 
more rarely useful and requires computation to use. Thus, instead of populating 
these values (the array element counts `zc`, `rc`, and `lc`) in the general 
commond case, it is more useful to just declare them with an appropriate seed 
value of 1 and then allow primitives that wish to do so, fill those values 
with meaningful information.

