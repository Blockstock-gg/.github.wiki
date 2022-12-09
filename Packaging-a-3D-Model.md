## Introduction
At Blockstock, we understand the importance of having the right tools in place for you to succeed. That's why we have developed a Blockbench packaging plugin that will help you automatically take images of your products and store the metadata. [You can download the plugin here.](https://github.com/Blockstock-gg/blockbench-plugins/releases)

## Installation
To install the Blockbench plugin, Open [Blockbench](https://www.blockbench.net/), go to File > Plugins... and at the top, select "Load Plugin from File" and select the blockstock_packager.js file.

## Usage
Before running the packager, make sure that all the files you'd like to sell are loaded into your Blockbench project. This can be multiple texture files for color variants or animations. Make sure that the pivot of the model's root bone is set in the center of the model.

To open the Packager, go to Tools >Blockstock >Package Current Model. This will open the dialog.
Here you can set the Export path (note: the packager creates a folder), the name for the 3D model, the price, whether or not to include animations, the price for the animations, and the categories.
Once everything is filled in, you can click on "Confirm", after which the plugin will generate screenshots of your 3d models from 4 different angles. If you added multiple textures, it will repeat this process until it has pictures with every texture variant. 