# Downloading the .json file
Go to [.STL file](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/blockCase.json) to download the file. You can also copy the text and create a new .json file. 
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
  * `lightweight`: Weight of the object without anything inside. Steel weight.
  * `cg`: Coordinates, relative to the object, of the center of gravity. The origin [0, 0, 0] is located in the center of the block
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
# Hull Creation
The hull creation can be previewed in line 24. There are 3 main parameters that need to be defined in order to obtain a 3D hull.
* `attributes`:
  *`LOA`: Lenght over all of the vessel. In meters.
  *`BOA`: Breath over all of the vessel. In meters.
  *`Depth`: Depth of the vessel. In meters.
  *`APP`: Location of the aft perpendicular of the vessel. In meters.
  *`lightweight`: Weight of the steel of the vessel. In kg.
*`halfBreadths`:
  *`waterlines`: Coordinates of the waterlines of the hull.
  *`stations`: Coordinates of the stations of the hull.
  *`table`: Table of offsets of the hull. 
*buttockHeights: Not yet in use. 
# 3D environment