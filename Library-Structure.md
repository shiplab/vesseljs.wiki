> [Wiki](Home) ▸ **Library Structure**

This page gives a brief outline of the main repository files and its functions. The repository root contains the folders:
* [build](#-build-)
* [examples](#-examples-)
* [source](#-source-)

### [📁](https://github.com/hmgaspar/vesseljs/tree/master/build "Open directory") build [..](#top "Go to parent directory header")

Contains a compact version of the library for easier inclusion in external projects.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/build/ShipDesign.js "Open file") **ShipDesign.js**: compact version of the library including all classes, objects and functions. You can import it like this in HTML:

```html
<script src="ShipDesign.js"></script>
```

Then, in JavaScript, use classes and functions with a `ShipDesign` prefix, like this:

```js
let vessel = new ShipDesign.Vessel(someSpecification);
```

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/build/makeBuild.py "Open file") **makeBuild.py**: Python script for building the library source code into the ShipDesign.js file.

### [📁](https://github.com/hmgaspar/vesseljs/tree/master/examples "Open directory") examples [..](#top "Go to parent directory header")

Folder with some examples of library applications. It includes a sample vessel specification in the [PX121.json file](https://github.com/hmgaspar/vesseljs/blob/master/examples/data/vessel_specifications/PX121.json), which can be consulted for reference.

### [📁](https://github.com/hmgaspar/vesseljs/tree/master/source "Open directory") source [..](#top "Go to parent directory header")

Contains the sub-folders:
* [CoreClasses](#-coreclasses-)
* [ImportExport](#-importexport-)
* [functions](#-functions-)

### [📁](https://github.com/hmgaspar/vesseljs/tree/master/source/CoreClasses "Open directory") CoreClasses [..](#-source- "Go to parent directory header")

Classes for different ship aspects handled by the library.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/BaseObject.js "Open file") **BaseObject.js**: image of every class object defined in the library. Depends on ```JSONSpecObject.js```.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/DerivedObject.js.js "Open file") **DerivedObject.js**: classes for each kind of ship component object, derived from ```baseObject```. Defines properties for component states such as mass, CoG and tank filling.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/Hull.js "Open file") **Hull.js**: this class represents the ship hull, with properties for calulating weight and water line shape. It also includes properties for GM calculation and for truncating hull visualization according to draft. When having a class for this, the specification can possibly be in one of several formats, and the handling will be contained in this class.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/JSONSpecObject.js "Open file") **JSONSpecObject.js**: base class for objects that are constructed from a literal object, (or optionally from a JSON string). Constructors can take more parameters than the specification, but the specification must be the first parameter. ```setFromSpecification``` will typically be overridden by derived classes. Overriding implementations will typically do some sanity checking. ```getSpecification``` will also typically be overridden. The default implementation is now at preliminary stage.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/Structure.js "Open file") **Structure.js**: defines structure characteristics such as decks and bulkheads.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/Vessel.js "Open file") **Vessel.js**: this is the vessel defined by the other classes. The `Vessel` class will collect the analysis performed by the library as they are implemented.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/VesselState.js "Open file") **VesselState.js**: stores vessel states for simulation calculations. `VesselState` now mainly accounts for load state, or the states of objects in the ship.

The object state assignments also have a `baseByGroup`. A group of `baseObjects` could for instance be a category including all tanks that carry a given compound, regardless of their size and shape. The same goes for `derivedByGroup`. With this, there would be five types of assignments:

1. `common`: All objects.
2. `baseByGroup`: Applies to every object that has its base object's property "group" set to the given name.
3. `baseByID`: Applies to all objects that have base object consistent with the given ID:
4. `derivedByGroup`: Applies to every object that has its property "group" set to the given name.
5. `derivedByID`: Applies only to the object with given ID.

Where assignments of subsequent types override assignments of previous types. The caching and version control of vessel states is incomplete at this stage.

### [📁](https://github.com/hmgaspar/vesseljs/tree/master/source/ImportExport "Open directory") ImportExport [..](#-source- "Go to parent directory header")

Functions for file exchange.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/ImportExport/browseVessel.js "Open file") **browseVessel.js**: handy function for letting the user load a ship design from a local file (based on Elias Hasle's browseFile function). Typical usage:

```html
<a onclick="browseVessel(useVessel)">Click here</a>
```

Where `useVessel` takes the loaded ship design as a parameter and does something with it. According to the ECMAScript standard, it is required that the file browsing is initiated by the user. Google Chrome seems to handle indirect initiation very well, such as having this function in a click handler.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/ImportExport/downloadVessel.js "Open file") **downloadVessel.js**: very simple download of the specification of a given ship design. Depends on a working `getSpecification` method.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/ImportExport/loadVessel.js "Open file") **loadVessel.js**: handy function for loading a ship design from file. Depends on `Vessel` and the other core classes. Typical usage:

```js
var myVessel;
var filePath = "vessels/myVessel.json";
loadVessel(filePath, function(vessel) {
	myVessel = vessel;
	doSomething();
});
```

### [📁](https://github.com/hmgaspar/vesseljs/tree/master/source/functions "Open directory") functions [..](#-source- "Go to parent directory header")

Common functions for library calculations.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/functions/areaCalculations.js "Open file") **areaCalculations.js**: calculation of sectional areas and moments of inertia.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/functions/bisectionSearch.js "Open file") **bisectionSearch.js**: function that takes a sorted array as input, and finds the last index that holds a numerical value less than, or equal to, a given value. Returns an object with the index and an interpolation parameter `mu` that gives the position of value between `index` and `index+1`.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/functions/combineWeights.js "Open file") **combineWeights.js**: returns mass and CG for a combination of weight arrays.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/functions/interpolation.js "Open file") **interpolation.js**: linear and bilinear interpolation helpers.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/functions/parametricWeightParsons.js "Open file") **parametricWeightParsons.js**: this function estimates the structural weight of the hull. This includes the weight of the basic hull to its depth amidships. It is based on Watson and Gilfillan modeling approach using a specific modification of the Lloyd's Equipment Numeral E as the independent variable.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/functions/vectorOperations.js "Open file") **vectorOperations.js**: some small helpers for operations on 3D vectors. A vector is defined as an object with properties `x`, `y` and `z`.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/functions/volumeCalculations.js "Open file") **volumeCalculations.js**: volume calculation for vessel displacement based on numerical integration of sectional areas.
