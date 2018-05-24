# Downloading the .json file
Go [here](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/blockCase.json) to download the .json file. You can also copy the text and create a new document with a text editor and saving it as a .json. 
# Creating the first block
We will focus first on the creation of the blocks and its location on a 3D enviroment.
The creation of the block is divided in two parts. The first one, baseObjects, defines the object as a block. The second one, derivedObjects, situates the object in the 3D environment. 
## baseObjects
In line 64 of the code, you will find the definition of the first block. The breakdown of each of the properties of it is defined below.
* `id`: Name of the object.  
* `affiliations`: Tags to associate the object with. It could be anything, from what is the function of the object, tank or accommodation, or which cargo it contains, fuel or ballast water.
* `boxDimensions: Divided in 3: 
  * `length`: Length of the block, in meters.
  * `breadth`: Breadth of the block, in meters.
  * `height`: height of the block, in meters.
* `capabilities`: Available for further characterization of the block.
* `file3D`: Name of the .stl file. 
* `baseState`: Allows to create different loading states, specific to each block. 
  * `fullness`: Name of one of the loading states. From 0 to 1. 
* `weightInformation`: Information about the weight of the object.
  * `contentDensity`: Density of the content inside the object.
  * `volumeCapacity`. Volume of the object.
  * `lightweight`: Weight of the object without anything inside. Steel weight.
  * `fullnessCGMapping`
    * `fullnesses`: Different % fullnesses of the tank. 
    * `cg`: Coordinates, relative to the object, of the center of gravity in each of the fullnesses defined earlier. The origin [0, 0, 0] is located in the center of the block
Below you can find an example of an object:
```js
"id": "TankL2.1B6.13H4.3fdundefinedFtank1.stl",
		"affiliations": {},
		"boxDimensions": {
			"length": 4,
			"breadth": 6,
			"height": 5
		},
		"capabilities": {},
		"file3D": "tank1.stl",
		"baseState": {
			"fullness": 0
		},
		"weightInformation": {
			"contentDensity":  ,
			"volumeCapacity": 120,
			"lightweight": 15000,
			"fullnessCGMapping": {
				"fullnesses": [0, 0.25, 0.5, 0.75, 1],
				"cgs": [
					[0, 0, 2.15],
					[0, 0, 0.6449999999999999],
					[0, 0, 1.2899999999999998],
					[0, 0, 1.72],
					[0, 0, 2.15]
				]
			}
		}
```

## derivedObjects
In line 66 of the code, you will find the further definition of the first block. The breakdown of each of the properties of it is defined below.
* `id`: Name of the .stl file without the .stl.  
* `affiliations`: Tags to associate the object with. It could be anything, from what is the function of the object, tank or accommodation, or which cargo it contains, fuel or ballast water.
  * `Deck`: Deck, from the ship, where the object is located.
  * `SFI`: Number of the classification system of the objects.
* `referenceState`: Represents the position of the center of the block, in respect with the vessel. The origin [0, 0, 0] is located in the bow, at the lowest height and in the middle of the vessel. Divided in 3: 
  * `xCentre`: X position of the center of the block. The X-axis is located in the longitudinal direction of the vessel. In meters.
  * `yCentre`: Y position of the center of the block. The Y-axis is located in the transversal direction of the vessel. In meters.
  * `zBase`: Height of the center of the block. The Z-axis is located in the vertical direction of the vessel. In meters.
The creation of several blocks is straightforward. You just need to copy and paste the lines of code and fill it with the new information about the objects. The .json file downloaded can be used as guidelines.
Once you have written the required parameters of the number of blocks that you want to create, they are ready to be imported to the 3D environment. However, this example will teach how to create the basic shape of a hull, and then, import them all at the same time. If you wish to skip the hull creation, click [here.](#3d-enviroment)
Below you can find an example, in concordance with the previous one.
```js
{
		"id": "Tank1",
		"baseObject": "TankL2.1B6.13H4.3fdundefinedFtank1.stl.stl",
		"affiliations": {
			"Deck": "WheelHouseTop",
			"SFI": "101"
		},
		"referenceState": {
			"xCentre": 2,
			"yCentre": 0,
			"zBase": 4
		}
	}
