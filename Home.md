**Ship as an Object** is an web app for ship conceptual design and evaluation with an object oriented paradigm.

## Input

The user inputs text such as:

`{"ShipA":{"VesselData":{"Length":100, "Breadth":30, "Depth":8, "Draft":5, "BlockCoefficient":0.75, "PrismaticCoefficient":0.8},"ObjectsData":{"Engine":{"General":{"Type": "Engine", "Length":2, "Width":4, "Height":2}, "Capabilities": {"RPM": 500}}}, "HullData":{"Offsets":{"Data":[1, 2, 3]}}}}`

## Output

Given a text input, the user can obtain the following chain of outputs, associated with their respective buttons:

- `Update values`: pretty form of the text as a JSON element.
- `Calculate Cost`: estimation of the total ship cost.
- `Calculate LCG`: estimation of the ship's longitudinal center of gravity.
- `Create Scene`: create a new WebGL scene to visualize the ship model.
- `Update Blocks`: update the last scene based on a new text input.
