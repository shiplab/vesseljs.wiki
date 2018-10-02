> [Wiki](Home) ▸ **Examples**

Demonstrations of library applications. You can access them on: https://shiplab.github.io/vesseljs/examples/.

### Table of Contents

* [Visualization and Edition of Ship Specification](#visualization-and-edition-of-ship-specification-)
* [Hull Hydrostatics](#hull-hydrostatics-)
* [Validation of Ship Stability Calculation](#validation-of-ship-stability-calculation-)
* [Ship Stability with Blocks](#ship-stability-with-blocks-)
* [Basic Example](https://github.com/shiplab/vesseljs/wiki/Basic-Example)
* [Lab Projects](#lab-projects)

## Visualization and Edition of Ship Specification

To follow this demo, open the page: https://shiplab.github.io/vesseljs/examples/Ship3D_with_pretty_JSON.html.

The app receives a JSON file with ship model data as input. A preloaded input file is included. The app returns an expandable tree representation of the JSON object and a 3D scene generated from the model in the file.

The outputs can be updated with new model data. To do that:

1. Download the sample input file [PX121.json](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json).

2. Open it on your computer using a text editor, modify as you wish and save the file.

3. On the web page, click on the `Choose File` button, locate and open the modified file.

The tree and 3D scene will be updated with the new model data.

Inside the [HTML file](https://github.com/shiplab/vesseljs/blob/master/examples/Ship3D_with_pretty_JSON.html), we parse and display the ship specification from the contents of an input file uploaded by the user:
```js
var shipspec = JSON.parse(contents);
displayContents(shipspec);
```

Then, we create a ship object from the parsed specification:
```js
var ship = new Vessel.Ship(shipspec);
```

And add it to the 3D scene:
```js
ship3D = new Ship3D(ship, "data/STL files");
scene.add(ship3D);
```

Where [Ship3D](https://github.com/shiplab/vesseljs/blob/master/examples/js/Ship3D.js) is an interface layer which constructs a THREE.js Object3D from a Ship object.

## Hull Hydrostatics

This app calculates hydrostatic properties of an input ship specification. To follow this demo, open the page: https://shiplab.github.io/vesseljs/examples/Hull_hydrostatics.html.

A simple [prismatic hull specification](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/prismaticHull.json) is preloaded on the app. A table under the 3D visualization shows the hull hydrostatic properties for the design draft. The draft can be controlled using a slider at the top of the page, which updates the 3D visualization and the hydrostatic calculations.

Inside the [HTML file](https://github.com/shiplab/vesseljs/blob/master/examples/Hull_hydrostatics.html), we save the ship's design draft to an object which will later be used to control the draft with the slider:
```js
let Value = {
	Draft: ship.designState.calculationParameters.Draft_design
};
```

We create the function `fillDocument()`, which should fill the HTML table with the hydrostatic results. We can get all hydrostatic properties from method `ship.structure.hull.calculateAttributesAtDraft(Value.Draft)`. Those parameters are saved to local variables with the destructuring assignment syntax on the following lines:
```js
let {LWL: lwlc, Cb: cbc, Cp: cpc, Cwp: cwpc, BWL: bwlc, Awp: Awpc, LCB: LCBc, KB: KBc, Ixwp: ixwpc, Iywp: iywpc,
	LCF: LCFc, Vs: voldc, BMt: BMtc, BMl: BMlc} = ship.structure.hull.calculateAttributesAtDraft(Value.Draft);
```

We can now assign values to the HTML table:
```js
document.getElementById("draftc").innerHTML = Value.Draft.toFixed(2);
document.getElementById("lwlc").innerHTML = lwlc.toFixed(2);
document.getElementById("bwlc").innerHTML = bwlc.toFixed(2);
document.getElementById("Awpc").innerHTML = Awpc.toFixed(2);
document.getElementById("cbc").innerHTML = cbc.toFixed(2);
document.getElementById("cpc").innerHTML = cpc.toFixed(2);
document.getElementById("cwpc").innerHTML = cwpc.toFixed(2);
document.getElementById("voldc").innerHTML = voldc.toFixed(2);
document.getElementById("KBc").innerHTML = KBc.toFixed(2);
document.getElementById("LCBc").innerHTML = LCBc.toFixed(2);
document.getElementById("LCFc").innerHTML = LCFc.toFixed(2);
document.getElementById("BMtc").innerHTML = BMtc.toFixed(2);
document.getElementById("BMlc").innerHTML = BMlc.toFixed(2);
```

And call the function to perform the calculations and fill the document:
```js
fillDocument();
```

The `Value.Draft` object that we created before can now be used to change the ship's draft using the gui slider. When the user slides the control, the HTML table is automatically updated with `fillDocument()` and the ship model in the 3D visualization is moved to the new position:
```js
gui.add(Value, "Draft", 0, 4, 0.01).onChange(function (value) {
	fillDocument();
	ship3D.position.z = -Value.Draft;
});
```

## Validation of Ship Stability Calculation

Open the page: https://shiplab.github.io/vesseljs/examples/blockCase_compare.html. The app calculates geometric and stability coefficients of a ship, including draft at different sections, KB, KG and GM. The table compares the estimated values with reference values calculated by hand, and shows the relative difference between them.

Inside the [HTML file](https://github.com/shiplab/vesseljs/blob/master/examples/blockCase_compare.html), the ship specification is parsed from the content of an input file uploaded by the user:
```js
var shipspec = JSON.parse(contents);
```

Then, a ship object is created from the specification:
```js
var ship = new Vessel.Ship(shipspec);
```

Estimated values are calculated with methods embedded in the library. Stability results are saved from method `ship.calculateStability()` to an object `a` and then written to the HTML document. For example, for the ship GM:
```js
//calculate stability
let a = ship.calculateStability();
let GMc = a.GM.toFixed(3);
document.getElementById("GM2").innerHTML = GMc;
```

Similarly, KB, KG and BM are obtained from the same object. Draft values are calculated from method `ship.calculateDraft()` and LWL, BWL, Awp and Cb from method `ship.structure.hull.calculateAttributesAtDraft()`:
```js
//calculated values
let KBc = a.KB.toFixed(3);
let KGc = a.KG.toFixed(3);
let BMc = a.BM.toFixed(3);
let draftc = ship.calculateDraft().toFixed(3);
let lwlc = ship.structure.hull.calculateAttributesAtDraft().LWL;
let bwlc = ship.structure.hull.calculateAttributesAtDraft().BWL;
let Awpc = ship.structure.hull.calculateAttributesAtDraft().Awp;
let cbc = ship.structure.hull.calculateAttributesAtDraft().Cb;
```

## Ship Stability with Blocks

Open the page: https://shiplab.github.io/vesseljs/examples/Ship_stability_with_blocks.html. The app displays a visualization of a ship carrying blocks. The blocks can be added, deleted and edited using the buttons and table below the visualization. As the block configuration is modified by the user, the stability calculations on the bottom of the page are automatically updated with new results.

Inside the [HTML file](https://github.com/shiplab/vesseljs/blob/master/examples/Ship_stability_with_blocks.html), we start by reading the block information coming from the ship's specification. First, we store the weights (which, for simplification, will be considered as the lightweights only):
```js
// save original block weights in an array
let bwe =[];
let blocksweight = 0;

for (let prop in ship.baseObjects) {
	let blockBase = ship.baseObjects[prop];
	bwe.push(blockBase.weightInformation.lightweight);
	blocksweight = blocksweight + blockBase.weightInformation.lightweight;
}
```

Then, we make a `posStates` array composed by the objects storing the block positions:
```js
// index original block positions in an array
let posStates = [];

for (var prop in ship.designState.objectCache) {
	let objCache = ship.designState.objectCache[prop];
	posStates.push(objCache.state);
}
```

The fetched information is appended to the HTML table using the function `appendRow(i)`, which will be defined soon.
```js
// create table rows with fetched data
for (var i = 0; i < bwe.length; i++) {
	appendRow(i);
}
```

Now, we introduce some functions to enable user interaction with the cargo blocks. The first one creates a new block, instantiating a base and a derived object from specifications, and adds it to the ship 3D visualization:
```js
createBlock = function() {
	...
	// create new block
	ship.baseObjects["Tankuserdefined" + pos] = new Vessel.BaseObject({"id":"Tankuserdefined"+pos,"affiliations":{},"boxDimensions":{"length":2.5,"breadth":2.5,"height":2},"capabilities":{},"baseState":{"fullness":0},"weightInformation":{"contentDensity":0,"volumeCapacity":12.5,"lightweight":1000}});

	ship.derivedObjects["Tank" + pos] = new Vessel.DerivedObject({"id":"Tank" + pos,"baseObject":"Tankuserdefined"+pos,"affiliations":{"Deck":"BridgeDeck","SFI":"102"},"referenceState":{"xCentre":10,"yCentre":0,"zBase":4}}, ship.baseObjects);
	...
	ship3D.addObject(ship.derivedObjects["Tank" + pos]);
	...
};
```

Function `deleteBlock()` deletes the last defined block from the HTML table, from the `bwe`, `posStates` arrays and from the `ship.designState.objectCache` object. Function `changePosition(no, coord)` changes blocks states on the `posStates` array, which refers directly to the states inside the `ship.designState.objectCache` object.

Function `changeWeights(no)` does similarly, but the block weights need to be updated both on the `bwe` array and on the `ship.baseObjects` object separately. It also updates the `blocksweight` variable to keep track of the total weight of the blocks.

Three other functions are defined to update the HTML document. The first one, `appendRow(index)`, appends a row to the table when a block is created either from a ship specification or by the user. Cells are text inputs which call previously defined functions to update block positions and weights on change:
```js
function appendRow(index) {
	...
    cell2.innerHTML = '<input type="text" id="xCentre'+ index +'" onchange="changePosition('+ index +',\''+ "xCentre" +'\')"></span>';
    document.getElementById("xCentre"+index).setAttribute("value", posStates[i].xCentre.toFixed(2));
    ...
    cell5.innerHTML = '<input type="text" id="bwe'+ index +'" onchange="changeWeights('+ index +')"></span>';
    document.getElementById("bwe"+index).setAttribute("value", bwe[index].toFixed(2));
}
```

Function `update3D()` updates the 3D visualization by removing the `ship3D` object from the scene, creating a new one and adding it again:
```js
// update 3D ship model
function update3D() {
	scene.remove(ship3D);
	ship3D = new Ship3D(ship, "data/STL files");
	scene.add(ship3D);
}
```

Finally, function `fillDocument()` updates the stability results and GZ curve. The calculations are performed as documented on previous examples.

## Lab Projects

<table>
    <tr valign="top">
        <td width="25%">Ship Motions<br><a href="https://github.com/MrEranwe/ShipMotion-2.0"><img width="133" src="https://github.com/MrEranwe/ShipMotion-2.0/blob/master/delta.jpg"></a></td>
        <td width="25%">Open Ship<br><a href="https://github.com/hmgaspar/OpenShip/"><img width="133" src="https://github.com/hmgaspar/OpenShip/blob/master/ship_example.jpg"></a></td>
        <td width="25%">SFI Group System<br><a href="https://github.com/shiplab/osvd3/tree/master/SFI%20Tools"><img width="133" src="https://upload.wikimedia.org/wikipedia/commons/thumb/f/f4/SFI_Triangle.png/1024px-SFI_Triangle.png"></a>

<!---
</td>
    </tr>
    <tr valign="top">
        <td width="25%">Placeholder 1<br><a href="http://www.vesseljs.org/"><img width="133" src="http://www.vesseljs.org/vessel.png"></a></td>
        <td width="25%">Placeholder 2<br><a href="http://www.vesseljs.org/"><img width="133" src="http://www.vesseljs.org/vessel.png"></a></td>
        <td width="25%">Placeholder 3<br><a href="http://www.vesseljs.org/"><img width="133" src="http://www.vesseljs.org/vessel.png"></a></td>
        <td width="25%">Placeholder 4<br><a href="http://www.vesseljs.org/"><img width="133" src="http://www.vesseljs.org/vessel.png"></a></td>
    </tr>
-->

</table>
