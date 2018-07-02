> [Wiki](Home) ▸ **Resources**

This page briefly outlines the main repository resources and files. You can use it to understand how the library is arranged and what each file does. For detailed documentation of library classes and methods, visit [[API Reference]].

### Table of Contents
* [build](#-build)
* [examples](#-examples)
* [source](#-source)
  * [classes](#-classes)
  * [math](#-math)

### [📁](https://github.com/shiplab/vesseljs/tree/master/examples/data/ship_specifications "Open directory") Ship Specifications

Includes ship specifications:
* PX121
* Cruise
* barge

### [📁](https://github.com/shiplab/vesseljs/tree/master/examples/js "Open directory") Three.js Interfaces

* [📄](https://github.com/shiplab/vesseljs/blob/master/examples/js/Ship3D.js "Open file") **Ship3D.js**: interface for constructing THREE.js Object3D from Vessel.js `Ship` object.

### [📁](https://github.com/shiplab/vesseljs/tree/master/examples/data/propeller_specifications "Open directory") Propeller Specifications

Specifications of propellers systems for usage with fuel consumption simulations. [Read more](https://github.com/shiplab/vesseljs/blob/master/examples/data/propeller_specifications/README.md).

### [📁](https://github.com/shiplab/vesseljs/tree/master/examples/data/power_plant_specifications"Open directory") Propeller Specifications

Specifications of power plants for usage with fuel consumption simulations. [Read more](https://github.com/shiplab/vesseljs/blob/master/examples/data/power_plant_specifications/README.md).

### [📁](https://github.com/shiplab/vesseljs/tree/master/build "Open directory") build

Contains a build version of the library for easy inclusion in external projects.

* [📄](https://github.com/shiplab/vesseljs/blob/master/build/Vessel.js "Open file") **Vessel.js**: compact version of the library including all classes, objects and functions.

* [📄](https://github.com/shiplab/vesseljs/blob/master/build/makeBuild.py "Open file") **makeBuild.py**: Python script for building the library source code into the Vessel.js file.

### [📁](https://github.com/shiplab/vesseljs/tree/master/examples "Open directory") examples

Examples of applications built with the library.

### [📁](https://github.com/shiplab/vesseljs/tree/master/source "Open directory") source

Library source code used to create the build file. Contains sub-folders:
* [classes](#-classes-)
* [math](#-math-)

### [📁](https://github.com/shiplab/vesseljs/tree/master/source/classes "Open directory") classes

Classes for different ship aspects handled by the library.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js "Open file") **BaseObject.js**: image of every class object defined in the library. Depends on ```JSONSpecObject.js```.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js.js "Open file") **DerivedObject.js**: classes for each kind of ship component object, derived from ```baseObject```. Defines properties for component states such as mass, CoG and tank filling.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js "Open file") **Hull.js**: this class represents the ship hull, with properties for calulating weight and water line shape. It also includes properties for GM calculation and for truncating hull visualization according to draft. When having a class for this, the specification can possibly be in one of several formats, and the handling will be contained in this class.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/classes/JSONSpecObject.js "Open file") **JSONSpecObject.js**: base class for objects that are constructed from a literal object, (or optionally from a JSON string). Constructors can take more parameters than the specification, but the specification must be the first parameter. ```setFromSpecification``` will typically be overridden by derived classes. Overriding implementations will typically do some sanity checking. ```getSpecification``` will also typically be overridden. The default implementation is now at preliminary stage.

### [📁](https://github.com/shiplab/vesseljs/tree/master/source/math "Open directory") math

Common functions for library calculations.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/math/Vectors.js "Open file") **Vectors.js**: some small helpers for operations on 3D vectors. A vector is defined as an object with properties `x`, `y` and `z`.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/math/areaCalculations.js "Open file") **areaCalculations.js**: calculation of sectional areas and moments of inertia.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/math/combineWeights.js "Open file") **combineWeights.js**: returns mass and CG for a combination of weight arrays.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/math/interpolation.js "Open file") **interpolation.js**: linear and bilinear interpolation helpers. Also includes **bisectionSearch**, a function that takes a sorted array as input, and finds the last index that holds a numerical value less than, or equal to, a given value. Returns an object with the index and an interpolation parameter `mu` that gives the position of value between `index` and `index+1`.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/math/parametricWeightParsons.js "Open file") **parametricWeightParsons.js**: this function estimates the structural weight of the hull. This includes the weight of the basic hull to its depth amidships. It is based on Watson and Gilfillan modeling approach using a specific modification of the Lloyd's Equipment Numeral E as the independent variable.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/math/volumeCalculations.js "Open file") **volumeCalculations.js**: volume calculation for vessel displacement based on numerical integration of sectional areas.
