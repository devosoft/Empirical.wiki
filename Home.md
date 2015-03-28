# Welcome to the Empirical wiki!

Empirical is a set of C++ tools that facilitate the development of scientific software that can be compiled with the Emscripten compiler and run in web browsers.

The entire project consists of header files that can be included into other projects.  In order to use the Emscripten-related files, you need to first download the [Emscripten SDK](http://kripken.github.io/emscripten-site/docs/getting_started/downloads.html).

Files are divided up into the following directories:

* [[tools|Directory:Tools]]/ - Basic tools that are generally useful for scientific software; no outside dependencies.
* [[emtools|Directory:EmTools]]/ - Basic tools that make use of emscripten functionality
* [[geometry|Directory:Geometry]]/ - Geometry and physics tools for implementing simple virtual worlds.
* [[hardware|Directory:Hardware]]/ - Simple virtual CPU implementations or other types of virtual hardware.
* [[kinetic|Directory:Kinetic]]/ - A C++ wrapper for KineticJS, (requires Emscripten.)
* [[UTests|Directory:Unit Tests]]/ - Unit tests for the other files

Many of these directories are under construction.

Before doing any coding in Empirical, please refer to our [[Coding Guidelines]].

