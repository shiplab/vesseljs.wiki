> [Wiki](Home) ▸ **API Reference**

This is a preliminary version of the API documentation, on constant update as the library is developed. The complete library can be imported to a HTML document by simply referencing the [build file](https://github.com/shiplab/vesseljs/blob/master/build/Vessel.js):
```html
<!--Import Vessel.js library-->
<script src="Vessel.js"></script>
```

### Table of Contents
classes:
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

fileIO (functions for file exchange):
* [browseShip](#browseship-)
* [downloadShip](#downloadship-)
* [loadShip](#loadship-)

# [Ship](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js) [&uarr;](#table-of-contents "Back to Table of Contents")

This object joins instances of several classes and assembles a `Ship` object, which represents a physical vessel and includes methods which account for it as an entire system. At the moment, those methods are mainly calculations of weight, draft and stability. A `Ship` object can be constructed as:
```js
let ship = new Vessel.Ship(specification);
```
Where `specification` is an input specification such [as this one](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json). Once constructed, the `ship` object inherits the following methods and properties (including also objects, arrays and variables).

Methods:
* ship.**calculateStability**(*shipState*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L86) - returns calculations for ship GM, KB, BM and KG.
* ship.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L36) - returns an object with all specification data.
* ship.**getWeight**(*shipState*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L50) - returns the ship weight based on an input ship state. If none is provided, the method will use the ship's design state.
* ship.**setFromSpecification**(*specification*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L18) - fills `ship` properties with data from the specification.
* ship.**calculateDraft**(*shipState, epsilon=0.001, rho=1025*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L70) - returns the ship draft based on an input ship state. If none is provided, the method will use the ship's design state.

Properties:
* ship.**attributes** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L19) - shows attributes from the provided JSON specification, if available.
* ship.**baseObjects** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L22) - various [`BaseObject`](#baseobject-) instances containing the components which define the vessel.
* ship.**derivedObjects** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L28) - various [`DerivedObjects`](#derivedobject-) instances containing the components which define the vessel.
* ship.**designState** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L34) - a [`ShipState`](#shipstate-) object instance that determines default values for various state parameters, such as tank fillings.
* ship.**structure** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Ship.js#L20) - a [`Structure`](#structure-) object instance with information such as deck and bulkhead definitions.

# [BaseObject](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js) [&uarr;](#table-of-contents "Back to Table of Contents")

A base object is a ship physical component as it is fetched from the provided specification. It can be constructed as:
```js
let baseObject = new Vessel.BaseObject(specification);
```

Methods:
* baseObject.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L24) - returns an object with all specification data pertaining to this base object.
* baseObject.**getWeight**(*fullness*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L37) - returns component weight based on its fullness state.
* baseObject.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L14) - fills the base object with data from the specification.

Properties:
* baseObject.**affiliations** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L16) - possible to include information related to the component's physical location or its [SFI](http://www.shiplab.ntnu.co/?page_id=179) code.
* baseObject.**baseState** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L22) - default filling state for tanks.
* baseObject.**boxDimensions** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L17) - dimensions of box representation of component.
* baseObject.**capabilities** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L20) - .
* baseObject.**cost** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L19) - cost currency and value.
* baseObject.**file3D** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L21) - name of .stl file for 3D visualization.
* baseObject.**id** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L15) - string corresponding base object id on the ship specification. Same as the property's name (for this case, `baseObject`).
* baseObject.**weightInformation** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/BaseObject.js#L18) - contains several properties for calculating mass and center of gravity of the object. For a tank, then cg will typically be defined by a fullnessCGMapping, which maps automatically to a CG for a given tank fullness state. This will typically also be accompanied by the properties contentDensity (in kg/m³) and volumeCapacity (in m³), for calculating the mass of the content. Alternatively, cg can be defined as a fixed position (relative to the center of the base of the specified box).

# [DerivedObject](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js) [&uarr;](#table-of-contents "Back to Table of Contents")

A derived object is a base object with information added on top of it. It can be constructed as:
```js
let derivedObject = new Vessel.DerivedObject(specification, baseObjects);
```

Methods:
* derivedObject.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L25) - returns an object with all specification data pertaining to this derived object.
* derivedObject.**getWeight**(*state*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L39) - returns component weight based on its state.
* derivedObject.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L14) - fills the derived object with data from the specification.

Properties:
* derivedObject.**affiliations** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L16) - includes name of the deck where the component is physically located and the component's corresponding [SFI](http://www.shiplab.ntnu.co/?page_id=179) code.
* derivedObject.**baseObject** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L17) - points to the original base object used to obtain the derived object.
* derivedObject.**baseObjects** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L8) - points to the entire specification database from which the base object comes from.
* derivedObject.**id** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L15) - identification tag composed by component type and number.
* derivedObject.**referenceState** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/DerivedObject.js#L22) - default location of 3D component inside the ship.

