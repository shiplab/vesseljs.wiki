Vessel.js can be linked to a [3D engine](../tree/master/examples/3D_engine) built with the [Three.js](https://threejs.org/) library for visualizing different simulations. The examples can be created with a single ship specification or an entire maritime operation, e.g., ship in transit or motion response to waves.

## Ship and Systems

### Ship Object

Once a ship object has been created as an instance, its visualization can be generated automatically with the script [Ship3D](../tree/master/examples/3D_engine/Ship3D_v2.js):
```js
Ship3D(ship, {shipState, stlPath, deckOpacity = 0.2, objectOpacity = 0.5})
```

The 3D model includes elements of three different types:
* A hull which is generated from the table of offsets inside the ship object. At this point only monohulls are supported and the ability to model bulbous bows is limited.
* Structural elements (i.e., decks and bulkheads) are created from the data contained in the corresponding properties.
* Derived objects, which are generic elements that can be used to represent tanks, outfitting or others. These can either be loaded from external STL files or, if the files are not provided, a box-shaped placeholder is automatically generated from the dimensions provided in the corresponding properties.

When stored in the ship specification and ship object, the coordinates of these elements are measured from the aft most point of the 3D model. Once the 3D ship model is generated, it is adjusted according to a few coordinate frames. The draft and CG are calculated based on the `shipState` provided as argument, then the floating plane is positioned according to the draft and the movement center is positioned at the CG. At the moment the 3D model does not consider the trim by default (the easiest way to include it after the model is generated would be to add it as a fixed pitch value).

### Auxiliary Systems

The examples include also other 3D elements, such as offshore lines (catenary mooring and hawsers), or an A-frame for lifting operations. These elements are created separately from the ship specification with the suitable Three.js objects and then are added to the 3D scene and connected to the ship model.

### Other Approaches for Loading 3D Models

Since the visualization is based on a Three.js scene, it is possible to add external 3D models to the visualization such as ships, rigs, systems or components. For example, in case the user does not want to define a ship specification as explained above, they can load a model in the STL or glTF formats, then manipulate them inside the visualization environment. However, in that case the 3D models will not be attached to any functions for analyses such as calculation of draft, CG or motion response.
* [Preliminary UI concept for hierarchical navigation of ship components.](https://shiplab.github.io/vesseljs/examples/Gunnerus_Browser.html)

## Ocean

### Regular Wave

An ocean model with waves can be added to the 3D visualization environment. The most used version is the [regular ocean model](../tree/master/examples/3D_engine/Regular_ocean.js), which creates an ocean with a single regular wave:
```js
Ocean({parentGUI: gui, size: oSize, segments: 127})
```

Where `gui` is the graphic interface controller for modifying the physical parameters of the wave in real-time. The physical parameters are the period `T`, amplitude `A`, direction `theta`, phase shift `phi` and length `L`. However, the script automatically calculates the wave length based on the period according to the dispersion relation for deep waters.

### Irregular Sea State

Alternatively, there is an other version of the ocean visualization: a [configurable ocean](../tree/master/examples/3D_engine/Configurable_ocean_v2.js) which allows inclusion of multiple waves to represent complex ocean states, among other features.

## Operations

A visualization of operation can be created by combining the ocean model, a ship model and eventually other elements. Most of the simulations focus on simulation of motion in waves, however there are several ways to calculate the motion response.

### Ship Motion Response with Closed-Form Expressions

Once a 3D model is created from a ship object, it is possible to calculate its amplitude response to regular waves with [closed-form expressions](https://www.sciencedirect.com/science/article/pii/S0029801803001082), which provide an initial estimate for conceptual design stage. After they are calculated they can be used to create a sinusoidal time series and synced with the wave visualization.

### Ship Motion Response with RAO Results

A second approach to visualize motion response is to calculate the response amplitude operators with an exertenal software suite (e.g., strip theory or boundary element method) and them import them to an application. Once the results are imported they may be converted to a time series and visualized in sync with the waves.

### Barge Motion Response with Equations of Motion

In the third and final approach for calculation of motion response, the equations of motion are solved in real-time during the execution of the web application. This has been accomplished by making use of the ordinary differential equation solver provided by the [Numeric.js](https://github.com/sloisel/numeric) library. As the calculation of the hydrodynamic coefficients for solution of the ODEs is quite challenging, the examples following that approach have been simplified in terms of features and hull geometry (for more details, read the report on the link below).
* [Simulation of barge motion with real-time ODE solving.](https://shiplab.github.io/vesseljs/examples/Ship_in_Ocean_dynamical_MooringWave.html)

### Other Visualizations

A few examples illustrate visualizations for other purposes. For more details about the simulation, read the paper linked on the example.
* [Simulation of dissolution and capacity of an offshore salt cave.](https://shiplab.github.io/vesseljs/examples/epoch.html)
