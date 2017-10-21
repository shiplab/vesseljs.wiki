> [Wiki](Home) ▸ **API Reference**

The `Vessel` methods are:
* [BaseObject](#baseobject-)
* [DerivedObject](#derivedobject-)
* [Hull](#hull-)
* [Ship](#ship-)
* [ShipState](#shipstate-)
* [Structure](#structure-)
* [browseShip](#browseship-)
* [downloadShip](#downloadship-)
* [f](#f-)
* [loadShip](#loadship-)

## [BaseObject](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js) [&uarr;](#top "Go to top")

* Vessel.BaseObject.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js#L24)
* Vessel.BaseObject.**getWeight**(*fullness*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js#L37)
* Vessel.BaseObject.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/BaseObject.js#L14)

## [DerivedObject](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/DerivedObject.js) [&uarr;](#top "Go to top")

* Vessel.DerivedObject.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/DerivedObject.js#L25)
* Vessel.DerivedObject.**getWeight**(*state*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/DerivedObject.js#L39)
* Vessel.DerivedObject.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/DerivedObject.js#L14)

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

## [Structure](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Structure.js) [&uarr;](#top "Go to top")

* Vessel.Structure.**getSpecification**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Structure.js#L30)
* Vessel.Structure.**getWeight**(*designState*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Structure.js#L54)
* Vessel.Structure.**setFromSpecification**(*spec*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/CoreClasses/Structure.js#L9)

## [browseShip](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/browseShip.js) [&uarr;](#top "Go to top")

* Vessel.**browseShip**() [<>](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/browseShip.js#L16)

## [downloadShip](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/downloadShip.js) [&uarr;](#top "Go to top")

* Vessel.**downloadShip**(*ship*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/downloadShip.js#L5)

## f [&uarr;](#top "Go to top")

* Vessel.f.**linearFromArrays**(*xx, yy, x*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/functions/interpolation.js#L15)

## [loadShip](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/loadShip.js) [&uarr;](#top "Go to top")

* Vessel.**loadShip**(*url, callback*) [<>](https://github.com/shiplab/vesseljs/blob/master/source/ImportExport/loadShip.js#L18)