# [Hull](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js) [&uarr;](#table-of-contents "Back to Table of Contents")

A `Hull` object can be constructed as:
```js
let hull = new Vessel.Hull(spec);
```
When having a class for this, the specification can possibly be in one of several formats, and the handling will be contained in this class. There is reduced dependency on the `ship` object, in order to be able to optimize updates.

Methods:
* hull.**calculateAttributesAtDraft**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L318) - returns an object with hull geometric coefficients at the current draft.
* hull.**calculateDraftAtMass**(*M, epsilon=0.001, rho=1025*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L484) - returns draft corresponding to a given displacement `M`, with `epsilon` being the tolerance interval for estimation of the draft.
* hull.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L23) - returns an object with all specification data pertaining to this hull object.
* hull.**getStation**(*x*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L154) - returns the station data related to the given input `x`.
* hull.**getWaterline**(*z, nanCorrectionMode=1*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L56) - returns the waterline data related to the given input. `z`: level from bottom of ship (absolute value in meters). `nanCorrectionMode`: 0 to set all NaNs to zero, 1 to output NaNs, set all NaNs to zero, 2 to replace NaNs with interpolated or extrapolated values.
* hull.**getWeight**(*designState*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L31) - returns estimate of hull weight. The estimation method is based on Watson and Gilfillan modeling approach using a specific modification of the Lloyd's Equipment Numeral E as the independent variable.
* hull.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L17) - fills the hull object with data from the specification.
* hull.**stationCalculation**(*x*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L292) - calculates geometric coefficients for a given hull station.
* hull.**waterlineCalculation**(*z, bounds*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L188) - calculates geometric coefficients for a given hull waterline.

Properties:
* hull.**attributes** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L20) - shows attributes from the provided JSON specification, if available.
* hull.**halfBreadths** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L18) - object with hull offset table data, fetched from the specification.
* hull.**levels** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L388) - hull geometric properties calculated for predefined waterline level.
* hull.**levelsNeedUpdate** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Hull.js#L21) - flag for indicating necessity to recalculate geometric properties of the hull. Set to true if the geometry (stations, waterlines or offsets table) or main dimensions are modified, in order to redo the cached calculations.

# [ShipState](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js) [&uarr;](#table-of-contents "Back to Table of Contents")

A `ShipState` object holds several parameters that affect calculations. It is constructed as:
```js
let shipState = new Vessel.ShipState(spec);
```
A Ship object is required to have a `designState`, which is an instance of `ShipState`. Some calculations, like `ship.getWeight`, can be done with an external `shipState` parameter, e.g. to test different load configurations on the same ship without modifying the ship specification. The `ShipState` object now mainly accounts for load state, or states of `derivedObjects` in the ship.

The object state assignments also have a `baseByGroup`. A group of `baseObjects` could for instance be a category including all tanks that carry a given compound, regardless of their size and shape. The same goes for `derivedByGroup`. With this, there would be five types of assignments:
1. `common`: All objects.
2. `baseByGroup`: Applies to every object that has its base object's property "group" set to the given name.
3. `baseByID`: Applies to all objects that have base object consistent with the given ID.
4. `derivedByGroup`: Applies to every object that has its property "group" set to the given name.
5. `derivedByID`: Applies only to the object with given ID.

Where assignments of subsequent types override assignments of previous types. The caching and version control of ship states is incomplete at this stage.

Methods:
* shipState.**extend**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L126) - overrides existing directives and adds new ones.
* shipState.**getObjectState**(*o*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L47) - returns object `o` state.
* shipState.**getObjectStateProperty**(*o, k*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L86) - `o` is an object, `k` is a key to a single state property.
* shipState.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L32) - returns an object with all specification data pertaining to this ship state object.
* shipState.**override**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L149) - only appllies directives of `spec` that have a corresponding directive in `this`.
* shipState.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L97) - fills the ship state object with data from the specification.

Properties:
* [shipState.**calculationParameters**](#calculationparameters-)
* [shipState.**objectCache**](#objectcache-)
* [shipState.**objectOverrides**](#objectoverrides-)
* shipState.**version** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L25) - version counter for ship state updates. This must be incremented manually whenever changes are made to the state, in order for new state-dependent calculations to be made. This is because the ShipState class uses calculation caching internally.

## [calculationParameters](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L35) [&uarr;](#shipstate- "Back to parent object")

An arbitrary collection of specified ship parameters which can be used for calculations. The practice of having some calculation parameters in the ShipState will have to be refined in the future. Some parameters, such as LWL and Cb, can be calculated from load and hull geometry. Other parameters are uncertain, or otherwise not covered by the existing calculations. Having them in the ShipState can be useful.

* shipState.calculationParameters.**Cb_design** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L8) - block coefficient.
* shipState.calculationParameters.**Co** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L14) - 
* shipState.calculationParameters.**Draft_design** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L7) - design draft.
* shipState.calculationParameters.**K** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L11) -
* shipState.calculationParameters.**LWL_design** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L6) - waterline length.
* shipState.calculationParameters.**MCR** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L12) - engine's maximum continuous rating.
* shipState.calculationParameters.**SFC** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L13) - engine's specific fuel consumption (constant).
* shipState.calculationParameters.**crew** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L10) - number of crew.
* shipState.calculationParameters.**speed** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L9) - design speed.
* shipState.calculationParameters.**tripDuration** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L15) - duration of a typical trip.

