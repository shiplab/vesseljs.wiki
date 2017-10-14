> [Wiki](Home) ▸ **Library Structure**

This page gives a brief outline of the main repository files and its functions. The repository root contains the folders:

* [build](#-build)
* [examples](#-examples)
* [source](#-source)

### [📁](https://github.com/hmgaspar/vesseljs/tree/master/build "Folder") build

Contains a compact version of the library for easier inclusion in external projects.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/build/ShipDesign.js "File") **ShipDesign.js**: compact version of the library including all classes, objects and functions. You can import it like this in HTML:

```html
<script src="ShipDesign.js"></script>
```

Then, in JavaScript, use classes and functions with a `ShipDesign` prefix, like this:

```js
let vessel = new ShipDesign.Vessel(someSpecification);
```

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/build/makeBuild.py) **makeBuild.py**: Python script for building the library source code into the ShipDesign.js file.






### [📁](https://github.com/hmgaspar/vesseljs/tree/master/examples) examples


* [📄](https://github.com/hmgaspar/vesseljs/blob/master/examples/data/vessel_specifications/PX121.json) **PX121.json**: JSON file containing information about the ship and its component blocks.



### [📁](https://github.com/hmgaspar/vesseljs/tree/master/source "Folder") source

Contains the sub-folders:
* [CoreClasses](#-CoreClasses)
* [ImportExport](#-ImportExport)
* [functions](#-functions)

### [📁](https://github.com/hmgaspar/vesseljs/tree/master/source/CoreClasses "Folder") CoreClasses

### [📁](https://github.com/hmgaspar/vesseljs/tree/master/source/ImportExport "Folder") ImportExport

Functions for file exchange.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/ImportExport/browseVessel.js) **browseVessel.js**: handy function for letting the user load a ship design from a local file (based on Elias Hasle's browseFile function). Typical usage:

```html
<a onclick="browseVessel(useVessel)">Click here</a>
```

Where `useVessel` takes the loaded ship design as a parameter and does something with it. According to the ECMAScript standard, it is required that the file browsing is initiated by the user. Google Chrome seems to handle indirect initiation very well, such as having this function in a click handler.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/ImportExport/downloadVessel.js) **downloadVessel.js**: very simple download of the specification of a given ship design. Depends on a working `getSpecification` method.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/source/ImportExport/loadVessel.js) **loadVessel.js**: handy function for loading a ship design from file. Depends on `Vessel` and the other core classes. Typical usage:

```js
var myVessel;
var filePath = "vessels/myVessel.json";
loadVessel(filePath, function(vessel) {
	myVessel = vessel;
	doSomething();
});
```






### [📁](https://github.com/hmgaspar/vesseljs/tree/master/source/functions "Folder") functions
