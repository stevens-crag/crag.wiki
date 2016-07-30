Below you can find a description of how to reproduce results described in [D. Panteleev, A. Ushakov - Conjugacy search problems and the Andrews-Curtis conjecture](http://example.com). The actual programs used can be downloaded from https://github.com/dpantele/crag/tree/FoldedGraph/master and related branches (see below). There is a newer and better version at https://github.com/dpantele/acc, but currently it completely lacks documentatino and not all routines were reimplemented there. 

# General information

Different branches of `https://github.com/dpantele/crag/tree/FoldedGraph/BRANCH` kind contain various versions of our programs. They share common build requirements and also general build instructions. 

## Build requirements
1. Linux OS. While in general routines are not os-specific, we have never tried to run the software on any kind of system but Ubuntu 14.04+. 
2. Clang++/G++ with c++11 support. We recommend using gcc5+ or clang 3.6+
3. [CMake 3.1.0+](http://www.cmake.org)
4. (optional) Git source control system 

## How to build

This version of programs was implemented as a subpackage of the CRAG system, but actually does not depend on any other subpackages because all basic routines were replaced with an efficient implementation for the 2-letters case. Below are the instructions on only how to build programs in FoldedGraph2 and FoldedGraphAccHarvest modules:

* Obtain a copy of a source code, e.g. 
```
mkdir crag-acc && cd crag-acc
git clone https://github.com/dpantele/crag.git src
cd src
git checkout FoldedGraph/master
cd ..
```
* Run CMake (read cmake documentation for details)
```
cmake -Hsrc/ -B_build -DCMAKE_BUILD_TYPE=Release
```
* Build the `FoldedGraphAccHarvest` module
```
cd _build/FoldedGraphAccHarvest/
make
```
* `bin/` subdirectory will contain some programs, `test/` will contain tests. See below for description of specific programs. 

# Reproducing main results

The primary executable is `bin/main`. [master branch](https://github.com/dpantele/crag/tree/FoldedGraph/master) contiains the version of andrews-curtis enumeration which performs automorphic reduction, while [the no_automorph_normalize branch](https://github.com/dpantele/crag/tree/FoldedGraph/no_automorph_normalize) does not. Otherwise they mostly share the features set. 
