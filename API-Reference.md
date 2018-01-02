> [Wiki](Home) ▸ **API Reference**

Preliminary version of the API documentation, to be updated as the library is developed.

### Table of Contents
* [Ship](#ship-)
* [BaseObject](#baseobject-)
* [DerivedObject](#derivedobject-)
* [Hull](#hull-)
* [ShipState](#shipstate-)
  * [calculationParameters](#calculationparameters-)
  * [objectCache](#objectcache-)
  * [objectOverrides](#objectoverrides-)
* [Structure](#structure-)
  * [bulkheads](#bulkheads-)
  * [decks](#decks-)
* [browseShip](#browseship-)
* [downloadShip](#downloadship-)
* [loadShip](#loadship-)

# [Ship](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js) [&uarr;](#table-of-contents "Back to Table of Contents")

A `Ship` object can be constructed as:
```js
let ship = new Vessel.Ship(specification);
```
Where `specification` is an input specification such [as this one](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json). Once constructed, the `ship` object inherits the following methods and properties (including also objects, arrays and variables).

Methods:

* ship.**calculateStability**(*shipState*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L86) - returns calculations for ship GM, KB, BM and KG.
* ship.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L36) - returns an object with all specification data.
* ship.**getWeight**(*shipState*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L48) - returns the ship weight based on its component weights and states.
* ship.**setFromSpecification**(*specification*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L18) - fills `ship` properties with data from the specification.
* ship.**calculateDraft**(*shipState, epsilon=0.001*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L68) - returns the ship draft based on the current ship state.

Properties:

* ship.**attributes** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L19) - shows attributes from the provided JSON specification, if available.
* ship.**baseObjects** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L22) - various [`BaseObject`](#baseobject-) instances containing the components which define the vessel.
* ship.**derivedObjects** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L28) - various [`DerivedObjects`](#derivedobject-) instances containing the components which define the vessel.
* ship.**designState** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L34) - a [`ShipState`](#shipstate-) object instance that determines default values for various state parameters, such as tank fillings.
* ship.**structure** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L20) - a [`Structure`](#structure-) object instance with information such as deck and bulkhead definitions.

# [BaseObject](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js) [&uarr;](#table-of-contents "Back to Table of Contents")

A base object is a ship physical component as it is fetched from the provided specification. It can be constructed as:
```js
let tankX2S3 = new Vessel.BaseObject(specification);
```
Once constructed, the `tankX2S3` object inherits the following methods and properties.

Methods:

* ship.baseObjects.tankX2S3.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L24) - returns an object with all specification data pertaining to this base object.
* ship.baseObjects.tankX2S3.**getWeight**(*fullness*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L37) - returns component weight based on its fullness state.
* ship.baseObjects.tankX2S3.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L14) - fills the base object with data from the specification.

Properties:

* ship.baseObjects.tankX2S3.**affiliations** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L16) - property used in other objects constructed from the `baseObject` prototype. It is not assigned a value in this specific context.
* ship.baseObjects.tankX2S3.**baseState** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L22) - default filling state for tanks.
* ship.baseObjects.tankX2S3.**boxDimensions** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L17) - dimensions of box representation of component.
* ship.baseObjects.tankX2S3.**capabilities** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L20) - property used in other objects constructed from the `baseObject` prototype. It is not assigned a value in this specific context.
* ship.baseObjects.tankX2S3.**cost** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L19) - cost currency and value.
* ship.baseObjects.tankX2S3.**file3D** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L21) - name of .stl file for 3D visualization.
* ship.baseObjects.tankX2S3.**id** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L15) - string corresponding base object id on the ship specification. Same as the property's name (for this case, `tankX2S3`).
* ship.baseObjects.tankX2S3.**weightInformation** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L18) - contains several properties for calculating mass and center of gravity of the object. For a tank, then cg will typically be defined by a fullnessCGMapping, which maps automatically to a CG for a given tank fullness state. This will typically also be accompanied by the properties contentDensity (in kg/m³) and volumeCapacity (in m³), for calculating the mass of the content. Alternatively, cg can be defined as a fixed position (relative to the center of the base of the specified box).

# [DerivedObject](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js) [&uarr;](#table-of-contents "Back to Table of Contents")

A derived object is a base object with information added on top of it. It can be constructed as:
```js
let derivedObject = new Vessel.DerivedObject(specification, baseObjects);
```
Once constructed, the `tank1` object inherits the following methods and properties.

Methods:

* ship.derivedObjects.tank1.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L25) - returns an object with all specification data pertaining to this derived object.
* ship.derivedObjects.tank1.**getWeight**(*state*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L39) - returns component weight based on its state.
* ship.derivedObjects.tank1.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L14) - fills the derived object with data from the specification.

