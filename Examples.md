> [Wiki](Home) ▸ **Examples**

Below are some examples of how the library can be used, along with other libraries and custom scripts.

### Contents
* [Tutorials](#tutorials)
* [Ship Motions](#ship-motions)
* [Fuel Consumption](#fuel-consumption)
* [Hydrostatics and Stability](#hydrostatics-and-stability)
* [3D Visualizations and General Arrangement](#3d-visualizations-and-general-arrangement)
* [Ship Specification](#ship-specification)
* [Others](#others)
* [Credited Libraries](#credited-libraries)

### Tutorials
Vessel.js tutorials are available on the [ObservableHQ notebook collection](https://observablehq.com/collection/@icarofonseca/vessel-js). Don't know where to start? Try the [learning guide](https://observablehq.com/@icarofonseca/vessel-js-learn-guide?collection=@icarofonseca/vessel-js) and the [step by step](https://observablehq.com/@icarofonseca/vessel-js-learn-guide?collection=@icarofonseca/vessel-js) full tutorial.

<h3>Ship Motions</h3>
<dl>
<dt><a href="https://vesseljs.org/examples/examples/Ship_in_Ocean_still_water.html">Ship_in_Ocean_still_water.html</a></dt> <dd>Even simpler version.</dd>
<dt><a href="https://vesseljs.org/examples/Ship_in_Ocean_heave_only.html">Ship_in_Ocean_heave_only.html</a></dt> <dd>Simpler version of the above demo.</dd>
<!--<dt><a href="https://vesseljs.org/examples/Ship_in_configurable_ocean.html">Ship_in_configurable_ocean.html</a></dt> <dd>A 3D ship made from a ship specification, moving with waves in a configurable ocean. Note that the motion is not at all physically correct. </dd>-->
<dt><a href="https://vesseljs.org/examples/Many_ships_in_still_water.html">Many_ships_in_still_water.html</a></dt> <dd>Many ships in still water.</dd>
<!--<dt><a href="https://vesseljs.org/examples/Many_ships_in_configurable_ocean.html">Many_ships_in_configurable_ocean.html</a></dt> <dd>Many ships in configurable ocean.</dd>-->
<!--<dt><a href="https://vesseljs.org/examples/Many_ships_Jensen_defective.html">Many_ships_Jensen_defective.html</a></dt> <dd>An attempt at showing more realistic motion. This example has unresolved issues.</dd>-->
<dt><a href="https://vesseljs.org/examples/Ship_in_regular_ocean.html">Ship_in_regular_ocean.html</a></dt> <dd>A 3D ship made from a ship specification, moving with waves in a regular wave ocean. Motion calculated with closed-form expressions.</dd>
<dt><a href="https://vesseljs.org/examples/Many_ships_in_regular_ocean.html">Many_ships_in_regular_ocean.html</a></dt> <dd>Many ships in a regular wave ocean. Motion calculated with closed-form expressions.</dd>
<dt><a href="https://vesseljs.org/examples/make_strip.html">make_strip.html</a></dt> <dd>Convert a ship specification into input files for strip theory analyses.</dd>
<dt><a href="https://vesseljs.org/examples/lifting.html">lifting.html</a></dt> <dd>Pendulum motion of load hanging from an A-frame.</dd>
<dt><a href="https://vesseljs.org/examples/Ship_with_aframe_in_regular_ocean.html">Ship_with_aframe_in_regular_ocean.html</a></dt> <dd>Pendulum motion of load hanging from an A-frame in ship subject to regular waves.</dd>
<dt><a href="https://vesseljs.org/examples/Ship_in_Ocean_dynamical.html">Ship_in_Ocean_dynamical.html</a></dt> <dd>6DOF vessel model solved with equations of motion.</dd>
<dt><a href="https://vesseljs.org/examples/Side_by_side_operation_complex_case.html">Side_by_side_operation_complex_case.html</a></dt> <dd>Side by side operation with mooring lines.</dd>
<dt><a href="https://vesseljs.org/examples/Side_by_side_operation_different_loading_conditons.html">Side_by_side_operation_different_loading_conditons.html</a></dt> <dd>Side by side operation with one platform and two vessels.</dd>
<dt><a href="https://vesseljs.org/examples/Radiation_WAMIT.html">Radiation_WAMIT.html</a></dt> <dd>Simple barge motion example with coefficients calculated from WAMIT.</dd>
<dt><a href="https://vesseljs.org/examples/Explore_file_side_to_side.html">Explore_file_side_to_side.html</a></dt> <dd>Visualization of side to side operation with a platform and one vessel.</dd>
<dt><a href="https://vesseljs.org/examples/Simple_example_with_explore_file.html">Simple_example_with_explore_file.html</a></dt> <dd>Simple example with vessel linked to a fixed platform.</dd>
</dl>

<h3>Fuel Consumption</h3>
<dl>
<dt><a href="https://vesseljs.org/examples/path.html">path.html</a></dt> <dd>Estimation of fuel consumption of vessel sailing through a certain path and wave pattern.</dd>
<dt><a href="https://vesseljs.org/examples/lifecycle.html">lifecycle.html</a></dt> <dd>Evaluation of vessel suitability for a given operating region based on the fuel consumption in transit.</dd>
</dl>

<h3>Hydrostatics and Stability</h3>
<dl>
<dt><a href="https://vesseljs.org/examples/TDvsBU.html">TDvsBU.html</a></dt> <dd>Comparison of hydrostatics and stability results between top-down and bottom-up approaches.</dd>
<dt><a href="https://vesseljs.org/examples/loading.html">loading.html</a></dt> <dd>Simulation of draft and GM during cargo loading in a simple barge.</dd>
<dt><a href="https://vesseljs.org/examples/ballasting.html">ballasting.html</a></dt> <dd>Simulation of draft and GM during cargo loading and ballast unloading.</dd>
<dt><a href="https://vesseljs.org/examples/blockCase_compare.html">blockCase_compare.html</a></dt> <dd>Comparison between manual and automatic calculations on a very simple ship.</dd>
<dt><a href="https://vesseljs.org/examples/Hull_hydrostatics.html">Hull_hydrostatics.html</a></dt> <dd>This app calculates hydrostatic properties of a hull, with a slider to control the draft.</dd>
<dt><a href="https://vesseljs.org/examples/Ship_stability_with_blocks.html">Ship_stability_with_blocks.html</a></dt> <dd>Calculation of ship stability properties with configurable cargo blocks.</dd>
</dl>

<h3>Maneuvering</h3>
<dl>
<dt><a href="https://shiplab.github.io/vesseljs/examples/manoeuvring.html">manoeuvring.html</a></dt> <dd>A simplified maneuvering model.</dd>
<dt><a href="https://shiplab.github.io/vesseljs/examples/manoeuvring_UiTModel.html">manoeuvring_UiTModel.html</a></dt> <dd>A detailed maneuvering model, containing the features for fuel consumption model.</dd>
<dt><a href="https://shiplab.github.io/vesseljs/examples/trondheim.html">trondheim.html</a></dt> <dd>A maneuvering application using the trondheim terrain in the back ground.</dd>
</dl>

<h3>3D Visualizations and General Arrangement</h3>
<dl>
<dt><a href="https://vesseljs.org/examples/Ship3D_GA.html">Ship3D_GA.html</a></dt> <dd>Orthographic views of each deck of a ship.</dd>
<dt><a href="https://vesseljs.org/examples/Ship3D_with_pretty_JSON.html">Ship3D_with_pretty_JSON.html</a></dt> <dd>A 3D visualization of the provided ship specification, along with the specification data in a format with expand and collapse.</dd>
</dl>

<h3>Ship Specification</h3>
<dl>
<dt><a href="https://vesseljs.org/examples/scaleApp.html">scaleApp.html</a></dt> <dd>Create a new ship specification by linearly scaling a parent one.</dd>
</dl>

<h3>Others</h3>
<dl>
<dt><a href="https://vesseljs.org/examples/ECMS_2019.html">ECMS_2019.html</a></dt> <dd>Demo about web-simulations from the ECMS conference paper.</dd>
<dt><a href="https://vesseljs.org/examples/Ship3D_test.html">Ship3D_test.html</a></dt> <dd>A fullscreen 3D visualization of an example ship specification (based on Ulstein PX121).</dd>
<dt><a href="https://vesseljs.org/examples/PX121_calculations.html">PX121_calculations.html</a></dt> <dd>Some calculations on a test specification partially based on an Ulstein vessel.</dd>
<dt><a href="https://vesseljs.org/examples/Ship3D_load_state_controls.html">Ship3D_load_state_controls.html</a></dt> <dd>Very simple test of changing tank fullness with a slider to see change of draft.</dd>
<dt><a href="https://vesseljs.org/examples/blockCase_compare_json.html">blockCase_compare_json.html</a></dt> <dd>A field by field comparison, to verify library calculations.</dd>
<dt><a href="https://vesseljs.org/examples/Hull_Weight.html">Hull_Weight.html</a></dt> <dd>A field by field comparison of different hull weight estimation methods.</dd>
<!--<dt><a href="https://vesseljs.org/examples/Vessel.js_test.html">Vessel.js_test.html</a></dt> <dd>A script that does a few calculations based on the provided specification, and outputs to the screen and the console.</dd>-->
</dl>

### Credited Libraries
Some of the libraries used to develop the examples.

Bootstrap: http://getbootstrap.com/

jQuery: https://jquery.com/

three.js: https://threejs.org/

dat.gui: https://github.com/dataarts/dat.gui/

renderjson: https://github.com/caldwell/renderjson

D3.js: https://d3js.org/