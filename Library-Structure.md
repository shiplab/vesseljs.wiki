> [Wiki](Home) ▸ **Library Structure**

This page gives a brief outline of the main repository files and its functions.

## build

Includes a compact version of the library for easier inclusion in external projects.

### ShipDesign.js

Compact version of the library including all classes, objects and functions.

You can import it like this in HTML:

`<script src="ShipDesign.js"></script>`

Then, in JavaScript, use classes and functions with a `ShipDesign` prefix, like this:

`let vessel = new ShipDesign.Vessel(someSpecification);`

### makeBuild.py

Python script for building the library source code into the ShipDesign.js file.

## examples


### JSON Input File

The JSON file contains information about the ship and its component blocks. It should read as [PX121.json](https://github.com/hmgaspar/vesseljs/blob/master/examples/data/vessel_specifications/PX121.json).



## source


