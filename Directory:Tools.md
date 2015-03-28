## An overview of the tools/ directory

The tools directory contains all of the basic tools used throughout empirical.  No dependencies should exist outside of this directory, and all of the included tools should be compatible with (and in many cases optimized for) Emscripten.

The fundamental tool files (used throughout all of the others) include:
* assert.h
* const.h
* errors.h
* Ptr.h

More specific-purpose tools include:
* BitMatrix.h
* BitSet.h
* BitVector.h
* callbacks.h
* command_line.h
* fixed.h
* FunctionSet.h
* Graph.h
* ProbSchedule.h
* Random.h
* SolveState.h
* Trait.h

The following files have sets of functions to facilitate the use of different types of objects:
* functions.h
* bitset_utils.h
* graph_utils.h
* random_utils.h
* string_utils.h
