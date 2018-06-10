# Mission Definition
The first phase represents the Mission definition. Here, the user defines the mission requirements: route, capacity, speed, transport logistics and restrictions. It is the most crucial phase since it defines the vessel size, initial parameters and system characteristics. In order to allow the final comparison and taxonomy it must be the same for both methods. 
This work chooses the following definition for the example. 
```
Design a simple barge similar to a platform supply vessel, that has one tank, one engine room and one superstructure on the main deck, with two decks. One for accommodation and one for the bridge of the vessel.
Diesel-mechanical main propulsion.
Service speed 1 knot.
Accommodation space for 10 people ship crew.
80 m3 of water as liquid cargo.
```

All this data is added by the user to the designState in Input Objects after its elucidation.

# Title
## Phase 1 – Analysis of the Initial Data. 
Since the vessel.js is based on objects and starts by designing the subsystems that are necessary to fulfill the vessel mission, we can affirm that it requires three objects: 
* Tank: Required a volume of 80 m3 of water. Therefore, the dimensions of the object should satisfy:
V=L*B*H=80
With a density of 1000 kg/m3 the total weight of the tank is 80 ton. 
* Engine room: Power requirement for navigating at 1 knots. A brief estimation of the propulsion power, in relation to the speed, gives us around 6 kW, which is interpolated from real platform supply vessels. This can be used to obtain the volume required for the main engine room, in combination with the following coefficient, 0.15 m3/kW. Therefore, the volume is 40 m3. The weight uses another similar coefficient, 4.7 ton/kW. Which leads to 28.2 tons.	 
* Superstructure: Accommodation space for 4 people. Assuming that there will be 2 double cabins for the crew, and 30 m3 for each crew member, we obtain a volume of 60 m3 for one double cabin, 120 in total. Using 0.19 tons / m2, the weight obtained is 22.8 tons. 
Both parameters for the estimation of the power, the volume and weight of the engine room and the number and volume of cabins and the weight of the accommodation spaces are obtained from the Lavender book .
The task of the designer is now to create an object for each, that fulfils the requirements. The blocks share common properties, such as block dimensions and block location within the ship and there is one additional property, called capabilities. It encompasses all data that is specific to that object, for example density for the tank, number of engines for the engine room, and number of cabins for the accommodation. 