Properties:

* ship.derivedObjects.tank1.**affiliations** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L16) - includes name of the deck where the component is physically located and the component's corresponding SFI code.
* ship.derivedObjects.tank1.**baseObject** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L17) - points to the original base object used to obtain the derived object.
* ship.derivedObjects.tank1.**baseObjects** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L8) - points to the entire specification database from which the base object comes from.
* ship.derivedObjects.tank1.**id** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L15) - identification tag composed by component type and number.
* ship.derivedObjects.tank1.**referenceState** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L22) - default location of 3D component inside the ship.

# [Hull](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js) [&uarr;](#table-of-contents "Back to Table of Contents")

Methods:

* ship.structure.hull.**calculateAttributesAtDraft**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L312) - returns an object with hull geometric coefficients at the current draft.
* ship.structure.hull.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L23) - returns an object with all specification data pertaining to this hull object.
* ship.structure.hull.**getStation**(*x*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L154) - returns the station data related to the given input `x`.
* ship.structure.hull.**getWaterline**(*z, nanCorrectionMode=1*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L56) - returns the waterline data related to the given input. `z`: level from bottom of ship (absolute value in meters). `nanCorrectionMode`: 0 to set all NaNs to zero, 1 to output NaNs, set all NaNs to zero, 2 to replace NaNs with interpolated or extrapolated values.
* ship.structure.hull.**getWeight**(*designState*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L31) - returns estimate of hull weight. The estimation method is based on Watson and Gilfillan modeling approach using a specific modification of the Lloyd's Equipment Numeral E as the independent variable.
* ship.structure.hull.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L17) - fills the hull object with data from the specification.
* ship.structure.hull.**stationCalculation**(*x*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L292) - calculates geometric coefficients for a given hull station.
* ship.structure.hull.**waterlineCalculation**(*z, bounds*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L188) - calculates geometric coefficients for a given hull waterline.

Properties:

* ship.structure.hull.**attributes** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L20) - shows attributes from the provided JSON specification, if available.
* ship.structure.hull.**halfBreadths** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L18) - object with hull offset table data, fetched from the specification.
* ship.structure.hull.**levels** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L388) - hull geometric properties calculated for predefined waterline level.
* ship.structure.hull.**levelsNeedUpdate** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L21) - flag for indicating necessity to recalculate geometric properties of the hull. Set to true if the geometry (stations, waterlines or offsets table) or main dimensions are modified, in order to redo the cached calculations.

# [ShipState](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js) [&uarr;](#table-of-contents "Back to Table of Contents")

A `ShipState` object holds several parameters that affect calculations. A Ship object is required to have a `designState`, which is an instance of `ShipState`. Some calculations, like `ship.getWeight`, can be done with an external `shipState` parameter, e.g. to test different load configurations on the same ship without modifying the ship specification.

Methods:

* ShipState.prototype.**extend**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L126) - overrides existing directives and adds new ones.
* ShipState.prototype.**getObjectState**(*o*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L47) - returns object `o` state.
* ShipState.prototype.**getObjectStateProperty**(*o, k*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L86) - `o` is an object, `k` is a key to a single state property.
* ShipState.prototype.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L32) - returns an object with all specification data pertaining to this ship state object.
* ShipState.prototype.**override**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L149) - only appllies directives of `spec` that have a corresponding directive in `this`.
* ShipState.prototype.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L97) - fills the ship state object with data from the specification.

Properties:

* [ShipState.prototype.**calculationParameters**](#calculationparameters-)
* [ShipState.prototype.**objectCache**](#objectcache-)
* [ShipState.prototype.**objectOverrides**](#objectoverrides-)
* ShipState.prototype.**version** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L25) - version counter for ship state updates. This must be incremented manually whenever changes are made to the state, in order for new state-dependent calculations to be made. This is because the ShipState class uses calculation caching internally.

## [calculationParameters](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L35) [&uarr;](#shipstate- "Back to parent object")

An arbitrary collection of specified calculation parameters (or just properties of the ship, if they are not being used for calculations). The practice of having some calculation parameters in the ShipState will have to be refined in the future. Some parameters, such as LWL and Cb, can be calculated from load and hull geometry. Other parameters are uncertain, or otherwise not covered by the existing calculations. Having them in the ShipState can be useful.

* ShipState.prototype.calculationParameters.**Cb_design** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L8) - block coefficient.
* ShipState.prototype.calculationParameters.**Co** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L14) - 
* ShipState.prototype.calculationParameters.**Draft_design** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L7) - design draft.
* ShipState.prototype.calculationParameters.**K** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L11) -
* ShipState.prototype.calculationParameters.**LWL_design** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L6) - waterline length.
* ShipState.prototype.calculationParameters.**MCR** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L12) - engine's maximum continuous rating.
* ShipState.prototype.calculationParameters.**SFC** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L13) - engine's specific fuel consumption (constant).
* ShipState.prototype.calculationParameters.**crew** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L10) - number of crew.
* ShipState.prototype.calculationParameters.**speed** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L9) - design speed.
* ShipState.prototype.calculationParameters.**tripDuration** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L15) - duration of a typical trip.

