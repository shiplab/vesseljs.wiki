> [Wiki](Home) ▸ **Library Structure**

This page gives a brief outline of the main repository files and its functions. The repository root contains the folders:

* [build](#build)
* [examples](#examples)
* [source](#source)


### [📁](https://github.com/hmgaspar/vesseljs/tree/master/build "Folder") build

Contains a compact version of the library for easier inclusion in external projects.

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/build/ShipDesign.js "File") **ShipDesign.js**: Compact version of the library including all classes, objects and functions. You can import it like this in HTML:

```html
<script src="ShipDesign.js"></script>
```

Then, in JavaScript, use classes and functions with a `ShipDesign` prefix, like this:

```js
let vessel = new ShipDesign.Vessel(someSpecification);
```

* [📄](https://github.com/hmgaspar/vesseljs/blob/master/build/makeBuild.py) **makeBuild.py**

Python script for building the library source code into the ShipDesign.js file.

### [📁](https://github.com/hmgaspar/vesseljs/tree/master/examples) examples


* [📄](https://github.com/hmgaspar/vesseljs/blob/master/examples/data/vessel_specifications/PX121.json) **PX121.json**

The JSON file contains information about the ship and its component blocks.



### [📁](https://github.com/hmgaspar/vesseljs/tree/master/source "Folder") source


