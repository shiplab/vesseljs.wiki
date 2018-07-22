> [Wiki](Home) ▸ **Resources**

This page briefly outlines the main repository resources and files. You can use it to understand how the library is arranged and what each file does. For detailed documentation of library classes and methods, visit [[API Reference]].

### Table of Contents
* [Ship Specifications](#-ship-specifications)
* [Auxiliary Scripts](#-auxiliary-scripts)
* [Propulsion System Specifications](#propulsion-system-specifications)
* [build](#-build)
* [classes](#-classes)
* [math](#-math)

### [📁](https://github.com/shiplab/vesseljs/tree/master/examples/data/ship_specifications "Open directory") Ship Specifications

Main ship specifications:
* [PX121.json](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json): PSV partly based on Ulstein PX121.

<img src="files/psv.png" width="450">

* [Cruise.json](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/Cruise.json): cruise ship.

<img src="files/cruise.png" width="450">

* [barge.json](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/barge.json): simple square barge with cargo and ballast tanks.

<img src="files/barge.png" width="450">
<img src="files/barge1.png" width="650">
<img src="files/barge2.png" width="650">

### [📁](https://github.com/shiplab/vesseljs/tree/master/examples/js "Open directory") Auxiliary Scripts

* [Ship3D.js](https://github.com/shiplab/vesseljs/blob/master/examples/js/Ship3D.js "Open file"): interface for constructing THREE.js Object3D from Vessel.js `Ship` object.
* [scaleShipSpec.js](https://github.com/shiplab/vesseljs/blob/master/examples/js/scaleShipSpec.js "Open file"): function for scaling a `Ship` specification. The ship is scaled geometrically with linear scaling factors. Thicknesses of structural elements (decks and bulkheads) and lightweights of derived objects remain constant. The figure below shows the original PX121 specification compared to two others scaled in 10% each.

<img src="files/scalespec.png" width="350">

### Propulsion System Specifications

* [📁](https://github.com/shiplab/vesseljs/tree/master/examples/data/propeller_specifications "Open directory") Propeller specifications for usage with fuel consumption simulations. [Read more](https://github.com/shiplab/vesseljs/blob/master/examples/data/propeller_specifications/README.md).

* [📁](https://github.com/shiplab/vesseljs/tree/master/examples/data/power_plant_specifications "Open directory") Power plant specifications for usage with fuel consumption simulations. [Read more](https://github.com/shiplab/vesseljs/blob/master/examples/data/power_plant_specifications/README.md).

### [📁](https://github.com/shiplab/vesseljs/tree/master/build "Open directory") build

Contains a build version of the library for easy inclusion in external projects.

* [Vessel.js](https://github.com/shiplab/vesseljs/blob/master/build/Vessel.js "Open file"): compact version of the library including all classes, objects and functions.

* [makeBuild.py](https://github.com/shiplab/vesseljs/blob/master/build/makeBuild.py "Open file"): Python script for building the library source code into the Vessel.js file.

### [📁](https://github.com/shiplab/vesseljs/tree/master/source/classes "Open directory") classes

Classes for different ship aspects handled by the library.

* [JSONSpecObject.js](https://github.com/shiplab/vesseljs/blob/master/source/classes/JSONSpecObject.js "Open file"): base class for objects that are constructed from a literal object, (or optionally from a JSON string). Constructors can take more parameters than the specification, but the specification must be the first parameter. ```setFromSpecification``` will typically be overridden by derived classes. Overriding implementations will typically do some sanity checking. ```getSpecification``` will also typically be overridden. The default implementation is now at preliminary stage.

### [📁](https://github.com/shiplab/vesseljs/tree/master/source/math "Open directory") math

Common functions for library calculations.

* [Vectors.js](https://github.com/shiplab/vesseljs/blob/master/source/math/Vectors.js "Open file"): some small helpers for operations on 3D vectors. A vector is defined as an object with properties `x`, `y` and `z`.

* [areaCalculations.js](https://github.com/shiplab/vesseljs/blob/master/source/math/areaCalculations.js "Open file"): calculation of sectional areas and moments of inertia.

* [combineWeights.js](https://github.com/shiplab/vesseljs/blob/master/source/math/combineWeights.js "Open file"): returns mass and CG for a combination of weight arrays.

* [interpolation.js](https://github.com/shiplab/vesseljs/blob/master/source/math/interpolation.js "Open file"): linear and bilinear interpolation helpers. Also includes **bisectionSearch**, a function that takes a sorted array as input, and finds the last index that holds a numerical value less than, or equal to, a given value. Returns an object with the index and an interpolation parameter `mu` that gives the position of value between `index` and `index+1`.

* [parametricWeightParsons.js](https://github.com/shiplab/vesseljs/blob/master/source/math/parametricWeightParsons.js "Open file"): this function estimates the structural weight of the hull. This includes the weight of the basic hull to its depth amidships. It is based on Watson and Gilfillan modeling approach using a specific modification of the Lloyd's Equipment Numeral E as the independent variable.

* [volumeCalculations.js](https://github.com/shiplab/vesseljs/blob/master/source/math/volumeCalculations.js "Open file"): volume calculation for vessel displacement based on numerical integration of sectional areas.
