# Downloading the .json file
Go to [.STL file](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/blockCase.json) to download the file. You can also copy the text and create a new .json file. 
# Creating the first block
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
  * `lightweight`: Weight of the object without anything inside. Steel weight.
  * `cg`: Coordinates, relative to the object, of the center of gravity. The origin [0, 0, 0] is located in the center of the block
