> [Wiki](Home) ▸ **Examples**

Demonstrations of library applications.

* [Visualization and Edition of Ship Specification](#visualization-and-edition-of-ship-specification)
* [Ship Stability Calculation](#ship-stability-calculation)

## Visualization and Edition of Ship Specification

To follow this demo, open the following page: https://shiplab.github.io/vesseljs/examples/Ship3D_with_pretty_JSON.html.

The app receives a JSON file with ship model data as input. A preloaded input file is included. The app returns an expandable tree representation of the JSON object and a 3D scene generated from the model in the file.

The outputs can be updated with new model data. To do that:

1. Download the sample input file [PX121.json](https://github.com/shiplab/vesseljs/blob/master/examples/data/ship_specifications/PX121.json).

2. Open it on your computer using a text editor, modify as you wish and save the file.

3. On the web page, click on the `Choose File` button, locate and open the modified file.

The tree and 3D scene will be updated with the new model data.

## Ship Stability Calculation

Load the dev branch to your local server. The page /vesseljs/examples/blockCase_compare.html calculates geometric and stability coefficients of a ship, including its GM.
