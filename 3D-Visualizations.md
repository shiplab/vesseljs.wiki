Vessel.js can be linked to a [3D engine](../tree/dev/examples/3D_engine) built with the [Three.js](https://threejs.org/) library for visualizing different simulations. The examples can be created with a single ship specification or an entire maritime operation, e.g., ship in transit or motion response to waves.

### Ship Specification

Once a ship object has been created as an instance, its visualization can be generated automatically with the script [Ship3D](../tree/dev/examples/3D_engine/Ship3D_v2.js):
```js
Ship3D(ship, {shipState, stlPath, deckOpacity = 0.2, objectOpacity = 0.5})
```

The 3D model includes elements of three different types:
* A hull which is generated from the table of offsets inside the ship object. At this point only monohulls are supported and the ability to model bulbous bows is limited.
* Structural elements (i.e., decks and bulkheads) are created from the data contained in the corresponding properties.
* Derived objects, which are generic elements that can be used to represent tanks, outfitting or others. These can either be loaded from external STL files or, if the files are not provided, a box-shaped placeholder is automatically generated from the dimensions provided in the corresponding properties.

When stored in the ship specification and ship object, the coordinates of these elements are measured from the aft most point of the 3D model. Once the 3D ship model is generated, it is adjusted according to a few coordinate frames. The draft and CG are calculated based on the `shipState` provided as argument, then the floating plane is positioned according to the draft and the movement center is positioned at the CG. At the moment the 3D model does not consider the trim by default (the easiest way to include it after the model is generated would be to add it as a fixed pitch value).

## Ocean

## Operations