## [objectCache](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L26) [&uarr;](#shipstate- "Back to parent object")

* shipState.derivedObject.**state** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L80) - includes current state's filling and position info.
* shipState.derivedObject.**thisStateVer** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L77) - flag for indicating state version.

## [objectOverrides](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L36) [&uarr;](#shipstate- "Back to parent object")

Those define how the object states are assigned. There are currently four types of state assignments, each related to one of the properties below. Assignments of subsequent types override assignments of previous types.

* shipState.objectOverrides.**baseByID** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L106) - applies to all objects that have base object consistent with the given ID.
* shipState.objectOverrides.**common** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L104) - all objects.
* shipState.objectOverrides.**deviredByGroup** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L107) - applies to every object that has its property "group" set to the given name.
* shipState.objectOverrides.**derivedByID** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/ShipState.js#L108) - applies only to the object with given ID.

# [Structure](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js) [&uarr;](#table-of-contents "Back to Table of Contents")

Defines structure characteristics: hull, decks and bulkheads. A `Structure` object can be constructed as:
```js
let structure = new Vessel.Structure(spec);
```

Methods:
* structure.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L30) - returns an object with all specification data pertaining to this structure object.
* structure.**getWeight**(*designState*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L54) - returns structure weight based on its state.
* structure.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L9) - fills the structure object with data from the specification.

Properties:
* [structure.**bulkheads**](#bulkheads-)
* [structure.**decks**](#decks-)
* structure.**hull** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L10) - a [`Hull`](#hull-) object instance.
* [structure.**ship**](#ship-)

## [bulkheads](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L20) [&uarr;](#structure- "Back to parent object")

Here, `bulk1` is used as placeholder for the bulkheads's name.

* structure.bulkheads.bulk1.**density** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L116) - density of the bulkhead's steel.
* structure.bulkheads.bulk1.**thickness** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L115) - thickness of the bulkhead.
* structure.bulkheads.bulk1.**xAft** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L114) - longitudinal position of the bulkhead.

## [decks](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L11) [&uarr;](#structure- "Back to parent object")

Here, `deck1` is used as placeholder for the deck's name.

* structure.deck1.**breadth** [<>](https://github.com/shiplab/vesseljs/blob/master/source/classes/Structure.js#L11) - deck's breadth.
* structure.deck1.**density** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L46) - density of the deck's steel.
* structure.deck1.**thickness** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L41) - thickness of the deck.
* structure.deck1.**xAft** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L42) - maximum aft reach of the deck.
* structure.deck1.**xFwd** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L43) - maximum forward reach of the deck.
* structure.deck1.**yCentre** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L44) - center of the deck in y direction.
* structure.deck1.**zFloor** [<>](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json#L40) - z position of the deck (height).

# [browseShip](https://github.com/shiplab/vesseljs/blob/master/source/fileIO/browseShip.js) [&uarr;](#table-of-contents "Back to Table of Contents")

* Vessel.**browseShip**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/fileIO/browseShip.js#L16) - handy function for letting the user load a ship design from a local file. Depends on `Ship` and the other core classes. Typical usage:
```html
<a onclick="browseShip(useShip)">Click here</a>
```
Where `useShip` takes the loaded ship design as a parameter and does something with it. According to the ECMAScript standard, it is required that the file browsing is initiated by the user. Google Chrome seems to handle indirect initiation very well, such as having this function in a click handler.

# [downloadShip](https://github.com/shiplab/vesseljs/blob/master/source/fileIO/downloadShip.js) [&uarr;](#table-of-contents "Back to Table of Contents")

* Vessel.**downloadShip**(*ship*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/fileIO/downloadShip.js#L5) - very simple download of the specification of a given ship design. Depends on a working `getSpecification` method.

# [loadShip](https://github.com/shiplab/vesseljs/blob/master/source/fileIO/loadShip.js) [&uarr;](#table-of-contents "Back to Table of Contents")

* Vessel.**loadShip**(*url, callback*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/fileIO/loadShip.js#L18) - handy function for loading a ship design from file. Depends on `Ship` and the other core classes. Typical usage:
```js
var myShip;
var filePath = "ships/myShip.json";
Vessel.loadShip(filePath, function(ship) {
	myShip = ship;
	doSomething();
});
```
