
ttt is mostly written in C++ employing [Insight Toolkit](http://www.itk.org/) to perform image processing, [VTK](http://www.vtk.org/) for visualization, [Qt](https://www.qt.io/) at the graphical interface, [boost](http://www.boost.org/) to model [graphs](http://www.boost.org/libs/graph/doc/) and [COIN-OR](http://www.coin-or.org/) to solve [integer programming](http://www.coin-or.org/projects/Clp.xml) optimization problems. You need to have this software properly configured in your system to use the complete functionality of our system.
#Install Prerequisites
Linux/Ubuntu
*  First, install boost, Qt5 and COIN-OR CLP from the software repository

   `apt-get install  libboost-graph-dev qtbase5-dev coinor-libclp-dev`

* Build [VTK](http://www.vtk.org/Wiki/VTK/Configure_and_Build) with Qt5 support.

* Build ITK. You can follow the [instructions](/http://itk.org/ITKSoftwareGuide/html/Book1/ITKSoftwareGuide-Book1ch2.html#x27-170002) provided at the [ITK software guide](http://itk.org/ITKSoftwareGuide/html/Book1/ITKSoftwareGuide-Book1.html). Do not forget to enable ItkVtkGlue module. You will have to provide the path to the VTK directory in your system.

#Compile ttt

Clone our github repository

`git clone http://www.github.com/hatinilab/ttt`

ttt employs CMake build system to generate the different software products of the framework. To configure the sources, create a build directory and execute

` cmake <path-to-ttt-directory>`

Introduce ITK, QT and boost paths if cmake does not find them.

Once you have configured the system, you can build it invoking

` make`

You can execute the different tests described on this guide employing

` make test <TestName>`

# What now?

You can learn the basics about the ttt framework