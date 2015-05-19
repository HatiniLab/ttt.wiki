In order to use ttt you first have to clone the sources from our repository:

-

ttt is mostly written in C++ employing Insight Toolkit to perform image processing, VTK for visualization, Qt at the graphical interface, boost to model graphs and COIN-OR to solve integer programming optimization problems. You need to have this software in your computer properly setup to use ttt. 

ttt employs the CMake build system to generate the different software products of the framework. To configure the sources, do

cmake <path-to ttt source directory>

to configure the sources.

Then run make to compile the sources.

Use make test to run the different samples


