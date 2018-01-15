> [Wiki](Home) ▸ **Examples**

Demonstrations of library applications. You can access them on: https://shiplab.github.io/vesseljs/examples/.

### Table of Contents

* [Visualization and Edition of Ship Specification](#visualization-and-edition-of-ship-specification-)
* [Hull Hydrostatics](#hull-hydrostatics-)
* [Validation of Ship Stability Calculation](#validation-of-ship-stability-calculation-)
* [Ship Stability with Blocks](#ship-stability-with-blocks-)

## Visualization and Edition of Ship Specification [&uarr;](#table-of-contents "Back to Table of Contents")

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

## Hull Hydrostatics [&uarr;](#table-of-contents "Back to Table of Contents")

This app calculates hydrostatic properties of an input ship specification. To follow this demo, open the page: https://shiplab.github.io/vesseljs/examples/Hull_hydrostatics.html.

A simple [prismatic hull specification](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/prismaticHull.json) is preloaded on the app. A table under the 3D visualization shows the hull hydrostatic properties for the design draft. The draft can be controlled using a slider at the top of the page, which updates the 3D visualization and the hydrostatic calculations.

Inside the [HTML file](https://github.com/shiplab/vesseljs/blob/master/examples/Hull_hydrostatics.html), we save the ship's design draft to an object which will later be used to control the draft with the slider:
```js
let Value = {
	Draft: ship.designState.calculationParameters.Draft_design
};
```

We create the function ```fillDocument()```, which should fill the HTML table with the hydrostatic results. We can get all hydrostatic properties from method `ship.structure.hull.calculateAttributesAtDraft(Value.Draft)`. Those parameters are saved to local variables with the destructuring assignment syntax on the following lines:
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

The ```Value.Draft``` object that we created before can now be used to change the ship's draft using the gui slider. When the user slides the control, the HTML table is automatically updated with ```fillDocument()``` and the ship model in the 3D visualization is moved to the new position:
```js
gui.add(Value, "Draft", 0, 4, 0.01).onChange(function (value) {
	fillDocument();
	ship3D.position.z = -Value.Draft;
});
```

## Validation of Ship Stability Calculation [&uarr;](#table-of-contents "Back to Table of Contents")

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

## Ship Stability with Blocks [&uarr;](#table-of-contents "Back to Table of Contents")

Open the page: https://shiplab.github.io/vesseljs/examples/Ship_stability_with_blocks.html.
