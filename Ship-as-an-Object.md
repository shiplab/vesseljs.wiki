> [Wiki](Home) ▸ **Ship as an Object**

**Ship as an Object** is an web app for ship conceptual design and evaluation with an object oriented paradigm.

# Input

The user inputs text such as:

```
{"ShipA":{"VesselData":{"Length":100, "Breadth":30, "Depth":8, "Draft":5, "BlockCoefficient":0.75, "PrismaticCoefficient":0.8},"ObjectsData":{"Engine":{"General":{"Type": "Engine", "Length":2, "Width":4, "Height":2}, "Capabilities": {"RPM": 500}}}, "HullData":{"Offsets":{"Data":[1, 2, 3]}}}}
```

There is a pre-loaded input included in the app, located in the [PX121_ship.js file](https://github.com/hmgaspar/vesseljs/blob/master/PX121_ship.js).

# Output

Given a text input, the user can obtain a chain of outputs, each associated with their respective button.

## Update values

The string is converted to a JSON element and displayed on its pretty form. For the input written above, it would show as:

```
{
    "ShipA": {
        "VesselData": {
            "Length": 100,
            "Breadth": 30,
            "Depth": 8,
            "Draft": 5,
            "BlockCoefficient": 0.75,
            "PrismaticCoefficient": 0.8
        },
        "ObjectsData": {
            "Engine": {
                "General": {
                    "Type": "Engine",
                    "Length": 2,
                    "Width": 4,
                    "Height": 2
                },
                "Capabilities": {
                    "RPM": 500
                }
            }
        },
        "HullData": {
            "Offsets": {
                "Data": [
                    1,
                    2,
                    3
                ]
            }
        }
    }
}
```

## Calculate Cost

Estimation of the total ship cost.

## Calculate LCG

Estimation of the ship's longitudinal center of gravity.

## Create Scene

Create a new WebGL 3D scene to visualize the ship model. Currently, the model is loaded from the [PX121_DBB.csv file](https://github.com/hmgaspar/vesseljs/blob/master/PX121_DBB.csv).

## Update Blocks

Update the last scene based on a new text input.

## Credited Libraries

Bootstrap: http://getbootstrap.com/.

jQuery: https://jquery.com/.

three.js: https://threejs.org/.