## Phase 2 – Design of one object. 
We will begin the process by designing one block, the tank. From the elucidation of the mission data, we know that we have the need to transport 80 m3 of liquid cargo. Therefore, the volume of the tank should be above that amount. For the sake of simplification, the tank volume will be set to 80 m3. We choose a length of 10 meters, a breadth of 4 m and a height of 2 m. The centre of gravity is in the centre of the block. All objects share the same properties; however, it is stored in two different JavaScript objects, baseObjects, and derivedObjects.
```js
{	"id": “Tank”,
	"boxDimensions": { 
		"length": 10, 
		"breadth": 4, 
		"height": 2,
	},
	"file3D": “Tank.stl”. 
	},
	"capabilities": {
		“contentDensity”: 1000, 
		“volumeCapacity”: 80,
		“weight”: 80000, 
		"cg": [0, 0, 1],
	}
}

```
```js
{	"id": “Tank”,
	"baseObject": “Tank.stl”, 
	"referenceState": {
		"xCentre": 14, 
		"yCentre": 0,
		"zBase": 2,
}
}

```
As we are designing a tank, the capabilities add more characteristics to the object, such as content density and volume capacity, as usually it differs in a small percentage from the total capacity of the object. We will assume that the tank carries water.
Since one object does not design a full ship, the only output to an analysis of its data is the plot in a 3D environment.
![3D design of the first object, a tank.](https://github.com/shiplab/vesseljs/blob/master/examples/images/Example/1.png)

Likewise, as simple as in the first tank, we can design the last two objects that constitute our vessel.

## Phase 3 – Design of three objects. 
In order to fulfil the designer’s requirements, we would need to design an engine room and the accommodation spaces in the superstructure. We will begin with the engine room. 
After analysing the owner’s requirements, we can define the parameters for the engine room. Since the engine room and the tank will be located in the same deck, thus, having the same height and, probably, the same beam, the dimensions for the engine room are set. We can fulfil the same JavaScript objects, baseObjects and derivedObjects, for the engine room. Highlight that the capabilities for this object differ from the tank. The specific feature for the engine room is the installed power, in kW.
```js
{	"id": “engineRoom”,
	"boxDimensions": { 
		"length": 5, 
		"breadth": 4, 
		"height": 2,
	},
	"file3D": “engineRoom.stl”. 
	},
	"capabilities": {
		“installedPower”: 6, 
		“weight”: 28200, 
		"cg": [0, 0, 1],
	}
}

```
```js
{	"id": “engineRoom”,
	"baseObject": “engineRoom.stl”, 
	"referenceState": {
		"xCentre": 5, 
		"yCentre": 0,
		"zBase": 2,
}
}

```
Finally, the accommodation space in the superstructure. We will divide the double cabins in two different decks, occupying the whole space. The beam will be the same as the previous blocks, 4 m, and the height for each cabin 2.5 m. We complete then the same JavaScript objects. The capabilities reflect the specific requirements for this object, which in this case are the crew capacity.
```js
{	"id": “Accommodation”,
	"boxDimensions": { 
		"length": 6, 
		"breadth": 4, 
		"height": 5,
	},
	"file3D": “Accommodation.stl”. 
	},
	"capabilities": {
		“crewCapacity”: 4, 
		“weight”: 22800, 
		"cg": [0, 0, 2.5],
	}
}

```
```js
{	"id": “Accommodation”,
	"baseObject": “Accommodation.stl”, 
	"referenceState": {
		"xCentre": 2, 
		"yCentre": 0,
		"zBase": 4,
}
}

```
Once we have designed the three blocks, their characteristics and their location in the vessel, we can put them together in the 3D environment.
![3D design of the three objects, a tank, engine room and accommodation.](https://github.com/shiplab/vesseljs/blob/master/examples/images/Example/2.png)

This time, we can obtain data for the ship design. We know, since we decided the dimensions, that: 
* The maximum breath of the objects is 4 m.
* The length between the closest point of the tank and the furthest point of the superstructure is 19 m.
* The height between the lowest point of the tank, we will assume that that’s the keel, and the main deck, where the superstructure is supported, is 2 m.
We can conclude that the first approximation of the vessel main dimensions are L = 19 m, B = 4 m and D = 2, and we can fill the attributes of the hull in the corresponding JavaScript object.
```js
"hull": {
	"attributes": {
		"LOA": 19,
		"BOA": 4,
		"Depth": 2,
	}
}

```
The next step is the introduction of the hull.
## Phase 4 – Basic hull design. 
The ship requires a hull to navigate. With the main dimensions of the vessel, length, beam and draught we can design a simple hull that encompass the three objects. This requires the definition of the half breadths, waterlines and stations, and the table of offsets of the hull. First, we will start with a prismatic hull, thus, the hull JavaScript object is updated.
As showed in the previous text box:
* Waterlines: Represent the points where the horizontal lines go through in the hull. The lines are multiplied by the depth. [0, 1] means there is a horizontal line in the plane of the keel of the vessel and another line in the plane of the main deck. 
* Stations: Represent the points where the vertical lines go through in the hull. The lines are multiplied by the length. [0, 1] means there is a vertical line in the plane of the aft of the vessel and another line in the plane of the stern. 
* Table of offsets: This represents the frontal view of the vessel and how long is the beam in each of the previous points described. It is multiplied by the beam. [1, 1], [1, 1] forms a cubic hull around the points defined. 

```js
"hull": {
	"attributes": {
		"LOA": 19,
		"BOA": 4,
		"Depth": 2,
	},
	"halfBreadths": {
		"waterlines": [0, 1],
		"stations": [0, 1],
		"table": [[1, 1], [1, 1]]
	}
}
```

* The 3D result. Now we have designed a simple ship and we can obtain data from it. To do so, we start with the weight calculation, which will lead to the obtention of the draft. 

![](https://github.com/shiplab/vesseljs/blob/master/examples/images/Example/3.png)

Once the values are obtained through the Prototypes, they can be printed in a dashboard, so they can be analysed.
![](https://github.com/shiplab/vesseljs/blob/master/examples/images/Example/4.png)

## Phase 5 – Tuning the design of the vessel, hull and objects. 
The previous illustrates the available output data from the initial stability and hydrostatics calculations. Following the feedback that DevOps culture proposes, the data will be used as feedback, to improve the design process and the product. 
In Phase 4 the designed hull was simple and unrealistic, but fast. Therefore, this phase will focus on improving and further developing the design through the analysis of the data form the dashboards. 
Looking at the dashboard data from Fig. X, we can affirm that:
* The Block Coefficient is 1, which is never true for a real ship. We will change it by redesigning the hull shape, so it resembles a real one. To do so, we need to change the JavaScript object related to the hull and adjust the table of offsets. 
* Likewise, the beam of the vessel is the same as the breadth of the tank and the engine room. Similar to what happens with the beam, the ship stern ends at the tank and the keel is at the same level as the bottom of the tank and the engine room. The length, the beam and the depth will be increased to leave some void spaces for the structural elements. 
* The next text box shows the adapted object for the new hull, and the next two figures how it changes the 3D of the vessel and the updated Stability and Hydrostatic calculations. The new value of the CB is more near a real one, and for a basic case example is enough, and the main vessel dimensions are not too close to the inner objects that are inside. The hull shape has been improved too.
```js
"hull": {
	"attributes": {
		"LOA": 20,
		"BOA": 8,
		"Depth": 4,
	},
	"halfBreadths": {
		"waterlines": [0, 1],
		"stations": [0, 1],
		"table": [[0, 0], [1, 1]]
	}
} 

```
![](https://github.com/shiplab/vesseljs/blob/master/examples/images/Example/5.png)

![](https://github.com/shiplab/vesseljs/blob/master/examples/images/Example/6.png)

We mentioned earlier that the possibility of obtaining the GZ curve, which represents the stability of the ship through the different angles of heeling, exist. The function that makes it possible iterates the geometric shape of the hull, calculating the area that changes every degree of heel, iterating the draft position until the area outside the water and the area inside the water are the same. Then, the GZ for every degree of heel is obtained. The next figure shows the GZ curve for this initial vessel.

![](https://github.com/shiplab/vesseljs/blob/master/examples/images/Example/7.png)