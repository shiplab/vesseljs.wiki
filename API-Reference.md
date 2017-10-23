> [Wiki](Home) ▸ **API Reference**

A `Ship` object can be created as:

```js
let ship = new Vessel.Ship(someSpecification);
```

Where `someSpecification` is an input specification such [as this one](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json). Once created, the `ship` object inherits the following properties:

* [attributes](#attributes-)
* [baseObjects](#baseObjects-)
* [derivedObjects](#derivedObjects-)
* [designState](#designState-)


## [attributes](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Ship.js#L19) [&uarr;](#top "Go to top")

Fetches attributes from the provided JSON specification, if available.

## [baseObjects](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Ship.js#L22) [&uarr;](#top "Go to top")

A base object is a ship physical component as it is read from the specification. Here, `tankX2S3` is used as a placeholder for the base object's name.

* ship.baseObject.tankX2S3.**affiliations** [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js#L16)
* ship.baseObject.tankX2S3.**baseState** [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js#L22)
* ship.baseObject.tankX2S3.**boxDimensions** [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js#L17)
* ship.baseObject.tankX2S3.**capabilities** [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js#L20)
* ship.baseObject.tankX2S3.**cost** [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js#L19)
* ship.baseObject.tankX2S3.**file3D** [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js#L21)
* ship.baseObject.tankX2S3.**id** [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js#L15)
* ship.baseObject.tankX2S3.**weightCache** [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js#L8)
* ship.baseObject.tankX2S3.**weightInformation** [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js#L18)

## [derivedObjects](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Ship.js#L28) [&uarr;](#top "Go to top")

A derived object is a base object with information added on top of it. Here, `tank1` is used as a placeholder for the derived object's name.

* ship.derivedObjects.tank1.**affiliations**[<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/DerivedObject.js#L16)
* ship.derivedObjects.tank1.**baseObject**[<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/DerivedObject.js#L17)
* ship.derivedObjects.tank1.**baseObjects**[<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/DerivedObject.js#L8)
* ship.derivedObjects.tank1.**id**[<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/DerivedObject.js#L15)
* ship.derivedObjects.tank1.**referenceState**[<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/DerivedObject.js#L22)

## [designState](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Ship.js#L34) [&uarr;](#top "Go to top")

### calculationParameters

* ship.designState.calculationParameters.**Cb_design**
* ship.designState.calculationParameters.**Co**
* ship.designState.calculationParameters.**Draft_design**
* ship.designState.calculationParameters.**K**
* ship.designState.calculationParameters.**LWL_design**
* ship.designState.calculationParameters.**MCR**
* ship.designState.calculationParameters.**SFR**
* ship.designState.calculationParameters.**crew**
* ship.designState.calculationParameters.**speed**
* ship.designState.calculationParameters.**tripDuration**

### objectCache

* ship.designState.objectCache.tank1.**state**
* ship.designState.objectCache.tank1.**thisStateVer**

### objectOverrides

* ship.designState.objectOverrides.**baseByID**
* ship.designState.objectOverrides.**common**
* ship.designState.objectOverrides.**deviredByGroup**
* ship.designState.objectOverrides.**derivedByID**
* ship.designState.objectOverrides.**versions**

## [structure](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Ship.js#L20) [&uarr;](#top "Go to top")

* ship.structure.**bulkheads**
* ship.structure.**decks**
* ship.structure.**hull**
* ship.structure.**ship**









<!---
* [Hull](#hull-)
* [Ship](#ship-)
* [ShipState](#shipstate-)
* [Structure](#structure-)
* [browseShip](#browseship-)
* [downloadShip](#downloadship-)
* [f](#f-)
* [loadShip](#loadship-)

## [Hull](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Hull.js) [&uarr;](#top "Go to top")

* Vessel.Hull.**calculateAttributesAtDraft**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Hull.js#L312)
* Vessel.Hull.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Hull.js#L23)
* Vessel.Hull.**getStation**(*x*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Hull.js#L154)
* Vessel.Hull.**getWaterline**(*z, nanCorrectionMode=1*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Hull.js#L56)
* Vessel.Hull.**getWeight**(*designState*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Hull.js#L31)
* Vessel.Hull.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Hull.js#L17)
* Vessel.Hull.**stationCalculation**(*x*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Hull.js#L292)
* Vessel.Hull.**waterlineCalculation**(*z, bounds*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Hull.js#L188)

## [Ship](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Ship.js) [&uarr;](#top "Go to top")

* Vessel.Ship.**calculateDraft**(*shipState, epsilon=0.001*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Ship.js#L68)
* Vessel.Ship.**calculateStability**(*shipState*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Ship.js#L86)
* Vessel.Ship.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Ship.js#L36)
* Vessel.Ship.**getWeight**(*shipState*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Ship.js#L48)
* Vessel.Ship.**setFromSpecification**(*specification*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Ship.js#L18)

## [ShipState](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/ShipState.js) [&uarr;](#top "Go to top")

* Vessel.ShipState.**extend**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/ShipState.js#L126)
* Vessel.ShipState.**getObjectState**(*o*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/ShipState.js#L47)
* Vessel.ShipState.**getObjectStateProperty**(*o, k*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/ShipState.js#L86)
* Vessel.ShipState.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/ShipState.js#L32)
* Vessel.ShipState.**override**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/ShipState.js#L149)
* Vessel.ShipState.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/ShipState.js#L97)

## [browseShip](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/browseShip.js) [&uarr;](#top "Go to top")

* Vessel.**browseShip**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/browseShip.js#L16)

## [downloadShip](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/downloadShip.js) [&uarr;](#top "Go to top")

* Vessel.**downloadShip**(*ship*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/downloadShip.js#L5)

## f [&uarr;](#top "Go to top")

* Vessel.f.**linearFromArrays**(*xx, yy, x*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/functions/interpolation.js#L15)

## [loadShip](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/loadShip.js) [&uarr;](#top "Go to top")

* Vessel.**loadShip**(*url, callback*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/loadShip.js#L18)
-->
