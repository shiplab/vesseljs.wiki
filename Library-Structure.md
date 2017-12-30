> [Wiki](Home) ▸ **Library Structure**

This page gives a brief outline of the main repository files and its functions.

### Table of Contents
* [build](#-build-)
* [examples](#-examples-)
* [source](#-source-)
  * [CoreClasses](#-coreclasses-)
  * [ImportExport](#-importexport-)
  * [functions](#-functions-)

### [📁](https://github.com/shiplab/vesseljs/tree/master/build "Open directory") build [..](#table-of-contents "Go to parent directory header")

Contains a compact version of the library for easier inclusion in external projects.

* [📄](https://github.com/shiplab/vesseljs/blob/master/build/Vessel.js "Open file") **Vessel.js**: compact version of the library including all classes, objects and functions. You can import it like this in HTML:

```html
<script src="Vessel.js"></script>
```

Then, in JavaScript, use classes and functions with a `Vessel` prefix, like this:

```js
let ship = new Vessel.Ship(someSpecification);
```

* [📄](https://github.com/shiplab/vesseljs/blob/master/build/makeBuild.py "Open file") **makeBuild.py**: Python script for building the library source code into the Vessel.js file.

### [📁](https://github.com/shiplab/vesseljs/tree/master/examples "Open directory") examples [..](#table-of-contents "Go to parent directory header")

Folder with some examples of library applications. It includes sample ship specifications in the [ship_specifications folder](https://github.com/shiplab/vesseljs/tree/master/examples/data/ship_specifications), which can be consulted for reference.

### [📁](https://github.com/shiplab/vesseljs/tree/master/source "Open directory") source [..](#table-of-contents "Go to parent directory header")

Contains the sub-folders:
* [CoreClasses](#-coreclasses-)
* [ImportExport](#-importexport-)
* [functions](#-functions-)

### [📁](https://github.com/shiplab/vesseljs/tree/master/source/CoreClasses "Open directory") CoreClasses [..](#-source- "Go to parent directory header")

Classes for different ship aspects handled by the library.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js "Open file") **BaseObject.js**: image of every class object defined in the library. Depends on ```JSONSpecObject.js```.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/DerivedObject.js.js "Open file") **DerivedObject.js**: classes for each kind of ship component object, derived from ```baseObject```. Defines properties for component states such as mass, CoG and tank filling.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Hull.js "Open file") **Hull.js**: this class represents the ship hull, with properties for calulating weight and water line shape. It also includes properties for GM calculation and for truncating hull visualization according to draft. When having a class for this, the specification can possibly be in one of several formats, and the handling will be contained in this class.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/JSONSpecObject.js "Open file") **JSONSpecObject.js**: base class for objects that are constructed from a literal object, (or optionally from a JSON string). Constructors can take more parameters than the specification, but the specification must be the first parameter. ```setFromSpecification``` will typically be overridden by derived classes. Overriding implementations will typically do some sanity checking. ```getSpecification``` will also typically be overridden. The default implementation is now at preliminary stage.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Structure.js "Open file") **Structure.js**: defines structure characteristics such as decks and bulkheads.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Ship.js "Open file") **Ship.js**: this is the ship defined by the other classes. The `Ship` class will collect the analysis performed by the library as they are implemented.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/ShipState.js "Open file") **ShipState.js**: stores ship states for simulation calculations. `ShipState` now mainly accounts for load state, or the states of objects in the ship.

The object state assignments also have a `baseByGroup`. A group of `baseObjects` could for instance be a category including all tanks that carry a given compound, regardless of their size and shape. The same goes for `derivedByGroup`. With this, there would be five types of assignments:
1. `common`: All objects.
2. `baseByGroup`: Applies to every object that has its base object's property "group" set to the given name.
3. `baseByID`: Applies to all objects that have base object consistent with the given ID.
4. `derivedByGroup`: Applies to every object that has its property "group" set to the given name.
5. `derivedByID`: Applies only to the object with given ID.

Where assignments of subsequent types override assignments of previous types. The caching and version control of ship states is incomplete at this stage.

### [📁](https://github.com/shiplab/vesseljs/tree/master/source/ImportExport "Open directory") ImportExport [..](#-source- "Go to parent directory header")

Functions for file exchange.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/browseShip.js "Open file") **browseShip.js**: handy function for letting the user load a ship design from a local file. Typical usage:

```html
<a onclick="browseShip(useShip)">Click here</a>
```

Where `useShip` points to a function that takes the loaded ship design as a parameter and does something with it. According to the ECMAScript standard, it is required that the file browsing is initiated by the user. Google Chrome seems to handle indirect initiation very well, such as having this function in a click handler.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/downloadShip.js "Open file") **downloadShip.js**: very simple download of the specification of a given ship design. Depends on a working `getSpecification` method.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/loadShip.js "Open file") **loadShip.js**: handy function for loading a ship design from file. Typical usage:

```js
var myShip;
var filePath = "ships/myShip.json";
loadShip(filePath, function(ship) {
	myShip = ship;
	doSomething();
});
```

### [📁](https://github.com/shiplab/vesseljs/tree/master/source/functions "Open directory") functions [..](#-source- "Go to parent directory header")

Common functions for library calculations.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/functions/areaCalculations.js "Open file") **areaCalculations.js**: calculation of sectional areas and moments of inertia.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/functions/combineWeights.js "Open file") **combineWeights.js**: returns mass and CG for a combination of weight arrays.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/functions/interpolation.js "Open file") **interpolation.js**: linear and bilinear interpolation helpers. Also includes **bisectionSearch**, a function that takes a sorted array as input, and finds the last index that holds a numerical value less than, or equal to, a given value. Returns an object with the index and an interpolation parameter `mu` that gives the position of value between `index` and `index+1`.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/functions/parametricWeightParsons.js "Open file") **parametricWeightParsons.js**: this function estimates the structural weight of the hull. This includes the weight of the basic hull to its depth amidships. It is based on Watson and Gilfillan modeling approach using a specific modification of the Lloyd's Equipment Numeral E as the independent variable.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/functions/vectorOperations.js "Open file") **vectorOperations.js**: some small helpers for operations on 3D vectors. A vector is defined as an object with properties `x`, `y` and `z`.

* [📄](https://github.com/shiplab/vesseljs/blob/master/source/functions/volumeCalculations.js "Open file") **volumeCalculations.js**: volume calculation for vessel displacement based on numerical integration of sectional areas.
