> [Wiki](Home) ▸ **Library Structure**

This page gives a brief outline of the main repository files and its functions. The repository root contains the folders:

* [build](#-build)
* [examples](#-examples)
* [source](#-source)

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


* [📄](https://github.com/hmgaspar/vesseljs/blob/master/examples/data/vessel_specifications/PX121.json "Open file") **PX121.json**: JSON file containing information about the ship and its component blocks.






### [📁](https://github.com/hmgaspar/vesseljs/tree/master/source "Open directory") source [..](#top "Go to parent directory header")

Contains the sub-folders:
* [CoreClasses](#-CoreClasses)
* [ImportExport](#-ImportExport)
* [functions](#-functions)

### [📁](https://github.com/hmgaspar/vesseljs/tree/master/source/CoreClasses "Open directory") CoreClasses [..](#-source "Go to parent directory header")

Classes for different ship aspects handled by the library.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/BaseObject.js "Open file") **BaseObject.js**: image of every class object defined in the library. Depends on ```JSONSpecObject.js```.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/DerivedObject.js.js "Open file") **DerivedObject.js**: classes for each kind of ship component object, derived from ```baseObject```. Defines properties for component states such as mass, CoG and tank filling.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/Hull.js "Open file") **Hull.js**: this class represents the ship hull, with properties for calulating weight and water line shape. It also includes properties for GM calculation and for truncating hull visualization according to draft. When having a class for this, the specification can possibly be in one of several formats, and the handling will be contained in this class.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/JSONSpecObject.js "Open file") **JSONSpecObject.js**: base class for objects that are constructed from a literal object, (or optionally from a JSON string). Constructors can take more parameters than the specification, but the specification must be the first parameter. ```setFromSpecification``` will typically be overridden by derived classes. Overriding implementations will typically do some sanity checking. ```getSpecification``` will also typically be overridden. The default implementation is now at preliminary stage.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/Structure.js "Open file") **Structure.js**: defines structure characteristics such as decks and bulkheads.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/Vessel.js "Open file") **Vessel.js**: this is the vessel defined by the other classes. The `Vessel` class will also collect the analysis performed by the library as they are implemented.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/CoreClasses/VesselState.js "Open file") **VesselState.js**:

stores vessel states for simulation calculations. `VesselState` now mainly accounts for load state, or the states of objects in the ship.

The object state assignments also have a `baseByGroup`. A group of `baseObjects` could for instance be a category including all tanks that carry a given compound, regardless of their size and shape. The same goes for `derivedByGroup`. With this, there would be five types of assignments:

1. common: All objects.
2. baseByGroup: Applies to every object that has its base object's property "group" set to the given name.
3. baseByID: Applies to all objects that have base object consistent with the given ID:
4. derivedByGroup: Applies to every object that has its property "group" set to the given name.
5. derivedByID: Applies only to the object with given ID.

Where assignments of subsequent types override assignments of previous types. The caching and version control of vessel states is incomplete at this stage.

### [📁](https://github.com/hmgaspar/vesseljs/tree/master/source/ImportExport "Open directory") ImportExport [..](#-source "Go to parent directory header")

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






### [📁](https://github.com/hmgaspar/vesseljs/tree/master/source/functions "Open directory") functions [..](#-source "Go to parent directory header")  [..](#top "Go to parent directory header")
