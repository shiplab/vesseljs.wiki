> [Wiki](Home) ▸ **Ship as an Object**

**Ship as an Object** is an web app for ship conceptual design and evaluation with an object-oriented paradigm.

## Demo

To follow this demo, open the following page: https://hmgaspar.github.io/vesseljs/examples/Ship3D_with_pretty_JSON.html.

The app receives a JSON file with ship model data as input. A pre-loaded input file is included in the app.

The app returns an expandable tree representation of the JSON object and a 3D scene generated from the model in the file. The outputs can be updated with new model data. To do that, download the sample file [PX121.json](https://github.com/hmgaspar/vesseljs/blob/master/examples/data/vessel_specifications/PX121.json). Open it on your computer using a text editor, modify as you wish and save the file. Then, on the web page, click on the `Choose File` button, locate and open the modified file. The tree and 3D scene will be updated with the new model data.

## JSON Input File

The JSON file contains information about the ship and its component blocks. It should read as [PX121.json](https://github.com/hmgaspar/vesseljs/blob/master/examples/data/vessel_specifications/PX121.json).

## Credited Libraries

Bootstrap: http://getbootstrap.com/.

jQuery: https://jquery.com/.

three.js: https://threejs.org/.
