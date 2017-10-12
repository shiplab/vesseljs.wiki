> [Wiki](Home) ▸ **Library Structure**

This page gives a brief outline of the main repository files and its functions.

### [:file_folder:](https://github.com/hmgaspar/vesseljs/tree/master/build "Folder") build

Contains a compact version of the library for easier inclusion in external projects.

[:page_facing_up:](https://github.com/hmgaspar/vesseljs/tree/master/build "File") **ShipDesign.js**

Compact version of the library including all classes, objects and functions. You can import it like this in HTML:

```html
<script src="ShipDesign.js"></script>
```

Then, in JavaScript, use classes and functions with a `ShipDesign` prefix, like this:

```js
let vessel = new ShipDesign.Vessel(someSpecification);
```

[:page_facing_up:](https://github.com/hmgaspar/vesseljs/blob/master/build/makeBuild.py "File") **makeBuild.py**

Python script for building the library source code into the ShipDesign.js file.

### [:file_folder:](https://github.com/hmgaspar/vesseljs/tree/master/examples "Folder") examples


***PX121.json***

The JSON file contains information about the ship and its component blocks. It should read as [PX121.json](https://github.com/hmgaspar/vesseljs/blob/master/examples/data/vessel_specifications/PX121.json).



### [:file_folder:](https://github.com/hmgaspar/vesseljs/tree/master/source "Folder") source