## [objectCache](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L26) [&uarr;](#shipstate- "Back to parent object")

* ShipState.prototype.tank1.**state** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L80) - includes current state's filling and position info.
* ShipState.prototype.tank1.**thisStateVer** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L77) - flag for indicating state version.

## [objectOverrides](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L36) [&uarr;](#shipstate- "Back to parent object")

Those define how the object states are assigned. There are currently four types of state assignments, each related to one of the properties below. Assignments of subsequent types override assignments of previous types.

* ShipState.prototype.objectOverrides.**baseByID** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L106) - applies to all objects that have base object consistent with the given ID.
* ShipState.prototype.objectOverrides.**common** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L104) - all objects.
* ShipState.prototype.objectOverrides.**deviredByGroup** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L107) - applies to every object that has its property "group" set to the given name.
* ShipState.prototype.objectOverrides.**derivedByID** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L108) - applies only to the object with given ID.

# [Structure](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js) [&uarr;](#table-of-contents "Back to Table of Contents")

Methods:

* ship.structure.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L30) - returns an object with all specification data pertaining to this structure object.
* ship.structure.**getWeight**(*designState*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L54) - returns structure weight based on its state.
* ship.structure.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L9) - fills the structure object with data from the specification.

Properties:

* [ship.structure.**bulkheads**](#bulkheads-)
* [ship.structure.**decks**](#decks-)
* ship.structure.**hull** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L10) - a [`Hull`](#hull-) object instance.
* [ship.structure.**ship**](#ship-)

## [bulkheads](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L20) [&uarr;](#structure- "Back to parent object")

Here, `bulk1` is used as placeholder for the bulkheads's name.

* ship.structure.bulkheads.bulk1.**density** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L116) - density of the bulkhead's steel.
* ship.structure.bulkheads.bulk1.**thickness** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L115) - thickness of the bulkhead.
* ship.structure.bulkheads.bulk1.**xAft** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L114) - longitudinal position of the bulkhead.

## [decks](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L11) [&uarr;](#structure- "Back to parent object")

Here, `deck1` is used as placeholder for the deck's name.

* ship.structure.deck1.**breadth** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L11) - deck's breadth.
* ship.structure.deck1.**density** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L46) - density of the deck's steel.
* ship.structure.deck1.**thickness** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L41) - thickness of the deck.
* ship.structure.deck1.**xAft** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L42) - maximum aft reach of the deck.
* ship.structure.deck1.**xFwd** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L43) - maximum forward reach of the deck.
* ship.structure.deck1.**yCentre** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L44) - center of the deck in y direction.
* ship.structure.deck1.**zFloor** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L40) - z position of the deck (height).

# [browseShip](https://github.com/shiplab/vesseljs/blob/master/source/fileIO/browseShip.js) [&uarr;](#table-of-contents "Back to Table of Contents")

Depends on `Ship` and the other core classes.

* Vessel.**browseShip**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/browseShip.js#L16) - Handy function for letting the user load a ship design from a local file. Typical usage:
```html
<a onclick="browseShip(useShip)">Click here</a>
```
Where `useShip` takes the loaded ship design as a parameter and does something with it. According to the ECMAScript standard, it is required that the file browsing is initiated by the user. Google Chrome seems to handle indirect initiation very well, such as having this function in a click handler.

# [downloadShip](https://github.com/shiplab/vesseljs/blob/master/source/fileIO/downloadShip.js) [&uarr;](#table-of-contents "Back to Table of Contents")

* Vessel.**downloadShip**(*ship*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/fileIO/downloadShip.js#L5) - Very simple download of the specification of a given ship design. Depends on a working `getSpecification` method.

# [loadShip](https://github.com/shiplab/vesseljs/blob/master/source/fileIO/loadShip.js) [&uarr;](#table-of-contents "Back to Table of Contents")

Depends on `Ship` and the other core classes.

* Vessel.**loadShip**(*url, callback*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/fileIO/loadShip.js#L18) - Handy function for loading a ship design from file. Typical usage:
```js
var myShip;
var filePath = "ships/myShip.json";
loadShip(filePath, function(ship) {
	myShip = ship;
	doSomething();
});
```