```
 
# Creating the Hull
The hull creation can be previewed in line 24. There are 3 main parameters that need to be defined in order to obtain a 3D hull.
* `attributes`:
  * `LOA`: Lenght over all of the vessel. In meters.
  * `BOA`: Breath over all of the vessel. In meters.
  * `Depth`: Depth of the vessel. In meters.
  * `APP`: Location of the aft perpendicular of the vessel. In meters.
  * `lightweight`: Weight of the steel of the vessel. In kg.
* `halfBreadths`:
  * `waterlines`: Coordinates of the waterlines of the hull.
  * `stations`: Coordinates of the stations of the hull.
  * `table`: Table of offsets of the hull. 
* `buttockHeights`: Not yet in use.
Below you can see an example of a hull, a simple prismatic barge.
```js
"hull": {
		"attributes": {
			"LOA": 20,
			"BOA": 10,
			"Depth": 4,
			"APP": 0,
            "lightweight": 15000
		},
		"halfBreadths": {
			"waterlines": [0, 1],
			"stations": [0, 1],
			"table": [[0, 0], [1, 1]]
		},
		"buttockHeights": {}
``` 

However, the previous parameters do not create any horizontal planes, such as the decks. In order to do that, something similar to the text code in line 39 needs to be added. A name of the required deck and the following characteristics:
* zFloor: Height of the deck, from the keel.
* thickness: Thickness of the deck. In meters.
* xAft: Longitudinal position of the aft of the deck. The origin [0, 0, 0] is the same as earlier, bow, center of the vessel and keel.
* xFwd: Longitudinal forward position of the deck.
* yCentre: Transversal position of the center of the deck.
* breadth: Breadth of the deck.
* density: Density of the material that constitutes the deck.
Here below is an example of two different decks.
```js
	"decks": {
		"WheelHouseTop": {
			"zFloor": 4,
			"thickness": 0.3,
			"xAft": 0,
			"xFwd": 20,
			"yCentre": 0,
			"breadth": 10,
			"density": 1500
		},
		"BridgeDeck": {
			"zFloor": 2,
			"thickness": 0.3,
			"xAft": 0,
			"xFwd": 20,
			"yCentre": 0,
			"breadth": 5,
			"density": 1500
		}
		
	}
```

# Importing to 3D environment and hydrostatics calculation
Once the objects and the hull are finished, they can be imported [here](https://shiplab.github.io/vesseljs/examples/Hull_hydrostatics.html) to preview them in a 3D environment and to further calculate the hydrostatics of the combination. The explanation of how it works can be seen [here.](https://github.com/shiplab/vesseljs/wiki/Examples#hull-hydrostatics-)
The first step is to click the "choose file" button at the top of the page, below Input. Then, select the .json file you have edited with your own information and click enter. 
Below the 3D orbit view of hull you will see your imported hull and objects. You can interact with the windows to move, drag and zoom the view.
Furthermore, below you can see the calculated hydrostatic properties of your imported combination of hull+objects.
 
# Importing the file to a a configurable ocean
Similar to the previous part, the file can be imported [here](https://shiplab.github.io/vesseljs/examples/Ship_in_configurable_ocean.html)to visualize the behavior of the combination of hull and objects chosen in a configurable ocean. 
To do so, you must download the whole GitHub library [vesseljs](https://github.com/shiplab/vesseljs).
The next step is moving the modified .json file that you have created to vesseljs/tree/master/examples/data/ship_specifications. 
Then, you should open the next file: vesseljs/blob/master/examples/Ship_in_configurable_ocean.html and in line 113 you will find:
```js
Vessel.loadShip("data/ship_specifications/PX121.json", function (ship) {
```

You should edit the `/PX121.json` part, with any text editor, with the name of the modified file you have just moved before. 
```js
Vessel.loadShip("data/ship_specifications/myFile.json", function (ship) {
```

Once this is done, you should right click the Ship_in_configurable_ocean.html file and open it with any explorer, such as Mozilla or Chrome. You will see then your created combination of hull+objects in the sea.
In the right part of the screen you can see a control window. Here you can modify the characteristics of the sea and the waves, each of them are explained below.
* Playback
  * play/pause: Here you can play/pause the simulation.
  * stop: This one stops completely the simulation.
* Ocean
  * Cosine waves
    * addCosineWave: This adds a new cosine wave to the simulation.
    * next: This allows the navigation through the different created waves.
    * remove: This removes the currently selected cosine wave.
    * A: Amplitude of the wave in meters.
    * T: Period of the wave in s.
    * Auto wavelength: This allows the automatic calculation of the wavelength based on the selected parameters of amplitude and period.
    * L: Length of the wave in m.
    * theta: Angle of incidence of the wave in the vessel. In radians, from -pi to pi. 
    * phi: Discrepancy in the phase angle of the wave. In radians, from -pi to pi.
  * Splash waves
    * addFakeSplash: This adds a new splash wave to the simulation.
    * next: This allows the navigation through the different created waves.
    * remove: This removes the currently selected cosine wave.
    * xc: 
    * yc:
    * t0:
    * A1:
    * v:
    * L:
  * Sampled waves
    * addSampled: This adds a new sampled wave to the simulation.
    * next: This allows the navigation through the different created waves.
    * remove: This removes the currently selected cosine wave.
    * filename: Allows the introduction of sampled waves via file importing. 
  * Sampling
    * segments: 
    * dt: 
    * T: Period  in s.